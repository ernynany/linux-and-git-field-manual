# Passwords, ageing, locking and expiry

## Setting passwords

```bash
passwd                               # change your own
sudo passwd alice                    # change someone else's
sudo passwd -S alice                 # status summary
sudo passwd -S -a                    # every account's status

# Non-interactively - for scripts
echo 'alice:NewPass123' | sudo chpasswd
sudo chpasswd <<< 'alice:NewPass123'

# From a pre-computed hash
HASH=$(openssl passwd -6 'NewPass123')
echo "alice:$HASH" | sudo chpasswd -e
sudo usermod -p "$HASH" alice

# Generate a hash without setting it
openssl passwd -6                    # prompts, prints a SHA-512 hash
mkpasswd -m sha-512                  # Debian: from the whois package
python3 -c 'import crypt,getpass; print(crypt.crypt(getpass.getpass(), crypt.mksalt(crypt.METHOD_SHA512)))'
```

**Never put a plaintext password on a command line.** It is visible in `ps` output to every user on the machine, and it lands in your shell history. Use a pipe, a here-string, or a hash.

Forcing a password change at next login — a very common exam requirement:

```bash
sudo passwd -e alice                 # expire it now
sudo chage -d 0 alice                # the same thing, the other spelling
sudo chage -l alice                  # 'Password must be changed'
```

## Reading `passwd -S`

```bash
sudo passwd -S alice
# alice P 2026-11-01 0 90 7 14
```

| Position | Meaning |
| --- | --- |
| 1 | username |
| 2 | **status**: `P` usable password, `L` locked, `NP` **no password** |
| 3 | date last changed |
| 4 | minimum days |
| 5 | maximum days |
| 6 | warning days |
| 7 | inactive days |

```bash
# Find every account with no password - a critical security check
sudo passwd -S -a | awk '$2 == "NP" {print $1}'
sudo awk -F: '$2 == "" {print $1}' /etc/shadow
```

## Locking and unlocking

```bash
sudo passwd -l alice                 # lock: prefixes the hash with !
sudo passwd -u alice                 # unlock
sudo usermod -L alice                # identical to passwd -l
sudo usermod -U alice                # identical to passwd -u
```

Locking only prefixes the stored hash with `!`, so no password can ever match it. The hash is preserved, which is why unlocking restores the old password exactly.

```bash
sudo grep '^alice:' /etc/shadow | cut -d: -f2 | head -c 10
# $6$abc...          before
# !$6$abc...         after passwd -l
```

**Locking the password does not block every route in.** SSH key authentication and `su` from root both still work. For a complete lockout you need three things:

```bash
sudo usermod -L alice                          # 1. password
sudo usermod -s /sbin/nologin alice            # 2. shell
sudo chage -E 0 alice                          # 3. account expiry

# And if they use SSH keys
sudo mv /home/alice/.ssh/authorized_keys{,.disabled}

# Kill anything they are running now
sudo pkill -u alice
```

This three-step form is the correct answer to "disable this account" on both exams.

A detail worth knowing: `passwd -u` **refuses** to unlock an account that has no password at all, because doing so would leave it passwordless:

```bash
sudo passwd -u svcuser
# passwd: Warning: unlocked password would be empty.
sudo passwd -u -f svcuser            # -f forces it - rarely what you want
```

## `chage` — password ageing

```bash
sudo chage -l alice                  # list the current policy, in dates
```

```
Last password change                                    : Nov 01, 2026
Password expires                                        : Jan 30, 2027
Password inactive                                       : Feb 13, 2027
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 90
Number of days of warning before password expires       : 7
```

| Flag | Sets |
| --- | --- |
| `-m N` | **minimum** days between changes (0 = any time) |
| `-M N` | **maximum** days the password is valid (`99999` = never) |
| `-W N` | **warning** days before expiry |
| `-I N` | **inactive** days after expiry before the account is disabled |
| `-E DATE` | **account** expiry date (`YYYY-MM-DD`, or `-1` for never) |
| `-d DATE` | last-change date; `-d 0` forces a change at next login |
| `-l` | list |

```bash
# A typical corporate policy
sudo chage -m 7 -M 90 -W 14 -I 7 alice

# Force a change at next login
sudo chage -d 0 alice

# A contractor account that expires
sudo chage -E 2027-03-31 alice

# Remove all ageing
sudo chage -m 0 -M 99999 -W 7 -I -1 -E -1 alice

# Interactive, prompting for each field
sudo chage alice
```

**Password expiry and account expiry are different things.** `-M` expires the *password*, and the user is prompted to set a new one at next login. `-E` expires the *account* — the user cannot log in at all, with any credential, including an SSH key.

## Defaults for new accounts

`chage` affects one user. To set the policy for every account created afterwards:

```bash
sudo grep -E '^PASS_' /etc/login.defs
# PASS_MAX_DAYS   99999
# PASS_MIN_DAYS   0
# PASS_WARN_AGE   7

sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/' /etc/login.defs
sudo sed -i 's/^PASS_MIN_DAYS.*/PASS_MIN_DAYS   7/'  /etc/login.defs
sudo sed -i 's/^PASS_WARN_AGE.*/PASS_WARN_AGE   14/' /etc/login.defs

# INACTIVE applies to new accounts too
sudo useradd -D -f 7
```

These apply to **new** accounts only. Existing accounts need `chage` individually:

```bash
# Apply a policy to every ordinary user
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd | \
  xargs -I{} sudo chage -m 7 -M 90 -W 14 {}
```

## Password quality

Complexity rules are enforced by PAM, not by `passwd` itself.

```bash
# RHEL
sudo dnf install -y libpwquality
sudo vim /etc/security/pwquality.conf

# Debian/Ubuntu
sudo apt install -y libpam-pwquality
```

```
# /etc/security/pwquality.conf
minlen = 12
dcredit = -1       # at least 1 digit
ucredit = -1       # at least 1 uppercase
lcredit = -1       # at least 1 lowercase
ocredit = -1       # at least 1 special character
minclass = 3       # at least 3 different character classes
maxrepeat = 3      # no more than 3 identical consecutive characters
difok = 5          # at least 5 characters different from the old one
retry = 3
```

A negative credit means "require at least this many"; a positive one means "give this much length credit for having them". Test without changing anything:

```bash
echo 'short' | pwscore          # prints a score, or the reason it is rejected
echo 'Tr0ub4dor&3xample' | pwscore
```

Preventing password reuse needs `pam_pwhistory`:

```bash
# RHEL: in /etc/pam.d/system-auth
password requisite pam_pwhistory.so remember=5 use_authtok
# The history itself
sudo ls -l /etc/security/opasswd
```

## A complete worked task

"Create `alice` with a password that must be changed at first login, cannot be changed again for 7 days, expires after 90, warns 14 days ahead, and whose account expires at the end of next March."

```bash
sudo useradd -m -s /bin/bash -c 'Alice Chen' alice
echo 'alice:TempPass123!' | sudo chpasswd
sudo chage -m 7 -M 90 -W 14 -E 2027-03-31 alice
sudo chage -d 0 alice               # must be LAST - other chage flags reset it

# Verify
sudo chage -l alice
sudo passwd -S alice
```

**Order matters.** Several `chage` operations rewrite the last-change date, so `-d 0` must come last or the forced change is silently undone. This catches people in exams.

## Exam traps

1. **A plaintext password on the command line** is visible in `ps`. Pipe it to `chpasswd`.
2. **`-M` versus `-E`.** Password expiry versus account expiry.
3. **`chage -d 0` must come last.**
4. **Locking the password leaves SSH keys working.** Three steps for a real lockout.
5. **`/etc/login.defs` only affects new accounts.**
6. **`passwd -u` refuses on a passwordless account.** That refusal is correct behaviour.
7. **`chage -E` takes a date, `chage -I` takes days.** Mixing them up is common.
