# The Complete Linux Boot Process: From Power-On to a Fully Operational System

> **A step-by-step guide from A to Z**
>
> This document explains what happens between pressing the computer's power button and reaching a usable Linux system. It covers firmware, boot-device selection, GRUB, the Linux kernel, initramfs, the real root filesystem, systemd, services, login, and the user session.

## Contents

1. [The complete boot process at a glance](#1-the-complete-boot-process-at-a-glance)
2. [Stage 1 — Power on](#2-stage-1--power-on)
3. [Stage 2 — BIOS/UEFI initialization and POST](#3-stage-2--biosuefi-initialization-and-post)
4. [Stage 3 — Boot-device selection](#4-stage-3--boot-device-selection)
5. [Stage 4 — Loading the bootloader](#5-stage-4--loading-the-bootloader)
6. [Stage 5 — The GRUB menu and kernel selection](#6-stage-5--the-grub-menu-and-kernel-selection)
7. [Stage 6 — Loading the Linux kernel](#7-stage-6--loading-the-linux-kernel)
8. [Stage 7 — Kernel decompression and early initialization](#8-stage-7--kernel-decompression-and-early-initialization)
9. [Stage 8 — initramfs runs](#9-stage-8--initramfs-runs)
10. [Stage 9 — Finding and mounting the real root filesystem](#10-stage-9--finding-and-mounting-the-real-root-filesystem)
11. [Stage 10 — Starting systemd (PID 1)](#11-stage-10--starting-systemd-pid-1)
12. [Stage 11 — systemd targets and service startup](#12-stage-11--systemd-targets-and-service-startup)
13. [Stage 12 — Starting essential services](#13-stage-12--starting-essential-services)
14. [Stage 13 — Login prompt and authentication](#14-stage-13--login-prompt-and-authentication)
15. [Stage 14 — User session and desktop environment](#15-stage-14--user-session-and-desktop-environment)
16. [Important boot files and directories](#16-important-boot-files-and-directories)
17. [Commands for investigating the boot process](#17-practical-commands-for-investigating-the-boot-process)
18. [Common boot problems and troubleshooting](#18-common-boot-problems-and-troubleshooting)
19. [Essential terminology](#19-essential-terminology)
20. [Knowledge-check questions](#20-knowledge-check-questions)
21. [The final mental model](#21-the-final-mental-model)

---

## 1. The complete boot process at a glance

The Linux boot process is the sequence of operations that takes place between pressing the power button and reaching a usable Linux system.

This guide uses a typical modern Linux installation with:

- UEFI firmware (although legacy BIOS is also explained).
- GRUB2 as the bootloader.
- The Linux kernel.
- An initial RAM filesystem (`initramfs`).
- `systemd` as the init system and service manager.
- GNOME or KDE as an example desktop environment, where a graphical interface is installed.

The same broad concepts apply to Ubuntu, Debian, Rocky Linux, RHEL, Fedora, and many other distributions. Exact filenames, service names, tools, and implementation details can differ between distributions.

### The high-level sequence

```text
┌─────────────────────────────────────────────┐
│ 1. POWER ON                                 │
│    The motherboard and CPU begin startup.  │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 2. BIOS / UEFI                              │
│    Firmware initializes hardware and runs   │
│    the Power-On Self-Test (POST).            │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 3. BOOT-DEVICE SELECTION                    │
│    Firmware selects a boot entry/device.    │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 4. BOOTLOADER                               │
│    Firmware launches a bootloader such as   │
│    GRUB (often through an EFI application).│
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 5. GRUB MENU                                │
│    A Linux entry/kernel is selected.        │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 6–7. LINUX KERNEL                           │
│    Kernel image is loaded; early startup,   │
│    decompression and initialization occur.  │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 8. INITRAMFS                                │
│    Early userspace loads required drivers,  │
│    discovers storage, unlocks/activates     │
│    devices, and prepares the real root.     │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 9. REAL ROOT FILESYSTEM                     │
│    The system transitions from the          │
│    temporary initramfs to the installed /. │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 10–12. SYSTEMD AND SERVICES                 │
│    PID 1 starts targets and required        │
│    services, often with parallel startup.  │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 13. LOGIN                                  │
│    A text login or graphical login manager │
│    accepts the user's credentials.          │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 14. USER SESSION                            │
│    A shell or desktop environment starts.  │
└──────────────────────┬──────────────────────┘
                       ▼
              LINUX SYSTEM READY
```

### 4:3 visual infographic

The following infographic gives a compact visual overview of the same journey.

![The Linux boot process — 4:3 infographic](./img/linux_boot_process_4x3.png)

### The sequence in one line

**Power ON → BIOS/UEFI → Boot-device selection → Bootloader/GRUB → Kernel → initramfs → Real root filesystem → systemd → Services → Login → User session.**

---

## 2. Stage 1 — Power on

When you press the computer's power button, the computer begins its startup sequence.

### What happens?

1. The power supply provides the electrical power required by the motherboard and other components.
2. The motherboard's power-management circuitry begins the startup sequence.
3. The CPU is brought out of its reset state.
4. The CPU begins executing firmware instructions from the motherboard's firmware memory.

### CPU reset vector

The **reset vector** is the predefined location at which a processor begins executing instructions after reset. On conventional x86 systems, execution begins in a location that leads into the platform firmware's startup code.

### Important point

The Linux kernel has **not** started running yet. At this point, the computer is beginning its hardware and firmware startup process.

**Analogy:** Think of switching on a factory. Before production starts, the factory's control system must initialize the building, machines, and essential equipment.

---

## 3. Stage 2 — BIOS/UEFI initialization and POST

The firmware initializes the platform and prepares the computer to load an operating system.

A computer generally uses one of two firmware approaches:

| BIOS | UEFI |
|---|---|
| Older firmware model | Modern firmware interface |
| Traditionally associated with MBR-based booting | Commonly used with GPT disks and EFI System Partitions |
| Legacy boot code is loaded from a boot sector | Firmware can launch EFI executable applications |
| More limited traditional boot architecture | Supports UEFI boot entries and modern boot management |

### What is BIOS?

**BIOS** means **Basic Input/Output System**. It is firmware responsible for initializing hardware and beginning the boot process on older systems.

### What is UEFI?

**UEFI** means **Unified Extensible Firmware Interface**. It is the modern firmware interface that initializes the platform and manages the process of selecting and launching an operating-system boot application.

### What is POST?

**POST** means **Power-On Self-Test**. It is a set of firmware checks and initialization operations performed during startup. The exact checks vary by hardware and firmware.

Typical activities include:

- CPU initialization.
- RAM detection and memory initialization.
- Motherboard and chipset initialization.
- Storage-controller detection.
- Keyboard and other peripheral initialization.
- Graphics initialization, where applicable.

Firmware also makes hardware information and platform services available to the operating system.

### What happens when POST fails?

Possible symptoms include:

- No display output.
- Firmware beep or diagnostic codes.
- Hardware warning messages.
- Memory-related errors.
- CPU or motherboard-related errors.

At this point, Linux has still not started. Troubleshooting should begin with the hardware and firmware rather than Linux services.

**Analogy:** POST is similar to a vehicle checking essential systems before allowing it to be driven.

---

## 4. Stage 3 — Boot-device selection

After hardware initialization, firmware determines which device or boot entry to launch.

Possible boot devices include:

1. Internal SSD.
2. Internal HDD.
3. USB flash drive.
4. Optical drive.
5. Network boot device.

### UEFI boot entries and NVRAM

On UEFI systems, firmware commonly stores boot entries and boot-order settings in **NVRAM**.

**NVRAM** means **Non-Volatile Random Access Memory**. In this context, it is persistent firmware storage used to retain configuration information, including boot entries and their order.

A simplified boot order might look like this:

```text
BootOrder:
1. Ubuntu
2. Windows Boot Manager
3. USB Drive
4. Network Boot
```

The firmware attempts the configured entries according to the boot order and the device/application availability.

### What is the EFI System Partition (ESP)?

The **EFI System Partition**, commonly abbreviated **ESP**, is a special partition used by UEFI systems to store EFI boot applications and related files.

It is normally formatted with FAT32. Linux installations often mount it at `/boot/efi`, although the mount point can differ.

A simplified directory layout might look like this:

```text
/boot/efi/
└── EFI/
    ├── ubuntu/
    │   ├── shimx64.efi
    │   └── grubx64.efi
    └── BOOT/
        └── BOOTX64.EFI
```

The actual directory names and files depend on the distribution, architecture, bootloader arrangement, and Secure Boot configuration.

### Important distinction

- **Firmware boot order** determines which boot entry or device the firmware tries.
- **GRUB's menu** determines which operating-system or kernel entry the bootloader launches after GRUB has started.

These are related but separate selection stages.

---

## 5. Stage 4 — Loading the bootloader

Once firmware selects a boot entry, it launches the bootloader.

A **bootloader** is a program responsible for loading the operating-system kernel into memory, supplying boot parameters, and transferring control to the kernel.

A familiar Linux bootloader is **GNU GRUB**, which stands for **GRand Unified Bootloader**.

### What does GRUB do?

GRUB can:

- Find available Linux kernel images.
- Present a boot menu.
- Load a selected kernel into memory.
- Load the initial RAM filesystem (`initramfs`).
- Pass kernel command-line parameters.
- Transfer control to the kernel.

GRUB is common, but it is not the only Linux bootloader. Other options include systemd-boot and rEFInd.

### Typical UEFI boot path

A simplified UEFI boot path may look like this:

```text
UEFI Firmware
     |
     v
EFI System Partition
     |
     v
shimx64.efi (if used)
     |
     v
GRUB EFI application (for example, grubx64.efi)
     |
     v
GRUB bootloader
```

Some systems launch GRUB directly; others use an intermediate component such as shim.

### What is shim?

**Shim** is a small EFI bootloader commonly used by Linux distributions in Secure Boot configurations. It can validate and launch the next trusted boot component according to the distribution's Secure Boot arrangement.

### What is Secure Boot?

**Secure Boot** is a UEFI security feature that checks the signatures of boot components against trusted keys or certificates before allowing them to execute. The exact trust chain depends on the platform and distribution.

---

## 6. Stage 5 — The GRUB menu and kernel selection

After GRUB starts, it may display a boot menu.

A simplified example:

```text
GNU GRUB

Ubuntu
Advanced options for Ubuntu
Memory test (memtest86+)
```

The available entries depend on the installed operating systems and GRUB configuration.

You may be able to select:

- A normal Linux boot entry.
- An older installed kernel.
- Recovery mode.
- Advanced boot options.
- Another installed operating system.

### What if you do not select an entry?

GRUB normally launches the configured default entry after its timeout expires.

### Where is GRUB configured?

On Ubuntu and Debian systems, a common source configuration file is:

```bash
/etc/default/grub
```

The generated GRUB configuration is commonly:

```bash
/boot/grub/grub.cfg
```

On RHEL-family systems, generated configuration is commonly found under `/boot/grub2/`, although UEFI layouts can have additional distribution-specific details.

For Ubuntu/Debian, regenerate the GRUB configuration after changing its source settings with:

```bash
sudo update-grub
```

On many RHEL-family systems, a common command is:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

**Do not normally edit the generated `grub.cfg` directly.** Edit the appropriate source configuration and regenerate the file using the distribution's supported method.

---

## 7. Stage 6 — Loading the Linux kernel

The bootloader loads the Linux kernel into RAM and prepares to transfer control to it.

### What is the Linux kernel?

The **kernel** is the central component of the Linux operating system. It manages system resources and provides the core interfaces through which software uses hardware and operating-system services.

Its major responsibilities include:

| Function | What it does |
|---|---|
| Process management | Creates, tracks, and schedules processes and threads |
| Memory management | Manages physical memory and virtual address spaces |
| Device management | Coordinates hardware access through device drivers |
| Filesystem management | Provides filesystem infrastructure and interfaces |
| Networking | Implements network protocols and network-device support |
| Security | Enforces kernel-level security mechanisms and access controls |
| System calls | Provides interfaces through which user programs request kernel services |

### What is the kernel image?

The kernel image is commonly stored in `/boot`.

For example:

```text
/boot/vmlinuz-6.8.0-xx-generic
```

The exact version and filename vary by distribution. `vmlinuz` is a conventional name for a packaged kernel image; on many systems it is compressed or contains a compressed kernel payload.

### What does GRUB load?

Two important components are generally loaded for a normal Linux boot:

1. The Linux kernel image.
2. The initramfs image.

The bootloader also supplies kernel command-line parameters. It then transfers control to the kernel.

---

## 8. Stage 7 — Kernel decompression and early initialization

The Linux kernel begins executing its startup code. On many architectures and configurations, early startup code decompresses the kernel before its main initialization continues.

The kernel initializes fundamental operating-system components.

### A. Memory management

The kernel establishes memory-management structures and begins managing physical memory and virtual memory.

### B. CPU and processor initialization

The kernel initializes processor-specific functionality and prepares the CPU for operating-system execution.

### C. Interrupt handling

Interrupts allow hardware and software events to notify the CPU that something requires attention. The kernel sets up the mechanisms needed to handle these events.

### D. Process scheduling

The kernel initializes its scheduler, which decides which runnable processes or threads execute on available CPUs.

### E. Device drivers

Drivers allow the kernel to communicate with hardware such as:

- Storage controllers.
- USB controllers.
- Network interfaces.
- Graphics devices.
- Other peripheral devices.

Some drivers are built directly into the kernel. Others are provided as loadable kernel modules.

### F. Kernel subsystems

The kernel initializes or prepares other essential subsystems, including the virtual filesystem infrastructure, networking, and device-management mechanisms.

### What is VFS?

**VFS** means **Virtual Filesystem Switch**. It provides a common interface through which applications and the kernel interact with different filesystem implementations.

Examples of filesystems include:

- ext4.
- XFS.
- Btrfs.
- NFS.

Conceptually:

```text
ext4      XFS      Btrfs      NFS
  \        |         |        /
   \       |         |       /
       Virtual Filesystem Switch (VFS)
                    |
                    v
               Linux Kernel
```

VFS allows Linux to support different filesystem types through a consistent interface.

---

## 9. Stage 8 — initramfs runs

This is one of the most important concepts in Linux booting and Linux administration.

### What is initramfs?

**initramfs** means **initial RAM filesystem**. It is an initial root filesystem loaded into memory during boot. It provides an early userspace environment containing tools, scripts, and sometimes modules needed to prepare the actual root filesystem.

The kernel mounts this initial filesystem as its temporary root and runs its initialization program, commonly `/init`.

### Why does Linux need initramfs?

Imagine Linux is installed on an SSD that requires a particular storage-controller driver. The kernel needs that driver before it can access the installed root filesystem.

But what if the driver is stored on the root filesystem itself?

This creates a dependency problem:

- Linux needs the driver to access the disk.
- The driver is located on the disk that Linux cannot yet access.

initramfs helps solve this problem by providing early userspace tools and required drivers before the real root filesystem is available.

### What happens inside initramfs?

Depending on the system, initramfs may:

1. Load necessary kernel modules.
2. Detect storage devices.
3. Activate software RAID arrays.
4. Activate LVM logical volumes.
5. Unlock encrypted disks.
6. Discover the actual root filesystem.
7. Prepare the real root filesystem for mounting.

Not every system needs all these operations. The exact steps depend on the storage configuration and the initramfs implementation.

### Where is initramfs stored?

Common examples include:

**Ubuntu/Debian:**

```text
/boot/initrd.img-<kernel-version>
```

**RHEL/Fedora:**

```text
/boot/initramfs-<kernel-version>.img
```

The naming convention can differ by distribution and version.

### How can you inspect initramfs?

Ubuntu/Debian:

```bash
lsinitramfs /boot/initrd.img-$(uname -r)
```

RHEL/Fedora:

```bash
lsinitrd /boot/initramfs-$(uname -r).img
```

**Analogy:** Think of initramfs as a temporary toolbox. It contains the equipment needed to access and prepare the actual workshop — the real root filesystem.

---

## 10. Stage 9 — Finding and mounting the real root filesystem

After initramfs has prepared the required storage devices, it identifies the real root filesystem.

The root filesystem is mounted at:

```text
/
```

This is the foundation of the Linux directory hierarchy.

A simplified directory tree looks like this:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

The exact directory layout can differ between distributions, especially where merged-`/usr` arrangements are used.

### What is mounting?

**Mounting** means attaching a filesystem to a directory in the Linux directory hierarchy.

For example:

```bash
sudo mount /dev/sda2 /mnt
```

This attaches the filesystem on `/dev/sda2` to the directory `/mnt`, provided the device contains a mountable filesystem and the mount point exists.

During boot, initramfs generally mounts or prepares the actual root filesystem at a temporary location before transitioning into it.

### What is switch_root?

`switch_root` is a utility used by early userspace to transition from the temporary initramfs environment to the actual root filesystem. It replaces the temporary root environment and starts the real init program.

### What is pivot_root?

`pivot_root` is a Linux system call that changes the root filesystem of a process. It is related to root-filesystem transitions, but it is not identical to `switch_root` and is not used in exactly the same way in every boot implementation.

### Important detail

The transition from initramfs to the real root filesystem must succeed before the normal installed userspace can start. If initramfs cannot find or prepare the root filesystem, the machine may drop into an initramfs emergency shell.

---

## 11. Stage 10 — Starting systemd (PID 1)

Once the system has transitioned to its installed root filesystem, the normal userspace initialization process starts.

On many modern Linux distributions, this process is **systemd**.

### What is systemd?

`systemd` is an init system and service manager. It starts and manages services, handles dependencies, coordinates mount points, manages system states, and helps bring the system to its configured operating state.

Not every Linux distribution uses systemd. Alternatives include OpenRC, runit, and SysVinit.

### What is PID 1?

**PID** means **Process Identifier**. Each process running in Linux has a process ID.

The first userspace process started by the kernel is normally assigned:

```text
PID = 1
```

On a typical systemd-based installation, `/sbin/init` may be a symbolic link to the systemd executable.

Check it with:

```bash
ls -l /sbin/init
```

Inspect PID 1 with:

```bash
ps -p 1 -o pid,ppid,comm,args
```

Typical output may resemble:

```text
PID  PPID  COMMAND  COMMAND
1    0     systemd  /sbin/init
```

The exact output depends on the distribution and system configuration.

### What does systemd manage?

- System services.
- Mount points.
- Swap devices.
- Device-related units.
- Logging integration.
- Network-related services.
- User sessions.
- Service dependencies.
- Startup targets.

### Important distinction

**systemd is not the Linux kernel.** It is a userspace program that runs on top of the kernel. The kernel provides the fundamental operating-system mechanisms; systemd coordinates many userspace startup and service-management tasks.

---

## 12. Stage 11 — systemd targets and service startup

systemd does not simply launch every service in one rigid sequence. It uses units, dependencies, and ordering relationships to coordinate startup. Many units can start in parallel when their dependencies permit it.

### What is a systemd unit?

A **unit** is an object that systemd can manage. Different unit types represent different kinds of resources or activities.

| Unit type | Purpose |
|---|---|
| `.service` | Manages a service or process |
| `.target` | Groups units into a system state or startup milestone |
| `.mount` | Manages a mount point |
| `.automount` | Manages an automount point |
| `.socket` | Manages a socket and socket activation |
| `.timer` | Schedules time-based activation |
| `.device` | Represents a device known to systemd |
| `.swap` | Manages a swap device or file |

### What is a target?

A **target** groups units together to represent a particular system state or boot milestone. It is useful to think of a target as a destination that systemd works towards.

Some important targets are:

| Target | Purpose |
|---|---|
| `poweroff.target` | Shuts down the system |
| `rescue.target` | Provides a minimal recovery environment with essential services |
| `multi-user.target` | Provides a multi-user system, normally without a graphical login manager |
| `graphical.target` | Provides a graphical login environment, normally building on `multi-user.target` |
| `default.target` | The default boot destination, commonly linked to `graphical.target` or `multi-user.target` |

### Check the default target

```bash
systemctl get-default
```

Example output:

```text
graphical.target
```

### Change the default target

To configure a text-based multi-user system as the default:

```bash
sudo systemctl set-default multi-user.target
```

To configure a graphical environment as the default:

```bash
sudo systemctl set-default graphical.target
```

These changes affect subsequent boots.

To switch to a target immediately:

```bash
sudo systemctl isolate multi-user.target
```

**Caution:** Isolating a different target can stop services. If you are connected remotely, you may terminate your own SSH session or other critical services.

---

## 13. Stage 12 — Starting essential services

As systemd works through unit dependencies and ordering, it starts the services required by the configured system state.

Examples include:

| Service or component | Purpose |
|---|---|
| `systemd-udevd` | Handles device events and device-node management |
| `systemd-journald` | Collects and stores journal messages |
| `NetworkManager` | Manages network connections on systems using it |
| `systemd-networkd` | Configures network interfaces on systems using it |
| `sshd` | Provides the SSH server daemon |
| `cron` / `crond` | Runs scheduled cron jobs |
| `dbus` | Provides inter-process communication |
| `firewalld` | Manages firewall configuration on systems using it |
| `systemd-logind` | Manages user logins and sessions |

Not every Linux system uses all these components. For example, NetworkManager and systemd-networkd are alternative network-management solutions, and service names can vary between distributions.

### What is a daemon?

A **daemon** is a background process that provides a service without requiring direct user interaction.

For example:

- `sshd` is an SSH daemon that accepts remote SSH connections.
- `crond` is a daemon that runs scheduled cron jobs on systems using cron.

### Inspect services

List loaded service units:

```bash
systemctl list-units --type=service
```

List failed units:

```bash
systemctl --failed
```

Check the SSH server service. The service name depends on the distribution:

```bash
systemctl status sshd
```

On Debian/Ubuntu, the service is commonly named `ssh`:

```bash
systemctl status ssh
```

---

## 14. Stage 13 — Login prompt and authentication

After the system reaches the appropriate startup state, it presents a way for a user to log in. The interface may be text-based or graphical.

### A. Command-line login

This is common on servers and minimal installations.

A text terminal login is commonly provided by `getty` or `agetty`.

A simplified example:

```text
Ubuntu Linux

login: admin
Password:
```

The user enters a username and password. Authentication and account checks are handled through the system's configured authentication stack.

### B. Graphical login

Desktop Linux installations commonly use a **display manager**, which provides the graphical login screen.

Examples include:

| Display manager | Common association |
|---|---|
| GDM | GNOME |
| SDDM | KDE Plasma |
| LightDM | Various desktop environments |

The exact pairing is not mandatory; display managers and desktop environments can be configured in different combinations.

### What is PAM?

**PAM** means **Pluggable Authentication Modules**. It is a framework that allows Linux applications and services to use configurable authentication mechanisms.

Depending on the system's configuration, PAM-related checks may include:

- User credential verification.
- Account validity.
- Password policies.
- Access restrictions.
- Session setup.

The login process is separate from the earlier kernel startup. At this point, the operating system has already started and is accepting a user session.

---

## 15. Stage 14 — User session and desktop environment

After successful authentication, Linux starts the user's session.

On a graphical system, this may involve:

1. Starting the graphical session.
2. Initializing the display server or compositor.
3. Starting the desktop environment.
4. Loading user applications and settings.
5. Starting user-specific background services.

### What is a desktop environment?

A **desktop environment** is the graphical workspace through which a user interacts with Linux.

Examples include:

- GNOME.
- KDE Plasma.
- XFCE.
- Cinnamon.

### What is Wayland?

**Wayland** is a modern display-server protocol used by graphical Linux environments to coordinate graphical applications and screen output. A Wayland compositor is central to a Wayland graphical session.

### What is X11?

**X11**, also called the X Window System, is an older graphical display-system protocol. Xorg is a widely known X server implementation. X11 is still supported by many Linux distributions and desktop environments.

### What is a shell?

A **shell** is a program that provides a command-line interface for interacting with the operating system.

Common Linux shells include:

- Bash.
- Zsh.
- Fish.
- Dash.

For example, when you open a terminal and execute:

```bash
ls -l
```

you are interacting with a shell. The shell interprets the command and requests the corresponding operation from the operating system.

### When is boot complete?

There is no single definition of “ready” that applies to every Linux workload. For a desktop, readiness usually means the login and desktop session are usable. For a server, it may mean that essential services, storage, and remote access are available. A system can be fully operational without any graphical desktop environment.

---

## 16. Important boot files and directories

You should know where the main boot-related components and configuration files are stored.

| Path | Purpose |
|---|---|
| `/boot/` | Kernel images and other boot-related files |
| `/boot/vmlinuz-*` | Common naming pattern for Linux kernel images |
| `/boot/initrd.img-*` | Common initramfs filename pattern on Ubuntu/Debian |
| `/boot/initramfs-*` | Common initramfs filename pattern on RHEL/Fedora |
| `/boot/grub/` | GRUB files and generated configuration on many Debian-based systems |
| `/etc/default/grub` | GRUB configuration inputs on many distributions |
| `/boot/efi/` | Common mount point for the EFI System Partition |
| `/etc/fstab` | Filesystem mount configuration |
| `/etc/systemd/` | systemd configuration and unit-related configuration |
| `/etc/systemd/system/` | Administrator-managed systemd unit files and overrides |
| `/usr/lib/systemd/system/` | Distribution-provided systemd unit files on many distributions |
| `/sbin/init` | Common init entry point; often a link to systemd on systemd-based systems |

### Why is `/etc/fstab` important?

`/etc/fstab` describes filesystems that Linux should mount, along with their mount points and options. A faulty entry can cause a mount failure during startup and may lead to emergency mode, depending on the filesystem and mount configuration.

A simplified example:

```text
# <file system>  <mount point>  <type>  <options>  <dump>  <pass>
UUID=xxxx        /              ext4    defaults   0       1
UUID=yyyy        /home          ext4    defaults   0       2
```

This is an illustrative format, not a configuration to copy without using the correct UUIDs, filesystems, and mount options for the actual machine.

---

## 17. Practical commands for investigating the boot process

These commands are useful for Linux administration, troubleshooting, and LFCS preparation.

### A. Inspect the running kernel

Display the running kernel release:

```bash
uname -r
```

Display general kernel and system information:

```bash
uname -a
```

### B. Inspect the kernel command line

```bash
cat /proc/cmdline
```

This displays the parameters passed to the kernel by the bootloader.

Example (illustrative):

```text
BOOT_IMAGE=/vmlinuz-6.x root=UUID=xxxx ro quiet
```

A parameter such as `root=UUID=...` identifies the root filesystem that the boot process should use.

### C. Examine kernel messages

Display kernel ring-buffer messages:

```bash
dmesg
```

Display timestamps in a human-readable form where possible:

```bash
dmesg -T
```

### D. Examine system boot logs

Display journal messages from the current boot:

```bash
journalctl -b
```

Display error-priority messages and more severe messages from the current boot:

```bash
journalctl -b -p err
```

Display messages from the previous boot, if those logs have been retained:

```bash
journalctl -b -1
```

### E. Analyze boot performance

Show boot timing information:

```bash
systemd-analyze time
```

List units according to their recorded startup duration:

```bash
systemd-analyze blame
```

Show the critical dependency chain affecting startup:

```bash
systemd-analyze critical-chain
```

Generate an SVG visualization of the boot sequence:

```bash
systemd-analyze plot > boot.svg
```

**Interpretation caution:** `systemd-analyze blame` reports individual unit startup durations. It does not necessarily identify the cause of the overall boot delay. Units can start in parallel, and a unit's time may not lie on the critical path.

### F. Inspect systemd targets

Show the default target:

```bash
systemctl get-default
```

List loaded target units:

```bash
systemctl list-units --type=target
```

Show dependencies of the graphical target:

```bash
systemctl list-dependencies graphical.target
```

### G. Inspect disks and filesystems

Display block devices:

```bash
lsblk
```

Display filesystems, labels, and UUIDs:

```bash
lsblk -f
```

Display block-device attributes:

```bash
sudo blkid
```

Display the filesystem mounted as root:

```bash
findmnt /
```

### H. Inspect UEFI configuration

Display UEFI boot entries and boot order, where supported and when booted in UEFI mode:

```bash
sudo efibootmgr -v
```

List EFI bootloader directories when the EFI System Partition is mounted at `/boot/efi`:

```bash
ls /boot/efi/EFI/
```

### I. Inspect systemd services

Display the general system state:

```bash
systemctl status
```

List failed units:

```bash
systemctl --failed
```

Check NetworkManager, if installed:

```bash
systemctl status NetworkManager
```

### J. Inspect initramfs

Ubuntu/Debian:

```bash
lsinitramfs /boot/initrd.img-$(uname -r)
```

RHEL/Fedora:

```bash
lsinitrd /boot/initramfs-$(uname -r).img
```

The correct command and filename depend on the distribution.

---

## 18. Common boot problems and troubleshooting

Understanding boot failures is just as important as understanding a successful boot.

### 1. Power or POST failure

**Symptoms:** The machine does not start correctly, displays no output, or reports firmware diagnostic codes.

**Possible areas to investigate:**

- Power supply and power connections.
- RAM installation and compatibility.
- CPU and motherboard.
- Hardware diagnostic indicators.

Linux services are not the first place to investigate because the firmware stage has not completed successfully.

### 2. No bootable device

**Meaning:** Firmware cannot find or launch a valid boot entry or device.

**Investigate:**

- Whether the disk is detected in firmware setup.
- Boot order and UEFI boot entries.
- EFI System Partition availability.
- Boot mode consistency (UEFI versus legacy/CSM).
- Whether the bootloader files are present and valid.

### 3. GRUB rescue prompt

**Meaning:** GRUB cannot find required files, partitions, or configuration information needed to continue normal booting.

**Investigate:**

- Disk and partition layout.
- GRUB installation.
- Filesystem and partition references.
- Whether `/boot` or the EFI System Partition has moved or changed.

### 4. Kernel panic

**Meaning:** The kernel encounters a critical failure and cannot continue normal execution.

**Investigate:**

- Kernel messages visible on screen or in logs, if available.
- Recent kernel or driver changes.
- Hardware compatibility and memory problems.
- Whether the root filesystem can be accessed.
- Whether an older kernel can boot successfully.

### 5. initramfs emergency shell

**Meaning:** Early userspace cannot prepare or find the real root filesystem.

**Investigate:**

- Storage-device detection.
- Root filesystem UUIDs.
- Required storage drivers.
- LVM activation.
- RAID activation.
- Disk encryption and unlocking.
- Filesystem health.

Useful initial commands in an initramfs shell may include:

```bash
cat /proc/cmdline
lsblk -f
blkid
```

Command availability can be limited in an initramfs environment.

### 6. Emergency mode

**Meaning:** The installed operating system encountered a problem during startup that caused it to enter an emergency or recovery state.

**Investigate:**

- `/etc/fstab` entries.
- Failed mount units.
- Missing storage devices.
- Filesystem errors.
- Failed dependencies.

Useful commands, when available:

```bash
systemctl --failed
journalctl -xb
cat /etc/fstab
findmnt --verify
```

`findmnt --verify` checks the mount table configuration; it does not repair filesystems.

### 7. Login screen unavailable

**Meaning:** The system may have booted, but the display manager or graphical stack failed.

**Investigate:**

- GDM, SDDM, or the installed display manager.
- Graphics drivers.
- Display-server or compositor logs.
- Failed systemd units.

Useful commands may include:

```bash
systemctl --failed
systemctl status display-manager
journalctl -b -p err
```

### A practical troubleshooting sequence

When a machine fails to boot, first identify the last stage that completed successfully. Do not immediately reinstall Linux.

For a system that is accessible:

```bash
journalctl -b -p err
systemctl --failed
systemd-analyze critical-chain
findmnt /
cat /etc/fstab
```

For an initramfs emergency shell, begin by examining:

```bash
cat /proc/cmdline
lsblk -f
blkid
```

The correct recovery procedure depends on the failure, distribution, filesystem, boot mode, and storage configuration.

---

## 19. Essential terminology

| Term | Meaning |
|---|---|
| Firmware | Software embedded in hardware that initializes the platform and begins booting |
| BIOS | Basic Input/Output System; legacy firmware model |
| UEFI | Unified Extensible Firmware Interface; modern firmware interface |
| POST | Power-On Self-Test; firmware hardware checks and initialization |
| NVRAM | Non-volatile storage used by firmware for persistent configuration, including boot entries |
| ESP | EFI System Partition; partition containing UEFI boot applications |
| Secure Boot | Mechanism for validating boot component signatures before execution |
| Bootloader | Program that loads the operating-system kernel and transfers control to it |
| GRUB | GNU GRand Unified Bootloader; a widely used Linux bootloader |
| Kernel | Core of the Linux operating system |
| Driver | Software that enables the kernel to communicate with hardware or devices |
| initramfs | Initial RAM filesystem used to provide an early userspace environment |
| Root filesystem | The filesystem mounted at `/`, forming the base of the directory hierarchy |
| `switch_root` | Utility that transitions from the temporary initramfs root to the real root filesystem |
| `pivot_root` | Linux system call for changing a process's root filesystem |
| PID 1 | First userspace process, normally the init process |
| systemd | Init system and service manager used by many Linux distributions |
| Daemon | Background process that provides a service |
| Unit | Object managed by systemd |
| Target | systemd unit that groups other units into a system state or milestone |
| `getty` | Program that provides a terminal login interface |
| PAM | Pluggable Authentication Modules; configurable authentication framework |
| Display manager | Software that provides a graphical login screen |
| Desktop environment | Graphical workspace, such as GNOME or KDE Plasma |
| Wayland | Modern display-server protocol used by Linux graphical environments |
| X11 | The X Window System, an older graphical display-system protocol |
| Shell | Command interpreter used to interact with the operating system |
| VFS | Virtual Filesystem Switch; common kernel interface for filesystem implementations |

---

## 20. Knowledge-check questions

Try answering these questions before looking at the answer key.

### Questions

**1. Which component executes first after the CPU leaves its reset state?**

A. systemd  
B. Firmware (BIOS/UEFI)  
C. Linux shell  
D. GRUB configuration

**2. What is POST responsible for?**

A. Starting SSH  
B. Checking and initializing hardware  
C. Mounting `/home`  
D. Starting GNOME

**3. What is GRUB's primary responsibility?**

A. Managing user accounts  
B. Loading the kernel and initramfs  
C. Managing cron jobs  
D. Starting desktop applications

**4. Why is initramfs needed?**

A. To display the login screen  
B. To provide early userspace tools and drivers needed to access the real root filesystem  
C. To store user documents  
D. To replace the kernel

**5. What is the PID of systemd on a typical systemd-based Linux installation?**

A. 0  
B. 2  
C. 1  
D. 100

**6. Which command displays messages from the current boot?**

A. `journalctl -b`  
B. `lsblk -b`  
C. `systemctl -b`  
D. `uname -b`

**7. Which target normally represents a graphical multi-user system?**

A. `rescue.target`  
B. `poweroff.target`  
C. `graphical.target`  
D. `emergency.target`

### Answer key and explanations

| Question | Correct answer | Explanation |
|---|---|---|
| 1 | **B — Firmware (BIOS/UEFI)** | The CPU begins executing firmware instructions. Linux and systemd have not started yet. |
| 2 | **B — Checking and initializing hardware** | POST means Power-On Self-Test. It checks essential hardware during startup. |
| 3 | **B — Loading the kernel and initramfs** | GRUB loads the kernel, initramfs, and kernel parameters before transferring control to the kernel. |
| 4 | **B — Early userspace tools and drivers** | initramfs helps resolve early boot dependencies, such as loading storage drivers or unlocking encrypted disks. |
| 5 | **C — 1** | systemd normally runs as PID 1 on a systemd-based Linux installation. |
| 6 | **A — `journalctl -b`** | This command filters the system journal to the current boot. |
| 7 | **C — `graphical.target`** | This target is the usual destination for a system configured to provide a graphical login. |

---

## 21. The final mental model

For Linux administration and LFCS preparation, memorize the following sequence and the responsibility of each component.

### The Linux boot sequence in 10 steps

1. **Power ON** — The motherboard and CPU begin startup.
2. **BIOS/UEFI** — Firmware initializes hardware and performs POST.
3. **Boot-device selection** — Firmware identifies the boot device and boot entry.
4. **GRUB** — The bootloader starts and selects a Linux kernel entry.
5. **Kernel loading** — The kernel image and initramfs are loaded into memory.
6. **Kernel initialization** — The kernel initializes memory management, CPUs, drivers, and core subsystems.
7. **initramfs** — Early userspace prepares access to the actual root filesystem.
8. **Root transition** — The system transitions from the temporary initramfs environment to the installed root filesystem.
9. **systemd (PID 1)** — The init system starts targets and required services.
10. **Login and user session** — The user authenticates and receives a shell or desktop environment.

### The most important distinction

- **BIOS/UEFI** starts the computer and launches the bootloader.
- **GRUB** loads the Linux kernel and initramfs.
- **The kernel** initializes the core operating-system functionality.
- **initramfs** prepares access to the actual root filesystem.
- **systemd** starts and manages userspace services on systemd-based distributions.
- **The login manager or terminal login** provides a way to authenticate.
- **The user session** provides the working environment.

Once you understand the responsibilities of these components and how they interact, Linux boot troubleshooting becomes much easier.

---

## Quick revision: key commands in one place

```bash
# Kernel and boot parameters
uname -r
uname -a
cat /proc/cmdline

# Kernel and boot logs
dmesg -T
journalctl -b
journalctl -b -p err
journalctl -b -1

# Boot performance and dependency analysis
systemd-analyze time
systemd-analyze blame
systemd-analyze critical-chain
systemd-analyze plot > boot.svg

# systemd targets and services
systemctl get-default
systemctl list-units --type=target
systemctl list-units --type=service
systemctl list-dependencies graphical.target
systemctl --failed
systemctl status

# Storage and filesystems
lsblk
lsblk -f
sudo blkid
findmnt /
cat /etc/fstab

# UEFI boot entries (UEFI systems)
sudo efibootmgr -v

# initramfs inspection (use the command appropriate to your distribution)
lsinitramfs /boot/initrd.img-$(uname -r)       # Ubuntu/Debian
lsinitrd /boot/initramfs-$(uname -r).img       # RHEL/Fedora
```

> **Practical reminder:** Linux boot details vary by distribution, firmware mode, bootloader, storage layout, and init system. Always verify the actual service names, file paths, and recovery tools on the machine you are administering.
