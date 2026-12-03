# Firmware: BIOS and UEFI

## Which one am I on?

Everything about repairing a broken boot depends on this answer, so establish it first:

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo 'BIOS (legacy)'

# Confirm, and see more
ls /sys/firmware/efi/efivars | head
sudo efibootmgr -v                 # only works on UEFI
sudo dmidecode -t bios | head
```

The presence of `/sys/firmware/efi` is the definitive test. A machine installed in legacy mode does not have it, even if the hardware supports UEFI.

## The two models compared

|  | Legacy BIOS | UEFI |
| --- | --- | --- |
| Bootloader lives in | the **MBR** — the first 512 bytes of the disk | a file on the **ESP**, a FAT32 partition |
| Partition table | MBR (4 primary partitions, 2 TiB limit) | GPT (128 partitions, 9.4 ZiB) |
| Boot entries | none — the firmware just runs the MBR code | stored in NVRAM, managed with `efibootmgr` |
| Config directory | `/boot/grub2/` (RHEL), `/boot/grub/` (Debian) | `/boot/efi/EFI/<distro>/` |
| Secure Boot | not available | available |
| Repair tool | `grub2-install /dev/sda` | `grub2-install` is usually unnecessary |

## The EFI System Partition

On UEFI the firmware reads a FAT32 partition, conventionally mounted at `/boot/efi`, and runs a `.efi` binary from it.

```bash
lsblk -f | grep -i efi
mount | grep efi
# /dev/sda1 on /boot/efi type vfat (rw,relatime,...)

sudo ls -R /boot/efi/EFI/
# EFI/BOOT/BOOTX64.EFI        the fallback path every firmware tries
# EFI/rocky/grubx64.efi       the distribution's bootloader
# EFI/rocky/shimx64.efi       the Secure Boot shim
# EFI/rocky/grub.cfg

findmnt /boot/efi
df -h /boot/efi
```

**The ESP must be VFAT and must not be encrypted or on LVM** — firmware can read nothing else. It is typically 200–600 MB; if it fills, kernel updates fail.

In `/etc/fstab` it looks like:

```
UUID=A1B2-C3D4  /boot/efi  vfat  umask=0077,shortname=winnt  0 2
```

## `efibootmgr` — the boot entries

```bash
sudo efibootmgr -v
```

```
BootCurrent: 0002
Timeout: 1 seconds
BootOrder: 0002,0000,0001
Boot0000* UiApp
Boot0001* UEFI QEMU DVD-ROM
Boot0002* Rocky   HD(1,GPT,...)/File(\EFI\rocky\shimx64.efi)
```

```bash
# Change the order
sudo efibootmgr -o 0002,0000,0001

# Boot something once, then revert
sudo efibootmgr -n 0001

# Create an entry
sudo efibootmgr -c -d /dev/sda -p 1 -L 'Rocky Linux' -l '\EFI\rocky\shimx64.efi'

# Delete one
sudo efibootmgr -b 0003 -B

# Set the timeout
sudo efibootmgr -t 5
```

A missing or reordered boot entry is a common cause of "it boots to the wrong OS" or "it drops to the firmware shell" after a disk change. `efibootmgr -v` tells you immediately.

## Secure Boot

```bash
mokutil --sb-state
# SecureBoot enabled

bootctl status                    # systemd's view, quite complete
sudo dmesg | grep -i secure
```

Secure Boot requires every binary in the chain to be signed. The chain is firmware → `shim` (signed by Microsoft) → `grub` (signed by the distribution) → kernel (signed by the distribution).

It matters in practice for **third-party kernel modules** — NVIDIA drivers, VirtualBox, DKMS modules — which must be signed or they refuse to load:

```bash
# Enrol your own signing key
sudo mokutil --import /root/MOK.der       # prompts for a one-time password
sudo reboot                               # the MOK manager appears; enrol the key
mokutil --list-enrolled

# Or disable Secure Boot in firmware, if policy permits
```

`modprobe` failing with "Key was rejected by service" is always this.

## The MBR, on legacy systems

```bash
# Look at it - the first 512 bytes
sudo dd if=/dev/sda bs=512 count=1 2>/dev/null | hexdump -C | head

# Back it up before any partitioning work
sudo dd if=/dev/sda of=/root/mbr-backup.img bs=512 count=1

# Restore only the boot code, leaving the partition table alone
sudo dd if=/root/mbr-backup.img of=/dev/sda bs=446 count=1
```

The 512 bytes are 446 bytes of boot code, 64 bytes of partition table, and a 2-byte signature. Restoring all 512 overwrites the partition table too, which is nearly always a mistake — hence `bs=446`.

## Reinstalling the bootloader

```bash
# Legacy BIOS - write boot code to the disk, not a partition
sudo grub2-install /dev/sda            # RHEL
sudo grub-install /dev/sda             # Debian/Ubuntu

# UEFI - usually only needed if the ESP was wiped
sudo grub2-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=rocky
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu

# Then regenerate the configuration
sudo grub2-mkconfig -o /boot/grub2/grub.cfg     # RHEL
sudo update-grub                                # Debian/Ubuntu
```

On RHEL with UEFI, reinstalling packages is often the cleaner repair:

```bash
sudo dnf reinstall grub2-efi-x64 shim-x64
```

## Boot order and firmware settings from Linux

```bash
bootctl status                        # firmware, Secure Boot, ESP, boot entries
sudo systemctl reboot --firmware-setup   # reboot straight into the firmware menu
```

That second command is genuinely useful on a remote server with no console access to catch the key prompt.

## Exam traps

1. **Running `grub2-install` on a UEFI system** is usually unnecessary and occasionally harmful. Regenerate the config instead.
2. **Installing to a partition rather than a disk** on legacy BIOS: `/dev/sda`, not `/dev/sda1`.
3. **A full `/boot/efi`** makes kernel updates fail with a confusing error.
4. **Secure Boot blocking a module** reports "Key was rejected by service", which does not mention Secure Boot.
5. **The ESP must be VFAT**, unencrypted and outside LVM.
6. **`dd` restoring 512 bytes** of an MBR backup overwrites the partition table. Use `bs=446`.
