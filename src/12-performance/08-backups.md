# Backups

## What a backup actually is

**A copy you have never restored is not a backup; it is a hope.** Everything in this section is organised around that.

| Term | Means |
| --- | --- |
| **RPO** — recovery point objective | how much data you can afford to lose; sets the backup **frequency** |
| **RTO** — recovery time objective | how long you can afford to be down; sets the backup **method** |
| Full | everything, every time |
| Incremental | changes since the **last backup of any kind** — small, slow to restore |
| Differential | changes since the last **full** — larger, faster to restore |
| Snapshot | a point-in-time view **on the same storage** — **not a backup** |
| Replication | a live copy — **not a backup**; it replicates the `rm -rf` too |

**The 3-2-1 rule:** three copies, on two different media, one off-site. A RAID array is one copy. A snapshot is one copy. A replica is one copy.

**Snapshots and replication protect against hardware failure, not against mistakes or ransomware.** Both faithfully reproduce a deletion within seconds.

## `rsync`

```bash
rsync -avh --progress /source/ /dest/           # trailing slash matters
rsync -avh /source /dest/                       # creates /dest/source/

# The flags that matter for a real backup
rsync -aAXHv --numeric-ids --delete \
  --exclude-from=/etc/backup-excludes \
  /source/ /backup/dest/
```

| Flag | Does |
| --- | --- |
| `-a` | archive: recursive, symlinks, permissions, times, group, owner, devices |
| **`-A`** | **POSIX ACLs** |
| **`-X`** | **extended attributes — including SELinux labels** |
| `-H` | preserve hard links |
| `--numeric-ids` | do not map UIDs by name — essential across machines |
| `--delete` | remove files from the destination that are gone from the source |
| `-z` | compress in transit |
| `--partial` | keep partial transfers for resume |
| `--bwlimit=10M` | throttle |
| **`-n` / `--dry-run`** | **show what would happen** |
| `--link-dest=DIR` | **hard-link unchanged files to a previous backup** |

**`-aAX` rather than `-a`.** Plain `-a` loses ACLs and SELinux contexts, and a restored system then fails in ways that take hours to diagnose.

**`--delete` without `--dry-run` first has destroyed a great many backups.** A typo in the source path makes the destination match an empty directory.

```bash
# Over SSH
rsync -aAXz -e 'ssh -p 2222' /data/ backup@host:/backup/data/
rsync -aAXz --rsync-path='sudo rsync' /data/ backup@host:/backup/data/

# Space-efficient snapshots with hard links
rsync -aAX --delete \
  --link-dest=/backup/daily.1 \
  /data/ /backup/daily.0/
#   unchanged files cost one inode, not one copy
```

**`--link-dest` gives you dated full backups for the price of the changes.** Thirty daily "full" backups of a 500 GB dataset that changes 1% a day cost about 650 GB, and each one looks like a complete tree.

```bash
#!/usr/bin/env bash
# rotating-rsync.sh - 7 daily snapshots, hard-linked
set -euo pipefail
readonly SRC=/data/
readonly DEST=/backup
readonly KEEP=7

[[ -d "$SRC" ]] || { echo "no source" >&2; exit 1; }
mkdir -p "$DEST"

# Rotate
[[ -d "$DEST/daily.$KEEP" ]] && rm -rf "$DEST/daily.$KEEP"
for ((i = KEEP - 1; i >= 0; i--)); do
    [[ -d "$DEST/daily.$i" ]] && mv "$DEST/daily.$i" "$DEST/daily.$((i+1))"
done

# New backup, hard-linked against yesterday
rsync -aAXH --delete --numeric-ids \
      --link-dest="$DEST/daily.1" \
      --exclude-from=/etc/backup-excludes \
      "$SRC" "$DEST/daily.0/"

touch "$DEST/daily.0"
du -sh "$DEST"/daily.* | tail -3
```

## `tar`

```bash
# Create, with everything preserved
sudo tar --selinux --acls --xattrs --numeric-owner \
  -czpf /backup/etc-$(date +%F).tar.gz /etc

# Verify - ALWAYS
gzip -t /backup/etc-$(date +%F).tar.gz && echo "archive OK"
tar -tzf /backup/etc-$(date +%F).tar.gz | wc -l

# Extract
sudo tar --selinux --acls --xattrs -xzpf /backup/etc-2026-12-01.tar.gz -C /restore/

# One file out of an archive
tar -xzf backup.tar.gz -C /tmp etc/hosts

# Incremental, with a snapshot file
sudo tar --listed-incremental=/backup/data.snar \
  -czf /backup/data-full.tar.gz /data              # level 0
sudo tar --listed-incremental=/backup/data.snar \
  -czf /backup/data-inc1.tar.gz /data              # level 1 - changes only
```

| Flag | Does |
| --- | --- |
| `-c`/`-x`/`-t` | create / extract / list |
| `-z`/`-j`/`-J` | gzip / bzip2 / xz |
| `-p` | **preserve permissions on extract** |
| **`--selinux --acls --xattrs`** | **preserve labels and ACLs — essential on RHEL** |
| `--numeric-owner` | UIDs, not names — for restoring onto a different system |
| `--exclude=PATTERN` | skip paths |
| `--one-file-system` | do not cross mount points |
| `-C DIR` | change directory first |

**Plain `tar -czf` loses SELinux contexts.** Restoring `/etc` from such an archive onto a RHEL system produces a machine that boots into a mess of denials.

## Modern deduplicating tools

```bash
# restic - encrypted, deduplicating, many backends
sudo dnf install -y restic
export RESTIC_REPOSITORY=/backup/restic
export RESTIC_PASSWORD_FILE=/root/.restic-pass

restic init
restic backup /etc /home /var/www --exclude-file=/etc/backup-excludes
restic snapshots
restic ls latest
restic restore latest --target /restore
restic restore latest --target /restore --include /etc/hosts
restic check --read-data-subset=5%        # VERIFY the repository
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune
restic mount /mnt/restic                  # browse snapshots as a filesystem

# Remote backends
export RESTIC_REPOSITORY=sftp:backup@host:/backup/restic
export RESTIC_REPOSITORY=s3:s3.amazonaws.com/mybucket

# borg - similar, excellent deduplication
borg init --encryption=repokey /backup/borg
borg create --stats --progress /backup/borg::"{hostname}-{now}" /etc /home
borg list /backup/borg
borg extract /backup/borg::hostname-2026-12-01
borg check /backup/borg
borg prune --keep-daily=7 --keep-weekly=4 --keep-monthly=6 /backup/borg
```

**`restic` and `borg` deduplicate at the block level and encrypt client-side**, which makes daily backups cheap and lets you store them somewhere you do not fully trust. Both are a better answer than `tar` for anything ongoing.

**`restic check` and `borg check` are the verification step.** Run them weekly; a corrupted repository you discover during a restore is worse than no backup.

## Databases

```bash
# PostgreSQL
pg_dump -Fc -U postgres mydb > /backup/mydb-$(date +%F).dump
pg_dumpall -U postgres --globals-only > /backup/globals.sql
pg_restore -U postgres -d mydb_new /backup/mydb-2026-12-01.dump
pg_basebackup -D /backup/pgbase -Ft -z -P      # physical, for PITR

# MariaDB / MySQL
mysqldump --single-transaction --routines --triggers --events \
  --all-databases | gzip > /backup/all-$(date +%F).sql.gz
mariabackup --backup --target-dir=/backup/mb --user=root

# Verify a dump by RESTORING it somewhere
createdb -U postgres verify_test
pg_restore -U postgres -d verify_test /backup/mydb-2026-12-01.dump
psql -U postgres -d verify_test -c 'SELECT count(*) FROM important_table;'
dropdb -U postgres verify_test
```

**Never back up a running database by copying its files.** The result is a torn, inconsistent image. Use the engine's dump tool, or snapshot with the filesystem frozen.

**`--single-transaction` for MySQL/MariaDB with InnoDB** gives a consistent dump without locking the whole database.

## LVM and filesystem snapshots

```bash
# Freeze, snapshot, thaw - the consistent way
sudo fsfreeze -f /data
sudo lvcreate -L 10G -s -n data-snap /dev/vg/data
sudo fsfreeze -u /data

sudo mkdir -p /mnt/snap
sudo mount -o ro,nouuid /dev/vg/data-snap /mnt/snap
sudo tar --selinux --acls --xattrs -czf /backup/data.tar.gz -C /mnt/snap .
sudo umount /mnt/snap
sudo lvremove -y /dev/vg/data-snap
```

**`fsfreeze` for the two commands it takes to create the snapshot** turns a crash-consistent copy into a filesystem-consistent one. Unfreeze in the very next command — a frozen filesystem blocks every writer.

See the Storage chapter for LVM snapshots in full, and the Containers chapter for `virsh snapshot --quiesce`.

## What to back up

```bash
# A starting list for a server
/etc                            # configuration
/home                           # user data
/var/www /srv                   # application data
/var/lib/mysql /var/lib/pgsql   # via the DUMP tool, not files
/var/spool/cron                 # crontabs
/root
/usr/local                      # locally installed software
/opt
/etc/systemd/system             # custom units

# And the metadata you will wish you had
rpm -qa --qf '%{NAME}\n' | sort > /backup/packages.txt      # RHEL
dpkg --get-selections > /backup/packages.txt                # Debian
lsblk -f > /backup/disk-layout.txt
vgcfgbackup -f /backup/lvm-%s.vg
semanage export -f /backup/selinux-local.txt
ip addr > /backup/network.txt && nmcli con show > /backup/connections.txt
systemctl list-unit-files --state=enabled > /backup/enabled-units.txt
crontab -l -u root > /backup/root-crontab.txt 2>/dev/null
```

**The package list and the disk layout are what let you rebuild rather than restore.** A full-system restore onto different hardware often fails; a rebuild from a package list plus `/etc` almost always works.

```bash
# Rebuild from the list
sudo dnf install -y $(cat /backup/packages.txt)
sudo xargs -a /backup/packages.txt dpkg --set-selections && sudo apt-get dselect-upgrade
```

## A complete backup job

```bash
#!/usr/bin/env bash
# backup.sh - a verified, rotated, logged backup
set -euo pipefail

readonly REPO=/backup/restic
readonly STAMP=$(date +%F-%H%M)
readonly LOCK=/var/lock/backup.lock
export RESTIC_REPOSITORY="$REPO"
export RESTIC_PASSWORD_FILE=/root/.restic-pass

log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" | tee -a /var/log/backup.log >&2; }
die() { log "FATAL: $*"; exit 1; }

exec 9>"$LOCK"
flock -n 9 || die "another backup is running"
trap 'log "exited with status $?"' EXIT

# 1. Metadata first - small, and the most valuable in a rebuild
log "collecting metadata"
mkdir -p /backup/meta
rpm -qa --qf '%{NAME}\n' 2>/dev/null | sort > /backup/meta/packages.txt || \
  dpkg --get-selections > /backup/meta/packages.txt
lsblk -f > /backup/meta/disks.txt
vgcfgbackup -f '/backup/meta/lvm-%s.vg' >/dev/null 2>&1 || true
semanage export -f /backup/meta/selinux.txt 2>/dev/null || true
systemctl list-unit-files --state=enabled > /backup/meta/units.txt

# 2. Databases, via their own tools
if systemctl is-active --quiet postgresql; then
    log "dumping postgresql"
    sudo -u postgres pg_dumpall --globals-only > /backup/meta/pg-globals.sql
    for db in $(sudo -u postgres psql -At -c \
        "SELECT datname FROM pg_database WHERE NOT datistemplate"); do
        sudo -u postgres pg_dump -Fc "$db" > "/backup/meta/pg-${db}.dump"
    done
fi

# 3. The backup itself
log "backing up"
restic backup /etc /home /srv /root /usr/local /backup/meta \
  --exclude-file=/etc/backup-excludes \
  --tag "auto,$STAMP" \
  --one-file-system

# 4. VERIFY - this is the step that makes it a backup
log "verifying"
restic check --read-data-subset=5% || die "repository check FAILED"

# 5. Prove a restore works, on a sample
log "test restore"
rm -rf /tmp/restore-test && mkdir -p /tmp/restore-test
restic restore latest --target /tmp/restore-test --include /etc/hostname
[[ -f /tmp/restore-test/etc/hostname ]] || die "test restore FAILED"
diff -q /etc/hostname /tmp/restore-test/etc/hostname || die "restored file DIFFERS"
rm -rf /tmp/restore-test

# 6. Retention
log "pruning"
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune

# 7. Report
restic snapshots --last | tail -5 | tee -a /var/log/backup.log
log "completed: $(restic stats --mode raw-data | grep 'Total Size')"
```

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Nightly backup
OnFailure=status-email@%n.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
Nice=19
IOSchedulingClass=idle
Slice=batch.slice
TimeoutStartSec=4h
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Nightly backup at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=1800

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start backup.service        # TEST IT NOW
sudo journalctl -u backup.service -n 50
sudo systemctl enable --now backup.timer
systemctl list-timers backup.timer
```

Steps 4 and 5 are what separate this from a copy job. Every single run verifies the repository and proves a file can be restored byte-for-byte.

## Testing a restore properly

**Schedule a real restore test quarterly**, onto a scratch VM, timed.

```bash
# The drill
# 1. Build a fresh VM of the same OS version
# 2. Install the package list
sudo dnf install -y $(cat /backup/meta/packages.txt)
# 3. Restore /etc and the data
restic restore latest --target / --include /etc --include /srv
# 4. Restore the databases
sudo -u postgres psql < /backup/meta/pg-globals.sql
sudo -u postgres pg_restore -d mydb /backup/meta/pg-mydb.dump
# 5. Restore SELinux customisations and relabel
sudo semanage import -f /backup/meta/selinux.txt
sudo restorecon -Rv /srv /etc
# 6. Start the services and check the application works
# 7. RECORD HOW LONG IT TOOK - that is your real RTO
```

**The number you get in step 7 is your actual recovery time objective**, as opposed to the one in the policy document.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Restored files have wrong SELinux labels | `tar` without `--selinux --xattrs`, or `rsync` without `-X` |
| Restored files owned by the wrong user | no `--numeric-ids`; UIDs differ between machines |
| `rsync --delete` emptied the destination | the source path was wrong; always `--dry-run` first |
| Archive corrupt | never verified; add `gzip -t` or `restic check` |
| Database restore fails | the files were copied while running |
| Backup fills the disk | no retention policy; `restic forget --prune` |
| Backup takes all night and starves everything | no `IOWeight`/`Nice`; put it in a slice |
| Cannot restore — passphrase lost | **the repository is gone**; store it separately |

## Exam traps

1. **`tar` without `--selinux --acls --xattrs`.**
2. **`rsync -a` instead of `-aAX`.**
3. **`--delete` without a dry run.**
4. **Copying a running database's files.**
5. **Never verifying the archive.**
6. **Never testing a restore.**
7. **Keeping the only backup on the same machine, or the same storage.**
8. **Forgetting the metadata** — package list, LVM layout, SELinux customisations.
9. **Storing the encryption passphrase with the backup.**
