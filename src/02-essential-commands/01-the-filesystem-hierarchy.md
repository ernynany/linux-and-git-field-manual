# The filesystem hierarchy

Linux has **one** directory tree. There are no drive letters. Every storage device, network share and virtual kernel interface is grafted into that single tree at a chosen point called a **mount point**, and from the user's side there is no way to tell which directory lives on which device without asking.

That is the single most important idea in Linux storage, and it has a practical consequence you will meet constantly: `/home` might be a separate disk, `/var` might be an LVM volume on a SAN, and `/proc` is not on a disk at all — yet `cd /home` and `cd /proc` look identical.

The layout is standardised by the **Filesystem Hierarchy Standard (FHS)**, which is why a RHEL box and an Ubuntu box put things in the same places.

## Terminology first

- **Root directory** — `/`, the top of the tree. Not to be confused with `/root`, the superuser's home directory, or the `root` user itself. Exam questions exploit this confusion.
- **Absolute path** — starts at `/`, e.g. `/etc/ssh/sshd_config`. Means the same thing from anywhere.
- **Relative path** — starts from the current directory, e.g. `ssh/sshd_config`. `.` is the current directory, `..` is the parent.
- **Mount point** — a directory where another filesystem is attached. Mounting over a non-empty directory hides its contents until you unmount.
- **Filesystem** — both the on-disk format (ext4, XFS) and a particular formatted device. Context tells you which.

## The directories, and what each is for

| Path | Holds | Notes |
| --- | --- | --- |
| `/` | the root of everything | should have free space; a full `/` breaks logins |
| `/bin`, `/sbin`, `/lib`, `/lib64` | core binaries and libraries | on modern systems these are **symlinks into `/usr`** |
| `/usr` | the operating system itself: `/usr/bin`, `/usr/sbin`, `/usr/lib`, `/usr/share` | read-mostly; can be shared or mounted read-only |
| `/etc` | **system-wide configuration**, text files only | never binaries, never variable data; back this up |
| `/var` | data that changes: logs, spools, caches, databases, container images | the directory most likely to fill a disk |
| `/var/log` | system and service logs | where you look first when something is wrong |
| `/tmp` | temporary files, world-writable, sticky bit set | cleared at boot, or by `systemd-tmpfiles`; often a tmpfs in RAM |
| `/var/tmp` | temporary files that must survive a reboot | not cleared as aggressively as `/tmp` |
| `/home` | ordinary users' home directories | commonly a separate filesystem with quotas |
| `/root` | the `root` user's home directory | deliberately not under `/home`, so root can log in when `/home` fails to mount |
| `/boot` | kernels, initramfs images, GRUB configuration | often a small separate partition; fills up with old kernels |
| `/boot/efi` | the EFI System Partition | VFAT, required on UEFI systems |
| `/dev` | device nodes | populated at runtime by `udev`, not stored on disk |
| `/proc` | kernel and process information | a virtual filesystem; `/proc/<pid>/` per process |
| `/sys` | kernel objects, devices, drivers, tunables | a virtual filesystem; how you read and set hardware state |
| `/run` | runtime state since last boot: PID files, sockets | a tmpfs, emptied every boot |
| `/opt` | self-contained third-party software | vendors who do not follow the FHS live here |
| `/srv` | data served by this machine (web, FTP) | conventional, often unused |
| `/mnt` | a place for you to mount things temporarily | by convention, for humans |
| `/media` | where removable media is auto-mounted | USB sticks, optical discs |
| `/lost+found` | files recovered by `fsck` | one per ext filesystem, at its mount point |

## The three that matter most

If you remember nothing else:

**`/etc` is configuration.** Text, editable, and the thing you back up before you change anything. Almost every task in every chapter of this manual ends with a file under `/etc`. The convention you will meet everywhere is the **drop-in directory**: rather than editing a vendor's file, you add your own file to a `.d` directory beside it — `/etc/sudoers.d/`, `/etc/sysctl.d/`, `/etc/yum.repos.d/`, `/etc/systemd/system/<unit>.d/`. The vendor can then update their file without destroying your change. Prefer drop-ins everywhere they exist.

**`/var` is where disks fill up.** Logs, mail spools, print queues, package caches, database files and container storage all live here. When a server runs out of space, this is where you look, and the Performance chapter's `du` recipe starts at `/var`.

**`/proc` and `/sys` are the kernel talking to you.** They contain no real files — reading `/proc/meminfo` runs kernel code that formats an answer on the spot. This is how `free`, `ps`, `top` and `lscpu` get their data, and it means you can inspect anything without special tools:

```bash
cat /proc/cpuinfo          # processors
cat /proc/meminfo          # memory, the source behind `free`
cat /proc/mounts           # what is actually mounted right now
cat /proc/sys/net/ipv4/ip_forward   # is routing enabled? 0 or 1
ls /proc/$$/fd             # file descriptors of your own shell
cat /proc/uptime
```

Values under `/proc/sys/` are writable and take effect immediately, which is exactly what `sysctl` does underneath:

```bash
# These two are the same thing
sudo sysctl -w net.ipv4.ip_forward=1
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

Neither survives a reboot. The Networking chapter shows the `/etc/sysctl.d/` drop-in that does.

## Merged `/usr`

On every current distribution, `/bin` is a symbolic link to `/usr/bin`, `/sbin` to `/usr/sbin`, and so on. Confirm it on any system:

```bash
ls -ld /bin /sbin /lib /lib64
```

This matters in two places: a path like `/bin/bash` and `/usr/bin/bash` are the same file, so a script's shebang works either way; and when a task says "find the binary", `which` may report either form.

## Commands for exploring the tree

```bash
# What is this thing?
file /etc/passwd /usr/bin/ls /dev/sda /proc/cpuinfo
stat /etc/passwd                 # size, owner, permissions, timestamps, inode

# Where is a command and what kind of thing is it?
type -a ls                       # alias? builtin? file? (shell's own view)
which ls                         # first match in $PATH
whereis ls                       # binary, source and man page

# Which filesystem is this path actually on?
df -h /var/log                   # device, size, use%
findmnt /var/log                 # the mount point responsible
findmnt -T /var/log/messages     # -T takes a file, not a mount point

# What is in a directory, by size
du -sh /var/* 2>/dev/null | sort -h | tail

# The tree, if installed
tree -L 2 /etc
```

If `tree` is missing — it usually is on a minimal install — `find` does the same job:

```bash
find /etc -maxdepth 2 -type d
```

## Exam traps

1. **`/` versus `/root`.** "Copy the file to the root directory" means `/`. "Copy it to root's home" means `/root`.
2. **Mounting over a used directory.** If `/mnt/data` already contains files and you mount a device there, the original files are not deleted — they are hidden, and reappear on `unmount`. A task that says "the files are gone" often means this.
3. **`/tmp` is cleared.** Anything a task asks you to persist must not live in `/tmp`, and on many systems `/tmp` is RAM, so a large file there consumes memory.
4. **Writing to `/proc` does not persist.** Every `sysctl` task has a permanent half; see the persistence rule in the Start here chapter.
5. **A full `/boot`.** Kernel updates fail with an obscure message. `dnf remove --oldinstallonly` or `apt autoremove --purge` clears old kernels; the Software chapter covers both.
