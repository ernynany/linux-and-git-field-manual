# How to use this manual

Every chapter has the same three-part shape: the concepts and vocabulary first, then the commands that act on them, then the traps that cost marks in the exam and cause outages at work. Chapters can be read in any order, but inside a chapter the concepts section defines the terms the command sections assume.

## How every command block is written

Commands sit in fenced blocks. When the two distribution families differ, a comment names the family:

```bash
# Debian / Ubuntu
sudo apt install -y nginx

# RHEL / Rocky / Alma / Fedora
sudo dnf install -y nginx
```

No family comment means the command is identical on both. Three further conventions hold throughout:

- `<angle brackets>` mark a value you substitute — `<device>`, `<username>`, `<unit>`. Never type the brackets themselves.
- `sudo` is written explicitly wherever root is required, so any block can be pasted as an unprivileged user.
- Destructive operations are always preceded by their **read-only twin**: the command that shows what the action would do. Run the twin, read its output, then run the action. This single habit prevents most exam disasters and most production ones.

## Which systems this covers

The reference targets the two families that every certification and almost every employer uses:

- **Red Hat family** — RHEL 9 and RHEL 10, plus the rebuilds Rocky Linux and AlmaLinux, and the upstreams CentOS Stream and Fedora. `dnf`, `systemd`, `firewalld`, SELinux, NetworkManager.
- **Debian family** — Debian 12 and 13, Ubuntu 22.04 and 24.04 LTS. `apt`, `systemd`, `ufw` or `nftables`, AppArmor, netplan.

The LFCS exam lets you choose your distribution at the start of the session, so pick the family you practised on. The RHCSA (EX200) and RHCE (EX294) are RHEL only, and the exam environment gives you no internet — only the installed man pages and `/usr/share/doc`.

## What each chapter holds

| Chapter | What it covers | Weighted heaviest in |
| --- | --- | --- |
| Start here | Family differences, command translation table, exam objective maps, lab build | — |
| Essential commands | Filesystem layout, the shell, files, links, permissions, ACLs, `find`, archives, editors, processes, inventory, `git` | LFCS Essential Commands (20%), RHCSA |
| Text processing | Regular expressions, `grep`, `sed`, `awk`, the field-and-line toolkit, log mining | LFCS, RHCSA |
| Automation | Bash expansion, variables, tests, loops, functions, robust scripts; Ansible end to end | RHCE (EX294) is almost entirely this |
| Users & groups | Accounts, the four account files, password ageing, `sudo`, PAM, limits, shared directories, SSSD | LFCS Users and Groups (10%), RHCSA |
| Boot & systemd | Boot chain, UEFI, GRUB2, initramfs, units, targets, timers, `cron`, `journald`, rescue mode | LFCS Operations Deployment (25%), RHCSA |
| Software | `dnf`/`rpm`, `apt`/`dpkg`, repositories, module streams, pinning, source builds, packaging, kernel | LFCS Operations Deployment (25%), RHCSA |
| Storage | Partitions, filesystems, `fstab`, LVM, Stratis, VDO, swap, `mdadm`, LUKS, quotas, NFS, SMB, autofs | LFCS Storage (20%), RHCSA |
| Networking | Addressing and subnetting, `ip`, NetworkManager, netplan, DNS, routing, NAT, firewalls, OpenSSH, time sync, bonds, proxies, TLS | LFCS Networking (25%), RHCSA, RHCE |
| Security | SELinux concepts and repair, AppArmor, `auditd`, hardening baseline, GPG, file integrity | RHCSA (SELinux is a guaranteed task) |
| Containers & VMs | Container concepts, Podman, Docker, image builds, registries, Quadlet, KVM/libvirt | LFCS, RHCSA (rootless Podman) |
| Performance | Methodology, CPU, memory, disk I/O, network analysis, `tuned`, `sysctl`, cgroups, recovery, backups | RHCE and day-to-day operations |
| Exam drills | 20 LFCS tasks solved end to end, RHCSA and RHCE drill sets, exam tactics, command index by job | All three exams |

## Where to start

- **New to Linux.** Read Essential commands, then Text processing, then Users & groups, then Boot & systemd. Those four cover roughly 60% of everything that follows.
- **LFCS in four weeks.** One chapter per two days in the order they appear, then the Exam drills chapter twice — once reading, once with your hands on a terminal and the manual closed.
- **RHCSA.** Everything except Automation and the Ansible half; add Security in full, because SELinux appears on every sitting and a wrong context silently fails the task that depends on it.
- **RHCE.** The Automation chapter is the exam. Read it alongside Performance and the service-configuration parts of Networking.
- **A problem at work right now.** Go straight to the chapter, then to its troubleshooting section — every chapter ends with one.

The single most common cause of a failed practical exam is not missing knowledge but unverified work: a service configured but not enabled, a mount that works now but is absent from `/etc/fstab`, a firewall rule not made permanent. Each chapter marks these as **persistence checks**. Treat them as part of the task, not as polish.
