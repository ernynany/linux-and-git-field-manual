# Build a practice lab

You cannot pass a performance-based exam by reading. Build three virtual machines with spare disks, break them deliberately, and fix them against the clock. Everything in this manual can be practised on the lab below, and it costs nothing.

## The minimum useful lab

| Machine | Role | RAM | vCPU | Disks |
| --- | --- | --- | --- | --- |
| `node1` | the system under test — all RHCSA/LFCS drills | 2 GB | 2 | 20 GB root, plus 2 × 5 GB spare |
| `node2` | the other end: NFS server, SSH target, Ansible managed node | 1 GB | 1 | 20 GB root, plus 1 × 5 GB spare |
| `control` | Ansible control node, and your jump box | 2 GB | 2 | 20 GB root |

The spare disks matter more than anything else in the table. Partitioning, LVM, RAID, LUKS and `fstab` tasks all need block devices you are willing to destroy, and you cannot practise them on the disk holding your root filesystem.

If your host has 8 GB of RAM, run `node1` and `node2` and skip `control` until you reach the Automation chapter.

## Choosing a hypervisor

| Host | Use | Why |
| --- | --- | --- |
| Linux | KVM with `virt-manager` or `virsh` | Native, free, and you practise the same `libvirt` commands the Containers & VMs chapter covers |
| Windows | Hyper-V, or VirtualBox | Hyper-V is built in on Pro editions; VirtualBox is simpler to snapshot |
| macOS (Intel) | VirtualBox or VMware Fusion | Both run x86 RHEL and Ubuntu directly |
| macOS (Apple Silicon) | UTM, or Parallels | You must use the **aarch64** installer images; RHEL and Ubuntu both publish them |
| Any, Ubuntu only | `multipass launch` | One command per VM, seconds to build, ideal for Ansible drills |

For Red Hat practice, a no-cost **Red Hat Developer Subscription** gives you RHEL licences for up to 16 systems, which is the closest match to the exam environment. Rocky Linux and AlmaLinux are binary-compatible alternatives that need no account.

## Creating the VMs on a Linux host

```bash
# Install the virtualisation stack
# RHEL / Rocky / Alma
sudo dnf install -y qemu-kvm libvirt virt-install virt-manager
# Debian / Ubuntu
sudo apt install -y qemu-kvm libvirt-daemon-system virtinst virt-manager

sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt "$USER"   # log out and back in
```

Then build a machine with its spare disks attached from the start:

```bash
sudo virt-install \
  --name node1 \
  --memory 2048 --vcpus 2 \
  --disk size=20 \
  --disk size=5 \
  --disk size=5 \
  --cdrom /var/lib/libvirt/images/rocky-9.iso \
  --os-variant rocky9 \
  --network network=default \
  --graphics spice
```

For Ubuntu drills, `multipass` is far quicker:

```bash
multipass launch 24.04 --name node1 --cpus 2 --memory 2G --disk 20G
multipass shell node1
```

## Practising storage without spare disks

If you cannot add disks — a laptop VM, a cloud instance, a container — a loopback file is a real block device as far as the kernel is concerned. Partitioning, `pvcreate`, `mkfs`, `mount`, `mdadm` and `cryptsetup` all work on it:

```bash
# Create two 2 GiB fake disks
sudo mkdir -p /var/lab
sudo truncate -s 2G /var/lab/disk1.img
sudo truncate -s 2G /var/lab/disk2.img

# Attach them; -P reads any partition table, --show prints the device name
sudo losetup -fP --show /var/lab/disk1.img    # -> /dev/loop0
sudo losetup -fP --show /var/lab/disk2.img    # -> /dev/loop1

lsblk /dev/loop0 /dev/loop1
```

Tearing the practice down again:

```bash
sudo umount /mnt/practice 2>/dev/null
sudo vgchange -an labvg 2>/dev/null
sudo losetup -d /dev/loop0 /dev/loop1
sudo rm -f /var/lab/disk*.img
```

The one thing loop devices cannot teach you is behaviour that depends on real hardware — disk failure simulation beyond `mdadm --fail`, and firmware-level boot problems. Everything on the exam objectives works.

## Network setup

Put all three machines on one NAT or host-only network so they can reach each other by name. Give each a fixed address and write them into `/etc/hosts` on every machine, including the host:

```bash
# /etc/hosts on all three
192.168.122.11  node1 node1.lab.example.com
192.168.122.12  node2 node2.lab.example.com
192.168.122.10  control control.lab.example.com
```

Name resolution by `/etc/hosts` is enough for every drill in this manual and avoids building a DNS server before you need one. The Networking chapter shows how to add one when you want the practice.

## Snapshot discipline

This is what turns a lab into a trainer. Take a clean snapshot *before* each drill, and roll back after — so you can repeat the same task until it is automatic, and so a destroyed system costs thirty seconds rather than an evening.

```bash
# libvirt
sudo virsh snapshot-create-as node1 clean "fresh install"
sudo virsh snapshot-revert   node1 clean
sudo virsh snapshot-list     node1

# VirtualBox
VBoxManage snapshot node1 take clean
VBoxManage snapshot node1 restore clean
```

## How to drill

Four rules, and they are the difference between knowing the material and passing:

1. **Close this manual.** If you need it open, you are still learning the chapter, not drilling it.
2. **No internet.** The exam gives you `man`, `info`, `--help` and `/usr/share/doc`. Practise finding things there, because the habit of reaching for a search engine is the one that fails you on the day.
3. **Set a timer.** Thirty minutes for a set of five tasks. Running out of time is itself useful information about which commands you still have to look up.
4. **Reboot, then verify.** Every drill ends with `sudo reboot` and a re-check of what you configured. This is the single highest-yield habit in exam preparation, because it is exactly how you are marked.

A practical weekly rhythm: read one chapter, drill its tasks the next day, then re-drill the previous week's chapter cold. The second pass is where the knowledge sticks.
