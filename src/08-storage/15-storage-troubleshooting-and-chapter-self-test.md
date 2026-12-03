# Storage troubleshooting and chapter self-test

## The diagnostic order

Storage problems are layered, so diagnose from the bottom up. Asking "why is the filesystem full" when the real answer is "the disk fell out of the array" wastes the whole exam slot.

```bash
# 1. Does the kernel see the hardware?
lsblk -f
sudo fdisk -l
ls -l /dev/sd* /dev/nvme*
sudo dmesg | grep -iE 'sd[a-z]|nvme|ata|scsi|i/o error'
sudo journalctl -k --since "10 min ago"

# 2. Is the hardware healthy?
sudo smartctl -a /dev/sda
sudo smartctl -H /dev/sda                 # one-line health verdict
sudo smartctl -t short /dev/sda           # run a self-test

# 3. Is the partition table sane?
sudo parted /dev/sda print
sudo sgdisk -p /dev/sda
sudo blkid

# 4. Is LVM intact?
sudo pvs; sudo vgs; sudo lvs
sudo pvs -o +pv_used,pv_free
sudo vgchange -ay                         # activate everything
sudo lvscan

# 5. Is the filesystem healthy?
sudo xfs_repair -n /dev/vg/lv             # -n = check only, never writes
sudo fsck -n /dev/vg/lv
sudo tune2fs -l /dev/vg/lv | grep -i state

# 6. Is it mounted as intended?
findmnt --verify --verbose                # VALIDATES /etc/fstab
mount | column -t
sudo systemctl list-units --type=mount --failed
```

**`findmnt --verify` is the single most valuable command on an exam.** It parses `/etc/fstab` and reports unresolvable UUIDs, missing mount points and unknown filesystem types — before you reboot into a rescue shell.

## "No space left on device" with free space showing

Three distinct causes, and `df -h` only reveals one of them.

```bash
# Cause 1: inodes exhausted (millions of tiny files)
df -i /var
#   Filesystem     Inodes  IUsed IFree IUse% Mounted on
#   /dev/vg/var    655360 655360     0  100% /var
sudo find /var -xdev -type f | wc -l
sudo find /var -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head

# Cause 2: a deleted file still held open by a process
sudo lsof +L1                     # link count < 1 = deleted but open
#   COMMAND  PID USER  FD TYPE DEVICE SIZE/OFF NLINK NODE NAME
#   rsyslogd 901 root   7w REG  253,1 8.0G        0  142 /var/log/big.log (deleted)
sudo systemctl restart rsyslog    # release it

# Cause 3: reserved blocks for root (ext4 reserves 5% by default)
sudo tune2fs -l /dev/vg/data | grep -i reserved
sudo tune2fs -m 1 /dev/vg/data    # drop the reserve to 1%
```

**Deleted-but-open is the classic.** Someone `rm`s a huge log file, `df` still shows it full, and nothing in `du` accounts for it. The space returns only when the process holding the descriptor closes it or exits. `du` and `df` disagreeing by a lot is the tell.

```bash
# Find what is actually consuming space
sudo du -xh --max-depth=1 / 2>/dev/null | sort -rh | head -20
sudo du -xh /var | sort -rh | head -20
sudo find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
ncdu /var                          # interactive, if installed
```

`-x` keeps `du` on one filesystem; without it you walk into `/proc`, NFS mounts and everything else.

## A system that will not boot because of storage

This is an RHCSA staple. The symptom is a dracut emergency shell or `emergency.target`.

```bash
# At the emergency prompt, the root fs is usually mounted read-only
mount -o remount,rw /

# What failed?
journalctl -xb | grep -iE 'fail|depend'
systemctl --failed

# The usual culprit: a bad /etc/fstab line
vi /etc/fstab                     # comment out or fix the offending line
findmnt --verify
systemctl daemon-reload
mount -a                          # must be silent
reboot
```

| Symptom at boot | Cause | Fix |
| --- | --- | --- |
| `Dependency failed for /data` | wrong UUID in fstab | `blkid`, correct the UUID |
| Hangs 90 s then emergency | fstab entry for a missing device | add `nofail` or remove the line |
| Boot hangs on a network mount | no `_netdev` | add `_netdev,nofail` |
| `Cannot open root device` | wrong root in the GRUB line or missing initramfs driver | `dracut -f`, check `grub.cfg` |
| Read-only root | filesystem errors found at mount | `xfs_repair` / `fsck` from rescue media |

**Always run `mount -a` before rebooting after an fstab change.** Silence means the file is correct. Any output means the next boot would have failed.

## LVM recovery

```bash
# LVM metadata is backed up automatically on every change
ls /etc/lvm/archive/
ls /etc/lvm/backup/

sudo vgcfgrestore --list vg_data              # show available archives
sudo vgcfgrestore -f /etc/lvm/archive/vg_data_00003-123456.vg vg_data

# A PV whose header was wiped
sudo pvcreate --uuid <old-uuid> --restorefile /etc/lvm/archive/vg_data_000xx.vg /dev/sdb1
sudo vgchange -ay vg_data

# A VG that will not activate because a PV is missing
sudo vgs -o +vg_missing_pv_count
sudo vgchange -ay --activationmode partial vg_data   # best effort, read what you can
sudo vgreduce --removemissing --force vg_data        # DESTRUCTIVE: drop the missing PV
```

`vgcfgrestore` is why LVM is recoverable: every operation writes an archive copy of the metadata first. The data on the PVs is untouched by a metadata loss.

## Filesystem repair

```bash
# --- XFS ---
sudo umount /data                        # MUST be unmounted
sudo xfs_repair -n /dev/vg/data          # dry run first, ALWAYS
sudo xfs_repair /dev/vg/data
sudo xfs_repair -L /dev/vg/data          # LAST RESORT: zeroes the log, loses data

# --- ext4 ---
sudo umount /data
sudo fsck -n /dev/vg/data                # check only
sudo e2fsck -p /dev/vg/data              # auto-repair safe problems
sudo e2fsck -y /dev/vg/data              # answer yes to everything
sudo e2fsck -b 32768 /dev/vg/data        # use a backup superblock
sudo dumpe2fs /dev/vg/data | grep -i superblock   # find backup superblock locations

# Force a check at the next boot (ext only)
sudo touch /forcefsck
sudo tune2fs -c 1 /dev/vg/data           # check every mount
```

**Never run a repair on a mounted filesystem.** `xfs_repair` refuses outright; `e2fsck` will happily destroy a live filesystem. And `xfs_repair -L` discards the journal: it is the command you run when you have accepted data loss, not a first attempt.

## Performance checks

```bash
iostat -xz 2                              # per-device: %util, await, r/s, w/s
iotop -o                                  # which process is doing the I/O
pidstat -d 2
sudo lsblk -t                             # scheduler, queue depth, alignment
cat /sys/block/sda/queue/scheduler
sudo hdparm -tT /dev/sda                  # crude sequential read test
sudo fio --name=t --rw=randread --bs=4k --size=1G --numjobs=4 --runtime=30 --group_reporting
```

`%util` near 100 with high `await` means the device is the bottleneck. High `await` with low `%util` points at the queue or the network behind it.

## Quick reference: what to run first

| Question | Command |
| --- | --- |
| What block devices exist? | `lsblk -f` |
| What is this device? | `blkid /dev/sdb1` |
| Is fstab valid? | `findmnt --verify --verbose` |
| What is mounted where? | `findmnt` |
| Where did the space go? | `du -xh --max-depth=1 / \| sort -rh` |
| Out of inodes? | `df -i` |
| Deleted file holding space? | `lsof +L1` |
| Is the disk dying? | `smartctl -H /dev/sda` |
| LVM intact? | `pvs; vgs; lvs` |
| What does the kernel say? | `journalctl -k -b` |
| Who is using the mount? | `fuser -vm /data` or `lsof /data` |

## Chapter self-test

Do these on a scratch VM with two spare disks. Do not look at the answers above until you are stuck.

1. Partition a new 10 GiB disk with GPT, one partition using the whole disk, flagged for LVM.
2. Build `vg_test` on it, then a 2 GiB logical volume `lv_app` with an XFS filesystem, mounted persistently at `/app` **by UUID**.
3. Grow `lv_app` to 4 GiB and extend the filesystem online. Verify with `df -h`.
4. Add a second disk to `vg_test` and confirm the VG grew.
5. Create a 1 GiB `lv_logs` with ext4, mounted at `/var/log/app` with `noatime`.
6. Shrink `lv_logs` to 512 MiB. (Remember the order: unmount, `e2fsck -f`, `resize2fs`, `lvreduce`.)
7. Create a 2 GiB swap logical volume, enable it with priority 10, make it persistent.
8. Set a 500 MiB soft / 600 MiB hard quota for user `alice` on `/app`, and prove it triggers.
9. Create a thin pool and two 5 GiB thin volumes inside a 4 GiB pool. Explain why that is allowed.
10. Take an LVM snapshot of `lv_app`, delete a file, restore it from the snapshot, then merge the snapshot back.
11. Encrypt a partition with LUKS2, give it a keyfile, and mount it automatically at boot via `/etc/crypttab`.
12. Build a RAID 1 array from two partitions with `mdadm`, fail a disk deliberately, and rebuild it.
13. Export `/srv/share` over NFSv4 and mount it on the same host, persistently.
14. Configure autofs so `/net/<name>` mounts `server:/export/<name>` on demand.
15. Deliberately break `/etc/fstab` with a bad UUID, reboot into emergency mode, and recover.

**If you can do 1–11 from memory in under 40 minutes, you are at RHCSA pace.** Item 15 is the one most candidates have never practised and the one most likely to cost them the exam.

## Exam traps across the whole chapter

1. **Device names, not UUIDs, in `/etc/fstab`.** `/dev/sdb1` is not stable.
2. **Never running `mount -a`** after editing fstab.
3. **`partprobe` forgotten** after changing a partition table on a disk with mounted partitions.
4. **Extending the LV but not the filesystem** — `lvextend -r` does both.
5. **Trying to shrink XFS.** It is impossible; back up, recreate, restore.
6. **Shrinking ext4 in the wrong order** and destroying the filesystem.
7. **Forgetting `systemctl daemon-reload`** after an fstab change.
8. **No `nofail` / `_netdev`** on network or optional mounts.
9. **`restorecon` forgotten** on a new mount point on RHEL, so services are denied.
10. **`swapon --show` never checked**, so a swap entry that failed goes unnoticed.
11. **Repairing a mounted filesystem.**
12. **Forgetting the `lvm` partition type flag** — harmless, but the task often asks for it explicitly.
