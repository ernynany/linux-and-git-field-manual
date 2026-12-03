# initramfs and kernel parameters

## Why an initramfs exists

The kernel has to mount the root filesystem, but the root filesystem may be on LVM, on software RAID, inside LUKS encryption, or on an NVMe or iSCSI device whose driver is a module — and the modules live on the root filesystem. A chicken-and-egg problem.

The **initramfs** (initial RAM filesystem) solves it: a compressed cpio archive, loaded into memory by the bootloader, containing just enough drivers and tools to find and mount the real root. Once that succeeds, it pivots to the real root and execs the real `init`.

```bash
ls -lh /boot/initramfs-*.img       # RHEL
ls -lh /boot/initrd.img-*          # Debian/Ubuntu
```

## Looking inside

```bash
# RHEL
sudo lsinitrd /boot/initramfs-$(uname -r).img | less
sudo lsinitrd /boot/initramfs-$(uname -r).img | grep -i nvme
sudo lsinitrd --unpack /boot/initramfs-$(uname -r).img -d /tmp/initrd

# Debian/Ubuntu
sudo lsinitramfs /boot/initrd.img-$(uname -r) | less
sudo unmkinitramfs /boot/initrd.img-$(uname -r) /tmp/initrd

# The manual way, on either
mkdir /tmp/initrd && cd /tmp/initrd
sudo zcat /boot/initrd.img-$(uname -r) | cpio -idmv
```

This is how you answer "is the driver for this disk controller present?" after a hardware change that stopped the system booting.

## Rebuilding

You must rebuild after: adding or changing a storage driver, changing LVM or RAID layout for the root device, adding a LUKS device, changing `/etc/crypttab`, or updating `dracut`/`initramfs-tools` configuration.

```bash
# RHEL - dracut
sudo dracut -f                                        # current kernel
sudo dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
sudo dracut -f --regenerate-all                       # every installed kernel
sudo dracut -fv                                       # verbose
sudo dracut -f --add-drivers "nvme megaraid_sas"
sudo dracut -f --omit-drivers "floppy"
sudo dracut -f --no-hostonly                          # include EVERY driver - portable

# Debian/Ubuntu - initramfs-tools
sudo update-initramfs -u                              # update current
sudo update-initramfs -u -k all                       # every kernel
sudo update-initramfs -c -k $(uname -r)               # create
sudo mkinitramfs -o /boot/initrd.img-$(uname -r) $(uname -r)
```

**Always back up the working image before rebuilding.** A broken initramfs means the system will not boot at all, and recovery requires rescue media:

```bash
sudo cp /boot/initramfs-$(uname -r).img{,.bak}
sudo dracut -f
# If it fails, boot the previous kernel from the GRUB menu and restore
```

**`--no-hostonly` matters when cloning.** By default `dracut` includes only the drivers this machine needs. An image built on one machine will not boot on different hardware; `--no-hostonly` builds a universal image.

Configuration:

```bash
# RHEL
cat /etc/dracut.conf
ls /etc/dracut.conf.d/
sudo tee /etc/dracut.conf.d/mydrivers.conf >/dev/null <<'EOF'
add_drivers+=" nvme megaraid_sas "
EOF

# Debian/Ubuntu
cat /etc/initramfs-tools/initramfs.conf
cat /etc/initramfs-tools/modules          # one module name per line
```

Note the spaces inside the quotes in `add_drivers+=" ... "` — dracut requires them.

## `rd.break` — a shell inside the initramfs

On RHEL this is the supported route to reset a forgotten root password, and it is a standard exam task. The initramfs shell runs **before** the real root is mounted at `/`, so the real root appears under `/sysroot`.

```bash
# At the GRUB menu: press e, add rd.break to the linux line, Ctrl-x

# You land at:  switch_root:/#
mount -o remount,rw /sysroot      # /sysroot is mounted read-only
chroot /sysroot                   # become the real system
passwd root                       # set the new password
touch /.autorelabel                # REQUIRED: SELinux must relabel
exit
exit                              # boot continues; the relabel takes a few minutes
```

**`touch /.autorelabel` is the step people forget.** Without it, `/etc/shadow` carries the wrong SELinux context after being written from the initramfs, and nobody can log in — which looks exactly like the password reset failing. The relabel runs once at the next boot and reboots again automatically.

If you forget and are now locked out, boot with `enforcing=0`, log in, then:

```bash
sudo restorecon -v /etc/shadow
# or
sudo touch /.autorelabel && sudo reboot
```

## Kernel parameters

```bash
cat /proc/cmdline                 # what this boot actually used
sudo dmesg | head -20             # the kernel's own record of them
```

The parameters worth knowing:

| Parameter | Effect |
| --- | --- |
| `root=UUID=...` | which device is the root filesystem |
| `ro` / `rw` | mount root read-only (normal) or read-write |
| `quiet` | suppress most boot messages |
| `splash` | graphical boot screen |
| `nomodeset` | no kernel graphics driver — fixes a blank screen |
| `single`, `1`, `systemd.unit=rescue.target` | single-user mode |
| `systemd.unit=emergency.target` | minimal shell, root read-only |
| `init=/bin/bash` | run bash instead of systemd |
| `rd.break` | shell in the initramfs (dracut) |
| `break=mount` | the Debian equivalent |
| `selinux=0` | disable SELinux entirely |
| `enforcing=0` | SELinux permissive this boot |
| `rd.lvm.lv=vg/lv` | activate this logical volume early |
| `rd.luks.uuid=...` | unlock this LUKS device early |
| `net.ifnames=0 biosdevname=0` | revert to `eth0`-style names |
| `mem=4G` | limit visible memory |
| `maxcpus=2`, `nosmt` | limit CPUs; disable hyper-threading |
| `panic=30` | reboot 30 seconds after a kernel panic |
| `systemd.mask=foo.service` | skip a unit that hangs the boot |
| `systemd.log_level=debug` | verbose systemd output |
| `console=ttyS0,115200n8` | serial console |

Setting them permanently was covered in the GRUB2 section: `/etc/default/grub` plus a regeneration, or `grubby --update-kernel=ALL --args=` on RHEL.

## Runtime kernel tunables — `sysctl`

Different from boot parameters: these can be changed while running.

```bash
sysctl -a                              # every tunable
sysctl net.ipv4.ip_forward             # read one
sudo sysctl -w net.ipv4.ip_forward=1   # set, until reboot
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward    # identical

# Permanent - a drop-in, not /etc/sysctl.conf
sudo tee /etc/sysctl.d/99-custom.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
vm.swappiness = 10
kernel.panic = 30
fs.file-max = 2097152
EOF

sudo sysctl --system                   # apply every file, in order
sudo sysctl -p /etc/sysctl.d/99-custom.conf    # apply just one
sysctl net.ipv4.ip_forward             # verify
```

Files are read from `/usr/lib/sysctl.d/`, `/run/sysctl.d/` and `/etc/sysctl.d/` in lexical order, with `/etc` winning. A `99-` prefix puts yours last.

**Every `sysctl` exam task has two halves**: set it now with `-w`, and make it permanent with a drop-in. Doing only the first fails the reboot check.

## Kernel modules

```bash
lsmod                                  # loaded modules
lsmod | grep nvme
modinfo e1000e                         # description, parameters, dependencies
modinfo -p e1000e                      # just the parameters

sudo modprobe vfat                     # load, with dependencies
sudo modprobe -r vfat                  # unload
sudo modprobe -v dummy numdummies=2    # with a parameter
sudo insmod /path/to/module.ko         # load one file, no dependency handling
sudo rmmod dummy

# Load at boot
echo 'vfat' | sudo tee /etc/modules-load.d/vfat.conf

# Set a parameter permanently
echo 'options e1000e InterruptThrottleRate=3' | \
  sudo tee /etc/modprobe.d/e1000e.conf

# Blacklist a module
sudo tee /etc/modprobe.d/blacklist-nouveau.conf >/dev/null <<'EOF'
blacklist nouveau
options nouveau modeset=0
EOF
sudo dracut -f            # or: sudo update-initramfs -u
```

A blacklist only takes effect after the initramfs is rebuilt, because the module may be loaded from there before `/etc/modprobe.d` is ever read. This is why "I blacklisted it and it still loads" happens.

## Exam traps

1. **Forgetting `touch /.autorelabel`** after a `rd.break` password reset. The system boots and nobody can log in.
2. **`/sysroot` is read-only** in the initramfs shell. `mount -o remount,rw /sysroot` first.
3. **Not rebuilding the initramfs** after changing storage layout or `/etc/crypttab`.
4. **No backup before `dracut -f`.** A broken image means rescue media.
5. **`sysctl -w` without a drop-in file.** Fails the persistence check.
6. **Blacklisting without rebuilding the initramfs.**
7. **`--no-hostonly`** needed when an image must boot on other hardware.
