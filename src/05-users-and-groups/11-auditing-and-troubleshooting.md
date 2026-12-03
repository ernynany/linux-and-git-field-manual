# Auditing and troubleshooting

## Who is here, and who has been

```bash
who                       # logged in now
w                         # logged in now, and what they are running
who -a                    # everything who knows
users                     # just the names

last                      # login history, newest first, from /var/log/wtmp
last -n 20
last alice
last reboot               # every boot - spot unexpected restarts
last -F                   # full timestamps
last -d                   # with the originating hostname resolved

lastb                     # FAILED logins, from /var/log/btmp - root only
lastb -n 20

lastlog                   # the last login of EVERY account
lastlog -u alice
lastlog -b 90             # accounts not used in 90 days
lastlog -t 7              # accounts used in the last 7 days
```

`lastlog -b 90` is the one to remember for an access review: it lists dormant accounts, which are exactly the ones that should be disabled.

```bash
# Dormant accounts that still have a usable shell
lastlog -b 90 | awk 'NR>1 && $2 != "" {print $1}' | while read -r u; do
  shell=$(getent passwd "$u" | cut -d: -f7)
  case "$shell" in */nologin|*/false) ;; *) echo "$u ($shell)";; esac
done
```

## Where the records live

| File | Holds | Read with |
| --- | --- | --- |
| `/var/run/utmp` | who is logged in **now** | `who`, `w` |
| `/var/log/wtmp` | all logins and logouts | `last` |
| `/var/log/btmp` | **failed** login attempts | `lastb` |
| `/var/log/lastlog` | last login per account | `lastlog` |
| `/var/log/secure` | RHEL authentication log | `grep`, `journalctl` |
| `/var/log/auth.log` | Debian/Ubuntu authentication log | the same |

These are binary files — `cat` produces garbage. Always use the matching tool.

## Authentication events

```bash
# RHEL
sudo grep -E 'sshd|sudo|su:' /var/log/secure | tail -50
# Debian/Ubuntu
sudo grep -E 'sshd|sudo|su:' /var/log/auth.log | tail -50
# Either, and better
sudo journalctl -t sshd -t sudo -t su --since today

# Failed SSH attempts by source address
sudo grep 'Failed password' /var/log/secure | \
  grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -rn | head

# Successful logins, who and from where
sudo grep 'Accepted' /var/log/secure | awk '{print $1, $2, $3, $9, $11}'

# sudo commands run today
sudo journalctl -t sudo --since today | grep COMMAND

# Account management events
sudo grep -E 'useradd|userdel|usermod|groupadd|groupdel|passwd' /var/log/secure
```

## Full audit logging with `auditd`

For anything that must be provable rather than merely observed:

```bash
sudo systemctl status auditd

# Everything one user did
sudo ausearch -ua alice -i
# Authentication events
sudo ausearch -m USER_LOGIN,USER_AUTH -ts today -i
# Account changes
sudo ausearch -m ADD_USER,DEL_USER,ADD_GROUP,DEL_GROUP -i
# Failed authentications
sudo ausearch -m USER_LOGIN -sv no -i

# A summary report
sudo aureport --auth --summary
sudo aureport --failed

# Watch a file for changes
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
sudo auditctl -w /etc/sudoers -p wa -k sudoers_changes
sudo auditctl -l
sudo ausearch -k passwd_changes -i

# Make the rules permanent
sudo tee -a /etc/audit/rules.d/identity.rules >/dev/null <<'EOF'
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/group  -p wa -k group_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /etc/sudoers.d/ -p wa -k sudoers_changes
EOF
sudo augenrules --load
```

The `-i` flag on `ausearch` is essential — it translates UIDs and syscall numbers into names, turning unreadable output into something you can act on. The Security chapter covers `auditd` in full.

## A periodic account review

Worth running monthly, and a realistic exam task:

```bash
#!/usr/bin/env bash
echo '=== Accounts with UID 0 (should be only root) ==='
awk -F: '$3 == 0 {print "  " $1}' /etc/passwd

echo '=== Duplicate UIDs ==='
cut -d: -f3 /etc/passwd | sort -n | uniq -d | sed 's/^/  /'

echo '=== Accounts with no password ==='
sudo awk -F: '$2 == "" {print "  " $1}' /etc/shadow

echo '=== Accounts with a login shell ==='
awk -F: '$3 >= 1000 && $3 < 65534 && $7 !~ /(nologin|false)$/ {print "  " $1, $7}' \
  /etc/passwd

echo '=== Passwords that never expire ==='
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd | while read -r u; do
  max=$(sudo chage -l "$u" 2>/dev/null | awk -F: '/Maximum/ {print $2}' | tr -d ' ')
  [[ "$max" == 99999 ]] && echo "  $u"
done

echo '=== Members of privileged groups ==='
for g in wheel sudo adm docker; do
  m=$(getent group "$g" 2>/dev/null | cut -d: -f4)
  [[ -n "$m" ]] && echo "  $g: $m"
done

echo '=== Dormant accounts (90+ days) ==='
lastlog -b 90 2>/dev/null | awk 'NR>1 {print "  " $1}'

echo '=== Home directories not owned by their user ==='
awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $6}' /etc/passwd | \
  while read -r u h; do
    [[ -d "$h" ]] && [[ "$(stat -c %U "$h")" != "$u" ]] && echo "  $h owned by $(stat -c %U "$h")"
  done

echo '=== sudoers drop-ins with wrong permissions ==='
find /etc/sudoers.d -type f ! -perm 0440 2>/dev/null | sed 's/^/  /'

echo '=== Files with no owner ==='
sudo find / -xdev \( -nouser -o -nogroup \) -ls 2>/dev/null | head
```

## "This user cannot log in"

The fastest diagnostic order. Each step rules out one layer:

```bash
U=alice

# 1. Does the account exist, and where does it come from?
getent passwd "$U"

# 2. Is the shell a real shell?
getent passwd "$U" | cut -d: -f7

# 3. Is the password set, or locked?
sudo passwd -S "$U"

# 4. Is the account or password expired?
sudo chage -l "$U"

# 5. Locked out by repeated failures?
sudo faillock --user "$U" 2>/dev/null

# 6. Is everyone blocked?
ls -l /etc/nologin

# 7. Does the home directory exist and is it theirs?
ls -ld "$(getent passwd "$U" | cut -d: -f6)"

# 8. For SSH keys: permissions must be exact
ls -ld ~"$U"/.ssh ~"$U"/.ssh/authorized_keys

# 9. Is sshd refusing them by configuration?
sudo sshd -T | grep -iE 'allowusers|denyusers|allowgroups|denygroups|permitrootlogin|pubkeyauth|passwordauth'

# 10. What does the log actually say? Usually the answer.
sudo journalctl -t sshd -n 50 --no-pager
```

Step 10 first if you are in a hurry — `sshd` states the reason plainly, and the other nine steps are usually confirming what it already told you.

**The SSH permission rule, which causes more failures than anything else in this list:**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_*
chmod 644 ~/.ssh/*.pub
chown -R "$U:$U" ~"$U"/.ssh
# And on RHEL
sudo restorecon -Rv ~"$U"/.ssh
```

SSH silently ignores keys when the home directory is group-writable or `~/.ssh` is not `700`. The client reports "Permission denied (publickey)" and nothing mentions permissions. `sudo journalctl -t sshd` on the server says "Authentication refused: bad ownership or modes".

## Self-test

1. Create `alice` with a home directory, bash shell, membership of `engineering`, a password that must be changed at first login, and account expiry on 31 March 2027.
2. Allow `%webadmin` to restart `httpd` without a password, and nothing else. Prove both halves.
3. Create `/srv/shared` where `engineering` members can edit each other's files, and prove it with two accounts.
4. Find every account with UID 0, every account with no password, and every account unused for 90 days.
5. Set a system-wide limit of 8192 open files for the `postgres` user, and prove it applies to both a login session and a systemd service.
6. Lock `bob` completely — password, shell, account expiry and SSH keys — and verify he cannot get in by any route.
7. Explain why `usermod -G devs alice` is dangerous and what to write instead.

## Exam traps for the whole chapter

1. `usermod -G` without `-a`.
2. `useradd` without `-m` on Debian/Ubuntu.
3. Editing sudoers without `visudo`.
4. `chage -d 0` not placed last.
5. Testing group membership in an existing session.
6. `limits.conf` not applying to systemd services.
7. Forgetting `restorecon` on a hand-made home directory on RHEL.
8. Using `grep /etc/passwd` where `getent` is required.
9. Not verifying the task as the affected user.
