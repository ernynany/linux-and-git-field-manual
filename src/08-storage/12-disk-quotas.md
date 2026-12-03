# Disk quotas

## The concepts

| Term | Means |
| --- | --- |
| **Soft limit** | may be exceeded, but only for the grace period |
| **Hard limit** | an absolute ceiling — writes fail immediately |
| **Grace period** | how long a soft limit may be exceeded before it becomes hard |
| **Block quota** | limits space |
| **Inode quota** | limits the **number of files** |

Inode quotas are the ones people forget and the ones that matter on a shared mail or build server: a user can exhaust a filesystem with millions of empty files while using almost no space.

**Quotas are per filesystem.** A quota on `/home` does nothing about files the user creates in `/tmp` or `/var/tmp`.

## ext4 quotas

```bash
sudo dnf install -y quota          # or: sudo apt install -y quota

# 1. Enable in the mount options
sudo vim /etc/fstab
#   UUID=...  /home  ext4  defaults,usrquota,grpquota  0 2

sudo mount -o remount /home
mount | grep /home                 # confirm usrquota,grpquota appear

# 2. Build the quota database
sudo quotacheck -cugm /home
#   -c create, -u user, -g group, -m do not remount read-only
ls -l /home/aquota.*

# 3. Turn it on
sudo quotaon -v /home
sudo quotaon -a                    # every filesystem with quotas in fstab
```

## XFS quotas — different, and simpler

XFS has quotas built into the filesystem, so there is no database and `quotacheck` does not apply. But the option must be present **at mount time** and cannot be added by remounting:

```bash
sudo vim /etc/fstab
#   UUID=...  /home  xfs  defaults,uquota,gquota  0 2

sudo umount /home && sudo mount /home     # a REMOUNT is not enough
# or reboot

sudo xfs_quota -x -c 'state' /home
```

XFS option names differ from ext4's: `uquota`, `gquota`, `pquota` — not `usrquota`, `grpquota`. Using the ext4 names on XFS fails silently, which is a classic exam trap.

If the filesystem is the root filesystem, you cannot unmount it, so the option goes on the kernel command line instead:

```bash
sudo grubby --update-kernel=ALL --args="rootflags=uquota,gquota"
sudo reboot
```

## Setting limits

```bash
# Interactive - opens $EDITOR with the current values
sudo edquota -u alice
sudo edquota -g developers
sudo edquota -t                       # edit the GRACE PERIODS

# Non-interactive, and what exams expect
sudo setquota -u alice 500M 600M 0 0 /home
#              user  soft hard  soft hard  filesystem
#                    <-blocks->  <-inodes->

sudo setquota -u alice 500M 600M 1000 1200 /home
sudo setquota -g developers 5G 6G 0 0 /home
sudo setquota -t 7days 7days /home    # grace periods

# Copy one user's limits to others - saves a lot of typing
sudo edquota -p alice bob carol dave
```

`edquota -p` is the one to remember for "apply this quota to every user":

```bash
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd | \
  xargs -r sudo edquota -p alice
```

For XFS, the syntax is entirely different:

```bash
sudo xfs_quota -x -c 'limit bsoft=500m bhard=600m alice' /home
sudo xfs_quota -x -c 'limit isoft=1000 ihard=1200 alice' /home
sudo xfs_quota -x -c 'limit -g bsoft=5g bhard=6g developers' /home
sudo xfs_quota -x -c 'timer -bir 7days' /home
```

## Reporting

```bash
# ext4
sudo repquota /home                   # report for one filesystem
sudo repquota -a                      # all
sudo repquota -s /home                # human-readable sizes
sudo repquota -ug /home
quota                                 # your own usage
quota -u alice
quota -s -u alice
sudo warnquota                        # email users who are over

# XFS
sudo xfs_quota -x -c 'report -h' /home
sudo xfs_quota -x -c 'report -h -u' /home
sudo xfs_quota -x -c 'report -h -g' /home
sudo xfs_quota -c 'quota -h alice' /home
sudo xfs_quota -x -c 'state' /home
```

```
                        Block limits                File limits
User            used    soft    hard  grace    used  soft  hard  grace
----------------------------------------------------------------------
alice     --   245M    500M    600M            412  1000  1200
bob       +-   520M    500M    600M  6days     203  1000  1200
```

That `+` in bob's row means he is over his soft limit, with six days of grace left. After that, writes fail as if he had hit the hard limit.

## Project quotas on XFS

Quota by **directory tree** rather than by user — useful for per-project or per-tenant limits:

```bash
# Mount with pquota (mutually exclusive with gquota)
#   UUID=...  /srv  xfs  defaults,pquota  0 2

echo '42:/srv/projectx' | sudo tee -a /etc/projects
echo 'projectx:42'      | sudo tee -a /etc/projid

sudo xfs_quota -x -c 'project -s projectx' /srv
sudo xfs_quota -x -c 'limit -p bsoft=10g bhard=12g projectx' /srv
sudo xfs_quota -x -c 'report -h -p' /srv
```

ext4 supports project quotas too, with `prjquota` in the mount options and the `-P` flag to the quota tools.

## Turning quotas off

```bash
sudo quotaoff -a
sudo quotaoff -v /home
sudo xfs_quota -x -c 'off -ug' /home        # XFS: cannot be re-enabled without unmount

# Then remove the options from fstab and remount
```

## A complete worked task

"Enable user quotas on `/home`. Give `alice` a soft limit of 500 MB and a hard limit of 600 MB, with a 7-day grace period. Prove it works."

```bash
# ext4
sudo sed -i 's|\(/home.*defaults\)|\1,usrquota|' /etc/fstab
sudo mount -o remount /home
sudo quotacheck -cugm /home
sudo quotaon -v /home
sudo setquota -u alice 500M 600M 0 0 /home
sudo setquota -t 7days 7days /home

# Verify
sudo repquota -s /home
sudo quota -s -u alice

# Prove the hard limit actually bites
sudo -u alice dd if=/dev/zero of=/home/alice/big bs=1M count=700
#   dd: error writing '/home/alice/big': Disk quota exceeded
sudo -u alice rm -f /home/alice/big

# Persistence check
grep /home /etc/fstab
sudo systemctl is-enabled quotaon.service 2>/dev/null
```

That `dd` test is the proof, and it is what separates a complete answer from a configured-but-untested one.

## Exam traps

1. **XFS uses `uquota`/`gquota`, ext4 uses `usrquota`/`grpquota`.** The wrong name fails silently.
2. **XFS quota options cannot be added by `remount`.** Unmount and mount, or reboot.
3. **No `quotacheck`** on ext4, so the database does not exist.
4. **No `quotaon`**, so the limits are recorded but not enforced.
5. **Forgetting the `fstab` entry**, so quotas vanish at the next boot.
6. **Setting only block limits** when the task also asked for inode limits.
7. **Not testing with `dd`** as the restricted user.
8. **Expecting a quota on `/home` to limit `/tmp`.** Quotas are per filesystem.
