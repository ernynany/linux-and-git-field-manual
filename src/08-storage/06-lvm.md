# LVM

## The three layers

LVM inserts an abstraction between physical devices and filesystems, so storage can be resized, moved and combined without repartitioning.

| Layer | Is | Created with |
| --- | --- | --- |
| **PV** — Physical Volume | a disk or partition handed to LVM | `pvcreate` |
| **VG** — Volume Group | a pool built from one or more PVs | `vgcreate` |
| **LV** — Logical Volume | a slice of the pool, used like a partition | `lvcreate` |
| **PE** — Physical Extent | the allocation unit, 4 MiB by default | — |

The pool is the point: a volume group aggregates several disks, and a logical volume can be grown from anywhere in the pool — including space on a disk added years later.

## Creating the stack

```bash
# 0. Confirm the devices. Every time.
lsblk -f /dev/sdb /dev/sdc

# 1. Physical volumes
sudo pvcreate /dev/sdb1 /dev/sdc1
sudo pvs
sudo pvdisplay

# 2. Volume group
sudo vgcreate vg_data /dev/sdb1 /dev/sdc1
sudo vgs
sudo vgdisplay vg_data

# 3. Logical volumes
sudo lvcreate -L 10G -n lv_app vg_data
sudo lvcreate -L 5G  -n lv_logs vg_data
sudo lvcreate -l 100%FREE -n lv_rest vg_data      # all remaining space
sudo lvs
sudo lvdisplay /dev/vg_data/lv_app

# 4. Filesystem and mount
sudo mkfs.xfs -L app /dev/vg_data/lv_app
sudo mkdir -p /srv/app
UUID=$(sudo blkid -s UUID -o value /dev/vg_data/lv_app)
echo "UUID=$UUID  /srv/app  xfs  defaults  0 2" | sudo tee -a /etc/fstab
sudo mount -a
df -hT /srv/app
```

A logical volume appears at two equivalent paths:

```bash
ls -l /dev/vg_data/lv_app          # -> ../dm-2
ls -l /dev/mapper/vg_data-lv_app   # -> ../dm-2
```

Either works. `/dev/mapper/` is what `lsblk` and `df` display.

## Sizing: `-L` versus `-l`

```bash
sudo lvcreate -L 10G    -n lv1 vg_data     # 10 gigabytes
sudo lvcreate -L 500M   -n lv2 vg_data
sudo lvcreate -l 100    -n lv3 vg_data     # 100 physical EXTENTS
sudo lvcreate -l 50%FREE  -n lv4 vg_data   # half the remaining space
sudo lvcreate -l 100%FREE -n lv5 vg_data   # everything left
sudo lvcreate -l 100%VG   -n lv6 vg_data   # the whole group
```

**Lowercase `-l` is extents or percentages; uppercase `-L` is a size.** Mixing them up is the most common LVM error, and `-l 10G` fails with a confusing message.

`-l 100%FREE` is the one exams ask for when the task says "use all remaining space".

## Inspecting

```bash
# Short summaries
sudo pvs
sudo vgs
sudo lvs
sudo lvs -o +devices,lv_layout        # which PVs back each LV
sudo vgs -o +vg_free_count

# Full detail
sudo pvdisplay
sudo vgdisplay
sudo lvdisplay
sudo pvdisplay -m /dev/sdb1           # the extent MAP - which LV uses which extents

# Everything at once
sudo lvm fullreport
lsblk
```

`pvdisplay -m` is the one worth knowing: it shows exactly which extents of a physical volume belong to which logical volume, which is how you work out whether a `pvmove` will fit.

## Growing — the common task

```bash
# 1. Is there room in the volume group?
sudo vgs
#   VG       #PV #LV #SN Attr   VSize   VFree
#   vg_data    2   3   0 wz--n- <40.00g 15.00g

# 2. Extend the logical volume
sudo lvextend -L +5G /dev/vg_data/lv_app         # add 5 GiB
sudo lvextend -L 20G /dev/vg_data/lv_app         # grow TO 20 GiB
sudo lvextend -l +100%FREE /dev/vg_data/lv_app   # take everything left

# 3. Grow the filesystem
sudo xfs_growfs /srv/app                          # XFS: the MOUNT POINT
sudo resize2fs /dev/vg_data/lv_app                # ext4: the DEVICE

# Or do both in one step - the flag to remember
sudo lvextend -r -L +5G /dev/vg_data/lv_app
sudo lvextend --resizefs -l +100%FREE /dev/vg_data/lv_app

# 4. Verify
df -hT /srv/app
sudo lvs
```

**`lvextend -r` resizes the filesystem for you**, correctly, for both ext4 and XFS. It is the right answer to every "extend this volume" task, and it removes the chance of using the wrong resize command.

All of this works **online**, on a mounted, in-use filesystem.

## Adding a disk to a volume group

```bash
lsblk -f /dev/sdd                     # confirm it is empty
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
sudo vgs                              # VFree has grown
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_app
df -hT /srv/app
```

Five commands to grow a filesystem across a new physical disk, with no downtime. This is the reason LVM exists.

You can hand a whole disk to LVM without partitioning it (`pvcreate /dev/sdd`). It works and is common in virtual machines. Partitioning first (`pvcreate /dev/sdd1`) makes the disk's purpose visible to other tools and is the safer habit on physical hardware.

## Shrinking — dangerous, and impossible on XFS

```bash
# ext4 ONLY. XFS cannot shrink.
sudo umount /srv/app
sudo e2fsck -f /dev/vg_data/lv_app
sudo resize2fs /dev/vg_data/lv_app 8G       # filesystem FIRST
sudo lvreduce -L 8G /dev/vg_data/lv_app     # then the volume
sudo mount /srv/app
df -hT /srv/app

# Or in one guarded step
sudo lvreduce -r -L 8G /dev/vg_data/lv_app
```

**The order is the opposite of growing.** Shrink the filesystem first, then the volume. Reducing the volume below the filesystem size destroys the filesystem, and `lvreduce` warns but will do it.

Make the volume slightly larger than the filesystem if you are doing it by hand — the arithmetic is not forgiving.

## Removing

```bash
sudo umount /srv/app
sudo sed -i '/lv_app/d' /etc/fstab        # remove the fstab line FIRST
sudo lvremove /dev/vg_data/lv_app

sudo vgreduce vg_data /dev/sdc1           # remove a PV from the group
sudo pvremove /dev/sdc1                   # stop it being an LVM PV
sudo vgremove vg_data                     # remove the whole group
```

Removing a volume without removing its `fstab` line leaves a machine that drops to emergency mode at the next boot. Remove the line first.

## Moving data between physical volumes

How you replace a failing disk with no downtime:

```bash
# Add the replacement
sudo pvcreate /dev/sde
sudo vgextend vg_data /dev/sde

# Move everything off the old disk - online, resumable
sudo pvmove /dev/sdc1
sudo pvmove -i 5 /dev/sdc1              # report progress every 5 seconds
sudo pvmove /dev/sdc1 /dev/sde          # to a specific destination
sudo pvmove --abort                     # cancel safely

# Then remove the old one
sudo vgreduce vg_data /dev/sdc1
sudo pvremove /dev/sdc1
```

`pvmove` is interruptible and restartable: if it is killed, run it again and it resumes.

## Renaming and activation

```bash
sudo vgrename vg_old vg_new
sudo lvrename vg_data lv_old lv_new
sudo lvrename /dev/vg_data/lv_old /dev/vg_data/lv_new

sudo vgchange -a n vg_data              # deactivate
sudo vgchange -a y vg_data              # activate
sudo lvchange -a n /dev/vg_data/lv_app
sudo vgscan                             # rescan for volume groups
sudo pvscan --cache                     # refresh the LVM cache
```

`vgchange -ay` is the command to remember in rescue mode: a rescue environment often does not activate volume groups automatically, so your root filesystem is invisible until you run it.

## Backup and recovery of metadata

LVM keeps automatic metadata backups, which have saved many people from a mistyped `lvremove`.

```bash
ls /etc/lvm/backup/ /etc/lvm/archive/
sudo vgcfgbackup vg_data
sudo vgcfgrestore --list vg_data          # every archived version, with timestamps
sudo vgcfgrestore -f /etc/lvm/archive/vg_data_00003-*.vg vg_data
```

If you accidentally remove a logical volume, **do not write anything to the volume group** and restore the metadata immediately. The data is still there; only the metadata pointing at it was removed.

## A complete worked task

"Create a 15 GiB volume group from `/dev/sdb` and `/dev/sdc`, a 10 GiB XFS volume mounted at `/srv/app`, then extend it to use all remaining space."

```bash
lsblk -f /dev/sdb /dev/sdc

sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_data /dev/sdb /dev/sdc
sudo lvcreate -L 10G -n lv_app vg_data
sudo mkfs.xfs -L app /dev/vg_data/lv_app

sudo mkdir -p /srv/app
UUID=$(sudo blkid -s UUID -o value /dev/vg_data/lv_app)
echo "UUID=$UUID  /srv/app  xfs  defaults  0 2" | sudo tee -a /etc/fstab
sudo findmnt --verify
sudo mount -a

# Extend
sudo vgs
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_app

# Verify
sudo pvs; sudo vgs; sudo lvs
df -hT /srv/app
findmnt /srv/app
```

## Exam traps

1. **`-L` versus `-l`.** Size versus extents or percentages.
2. **Extending the LV but not the filesystem.** Use `lvextend -r`.
3. **`xfs_growfs` needs a mount point**, `resize2fs` needs a device.
4. **Trying to shrink XFS.**
5. **Shrinking in the wrong order** — filesystem first, always.
6. **Not using UUIDs in `fstab`** for logical volumes.
7. **Removing an LV without removing its `fstab` line.**
8. **No `mount -a` test.**
9. **`vgchange -ay` forgotten** in rescue mode, so the volumes are invisible.
