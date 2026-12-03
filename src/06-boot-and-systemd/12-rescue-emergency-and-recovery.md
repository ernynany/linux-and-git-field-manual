# Rescue, emergency and recovery

This section is the one to practise in your lab until it is automatic. Every technique here is a standard exam task, and every one of them is what you will reach for at 3am.

## The four levels of recovery

| Level | Reach it by | You get |
| --- | --- | --- |
| **rescue.target** | `systemd.unit=rescue.target` | root shell, local filesystems mounted, **root password required** |
| **emergency.target** | `systemd.unit=emergency.target` | root shell, root filesystem read-only, almost nothing started |
| **`rd.break`** | `rd.break` | shell in the initramfs, **before** the root is mounted; no password |
| **`init=/bin/bash`** | `init=/bin/bash` | bash instead of systemd; no password |

The last two bypass the root password, which is exactly why a GRUB password matters.

## Resetting a forgotten root password

**RHEL / Rocky / Alma — the `rd.break` method:**

```bash
# 1. Reboot. At the GRUB menu, press e.
# 2. Find the line starting 'linux' and append:  rd.break
#    (optionally also: enforcing=0)
# 3. Ctrl-x to boot.

# You land at:  switch_root:/#

mount -o remount,rw /sysroot      # it is mounted read-only
chroot /sysroot                   # enter the real system
passwd root                       # set the new password
touch /.autorelabel                # SELinux must relabel - DO NOT SKIP
exit                              # leave the chroot
exit                              # continue booting
```

The relabel takes a few minutes on first boot and the machine reboots again by itself. **Skip `touch /.autorelabel` and nobody can log in**, because `/etc/shadow` ends up with the wrong SELinux context. If that happens, boot with `enforcing=0` and run `restorecon -v /etc/shadow`.

**Debian / Ubuntu — `init=/bin/bash`:**

```bash
# 1. At GRUB, press e.
# 2. On the 'linux' line, replace  ro  with  rw  and append  init=/bin/bash
# 3. Ctrl-x

# You land at a root prompt
mount -o remount,rw /        # if you forgot to change ro to rw
passwd root
sync
exec /sbin/init              # or: reboot -f
```

Ubuntu also offers a graphical route: hold Shift at boot, choose **Advanced options**, then the **recovery mode** entry, then **root — Drop to root shell prompt**. The filesystem is read-only there, so run `mount -o remount,rw /` first.

**Works on both, and the one to remember if you forget the others:**

```bash
# Boot with:  rw init=/bin/bash
mount -o remount,rw /
passwd root
touch /.autorelabel          # on RHEL only
exec /sbin/init
```

## Booting to rescue or emergency

```bash
# From a running system
sudo systemctl rescue
sudo systemctl emergency
sudo systemctl isolate rescue.target

# At the GRUB menu, appended to the linux line
systemd.unit=rescue.target
systemd.unit=emergency.target
single                       # traditional equivalent
```

In **emergency** mode the root filesystem is read-only and nothing else is mounted:

```bash
mount -o remount,rw /
mount -a                     # mount everything in fstab - and SEE WHAT FAILS
journalctl -xb
```

That `mount -a` is the diagnostic: if the system failed to boot because of `/etc/fstab`, this is where it tells you which line.

## A bad `/etc/fstab` — the most common boot failure

A typo in `fstab` drops the system into emergency mode at boot with "Failed to mount" and a prompt for the root password.

```bash
# At the emergency prompt
mount -o remount,rw /
vi /etc/fstab               # fix or comment out the offending line
mount -a                    # prove it works now - NO ERRORS means fixed
systemctl daemon-reload     # fstab generates mount units; reload them
reboot
```

**Prevention costs ten seconds and is a free exam mark.** After every `fstab` edit:

```bash
sudo mount -a               # must produce no output
sudo findmnt --verify       # checks the file for errors
sudo systemctl daemon-reload
```

Adding `nofail` to non-essential entries means a missing device delays rather than blocks the boot:

```
UUID=...  /data  xfs  defaults,nofail,x-systemd.device-timeout=10  0 2
```

## Rescuing with installation media

When the system will not boot at all, boot the installer and choose **Troubleshooting → Rescue a system** (RHEL) or **Try Ubuntu** then open a terminal.

```bash
# Find the root filesystem
lsblk -f
sudo vgchange -ay                    # activate LVM volume groups
sudo cryptsetup luksOpen /dev/sda3 cryptroot    # if encrypted

# Mount it and everything it needs
sudo mount /dev/mapper/rhel-root /mnt
sudo mount /dev/sda1 /mnt/boot
sudo mount /dev/sda2 /mnt/boot/efi        # UEFI only
sudo mount --bind /dev  /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys  /mnt/sys
sudo mount --bind /run  /mnt/run

# Become the broken system
sudo chroot /mnt

# Now repair
grub2-mkconfig -o /boot/grub2/grub.cfg
dracut -f --regenerate-all
passwd root
vi /etc/fstab
dnf reinstall kernel-core
touch /.autorelabel

exit
sudo umount -R /mnt
sudo reboot
```

The four bind mounts are essential — without `/dev`, `/proc` and `/sys`, most repair tools fail with confusing errors. RHEL's rescue mode offers to do all of this for you and mounts the system at `/mnt/sysimage`.

```bash
# RHEL rescue mode shortcut
chroot /mnt/sysimage
```

## Reading the logs of a system that will not boot

```bash
# From rescue media, with the disk mounted at /mnt
sudo journalctl -D /mnt/var/log/journal -b -1 -p err --no-pager
sudo journalctl --root=/mnt -xb
sudo cat /mnt/var/log/messages | tail -100
```

This is often faster than trying to repair blind: the previous boot's journal usually states the failure plainly.

## Common boot failures and their fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| GRUB prompt, no menu | `grub.cfg` missing or corrupt | boot manually from the `grub>` prompt, then regenerate |
| "no such device" from GRUB | UUID changed, disk replaced | rescue media, fix `fstab` and `grub.cfg` |
| Kernel panic, "unable to mount root" | wrong `root=`, broken initramfs, missing driver | boot the previous kernel, then `dracut -f` |
| Drops to emergency, asks for root password | bad `/etc/fstab` | `mount -o remount,rw /`, fix it, `mount -a` |
| Boots, then a blank screen | graphics driver | add `nomodeset` |
| Hangs on "a start job is running" | a unit waiting on something absent | `systemd.mask=<unit>`, or `nofail` in fstab |
| Boots to a text prompt, expected graphical | default target | `systemctl set-default graphical.target` |
| Everything slow at boot | one unit timing out | `systemd-analyze blame`, `critical-chain` |
| Cannot log in after a password reset (RHEL) | missing SELinux relabel | `enforcing=0`, then `restorecon -v /etc/shadow` |

## Boot-time diagnostics

```bash
# Add to the kernel line for a verbose boot
systemd.log_level=debug
systemd.log_target=console
# Remove 'quiet' and 'rhgb' to see the messages at all

# After booting
journalctl -b -p err
journalctl -b -1                   # the boot that failed
systemd-analyze blame
systemd-analyze critical-chain
systemctl --failed
systemctl list-jobs                # anything still stuck
```

## Securing against this

Everything above is also an attack: physical or console access plus thirty seconds equals root. Three controls, in order of importance:

```bash
# 1. A GRUB password, so boot parameters cannot be edited
sudo grub2-setpassword                 # RHEL
# Debian: grub-mkpasswd-pbkdf2 and /etc/grub.d/40_custom

# 2. Full-disk encryption, so an attacker with the disk gets nothing
#    (see the Storage chapter, LUKS)

# 3. A firmware/BIOS password and disabled external boot devices
```

Without the first, every other security control on the machine is decorative from the console.

## Practise this

In your lab, do each of these until you can do them without notes:

1. Reset the root password on RHEL using `rd.break`, including the relabel.
2. Reset it on Ubuntu using `init=/bin/bash`.
3. Break `/etc/fstab` deliberately with a bad UUID, reboot, and repair from emergency mode.
4. Change the default target to `multi-user` and back, and verify with a reboot.
5. Boot rescue media, chroot into the system, and regenerate GRUB.
6. Set a GRUB password, then confirm you can no longer edit the boot line without it.

## Exam traps

1. **Forgetting `touch /.autorelabel`** after a RHEL password reset.
2. **`/sysroot` is read-only.** Remount it writable first.
3. **Not running `mount -a`** after editing `fstab` — the error only appears at the next boot.
4. **Forgetting `systemctl daemon-reload`** after an `fstab` change.
5. **Missing bind mounts** before `chroot`, so repair tools fail.
6. **`exec /sbin/init` versus `reboot`** after `init=/bin/bash` — a plain `reboot` may not sync the disk; run `sync` first.
7. **No GRUB password**, which makes the whole chapter an attack surface.
