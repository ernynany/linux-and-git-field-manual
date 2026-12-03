# PAM

**PAM** — Pluggable Authentication Modules — is the framework every program uses to ask "may this person log in?" `login`, `sshd`, `sudo`, `su`, `cron` and display managers all delegate to it, which is why a single PAM change affects all of them at once.

## Why it matters

Password complexity, account lockout after failed attempts, resource limits, home-directory creation at first login, and two-factor authentication are all PAM configuration. None of them live in `sshd_config` or `/etc/login.defs`.

```bash
ls /etc/pam.d/
#   sshd  login  su  sudo  passwd  system-auth  password-auth  crond ...

ldd /usr/sbin/sshd | grep pam         # is this program PAM-aware?
#   libpam.so.0 => /lib64/libpam.so.0
```

## The four module types

Each line in a PAM file belongs to one of four independent **stacks**.

| Type | Answers |
| --- | --- |
| **`auth`** | **is this really them?** — passwords, keys, tokens, biometrics |
| **`account`** | **are they allowed in right now?** — expired account, time of day, source host |
| **`password`** | **rules for changing a password** — complexity, history |
| **`session`** | **what to set up around the session** — home directory, limits, logging, mounts |

```
# /etc/pam.d/example
type      control      module              arguments
auth      required     pam_unix.so         try_first_pass nullok
account   required     pam_unix.so
password  requisite    pam_pwquality.so    retry=3
session   optional     pam_mkhomedir.so    skel=/etc/skel umask=0077
```

**The stacks run independently and in file order.** An `auth` failure does not stop the `session` stack from being evaluated later; each stack is traversed separately when its phase is reached.

## Control flags

| Flag | Behaviour |
| --- | --- |
| **`required`** | must succeed; **on failure, keep going, then fail** (so the attacker cannot tell which module objected) |
| **`requisite`** | must succeed; **on failure, stop immediately** |
| **`sufficient`** | **on success, stop and succeed** (if nothing `required` has already failed) |
| `optional` | result ignored, unless it is the only module |
| `include` | pull in another file's stack of that type |
| `substack` | like `include`, but failures do not skip the rest of the parent |
| `[success=N default=die]` | the explicit form — full control over jumps |

**`required` versus `requisite` is about information leakage.** `required` carries on through the remaining modules before reporting failure, so the timing and the error message do not reveal *which* check failed. `requisite` bails out at once, which is faster but tells an attacker more.

**`sufficient` short-circuits.** `pam_sss.so sufficient` followed by `pam_unix.so` means "try the directory server; if it says yes, we are done; otherwise fall through to local passwords".

## Reading a real stack

```bash
sudo cat /etc/pam.d/sshd
```

```
#%PAM-1.0
auth       substack     password-auth
auth       include      postlogin
account    required     pam_sepermit.so
account    required     pam_nologin.so
account    include      password-auth
password   include      password-auth
session    required     pam_selinux.so close
session    required     pam_loginuid.so
session    required     pam_selinux.so open env_params
session    required     pam_namespace.so
session    optional     pam_keyinit.so force revoke
session    include      password-auth
session    include      postlogin
```

Most of the work is delegated. On RHEL the shared stacks are:

| File | Used by |
| --- | --- |
| **`/etc/pam.d/system-auth`** | local console logins, `su`, `sudo` |
| **`/etc/pam.d/password-auth`** | network logins — **`sshd`** |
| `/etc/pam.d/postlogin` | common post-login session steps |

On Debian and Ubuntu the equivalents are `common-auth`, `common-account`, `common-password` and `common-session`.

**Change the shared file, not the per-service one**, when the rule should apply everywhere. Changing only `/etc/pam.d/sshd` leaves console logins unprotected.

## `authselect` — the RHEL 8+ way

On RHEL, `system-auth` and `password-auth` are **generated files**, and hand edits are overwritten.

```bash
sudo authselect current
#   Profile ID: sssd
#   Enabled features: with-faillock

sudo authselect list                       # available profiles
sudo authselect list-features sssd
sudo authselect select sssd with-faillock with-mkhomedir --force
sudo authselect enable-feature with-faillock
sudo authselect disable-feature with-mkhomedir
sudo authselect check                      # is the configuration consistent?
sudo authselect apply-changes

# To customise beyond the features: make your own profile
sudo authselect create-profile mycustom -b sssd
sudo vi /etc/authselect/custom/mycustom/password-auth
sudo authselect select custom/mycustom --force
```

**Hand-editing `/etc/pam.d/system-auth` on RHEL 8+ is undone by the next `authselect apply-changes`**, often triggered by an unrelated package update. Use `authselect` features, or create a custom profile.

Debian uses `pam-auth-update` for the same job:

```bash
sudo pam-auth-update                       # an interactive menu
sudo pam-auth-update --package
```

## Password quality

```bash
# RHEL / modern Debian: pam_pwquality
sudo cat /etc/security/pwquality.conf
```

```ini
# /etc/security/pwquality.conf
minlen = 12            # minimum length
dcredit = -1           # at least 1 digit    (negative = minimum required)
ucredit = -1           # at least 1 upper case
lcredit = -1           # at least 1 lower case
ocredit = -1           # at least 1 special character
minclass = 3           # at least 3 of the 4 character classes
maxrepeat = 3          # no more than 3 identical consecutive characters
maxsequence = 4        # no long runs like abcde or 12345
gecoscheck = 1         # reject passwords containing the user's real name
dictcheck = 1          # reject dictionary words
usercheck = 1          # reject passwords containing the username
retry = 3              # attempts before giving up
enforce_for_root       # apply to root as well
```

**Negative credit values mean "require at least this many"; positive values mean "each one of these earns a length bonus".** `dcredit = -1` requires a digit; `dcredit = 1` lets a digit count as an extra character towards `minlen`. Almost always you want negatives.

```
# /etc/pam.d/system-auth  (via authselect)
password requisite pam_pwquality.so try_first_pass local_users_only retry=3
password sufficient pam_unix.so sha512 shadow try_first_pass use_authtok remember=5
```

`remember=5` keeps a password history in `/etc/security/opasswd`, preventing reuse of the last five.

```bash
# Test a password against the policy without changing anything
echo 'weakpass' | pwscore
#   Password quality check failed: The password is shorter than 8 characters
echo 'Str0ng!Passphrase42' | pwscore
#   87
```

Ageing is separate, and lives in `chage` and `/etc/login.defs`:

```bash
sudo chage -M 90 -m 7 -W 14 -I 30 alice
sudo chage -l alice
sudo chage -d 0 alice                    # force a change at next login
grep -E '^PASS_(MAX|MIN|WARN)' /etc/login.defs
```

## Account lockout

```bash
# RHEL 8+ / modern: pam_faillock
sudo authselect enable-feature with-faillock
sudo authselect apply-changes
```

```ini
# /etc/security/faillock.conf
deny = 5                 # lock after 5 failures
unlock_time = 900        # auto-unlock after 15 minutes; 0 = never
fail_interval = 900      # the window in which failures count
even_deny_root           # apply to root too
root_unlock_time = 60
audit                    # log the username even if it does not exist
silent                   # do not tell the user they are locked out
```

```bash
sudo faillock                            # show failure counts for all users
sudo faillock --user alice               # for one user
sudo faillock --user alice --reset       # unlock them
```

**`pam_tally2` is removed from RHEL 9 and modern Debian.** If a guide tells you to use it, the guide is out of date; `pam_faillock` is the replacement.

## Limits

```bash
sudo cat /etc/security/limits.conf
ls /etc/security/limits.d/
```

```
# <domain>  <type>  <item>    <value>
*           soft    nofile    4096
*           hard    nofile    65536
@developers soft    nproc     2048
@developers hard    nproc     4096
alice       hard    maxlogins 2
*           hard    core      0           # no core dumps
*           -       memlock   unlimited
```

| Item | Limits |
| --- | --- |
| `nofile` | open file descriptors — the one you will raise |
| `nproc` | processes — the defence against a fork bomb |
| `maxlogins` | concurrent logins |
| `fsize` | file size |
| `core` | core dump size |
| `memlock` | locked memory |
| `cpu` | CPU minutes |

```bash
ulimit -a                                # my current limits
ulimit -n                                # just open files
ulimit -Hn                               # the hard limit
ulimit -n 8192                           # raise the soft limit, up to the hard one
```

**`limits.conf` applies only to PAM sessions, not to systemd services.** A daemon started by systemd ignores it entirely; use `LimitNOFILE=` in the unit, or `DefaultLimitNOFILE=` in `/etc/systemd/system.conf`.

```ini
[Service]
LimitNOFILE=65536
LimitNPROC=4096
```

## Other modules worth knowing

| Module | Does |
| --- | --- |
| `pam_unix.so` | the classic `/etc/shadow` check |
| `pam_sss.so` | SSSD — LDAP, Active Directory, IPA |
| `pam_faillock.so` | lockout after failed attempts |
| `pam_pwquality.so` | password complexity |
| `pam_wheel.so` | restrict `su` to members of `wheel` |
| `pam_access.so` | allow or deny by user, host and tty (`/etc/security/access.conf`) |
| `pam_time.so` | time-of-day restrictions (`/etc/security/time.conf`) |
| `pam_limits.so` | apply `limits.conf` |
| `pam_mkhomedir.so` | create a home directory at first login |
| `pam_nologin.so` | block non-root logins when `/etc/nologin` exists |
| `pam_securetty.so` | restrict root login to listed terminals |
| `pam_listfile.so` | allow or deny from a file of names |
| `pam_google_authenticator.so` | TOTP two-factor |
| `pam_lastlog.so` | report and optionally block inactive accounts |

```
# Restrict su to the wheel group
# /etc/pam.d/su
auth  required  pam_wheel.so use_uid

# Allow logins only from a management network
# /etc/security/access.conf
+ : root : 10.0.0.0/24
+ : @admins : ALL
- : ALL : ALL
```

```
# /etc/pam.d/sshd
account  required  pam_access.so
```

## A complete worked task

"Require 12-character passwords with three character classes, lock accounts for 15 minutes after 5 failures, and create home directories at first login. RHEL 9."

```bash
# 1. Password quality
sudo tee /etc/security/pwquality.conf.d/50-local.conf >/dev/null <<'EOF'
minlen = 12
minclass = 3
dcredit = -1
ucredit = -1
lcredit = -1
maxrepeat = 3
enforce_for_root
EOF

# 2. Lockout
sudo tee /etc/security/faillock.conf >/dev/null <<'EOF'
deny = 5
unlock_time = 900
fail_interval = 900
even_deny_root
audit
EOF

# 3. Enable the features through authselect - NOT by editing system-auth
sudo authselect select sssd with-faillock with-mkhomedir --force
sudo authselect apply-changes
sudo authselect current
#   Profile ID: sssd
#   Enabled features:
#   - with-faillock
#   - with-mkhomedir

# 4. Verify the stack actually contains them
grep -E 'faillock|mkhomedir|pwquality' /etc/pam.d/system-auth /etc/pam.d/password-auth

# 5. Test password quality
echo 'short' | pwscore
#   Password quality check failed: The password is shorter than 12 characters
echo 'Correct-Horse-Battery-9' | pwscore
#   91

# 6. Test lockout - on a TEST account, from a second session
for i in 1 2 3 4 5 6; do
  sshpass -p wrongpass ssh -o StrictHostKeyChecking=no testuser@localhost true 2>/dev/null
done
sudo faillock --user testuser
#   testuser:
#   When          Type  Source  Valid
#   2026-12-01 14:30  RHOST  ::1   V
#   ... 6 entries ...
sudo faillock --user testuser --reset

# 7. Check it is logged
sudo journalctl -t sshd --since "5 min ago" | grep -i faillock
```

**Keep a root session open while testing lockout**, and use a throwaway account. `even_deny_root` with `unlock_time = 0` and no open session means a rescue disk.

## Troubleshooting

```bash
sudo journalctl -t sshd --since "10 min ago"
sudo tail -f /var/log/secure                    # RHEL
sudo tail -f /var/log/auth.log                  # Debian
sudo faillock
sudo authselect check
sudo authselect current
grep -v '^#' /etc/pam.d/system-auth | grep -v '^$'

# A dedicated PAM debug log
echo '*.debug /var/log/pam-debug.log' | sudo tee /etc/rsyslog.d/pam-debug.conf
sudo systemctl restart rsyslog
# then add 'debug' to the module line you are investigating
```

| Symptom | Cause |
| --- | --- |
| Nobody can log in | a syntax error or a wrong module path in a PAM file |
| Password policy ignored | editing the wrong file, or `authselect` overwrote it |
| Lockout not working | `with-faillock` feature not enabled |
| An account locked and will not unlock | `faillock --user X --reset` |
| Limits ignored for a service | systemd services do not read `limits.conf` |
| Change lost after an update | hand-edited a generated file on RHEL |
| `pam_tally2: module not found` | removed; use `pam_faillock` |

**A broken PAM file can lock every account out of the machine, including root.** Before editing:

```bash
# 1. Keep a root session open in another terminal, and do not close it.
# 2. Back up first
sudo cp -a /etc/pam.d /root/pam.d.bak-$(date +%F)
# 3. Test a login in a THIRD session before closing anything.
# Recovery, if it goes wrong: boot with rd.break or init=/bin/bash,
#   mount -o remount,rw /sysroot; chroot /sysroot; restore the backup.
```

## Exam traps

1. **Hand-editing `system-auth` on RHEL 8+** instead of using `authselect`.
2. **Changing `/etc/pam.d/sshd` only**, leaving console logins unprotected.
3. **Using `pam_tally2`**, which no longer exists.
4. **Positive `dcredit`** when you meant to require a digit.
5. **Expecting `limits.conf` to apply to a systemd service.**
6. **Testing lockout with your own account** and locking yourself out.
7. **No open root session** while editing PAM.
8. **Forgetting `authselect apply-changes`.**
