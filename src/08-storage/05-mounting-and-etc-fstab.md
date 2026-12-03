# Mounting and `/etc/fstab`

## Mounting by hand

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
sudo mount -t xfs /dev/sdb1 /data              # force the type
sudo mount -o ro,noexec /dev/sdb1 /data        # with options
sudo mount UUID=1a2b3c4d-... /data
sudo mount LABEL=mydata /data
sudo mount -a                                   # everything in fstab not yet mounted

sudo umount /data
sudo umount /dev/sdb1                           # either works
sudo umount -l /data                            # LAZY: detach now, clean up later
sudo umount -f /data                            # force - for an unresponsive NFS mount

mount | column -t
findmnt
cat /proc/mounts                                # the kernel's own view - authoritative
```

When `umount` says the target is busy:

```bash
sudo lsof /data
sudo fuser -vm /data
sudo fuser -km /data          # KILL every process using it - destructive, be sure
cd /                          # your own shell may be the culprit
sudo umount -l /data          # lazy unmount, as a last resort
```

**The most common cause of "target is busy" is your own shell sitting in the directory.** `cd /` first, before anything more dramatic.

## Mount options

| Option | Effect |
| --- | --- |
| `defaults` | `rw,suid,dev,exec,auto,nouser,async` |
| `ro` / `rw` | read-only / read-write |
| `noexec` | **no executing binaries from here** |
| `nosuid` | ignore setuid bits |
| `nodev` | ignore device files |
| `noatime` | do not record access times — a real performance win |
| `relatime` | update atime only sparingly (the modern default) |
| `sync` / `async` | synchronous or buffered writes |
| `auto` / `noauto` | mount with `mount -a`, or not |
| `user` / `users` | let an ordinary user mount it |
| `nofail` | **do not block the boot if the device is absent** |
| `_netdev` | wait for the network before mounting |
| `x-systemd.automount` | mount on first access rather than at boot |
| `x-systemd.device-timeout=10` | give up waiting after 10 seconds |
| `discard` | issue TRIM to SSDs on delete |
| `usrquota`, `grpquota`, `prjquota` | enable quota accounting |
| `acl` | enable ACLs (default on current ext4 and XFS) |

**The security trio for any filesystem users can write to** — `/tmp`, `/var/tmp`, `/home`, removable media:

```
noexec,nosuid,nodev
```

That stops someone dropping a setuid binary in `/tmp` and running it. It is a standard hardening item and a realistic exam requirement.

**`nofail` is the one that prevents boot failures.** Without it, a missing or broken device drops the system into emergency mode. With it, the boot continues and the mount simply does not happen.

```bash
# Remount with different options, without unmounting
sudo mount -o remount,rw /
sudo mount -o remount,ro /data
sudo mount -o remount,noexec /tmp
```

## `/etc/fstab`, field by field

```
# <device>            <mountpoint>  <type>  <options>              <dump> <pass>
UUID=1a2b3c4d-...     /             xfs     defaults               0      0
UUID=9f8e7d6c-...     /boot         xfs     defaults               0      0
UUID=A1B2-C3D4        /boot/efi     vfat    umask=0077,shortname=winnt 0  2
UUID=5e6f7a8b-...     none          swap    defaults               0      0
UUID=3c4d5e6f-...     /data         xfs     defaults,nofail        0      2
/dev/vg01/lv_app      /srv/app      ext4    defaults,noatime       0      2
server:/export/share  /mnt/nfs      nfs     defaults,_netdev,nofail 0     0
//server/share        /mnt/smb      cifs    credentials=/root/.smb,nofail 0 0
```

| Field | Holds |
| --- | --- |
| 1 | device: **`UUID=`** preferred, or `LABEL=`, a path, or a network source |
| 2 | mount point; `none` for swap |
| 3 | filesystem type, or `auto` |
| 4 | comma-separated options, no spaces |
| 5 | **dump**: 0, essentially always |
| 6 | **fsck pass**: `0` never, `1` the root filesystem, `2` everything else |

Field 6 matters: the root filesystem gets `1`, other local filesystems get `2`, and network or removable filesystems get `0`. XFS ignores it (it has no boot-time fsck), but set it correctly anyway.

## The safe editing procedure

A broken `fstab` drops the machine into emergency mode at the next boot. This sequence prevents it, and it takes twenty seconds:

```bash
# 1. Back it up
sudo cp /etc/fstab /etc/fstab.bak

# 2. Get the UUID without retyping it
sudo blkid /dev/sdb1
UUID=$(sudo blkid -s UUID -o value /dev/sdb1)

# 3. Create the mount point FIRST
sudo mkdir -p /data

# 4. Append
echo "UUID=$UUID  /data  xfs  defaults,nofail  0 2" | sudo tee -a /etc/fstab

# 5. VERIFY - these three, every time
sudo findmnt --verify
sudo mount -a                  # must produce NO output
sudo systemctl daemon-reload   # fstab generates mount units

# 6. Confirm it actually mounted
findmnt /data
df -hT /data
```

**Steps 5 and 6 are the task.** `mount -a` is the free check that tells you now what would otherwise strand you at the next boot. If it produces any output, fix it before doing anything else.

If you are already in emergency mode because of this:

```bash
mount -o remount,rw /
vi /etc/fstab                  # fix or comment out the line
mount -a                       # prove it
systemctl daemon-reload
reboot
```

## systemd mount units

systemd generates a `.mount` unit for every `fstab` entry, which is why `daemon-reload` is needed after editing. You can also write them directly — and must, for anything needing dependency ordering.

**The unit filename must match the mount point path**, with `/` replaced by `-`: `/srv/data` becomes `srv-data.mount`.

```bash
sudo tee /etc/systemd/system/srv-data.mount >/dev/null <<'EOF'
[Unit]
Description=Data volume
After=network-online.target

[Mount]
What=/dev/disk/by-uuid/1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d
Where=/srv/data
Type=xfs
Options=defaults,noatime

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now srv-data.mount
systemctl status srv-data.mount
systemctl list-units --type=mount
```

## Automount — mount on first access

Useful for network shares and rarely used volumes: nothing is mounted until something touches the path, so a dead server never delays the boot.

The simple way, in `fstab`:

```
UUID=...  /data  xfs  defaults,x-systemd.automount,x-systemd.idle-timeout=600  0 2
```

Or as a unit pair — `srv-data.mount` as above, plus:

```bash
sudo tee /etc/systemd/system/srv-data.automount >/dev/null <<'EOF'
[Unit]
Description=Automount data volume

[Automount]
Where=/srv/data
TimeoutIdleSec=600

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now srv-data.automount
```

Enable the `.automount`, not the `.mount` — the same relationship as a timer and its service.

## Bind mounts and overlays

```bash
# Make one directory appear in two places
sudo mount --bind /srv/data /var/www/html/data
sudo mount --rbind /srv /mnt/srv            # recursively, including submounts
sudo mount -o bind,ro /srv/data /mnt/readonly-view

# In fstab
/srv/data  /var/www/html/data  none  bind  0 0
```

Bind mounts are how you expose one directory into a chroot, a container or a different part of the tree without copying or symlinking. They are also how the rescue procedure in the Boot chapter gets `/dev` and `/proc` into a chroot.

```bash
# An overlay: a writable layer over a read-only base
sudo mount -t overlay overlay \
  -o lowerdir=/base,upperdir=/upper,workdir=/work /merged
```

## tmpfs

```bash
sudo mount -t tmpfs -o size=2G,mode=1777 tmpfs /mnt/ramdisk

# In fstab
tmpfs  /mnt/ramdisk  tmpfs  size=2G,mode=1777,noexec,nosuid,nodev  0 0

df -h /mnt/ramdisk
```

tmpfs lives in RAM and swap, and its contents vanish on reboot. `/run`, `/dev/shm` and often `/tmp` are tmpfs already.

## Exam traps

1. **No `mount -a` test** after editing `fstab`. This is the single most common cause of a failed storage task.
2. **Device names instead of UUIDs** — works today, fails after a disk is added.
3. **No `nofail`** on a non-essential mount, so a missing device blocks the boot.
4. **The mount point does not exist.**
5. **No `systemctl daemon-reload`** after editing `fstab`.
6. **A space in the options field.** Options are comma-separated with no spaces.
7. **Wrong pass number** — `1` for root only, `0` for network and swap.
8. **Mounting over a non-empty directory**, hiding its contents.
9. **Enabling the `.mount` when an `.automount` was wanted.**
