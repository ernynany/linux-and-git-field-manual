# Kernel management

## Kernels install alongside, never replacing

The kernel is the one package that is **installed in parallel** rather than upgraded in place. The old kernel stays bootable, which is your safety net: if a new kernel does not boot, you choose the previous entry at the GRUB menu.

```bash
uname -r                                 # the RUNNING kernel

# What is installed
rpm -q kernel                            # RHEL
dpkg -l | grep linux-image               # Debian/Ubuntu
ls /boot/vmlinuz-*
```

**`uname -r` and the newest installed kernel differ after an update until you reboot.** That is normal, and it is also why a task that says "install the latest kernel" is not finished until the reboot.

## Installing and updating

```bash
# RHEL
sudo dnf install -y kernel
sudo dnf update kernel
sudo dnf install -y kernel-devel kernel-headers      # for building modules

# Debian/Ubuntu
sudo apt install -y linux-image-generic
sudo apt install -y linux-headers-$(uname -r)
sudo apt install -y linux-image-6.8.0-45-generic     # a specific one

# Then
sudo reboot
uname -r                                 # confirm
```

## Removing old kernels — and keeping `/boot` from filling

A full `/boot` makes the next kernel update fail with an obscure error, and it is one of the most common real-world Linux problems.

```bash
df -h /boot
```

**RHEL** limits this automatically:

```bash
grep installonly /etc/dnf/dnf.conf
# installonly_limit=3

# Remove the oldest beyond the limit
sudo dnf remove --oldinstallonly --setopt installonly_limit=2 kernel

# Or by name, carefully
rpm -q kernel
sudo dnf remove kernel-5.14.0-362.el9
```

**Debian/Ubuntu:**

```bash
sudo apt autoremove --purge

# See what would go
dpkg -l | grep linux-image
sudo apt purge linux-image-6.8.0-31-generic linux-headers-6.8.0-31-generic

# Everything except the running kernel and the newest
dpkg -l 'linux-image-*' | awk '/^ii/{print $2}' | \
  grep -v "$(uname -r)" | head -n -1 | xargs -r sudo apt purge -y
```

**Never remove the running kernel.** `uname -r` tells you which that is, and both package managers normally protect it — but a forced removal will succeed and leave an unbootable system.

If `/boot` is already full and `apt` cannot run:

```bash
ls -lh /boot
# Remove the files of ONE old kernel by hand to make room
sudo rm -f /boot/vmlinuz-6.8.0-31-generic /boot/initrd.img-6.8.0-31-generic \
           /boot/System.map-6.8.0-31-generic /boot/config-6.8.0-31-generic
# Then let the package manager tidy the database
sudo apt --fix-broken install
sudo apt autoremove --purge
sudo update-grub
```

## Choosing which kernel boots

```bash
# RHEL
sudo grubby --default-kernel
sudo grubby --info=ALL | grep -E '^(index|kernel|title)'
sudo grubby --set-default /boot/vmlinuz-5.14.0-427.el9.x86_64
sudo grub2-set-default 0

# Debian/Ubuntu
awk -F\' '/^menuentry|^\s+menuentry/ {print i++ ": " $2}' /boot/grub/grub.cfg
sudo grub-set-default 'Advanced options for Ubuntu>Ubuntu, with Linux 6.8.0-45-generic'
sudo update-grub

# Boot a different kernel ONCE - the safe way to test on a remote machine
sudo grub2-reboot 1       # RHEL
sudo grub-reboot 1        # Debian
sudo reboot
```

`grub-reboot` is the one that matters for remote work: if the test kernel fails to boot, a power cycle returns you to the working one automatically.

## Out-of-tree modules and DKMS

Third-party drivers — NVIDIA, VirtualBox, some storage and network cards — are compiled against a specific kernel. Install a new kernel and they stop working, unless DKMS rebuilds them.

**DKMS** (Dynamic Kernel Module Support) does exactly that: it keeps the module source and recompiles automatically on every kernel update.

```bash
# RHEL - DKMS comes from EPEL
sudo dnf install -y epel-release
sudo dnf install -y dkms kernel-devel

# Debian/Ubuntu
sudo apt install -y dkms linux-headers-$(uname -r)

# Status
dkms status

# Register, build and install a module
sudo dkms add -m mymodule -v 1.0
sudo dkms build -m mymodule -v 1.0
sudo dkms install -m mymodule -v 1.0
sudo dkms remove -m mymodule -v 1.0 --all

# Rebuild everything for the current kernel
sudo dkms autoinstall
```

**`kernel-devel` / `linux-headers` must match the kernel you are building for**, not just the one running. After a kernel update, install the matching headers before rebooting if you want DKMS to succeed on the first try.

```bash
# RHEL - headers for every installed kernel
sudo dnf install -y kernel-devel-$(uname -r)
rpm -q kernel kernel-devel     # these lists should match

# Debian/Ubuntu - the metapackage tracks the generic kernel automatically
sudo apt install -y linux-headers-generic
```

Under Secure Boot, DKMS modules must be signed or they will not load:

```bash
mokutil --sb-state
sudo modprobe mymodule
# modprobe: ERROR: could not insert 'mymodule': Key was rejected by service

# Enrol a machine owner key
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
sudo reboot      # complete the enrolment in the MOK manager
```

## Live patching

For kernels that cannot be rebooted:

```bash
# RHEL - kpatch, for critical CVEs on supported kernels
sudo dnf install -y kpatch kpatch-dnf
sudo dnf kpatch auto
sudo kpatch list

# Ubuntu - Livepatch, with an Ubuntu Pro subscription
sudo pro attach <token>
sudo pro enable livepatch
canonical-livepatch status
```

Live patching covers security fixes only, not feature or driver updates, so it delays a reboot rather than removing the need for one.

## Checking what your kernel supports

```bash
uname -r
uname -a
cat /proc/version

# The configuration it was built with
zcat /proc/config.gz 2>/dev/null | grep CONFIG_CGROUPS
grep CONFIG_CGROUPS /boot/config-$(uname -r)

# Loaded modules, and what is available
lsmod
ls /lib/modules/$(uname -r)/kernel/drivers/net/
modinfo e1000e
modprobe --dry-run --first-time somemodule

# Tunables
sysctl -a | grep vm.
```

`grep CONFIG_... /boot/config-$(uname -r)` answers "does this kernel support X?" without rebooting or guessing.

## Verifying a kernel task

```bash
rpm -q kernel                 # or: dpkg -l | grep linux-image
uname -r                      # is the new one running?
ls /boot/vmlinuz-*
df -h /boot                   # did the old ones get cleaned up?
sudo grubby --default-kernel  # which will boot next
cat /proc/cmdline             # did the parameters apply?
dkms status                   # did third-party modules rebuild?
```

## Exam traps

1. **Not rebooting.** The task is not complete until `uname -r` shows the new kernel.
2. **A full `/boot`** making the update fail. Clean old kernels first.
3. **Removing the running kernel.**
4. **Mismatched `kernel-devel`**, so DKMS fails after an update.
5. **Secure Boot rejecting an unsigned module** with a message that never says "Secure Boot".
6. **Setting the default kernel but not regenerating GRUB** on Debian.
7. **Testing a new kernel on a remote machine without `grub-reboot`**, leaving it unbootable with no console.
