# Resource limits

## Soft and hard

Every limit has two values:

- **Soft** — the value actually enforced. A user may raise it, but only up to the hard limit.
- **Hard** — the ceiling. **Only root can raise a hard limit**; an ordinary user can only lower it, and lowering it is irreversible for that session.

```bash
ulimit -a                  # every soft limit
ulimit -Ha                 # every hard limit
ulimit -Sa                 # soft, explicitly

ulimit -n                  # one limit: open files
ulimit -Hn                 # its hard value
ulimit -n 4096             # raise the soft limit for THIS shell
ulimit -Hn 8192            # raise the hard limit - root only
```

`ulimit` changes apply to the current shell and anything it starts. They vanish when it exits, which is why permanent limits need `limits.conf` or systemd.

## The limits

| `ulimit` | `limits.conf` name | Controls |
| --- | --- | --- |
| `-c` | `core` | core dump size |
| `-d` | `data` | data segment size |
| `-e` | `nice` | maximum nice priority |
| `-f` | `fsize` | largest file that may be created |
| `-i` | `sigpending` | pending signals |
| `-l` | `memlock` | memory that may be locked |
| `-m` | `rss` | resident set size (ignored on Linux) |
| `-n` | `nofile` | **open file descriptors** |
| `-q` | `msgqueue` | POSIX message queue bytes |
| `-r` | `rtprio` | real-time priority |
| `-s` | `stack` | stack size |
| `-t` | `cpu` | CPU time in seconds |
| `-u` | `nproc` | **processes per user** |
| `-v` | `as` | total virtual memory |
| `-x` | `locks` | file locks |

Two of these account for nearly every real problem:

**`nofile` — open file descriptors.** Databases, web servers and anything handling many connections hit the default of 1024 and fail with `Too many open files`. Every socket counts as a file descriptor.

**`nproc` — processes per user.** The defence against a fork bomb, and the cause of `fork: retry: Resource temporarily unavailable` when set too low.

## Permanent limits: `/etc/security/limits.conf`

This file is read by `pam_limits.so` at **login**, which means it applies to interactive logins and `su -`, but **not** to systemd services.

```
# <domain>  <type>  <item>  <value>

alice       soft    nofile  4096
alice       hard    nofile  8192
@developers soft    nproc   2048
@developers hard    nproc   4096
*           soft    core    0
*           hard    nofile  65536
root        soft    nofile  65536
%projectx   hard    nproc   100
```

| Domain form | Means |
| --- | --- |
| `alice` | one user |
| `@developers` | a group |
| `*` | the default for everyone (does **not** include root) |
| `%group` | the group as a whole, not per member (for `nproc`) |
| `:1000` or `@:1000` | a UID or GID |

Prefer drop-in files, as everywhere else:

```bash
sudo tee /etc/security/limits.d/90-database.conf >/dev/null <<'EOF'
postgres  soft  nofile  16384
postgres  hard  nofile  32768
postgres  soft  nproc    4096
postgres  hard  nproc    8192
EOF
```

Confirm `pam_limits` is actually in the stack — it usually is, but verify:

```bash
grep -r pam_limits /etc/pam.d/
# /etc/pam.d/system-auth:session required pam_limits.so     (RHEL)
# /etc/pam.d/common-session:session required pam_limits.so  (Debian)
```

**The change takes effect at the next login, not immediately.** Testing it in your current shell will show the old value and send you hunting for a problem that does not exist:

```bash
sudo tee /etc/security/limits.d/90-test.conf >/dev/null <<'EOF'
alice  soft  nofile  4096
alice  hard  nofile  8192
EOF

ulimit -n                      # unchanged - this is your old session
sudo su - alice -c 'ulimit -n' # 4096 - a fresh login session
```

Note that `su - alice` works but `su alice` may not, because only a **login** session runs the PAM session stack.

## systemd services ignore `limits.conf`

This is the detail that costs people hours. A service started by systemd never logs in, so `pam_limits` never runs. Limits for services are set in the unit:

```bash
sudo systemctl edit nginx.service
```

```
[Service]
LimitNOFILE=65536
LimitNPROC=4096
LimitCORE=infinity
LimitMEMLOCK=infinity
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx

# Verify what the running process actually got
systemctl show nginx -p LimitNOFILE
cat /proc/$(pgrep -f nginx | head -1)/limits
```

The unit directives are named `Limit` plus the uppercase `ulimit` name: `LimitNOFILE`, `LimitNPROC`, `LimitCORE`, `LimitAS`, `LimitSTACK`, `LimitCPU`, `LimitFSIZE`.

System-wide defaults for all units:

```bash
# /etc/systemd/system.conf        - for system services
# /etc/systemd/user.conf          - for user services
DefaultLimitNOFILE=16384:65536    # soft:hard
```

```bash
sudo systemctl daemon-reexec      # needed after editing system.conf
```

**`cat /proc/<pid>/limits` is the only command that tells the truth.** Everything else shows what you configured; this shows what the process actually has.

## System-wide kernel limits

`limits.conf` is per user. Some ceilings are global and live in `sysctl`:

```bash
# Total file handles for the whole system
cat /proc/sys/fs/file-max
sysctl fs.file-max
cat /proc/sys/fs/file-nr          # allocated, free, maximum

# Total processes system-wide
sysctl kernel.pid_max
sysctl kernel.threads-max

# Inotify watches - the usual cause of 'too many open files' in editors and watchers
sysctl fs.inotify.max_user_watches

sudo tee /etc/sysctl.d/99-limits.conf >/dev/null <<'EOF'
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288
EOF
sudo sysctl --system
```

A per-user limit above the system-wide maximum achieves nothing, so check both.

## Preventing a fork bomb

```bash
sudo tee /etc/security/limits.d/99-nproc.conf >/dev/null <<'EOF'
*       soft  nproc  1024
*       hard  nproc  2048
root    soft  nproc  unlimited
EOF
```

RHEL ships `/etc/security/limits.d/20-nproc.conf` with a default of 4096 already. The explicit `root unlimited` line matters: without it, a tight `*` limit can prevent root from logging in to fix the problem.

## Core dumps

```bash
ulimit -c                         # 0 means disabled
ulimit -c unlimited               # this shell only
sysctl kernel.core_pattern

# Disable system-wide - the usual production setting
sudo tee /etc/security/limits.d/99-coredump.conf >/dev/null <<'EOF'
*  hard  core  0
*  soft  core  0
EOF

# Enable for debugging, via systemd's handler
sudo systemctl enable --now systemd-coredump.socket
coredumpctl list
coredumpctl info <pid>
coredumpctl debug <pid>
```

## Diagnostics

```bash
# What are my limits right now?
ulimit -a

# What does a running process have?
cat /proc/$(pgrep -f myapp | head -1)/limits

# How many file descriptors is it actually using?
ls /proc/$(pgrep -f myapp | head -1)/fd | wc -l
sudo lsof -p $(pgrep -f myapp | head -1) | wc -l

# Which processes have the most open?
for p in /proc/[0-9]*; do
  echo "$(ls $p/fd 2>/dev/null | wc -l) $(cat $p/comm 2>/dev/null)"
done | sort -rn | head

# System-wide file handle usage
cat /proc/sys/fs/file-nr

# Processes per user
ps -eo user= | sort | uniq -c | sort -rn | head
```

## Where limits are actually applied — the summary

| Context | Set in |
| --- | --- |
| Interactive login, `su -`, SSH session | `/etc/security/limits.d/*.conf` |
| systemd service | `LimitXXX=` in the unit, or `systemctl edit` |
| systemd user session | `/etc/systemd/user.conf` |
| Container | the runtime's `--ulimit` flag, or the pod spec |
| Whole system ceiling | `/etc/sysctl.d/*.conf` |
| Current shell only | `ulimit` |

## Exam traps

1. **`limits.conf` needs a new login.** Test with `su - alice`, never in your current shell.
2. **systemd services ignore `limits.conf` entirely.** Use `LimitNOFILE=`.
3. **`*` does not include root.** Add an explicit `root` line.
4. **Only root can raise a hard limit.** A user lowering one cannot put it back.
5. **`su alice` does not apply limits; `su - alice` does.** The dash matters.
6. **Verify with `/proc/<pid>/limits`**, not with the config file.
7. **A per-user limit above `fs.file-max`** does nothing.
