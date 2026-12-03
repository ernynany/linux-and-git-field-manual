# System and hardware inventory

The first thing you do on an unfamiliar machine. These commands answer "what am I logged into?" in about thirty seconds.

## Identity and kernel

```bash
uname -a               # everything in one line
uname -r               # kernel release, e.g. 5.14.0-427.el9.x86_64
uname -s               # kernel name: Linux
uname -m               # architecture: x86_64, aarch64
uname -n               # the node name (hostname)

hostname               # short hostname
hostname -f            # fully qualified
hostnamectl            # hostname, OS, kernel, architecture, virtualisation, machine ID
hostnamectl status

cat /etc/os-release    # distribution name and version - works everywhere
cat /proc/version
cat /etc/machine-id    # unique per installation
```

`uname -r` is a frequent exam answer, and the exact format matters: `5.14.0-427.el9.x86_64` is the *release*, while `uname -v` gives the build version, which is a different thing.

`hostnamectl` is the best single command here — one screen with the OS, kernel, architecture and, usefully, whether you are inside a VM or container:

```
   Static hostname: node1.lab.example.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: 3f2a9c1e5b7d4e8a9c217d4e5f6a8b90
  Operating System: Rocky Linux 9.4 (Blue Onyx)
            Kernel: Linux 5.14.0-427.el9.x86_64
      Architecture: x86-64
   Virtualization: kvm
```

```bash
systemd-detect-virt            # kvm, vmware, docker, lxc, or 'none' on bare metal
systemd-detect-virt --container
```

## CPU

```bash
lscpu                   # the readable summary
lscpu -e                # one line per logical CPU, with core and socket mapping
nproc                   # how many logical CPUs - use this in scripts
cat /proc/cpuinfo       # the raw detail, one block per logical CPU
grep -c ^processor /proc/cpuinfo
grep 'model name' /proc/cpuinfo | uniq
```

The fields to read in `lscpu`:

| Field | Meaning |
| --- | --- |
| `CPU(s)` | logical CPUs the OS sees |
| `Thread(s) per core` | 2 means hyper-threading is on |
| `Core(s) per socket`, `Socket(s)` | the physical layout |
| `Model name` | the actual processor |
| `Virtualization` | VT-x or AMD-V, needed to run VMs |
| `Hypervisor vendor` | present only inside a VM |
| `Flags` | CPU features; `grep` for `aes`, `avx2`, `vmx` |
| `NUMA node(s)` | matters for large-memory tuning |

```bash
lscpu | grep -E 'Model name|Socket|Thread|^CPU\(s\)'
lscpu | grep -o 'vmx\|svm'         # virtualisation support present?
```

## Memory

```bash
free -h                 # human readable
free -m                 # in MiB
free -h -s 2            # refresh every 2 seconds
free -h --si            # powers of 1000 instead of 1024

cat /proc/meminfo       # everything, in detail
swapon --show           # active swap devices
vmstat -s               # a statistics summary
```

Reading `free -h` correctly is a skill in itself:

```
               total        used        free      shared  buff/cache   available
Mem:            15Gi       4.2Gi       1.1Gi       284Mi        10Gi        10Gi
Swap:          4.0Gi          0B       4.0Gi
```

**Ignore the `free` column — read `available`.** Linux deliberately uses nearly all spare RAM for the page cache (`buff/cache`), and gives it back the instant an application needs it. A machine showing 1.1 GiB "free" and 10 GiB "available" is healthy, not short of memory. People page endlessly over this.

Swap in use is not automatically a problem either; swap *activity* is. Check with `vmstat 1` and read the `si`/`so` columns — sustained non-zero values mean real memory pressure.

## Block devices and storage

```bash
lsblk                   # the tree of disks, partitions and mounts
lsblk -f                # with filesystem type, UUID and label
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID
lsblk -d                # whole disks only

df -h                   # free space per mounted filesystem
df -hT                  # with the filesystem type
df -i                   # inode usage - check this when df -h looks fine

blkid                   # UUIDs and types of every block device
sudo fdisk -l           # partition tables
sudo parted -l
lsscsi                  # SCSI/SATA devices, if installed
sudo smartctl -a /dev/sda     # drive health (smartmontools)
```

`lsblk -f` is the single most useful storage command: one screen showing every device, its filesystem, its UUID and where it is mounted. It is also where you copy the UUID from when writing `/etc/fstab`.

## PCI, USB and devices

```bash
lspci                   # every PCI device
lspci -v                # verbose, with drivers in use
lspci -nn               # with numeric vendor:device IDs - for driver hunting
lspci -k                # kernel driver and modules per device

lsusb
lsusb -v
lsusb -t                # as a tree

lsmod                   # loaded kernel modules
modinfo e1000e          # details of one module
sudo dmidecode -t system        # manufacturer, model, serial
sudo dmidecode -t memory        # DIMM slots and sizes
sudo dmidecode -t bios
sudo dmidecode -s system-serial-number

sudo lshw -short        # a full hardware tree, if installed
sudo hwinfo --short     # SUSE's tool, sometimes present
inxi -Fxz               # friendly summary, if installed
```

`lspci -k` answers "is there a driver for this card?" — if `Kernel driver in use` is missing, that is your problem.

`dmidecode` reads the firmware's hardware tables, so it is how you get the serial number for a support call without opening the rack.

## Uptime, load and who is here

```bash
uptime                  # time, uptime, users, load averages
uptime -p               # 'up 3 weeks, 2 days'
uptime -s               # the boot timestamp
w                       # logged-in users and what they are running
who                     # simpler
who -b                  # last boot time
last                    # login history, from /var/log/wtmp
last -n 20
lastb                   # FAILED logins, from /var/log/btmp (root only)
lastlog                 # the last login of every account
id                      # your own UID, GID and groups
whoami
```

`last reboot` and `lastb` are the two to remember: the first tells you whether the machine restarted unexpectedly, the second whether someone is trying to break in.

## Boot and firmware

```bash
sudo dmesg | less               # the kernel ring buffer
sudo dmesg -T                   # with human-readable timestamps
sudo dmesg -l err,crit          # errors only
sudo dmesg -w                   # follow, like tail -f

journalctl -b                   # this boot's journal
journalctl -b -1                # the previous boot
journalctl -p err -b            # errors this boot
journalctl --list-boots

systemd-analyze                 # how long the boot took
systemd-analyze blame           # the slowest units
systemd-analyze critical-chain  # the critical path

[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

That last line is the quickest way to tell UEFI from legacy BIOS, and it determines everything about how you fix a boot problem later.

## A thirty-second triage script

Worth keeping in your notes — run this on any machine you have just been handed:

```bash
#!/usr/bin/env bash
echo "=== Identity ==="
hostnamectl | sed 's/^/  /'
echo "=== Uptime and load ==="
uptime
echo "=== CPU ==="
lscpu | grep -E '^CPU\(s\)|Model name|Hypervisor'
echo "=== Memory ==="
free -h
echo "=== Disks ==="
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
echo "=== Filesystem usage ==="
df -hT -x tmpfs -x devtmpfs
echo "=== Inodes ==="
df -i -x tmpfs -x devtmpfs
echo "=== Network ==="
ip -br addr
ip route | head -3
echo "=== Failed units ==="
systemctl --failed --no-pager
echo "=== Recent errors ==="
journalctl -p err -b --no-pager | tail -20
```

The last two sections are the ones that usually find the problem.

## Exam traps

1. **`uname -r` versus `uname -v`.** The task almost always wants `-r`, the kernel release.
2. **Reading `free`'s "free" column.** Report `available`.
3. **`df -h` shows space but writes fail.** Check `df -i` for inode exhaustion.
4. **`/proc/cpuinfo` counts logical CPUs.** With hyper-threading, that is twice the physical core count; `lscpu` shows both.
5. **`dmidecode` needs root** and returns nothing useful inside most VMs and containers.
6. **`dmesg` without `-T`** prints seconds since boot, which is almost impossible to correlate with a log timestamp.
