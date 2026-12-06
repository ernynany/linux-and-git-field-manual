# The Linux Filesystem: Filesystem Types, Mounting, Directories and Subdirectories

**A detailed illustrated guide from `/` to the deepest subdirectory**  
**Format:** Markdown  
**Reference model:** Filesystem Hierarchy Standard (FHS), with common Linux distribution examples  
**Audience:** Linux beginners, system administrators and LFCS candidates

> **Important distinction:** A *filesystem type* (such as ext4, XFS or Btrfs) describes how data is organized and stored. The *directory hierarchy* describes how files are named and arranged in paths such as `/etc/ssh/sshd_config`. These are related, but they are not the same thing.

## Contents

1. [Visual overview](#1-visual-overview)
2. [The three ideas: storage, filesystem and directory hierarchy](#2-the-three-ideas-storage-filesystem-and-directory-hierarchy)
3. [The Linux directory tree](#3-the-linux-directory-tree)
4. [The root directory `/`](#4-the-root-directory-)
5. [Essential system directories](#5-essential-system-directories)
6. [The `/etc` configuration hierarchy](#6-the-etc-configuration-hierarchy)
7. [The `/home` and `/root` directories](#7-the-home-and-root-directories)
8. [The `/usr` hierarchy](#8-the-usr-hierarchy)
9. [The `/var` hierarchy](#9-the-var-hierarchy)
10. [Virtual and runtime filesystems: `/dev`, `/proc`, `/sys`, `/run`](#10-virtual-and-runtime-filesystems-dev-proc-sys-run)
11. [Temporary and mount-point directories](#11-temporary-and-mount-point-directories)
12. [Filesystem types you should recognize](#12-filesystem-types-you-should-recognize)
13. [How data is organized inside a filesystem](#13-how-data-is-organized-inside-a-filesystem)
14. [Linux file types, inodes and links](#14-linux-file-types-inodes-and-links)
15. [Paths, navigation and hidden files](#15-paths-navigation-and-hidden-files)
16. [Ownership and permissions](#16-ownership-and-permissions)
17. [Mounting and unmounting filesystems](#17-mounting-and-unmounting-filesystems)
18. [`/etc/fstab` explained](#18-etcfstab-explained)
19. [Essential filesystem commands](#19-essential-filesystem-commands)
20. [Disk capacity versus directory size](#20-disk-capacity-versus-directory-size)
21. [Troubleshooting common filesystem problems](#21-troubleshooting-common-filesystem-problems)
22. [Practical LFCS-style exercises](#22-practical-lfcs-style-exercises)
23. [Common misunderstandings](#23-common-misunderstandings)
24. [Glossary](#24-glossary)
25. [Knowledge check](#25-knowledge-check)
26. [References](#26-references)

---

## 1. Visual overview

![Linux filesystem types, mounts and directory hierarchy infographic](./img/linux_filesystem_hierarchy_4x3.png)


*The 4:3 infographic is included alongside this Markdown file. Keep the PNG in the same folder as this `.md` file so the image renders in a local Markdown editor.*

The central idea is that Linux presents files through **one unified directory tree**. That tree begins at `/`, called the root directory. Data may physically reside on several partitions, logical volumes, disks, RAM-backed filesystems, or network servers, but mounting makes those resources appear at particular locations inside the same tree.

For example:

- `/` is the root of the directory hierarchy.
- `/home/alex` may hold a user's personal files.
- `/var/log` contains system and application logs.
- `/dev/nvme0n1p2` is a device-file path representing a storage partition; it is not normally where users browse their files.
- `/mnt/data` may be a mount point where another filesystem is attached.

## 2. The three ideas: storage, filesystem and directory hierarchy

These concepts are often confused. Keep them separate.

### 2.1 Storage device or storage layer

This is where data ultimately resides or is provided from. Examples include:

- SATA HDD or SSD
- NVMe SSD
- USB storage device
- RAID array
- LVM logical volume
- Encrypted device-mapper volume
- Network storage server

A disk can be divided into partitions. Linux can also use logical volumes, RAID devices, encrypted mappings, or other block devices instead of a simple physical partition.

### 2.2 Filesystem type

A filesystem is the software-defined structure and rules used to store, retrieve, name and manage files and directories on a storage resource. Examples include ext4, XFS, Btrfs, FAT32, NFS and CIFS/SMB.

A filesystem keeps track of information such as directories, file metadata, free space and the blocks or extents that hold file contents. Different filesystem types offer different features and operational trade-offs.

### 2.3 Directory hierarchy

The directory hierarchy is the tree of path names visible to processes. Its top is `/`. Linux does not give each disk a separate user-facing drive letter in the usual Windows style. Instead, a filesystem is mounted at a directory, and its contents become visible below that location.

### 2.4 The complete relationship

A common storage path looks like this:

```text
Physical disk (e.g. /dev/nvme0n1)
        |
        +-- Partition (e.g. /dev/nvme0n1p2)
                 |
                 +-- Filesystem (e.g. ext4)
                          |
                          +-- Mounted at /
                                  |
                                  +-- /etc
                                  +-- /home
                                  +-- /var
                                  +-- /usr
```

This is an illustrative arrangement, not a requirement. A system may use LVM, encryption, RAID, separate `/home`, separate `/boot`, or multiple devices. Some filesystems can span multiple devices, and some directory paths are provided by virtual or network filesystems rather than a local disk.

### 2.5 Partition is not the same as filesystem

A **partition** is a division of a block device recorded in a partition table. A **filesystem** is a data structure created on a block device or another suitable storage layer. A partition can contain a filesystem, swap space, encrypted data, LVM physical volume metadata, or something else. Do not assume every partition is directly mountable.

### 2.6 The Filesystem Hierarchy Standard (FHS)

The Filesystem Hierarchy Standard describes conventional purposes and placement of directories in Unix-like systems. It promotes predictable locations for software, configuration, logs and other data. It is a standard and design reference—not a promise that every distribution has identical files or subdirectories.

The current FHS reference is version 3.0. Modern distributions also make implementation choices such as a **merged-`/usr`** layout, where paths such as `/bin` may be symbolic links to `/usr/bin`.

## 3. The Linux directory tree

A simplified tree of commonly encountered top-level paths is shown below. The exact contents vary with distribution, installed packages, hardware, runtime state and system configuration.

```text
/
├── bin       -> usr/bin       # May be a compatibility symlink on merged-/usr systems
├── boot                      # Kernel images, initramfs, bootloader files
├── dev                       # Device nodes and pseudo-device interfaces
├── etc                       # Host-specific configuration
├── home                      # Ordinary users' home directories
├── lib       -> usr/lib       # May be a compatibility symlink on merged-/usr systems
├── lib64     -> usr/lib64     # Present on some architectures/distributions
├── media                     # Common mount points for removable media
├── mnt                       # Temporary/manual mount point
├── opt                       # Add-on or third-party application software
├── proc                      # Kernel and process information (procfs)
├── root                      # Home directory of the root administrator
├── run                       # Volatile runtime state (normally tmpfs)
├── sbin      -> usr/sbin      # May be a compatibility symlink on merged-/usr systems
├── srv                       # Data served by services on this system
├── sys                       # Kernel/device model information (sysfs)
├── tmp                       # Temporary files
├── usr                       # Most userland programs, libraries and shared data
└── var                       # Variable data: logs, cache, state, spool, etc.
```

Other paths may appear, such as `/lost+found` on some ext-family filesystems, `/snap` on systems using Snap, or distribution-specific locations. Do not assume they exist everywhere.

### 3.1 A quick way to inspect your own system

```bash
ls -la /
find / -maxdepth 1 -mindepth 1 -type d -printf '%f\n' 2>/dev/null | sort
tree -L 1 /
```

`tree` may need to be installed. The `find` command avoids relying on `tree`, but permission errors are suppressed in this example.

## 4. The root directory `/`

`/` is the **root directory**: the top of the entire Linux directory hierarchy. Every absolute path begins with `/`.

Examples:

```text
/etc/hostname
/home/alex/Documents/report.txt
/var/log/syslog
```

Do not confuse `/` with `/root`:

- `/` is the top-level directory of the whole filesystem hierarchy.
- `/root` is commonly the home directory of the administrative user named `root`.

The root filesystem must contain enough essential programs and configuration to boot and recover the system and to mount other filesystems. Some large or less essential hierarchies—such as `/usr`, `/opt` or `/var`—may be separate filesystems, provided the system's boot design supports that arrangement.

## 5. Essential system directories

This section explains the main top-level directories and typical contents. These are conventional examples; a real system may have more, fewer or differently named subdirectories.

### 5.1 `/boot` — boot files

Contains static files needed by the boot process, such as Linux kernel images, initramfs images and bootloader support files.

Common examples:

```text
/boot/
├── vmlinuz-<kernel-version>       # Linux kernel image (name varies)
├── initrd.img-<kernel-version>   # Common Debian/Ubuntu initramfs name
├── initramfs-<version>.img       # Common RHEL/Fedora-style initramfs name
├── grub/                         # GRUB files on many systems
└── efi/                          # Often the mount point for the EFI System Partition
```

Useful commands:

```bash
ls -lh /boot
uname -r
findmnt /boot
findmnt /boot/efi
```

The EFI System Partition (ESP) is normally a FAT filesystem used by UEFI firmware to locate EFI boot applications. It is often mounted at `/boot/efi`, but layouts differ. A separate `/boot` filesystem is also possible.

### 5.2 `/bin` — essential user commands

Traditionally contains essential commands usable by ordinary users and administrators, especially commands needed for basic operation and recovery.

Examples historically found here include `ls`, `cp`, `mv`, `cat`, `sh` and `grep`.

On many modern systems using merged-`/usr`, `/bin` is a symbolic link to `/usr/bin`. Check rather than assume:

```bash
ls -ld /bin
readlink -f /bin
```

### 5.3 `/sbin` — system administration commands

Traditionally contains essential system binaries used mainly for system administration, booting and recovery.

Examples can include `fsck`, `ip`, `shutdown` and filesystem utilities, although exact locations vary.

On merged-`/usr` systems, `/sbin` may point to `/usr/sbin`.

```bash
ls -ld /sbin
readlink -f /sbin
```

The old distinction that `/bin` is for users and `/sbin` exclusively for administrators is not a reliable rule for every modern distribution. Permissions and command purpose matter more than the path name alone.

### 5.4 `/lib`, `/lib64` — essential libraries and kernel modules

Traditionally stores shared libraries needed by essential programs and kernel modules.

Typical examples include:

```text
/lib/
├── modules/
│   └── <kernel-version>/    # Kernel modules for a kernel release
├── firmware/                # May exist on some systems
└── <dynamic-linker-and-libraries>
```

On a merged-`/usr` system, `/lib` may be a symlink to `/usr/lib`. `/lib64` is architecture- and distribution-dependent.

Inspect:

```bash
ls -ld /lib /lib64 2>/dev/null
ls /lib/modules/$(uname -r) 2>/dev/null | head
```

### 5.5 `/dev` — device files

Contains device nodes and pseudo-device interfaces through which programs can interact with devices or kernel-provided devices. It is not a normal folder containing copies of device data.

Examples:

| Path | Meaning |
|---|---|
| `/dev/sda` | Example SATA/SCSI-style disk device |
| `/dev/sda1` | Example partition on that disk |
| `/dev/nvme0n1` | Example NVMe namespace device |
| `/dev/nvme0n1p1` | Example partition on that NVMe namespace |
| `/dev/tty` | Controlling terminal of a process |
| `/dev/null` | Discards data written to it; reads return end-of-file |
| `/dev/zero` | Supplies zero bytes when read |
| `/dev/random` | Kernel random-number interface |
| `/dev/urandom` | Kernel pseudorandom-number interface |
| `/dev/loop0` | Example loop device |
| `/dev/mapper/` | Device-mapper devices, such as LVM or encrypted mappings |

The names are examples: storage-device naming depends on the controller and system. `/dev` is commonly populated dynamically with the help of kernel device events and userspace device management such as `systemd-udevd`.

Useful commands:

```bash
ls -l /dev
lsblk
ls -l /dev/disk/by-uuid/
```

### 5.6 `/etc` — system configuration

Contains host-specific system and application configuration. It is one of the most important directories for a Linux administrator.

Examples include:

```text
/etc/
├── fstab                 # Filesystems intended to be mounted
├── hostname              # Hostname configuration on many systems
├── hosts                 # Static host-name lookup entries
├── passwd                # User account records
├── group                 # Group records
├── shadow                # Protected password hashes and account data
├── ssh/                  # SSH client/server configuration
├── systemd/              # systemd configuration and unit overrides
├── NetworkManager/       # NetworkManager configuration, if used
├── apt/                  # APT configuration, on Debian/Ubuntu
├── yum.repos.d/          # Repository configuration on some RHEL-family systems
├── dnf/                  # DNF configuration, on applicable systems
├── cron.d/               # System cron definitions, if cron is installed
└── logrotate.d/          # Per-application log rotation policies
```

Not every system has all these directories. For example, Debian/Ubuntu commonly use `/etc/apt/`, while RHEL-family systems commonly use DNF repository configuration.

Important files:

- `/etc/passwd`: account metadata such as username, UID, primary GID, home directory and login shell. Password hashes are normally not stored here.
- `/etc/shadow`: protected password hashes and password-aging data on systems using shadow passwords.
- `/etc/group`: group database.
- `/etc/fstab`: static filesystem mount configuration.
- `/etc/hosts`: local static host-name mappings.
- `/etc/hostname`: commonly used for the configured hostname.

View configuration carefully; do not casually overwrite system files. Use `sudoedit` or an editor with appropriate privileges, and keep a backup before risky changes.

```bash
ls -la /etc
getent passwd
getent group
```

### 5.7 `/home` — ordinary users' home directories

Stores personal files and per-user settings for ordinary accounts.

Example:

```text
/home/
└── alex/
    ├── Desktop/
    ├── Documents/
    ├── Downloads/
    ├── Music/
    ├── Pictures/
    ├── Videos/
    ├── .bashrc
    ├── .profile
    ├── .ssh/
    ├── .config/
    ├── .local/
    └── .cache/
```

The names above are illustrative. Desktop folders depend on the desktop environment and user configuration. Files beginning with `.` are hidden by ordinary `ls` output.

- `.bashrc`: commonly contains interactive Bash shell settings.
- `.profile`: commonly used for login-shell environment initialization.
- `.ssh/`: SSH client keys and configuration. Private keys must be protected.
- `.config/`: per-user application configuration, following the XDG convention in many applications.
- `.local/`: per-user application data, executables and other locally installed content.
- `.cache/`: recreatable application cache data.

Useful commands:

```bash
printf '%s\n' "$HOME"
ls -la "$HOME"
getent passwd alex
```

### 5.8 `/root` — root administrator's home directory

This is the home directory of the `root` account, normally `/root`. It is not the root directory `/`.

```bash
sudo ls -la /root
```

Ordinary users normally cannot read it unless permissions or access controls allow it.

### 5.9 `/media` — removable-media mount points

Commonly used by desktop environments and system services for automatically mounted removable storage, such as USB drives or optical media.

Example:

```text
/media/
└── alex/
    └── USB_DRIVE/
```

The exact path is determined by the distribution and desktop environment.

### 5.10 `/mnt` — temporary or manually managed mount point

A conventional place for an administrator to mount a filesystem temporarily or manually.

Example:

```bash
sudo mkdir -p /mnt/backup
sudo mount /dev/sdb1 /mnt/backup
findmnt /mnt/backup
```

Do not assume `/mnt` must always be empty; its contents depend on what has been mounted there.

### 5.11 `/opt` — add-on software

Used for add-on application packages, often third-party or self-contained software installations.

Example:

```text
/opt/
├── vendor-application/
└── monitoring-tool/
```

The package may keep its program files, libraries and resources in its own directory. Package managers may instead install software under `/usr`.

### 5.12 `/srv` — data provided by services

Intended for site-specific data served by this system. Example uses include web, FTP or other service data.

Example:

```text
/srv/
├── www/
│   └── site-a/
└── ftp/
```

This is a conventional location. Many web-server packages use other defaults such as `/var/www`.

### 5.13 `/tmp` — temporary files

Used for temporary files created by applications and users. It may be cleared at reboot or cleaned according to distribution policy and systemd-tmpfiles configuration. Do not assume every file is removed immediately or that every distribution uses the same cleanup schedule.

```bash
ls -ld /tmp
systemd-tmpfiles --cat-config 2>/dev/null | less
```

On many systems, `/tmp` has the sticky bit set. This allows users to create files there while preventing them from deleting or renaming other users' files merely because they share the directory.

### 5.14 `/lost+found` — filesystem recovery directory

Some ext2/ext3/ext4 filesystems contain a `lost+found` directory at the root of the filesystem. Filesystem-checking tools can place recovered orphaned file fragments or objects there. It is not guaranteed to appear on every filesystem type or at the same path in every arrangement.

## 6. The `/etc` configuration hierarchy

Because `/etc` is central to system administration, learn the main files and common subdirectories.

```text
/etc/
├── fstab
├── hostname
├── hosts
├── issue
├── os-release             # Often a symlink or file identifying the OS
├── passwd
├── group
├── shadow
├── gshadow
├── shells
├── sudoers
├── sudoers.d/
├── ssh/
│   ├── ssh_config
│   └── sshd_config
├── systemd/
│   ├── system/
│   └── system.conf
├── security/
├── pam.d/
├── cron.d/
├── cron.daily/
├── logrotate.d/
└── distribution-specific directories
```

The tree is illustrative. File names and directory organization differ by distribution and installed components.

A few commands for exploring configuration:

```bash
ls -l /etc
ls -l /etc/ssh
sudo sshd -T 2>/dev/null | head
getent passwd root
getent group sudo
```

On RHEL-family systems, the primary administrative group is commonly `wheel`; on Debian/Ubuntu, it is commonly `sudo`. This is a distribution convention, not a universal rule.

## 7. The `/home` and `/root` directories

A common mistake is to treat all home directories as interchangeable. They are not.

| Path | User |
|---|---|
| `/home/alex` | Ordinary account named `alex` |
| `/home/sam` | Ordinary account named `sam` |
| `/root` | Administrative account named `root` |

The home directory assigned to an account is recorded in the account database and can be inspected with:

```bash
getent passwd alex
```

The output fields include login name, password placeholder, UID, GID, comment, home directory and login shell.

A user's home directory may be on a separate local filesystem, network home service or another storage system. The path remains part of the unified Linux directory tree.

## 8. The `/usr` hierarchy

`/usr` is a major hierarchy containing most distribution-provided user-space programs, libraries and shared resources. Historically, its name is often misinterpreted as meaning only “user files”; it does **not** mean the same thing as `/home`.

Common structure:

```text
/usr/
├── bin/          # Most ordinary user commands
├── sbin/         # Many system administration commands
├── lib/          # Libraries and package support files
├── lib64/        # Architecture-dependent library path on some systems
├── include/      # Development header files
├── share/        # Architecture-independent data
│   ├── doc/      # Package documentation
│   ├── man/      # Manual pages
│   ├── info/     # Info documentation, if installed
│   ├── locale/   # Localized message/catalog data
│   └── applications/ # Desktop application metadata, if installed
├── local/        # Locally administered software hierarchy
│   ├── bin/
│   ├── sbin/
│   ├── lib/
│   ├── share/
│   └── etc/
├── src/          # Source code, when installed
└── libexec/      # Helper executables, on systems that use it
```

### 8.1 `/usr/bin`

Contains most user commands installed by the distribution and packages. Examples include `ls`, `grep`, `python3`, `tar` and many other applications, depending on what is installed.

### 8.2 `/usr/sbin`

Contains many system administration commands that are not necessarily required in the earliest boot/recovery environment.

### 8.3 `/usr/lib` and `/usr/lib64`

Contain libraries and package-specific program support files. Exact architecture layout varies.

### 8.4 `/usr/share`

Contains architecture-independent resources such as documentation, locale information, icons, application data and manual pages.

### 8.5 `/usr/include`

Contains header files used when compiling software, especially C and C++ programs.

### 8.6 `/usr/local`

A local hierarchy intended for software installed and administered locally rather than managed as part of the distribution's normal system package set.

Typical locations:

- `/usr/local/bin`: locally installed commands
- `/usr/local/sbin`: locally installed administration tools
- `/usr/local/lib`: locally installed libraries
- `/usr/local/share`: local architecture-independent resources

A common convention is to install locally built software under `/usr/local` so it does not overwrite distribution-managed files under `/usr`.

## 9. The `/var` hierarchy

`/var` holds **variable data**: information that changes as the system runs. It is especially important when diagnosing full disks, service failures and application behavior.

```text
/var/
├── cache/          # Re-creatable application/package caches
├── crash/          # Crash reports/dumps, if configured
├── lib/            # Persistent variable application state
├── local/          # Variable data for locally installed software
├── lock/           # Lock-file location or compatibility link on some systems
├── log/            # System and application logs
├── mail/           # Mail spool, if configured
├── opt/            # Variable data for software under /opt
├── run/            # Commonly a compatibility link to /run
├── spool/          # Queued work, print queues, mail queues, etc.
├── tmp/            # Temporary files intended to survive ordinary reboot cleanup
└── www/            # Web data on some distributions/configurations
```

### 9.1 `/var/log`

Stores logs from the operating system and applications. Examples include:

- `journal/`: persistent systemd journal storage, when enabled.
- `apt/`: APT logs on Debian/Ubuntu.
- `dnf.log` or related package-manager logs on some RHEL-family systems.
- `auth.log` on some Debian/Ubuntu configurations.
- `secure` on some RHEL-family configurations.
- `syslog` or `messages` where configured.

Not all systems use the same log files. Some use journald as the primary log store; others also write traditional text log files through a syslog service.

Useful commands:

```bash
sudo du -sh /var/log
sudo find /var/log -type f -size +100M -ls
journalctl -b
journalctl -p err -b
```

### 9.2 `/var/cache`

Stores data that applications can generally regenerate, such as cached package metadata or downloaded reusable content. Cache files can often be removed using the application's supported cleanup tool rather than deleting arbitrary files manually.

### 9.3 `/var/lib`

Stores persistent state maintained by applications and services. Examples may include databases, package-manager state, container runtime state and service metadata.

Do not treat `/var/lib` as a general temporary directory. Removing its contents can destroy application state.

### 9.4 `/var/spool`

Stores queued work awaiting processing. Examples include print jobs, mail queues and scheduled-job data depending on the software installed.

### 9.5 `/var/tmp`

Stores temporary files that are intended to persist longer than files in `/tmp`; the FHS describes them as preserved between system reboots. Administrators should still check the actual system's cleanup policy.

### 9.6 `/var/www`

Commonly used by some Linux distributions and web-server packages for web content, but not a universal FHS requirement. `/srv` is another conventional service-data location.

## 10. Virtual and runtime filesystems: `/dev`, `/proc`, `/sys`, `/run`

Not everything under `/` is stored as ordinary files on an SSD or hard disk. Linux uses special filesystems to expose kernel information, devices and runtime state.

### 10.1 `/proc` — procfs

`/proc` is a virtual filesystem that exposes process and kernel information. Its contents are generated by the kernel; they are not simply ordinary files saved on disk.

Common entries:

| Path | Information |
|---|---|
| `/proc/cpuinfo` | CPU information |
| `/proc/meminfo` | Memory statistics |
| `/proc/cmdline` | Kernel command line |
| `/proc/mounts` | Mount information for the process's mount namespace |
| `/proc/filesystems` | Filesystem types supported/registered by the kernel |
| `/proc/uptime` | System uptime and idle time |
| `/proc/<PID>/` | Information about a particular process |
| `/proc/self/` | Information for the process accessing it |

Commands:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/cmdline
ps aux
```

### 10.2 `/sys` — sysfs

`/sys` is a virtual filesystem exposing the kernel's device model and information about devices, drivers, buses, firmware and kernel subsystems.

Common areas include:

```text
/sys/
├── block/       # Block devices
├── bus/         # Device buses
├── class/       # Device classes
├── devices/     # Device hierarchy
├── firmware/    # Firmware-related interfaces, when present
├── fs/          # Filesystem-related kernel interfaces
├── kernel/      # Kernel interfaces
└── module/      # Loaded kernel module information
```

Commands:

```bash
ls /sys/class
ls /sys/block
ls /sys/bus
```

Do not write to sysfs attributes unless you understand the specific kernel interface and its consequences. Some attributes change hardware or kernel behavior.

### 10.3 `/dev` — device interface

As explained earlier, `/dev` provides device nodes and pseudo-devices. The path `/dev/sda` is a device interface, not the same thing as the filesystem mounted from a partition on that device.

### 10.4 `/run` — volatile runtime state

`/run` holds runtime data created after boot. It is commonly backed by tmpfs and is cleared across reboot. It may contain:

```text
/run/
├── lock/          # Runtime lock files, depending on layout
├── user/          # Per-user runtime directories
├── systemd/       # systemd runtime state
├── udev/          # udev runtime state
└── service-specific PID files, sockets and state
```

A user's runtime directory may be `/run/user/<UID>`. It is normally private to that user.

### 10.5 How to identify virtual filesystems

```bash
findmnt -t proc,sysfs,devtmpfs,tmpfs
mount | grep -E ' on /(proc|sys|dev|run) '
```

## 11. Temporary and mount-point directories

### `/tmp` versus `/var/tmp`

| Directory | Intended role | Reboot behavior |
|---|---|---|
| `/tmp` | Temporary working files | Often cleaned at boot or by a periodic policy; implementation varies |
| `/var/tmp` | Longer-lived temporary files | Intended to survive ordinary reboot cleanup, but policy still applies |

Do not use either location for important permanent data.

### `/media` versus `/mnt`

| Directory | Typical use |
|---|---|
| `/media` | Desktop/automounter locations for removable drives |
| `/mnt` | Administrator-created manual or temporary mount points |

They are conventions, not access-control boundaries. An administrator can mount a filesystem at many other directories.

## 12. Filesystem types you should recognize

A filesystem type determines how files and metadata are organized. These are common examples, not an exhaustive list.

| Filesystem | Main idea | Common use / notes |
|---|---|---|
| **ext4** | Mature journaling filesystem in the ext family | Common general-purpose Linux filesystem; widely used on desktops and servers |
| **XFS** | High-performance journaling filesystem | Common on enterprise Linux; designed for scalability and large filesystems |
| **Btrfs** | Copy-on-write filesystem with advanced features | Supports subvolumes, snapshots, checksums, compression and multi-device features |
| **FAT32 / vfat** | Widely compatible filesystem | Common for EFI System Partitions and removable media; has limitations such as a 4 GiB maximum individual file size in FAT32 |
| **exFAT** | Removable-media filesystem designed for large files | Common on external drives shared with other operating systems |
| **NTFS** | Windows filesystem | Can be accessed from Linux using supported drivers; common on Windows partitions and shared disks |
| **NFS** | Network filesystem protocol | Makes remote server directories accessible in the local directory tree |
| **CIFS / SMB** | Network file-sharing protocol family | Common for accessing Windows/Samba shares |
| **tmpfs** | Memory-backed temporary filesystem, may use swap | Common for `/run` and optionally `/tmp` |
| **procfs** | Virtual filesystem for process/kernel information | Commonly mounted at `/proc` |
| **sysfs** | Virtual filesystem for kernel device/system information | Commonly mounted at `/sys` |
| **devtmpfs** | Device-node filesystem | Commonly used for `/dev` |
| **swap** | Paging space, not a normal directory filesystem | Used as swap partition or swap file; it is not mounted into the normal directory tree like ext4 |

### 12.1 Journaling

A journaling filesystem records planned metadata changes in a journal before or as they are committed to the main filesystem structures. This helps the filesystem recover to a consistent state after an interruption. Journaling does **not** replace backups and does not guarantee that recently written application data will never be lost.

### 12.2 Copy-on-write (CoW)

A copy-on-write filesystem generally writes modified data to new locations rather than overwriting the old blocks immediately. This design can enable efficient snapshots and other features. Btrfs is a well-known Linux example. CoW behavior has performance and operational trade-offs, so it is not automatically best for every workload.

### 12.3 Snapshots are not backups

A snapshot can help recover earlier filesystem state, but it may share the same disk, controller, power supply or administrative failure domain as the original data. Maintain independent backups, preferably including an off-host or offline copy.

## 13. How data is organized inside a filesystem

The exact on-disk layout differs between filesystem types, but several concepts are useful.

### 13.1 Superblock

The superblock stores key filesystem-wide metadata. Depending on the filesystem, this can include filesystem size, status, features, block information and other structural information. Some filesystems keep backup copies or redundant metadata.

### 13.2 Inode

On inode-based filesystems, an inode is a data structure representing a filesystem object. It stores metadata such as file type, permissions, ownership, size, timestamps and references to the data blocks or extents. A filename is normally stored in a directory entry that maps a name to an inode number; the filename is not simply the inode itself.

### 13.3 Directory entry

A directory maps names to filesystem objects (commonly via inode numbers). This is why a directory is more than a visual folder icon: it is part of the filesystem's namespace structure.

### 13.4 Data blocks and extents

File contents are stored in data blocks or in extents that describe ranges of blocks. Filesystems use different allocation and mapping strategies.

### 13.5 Journal

A journaling filesystem uses journal records to help recover filesystem consistency after an unexpected interruption. The journal's exact behavior depends on filesystem and mount options.

### 13.6 Simple conceptual model

```text
Directory entry:  "notes.txt"  ------> inode #12345
                                      |
                                      +-- file type: regular file
                                      +-- owner: alex
                                      +-- group: staff
                                      +-- permissions: rw-r-----
                                      +-- size and timestamps
                                      +-- references to data blocks/extents
                                                  |
                                                  +-- actual file contents
```

The diagram is conceptual. Real filesystem implementations have more structures and optimizations.

## 14. Linux file types, inodes and links

### 14.1 File types shown by `ls -l`

The first character in a long listing often indicates the object type:

| Character | Type | Example |
|---|---|---|
| `-` | Regular file | Text file or executable program |
| `d` | Directory | `/etc` |
| `l` | Symbolic link | `/bin` on a merged-`/usr` system |
| `c` | Character device | Terminal device |
| `b` | Block device | Disk or partition device |
| `p` | FIFO / named pipe | Named inter-process communication endpoint |
| `s` | Unix-domain socket | Local IPC socket |

Check with:

```bash
ls -l /dev | head
file /etc/passwd
stat /etc/passwd
```

### 14.2 What is an inode number?

An inode number identifies an inode within a filesystem. The number is not guaranteed to be globally unique across every mounted filesystem.

```bash
ls -i file.txt
stat file.txt
```

The inode stores metadata; a directory entry associates a name with the inode. This distinction explains how multiple names can refer to the same file object.

### 14.3 Hard link

A hard link is another directory entry referring to the same inode as an existing name. Both names refer to the same underlying file object. A hard link normally cannot cross filesystem boundaries, and creating hard links to directories is generally restricted.

```bash
printf 'Hello\n' > original.txt
ln original.txt second-name.txt
ls -li original.txt second-name.txt
```

The two names should show the same inode number on a filesystem that supports hard links.

Removing one name does not remove the file contents while another hard link remains. The data becomes reclaimable when the link count reaches zero and no process still holds it open.

### 14.4 Symbolic link (symlink)

A symbolic link is a separate filesystem object containing a path to another file or directory. It can cross filesystem boundaries and can point to a target that does not currently exist (a dangling symlink).

```bash
ln -s /etc/ssh/sshd_config ssh-config-link
ls -l ssh-config-link
readlink ssh-config-link
readlink -f ssh-config-link
```

### 14.5 Hard link versus symbolic link

| Feature | Hard link | Symbolic link |
|---|---|---|
| Refers to | Same inode | A pathname to a target |
| Separate inode? | No; shares target inode | Yes |
| Crosses filesystem boundary? | Normally no | Yes, path may cross filesystems |
| Target removed | Other hard-linked name still accesses data | Link can become dangling |
| Directory links | Normally restricted | Can link to directories |

## 15. Paths, navigation and hidden files

### 15.1 Absolute path

An absolute path starts at `/`.

```bash
cd /var/log
```

### 15.2 Relative path

A relative path is interpreted from the current working directory.

```bash
cd Documents
```

### 15.3 Special path components

- `.` means the current directory.
- `..` means the parent directory.
- `~` is expanded by the shell to the current user's home directory in common shells.
- `-` with `cd` returns to the previous working directory in common shells.

```bash
pwd
cd ..
cd ~
cd -
```

### 15.4 Hidden files

A filename beginning with a dot is hidden from the normal `ls` listing; it is not encrypted or protected by being hidden.

```bash
ls -la ~
```

### 15.5 Case sensitivity

Linux filesystems commonly treat `Report.txt` and `report.txt` as different names. Do not rely on case-insensitive behavior unless the specific filesystem and mount configuration support it.

## 16. Ownership and permissions

Linux permissions control which users can read, write or execute files and directories. The common permission model has three classes: owner, group and others.

### 16.1 Read, write and execute

| Permission | Regular file | Directory |
|---|---|---|
| `r` | Read file contents | List names in the directory (subject to search permission) |
| `w` | Modify file contents | Create, remove or rename entries, subject to directory permissions and other controls |
| `x` | Execute file if it is executable | Search/traverse the directory and access entries by name, subject to permissions |

For directories, execute means **search/traverse**, not “run the directory.”

### 16.2 Example listing

```text
-rw-r----- 1 alex staff 2048 Dec 6 10:00 report.txt
```

Breakdown:

- `-`: regular file
- `rw-`: owner can read and write
- `r--`: group can read
- `---`: others have no permissions
- `alex`: owner
- `staff`: group
- `2048`: size in bytes

### 16.3 Numeric permissions

| Number | Permissions |
|---|---|
| `0` | `---` |
| `1` | `--x` |
| `2` | `-w-` |
| `3` | `-wx` |
| `4` | `r--` |
| `5` | `r-x` |
| `6` | `rw-` |
| `7` | `rwx` |

Examples:

```bash
chmod 640 report.txt
chmod 750 private-directory
chmod u+x script.sh
chown alex:staff report.txt
chgrp staff report.txt
```

### 16.4 Default permissions and umask

The shell/process umask removes permission bits from the mode requested when a new file or directory is created. It does not simply assign permissions by itself.

```bash
umask
umask -S
```

Typical requested creation modes are often `666` for files and `777` for directories, before umask and other policies are applied. Applications can request different modes.

### 16.5 Special permission bits

- **setuid**: on executable files, causes execution with the file owner's effective UID, subject to system rules.
- **setgid**: on executables, affects effective group identity; on directories, commonly causes new entries to inherit the directory's group.
- **sticky bit**: on a shared writable directory such as `/tmp`, restricts deletion/renaming of entries to the file owner, directory owner or a privileged process.

Inspect:

```bash
ls -ld /tmp
stat -c '%A %a %U:%G %n' /tmp
```

The sticky bit is commonly shown as `t` in a directory's permission string.

## 17. Mounting and unmounting filesystems

### 17.1 What does mounting mean?

Mounting attaches a filesystem to a directory called a **mount point**. Once mounted, the filesystem's root appears at that directory, and its contents become part of the unified directory tree.

For example, mounting a USB filesystem at `/media/usb` makes its top-level contents accessible as `/media/usb/...`.

The directory's previous contents are hidden while another filesystem is mounted over it; they are not deleted. After unmounting, the original underlying directory contents become visible again.

### 17.2 Inspect devices before mounting

```bash
lsblk -f
blkid
findmnt
```

Identify the correct device, filesystem type and UUID. Device names can change across boots or when hardware is added; UUIDs or labels are often more stable identifiers for configuration.

### 17.3 Create a mount point

```bash
sudo mkdir -p /mnt/data
```

### 17.4 Mount a filesystem

Example only—replace `/dev/sdb1` with the correct device after verifying it:

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/data
```

If the filesystem type can be detected, the `-t` option may be omitted:

```bash
sudo mount /dev/sdb1 /mnt/data
```

Verify:

```bash
findmnt /mnt/data
ls -la /mnt/data
```

### 17.5 Unmount a filesystem

Use the `umount` command (without an “n” after “u”):

```bash
sudo umount /mnt/data
```

You can also unmount by device, if it is unambiguously mounted:

```bash
sudo umount /dev/sdb1
```

Do not remove a USB drive before it has been safely unmounted. Applications may still have files open or be using the mount point.

### 17.6 “Target is busy”

A filesystem may be busy because a process has its current working directory there, has an open file, or is using a file below the mount point.

Investigate:

```bash
sudo fuser -vm /mnt/data
sudo lsof +f -- /mnt/data
```

Close the relevant application or leave the directory in any terminal using it, then retry. Avoid lazy or forced unmount options unless you understand the consequences and have a specific recovery reason.

### 17.7 Bind mounts

A bind mount makes an existing directory tree visible at another location.

```bash
sudo mkdir -p /mnt/project-view
sudo mount --bind /home/alex/projects /mnt/project-view
findmnt /mnt/project-view
```

This does not copy the files. It exposes the same underlying directory tree through another mount location.

## 18. `/etc/fstab` explained

`/etc/fstab` is a configuration file describing filesystems and how they should be mounted. It is commonly used for filesystems mounted during startup and for `mount -a`.

A typical line has six fields:

```text
<source>  <mount-point>  <type>  <options>  <dump>  <fsck-order>
```

Example:

```text
UUID=1111-2222-3333-4444  /data  ext4  defaults,nofail  0  2
```

| Field | Example | Meaning |
|---|---|---|
| Source | `UUID=...` | Device, UUID, label or other source specification |
| Mount point | `/data` | Directory where the filesystem is attached |
| Type | `ext4` | Filesystem type |
| Options | `defaults,nofail` | Mount behavior; `nofail` allows boot to continue if this optional mount is unavailable, depending on systemd/fstab handling |
| Dump | `0` | Legacy `dump` utility field; usually `0` |
| fsck order | `2` | Filesystem-check order for tools that honor this field; root is commonly `1`, other checkable filesystems commonly `2`, and `0` disables this field's check ordering |

Do not copy the example UUID literally. Use the actual UUID from your system:

```bash
sudo blkid
```

### 18.1 Safe workflow for editing `/etc/fstab`

1. Back up the current file.
2. Identify the correct filesystem with `lsblk -f` and `blkid`.
3. Create the mount-point directory.
4. Add the entry carefully.
5. Validate the file and test mounting before rebooting.

```bash
sudo cp -a /etc/fstab /etc/fstab.backup.$(date +%F-%H%M%S)
sudoedit /etc/fstab
sudo findmnt --verify
sudo mount -a
findmnt --real
```

`findmnt --verify` checks fstab-related information. `mount -a` attempts to mount entries that are configured for automatic mounting and are not already mounted. Read any error messages carefully. Do not reboot until the configuration has been tested and corrected.

## 19. Essential filesystem commands

The commands below are useful for Linux administration and practical exams. Some require `sudo`; some options vary slightly across distributions.

### 19.1 Navigate and list

```bash
pwd                     # Print current working directory
ls                      # List names
ls -l                   # Long listing
ls -la                  # Include hidden entries
ls -lh                  # Human-readable sizes
cd /etc                 # Change directory
cd ..                   # Move to parent directory
cd ~                    # Move to home directory
tree -L 2 /etc          # Show a directory tree, if tree is installed
```

### 19.2 Find files and directories

```bash
find /etc -name '*.conf'                  # Find matching names
find /var/log -type f -size +100M         # Files larger than 100 MiB
find /home -type f -user alex             # Files owned by alex
find /tmp -type f -mtime +7               # Files modified more than 7 days ago
find / -xdev -type f -name 'example.txt'  # Search one filesystem; avoid crossing mounts
```

The final example may still produce permission errors. Use `sudo` only when needed and be careful with broad searches from `/`.

### 19.3 Identify file type and metadata

```bash
file /etc/passwd              # Detect file type
stat /etc/passwd              # Detailed metadata
stat -c '%A %a %U:%G %s %n' /etc/passwd
ls -i /etc/passwd             # Show inode number
namei -l /etc/ssh/sshd_config # Show permissions along every path component
readlink /bin                 # Show symlink target text
readlink -f /bin              # Resolve final path where possible
```

### 19.4 Inspect disks, partitions and filesystems

```bash
lsblk                         # Block-device tree
lsblk -f                      # Include filesystem and UUID information
sudo blkid                    # Filesystem UUIDs, labels and types
sudo fdisk -l                 # Partition-table information
sudo parted -l                # Partition information, if parted is installed
df -hT                        # Mounted filesystem capacity and type
df -i                         # Inode availability
findmnt                       # Mounted filesystem tree
findmnt -T /etc/passwd        # Filesystem containing this path
cat /proc/filesystems         # Filesystem types registered/supported by kernel
```

`fdisk -l` and `parted -l` inspect partition layout. Do not use partition-editing commands on a disk unless you understand which disk you are modifying and have a backup.

### 19.5 Measure directory sizes

```bash
du -sh /var/log               # Total size of a directory
du -h --max-depth=1 /var      # One level of directory totals (GNU du)
du -sh /home/*                # Sizes of home directories
```

`df` reports filesystem-level usage. `du` estimates usage by walking directory entries. They answer different questions; see [Section 20](#20-disk-capacity-versus-directory-size).

### 19.6 Create, copy, move and remove directories/files

```bash
mkdir reports
mkdir -p /opt/myapp/logs
cp source.txt destination.txt
cp -a source-directory/ destination-directory/
mv old-name.txt new-name.txt
rmdir empty-directory
rm file.txt
rm -r directory/
```

**Warning:** `rm -r` recursively deletes files. There is generally no recycle bin in a normal shell session. Check the target path before pressing Enter, especially when using `sudo` or variables.

### 19.7 Links

```bash
ln original.txt hard-link.txt
ln -s /etc/ssh/sshd_config sshd-config-link
```

### 19.8 Permissions and ownership

```bash
chmod 640 report.txt
chmod 750 private-directory
chown alex:staff report.txt
chgrp staff report.txt
umask
getfacl report.txt               # ACL display, if available
setfacl -m u:alex:rw report.txt   # Add an ACL entry, if supported
```

### 19.9 Mount operations

```bash
findmnt
findmnt -T /home
sudo mount /dev/sdb1 /mnt/data
sudo mount -a
sudo umount /mnt/data
sudo mount --bind /source /destination
```

### 19.10 Filesystem creation and checking: dangerous operations

Creating a filesystem with `mkfs` normally overwrites filesystem structures on the target device. A filesystem check/repair tool can also modify data. Never copy these commands blindly.

```bash
# DANGEROUS EXAMPLE: formats the named device as ext4.
# Verify the device and ensure it contains no data you need BEFORE running.
sudo mkfs.ext4 /dev/sdX1

# Filesystem check examples; the filesystem should generally be unmounted.
sudo e2fsck -f /dev/sdX1       # ext2/3/4 family example
sudo xfs_repair /dev/sdX1      # XFS repair tool; normally unmounted
```

Replace `/dev/sdX1` only after identifying the correct target. Do not run repair tools on a mounted read-write filesystem unless the tool's documentation explicitly supports the operation. For XFS, `fsck.xfs` does not perform a full repair; `xfs_repair` is the relevant repair utility and normally requires an unmounted filesystem.

## 20. Disk capacity versus directory size

A classic troubleshooting situation is that `df` says a filesystem is full, but `du` does not appear to account for all the used space.

### 20.1 `df` — filesystem usage

```bash
df -hT
```

Shows used and available capacity for mounted filesystems, in human-readable units, including filesystem type.

### 20.2 `du` — directory/file usage

```bash
sudo du -xhd1 /var
sudo du -sh /var/log
```

Estimates space used by files found under directories. The `-x` option keeps traversal on one filesystem; GNU `du` supports `-d` for maximum depth.

### 20.3 Inode exhaustion

A filesystem can run out of available inodes even when it still has free data blocks. This often happens when an application creates a very large number of tiny files.

```bash
df -i
```

If inode usage is 100%, creating new files may fail even when `df -h` shows free capacity.

### 20.4 Deleted file still consumes space

If a process has a file open after its directory entry is deleted, the storage blocks may remain allocated until the process closes the file. `df` can therefore show more used space than `du` can find.

Investigate with:

```bash
sudo lsof +L1
```

Restart or signal the owning service safely if appropriate; do not blindly kill processes.

## 21. Troubleshooting common filesystem problems

### 21.1 “No space left on device”

Check both blocks and inodes:

```bash
df -hT
df -i
sudo du -xhd1 /var | sort -h
sudo lsof +L1
```

Possible causes include genuinely full storage, inode exhaustion, deleted-but-open files, reserved blocks or quotas.

### 21.2 Cannot access a directory: “Permission denied”

Inspect every directory component in the path:

```bash
namei -l /home/alex/Documents/report.txt
ls -ld /home /home/alex /home/alex/Documents
getfacl /home/alex/Documents 2>/dev/null
```

A user needs appropriate search (`x`) permission on each directory in the path, not merely read permission on the final file.

### 21.3 Filesystem did not mount at boot

```bash
findmnt --verify
systemctl --failed
journalctl -b -p err
journalctl -b | grep -iE 'mount|fstab|filesystem'
```

Check the device UUID, mount-point directory, filesystem type, options and dependencies in `/etc/fstab`.

### 21.4 Filesystem is read-only

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
dmesg -T | tail -100
journalctl -k -b -p warning
```

A filesystem may be read-only by design or remounted read-only after detected errors. Do not force it read-write until the cause is understood.

### 21.5 USB drive will not unmount

```bash
findmnt /media/usb
sudo fuser -vm /media/usb
sudo lsof +f -- /media/usb
```

Exit terminals whose current directory is inside the mount, close applications accessing it, then retry `umount`.

### 21.6 Filesystem check or repair

Use the repair tool appropriate to the filesystem. Check the tool's manual and ensure the filesystem is unmounted when required. For valuable data, image or back up the device before attempting repair where feasible.

## 22. Practical LFCS-style exercises

Use a disposable VM or a spare virtual disk. Do not practice formatting, partitioning or repairing on a disk containing important data.

### Exercise 1 — Explore the root hierarchy

```bash
ls -la /
tree -L 2 / 2>/dev/null
```

Identify `/etc`, `/home`, `/root`, `/var`, `/usr`, `/dev`, `/proc`, `/sys` and `/run`.

### Exercise 2 — Identify filesystem types

```bash
lsblk -f
df -hT
findmnt
```

Write down the device, filesystem type, UUID and mount point for each local filesystem you can identify.

### Exercise 3 — Explain where important files live

Find these items:

- SSH server configuration: commonly `/etc/ssh/sshd_config`
- User account database: `/etc/passwd`
- User home directory: check `getent passwd <username>`
- Logs: `/var/log` and/or the systemd journal
- Kernel version: `uname -r`
- Kernel command line: `/proc/cmdline`

### Exercise 4 — Find large files

```bash
sudo find /var -xdev -type f -size +50M -ls
```

Explain why `-xdev` may be useful.

### Exercise 5 — Compare `df` and `du`

```bash
df -hT /var
sudo du -xhd1 /var | sort -h
```

Explain why the results are not identical.

### Exercise 6 — Create a directory and set permissions

```bash
sudo mkdir -p /srv/project-data
sudo chown "$USER":"$(id -gn)" /srv/project-data
chmod 750 /srv/project-data
stat -c '%A %a %U:%G %n' /srv/project-data
```

Explain the meaning of `750`.

### Exercise 7 — Create and inspect links

```bash
printf 'filesystem practice\n' > original.txt
ln original.txt hard.txt
ln -s original.txt soft.txt
ls -li original.txt hard.txt soft.txt
stat original.txt hard.txt soft.txt
```

Compare inode numbers and explain which link contains a pathname.

### Exercise 8 — Mount a spare virtual disk

1. Add a disposable virtual disk to the VM.
2. Identify it using `lsblk -f`.
3. Partition it only if the exercise requires a partition.
4. Create a filesystem only on the confirmed disposable target.
5. Create a mount point under `/mnt`.
6. Mount it and verify with `findmnt`.
7. Create a test file.
8. Unmount it cleanly.

Do not run `mkfs` on the system disk.

### Exercise 9 — Configure persistent mounting

Use the spare test filesystem and its UUID. Add an appropriate `/etc/fstab` entry, verify with `findmnt --verify`, test using `mount -a`, then confirm with `findmnt`. Remove the test entry when finished if it is no longer needed.

### Exercise 10 — Understand virtual filesystems

```bash
findmnt -t proc,sysfs,devtmpfs,tmpfs
cat /proc/meminfo
ls /sys/class
ls -l /dev/null /dev/zero
```

Explain why these paths do not all represent ordinary directories stored on a disk.

## 23. Common misunderstandings

1. **`/` and `/root` are different.** `/` is the top of the directory tree; `/root` is the root account's home directory.
2. **`/usr` does not mean users' home folders.** Ordinary user home directories are generally under `/home`.
3. **A partition is not a filesystem.** A partition is a region of a block device; a filesystem is a structure created on a storage layer.
4. **A mount point is not a copy operation.** Mounting attaches a filesystem to a path; it does not copy data into that directory.
5. **`/dev/sda1` is not the same as `/mnt/data`.** The former is a device node; the latter can be a mount point.
6. **`/proc` and `/sys` are not ordinary on-disk directories.** They expose kernel-generated information and interfaces.
7. **`/tmp` is not permanent storage.** Its contents may be cleaned according to system policy.
8. **`/var/log` is not the only place logs can be found.** Journald may keep logs in its journal, and applications can use their own locations.
9. **A symbolic link is not a hard link.** A symlink stores a path; a hard link is another name for the same inode.
10. **`df` and `du` measure different things.** One reports filesystem capacity; the other estimates usage by walking directory entries.
11. **A successful mount does not mean the data is backed up.** Redundancy, snapshots and backups solve different problems.
12. **Not every distribution has the same tree.** Treat FHS as a guide and inspect the actual machine.

## 24. Glossary

| Term | Explanation |
|---|---|
| Block device | Device providing block-addressable storage, such as a disk or partition |
| Btrfs | Copy-on-write Linux filesystem with snapshots, checksums, subvolumes and other features |
| Directory entry | Name-to-object mapping within a directory |
| Device node | Special file under `/dev` used to access a device or kernel interface |
| ext4 | Mature journaling filesystem in the ext family |
| FHS | Filesystem Hierarchy Standard; guidance for directory placement |
| Filesystem | Structure and rules used to organize files and metadata |
| Filesystem type | Implementation/format such as ext4, XFS or Btrfs |
| Hard link | Another directory entry referencing the same inode |
| Inode | Metadata object identifying a filesystem object within an inode-based filesystem |
| Journal | Record of filesystem operations used to help recover consistency |
| Mount | Attach a filesystem to a directory in the hierarchy |
| Mount point | Directory where a filesystem is attached |
| NFS | Network File System protocol for accessing remote filesystems |
| Partition | Region of a block device described by a partition table |
| procfs | Virtual filesystem exposing process and kernel information at `/proc` |
| Superblock | Filesystem-wide metadata structure |
| Symlink | Filesystem object containing a path to another object |
| sysfs | Virtual filesystem exposing kernel device and subsystem information at `/sys` |
| tmpfs | Temporary memory-backed filesystem that may use swap |
| UUID | Universally unique identifier commonly used to identify a filesystem or partition |
| XFS | Scalable high-performance journaling filesystem |

## 25. Knowledge check

Answer these questions without looking at the earlier sections.

1. What is the difference between a filesystem type and the Linux directory hierarchy?
2. What is the difference between `/` and `/root`?
3. Which directory normally contains system configuration files?
4. Where are ordinary users' home directories normally stored?
5. What is the conventional purpose of `/usr`?
6. What types of data are commonly stored under `/var`?
7. What is the difference between `/tmp` and `/var/tmp`?
8. Why is `/proc` described as a virtual filesystem?
9. What information can you inspect under `/sys`?
10. What is the difference between a device node such as `/dev/sdb1` and a mount point such as `/mnt/backup`?
11. Explain the difference between a partition and a filesystem.
12. What is an inode, and where is a filename-to-inode mapping represented?
13. What is the difference between a hard link and a symbolic link?
14. What does mounting a filesystem do?
15. What is the purpose of `/etc/fstab`?
16. What do the `df -hT` and `du -sh` commands report?
17. Why can a filesystem report no space left even when `df -h` shows free capacity?
18. Why should a filesystem normally be unmounted before a repair operation?
19. What is a merged-`/usr` layout?
20. Why are snapshots not a complete replacement for independent backups?

### Answer guide

1. A filesystem type defines storage format/behavior; the hierarchy defines path organization beginning at `/`.
2. `/` is the top directory; `/root` is the root administrator's home directory.
3. `/etc`.
4. Usually `/home/<username>`.
5. Most distribution-provided user-space programs, libraries and shared resources.
6. Variable data such as logs, caches, persistent application state and spool queues.
7. `/tmp` is short-lived temporary storage; `/var/tmp` is intended to survive ordinary reboot cleanup, subject to policy.
8. Its entries are generated by the kernel to expose process and kernel information.
9. Device, bus, class, driver and kernel subsystem information.
10. `/dev/sdb1` is a device interface; `/mnt/backup` is a directory path used as a mount point.
11. A partition is a block-device region; a filesystem is a structure created on a storage layer.
12. An inode stores metadata and data references; a directory entry maps a name to the inode.
13. A hard link shares the same inode; a symlink stores a path to a target.
14. It attaches a filesystem at a directory so its contents appear in the unified tree.
15. It describes filesystems and their mount configuration.
16. `df` reports filesystem capacity; `du` estimates file/directory usage.
17. Inode exhaustion can prevent file creation even when data blocks remain free.
18. Repairing a mounted, active filesystem can cause corruption or inconsistent results; follow the filesystem tool's documented requirements.
19. `/bin`, `/sbin` and `/lib` are commonly symlinks into corresponding directories under `/usr`.
20. Snapshots can share the same failure domain and are not necessarily independent copies.

## 26. References

These sources provide the formal directory-layout guidance and technical details behind this guide. Distribution-specific paths and defaults should always be checked on the actual machine.

1. [Filesystem Hierarchy Standard (FHS), version 3.0 — FreeDesktop/X.Org](https://specifications.freedesktop.org/fhs/latest/) — directory purposes and hierarchy guidance.
2. [Debian Administrator's Handbook — Organization of the Filesystem Hierarchy](https://www.debian.org/doc/manuals/debian-handbook/sect.filesystem-hierarchy.en.html) — practical explanation of common top-level directories.
3. [Ubuntu documentation — Filesystem Hierarchy Standard](https://ubuntu.com/project/docs/how-ubuntu-is-made/concepts/filesystem-hierarchy-standard/) — Ubuntu-oriented directory reference.
4. [`inode(7)` — Linux manual pages](https://man7.org/linux/man-pages/man7/inode.7.html) — inode metadata and file types.
5. [`mount(8)` — Linux manual pages](https://man7.org/linux/man-pages/man8/mount.8.html) — mounting and the unified directory tree.
6. [`findmnt(8)` — Linux manual pages](https://man7.org/linux/man-pages/man8/findmnt.8.html) — inspecting mounted filesystems.
7. [Linux kernel documentation — ext4](https://docs.kernel.org/admin-guide/ext4.html) — ext4 features and behavior.
8. [Linux kernel documentation — XFS](https://www.kernel.org/doc/html/latest/admin-guide/xfs.html) — XFS design and features.
9. [Btrfs documentation — Introduction](https://btrfs.readthedocs.io/en/stable/Introduction.html) — Btrfs copy-on-write, snapshots, checksums and other features.

---

## Final mental model

Remember these five statements:

1. **The Linux directory hierarchy begins at `/`.** Every absolute path is located somewhere below it.
2. **A filesystem type describes how storage is organized.** ext4, XFS and Btrfs are examples; `/etc`, `/home` and `/var` are directory paths.
3. **Mounting connects a filesystem to the directory tree.** A disk or partition becomes accessible through a mount point.
4. **The directory names communicate purpose.** `/etc` is configuration, `/home` is user data, `/usr` is most installed userland software, `/var` is changing data, and `/proc` and `/sys` expose kernel information.
5. **Always inspect before changing.** Use `lsblk -f`, `findmnt`, `df -hT`, `df -i`, `stat` and `namei -l` to understand the system before formatting, mounting, deleting or changing permissions.

If you can explain these relationships and use the commands in this guide safely, you have a strong foundation for Linux filesystem administration.
