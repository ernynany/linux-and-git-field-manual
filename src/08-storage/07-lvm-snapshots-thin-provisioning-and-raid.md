# LVM: snapshots, thin provisioning and RAID

## Snapshots

A snapshot is a point-in-time view of a logical volume. It starts nearly empty and grows as the original changes: LVM copies the **original** blocks into the snapshot before overwriting them, so the snapshot keeps showing the old state.

```bash
# Create - size it for the expected RATE OF CHANGE, not the volume size
sudo lvcreate -L 2G -s -n lv_app_snap /dev/vg_data/lv_app
sudo lvs

# Mount it read-only to take a consistent backup
sudo mkdir -p /mnt/snap
sudo mount -o ro /dev/vg_data/lv_app_snap /mnt/snap     # ext4
sudo mount -o ro,nouuid /dev/vg_data/lv_app_snap /mnt/snap   # XFS NEEDS nouuid
sudo tar -czf /backup/app-$(date +%F).tgz -C /mnt/snap .
sudo umount /mnt/snap

# Discard it
sudo lvremove /dev/vg_data/lv_app_snap

# Or roll the original BACK to the snapshot
sudo umount /srv/app
sudo lvconvert --merge /dev/vg_data/lv_app_snap
sudo mount /srv/app
```

**XFS snapshots need `-o nouuid`.** Two filesystems with the same UUID cannot both be mounted, and a snapshot is a byte-for-byte copy including the UUID. Without `nouuid` the mount fails with a message that does not mention UUIDs.

**A snapshot that fills up is dropped and becomes unusable** — and the original keeps working, so you may not notice until the backup fails. Watch the `Data%` column:

```bash
sudo lvs
#   LV           VG      Attr       LSize  Pool Origin Data%
#   lv_app       vg_data owi-aos---  10.00g
#   lv_app_snap  vg_data swi-a-s---   2.00g      lv_app 42.11

# Grow it before it fills
sudo lvextend -L +1G /dev/vg_data/lv_app_snap

# Or let LVM grow it automatically
sudo vim /etc/lvm/lvm.conf
#   snapshot_autoextend_threshold = 70
#   snapshot_autoextend_percent = 20
sudo systemctl enable --now lvm2-monitor
```

Snapshots are for **short-lived consistency**, not backups. They live in the same volume group as the original, so they do not survive a disk failure, and a long-lived snapshot imposes a permanent write penalty on the original. Take one, back up from it, remove it.

## Thin provisioning

A thin pool allocates blocks only when they are written, so you can create volumes totalling more than the physical space available.

```bash
# Create a thin pool
sudo lvcreate -L 20G --thinpool tp_data vg_data

# Create thin volumes inside it - note the total exceeds the pool
sudo lvcreate -V 15G --thin -n lv_t1 vg_data/tp_data
sudo lvcreate -V 15G --thin -n lv_t2 vg_data/tp_data
sudo lvs -o +seg_monitor

# Thin snapshots are nearly free and need no size
sudo lvcreate -s -n lv_t1_snap vg_data/lv_t1

# Watch the pool. This is not optional.
sudo lvs -o lv_name,data_percent,metadata_percent
sudo lvextend -L +10G vg_data/tp_data
```

**If a thin pool runs out of space, every volume in it stops writing and filesystems go read-only or corrupt.** Thin provisioning trades a hard failure for a deferred one. Enable monitoring and autoextend:

```bash
sudo vim /etc/lvm/lvm.conf
#   thin_pool_autoextend_threshold = 70
#   thin_pool_autoextend_percent = 20
sudo systemctl enable --now lvm2-monitor
```

Use thin provisioning when you genuinely cannot predict usage and you will monitor the pool. Otherwise, thick volumes fail more honestly.

## RAID logical volumes

LVM can build RAID directly, without `mdadm`:

```bash
sudo lvcreate --type raid1 -m 1 -L 10G -n lv_mirror vg_data
sudo lvcreate --type raid5 -i 3 -L 30G -n lv_r5 vg_data    # 3 data + 1 parity
sudo lvcreate --type raid10 -i 2 -m 1 -L 20G -n lv_r10 vg_data
sudo lvcreate --type raid0 -i 2 -L 20G -n lv_stripe vg_data

sudo lvs -a -o name,copy_percent,devices,sync_percent
sudo lvchange --syncaction check vg_data/lv_mirror
sudo lvconvert --repair vg_data/lv_mirror

# Convert a plain volume to a mirror
sudo lvconvert --type raid1 -m 1 vg_data/lv_app
# And back
sudo lvconvert -m 0 vg_data/lv_app
```

`-m 1` means one **additional** copy, so `raid1 -m 1` is a two-way mirror. `-i` is the number of **data** stripes.

LVM RAID or `mdadm`? `mdadm` is more mature, better documented and has clearer monitoring; LVM RAID is more flexible and avoids a layer. For an exam, know `mdadm`. For new systems, either is defensible.

## Cache volumes

Put an SSD in front of slow spinning disks:

```bash
# The SSD becomes a cache pool
sudo lvcreate --type cache-pool -L 20G -n cachepool vg_data /dev/nvme0n1p1
sudo lvconvert --type cache --cachepool vg_data/cachepool vg_data/lv_app

sudo lvs -o +cache_read_hits,cache_read_misses

# Remove the cache, flushing it first
sudo lvconvert --uncache vg_data/lv_app
```

## Striping for throughput

```bash
# Spread across 3 PVs for parallel I/O - no redundancy
sudo lvcreate -L 30G -i 3 -I 64 -n lv_fast vg_data
#   -i 3  = three stripes
#   -I 64 = 64 KiB stripe size

sudo lvs -o +stripes,stripe_size,devices
```

A striped volume reads and writes across several disks at once, but loses everything if any one of them fails. It belongs on scratch space, not on data you care about.

## Useful attributes

The `Attr` column in `lvs` is dense but informative:

```bash
sudo lvs
#   LV      VG      Attr       LSize
#   lv_app  vg_data owi-aos---  10.00g
```

| Position | Meaning |
| --- | --- |
| 1 | type: `-` plain, `s` snapshot, `o` origin, `t` thin pool, `V` thin volume, `r` raid, `C` cache |
| 2 | permissions: `w` writable, `r` read-only |
| 3 | allocation policy |
| 5 | state: `a` active, `s` suspended, `I` invalid |
| 6 | device open: `o` open (mounted) |
| 9 | health: `p` partial, `r` refresh needed, `m` mismatches |

A `p` in position 9 means a physical volume is missing — a disk has failed or is not attached.

## Recovering from a missing physical volume

```bash
sudo vgs
#   WARNING: Couldn't find device with uuid ...
#   VG       #PV #LV #SN Attr   VSize  VFree
#   vg_data    1   2   0 wz-pn- 20.00g     0
#                        ^ p = partial

sudo pvs -o +uuid
sudo vgdisplay --partial vg_data

# If the disk is back but not recognised
sudo pvscan --cache
sudo vgchange -ay vg_data

# If the disk is genuinely gone, and the data on it is accepted as lost
sudo vgreduce --removemissing --force vg_data

# If the PV was accidentally wiped, restore its metadata
sudo pvcreate --uuid '<old-uuid>' --restorefile /etc/lvm/archive/vg_data_00005-*.vg /dev/sdc1
sudo vgcfgrestore vg_data
```

That last pair recovers a volume group after someone runs `pvcreate` on the wrong disk — which is exactly the mistake `lsblk -f` first would have prevented.

## Exam traps

1. **XFS snapshots without `-o nouuid`.**
2. **Undersized snapshots** that fill and are silently dropped.
3. **Treating a snapshot as a backup.** It is not; it dies with the volume group.
4. **Thin pools without monitoring.** A full pool corrupts every volume in it.
5. **`-m 1` means two copies**, not one.
6. **Striped volumes on important data** — any disk failure loses everything.
7. **Not enabling `lvm2-monitor`** when using snapshots or thin pools.
