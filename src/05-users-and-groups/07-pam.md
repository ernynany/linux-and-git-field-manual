# PAM

## What PAM is for

**Pluggable Authentication Modules** sit between applications and the business of authenticating. `sshd`, `login`, `sudo`, `su`, `gdm` and `cron` do not implement password checking, account expiry or session setup themselves — they ask PAM, and PAM runs a configured stack of modules.

This is why one change to a PAM file can add two-factor authentication to every login method at once, and why one mistake can lock you out of all of them.

```bash
ls /etc/pam.d/                # one file per service
cat /etc/pam.d/sshd
cat /etc/pam.d/sudo
ls /usr/lib64/security/       # the modules themselves (RHEL)
ls /usr/lib/x86_64-linux-gnu/security/   # Debian/Ubuntu
```

## The four module types

Every line in a PAM file begins with one of four **types**, each a separate stack:

| Type | Answers |
| --- | --- |
| `auth` | **Are you who you say you are?** Passwords, keys, tokens, biometrics |
| `account` | **Are you allowed in right now?** Expiry, time of day, source host |
| `password` | **Changing a credential** — quality rules, history |
| `session` | **Setting up and tearing down** — home directory, limits, logging, mounts |

The stacks run independently and in file order.

## Control flags

The second field says what happens when the module succeeds or fails:

| Flag | On failure |
| --- | --- |
| `required` | the stack **fails**, but the remaining modules still run (so an attacker cannot tell which one failed) |
| `requisite` | the stack fails **immediately**, no further modules run |
| `sufficient` | if it **succeeds** and nothing `required` has already failed, the stack succeeds immediately |
| `optional` | ignored, unless it is the only module of its type |
| `include` | pull in another file's stack of this type |
| `substack` | like `include`, but failures do not skip the rest of the parent |
| `[success=1 default=ignore]` | explicit control — what Debian uses by default |

The bracketed form is more precise and increasingly common. `[success=1 default=ignore]` means "on success, skip the next 1 line; otherwise carry on".

## Reading a real stack

```bash
cat /etc/pam.d/sshd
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

Most of the work is delegated to shared files, which is where you make changes that should apply everywhere:

| RHEL | Debian/Ubuntu | Holds |
| --- | --- | --- |
| `/etc/pam.d/system-auth` | `/etc/pam.d/common-auth` | the main auth stack |
| `/etc/pam.d/password-auth` | `/etc/pam.d/common-password` | password changes |
| `/etc/pam.d/postlogin` | `/etc/pam.d/common-session` | session setup |

**On RHEL, `system-auth` and `password-auth` are symlinks managed by `authselect`.** Editing them directly works until the next `authselect apply-changes` overwrites them. Use the tool instead — see below.

## The modules worth knowing

| Module | Does |
| --- | --- |
| `pam_unix.so` | the classic `/etc/shadow` password check |
| `pam_sss.so` | SSSD — LDAP, Active Directory, Kerberos |
| `pam_pwquality.so` | password complexity rules |
| `pam_pwhistory.so` | prevents reuse of recent passwords |
| `pam_faillock.so` | locks an account after repeated failures (RHEL) |
| `pam_tally2.so` | the older equivalent, now removed |
| `pam_limits.so` | applies `/etc/security/limits.conf` |
| `pam_access.so` | allow/deny by user, group, host or terminal |
| `pam_time.so` | allow/deny by time of day |
| `pam_nologin.so` | blocks non-root login when `/etc/nologin` exists |
| `pam_wheel.so` | restricts `su` to members of `wheel` |
| `pam_mkhomedir.so` | creates a home directory on first login |
| `pam_env.so` | reads `/etc/environment` and `/etc/security/pam_env.conf` |
| `pam_lastlog.so` | records and displays the last login |
| `pam_exec.so` | runs an arbitrary command |
| `pam_google_authenticator.so` | TOTP two-factor |

## Common configurations

**Restrict `su` to members of `wheel`:**

```bash
sudo vim /etc/pam.d/su
```

```
auth  required  pam_wheel.so use_uid
```

Uncomment that line and only `wheel` members may `su` at all. On Debian the group is `sudo` unless you pass `group=sudo`.

**Lock an account after failed attempts (RHEL 8+):**

```bash
sudo vim /etc/security/faillock.conf
```

```
deny = 5
unlock_time = 900
fail_interval = 900
even_deny_root
```

```bash
sudo faillock                     # show current failure counts
sudo faillock --user alice        # for one user
sudo faillock --user alice --reset    # clear them
```

On RHEL, enable it through `authselect` rather than editing the stack:

```bash
sudo authselect select sssd with-faillock --force
sudo authselect enable-feature with-faillock
```

**Restrict who may log in at all:**

```bash
# /etc/pam.d/sshd - add near the top of the account stack
account required pam_access.so
```

```bash
# /etc/security/access.conf
+ : root alice bob : ALL
+ : %sysadmin : ALL
+ : alice : 192.168.1.0/24
- : ALL : ALL
```

Rules are read top to bottom and the first match wins, so the catch-all `- : ALL : ALL` must be last.

**Create home directories on first login** — needed for directory accounts:

```
session optional pam_mkhomedir.so skel=/etc/skel umask=0077
```

```bash
# RHEL, the supported way
sudo authselect enable-feature with-mkhomedir
sudo systemctl enable --now oddjobd

# Debian/Ubuntu
sudo pam-auth-update --enable mkhomedir
```

**Time-based restrictions:**

```
# /etc/pam.d/sshd
account required pam_time.so
```

```bash
# /etc/security/time.conf
# service ; terminal ; user ; times
sshd ; * ; contractors ; Wk0800-1800
```

## `authselect` and `pam-auth-update`

Neither family expects you to hand-edit the shared stacks any more.

```bash
# RHEL
authselect current
authselect list                       # available profiles
authselect list-features sssd
sudo authselect select sssd --force
sudo authselect enable-feature with-faillock
sudo authselect apply-changes
sudo authselect check                 # is the configuration consistent?
sudo authselect create-profile custom -b sssd    # a customisable copy

# Debian/Ubuntu
sudo pam-auth-update                  # a menu of available profiles
sudo pam-auth-update --enable mkhomedir
```

## Safety — and this one is not optional

**A broken PAM configuration can lock every account out of the machine, including root.** Before changing any file in `/etc/pam.d/`:

1. **Open a second root session and keep it open.** Do not close it until you have verified the change in a *third* session.
2. Back up the file: `sudo cp -a /etc/pam.d/sshd{,.bak}`.
3. Make the change.
4. Test in a **new** session, never by logging out of your working one.
5. Only then close the safety session.

```bash
# Terminal 1 - keep this open, do not touch it
sudo -i

# Terminal 2 - make the change
sudo cp -a /etc/pam.d/sshd{,.bak}
sudo vim /etc/pam.d/sshd

# Terminal 3 - test
ssh localhost

# If it fails, repair from terminal 1
cp -a /etc/pam.d/sshd.bak /etc/pam.d/sshd
```

If you are already locked out, the recovery is single-user mode — the Boot & systemd chapter covers it.

## Troubleshooting

```bash
# Watch authentication live
sudo journalctl -f -t sshd -t sudo -t su
sudo tail -f /var/log/secure          # RHEL
sudo tail -f /var/log/auth.log        # Debian/Ubuntu

# Is the account locked by faillock?
sudo faillock --user alice

# Is the account itself expired?
sudo chage -l alice

# Is /etc/nologin present? It blocks everyone but root
ls -l /etc/nologin

# Does the configuration even parse?
sudo authselect check                 # RHEL

# Test an authentication stack without logging out
sudo pamtester sshd alice authenticate     # if pamtester is installed
```

A checklist for "this user cannot log in", in the order that finds the cause fastest:

1. `sudo chage -l alice` — account or password expired?
2. `sudo passwd -S alice` — locked, or no password?
3. `getent passwd alice | cut -d: -f7` — is the shell `nologin`?
4. `sudo faillock --user alice` — locked out by failures?
5. `ls /etc/nologin` — is everyone blocked?
6. `ls -ld ~alice ~alice/.ssh` — wrong permissions block SSH keys silently.
7. `sudo journalctl -t sshd -n 50` — the actual reason, usually stated plainly.

## Exam traps

1. **Editing PAM without a second root session open.** The classic way to end an exam early.
2. **Editing `system-auth` on RHEL directly.** `authselect` overwrites it.
3. **Order matters.** `pam_access.so` after the catch-all does nothing.
4. **`sufficient` short-circuits the stack.** A rule placed after one is never reached.
5. **`pam_wheel.so` uses `wheel`**, not `sudo`, unless told otherwise.
6. **`/etc/nologin` blocks all non-root logins** and is easy to forget after maintenance.
