# Swap

## What swap is actually for

Swap is disk space the kernel uses to hold memory pages that are not being used. Its purpose is **not** to extend RAM — a system actively swapping is painfully slow. It exists so that genuinely idle pages can be evicted to make room for page cache and active work, and so that a memory spike causes slowness rather than the OOM killer.

```bash
free -h
swapon --show
swapon -s                      # the older form
cat /proc/swaps
```

**"Swap is in use" is not a problem; "swap is busy" is.** Check the rate, not the amount:

```bash
vmstat 1 5
#   si   so    <- swap in, swap out per second
```

Sustained non-zero `si`/`so` means real memory pressure. A few hundred megabytes of swap in use with zero traffic is a healthy system that parked some idle pages.

## Adding a swap partition

```bash
# 1. Create and type the partition
sudo parted -s /dev/sdb mkpart primary linux-swap 2GiB 4GiB
sudo parted -s /dev/sdb set 2 swap on
sudo partprobe /dev/sdb

# 2. Format it
sudo mkswap -L swapvol /dev/sdb2

# 3. Activate now
sudo swapon /dev/sdb2
swapon --show

# 4. Make it permanent - by UUID
UUID=$(sudo blkid -s UUID -o value /dev/sdb2)
echo "UUID=$UUID  none  swap  defaults  0 0" | sudo tee -a /etc/fstab
sudo swapon -a
free -h
```

Note the `fstab` fields: mount point is `none`, type is `swap`, and both dump and pass are `0`.

## Adding a swap file

Often better than a partition: it can be created, resized and removed with no repartitioning.

```bash
# Allocate - must NOT be sparse, and must be mode 0600
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
# or, faster, on filesystems that support it
sudo fallocate -l 2G /swapfile

sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show

# Permanent
echo '/swapfile  none  swap  defaults  0 0' | sudo tee -a /etc/fstab
```

**`chmod 600` is mandatory.** `swapon` refuses a world-readable swap file — and rightly, since it contains whatever was in memory.

**`fallocate` does not work for swap files on XFS or Btrfs** because it can create a file with unwritten extents. If `swapon` reports "swapon failed: Invalid argument", recreate the file with `dd`.

On Btrfs a swap file needs more care still:

```bash
sudo btrfs subvolume create /swap
sudo chattr +C /swap                      # disable copy-on-write
sudo dd if=/dev/zero of=/swap/swapfile bs=1M count=2048
sudo chmod 600 /swap/swapfile
sudo mkswap /swap/swapfile
sudo swapon /swap/swapfile
```

## Swap on LVM

```bash
sudo lvcreate -L 4G -n lv_swap vg_data
sudo mkswap /dev/vg_data/lv_swap
sudo swapon /dev/vg_data/lv_swap

UUID=$(sudo blkid -s UUID -o value /dev/vg_data/lv_swap)
echo "UUID=$UUID  none  swap  defaults  0 0" | sudo tee -a /etc/fstab
```

Resizing swap on LVM requires taking it offline, because `mkswap` rewrites the header:

```bash
sudo swapoff /dev/vg_data/lv_swap
sudo lvextend -L +2G /dev/vg_data/lv_swap
sudo mkswap /dev/vg_data/lv_swap          # the UUID CHANGES here
sudo swapon /dev/vg_data/lv_swap

# Update fstab with the new UUID
sudo blkid /dev/vg_data/lv_swap
```

**`mkswap` generates a new UUID**, so the `fstab` line must be updated or the next boot fails to find it. This catches people.

## Removing swap

```bash
sudo swapoff /swapfile
sudo sed -i '/swapfile/d' /etc/fstab
sudo rm -f /swapfile

sudo swapoff -a                 # disable ALL swap
free -h
```

`swapoff` must move everything currently swapped back into RAM, so it fails if there is not enough free memory — and it can take a long time. Check `free -h` first.

## Priorities

When several swap areas exist, priority decides the order. Equal priorities are striped across, which is faster.

```bash
sudo swapon -p 10 /dev/sdb2
swapon --show
#   NAME       TYPE      SIZE USED PRIO
#   /dev/sdb2  partition   2G   0B   10
#   /swapfile  file        2G   0B   -2

# In fstab
UUID=...   none  swap  defaults,pri=10  0 0
/swapfile  none  swap  defaults,pri=5   0 0
```

Higher numbers are used first. Give a fast SSD swap area a high priority and a spinning-disk one a low priority, or give two SSDs the same priority so they stripe.

## `swappiness` and related tunables

```bash
cat /proc/sys/vm/swappiness              # 60 is the usual default
sudo sysctl vm.swappiness=10             # now

# Permanent
sudo tee /etc/sysctl.d/99-swap.conf >/dev/null <<'EOF'
vm.swappiness = 10
vm.vfs_cache_pressure = 50
EOF
sudo sysctl --system
```

| Value | Behaviour |
| --- | --- |
| `0` | swap only to avoid an out-of-memory condition |
| `1`–`10` | **servers, databases** — keep application memory resident |
| `60` | the default; balanced for desktops |
| `100` | swap aggressively, favouring page cache |

`vm.swappiness=0` does **not** disable swap, and on current kernels it makes the OOM killer more likely. For a database server, `10` is the usual recommendation; `1` if the vendor insists.

## zram — compressed swap in RAM

Compressed swap held in memory. Counter-intuitive but effective: compressing a page and keeping it in RAM is far faster than writing it to disk, and typically gives 2–3x compression.

```bash
# RHEL
sudo dnf install -y zram-generator
sudo tee /etc/systemd/zram-generator.conf >/dev/null <<'EOF'
[zram0]
zram-size = min(ram / 2, 4096)
compression-algorithm = zstd
EOF
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service

# Debian/Ubuntu
sudo apt install -y zram-tools
sudo vim /etc/default/zramswap
sudo systemctl restart zramswap

swapon --show
zramctl
```

Fedora and Ubuntu now enable zram by default on new installs. It is a good default for laptops, containers and memory-constrained virtual machines.

## How much swap?

Red Hat's current guidance, roughly:

| RAM | Swap | With hibernation |
| --- | --- | --- |
| ≤ 2 GB | 2 × RAM | 3 × RAM |
| 2–8 GB | = RAM | 2 × RAM |
| 8–64 GB | at least 4 GB | 1.5 × RAM |
| > 64 GB | at least 4 GB | not recommended |

Hibernation needs swap at least the size of RAM, because the whole of memory is written there. Without hibernation, a few gigabytes is plenty on a large server — the old "twice RAM" rule dates from machines with 64 MB.

## Verifying swap work

```bash
swapon --show
free -h
cat /proc/swaps
grep swap /etc/fstab
sudo swapoff -a && sudo swapon -a && swapon --show    # prove fstab is correct
```

That last line is the real test: it proves the `fstab` entry works, which a reboot would otherwise be needed to confirm.

## Exam traps

1. **Swap file not mode `0600`.** `swapon` refuses it.
2. **`fallocate` on XFS or Btrfs** producing an unusable swap file. Use `dd`.
3. **Forgetting `mkswap` changes the UUID** after resizing.
4. **No `fstab` entry**, so swap disappears at reboot.
5. **Wrong `fstab` fields** — mount point is `none`, pass and dump are `0`.
6. **`swapoff` failing** because there is not enough RAM to take the pages back.
7. **Thinking `vm.swappiness=0` disables swap.** It does not.
