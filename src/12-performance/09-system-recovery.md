# System recovery

This is the highest-value section in the manual for RHCSA. **"Interrupt the boot process in order to gain access to a system"** and **"boot systems into different targets manually"** are both named objectives, and the root-password reset appears on almost every attempt.

## Choosing the method

| Symptom | Method |
| --- | --- |
| Forgotten root password | **`rd.break`**, or `init=/bin/bash` |
| Service failure stops the boot | **`systemd.unit=rescue.target`** |
| Broken `/etc/fstab` | **emergency mode**, remount rw, fix fstab |
| Emergency mode asks for the root password | boot with `rd.break` instead |
| Will not boot, GRUB menu appears | edit the kernel line |
| **No GRUB menu at all** | **rescue media** |
| Kernel panic, no initramfs | rescue media, `dracut -f` |
| Root filesystem corrupt | rescue media, `xfs_repair`/`fsck` |
| Boot loader destroyed | rescue media, `grub2-install` |

**The distinction that matters: `rd.break` runs before the root filesystem is switched to, so no password is asked for.** `rescue.target` and `emergency.target` run after, and both prompt for the root password — which is useless when the root password is the thing you have lost.

## Interrupting the boot

```
1. Reboot. At the GRUB menu, press any key to stop the countdown.
2. Highlight the kernel entry and press  e
3. Find the line starting  linux  (or linux16 / linuxefi)
4. Go to the END of that line and add your parameter
5. Press  Ctrl-X  (or F10) to boot with it
```

**The edit is temporary and affects this boot only.** Nothing is written to disk, so a mistake is fixed by rebooting.

If the menu flashes past, hold `Shift` (BIOS) or press `Esc` repeatedly (UEFI) during boot, or set a timeout in advance:

```bash
sudo grub2-editenv - unset menu_auto_hide
sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=10/' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg          # RHEL BIOS
sudo grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg # RHEL UEFI
sudo update-grub                                     # Debian/Ubuntu
```

## Resetting the root password — the RHCSA method

**Learn this until you can do it without thinking.** The SELinux step is where most candidates lose the marks.

```
# 1. At the GRUB menu, press e
# 2. At the end of the linux line, add:
       rd.break enforcing=0
# 3. Ctrl-X to boot
```

```bash
# You land in the initramfs emergency shell, with the real root at /sysroot, read-only
switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot

sh-5.1# passwd root
#   New password: ...
#   passwd: all authentication tokens updated successfully.

sh-5.1# exit
switch_root:/# exit
# the system continues booting
```

**Why `enforcing=0`?** Writing `/etc/shadow` from the initramfs gives it the wrong SELinux context. Booting permissive avoids a denial, but the file is still mislabelled, so you must fix it once the system is up:

```bash
# After it boots, as root
sudo restorecon -v /etc/shadow
sudo setenforce 1
getenforce
#   Enforcing
ls -Z /etc/shadow
#   system_u:object_r:shadow_t:s0 /etc/shadow
```

**The alternative, if you forget `enforcing=0`:**

```bash
# Inside the chroot, before exiting
sh-5.1# touch /.autorelabel
# This relabels the ENTIRE filesystem at the next boot and reboots again.
# Correct, but it can take many minutes on a large system.
```

**`restorecon -v /etc/shadow` takes a second; `/.autorelabel` can take twenty minutes.** Use `enforcing=0` and the targeted relabel.

```bash
# The other approach: init=/bin/bash
# Add to the linux line:   rw init=/bin/bash
# You get a shell with / already read-write, no chroot needed:
bash-5.1# passwd root
bash-5.1# touch /.autorelabel
bash-5.1# exec /sbin/init          # or: /sbin/reboot -f
```

`init=/bin/bash` skips systemd entirely, so no services are running and the filesystem may need mounting by hand. `rd.break` is the Red Hat documented method and the one the exam expects.

## Rescue and emergency targets

```bash
# Add ONE of these to the linux line:
systemd.unit=rescue.target      # single user: root fs mounted, minimal services
systemd.unit=emergency.target   # root fs read-only, almost nothing running
systemd.unit=multi-user.target  # skip the graphical target
systemd.unit=graphical.target

# Older equivalents that still work:
1    s    single                # rescue
3                               # multi-user
5                               # graphical
```

| Target | Root filesystem | Services | Asks for a password |
| --- | --- | --- | --- |
| `rescue.target` | mounted **rw** | minimal | **yes** |
| `emergency.target` | mounted **read-only** | almost none | **yes** |
| `rd.break` | at `/sysroot`, read-only | none (initramfs) | **no** |

```bash
# From a running system
sudo systemctl rescue
sudo systemctl emergency
sudo systemctl isolate multi-user.target

# Change the default permanently
sudo systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl set-default graphical.target
```

**In emergency mode the root filesystem is read-only.** Fixing anything starts with:

```bash
mount -o remount,rw /
```

## A broken `/etc/fstab`

The most common self-inflicted boot failure, and a frequent exam scenario.

```
# Symptom at boot:
[  OK  ] Reached target Local File Systems (Pre).
[DEPEND] Dependency failed for /data.
[DEPEND] Dependency failed for Local File Systems.
You are in emergency mode. Give root password for maintenance:
```

```bash
# 1. Give the root password, then:
mount -o remount,rw /

# 2. Find the offending line
journalctl -xb | grep -i -A5 'dependency failed'
findmnt --verify --verbose
cat /etc/fstab

# 3. Fix it: correct the UUID, or comment the line out
blkid                                  # the REAL UUIDs
vi /etc/fstab

# 4. VERIFY before rebooting - this is the step that matters
findmnt --verify
systemctl daemon-reload
mount -a                               # SILENCE means it is correct

# 5. Reboot
systemctl reboot
```

**`mount -a` producing no output is the proof.** Any output means the next boot would fail again.

**`nofail` on every non-essential mount prevents the whole class of problem**, and `x-systemd.automount` is better still. See the Storage chapter.

```
UUID=...  /data  xfs  defaults,nofail,x-systemd.device-timeout=10  0 0
```

## A service that stops the boot

```bash
# Boot to rescue, then:
systemctl --failed
systemctl status broken.service
journalctl -xb -u broken.service
journalctl -b -p err

systemctl disable broken.service
systemctl mask broken.service          # stronger: cannot even be started
systemctl reboot

# Later, once fixed
systemctl unmask broken.service
systemctl enable --now broken.service
```

```bash
# Analyse a slow boot
systemd-analyze
systemd-analyze blame | head -15
systemd-analyze critical-chain
systemd-analyze plot > boot.svg
```

## Rescue media

When GRUB itself is gone, or the root filesystem will not mount.

```bash
# Boot the installation ISO, choose Troubleshooting -> Rescue a system
# It finds and mounts your installation under /mnt/sysimage

chroot /mnt/sysimage
# Now you are 'in' the installed system, with its own binaries and paths

# Mount by hand if the rescue environment did not
lsblk -f
vgchange -ay                           # activate LVM
mount /dev/vg/root /mnt/sysimage
mount /dev/vg/var  /mnt/sysimage/var
mount /dev/sda1    /mnt/sysimage/boot
mount /dev/sda2    /mnt/sysimage/boot/efi
for d in /dev /proc /sys /run; do mount --bind $d /mnt/sysimage$d; done
chroot /mnt/sysimage
```

**The bind mounts of `/dev`, `/proc`, `/sys` and `/run` are required** for `grub2-install`, `dracut` and most repair tools to work inside the chroot.

## Reinstalling GRUB

```bash
# Inside the chroot

# BIOS / MBR
grub2-install /dev/sda
grub2-mkconfig -o /boot/grub2/grub.cfg

# UEFI (RHEL) - do NOT run grub2-install on UEFI
dnf reinstall -y grub2-efi-x64 shim-x64
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg

# Debian/Ubuntu
grub-install /dev/sda
update-grub

# Check the EFI boot entries
efibootmgr -v
efibootmgr -c -d /dev/sda -p 1 -L "RHEL" -l '\EFI\redhat\shimx64.efi'
```

**On UEFI, `grub2-install` is wrong and can break the boot entry.** Reinstall the packages and regenerate the config instead.

## Rebuilding the initramfs

Symptoms: `dracut-initqueue timeout`, `Cannot open root device`, a kernel panic immediately after GRUB.

```bash
# Inside the chroot
dracut -f                                      # the running kernel
dracut -f --regenerate-all                     # every installed kernel
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
dracut -f --add-drivers "virtio_blk virtio_pci" /boot/initramfs-$(uname -r).img $(uname -r)

lsinitrd /boot/initramfs-$(uname -r).img | grep -i virtio    # what is inside

# Debian/Ubuntu
update-initramfs -u -k all
```

**A missing storage driver in the initramfs is the classic "it worked on the old hardware" failure.** `--add-drivers` is the fix.

## Filesystem repair

```bash
# From rescue media, with the filesystem UNMOUNTED
umount /dev/vg/root 2>/dev/null

xfs_repair -n /dev/vg/root             # dry run FIRST, always
xfs_repair /dev/vg/root
xfs_repair -L /dev/vg/root             # LAST RESORT: zeroes the log, loses data

fsck -n /dev/vg/root
e2fsck -p /dev/vg/root                 # auto-repair the safe cases
e2fsck -y /dev/vg/root
e2fsck -b 32768 /dev/vg/root           # backup superblock
dumpe2fs /dev/vg/root | grep -i superblock | head
```

See the Storage chapter for the full treatment.

## LVM recovery

```bash
vgscan && vgchange -ay
lvscan
pvs; vgs; lvs

# Metadata is archived automatically before every change
ls /etc/lvm/archive/
vgcfgrestore --list vg_root
vgcfgrestore -f /etc/lvm/archive/vg_root_00007-123456.vg vg_root
vgchange -ay vg_root

# A PV whose header was wiped
pvcreate --uuid <old-uuid> --restorefile /etc/lvm/archive/vg_root_000xx.vg /dev/sdb1
```

## Securing recovery

Everything above works for an attacker with console access too.

```bash
# A GRUB password, so the menu cannot be edited
sudo grub2-setpassword
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Require the root password for rescue and emergency (the default on RHEL)
grep -i sulogin /usr/lib/systemd/system/rescue.service /usr/lib/systemd/system/emergency.service

# Full disk encryption, which is the real answer
sudo cryptsetup luksDump /dev/sda2
```

**Without a GRUB password, physical or console access is root access.** On a cloud VM, that includes anyone with access to the hypervisor's console.

## A complete worked recovery

"A machine will not boot. The root password is unknown and `/etc/fstab` references a disk that no longer exists."

```bash
# 1. Observe
#   Boot stops at: "Dependency failed for /data"
#   then: "Give root password for maintenance:"
#   -> emergency mode, and we do not have the password

# 2. Reboot. At GRUB, press e. Append to the linux line:
#      rd.break enforcing=0
#   Ctrl-X

# 3. In the initramfs shell
switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot

# 4. Reset the password
sh-5.1# passwd root

# 5. Fix fstab while we are here
sh-5.1# blkid
#   /dev/vda1: UUID="1111-aaaa" TYPE="xfs"
#   /dev/vda2: UUID="2222-bbbb" TYPE="LVM2_member"
#   (nothing matching the UUID in the /data line)

sh-5.1# cat /etc/fstab
#   UUID=dead-beef  /data  xfs  defaults  0 0     <- the dead disk

sh-5.1# sed -i '/dead-beef/s/^/#/' /etc/fstab
#   or, better, add nofail instead of commenting it out:
#   sed -i '/dead-beef/s/defaults/defaults,nofail/' /etc/fstab

sh-5.1# findmnt --verify

# 6. Leave
sh-5.1# exit
switch_root:/# exit

# 7. Once booted: the SELinux fix, and verify everything
sudo restorecon -v /etc/shadow
sudo setenforce 1
getenforce
#   Enforcing

sudo systemctl daemon-reload
sudo mount -a                     # silence = correct
findmnt --verify
systemctl --failed

# 8. Prove it by rebooting cleanly
sudo reboot
# ... and log in with the new password ...
getenforce && systemctl --failed && echo "recovered"

# 9. Prevent a recurrence
sudo sed -i 's/\(UUID=.*\/data.*defaults\)/\1,nofail/' /etc/fstab
sudo grub2-setpassword              # and stop the next person doing this
```

Step 8 is the one to insist on. A recovery that has not survived a clean reboot is not finished.

## The recovery cheat sheet

```
GRUB kernel-line parameters, in order of how often you need them:

  rd.break enforcing=0        root password reset; /sysroot, no password asked
  systemd.unit=rescue.target  single user, root fs rw, asks for the password
  systemd.unit=emergency.target  nearly nothing running, root fs read-only
  rw init=/bin/bash           a raw shell, no systemd
  systemd.unit=multi-user.target  skip the graphical target
  systemd.debug-shell=1       a root shell on tty9 during boot
  nomodeset                   graphics driver problems
  single / 1 / 3 / 5          the old runlevel equivalents

After rd.break:
  mount -o remount,rw /sysroot
  chroot /sysroot
  passwd root
  [ touch /.autorelabel   if you forgot enforcing=0 ]
  exit ; exit

After booting with enforcing=0:
  restorecon -v /etc/shadow
  setenforce 1

After any fstab change:
  findmnt --verify
  systemctl daemon-reload
  mount -a            <- must be silent

From rescue media:
  chroot /mnt/sysimage
  grub2-mkconfig -o /boot/grub2/grub.cfg
  dracut -f --regenerate-all
```

## Troubleshooting the recovery itself

| Problem | Cause |
| --- | --- |
| No GRUB menu appears | hold `Shift` or press `Esc`; or use rescue media |
| `rd.break` lands in a shell with no `/sysroot` | the root device was not found — an initramfs or driver problem |
| `passwd` says "Read-only file system" | `mount -o remount,rw /sysroot` was not run |
| Cannot log in after the reset | SELinux — `enforcing=0` was omitted and `/etc/shadow` is mislabelled |
| Emergency mode asks for a password you do not have | use `rd.break`, not `emergency.target` |
| `grub2-install` fails on UEFI | do not use it; reinstall the packages |
| Chroot tools fail with odd errors | the `/dev`, `/proc`, `/sys`, `/run` bind mounts are missing |
| LVM volumes invisible in rescue | run `vgchange -ay` |
| Relabel takes forever | `/.autorelabel` relabels everything; use `restorecon -v` on the one file |

## Exam traps

1. **Forgetting `enforcing=0`**, then being unable to log in with the new password.
2. **Forgetting `restorecon -v /etc/shadow` and `setenforce 1`** afterwards.
3. **Forgetting `mount -o remount,rw /sysroot`.**
4. **Using `emergency.target`** when the root password is the thing you lost.
5. **Not running `mount -a`** before rebooting after an fstab change.
6. **`grub2-install` on a UEFI system.**
7. **Missing bind mounts** in a rescue chroot.
8. **Not rebooting to prove the fix.**
9. **Never having practised this.** It takes four minutes to rehearse and saves the exam.
