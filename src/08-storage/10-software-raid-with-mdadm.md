# Software RAID with mdadm

## The levels

| Level | Minimum disks | Usable capacity | Survives | Use for |
| --- | --- | --- | --- | --- |
| **0** stripe | 2 | 100% | **nothing** | scratch space, speed only |
| **1** mirror | 2 | 50% | n−1 failures | `/boot`, small critical volumes |
| **5** stripe + parity | 3 | (n−1)/n | **1** failure | general purpose, read-heavy |
| **6** stripe + 2 parity | 4 | (n−2)/n | **2** failures | large disks, long rebuilds |
| **10** mirrored stripes | 4 | 50% | 1 per mirror pair | databases, write-heavy |

**RAID is not a backup.** It protects against a disk failing. It does not protect against deletion, corruption, ransomware, fire or a mistake — all of which are faithfully replicated to every disk instantly.

Two practical notes: RAID 5 on large modern disks is risky, because the rebuild after a failure reads every sector of every remaining disk and can take days, during which a second failure loses everything — prefer RAID 6 or RAID 10 above a few terabytes. And a RAID 0 array of *n* disks is *n* times more likely to fail than one disk.

## Creating an array

```bash
sudo dnf install -y mdadm        # or: sudo apt install -y mdadm

# Confirm the devices are empty
lsblk -f /dev/sdb /dev/sdc /dev/sdd
sudo wipefs -a /dev/sdb /dev/sdc /dev/sdd     # clear stale signatures

# Create
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sd{b,c,d}
sudo mdadm --create /dev/md0 --level=10 --raid-devices=4 /dev/sd{b,c,d,e}

# With a hot spare
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 --spare-devices=1 \
  /dev/sd{b,c,d,e}

# Watch it build - usable immediately, but slower until finished
cat /proc/mdstat
watch -n5 cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

```
md0 : active raid5 sdd[3] sdc[1] sdb[0]
      20953088 blocks super 1.2 level 5, 512k chunk, algorithm 2 [3/3] [UUU]
      [=====>...............]  recovery = 28.5% (3000000/10476544) finish=2.1min
```

`[UUU]` means all three devices are up. A `_` in that string is a failed or missing device, and it is the fastest health check there is.

## Making it permanent

This is the step that is forgotten, and without it the array may come back as `/dev/md127` or not assemble at all.

```bash
# 1. Write the configuration
# RHEL
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
# Debian/Ubuntu
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf

cat /etc/mdadm.conf
# ARRAY /dev/md0 metadata=1.2 name=host:0 UUID=1a2b3c4d:...

# 2. Rebuild the initramfs so the array assembles at boot
sudo dracut -f                      # RHEL
sudo update-initramfs -u            # Debian/Ubuntu

# 3. Filesystem and fstab
sudo mkfs.xfs -L raid /dev/md0
sudo mkdir -p /srv/raid
UUID=$(sudo blkid -s UUID -o value /dev/md0)
echo "UUID=$UUID  /srv/raid  xfs  defaults,nofail  0 2" | sudo tee -a /etc/fstab
sudo mount -a
df -hT /srv/raid
```

**All three steps are required.** Skipping step 1 or 2 gives an array that works now and renames or vanishes after a reboot.

## Monitoring

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --detail --scan
sudo mdadm --examine /dev/sdb            # the superblock on one member
sudo mdadm --query /dev/md0

# Email alerts - configure this, it is the whole point of RAID
sudo tee -a /etc/mdadm.conf >/dev/null <<'EOF'
MAILADDR admin@example.com
EOF
sudo systemctl enable --now mdmonitor      # RHEL
sudo systemctl enable --now mdadm          # Debian/Ubuntu
sudo mdadm --monitor --scan --test --oneshot     # send a test message
```

**A RAID array nobody monitors is worse than no RAID**, because it fails silently and you discover both disks are gone at the same moment. Configure the alert when you create the array, not later.

Periodic consistency checks are scheduled by default on both families:

```bash
sudo bash -c 'echo check > /sys/block/md0/md/sync_action'
cat /sys/block/md0/md/mismatch_cnt      # should be 0
systemctl list-timers | grep -i raid
```

## Handling a failure

```bash
# 1. See it
cat /proc/mdstat
#   [3/2] [U_U]       <- the middle device is gone
sudo mdadm --detail /dev/md0 | grep -A5 'Number   Major'

# 2. Mark it failed (if it has not been already) and remove it
sudo mdadm --manage /dev/md0 --fail /dev/sdc
sudo mdadm --manage /dev/md0 --remove /dev/sdc

# 3. Identify the PHYSICAL disk before pulling it
ls -l /dev/disk/by-id/ | grep sdc
sudo smartctl -i /dev/sdc | grep -i serial

# 4. Replace the hardware, then partition the new disk to match
sudo sgdisk -R /dev/sdc /dev/sdb        # copy the layout from a good member
sudo sgdisk -G /dev/sdc                 # new GUIDs

# 5. Add it back; rebuild starts automatically
sudo mdadm --manage /dev/md0 --add /dev/sdc
watch -n5 cat /proc/mdstat
```

Step 3 matters more than it looks: pulling the wrong disk from a degraded array destroys it. Get the serial number first and match it to the physical label.

```bash
# Make the right drive's activity light blink, if the enclosure supports it
sudo ledctl locate=/dev/sdc
sudo ledctl locate_off=/dev/sdc
```

## Growing an array

```bash
# Add a disk and grow
sudo mdadm --manage /dev/md0 --add /dev/sde
sudo mdadm --grow /dev/md0 --raid-devices=4
watch cat /proc/mdstat

# Then grow the filesystem on top
sudo xfs_growfs /srv/raid
sudo resize2fs /dev/md0

# Change the RAID level
sudo mdadm --grow /dev/md0 --level=6 --raid-devices=4 \
  --backup-file=/root/md0-reshape.bak
```

**Always use `--backup-file` for a reshape**, on a filesystem that is *not* on the array. A reshape interrupted without one can lose the array.

## Stopping, assembling and removing

```bash
sudo umount /srv/raid
sudo mdadm --stop /dev/md0

# Reassemble
sudo mdadm --assemble /dev/md0 /dev/sdb /dev/sdc
sudo mdadm --assemble --scan                # from /etc/mdadm.conf
sudo mdadm --assemble --scan --force        # when the array is degraded or unclean

# Destroy completely
sudo umount /srv/raid
sudo mdadm --stop /dev/md0
sudo mdadm --zero-superblock /dev/sdb /dev/sdc /dev/sdd
sudo sed -i '/md0/d' /etc/mdadm.conf /etc/fstab
sudo wipefs -a /dev/sdb /dev/sdc /dev/sdd
```

**`--zero-superblock` is required** before reusing a disk elsewhere. Without it the old RAID signature is found and the disk may be pulled back into a phantom array at boot — a genuinely confusing failure mode.

## Stacking with LVM

The usual production layout: RAID for redundancy, LVM on top for flexibility.

```bash
sudo mdadm --create /dev/md0 --level=6 --raid-devices=4 /dev/sd{b,c,d,e}
sudo pvcreate /dev/md0
sudo vgcreate vg_raid /dev/md0
sudo lvcreate -L 50G -n lv_data vg_raid
sudo mkfs.xfs /dev/vg_raid/lv_data
lsblk
```

`lsblk` then shows the whole stack — disks, array, physical volume, logical volume, filesystem — in one tree.

## Exam traps

1. **Not writing `/etc/mdadm.conf`**, so the array becomes `/dev/md127`.
2. **Not rebuilding the initramfs**, so the array does not assemble at boot.
3. **Not configuring `MAILADDR`.** An unmonitored array is pointless.
4. **Pulling the wrong disk.** Confirm the serial first.
5. **Forgetting `--zero-superblock`** when reusing disks.
6. **A reshape without `--backup-file`.**
7. **Treating RAID as a backup.**
8. **`nofail` missing from the `fstab` line** for an array that may be degraded at boot.
