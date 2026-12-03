# Identity concepts

## The kernel only knows numbers

The kernel has no idea what "alice" means. Every permission check, every process, every file ownership record uses a **UID** (user ID) and **GID** (group ID), both integers. Names exist purely for humans and are translated by userspace libraries reading `/etc/passwd` and `/etc/group`.

This explains several things that otherwise look strange:

- Delete a user and their files show a bare number in `ls -l`, because the name no longer resolves.
- Two accounts with the same UID are, to the kernel, **the same user** — identical access to everything.
- A file restored from a backup onto a different machine gets whatever name that machine maps the stored UID to, which is how files end up owned by the wrong person after a migration.

```bash
id                        # your own identity
id alice                  # someone else's
id -u alice               # UID only
id -g alice               # primary GID only
id -G alice               # every GID
id -nG alice              # every group NAME
id -Z                     # SELinux context (RHEL)

whoami                    # effective username
logname                   # who you originally logged in as
groups alice
getent passwd alice       # works for local AND directory accounts
getent group devs
```

**Use `getent`, not `grep`, to look up accounts.** `grep alice /etc/passwd` only sees local accounts; `getent passwd alice` consults every source configured in `/etc/nsswitch.conf`, which on a domain-joined machine includes LDAP or Active Directory. On exams and at work this distinction matters.

## UID ranges and what they mean

| Range | Purpose |
| --- | --- |
| `0` | **root** — any account with UID 0 is root, whatever it is called |
| `1`–`200` | statically allocated system accounts (RHEL) |
| `201`–`999` | dynamically allocated system/service accounts |
| `1000`+ | ordinary users (both families) |
| `65534` | `nobody` / `nfsnobody` — the unprivileged fallback |

The boundaries are set in `/etc/login.defs`:

```bash
grep -E '^(UID_MIN|UID_MAX|GID_MIN|GID_MAX|SYS_UID)' /etc/login.defs
```

```bash
# Every ordinary user account
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd

# Any account with root privileges - a security check worth running
awk -F: '$3 == 0 {print $1}' /etc/passwd

# Duplicate UIDs - a real misconfiguration
cut -d: -f3 /etc/passwd | sort -n | uniq -d
```

That middle command should print exactly one line: `root`. Anything else is a backdoor.

## `/etc/passwd` — seven fields

World-readable, despite the name. The password itself has not lived here since the 1980s.

```
alice:x:1001:1001:Alice Chen,Room 4,x1234:/home/alice:/bin/bash
  1   2  3    4            5                  6          7
```

| # | Field | Notes |
| --- | --- | --- |
| 1 | username | up to 32 characters, no colon |
| 2 | password placeholder | `x` means "see `/etc/shadow`" |
| 3 | **UID** |  |
| 4 | **primary GID** | one group, and only one |
| 5 | GECOS / comment | full name and contact fields, comma separated |
| 6 | home directory | need not exist |
| 7 | **login shell** | `/sbin/nologin` or `/bin/false` to deny interactive login |

**Field 7 is a security control, not a preference.** Setting it to `/sbin/nologin` prevents interactive login while still allowing the account to own files and run services. `/sbin/nologin` prints a polite message and exits; `/bin/false` exits silently.

```bash
getent passwd alice | cut -d: -f7
chsh -s /bin/zsh alice                  # change your own, or another's as root
sudo usermod -s /sbin/nologin svcuser   # lock out interactive login
cat /etc/shells                         # shells chsh will accept
```

## `/etc/shadow` — nine fields

Mode `0000` or `0640`, readable only by root. This is where the password hash and all ageing policy live.

```
alice:$6$xyz...$abc...:19700:0:90:7:14:20000:
  1          2          3  4 5  6  7   8   9
```

| # | Field | Meaning |
| --- | --- | --- |
| 1 | username |  |
| 2 | **password hash** | see below |
| 3 | last change | days since 1 Jan 1970 |
| 4 | **minimum** days before it may be changed again |  |
| 5 | **maximum** days it stays valid |  |
| 6 | **warning** days before expiry |  |
| 7 | **inactive** days after expiry before the account is disabled |  |
| 8 | **expiry date** of the account, in days since epoch |  |
| 9 | reserved |  |

The hash field encodes the algorithm:

| Prefix | Algorithm |
| --- | --- |
| `$1$` | MD5 — obsolete |
| `$5$` | SHA-256 |
| `$6$` | SHA-512 — the common default |
| `$y$` | yescrypt — the default on recent Debian/Ubuntu |
| `!` or `!!` prefix | **locked** — the hash is intact but unusable |
| `*` | no password ever set; login by password impossible |
| *(empty)* | **no password required** — a serious finding |

```bash
sudo getent shadow alice
sudo awk -F: '$2 == "" {print $1": NO PASSWORD"}' /etc/shadow
sudo awk -F: '$2 ~ /^[!*]/ {print $1": locked"}' /etc/shadow
sudo chage -l alice                      # the readable version of fields 3-8
```

`chage -l` converts the day-counts into dates, which is how you should ever read this file.

## `/etc/group` and `/etc/gshadow`

```
devs:x:1005:alice,bob,carol
  1  2  3          4
```

| # | Field |
| --- | --- |
| 1 | group name |
| 2 | password placeholder (`x`) |
| 3 | **GID** |
| 4 | **supplementary** members, comma separated |

**Field 4 lists only supplementary members.** A user whose *primary* group is `devs` does **not** appear there, which is why `grep devs /etc/group` can look empty while `id` shows the membership. Always check with `id`, never by reading the file.

```bash
getent group devs
id -nG alice                                    # every group, primary included
getent group | awk -F: '$4 ~ /(^|,)alice(,|$)/ {print $1}'   # supplementary only
```

`/etc/gshadow` holds group passwords (almost never used) and the list of group administrators set by `gpasswd -A`.

## How a login actually works

Understanding the sequence makes every later troubleshooting step obvious:

1. `login`, `sshd` or `gdm` collects a username and credential.
2. **PAM** runs the stack for that service: `auth` checks the credential, `account` checks validity and expiry, `password` would handle a change, `session` sets up the environment.
3. On success, the process sets the **GID**, then the **supplementary groups**, then the **UID** — in that order, because dropping privilege first would make the rest impossible.
4. The home directory from field 6 becomes the working directory.
5. The shell from field 7 is executed.
6. The shell reads its startup files — which ones depends on whether it is a login shell.
7. The login is recorded in `/var/run/utmp`, `/var/log/wtmp` and `/var/log/lastlog`.

The practical consequence of step 3: **group membership is fixed at login.** Adding a user to a group has no effect on their existing sessions. They must log out and back in, or start a new login session:

```bash
sudo usermod -aG devs alice
id alice                 # shows devs immediately - reads the files
# but in alice's existing shell:
id                       # does NOT show devs
newgrp devs              # start a subshell with the new group
# or just log out and back in
```

This single fact accounts for a large share of "I added them to the group and it still does not work" reports.

## Checking the files are consistent

```bash
sudo pwck                 # verify /etc/passwd and /etc/shadow
sudo pwck -r              # read-only check
sudo grpck                # verify /etc/group and /etc/gshadow
sudo vipw                 # edit /etc/passwd with locking
sudo vipw -s              # edit /etc/shadow
sudo vigr                 # edit /etc/group

ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow
# -rw-r--r--. root root  /etc/passwd
# ----------. root root  /etc/shadow      (or -rw-r----- root shadow on Debian)
# -rw-r--r--. root root  /etc/group
# ----------. root root  /etc/gshadow
```

If `/etc/shadow` is world-readable, that is a critical finding — every hash on the system is exposed to offline cracking.

## Exam traps

1. **`grep` instead of `getent`.** Misses directory accounts entirely.
2. **Primary group not listed in `/etc/group`.** Use `id`.
3. **Group changes need a new login.** `newgrp` or re-login.
4. **UID 0 is root** regardless of the name. Check for duplicates.
5. **Field 7 controls login**, not just convenience. `/sbin/nologin` is the lock.
6. **Reading raw day-counts in `/etc/shadow`.** Use `chage -l`.
