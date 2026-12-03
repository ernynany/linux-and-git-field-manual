# AppArmor

AppArmor is the Debian and Ubuntu answer to SELinux. SUSE uses it too. It does the same job — mandatory access control — with a very different design.

## AppArmor versus SELinux

|  | SELinux | AppArmor |
| --- | --- | --- |
| Identifies objects by | **labels** stored in extended attributes | **file paths** |
| Default on | RHEL, Fedora, Rocky, Alma | **Ubuntu, Debian, SUSE** |
| Confines | everything with a type | **only programs with a profile** |
| Policy scope | system-wide, all objects | per-executable profiles |
| Relabel needed | yes, after being disabled | **never** — no labels exist |
| Learning curve | steep | gentle |
| Granularity | very fine | coarser |
| A moved file | **keeps the old label** — breaks | **nothing to break** — the path is what matters |

**AppArmor's path-based model is its strength and its weakness.** No relabelling, no `restorecon`, no surprises after `mv` — but a hard link or a bind mount to the same file under a different path escapes the rule, which labels would have caught.

**Only programs with a profile are confined.** Everything else runs unrestricted, which is a very different default from SELinux's "everything has a type".

## Status and modes

```bash
sudo apt install -y apparmor apparmor-utils apparmor-profiles

sudo aa-status
#   apparmor module is loaded.
#   42 profiles are loaded.
#   38 profiles are in enforce mode.
#      /usr/sbin/sshd
#      /usr/sbin/named
#   4 profiles are in complain mode.
#      /usr/sbin/mysqld
#   12 processes have profiles defined.
#   10 processes are in enforce mode.

sudo aa-enabled
#   Yes
sudo apparmor_status
cat /sys/module/apparmor/parameters/enabled
```

| Mode | Behaviour | SELinux equivalent |
| --- | --- | --- |
| **`enforce`** | violations are **blocked and logged** | Enforcing |
| **`complain`** | violations are **logged only** | Permissive |
| `unconfined` | no profile applies | no type |
| `disabled` | the profile is loaded but inactive | — |

**AppArmor's modes are per profile, not system-wide.** You can put one misbehaving service in complain mode while everything else stays enforcing — something SELinux can only do with `semanage permissive`.

```bash
sudo aa-complain /usr/sbin/mysqld          # one profile to complain mode
sudo aa-enforce  /usr/sbin/mysqld          # back to enforce
sudo aa-disable  /usr/sbin/mysqld          # unload it entirely
sudo aa-audit    /usr/sbin/mysqld          # log even allowed accesses

sudo aa-complain /etc/apparmor.d/*         # everything to complain - diagnostic only
sudo aa-enforce  /etc/apparmor.d/*
```

```bash
# System-wide
sudo systemctl stop apparmor
sudo systemctl disable apparmor
sudo aa-teardown                           # unload all profiles now

# At boot
sudo sed -i 's/GRUB_CMDLINE_LINUX="/GRUB_CMDLINE_LINUX="apparmor=0 /' /etc/default/grub
sudo update-grub
```

SELinux's permissive equivalent per-domain, for comparison:

```bash
sudo semanage permissive -a httpd_t        # just httpd_t permissive
sudo semanage permissive -l
sudo semanage permissive -d httpd_t
```

## Profiles

Profiles live in `/etc/apparmor.d/`, named after the binary's path with `/` replaced by `.`.

```bash
ls /etc/apparmor.d/
#   usr.sbin.sshd  usr.sbin.named  usr.bin.firefox  tunables/  abstractions/

sudo cat /etc/apparmor.d/usr.sbin.nginx
```

```
#include <tunables/global>

/usr/sbin/nginx flags=(attach_disconnected) {
  #include <abstractions/base>
  #include <abstractions/nameservice>
  #include <abstractions/openssl>

  capability dac_override,
  capability net_bind_service,
  capability setgid,
  capability setuid,

  /usr/sbin/nginx           mr,
  /etc/nginx/**             r,
  /var/log/nginx/*.log      w,
  /var/www/**               r,
  /var/lib/nginx/**         rw,
  /run/nginx.pid            rw,

  network inet stream,
  network inet6 stream,

  deny /etc/shadow          r,
}
```

| Permission | Means |
| --- | --- |
| `r` | read |
| `w` | write |
| `a` | append only |
| `m` | memory map as executable |
| `k` | lock |
| `l` | link |
| `x` | execute (with a modifier: `ix`, `px`, `ux`, `cx`) |
| `ix` | execute, **inheriting this profile** |
| `px` | execute under **its own** profile; fail if none |
| `Px` | the same, with environment scrubbing |
| `ux` | execute **unconfined** — a hole, use sparingly |
| `cx` | execute under a child profile |

| Path syntax | Matches |
| --- | --- |
| `/etc/nginx/nginx.conf` | that exact file |
| `/etc/nginx/*` | files directly inside |
| **`/etc/nginx/**`** | **everything underneath, recursively** |
| `/var/log/*.log` | a glob |
| `/home/*/public_html/**` | one wildcard segment, then recursive |
| `@{HOME}/.config/**` | using a tunable variable |

**`*` is one level, `**` is recursive.** This is the most common profile-writing mistake, and the symptom is a denial for a file two directories deep.

## Writing and updating profiles

```bash
# Generate a profile by watching a program run
sudo aa-genprof /usr/local/bin/myapp
#   ... run the program in another terminal, exercise every feature ...
#   ... then press S to scan the log, and answer the prompts ...

# Update an existing profile from logged denials
sudo aa-logprof
#   ... interactive: Allow / Deny / Glob / New for each denial ...

# Reload one profile
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx

# Check syntax without loading
sudo apparmor_parser -Q /etc/apparmor.d/usr.sbin.nginx

# Reload everything
sudo systemctl reload apparmor
```

**`aa-genprof` then `aa-logprof` is the standard workflow**, and it is considerably friendlier than SELinux's `audit2allow`: it asks you about each access in turn and offers to generalise paths into globs.

```bash
# Local overrides, so package updates do not overwrite your changes
sudo mkdir -p /etc/apparmor.d/local
sudo tee -a /etc/apparmor.d/local/usr.sbin.nginx >/dev/null <<'EOF'
/web/** r,
/web/uploads/** rw,
EOF
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx
```

**Put your additions in `/etc/apparmor.d/local/`**, not in the shipped profile. The main profile `#include`s the local file, and package updates leave it alone — the same discipline as `/etc/firewalld/services/` versus `/usr/lib/firewalld/services/`.

## Troubleshooting

```bash
sudo aa-status
sudo dmesg | grep -i apparmor
sudo journalctl -k | grep -i apparmor
sudo grep -i 'apparmor="DENIED"' /var/log/syslog | tail
sudo grep audit /var/log/kern.log | grep apparmor

# With auditd installed
sudo ausearch -m avc -ts recent
```

A denial looks like this:

```
apparmor="DENIED" operation="open" profile="/usr/sbin/nginx"
  name="/web/index.html" pid=1234 comm="nginx"
  requested_mask="r" denied_mask="r" fsuid=33 ouid=0
```

| Field | Means |
| --- | --- |
| `profile=` | which profile blocked it |
| `name=` | **the path that was refused** |
| `requested_mask=` | what the program wanted |
| `denied_mask=` | what it did not get |
| `operation=` | open, exec, mknod, capable, ... |

**AppArmor denials name the path directly**, which makes them easier to act on than an SELinux AVC — you can see exactly which rule is missing.

```bash
# The fix, for the denial above
sudo tee -a /etc/apparmor.d/local/usr.sbin.nginx >/dev/null <<'EOF'
/web/** r,
EOF
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx
sudo systemctl reload nginx
```

| Symptom | Cause |
| --- | --- |
| A service cannot read a non-default path | no rule for that path |
| Works after `aa-complain` | confirms AppArmor is the cause |
| Rule added, still denied | profile not reloaded, or `*` where `**` was needed |
| Changes lost after an update | edited the shipped profile instead of `local/` |
| A program is unconfined | it has no profile — that is normal |
| `aa-genprof: command not found` | install `apparmor-utils` |

## A complete worked task

"nginx serves from `/web` on Ubuntu and returns 403."

```bash
# 1. Confirm AppArmor is the cause
sudo grep 'apparmor="DENIED"' /var/log/syslog | tail -2
#   apparmor="DENIED" operation="open" profile="/usr/sbin/nginx"
#   name="/web/index.html" requested_mask="r" denied_mask="r"

# 2. Prove it by relaxing just this profile
sudo aa-complain /usr/sbin/nginx
sudo systemctl reload nginx
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost/
#   200     <- confirmed

# 3. Fix it properly, in the local override
sudo mkdir -p /etc/apparmor.d/local
sudo tee -a /etc/apparmor.d/local/usr.sbin.nginx >/dev/null <<'EOF'
/web/ r,
/web/** r,
EOF

# 4. Validate, then load
sudo apparmor_parser -Q /etc/apparmor.d/usr.sbin.nginx && echo "syntax OK"
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx

# 5. Back to enforce, and verify
sudo aa-enforce /usr/sbin/nginx
sudo aa-status | grep -A2 'enforce mode' | head
sudo systemctl reload nginx
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost/
#   200

# 6. Confirm no new denials
sudo grep 'apparmor="DENIED"' /var/log/syslog | tail -1
```

Note both `/web/ r,` and `/web/** r,` — the first grants access to the directory itself, the second to its contents. Omitting the first produces a denial on the directory that is easy to miss.

## Quick reference

```bash
sudo aa-status                                    # what is loaded and in which mode
sudo aa-complain /path/to/binary                  # one profile to complain
sudo aa-enforce /path/to/binary                   # back to enforce
sudo aa-genprof /path/to/binary                   # build a new profile
sudo aa-logprof                                   # update profiles from denials
sudo apparmor_parser -r /etc/apparmor.d/PROFILE   # reload one
sudo apparmor_parser -Q /etc/apparmor.d/PROFILE   # syntax check
sudo grep 'apparmor="DENIED"' /var/log/syslog     # denials
sudo aa-unconfined                                # listening processes with no profile
```

**`aa-unconfined` is worth running on any Ubuntu server.** It lists every process holding an open port that has no AppArmor profile — in other words, your unprotected attack surface.

## Exam traps

1. **Editing the shipped profile** instead of `/etc/apparmor.d/local/`.
2. **Forgetting `apparmor_parser -r`** after a change.
3. **`*` where `**` was needed.**
4. **Granting the file but not the directory** (`/web/** r,` without `/web/ r,`).
5. **Leaving a profile in complain mode** after diagnosing.
6. **Expecting AppArmor to confine everything.** Only profiled binaries.
7. **Looking for SELinux tools on Ubuntu**, or AppArmor tools on RHEL.
