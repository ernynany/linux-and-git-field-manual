# File integrity and permission auditing

## AIDE

**AIDE** — Advanced Intrusion Detection Environment — takes a cryptographic fingerprint of every file you care about and tells you later what changed. It answers *"has anything on this machine been tampered with?"*

```bash
sudo dnf install -y aide            # RHEL
sudo apt install -y aide            # Debian/Ubuntu

# 1. Build the initial database - do this on a KNOWN GOOD system
sudo aide --init
#   New AIDE database written to /var/lib/aide/aide.db.new.gz

# 2. Activate it
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz

# 3. Check against it, later
sudo aide --check

# 4. After a legitimate change (a package update), re-baseline
sudo aide --update
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
```

```
AIDE found differences between database and filesystem!!

Summary:
  Total number of entries:  48219
  Added entries:            0
  Removed entries:          0
  Changed entries:          2

---------------------------------------------------
Changed entries:
---------------------------------------------------
f   ...    .C... : /usr/bin/sudo
d   =....  .A... : /etc/ssh

---------------------------------------------------
Detailed information about changes:
---------------------------------------------------
File: /usr/bin/sudo
  SHA512   : old  Yk3dF9... 
             new  Pq8xZ2...
```

**`/usr/bin/sudo` with a changed hash and no corresponding package update is an incident.** That is exactly the signal AIDE exists to produce.

```ini
# /etc/aide.conf  (RHEL)  or  /etc/aide/aide.conf  (Debian)
database=file:/var/lib/aide/aide.db.gz
database_out=file:/var/lib/aide/aide.db.new.gz
gzip_dbout=yes

# Rule groups - which attributes to track
NORMAL  = p+i+n+u+g+s+m+c+md5+sha512
DIR     = p+i+n+u+g
PERMS   = p+u+g+acl+selinux+xattrs
LOG     = p+u+g+n+S
STATIC  = p+i+n+u+g+s+m+c+md5+sha512+acl+selinux+xattrs

# What to watch
/boot       STATIC
/bin        STATIC
/sbin       STATIC
/usr/bin    STATIC
/usr/sbin   STATIC
/lib64      STATIC
/etc        PERMS
/etc/ssh    STATIC
/root       STATIC

# What to ignore - a leading ! excludes
!/var/log
!/var/spool
!/var/lib/aide
!/tmp
!/proc
!/sys
!/dev
!/run
!/home/.*/\.cache
```

| Attribute | Tracks |
| --- | --- |
| `p` | permissions |
| `i` | inode |
| `n` | link count |
| `u` / `g` | owner / group |
| `s` | size |
| `m` / `c` / `a` | mtime / ctime / atime |
| `md5`, `sha256`, `sha512` | content hashes |
| `acl`, `selinux`, `xattrs` | extended attributes |
| `S` | **size grows only** — right for log files |

**Use `S` for log directories, not `s`.** A log file that grows is normal; a log file that *shrinks* means someone truncated it, which is what you want to hear about.

```bash
# Schedule it
sudo tee /etc/systemd/system/aide-check.service >/dev/null <<'EOF'
[Unit]
Description=AIDE integrity check
[Service]
Type=oneshot
ExecStart=/usr/sbin/aide --check
Nice=19
IOSchedulingClass=idle
EOF

sudo tee /etc/systemd/system/aide-check.timer >/dev/null <<'EOF'
[Unit]
Description=Daily AIDE check
[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
RandomizedDelaySec=1800
[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now aide-check.timer
sudo systemctl start aide-check.service        # test it now
sudo journalctl -u aide-check.service -n 40
```

**Store the AIDE database off the machine.** An attacker with root can run `aide --update` and make the evidence agree with the tampered system. A copy on read-only media, or on a different host, is what makes the check meaningful.

```bash
sudo cp /var/lib/aide/aide.db.gz /mnt/readonly/aide-$(hostname)-$(date +%F).db.gz
sha256sum /var/lib/aide/aide.db.gz | sudo tee /mnt/readonly/aide.sha256
```

## Verifying packages — the free integrity check

Before installing AIDE, the package manager already knows what every packaged file should look like.

```bash
# RHEL - verify everything, or one package
sudo rpm -Va
sudo rpm -V httpd
sudo rpm -Va --nomtime --nomode --nouser --nogroup | grep -v '^\.\{8\}'

# Which package owns this file, and has it changed?
rpm -qf /usr/bin/sudo
rpm -V sudo
```

```
S.5....T.  c /etc/sudoers
.M.......    /usr/bin/something
missing      /usr/share/doc/thing/README
```

| Character | Means |
| --- | --- |
| `S` | **size differs** |
| `M` | mode differs |
| `5` | **MD5 / content differs** |
| `D` | device major/minor differs |
| `L` | symlink path differs |
| `U` / `G` | owner / group differs |
| `T` | mtime differs |
| `P` | capabilities differ |
| `c` (in column 10) | it is a **config** file — changes are expected |
| `.` | that attribute matches |

**`5` on a binary is the alarming one.** `S.5....T.  c /etc/sudoers` is you editing sudoers; `..5......  /usr/bin/ssh` is not.

```bash
# Debian equivalent
sudo apt install -y debsums
sudo debsums -c                     # files whose checksum fails
sudo debsums -a                     # include config files
sudo debsums -s                     # silent, errors only
dpkg -S /usr/bin/sudo               # which package owns it
```

## Hunting dangerous permissions

```bash
# setuid and setgid binaries - the escalation surface
sudo find / -xdev -perm -4000 -type f -exec ls -lh {} \; 2>/dev/null
sudo find / -xdev -perm -2000 -type f -exec ls -lh {} \; 2>/dev/null
sudo find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -printf '%M %u %g %p\n' 2>/dev/null

# World-writable files and directories
sudo find / -xdev -type f -perm -0002 -printf '%M %u %p\n' 2>/dev/null
sudo find / -xdev -type d -perm -0002 ! -perm -1000 -printf '%M %u %p\n' 2>/dev/null

# Files owned by no existing user or group
sudo find / -xdev \( -nouser -o -nogroup \) -printf '%u %g %p\n' 2>/dev/null

# Unexpectedly permissive home directories
sudo find /home -maxdepth 1 -type d -perm /o+rwx -printf '%M %p\n'

# SSH keys and other secrets that are too readable
sudo find /home /root -name 'id_*' ! -name '*.pub' -perm /g+r,o+r -ls 2>/dev/null
sudo find / -xdev -name '*.pem' -o -name '*.key' 2>/dev/null | \
  xargs -r ls -l 2>/dev/null | awk '$1 !~ /^-rw-------/'

# Files with capabilities - a quieter escalation surface than setuid
sudo getcap -r / 2>/dev/null
```

**A world-writable directory without the sticky bit is a real problem.** Anyone can delete anyone else's files in it. `/tmp` is world-writable *with* the sticky bit (`drwxrwxrwt`), which is why it is safe.

```bash
sudo chmod +t /shared              # add the sticky bit
ls -ld /shared
#   drwxrwxrwt. 2 root root ... /shared
```

**Compare the setuid list against a baseline.** A new setuid binary appearing in `/tmp` or a user's home directory is a backdoor; one appearing in `/usr/bin` after a package update is not.

```bash
# Build a baseline
sudo find / -xdev -perm -4000 -type f 2>/dev/null | sort > /root/setuid.baseline

# Compare later
sudo find / -xdev -perm -4000 -type f 2>/dev/null | sort | \
  diff /root/setuid.baseline - && echo "no change"
```

## Immutable files

```bash
sudo chattr +i /etc/passwd          # IMMUTABLE - even root cannot modify it
lsattr /etc/passwd
#   ----i---------e------- /etc/passwd
sudo chattr -i /etc/passwd          # remove

sudo chattr +a /var/log/important.log   # APPEND ONLY
sudo chattr +A /path                     # do not update atime
lsattr -R /etc | grep -- '-i-'           # find immutable files
```

| Attribute | Effect |
| --- | --- |
| `i` | **immutable** — cannot be modified, deleted, renamed or linked |
| `a` | **append only** — writes may only extend the file |
| `A` | atime is not updated |
| `d` | excluded from `dump` |
| `S` | writes are synchronous |

**`chattr +i` will confuse the next person, including you.** A package update that cannot replace `/etc/passwd` fails with a baffling error. Use it deliberately, document it, and remember `lsattr` when something cannot be modified for no apparent reason.

**`chattr +a` on a log file is genuinely useful** — an attacker can add to it but cannot edit out their traces.

## Finding recently changed files

```bash
# Changed in the last day
sudo find /etc -mtime -1 -type f -ls
sudo find / -xdev -mmin -60 -type f 2>/dev/null | head -50

# ctime is harder to forge than mtime - an attacker can touch -t a file,
# but changing ctime requires changing the clock
sudo find /usr/bin -ctime -7 -type f -ls

# Newer than a reference file
sudo find /etc -newer /etc/hostname -type f -ls

# Everything modified since the last package transaction
sudo rpm -qa --last | head -3
sudo find /usr /etc -xdev -newermt "2026-11-28" -type f 2>/dev/null | head
```

**`ctime` is the more trustworthy timestamp.** `touch -t` resets mtime and atime freely, but ctime updates whenever the inode changes and cannot be set directly.

## A complete worked task

"Establish an integrity baseline on a freshly built server and schedule a daily check."

```bash
# 1. Verify the system is clean BEFORE baselining
sudo rpm -Va --nomtime | grep -v '^\.\{8\}.*c ' | head
#   (only config files should appear)

# 2. Install and tune AIDE
sudo dnf install -y aide
sudo sed -i 's|^!/var/log.*|!/var/log/(?!audit)|' /etc/aide.conf 2>/dev/null || true

# 3. Baseline
sudo aide --init
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
sudo sha256sum /var/lib/aide/aide.db.gz

# 4. Copy the database and its hash somewhere the host cannot write
scp /var/lib/aide/aide.db.gz backup-host:/secure/aide/$(hostname).db.gz

# 5. Setuid baseline too
sudo find / -xdev -perm -4000 -type f 2>/dev/null | sort | \
  sudo tee /root/setuid.baseline >/dev/null

# 6. Schedule (the timer from earlier in this section)
sudo systemctl enable --now aide-check.timer
systemctl list-timers aide-check.timer

# 7. Prove it detects a change
sudo touch /usr/bin/zzz-test && sudo chmod 4755 /usr/bin/zzz-test
sudo aide --check | grep -A3 'Added entries'
#   Added entries:  1
#   f++++++++++++++++: /usr/bin/zzz-test
sudo rm /usr/bin/zzz-test
```

Step 7 is the one to insist on. An integrity tool nobody has ever seen fire is an integrity tool nobody knows is broken.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Every check reports thousands of changes | `/var`, `/tmp` or `/proc` not excluded |
| `Couldn't open file /var/lib/aide/aide.db.gz` | `--init` run but the database never moved into place |
| Changes after every package update | expected — re-baseline with `--update` |
| A check takes an hour | too much included; narrow the rules |
| `chattr: Operation not supported` | the filesystem does not support it (NFS, some overlayfs) |
| Cannot edit a file as root | `lsattr` — it is probably immutable |

## Exam traps

1. **Running `aide --init` and forgetting to move the database into place.**
2. **Baselining a system you have not verified is clean.**
3. **Leaving the database on the machine it protects.**
4. **Using `s` instead of `S`** for log directories, producing daily noise.
5. **Forgetting `lsattr`** when a file cannot be modified as root.
6. **`chattr +i` on something a package update needs to replace.**
7. **Never testing that the check actually fires.**
