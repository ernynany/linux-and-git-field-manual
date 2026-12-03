# sudo and privilege escalation

## Concepts

| Term | Meaning |
| --- | --- |
| **`sudo`** | run one command as another user, under policy, **logged** |
| **`su`** | become another user entirely — needs **their** password |
| **`su -`** | the same, with a **login shell**: their environment, their `PATH`, their `$HOME` |
| **`sudo -i`** | a root **login** shell |
| **`sudo -s`** | a root shell, keeping your environment |
| **setuid** | a binary that runs as its owner regardless of who starts it |
| **capabilities** | fine-grained slices of root's power, granted to a binary or process |

**Prefer `sudo` to `su`.** `sudo` is per-command, per-user, logged, and does not require handing out the root password at all. `su` requires everyone who needs root to know the same password, which cannot be revoked for one person.

```bash
sudo command                     # as root
sudo -u alice command            # as alice
sudo -i                          # root login shell
sudo -s                          # root shell, my environment
sudo -l                          # WHAT AM I ALLOWED TO DO?
sudo -l -U bob                   # what is bob allowed to do?
sudo -v                          # refresh the timestamp
sudo -k                          # forget the timestamp now
sudo !!                          # re-run the previous command with sudo
sudo -E command                  # preserve my environment (if allowed)
```

**`sudo -l` is the first command to run on an unfamiliar account.** It prints exactly what that user may do, which beats reading `/etc/sudoers` and guessing.

```bash
sudo -l
#   User alice may run the following commands on web01:
#       (ALL) NOPASSWD: /usr/bin/systemctl restart nginx
#       (ALL) /usr/bin/dnf
```

## Editing sudoers

```bash
sudo visudo                              # ALWAYS use visudo
sudo visudo -f /etc/sudoers.d/developers # a drop-in file
sudo visudo -c                           # check syntax of everything
sudo EDITOR=nano visudo
```

**Never edit `/etc/sudoers` with a plain editor.** `visudo` locks the file and, crucially, **refuses to save a file with a syntax error**. A broken sudoers file means nobody can use `sudo`, including you, and recovery requires single-user mode or a rescue disk.

```bash
# Prefer drop-in files to editing the main file
sudo tee /etc/sudoers.d/developers >/dev/null <<'EOF'
%developers ALL=(ALL) /usr/bin/systemctl restart myapp
EOF
sudo chmod 0440 /etc/sudoers.d/developers
sudo visudo -c -f /etc/sudoers.d/developers
```

Files in `/etc/sudoers.d/` must be mode `0440` and **must not contain a dot or a tilde in the name** — `developers.conf` and `developers~` are both ignored, silently.

## The syntax

```
user    host = (runas_user:runas_group)  TAG: command
```

```
root        ALL=(ALL:ALL)       ALL
%wheel      ALL=(ALL)           ALL
%sudo       ALL=(ALL:ALL)       ALL
alice       ALL=(ALL)           NOPASSWD: ALL
bob         web01=(root)        /usr/bin/systemctl restart nginx
%devs       ALL=(ALL)           /usr/bin/dnf, /usr/bin/systemctl
carol       ALL=(postgres)      /usr/bin/psql
```

| Field | Means |
| --- | --- |
| `user` or `%group` | who; `%` prefixes a group, `%#1000` a GID |
| `host` | on which machines — `ALL` unless you share one sudoers across a fleet |
| `(runas_user:runas_group)` | **who they may become**; `(ALL)` means anyone |
| `TAG:` | `NOPASSWD:`, `PASSWD:`, `NOEXEC:`, `SETENV:`, `LOG_INPUT:` |
| `command` | absolute paths, comma separated; `ALL` for everything |

**`wheel` on Red Hat, `sudo` on Debian.** The group that gets full `sudo` by default differs, and adding a user to the wrong one does nothing.

```bash
sudo usermod -aG wheel alice      # RHEL / Fedora / Rocky / Alma
sudo usermod -aG sudo alice       # Debian / Ubuntu
getent group wheel sudo
id alice
```

Remember `-aG`, not `-G`. Without `-a` the user is removed from every other group.

## Useful patterns

```
# Restart one service, no password
%webadmins ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, \
                               /usr/bin/systemctl reload nginx, \
                               /usr/bin/systemctl status nginx

# Run a command as a specific service account
deploy ALL=(appuser) NOPASSWD: /opt/app/bin/deploy.sh

# Read logs without full root
%support ALL=(root) NOPASSWD: /usr/bin/journalctl, /usr/bin/tail /var/log/*

# Allow a command but forbid shell escapes from it
%ops ALL=(ALL) NOEXEC: /usr/bin/less

# Everything EXCEPT a few things - see the warning below
%juniors ALL=(ALL) ALL, !/usr/bin/passwd root, !/usr/bin/visudo

# Ansible's service account
ansible ALL=(ALL) NOPASSWD: ALL
```

**Blocklists (`!command`) do not work.** A user who may run `/usr/bin/vi` can run `:!sh` and get a root shell; a user who may run `/usr/bin/find` can use `-exec`; `less`, `awk`, `tar`, `systemctl` (via its pager) and dozens of others all offer shell escapes. **Allowlist specific commands instead of denying a few.**

```bash
# Commands that give away a root shell if granted
vi vim nano emacs less more man tail -f(with pager) find awk perl python
tar zip ssh scp rsync systemctl journalctl git docker podman nmap
```

`NOEXEC:` blocks the common escapes by preventing the command from executing anything else, and is worth adding whenever you must grant one of these.

## Aliases

```
# Group things to keep rules readable
User_Alias    ADMINS = alice, bob, carol
User_Alias    DEVS = %developers, dave
Host_Alias    WEBSERVERS = web01, web02, web03
Host_Alias    DBSERVERS = 10.0.1.0/24
Runas_Alias   DBA = postgres, mysql
Cmnd_Alias    SERVICES = /usr/bin/systemctl start *, \
                         /usr/bin/systemctl stop *, \
                         /usr/bin/systemctl restart *
Cmnd_Alias    PKGMGMT = /usr/bin/dnf, /usr/bin/rpm
Cmnd_Alias    SHELLS = /bin/sh, /bin/bash, /usr/bin/zsh

ADMINS   ALL           = (ALL) ALL
DEVS     WEBSERVERS    = (ALL) NOPASSWD: SERVICES
%dba     DBSERVERS     = (DBA) ALL
%juniors ALL           = (ALL) PKGMGMT, !SHELLS
```

## Defaults

```
Defaults    env_reset
Defaults    secure_path="/sbin:/bin:/usr/sbin:/usr/bin"
Defaults    timestamp_timeout=15          # minutes before re-prompting; 0 = always
Defaults    passwd_tries=3
Defaults    badpass_message="Nope."
Defaults    logfile="/var/log/sudo.log"
Defaults    log_input, log_output         # record entire sessions
Defaults    requiretty                    # breaks Ansible pipelining - avoid
Defaults    !visiblepw
Defaults    always_set_home
Defaults    mail_badpass
Defaults:alice  timestamp_timeout=0       # per user
Defaults>root   !set_logname
```

| Default | Why it matters |
| --- | --- |
| **`env_reset`** | **clears the environment — stops `LD_PRELOAD` attacks. Keep it on.** |
| **`secure_path`** | **the `PATH` used for sudo commands — stops a planted binary in `~/bin`** |
| `timestamp_timeout` | how long before sudo asks again; `0` means every time |
| `log_input, log_output` | full session recording, replayable with `sudoreplay` |
| `requiretty` | **breaks Ansible pipelining**; absent by default on modern systems |

```bash
# Session recording
sudo sudoreplay -l                       # list recorded sessions
sudo sudoreplay <session-id>             # replay one, like a screencast
```

## Logging

```bash
# RHEL
sudo grep sudo /var/log/secure | tail
# Debian/Ubuntu
sudo grep sudo /var/log/auth.log | tail
# Either
sudo journalctl -t sudo --since today
sudo journalctl _COMM=sudo --since "1 hour ago"
```

```
alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx
bob : user NOT in sudoers ; TTY=pts/1 ; PWD=/home/bob ; USER=root ; COMMAND=/bin/bash
```

**`user NOT in sudoers` lines are worth alerting on.** They are either a misconfiguration or someone probing.

## `su` and switching users

```bash
su                               # become root, needs ROOT's password
su -                             # root with a login shell
su - alice                       # become alice with her environment
su -c 'command' alice            # one command as alice
sudo -u alice -i                 # the same, via sudo - no password needed from her

# Lock the root account entirely - the Ubuntu default
sudo passwd -l root
sudo usermod -s /usr/sbin/nologin root     # harsher; can complicate recovery
sudo passwd -u root                        # unlock
```

**Locking the root password and using `sudo` exclusively is the modern default**, and it is what Ubuntu ships. It means there is no shared secret to leak, and every privileged action is attributable to a named person.

## setuid and capabilities

```bash
# Find setuid and setgid binaries - audit these
sudo find / -xdev -perm -4000 -type f -exec ls -l {} \; 2>/dev/null
sudo find / -xdev -perm -2000 -type f -exec ls -l {} \; 2>/dev/null

# Remove setuid from something that does not need it
sudo chmod u-s /usr/bin/something

# Capabilities: a much finer-grained alternative
getcap -r / 2>/dev/null
#   /usr/bin/ping cap_net_raw=ep
sudo setcap cap_net_bind_service=+ep /usr/local/bin/myserver   # bind port 80 as non-root
sudo setcap -r /usr/local/bin/myserver                         # remove
capsh --print                                                  # my capabilities
```

| Capability | Grants |
| --- | --- |
| `cap_net_bind_service` | bind ports below 1024 |
| `cap_net_raw` | raw sockets — what `ping` needs |
| `cap_net_admin` | network configuration |
| `cap_sys_time` | set the clock |
| `cap_dac_override` | **bypass all file permission checks — effectively root** |
| `cap_sys_admin` | **a huge grab bag — effectively root** |

**`setcap cap_net_bind_service` is the right way to let a service bind port 80 without running as root.** systemd does the same thing with `AmbientCapabilities=CAP_NET_BIND_SERVICE` in the unit file, which is cleaner still.

```ini
# /etc/systemd/system/myapp.service
[Service]
User=myapp
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
```

## A complete worked task

"Members of `webadmins` may restart and check nginx without a password, and nothing else. Verify."

```bash
# 1. The group
sudo groupadd -f webadmins
sudo usermod -aG webadmins alice

# 2. The rule, in a drop-in, written with visudo
sudo visudo -f /etc/sudoers.d/webadmins
```

```
Cmnd_Alias NGINX_CTL = /usr/bin/systemctl restart nginx, \
                       /usr/bin/systemctl reload nginx, \
                       /usr/bin/systemctl status nginx, \
                       /usr/bin/systemctl is-active nginx

%webadmins ALL=(root) NOPASSWD: NGINX_CTL
```

```bash
# 3. Permissions and syntax
sudo chmod 0440 /etc/sudoers.d/webadmins
sudo visudo -c
#   /etc/sudoers.d/webadmins: parsed OK

# 4. Verify as the user - the step that proves it
sudo -l -U alice
#   User alice may run the following commands on web01:
#       (root) NOPASSWD: /usr/bin/systemctl restart nginx, ...

su - alice -c 'sudo systemctl restart nginx'      # should work, no password
su - alice -c 'sudo systemctl restart sshd'       # should be REFUSED
#   Sorry, user alice is not allowed to execute '/usr/bin/systemctl restart sshd'
su - alice -c 'sudo -i'                           # should be REFUSED

# 5. Confirm it is logged
sudo journalctl -t sudo --since "5 min ago" | tail -3
```

Step 4 is where most people stop too early. Testing that the **allowed** command works proves nothing about whether the rule is too broad; test a **forbidden** command too.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `user is not in the sudoers file` | not in `wheel`/`sudo`, or no rule |
| In the group but still denied | the group was added **after** they logged in — log out and back |
| `sudo: command not found` | `secure_path` does not include the directory |
| Drop-in file ignored | wrong mode, or a dot/tilde in the filename |
| Everyone locked out of sudo | a syntax error — boot to single user, or `pkexec visudo` |
| `sudo` asks for a password despite `NOPASSWD` | a later rule overrides it; **the last matching rule wins** |
| Ansible fails with a sudo password prompt | no `NOPASSWD`, or `requiretty` is set |

**The last matching rule wins.** If `%wheel ALL=(ALL) ALL` appears after your `NOPASSWD` line, the password comes back. Order matters, and drop-in files are read in lexical order after the main file.

```bash
# Recovering from a broken sudoers file
# At the GRUB menu: press e, add rd.break or init=/bin/bash, boot
mount -o remount,rw /sysroot
chroot /sysroot
visudo -c
vi /etc/sudoers
# or, if there is a root password:
su -
visudo
# or, on a desktop:
pkexec visudo
```

## Exam traps

1. **Editing sudoers without `visudo`.**
2. **Wrong group:** `wheel` on RHEL, `sudo` on Debian.
3. **`usermod -G` without `-a`.**
4. **A dot in a `/etc/sudoers.d/` filename.**
5. **Mode other than `0440`** on a drop-in.
6. **Relative paths** in a command rule — they must be absolute.
7. **Trying to blocklist with `!`** instead of allowlisting.
8. **Not testing as the actual user**, and not testing a forbidden command.
9. **Forgetting that group membership needs a new login.**
