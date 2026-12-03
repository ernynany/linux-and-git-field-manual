# sudo and sudoers

## Why `sudo` rather than `su`

|  | `su -` | `sudo` |
| --- | --- | --- |
| Password required | **root's** | **your own** |
| Granularity | all or nothing | per command, per host, per target user |
| Audit trail | a single root session | every command logged with the real user |
| Shared secret | root's password must be shared | nobody needs root's password |

This is why RHEL and Ubuntu both disable direct root login by default and expect you to use `sudo`.

```bash
sudo command                     # run one command as root
sudo -u alice command            # as another user
sudo -g devs command             # as another group
sudo -i                          # a root LOGIN shell: root's environment, cd /root
sudo -s                          # a root shell keeping YOUR environment
sudo -l                          # what am I allowed to run?
sudo -l -U alice                 # what is alice allowed to run?
sudo -v                          # refresh the credential timestamp
sudo -k                          # forget it, so the next sudo re-prompts
sudo -K                          # forget it entirely
sudo !!                          # re-run the previous command with sudo
sudo -E command                  # preserve your environment variables
```

**`sudo -l` is the first thing to run** when you arrive on an unfamiliar machine, and the first thing to check after editing sudoers.

## Editing sudoers — always with `visudo`

```bash
sudo visudo                                  # /etc/sudoers, syntax-checked
sudo visudo -f /etc/sudoers.d/developers     # a drop-in file, also checked
sudo visudo -c                               # check the whole configuration
sudo visudo -c -f /etc/sudoers.d/developers  # check one file
sudo EDITOR=vim visudo                       # choose the editor
```

**`visudo` locks the file and refuses to save a syntax error.** Editing `/etc/sudoers` directly with `vim` and making a typo removes sudo access for everyone, and the only way back is single-user mode or a root shell you still have open. There is no scenario in which editing it directly is correct.

If you do break it and still have a root shell open somewhere, fix it from there. Otherwise, boot to the emergency target — see the Boot & systemd chapter.

## The rule syntax

```
user    host = (runas_user:runas_group)  NOPASSWD:  command_list
```

```
alice   ALL = (ALL:ALL) ALL
```

Read it as: **alice**, on **any host**, may run as **any user and any group**, **any command**.

| Position | Means |
| --- | --- |
| `alice` | a user; `%devs` means a group; `#1001` a UID |
| `ALL` (1st) | on which hosts this rule applies — almost always `ALL` |
| `(ALL:ALL)` | which users:groups they may become |
| `NOPASSWD:` | optional — do not prompt for a password |
| `ALL` (last) | which commands, by **absolute path** |

## The rules you will actually write

```bash
# Full access for a group - this is how the defaults work
%wheel  ALL=(ALL)       ALL          # RHEL
%sudo   ALL=(ALL:ALL)   ALL          # Debian/Ubuntu

# Full access, no password - convenient, and a real risk
%wheel  ALL=(ALL)       NOPASSWD: ALL

# One user, specific commands only
alice   ALL=(ALL) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx

# A group allowed to manage one service without a password
%webadmin ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart httpd, \
                              /usr/bin/systemctl reload httpd

# Run commands as a specific user, not root
deploy  ALL=(www-data) /usr/bin/rsync

# Allow a whole directory of commands
alice   ALL=(ALL) /usr/local/bin/

# Everything except a few dangerous things  - see the warning below
alice   ALL=(ALL) ALL, !/usr/bin/passwd root, !/bin/su
```

**Commands must be absolute paths.** `systemctl` alone matches nothing; `/usr/bin/systemctl` matches.

## Drop-in files are the right way

Do not edit `/etc/sudoers` at all. Put your rules in `/etc/sudoers.d/`:

```bash
sudo visudo -f /etc/sudoers.d/developers
```

```
%developers ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp
```

Three rules govern that directory, and all three are exam traps:

1. **The file must not be world- or group-writable.** `sudo` ignores the whole file silently — and on some versions refuses *all* sudo access.
2. **The filename must not contain a dot or end in `~`.** `@includedir` skips those, so `devs.conf` is silently ignored while `devs` works.
3. **`/etc/sudoers` must still contain the `@includedir` line.**

```bash
sudo chmod 0440 /etc/sudoers.d/developers
sudo chown root:root /etc/sudoers.d/developers
ls -l /etc/sudoers.d/
grep -E '^(@includedir|#includedir)' /etc/sudoers
# @includedir /etc/sudoers.d

# Verify the file is actually being read
sudo visudo -c
sudo -l -U alice
```

That last command is the only real proof. If a rule you wrote does not appear in `sudo -l -U alice`, it is not in effect.

## Aliases

For anything beyond a handful of rules, aliases keep sudoers readable:

```
# Who
User_Alias   ADMINS = alice, bob, carol
User_Alias   WEBADMINS = dave, %webteam

# What they may become
Runas_Alias  DBUSER = postgres, mysql

# Where
Host_Alias   WEBSERVERS = web1, web2, 192.168.1.0/24

# Which commands
Cmnd_Alias   SERVICES = /usr/bin/systemctl start *, /usr/bin/systemctl stop *, \
                        /usr/bin/systemctl restart *, /usr/bin/systemctl status *
Cmnd_Alias   NETWORKING = /usr/sbin/ip, /usr/bin/nmcli, /usr/bin/firewall-cmd
Cmnd_Alias   SOFTWARE = /usr/bin/dnf, /usr/bin/rpm
Cmnd_Alias   DANGEROUS = /bin/su, /usr/bin/passwd root, /usr/bin/visudo

# The rules
ADMINS       ALL = (ALL) ALL, !DANGEROUS
WEBADMINS    WEBSERVERS = (ALL) NOPASSWD: SERVICES
%dba         ALL = (DBUSER) ALL
```

## Defaults

```
Defaults    env_reset
Defaults    secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Defaults    timestamp_timeout=15        # minutes before re-prompting; 0 = always
Defaults    passwd_tries=3
Defaults    logfile="/var/log/sudo.log"
Defaults    requiretty                  # refuse when there is no terminal
Defaults    !visiblepw                  # never allow a visible password
Defaults    always_set_home
Defaults    lecture=once

# Per user or group
Defaults:alice      timestamp_timeout=0
Defaults:%webadmin  !requiretty
Defaults>root       !set_logname
```

**`secure_path` explains a common confusion**: `sudo mycommand` fails while `mycommand` works, because `sudo` replaces your `PATH` with this fixed one. The fix is an absolute path, or `sudo env PATH="$PATH" mycommand`.

`env_reset` similarly clears most environment variables. To pass one through:

```
Defaults    env_keep += "http_proxy https_proxy no_proxy"
```

## The negation trap

This rule looks like it blocks `su`:

```
alice ALL=(ALL) ALL, !/bin/su
```

It does not, in any meaningful sense. alice can run `sudo bash` and then `su`, or `sudo cp /bin/su /tmp/x; sudo /tmp/x`, or `sudo vim` and shell out. **Blacklisting commands in sudoers does not work** — if a user may run any shell, an editor, a package manager, `find`, `awk` or a scripting language, they can become root.

The only sound approach is an allowlist: grant the specific commands needed and nothing else.

```
# Sound
%webadmin ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx

# Not sound, whatever it looks like
%webadmin ALL=(ALL) ALL, !/bin/bash, !/bin/su
```

Watch for wildcards too — `/usr/bin/systemctl restart *` lets a user restart anything, and some commands accept arguments that run arbitrary code.

## Logging

```bash
# RHEL
sudo grep sudo /var/log/secure
# Debian/Ubuntu
sudo grep sudo /var/log/auth.log
# Either
sudo journalctl -t sudo --since today
sudo journalctl _COMM=sudo -n 50

# A dedicated log file
echo 'Defaults logfile="/var/log/sudo.log"' | sudo tee /etc/sudoers.d/logging
sudo chmod 0440 /etc/sudoers.d/logging
```

For high-security environments, `sudo` can record full terminal sessions:

```
Defaults log_output
Defaults!/usr/bin/sudoreplay !log_output
```

```bash
sudo sudoreplay -l                 # list recorded sessions
sudo sudoreplay <session-id>       # replay one
```

## A complete worked task

"Members of `webadmin` may restart and check `httpd` without a password, and nothing else."

```bash
sudo groupadd webadmin
sudo usermod -aG webadmin alice

sudo visudo -f /etc/sudoers.d/webadmin
```

```
Cmnd_Alias HTTPD_CTL = /usr/bin/systemctl restart httpd, \
                       /usr/bin/systemctl status httpd, \
                       /usr/bin/systemctl reload httpd
%webadmin ALL=(root) NOPASSWD: HTTPD_CTL
```

```bash
sudo chmod 0440 /etc/sudoers.d/webadmin
sudo visudo -c
sudo -l -U alice

# Prove it, as alice, in a fresh login session
sudo -u alice -i -- sudo -n systemctl status httpd
sudo -u alice -i -- sudo -n systemctl restart sshd    # should be refused
```

That final negative test — confirming the things that should *not* work are refused — is what distinguishes a complete answer from a half one.

## Exam traps

1. **Editing `/etc/sudoers` without `visudo`.** A typo locks everyone out.
2. **A drop-in file with a dot in its name** is silently ignored.
3. **A world- or group-writable drop-in file** is ignored, and may disable sudo entirely.
4. **Relative command paths** never match.
5. **`secure_path`** causes "command not found" under sudo only.
6. **Blacklisting does not work.** Allowlist instead.
7. **Not verifying with `sudo -l -U <user>`.** It is the only check that proves the rule is live.
8. **`sudo -i` versus `sudo -s`.** The first is a login shell with root's environment; the second keeps yours. Tasks sometimes depend on which.
