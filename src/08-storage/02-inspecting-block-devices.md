# Inspecting block devices

## `lsblk` — start here, always

```bash
lsblk
lsblk -f                     # with filesystem type, LABEL, UUID and mountpoint
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS
lsblk -p                     # full device paths
lsblk -d                     # whole disks only, no partitions
lsblk -a                     # include empty devices
lsblk -t                     # topology: sector sizes, scheduler
lsblk /dev/sdb               # one device
lsblk -J                     # JSON, for scripting
lsblk -b                     # sizes in bytes rather than human units
```

```
NAME          FSTYPE      LABEL  UUID                                 MOUNTPOINTS
sda
├─sda1        vfat        EFI    A1B2-C3D4                            /boot/efi
├─sda2        xfs         boot   9f8e7d6c-...                         /boot
└─sda3        LVM2_member        aBcDeF-...
  ├─rhel-root xfs         root   1a2b3c4d-...                         /
  └─rhel-swap swap              5e6f7a8b-...                         [SWAP]
sdb
sdc
```

**`lsblk -f` is the single most useful storage command.** It shows the whole tree, what each device holds, and where it is mounted — and it is where you copy the UUID from when writing `/etc/fstab`.

In that listing, `sdb` and `sdc` have no filesystem and no mountpoint: they are the spare disks, safe to work on. That five-second check is the habit that prevents destroying the wrong device.

## Device naming

| Pattern | Means |
| --- | --- |
| `/dev/sda`, `/dev/sdb` | SATA, SAS, USB and most virtual disks |
| `/dev/sda1`, `/dev/sda2` | partitions on that disk |
| `/dev/nvme0n1` | NVMe: controller 0, namespace 1 |
| `/dev/nvme0n1p1` | its first partition — note the **`p`** |
| `/dev/vda` | virtio disk (KVM guests) |
| `/dev/xvda` | Xen disk (older AWS instances) |
| `/dev/mapper/vg-lv` | an LVM logical volume |
| `/dev/mapper/luks-UUID` | an unlocked LUKS container |
| `/dev/md0` | a software RAID array |
| `/dev/loop0` | a loopback device backed by a file |

**Device names are not stable.** `/dev/sdb` can become `/dev/sdc` after adding a disk, changing a controller, or sometimes just rebooting. This is why `/etc/fstab` must use UUIDs, and it is the single most important rule in this chapter.

The stable alternatives:

```bash
ls -l /dev/disk/by-uuid/        # the one to use in fstab
ls -l /dev/disk/by-label/
ls -l /dev/disk/by-id/          # includes the serial number - good for physical ID
ls -l /dev/disk/by-path/        # by hardware connection path
ls -l /dev/disk/by-partuuid/
```

`/dev/disk/by-id/` is the one to use when you must identify a **physical** drive to replace — it contains the manufacturer and serial number, which you can read off the label in the rack.

## `blkid` — UUIDs and types

```bash
sudo blkid                      # every device
sudo blkid /dev/sda1
sudo blkid -s UUID -o value /dev/sda1     # just the UUID, for scripting
sudo blkid -o list
sudo blkid -p /dev/sdb1         # probe the device directly, bypassing the cache
```

```bash
# The idiom for writing an fstab line safely
UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "UUID=$UUID  /data  xfs  defaults  0 2" | sudo tee -a /etc/fstab
```

That form removes the transcription error that causes most `fstab` boot failures. Never retype a UUID by hand.

## `findmnt` — what is mounted, and why

Better than `mount` for reading, because it is a tree and it can verify the file.

```bash
findmnt                         # the full mount tree
findmnt /data                   # one mount point
findmnt -T /var/log/messages    # which mount holds this FILE
findmnt /dev/sdb1               # where is this device mounted
findmnt -t xfs                  # only xfs mounts
findmnt --fstab                 # what fstab says, not what is mounted
findmnt --verify                # CHECK /etc/fstab for errors
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
findmnt -D                      # like df
```

**`findmnt --verify` is a free exam mark.** Run it after every `fstab` edit: it catches bad UUIDs, missing mount points, unknown filesystem types and malformed options before they strand you in emergency mode.

```bash
findmnt --verify
# /data
#    [W] unreachable source: UUID=wrong-uuid-here
```

## `df` and `du` — space

```bash
df -h                           # human readable
df -hT                          # with filesystem type
df -h /var/log                  # the filesystem holding this path
df -i                           # INODE usage
df -h -x tmpfs -x devtmpfs      # exclude the virtual noise
df -h --output=source,fstype,size,used,avail,pcent,target

du -sh /var                     # total for one directory
du -sh /var/* | sort -h         # each child, sorted
du -h --max-depth=1 /var | sort -h
du -xsh /*                      # -x: stay on ONE filesystem
du -ah /var/log | sort -h | tail -20
du -sh --exclude='*.gz' /var/log
```

Three things people get wrong:

- **`df` reads the filesystem's own accounting; `du` adds up files.** They disagree when a deleted file is still held open by a process — `df` counts it, `du` cannot see it. `sudo lsof +L1` finds the culprit.
- **`du` without `-x` crosses into other filesystems**, so `du -sh /` tries to measure every NFS mount and `/proc`.
- **`df -h` showing free space while writes fail** means inodes, not bytes. Check `df -i`.

A filesystem also reserves 5% for root by default, so a "full" ext4 filesystem may still have space that only root can use:

```bash
sudo tune2fs -l /dev/sdb1 | grep -i reserved
sudo tune2fs -m 1 /dev/sdb1        # reduce the reserve to 1% on a data volume
```

On a large data disk, 5% can be tens of gigabytes doing nothing. Leave it alone on the root filesystem — that reserve is what lets root log in and fix a full disk.

## Hardware and health

```bash
sudo fdisk -l                        # partition tables on every disk
sudo parted -l
sudo sfdisk -d /dev/sda              # dump the table, for backup

lsscsi                               # SCSI/SATA devices
sudo hdparm -I /dev/sda | head -30   # model, serial, features
sudo hdparm -tT /dev/sda             # a crude read-speed test

sudo smartctl -a /dev/sda            # SMART health - install smartmontools
sudo smartctl -H /dev/sda            # just the overall verdict
sudo smartctl -t short /dev/sda      # run a self test
sudo smartctl -l selftest /dev/sda

sudo nvme list                       # NVMe devices
sudo nvme smart-log /dev/nvme0n1
```

The SMART attributes that actually predict failure: `Reallocated_Sector_Ct`, `Current_Pending_Sector`, `Offline_Uncorrectable` and `Reported_Uncorrect`. Any of them climbing above zero means replace the drive.

```bash
sudo smartctl -A /dev/sda | grep -E 'Reallocated|Pending|Uncorrect'
sudo systemctl enable --now smartd    # continuous monitoring
```

## Rescanning after adding a disk

A disk added to a running virtual machine does not appear until the kernel is told to look:

```bash
lsblk                                              # not there yet
for h in /sys/class/scsi_host/host*/scan; do echo '- - -' | sudo tee "$h"; done
sudo partprobe
lsblk                                              # now it appears

# For a resized virtual disk
echo 1 | sudo tee /sys/class/block/sdb/device/rescan
sudo partprobe /dev/sdb

# NVMe
sudo nvme ns-rescan /dev/nvme0
```

## Exam traps

1. **Acting on the wrong device.** `lsblk -f` first, every time.
2. **Device names in `/etc/fstab`.** Use UUIDs.
3. **Retyping a UUID by hand.** Use `blkid -s UUID -o value`.
4. **`df` and `du` disagreeing** — look for deleted-but-open files.
5. **`df -h` fine but writes failing** — check `df -i`.
6. **Not running `findmnt --verify`** after editing `fstab`.
7. **A new disk invisible** until a SCSI rescan.
