# Filesystems

## Choosing one

|  | ext4 | XFS | Btrfs | VFAT |
| --- | --- | --- | --- | --- |
| Default on | Debian, Ubuntu | **RHEL 7+** | Fedora, SUSE | — |
| Maximum file | 16 TiB | 8 EiB | 16 EiB | **4 GiB** |
| Maximum filesystem | 1 EiB | 8 EiB | 16 EiB | 2 TiB |
| **Grow online** | yes | **yes** | yes | no |
| **Shrink** | **yes** (offline) | **never** | yes | no |
| Snapshots | no | no | **yes** | no |
| Checksums | metadata only | metadata (data with v5) | **data and metadata** | no |
| Best for | general purpose, anything that may shrink | large files, parallel I/O, RHEL | snapshots, subvolumes | **the EFI System Partition**, USB sticks |

**The one difference to burn in: XFS cannot shrink.** Not offline, not with any tool. Plan RHEL logical volume sizes accordingly, because the only way back from an oversized XFS volume is backup, recreate, restore.

VFAT exists for exactly one required purpose on Linux: the EFI System Partition. It has no permissions, no ownership and a 4 GiB file limit.

## Creating

```bash
# ext4
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.ext4 -L mydata /dev/sdb1                 # with a label
sudo mkfs.ext4 -m 1 /dev/sdb1                      # 1% root reserve, not 5%
sudo mkfs.ext4 -b 4096 -I 256 /dev/sdb1            # block and inode size
sudo mkfs.ext4 -N 2000000 /dev/sdb1                # more inodes, for many small files
sudo mkfs.ext4 -E lazy_itable_init=0 /dev/sdb1     # initialise fully now

# XFS
sudo mkfs.xfs /dev/sdb1
sudo mkfs.xfs -L mydata /dev/sdb1
sudo mkfs.xfs -f /dev/sdb1                         # FORCE over an existing filesystem
sudo mkfs.xfs -d su=64k,sw=4 /dev/sdb1             # stripe geometry for RAID
sudo mkfs.xfs -i size=512 /dev/sdb1

# Others
sudo mkfs.vfat -F 32 -n EFI /dev/sdb1
sudo mkfs.btrfs -L mydata /dev/sdb1
sudo mkfs.btrfs -d raid1 -m raid1 /dev/sdb /dev/sdc
sudo mkswap -L swapvol /dev/sdb2

# The generic form
sudo mkfs -t ext4 -L mydata /dev/sdb1
```

**`mkfs` destroys everything on the device, immediately, with no confirmation.** It refuses only if it detects an existing filesystem signature — and `-f` overrides even that. Check the device name twice.

```bash
# The read-only twin, always
lsblk -f /dev/sdb1
sudo blkid /dev/sdb1
sudo wipefs /dev/sdb1          # list signatures; empty output means it is blank
```

Inode exhaustion is worth planning for: a filesystem holding millions of small files (mail spools, caches) can run out of inodes while showing free space. `mkfs.ext4 -N` sets the count at creation, and it cannot be changed afterwards. XFS allocates inodes dynamically and does not have this problem.

## Labels and UUIDs

```bash
# Read
sudo blkid /dev/sdb1
lsblk -f
sudo e2label /dev/sdb1                   # ext4
sudo xfs_admin -l /dev/sdb1              # XFS

# Set a label
sudo e2label /dev/sdb1 mydata            # ext4, online
sudo xfs_admin -L mydata /dev/sdb1       # XFS, must be UNMOUNTED
sudo fatlabel /dev/sdb1 EFI
sudo swaplabel -L swapvol /dev/sdb2

# Change a UUID - needed after cloning a disk, or you get duplicates
sudo tune2fs -U random /dev/sdb1
sudo xfs_admin -U generate /dev/sdb1
sudo tune2fs -U "$(uuidgen)" /dev/sdb1
```

Duplicate UUIDs after cloning a virtual machine cause genuinely confusing boot failures — the system mounts whichever device it found first. Regenerate them on the clone.

## Tuning ext4

```bash
sudo tune2fs -l /dev/sdb1                # everything about the filesystem
sudo tune2fs -l /dev/sdb1 | grep -E 'Block count|Inode count|Reserved|Mount count|Check'

sudo tune2fs -m 1 /dev/sdb1              # root reserve to 1%
sudo tune2fs -c 50 /dev/sdb1             # fsck every 50 mounts
sudo tune2fs -c -1 -i 0 /dev/sdb1        # disable time- and count-based checks
sudo tune2fs -i 30d /dev/sdb1            # check every 30 days
sudo tune2fs -o journal_data_writeback /dev/sdb1
sudo tune2fs -O ^has_journal /dev/sdb1   # remove the journal - rarely wise
sudo tune2fs -e remount-ro /dev/sdb1     # remount read-only on error
```

`tune2fs -e remount-ro` is a good default on data volumes: on a filesystem error the volume goes read-only instead of continuing to write to possibly corrupt structures.

XFS has far fewer knobs by design:

```bash
sudo xfs_info /mountpoint                # geometry
sudo xfs_admin -l -u /dev/sdb1
sudo xfs_spaceman -c 'freesp -s' /mountpoint
```

## Checking and repairing

**Never run a check on a mounted filesystem.** It will report false errors, and a repair will corrupt it.

```bash
# ext4
sudo umount /dev/sdb1
sudo fsck /dev/sdb1
sudo fsck -f /dev/sdb1                   # force, even if it looks clean
sudo e2fsck -f -y /dev/sdb1              # answer yes to everything
sudo e2fsck -n /dev/sdb1                 # read-only check - the safe twin
sudo e2fsck -p /dev/sdb1                 # preen: fix only safe things
sudo e2fsck -c /dev/sdb1                 # also scan for bad blocks
sudo e2fsck -b 32768 /dev/sdb1           # use a BACKUP superblock

# Find the backup superblocks
sudo dumpe2fs /dev/sdb1 | grep -i 'superblock'
sudo mke2fs -n /dev/sdb1                 # -n: show what WOULD be created, including
                                         #     superblock locations. Does not write.

# XFS - different tools entirely
sudo xfs_repair -n /dev/sdb1             # DRY RUN - always do this first
sudo xfs_repair /dev/sdb1
sudo xfs_repair -L /dev/sdb1             # ZERO the log - LAST RESORT, loses data
```

`mke2fs -n` is the trick for recovering a filesystem with a damaged primary superblock: it prints where the backups are without touching anything.

**`xfs_repair -L` destroys the journal and any transactions in it.** Use it only when `xfs_repair` refuses because the log is corrupt and you cannot mount the filesystem to replay it. Try mounting and unmounting first — that replays the log cleanly.

For a filesystem that will not mount:

```bash
# 1. Identify it
sudo blkid /dev/sdb1

# 2. Try a read-only mount first - you may be able to copy data off
sudo mount -o ro /dev/sdb1 /mnt

# 3. Image it before repairing, if the data matters
sudo dd if=/dev/sdb1 of=/backup/sdb1.img bs=4M status=progress
# or, better, skip errors:
sudo ddrescue /dev/sdb1 /backup/sdb1.img /backup/sdb1.log

# 4. Then repair
sudo e2fsck -f /dev/sdb1        # or: sudo xfs_repair /dev/sdb1
```

Recovered fragments land in `lost+found` at the filesystem root, named by inode number.

## Growing and shrinking

```bash
# ext4 - grows online, shrinks OFFLINE
sudo resize2fs /dev/vg/lv                # fill the device
sudo resize2fs /dev/vg/lv 20G            # a specific size
sudo umount /dev/vg/lv
sudo e2fsck -f /dev/vg/lv
sudo resize2fs /dev/vg/lv 10G            # shrink

# XFS - grows online only, and takes the MOUNT POINT
sudo xfs_growfs /data
sudo xfs_growfs -D 5242880 /data         # a size in filesystem blocks
```

**`resize2fs` takes a device; `xfs_growfs` takes a mount point.** Getting this backwards is a classic error, and the message is not obvious.

## Btrfs, briefly

Not on the LFCS or RHCSA objectives (Red Hat removed Btrfs support), but the default on Fedora and SUSE and worth recognising:

```bash
sudo mkfs.btrfs -L data /dev/sdb1
sudo mount /dev/sdb1 /data

sudo btrfs subvolume create /data/projects
sudo btrfs subvolume list /data
sudo btrfs subvolume snapshot /data/projects /data/projects-snap
sudo btrfs subvolume snapshot -r /data/projects /data/projects-ro
sudo btrfs subvolume delete /data/projects-snap

sudo btrfs filesystem df /data
sudo btrfs filesystem usage /data
sudo btrfs filesystem resize +10G /data
sudo btrfs device add /dev/sdc /data
sudo btrfs balance start /data
sudo btrfs scrub start /data             # verify checksums
sudo btrfs scrub status /data
```

## Verifying filesystem work

```bash
lsblk -f /dev/sdb1
sudo blkid /dev/sdb1
sudo mount /dev/sdb1 /mnt && df -hT /mnt && sudo umount /mnt
sudo tune2fs -l /dev/sdb1 | head -20     # ext4
sudo xfs_info /mnt                       # XFS, while mounted
```

## Exam traps

1. **`mkfs` on the wrong device.** No confirmation, no undo.
2. **Running `fsck` on a mounted filesystem.**
3. **`xfs_growfs` with a device path** instead of a mount point.
4. **Trying to shrink XFS.**
5. **`xfs_repair -L`** used too early; try mounting first to replay the log.
6. **Duplicate UUIDs** after cloning a disk or a VM.
7. **ext4 inode exhaustion** — the count is fixed at `mkfs` time.
8. **Not labelling** a filesystem the task asked to be labelled.
