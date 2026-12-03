# Partitioning

## GPT or MBR

|  | MBR (msdos) | GPT |
| --- | --- | --- |
| Maximum disk | **2 TiB** | 9.4 ZiB |
| Partitions | 4 primary, or 3 + extended | **128** |
| Table location | first 512 bytes | start **and end** of disk, with a backup |
| Checksums | none | CRC32 on the table |
| Firmware | BIOS, or UEFI in legacy mode | UEFI, and BIOS with a BIOS boot partition |

**Use GPT.** The RHCSA objective says "list, create, and delete partitions on GPT disks" explicitly. MBR is for compatibility with old systems only.

```bash
sudo parted /dev/sdb print       # 'Partition Table: gpt' or 'msdos'
sudo fdisk -l /dev/sdb | grep -i 'disklabel\|type'
```

## `parted` — the one to learn

`parted` handles both GPT and MBR, and its non-interactive form is scriptable and exam-friendly.

```bash
# Non-interactive, which is what you want
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s /dev/sdb mkpart primary xfs 1MiB 2GiB
sudo parted -s /dev/sdb mkpart primary xfs 2GiB 6GiB
sudo parted -s /dev/sdb mkpart primary linux-swap 6GiB 8GiB
sudo parted -s /dev/sdb print

# Use 100% for 'the rest of the disk'
sudo parted -s /dev/sdb mkpart primary xfs 8GiB 100%

# Flags
sudo parted -s /dev/sdb set 1 esp on         # EFI System Partition
sudo parted -s /dev/sdb set 1 boot on
sudo parted -s /dev/sdb set 2 lvm on         # mark as an LVM physical volume
sudo parted -s /dev/sdb set 3 swap on
sudo parted -s /dev/sdb name 1 efi           # GPT partition name

# Remove
sudo parted -s /dev/sdb rm 3

# Check alignment - misaligned partitions are slow on SSDs and RAID
sudo parted /dev/sdb align-check optimal 1
```

**Start at `1MiB`, not at cylinder 0.** Starting at 1 MiB aligns the partition to the underlying erase block on SSDs and the stripe on RAID. `parted` warns if you get it wrong, and `align-check optimal` confirms.

Interactively:

```bash
sudo parted /dev/sdb
(parted) print
(parted) mklabel gpt
(parted) mkpart primary xfs 1MiB 2GiB
(parted) set 1 lvm on
(parted) print free
(parted) unit GiB
(parted) print
(parted) rm 1
(parted) quit
```

`print free` shows the gaps, which is how you find where to put the next partition.

**`parted` writes changes immediately.** There is no "save" step and no undo — unlike `fdisk`. Treat every command as final.

## `fdisk` — interactive, with an undo

`fdisk` supports GPT on current versions, and it buffers changes until you press `w`, which makes it safer for exploration.

```bash
sudo fdisk /dev/sdb
```

| Key | Does |
| --- | --- |
| `m` | help |
| `p` | print the current table |
| `n` | new partition |
| `d` | delete |
| `t` | change the **type code** |
| `l` | list type codes |
| `g` | create a new **GPT** table |
| `o` | create a new **MBR** table |
| `i` | information about a partition |
| `v` | verify |
| **`w`** | **write and exit** |
| **`q`** | **quit, discarding everything** |

**`q` is the escape hatch.** If you have made a mess, press `q` and nothing is written. Nothing happens until `w`.

A full session:

```
sudo fdisk /dev/sdb

Command (m for help): g          # new GPT table
Command (m for help): n          # new partition
Partition number (1-128, default 1): <Enter>
First sector (2048-...): <Enter>
Last sector, +sectors or +size{K,M,G,T,P}: +2G
Command (m for help): t          # set the type
Partition type or alias: 30      # Linux LVM
Command (m for help): p          # review before committing
Command (m for help): w          # write
```

The partition type codes worth knowing:

| GPT alias | Type |
| --- | --- |
| `20` | Linux filesystem (the default) |
| `30` | Linux LVM |
| `19` | Linux swap |
| `1` | EFI System |
| `4` | BIOS boot |
| `29` | Linux RAID |

**The type code is advisory, not enforced.** You can put an XFS filesystem on a partition typed "Linux LVM" and it will work. But tools use it as a hint, `lsblk` reports it, and an exam task that says "create an LVM partition" expects the right type.

## `sgdisk` — scriptable GPT

The best choice for automation:

```bash
sudo sgdisk --zap-all /dev/sdb                    # wipe both GPT copies and MBR
sudo sgdisk -n 1:0:+2G -t 1:8300 -c 1:'data' /dev/sdb
sudo sgdisk -n 2:0:+4G -t 2:8e00 -c 2:'lvm'  /dev/sdb
sudo sgdisk -n 3:0:0   -t 3:8300 /dev/sdb         # 0:0 means 'the rest'
sudo sgdisk -p /dev/sdb

# Backup and restore the table - do this before any risky work
sudo sgdisk --backup=/root/sdb-gpt.bin /dev/sdb
sudo sgdisk --load-backup=/root/sdb-gpt.bin /dev/sdb

# Clone a layout to an identical disk
sudo sgdisk -R /dev/sdc /dev/sdb                  # replicate sdb's table onto sdc
sudo sgdisk -G /dev/sdc                           # then randomise the GUIDs
```

Common `sgdisk` type codes: `8300` Linux filesystem, `8e00` Linux LVM, `8200` swap, `ef00` EFI System, `ef02` BIOS boot, `fd00` Linux RAID.

That `sgdisk -R` then `-G` pair is the correct way to prepare a replacement disk in a RAID array.

## Making the kernel see the change

The kernel caches the partition table. If a partition is in use, it may not reread it:

```bash
sudo partprobe /dev/sdb
sudo partprobe                      # all disks
sudo partx -u /dev/sdb              # update
sudo partx -a /dev/sdb              # add new partitions
sudo blockdev --rereadpt /dev/sdb
lsblk /dev/sdb                      # confirm the kernel sees them
```

```
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot.
```

That message means a partition on the disk is mounted or in use. Unmount everything on it and try again; if you cannot, a reboot is the only route. **Never ignore it** — writing a filesystem to a partition the kernel has wrong is data loss.

## Backing up and wiping

```bash
# Back up the partition table - 10 seconds, saves hours
sudo sfdisk -d /dev/sdb > /root/sdb-parts.txt
sudo sgdisk --backup=/root/sdb-gpt.bin /dev/sdb
sudo dd if=/dev/sdb of=/root/sdb-mbr.bin bs=512 count=1    # MBR only

# Restore
sudo sfdisk /dev/sdb < /root/sdb-parts.txt
sudo sgdisk --load-backup=/root/sdb-gpt.bin /dev/sdb

# Wipe
sudo wipefs -a /dev/sdb1            # remove filesystem signatures
sudo wipefs -a /dev/sdb             # and the partition table
sudo sgdisk --zap-all /dev/sdb
sudo dd if=/dev/zero of=/dev/sdb bs=1M count=10    # the brute-force way
```

**`wipefs -a` is the command to know when `mkfs` refuses** because it found an old signature. It is also how you reuse a disk that was previously in an LVM volume group or RAID array — stale signatures confuse the tools.

```bash
sudo wipefs /dev/sdb                # LIST signatures without removing them
```

## Resizing a partition

```bash
# Grow the last partition into free space
sudo parted /dev/sdb print free
sudo parted -s /dev/sdb resizepart 3 100%
sudo partprobe /dev/sdb

# Then grow the filesystem inside it
sudo resize2fs /dev/sdb3                 # ext4
sudo xfs_growfs /mountpoint              # XFS: takes the MOUNT POINT, not the device

# growpart handles the partition arithmetic for you - from cloud-utils-growpart
sudo growpart /dev/sdb 3
```

**The order is always: partition first, filesystem second.** Growing the filesystem before the partition does nothing; growing the partition without growing the filesystem gains you nothing visible.

Shrinking is the reverse and far more dangerous: **filesystem first, then the partition**, and only ext4 can shrink at all.

```bash
# Shrink ext4 - back up first, genuinely
sudo umount /dev/sdb3
sudo e2fsck -f /dev/sdb3
sudo resize2fs /dev/sdb3 10G
sudo parted -s /dev/sdb resizepart 3 <new-end>

# XFS cannot shrink. At all. The only route is backup, mkfs, restore.
```

## A complete worked task

"On `/dev/sdb`, create a GPT table, a 2 GiB XFS partition mounted at `/data`, and a 1 GiB swap partition. Both must survive a reboot."

```bash
# 1. Confirm the target - never skip this
lsblk -f /dev/sdb

# 2. Partition
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s /dev/sdb mkpart primary xfs 1MiB 2GiB
sudo parted -s /dev/sdb mkpart primary linux-swap 2GiB 3GiB
sudo parted -s /dev/sdb set 2 swap on
sudo partprobe /dev/sdb
lsblk /dev/sdb

# 3. Filesystems
sudo mkfs.xfs -L data /dev/sdb1
sudo mkswap -L swapvol /dev/sdb2

# 4. Mount point and fstab, by UUID
sudo mkdir -p /data
DUUID=$(sudo blkid -s UUID -o value /dev/sdb1)
SUUID=$(sudo blkid -s UUID -o value /dev/sdb2)
echo "UUID=$DUUID  /data  xfs   defaults  0 2" | sudo tee -a /etc/fstab
echo "UUID=$SUUID  none   swap  defaults  0 0" | sudo tee -a /etc/fstab

# 5. Verify BEFORE rebooting - this is the step that saves you
sudo findmnt --verify
sudo mount -a                 # must produce no output
sudo swapon -a
sudo systemctl daemon-reload

# 6. Confirm
df -hT /data
swapon --show
lsblk -f /dev/sdb
```

## Exam traps

1. **The wrong device.** `lsblk -f` first.
2. **Forgetting `partprobe`**, so `mkfs` acts on a stale view.
3. **Ignoring "kernel is still using the old partition table".**
4. **Not starting at 1MiB**, giving misaligned partitions.
5. **Device names in `fstab`** instead of UUIDs.
6. **No `mount -a` test** before rebooting.
7. **Trying to shrink XFS.** It cannot be done.
8. **Resizing the filesystem before the partition** when growing.
9. **`parted` writes immediately** — there is no `w` and no `q` to escape with.
