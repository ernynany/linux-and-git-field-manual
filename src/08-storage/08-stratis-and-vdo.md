# Stratis and VDO

Two Red Hat storage layers that appear on RHEL 8 and 9. Neither is on the current RHCSA or LFCS objectives, but both turn up in Red Hat documentation and in real estates, and `lsblk` output containing them is confusing if you have not seen it before.

## Stratis

Stratis is a management layer that combines LVM and XFS behind one command, giving thin provisioning, snapshots and pooled storage without learning either underneath.

```bash
sudo dnf install -y stratisd stratis-cli
sudo systemctl enable --now stratisd

# Create a pool from one or more block devices
sudo stratis pool create mypool /dev/sdb /dev/sdc
sudo stratis pool list

# Filesystems in the pool - thin provisioned, grow automatically
sudo stratis filesystem create mypool data
sudo stratis filesystem create mypool logs
sudo stratis filesystem list

# Mount it - the path is predictable
sudo mkdir -p /srv/data
sudo mount /dev/stratis/mypool/data /srv/data

# Snapshots are instant and cost nothing until data diverges
sudo stratis filesystem snapshot mypool data data-snap
sudo stratis filesystem list mypool

# Grow the pool by adding a disk
sudo stratis pool add-data mypool /dev/sdd
sudo stratis pool list

# Remove
sudo stratis filesystem destroy mypool data-snap
sudo stratis pool destroy mypool
```

**Stratis filesystems must be mounted with `x-systemd.requires=stratisd.service`**, or the boot races the daemon and the mount fails:

```
UUID=...  /srv/data  xfs  defaults,x-systemd.requires=stratisd.service  0 0
```

```bash
# Get the UUID
sudo stratis filesystem list mypool
sudo blkid /dev/stratis/mypool/data
```

Stratis filesystems are XFS underneath and grow automatically as they fill, so `df` reports a size that is largely notional. Watch the **pool**, not the filesystem:

```bash
sudo stratis pool list        # the number that matters is the pool's used/total
```

## VDO

VDO — Virtual Data Optimizer — provides inline **deduplication** and **compression** at the block layer. A VDO volume presents more logical space than it physically has, relying on the data being compressible or repetitive.

On RHEL 9 and later VDO is integrated into LVM rather than being a separate service:

```bash
# RHEL 9+ - a VDO logical volume
sudo lvcreate --type vdo -n lv_vdo -L 10G -V 50G vg_data/vdopool
#   -L 10G = the PHYSICAL size
#   -V 50G = the LOGICAL size presented

sudo lvs -o +vdo_compression,vdo_deduplication
sudo lvdisplay vg_data/lv_vdo

sudo mkfs.xfs -K /dev/vg_data/lv_vdo     # -K: do not discard, it is pointless here
sudo mount -o discard /dev/vg_data/lv_vdo /srv/vdo
```

On RHEL 8, VDO was a standalone tool:

```bash
sudo dnf install -y vdo kmod-kvdo
sudo vdo create --name=myvdo --device=/dev/sdb --vdoLogicalSize=50G
sudo vdostats --human-readable
sudo vdo status --name=myvdo
sudo mkfs.xfs -K /dev/mapper/myvdo
```

Monitoring is the whole discipline with VDO, because the logical size is a promise the physical space may not keep:

```bash
sudo vdostats --human-readable
#   Device    Size  Used  Available  Use%  Space saving%
#   myvdo    10.0G  3.2G       6.8G   32%            61%

sudo lvs -o lv_name,data_percent vg_data
```

**A VDO volume that exhausts physical space causes write errors and filesystem corruption**, exactly like a full thin pool. Alert on physical usage, not on what `df` reports.

VDO suits backup targets, virtual machine images and container registries — workloads with heavy duplication. It is a poor fit for already-compressed data (media, encrypted files), where it costs CPU and saves nothing.

## Which to use

| Need | Use |
| --- | --- |
| Resize volumes, standard and portable | **LVM** |
| Pooled storage with easy snapshots, RHEL | **Stratis** |
| Deduplication and compression | **VDO** |
| Snapshots and checksums, non-RHEL | **Btrfs** or ZFS |
| Redundancy | **mdadm** or LVM RAID |

For exam purposes: learn LVM thoroughly, recognise the others. For production: LVM unless you have a specific reason, because it is what every Linux administrator already knows.

## Exam traps

1. **A Stratis mount without `x-systemd.requires=stratisd.service`** fails at boot.
2. **Reading `df` on Stratis or VDO.** Watch the pool's physical usage instead.
3. **A VDO volume running out of physical space** behaves like a full thin pool.
4. **`mkfs.xfs` without `-K` on VDO**, which issues a pointless full discard.
