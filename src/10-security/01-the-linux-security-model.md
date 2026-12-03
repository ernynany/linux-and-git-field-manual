# The Linux security model

## The layers, and what each one actually stops

| Layer | Question it answers | Stops |
| --- | --- | --- |
| **Firewall** | can this packet reach the port? | remote reconnaissance and unused services |
| **Authentication** (PAM, SSH keys) | is this really who they claim? | password guessing, stolen credentials |
| **Authorisation** (sudo, groups) | may this user do this? | ordinary users escalating |
| **DAC** — file permissions and ACLs | does this user own it, or match the mode? | users reading each other's data |
| **MAC** — SELinux or AppArmor | may this *process type* touch this *object type*? | **a compromised service doing anything beyond its job** |
| **Auditing** (auditd, journald) | what happened, and when? | nothing — but it is how you find out |
| **Integrity** (AIDE, dm-verity) | has anything changed? | undetected tampering |
| **Encryption** (LUKS, TLS, GPG) | can a thief read this? | data at rest and in transit |

**Each layer assumes the ones above it have already failed.** That is the point of defence in depth: SELinux matters precisely because you expect that one day an attacker will be running code as the `apache` user.

## DAC versus MAC

**DAC — discretionary access control** is the classic Unix model. The *owner* of a file decides who may access it, and root bypasses everything.

```bash
ls -l /var/www/html/index.html
#   -rw-r--r--. 1 root root 1024 Dec  1 10:00 index.html
#   ^^^^^^^^^^ mode    ^^^^ ^^^^ owner and group
```

**MAC — mandatory access control** is a system-wide policy that no user, including root, can override by changing a file's ownership. Every process and every file carries a **label**, and the policy says which labels may interact.

```bash
ls -lZ /var/www/html/index.html
#   -rw-r--r--. 1 root root unconfined_u:object_r:httpd_sys_content_t:s0 1024 ... index.html
#                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the SELinux context

ps -eZ | grep httpd
#   system_u:system_r:httpd_t:s0    1234 ? 00:00:01 httpd
#                     ^^^^^^^ the process type
```

The policy allows `httpd_t` to read `httpd_sys_content_t`. It does **not** allow `httpd_t` to read `shadow_t` or `user_home_t`, no matter what the file permissions say.

**That is the whole value proposition.** Compromise Apache and you get a shell running as `httpd_t`. Without SELinux, that shell can read anything mode `644` on the system — `/etc/passwd`, other users' files, configuration containing credentials. With SELinux, it can read web content and almost nothing else.

|  | DAC | MAC |
| --- | --- | --- |
| Who sets policy | the file's owner | the system administrator, centrally |
| Can root bypass it? | **yes** | **no** |
| Granularity | user, group, other | process type to object type |
| Changed with | `chmod`, `chown`, `setfacl` | `semanage`, `setsebool` |
| Shown by | `ls -l` | `ls -lZ` |
| Present on | everything | RHEL (SELinux), Ubuntu (AppArmor) |

**A request must pass both gates.** DAC first, then MAC. A denial can come from either, and the error messages look identical (`Permission denied`), which is why the first question on any mysterious permission problem is "which gate rejected it?"

```bash
# The two-command diagnosis
ls -lZ /path/to/thing             # permissions AND context, together
sudo ausearch -m avc -ts recent   # did SELinux deny something?
```

If `ausearch` shows nothing, it is a DAC problem. If it shows an AVC denial for your path, it is MAC.

## The principle of least privilege

Every decision in this chapter comes back to one question: **what is the smallest set of permissions that lets this work?**

| Instead of | Do |
| --- | --- |
| `chmod 777` | `chmod 750` plus the right group, or an ACL |
| `setenforce 0` | set the right context, or flip one boolean |
| adding a user to `wheel` | a specific `sudoers` rule for the commands they need |
| `PermitRootLogin yes` | keys for a named user, then `sudo` |
| opening a port to `0.0.0.0/0` | a source-restricted rich rule |
| running a service as root | a dedicated system account |
| `no_root_squash` on an NFS export | fix the UIDs |

**`chmod 777` is never the answer.** It is the thing you type when you do not yet know what the real problem is, and it leaves a hole behind long after the real problem is forgotten.

## Identifying your attack surface

```bash
# What is listening, and as whom?
sudo ss -tulpn

# What is running, and as whom?
ps -eo user,pid,comm --sort=user | grep -v '^root' | head -30
systemctl list-units --type=service --state=running

# What can escalate?
sudo find / -xdev -perm -4000 -type f -exec ls -l {} \; 2>/dev/null   # setuid
sudo find / -xdev -perm -2000 -type f -exec ls -l {} \; 2>/dev/null   # setgid
sudo find / -xdev -perm -0002 -type f -not -path '/proc/*' 2>/dev/null # world-writable

# Who can log in?
awk -F: '$7 !~ /nologin|false/ {print $1, $7}' /etc/passwd

# Who can sudo?
sudo grep -rvE '^\s*(#|$)' /etc/sudoers /etc/sudoers.d/
getent group wheel sudo

# What accounts have no password set?
sudo awk -F: '$2 == "" {print $1}' /etc/shadow

# Accounts with UID 0 - there should be exactly one
awk -F: '$3 == 0 {print $1}' /etc/passwd
```

**More than one account with UID 0 is a finding, not a feature.** It is a classic persistence mechanism, and it is invisible in `getent group wheel`.

## A baseline posture check

```bash
#!/usr/bin/env bash
# security-baseline.sh - a quick posture report
set -uo pipefail

check() { printf '%-42s %s\n' "$1" "$2"; }

check "SELinux mode"        "$(getenforce 2>/dev/null || echo 'n/a')"
check "AppArmor"            "$(aa-status --enabled 2>/dev/null && echo enabled || echo 'n/a')"
check "Firewall active"     "$(systemctl is-active firewalld 2>/dev/null \
                                || ufw status 2>/dev/null | head -1 || echo none)"
check "Root SSH login"      "$(sudo sshd -T 2>/dev/null | awk '/^permitrootlogin/{print $2}')"
check "SSH password auth"   "$(sudo sshd -T 2>/dev/null | awk '/^passwordauthentication/{print $2}')"
check "UID 0 accounts"      "$(awk -F: '$3==0{print $1}' /etc/passwd | tr '\n' ' ')"
check "Empty passwords"     "$(sudo awk -F: '$2==""{print $1}' /etc/shadow | wc -l)"
check "World-writable files" "$(sudo find / -xdev -perm -0002 -type f 2>/dev/null | wc -l)"
check "Unowned files"       "$(sudo find / -xdev \( -nouser -o -nogroup \) 2>/dev/null | wc -l)"
check "auditd running"      "$(systemctl is-active auditd 2>/dev/null)"
check "Pending updates"     "$(dnf -q check-update 2>/dev/null | grep -c . \
                                || apt list --upgradable 2>/dev/null | tail -n +2 | wc -l)"
check "Reboot required"     "$( [[ -f /var/run/reboot-required ]] && echo yes \
                                || (needs-restarting -r &>/dev/null && echo no || echo yes) )"
```

```
SELinux mode                               Enforcing
Firewall active                            active
Root SSH login                             no
SSH password auth                          no
UID 0 accounts                             root
Empty passwords                            0
World-writable files                       0
auditd running                             active
```

## What to read next in this chapter

| If you need | Section |
| --- | --- |
| A service is denied and you suspect SELinux | SELinux concepts, then troubleshooting |
| A file in a non-default path is not served | SELinux file contexts |
| A service on a non-standard port will not start | SELinux booleans and ports |
| Ubuntu, not RHEL | AppArmor |
| Giving someone limited root | sudo |
| Password policy, account lockout | PAM |
| "Who deleted that file?" | auditd |
| "Has anything changed on this box?" | AIDE |
| Brute-force attempts in the logs | fail2ban |
| A hardening checklist to work through | System hardening |

## Exam traps

1. **`setenforce 0` to make a task "work".** It fails the task.
2. **Reading `ls -l` and concluding permissions are fine.** Use `ls -lZ`.
3. **Assuming root bypasses SELinux.** It does not.
4. **`chmod 777`** instead of finding the real cause.
5. **Not checking `ausearch -m avc`** before blaming the application.
6. **Forgetting that DAC and MAC are independent** — fixing one does not fix the other.
