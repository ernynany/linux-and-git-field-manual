# LFCS objective map

The current LFCS blueprint, objective by objective, with the sections of this book that cover each one. The chapters stay in teaching order, so a concept is always explained before it is used; use this page when you want to study by exam domain instead.

Confirm the domains and weights on the [official LFCS page](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/) when you book: the Linux Foundation revises them periodically.

## Essential Commands — 20%

| Objective | Where to read |
| --- | --- |
| Basic Git operations | [Version control with git](../02-essential-commands/19-version-control-with-git.md) <small>(Essential commands)</small> |
| Create, configure and troubleshoot services | [Managing services with systemctl](../06-boot-and-systemd/06-managing-services-with-systemctl.md) <small>(Boot & systemd)</small><br>[Writing unit files](../06-boot-and-systemd/07-writing-unit-files.md) <small>(Boot & systemd)</small><br>[Troubleshooting and self-test](../06-boot-and-systemd/13-troubleshooting-and-self-test.md) <small>(Boot & systemd)</small> |
| Monitor and troubleshoot system performance and services | [Performance methodology](../12-performance/01-performance-methodology.md) <small>(Performance)</small><br>[CPU](../12-performance/02-cpu.md) <small>(Performance)</small><br>[Memory](../12-performance/03-memory.md) <small>(Performance)</small><br>[journald](../06-boot-and-systemd/10-journald.md) <small>(Boot & systemd)</small> |
| Determine application and service specific constraints | [Resource limits](../05-users-and-groups/08-resource-limits.md) <small>(Users & groups)</small><br>[Resource control with cgroups](../12-performance/06-resource-control-with-cgroups.md) <small>(Performance)</small> |
| Troubleshoot disk space issues | [Storage troubleshooting and chapter self-test](../08-storage/15-storage-troubleshooting-and-chapter-self-test.md) <small>(Storage)</small><br>[Disk quotas](../08-storage/12-disk-quotas.md) <small>(Storage)</small><br>[Finding files](../02-essential-commands/10-finding-files.md) <small>(Essential commands)</small> |
| Work with SSL certificates | [Web services, reverse proxies and TLS](../09-networking/19-web-services-reverse-proxies-and-tls.md) <small>(Networking)</small> |

## Operations Deployment — 25%

| Objective | Where to read |
| --- | --- |
| Configure kernel parameters, persistent and non-persistent | [initramfs and kernel parameters](../06-boot-and-systemd/04-initramfs-and-kernel-parameters.md) <small>(Boot & systemd)</small><br>[tuned and kernel tuning](../12-performance/07-tuned-and-kernel-tuning.md) <small>(Performance)</small> |
| Diagnose, identify, manage and troubleshoot processes and services | [Processes](../02-essential-commands/15-processes.md) <small>(Essential commands)</small><br>[Job control and priority](../02-essential-commands/16-job-control-and-priority.md) <small>(Essential commands)</small><br>[Managing services with systemctl](../06-boot-and-systemd/06-managing-services-with-systemctl.md) <small>(Boot & systemd)</small> |
| Manage or schedule jobs for executing commands | [cron, crontab, anacron and at](../04-automation/09-cron-crontab-anacron-and-at.md) <small>(Automation)</small><br>[systemd timers](../04-automation/10-systemd-timers.md) <small>(Automation)</small> |
| Search for, install, validate and maintain software packages or repositories | [dnf and rpm](../07-software/02-dnf-and-rpm.md) <small>(Software)</small><br>[apt and dpkg](../07-software/03-apt-and-dpkg.md) <small>(Software)</small><br>[Repositories](../07-software/04-repositories.md) <small>(Software)</small><br>[Module and application streams](../07-software/05-module-and-application-streams.md) <small>(Software)</small> |
| Recover from hardware, operating system or filesystem failures | [Rescue, emergency and recovery](../06-boot-and-systemd/12-rescue-emergency-and-recovery.md) <small>(Boot & systemd)</small><br>[System recovery](../12-performance/09-system-recovery.md) <small>(Performance)</small><br>[Backups](../12-performance/08-backups.md) <small>(Performance)</small><br>[Storage troubleshooting and chapter self-test](../08-storage/15-storage-troubleshooting-and-chapter-self-test.md) <small>(Storage)</small> |
| Manage virtual machines (libvirt) | [KVM and libvirt](../11-containers-and-vms/09-kvm-and-libvirt.md) <small>(Containers & VMs)</small><br>[Creating and managing virtual machines](../11-containers-and-vms/10-creating-and-managing-virtual-machines.md) <small>(Containers & VMs)</small><br>[Virtual storage and networks](../11-containers-and-vms/11-virtual-storage-and-networks.md) <small>(Containers & VMs)</small> |
| Configure container engines, create and manage containers | [Container concepts](../11-containers-and-vms/01-container-concepts.md) <small>(Containers & VMs)</small><br>[Podman basics](../11-containers-and-vms/02-podman-basics.md) <small>(Containers & VMs)</small><br>[Images and building](../11-containers-and-vms/03-images-and-building.md) <small>(Containers & VMs)</small><br>[Container storage](../11-containers-and-vms/04-container-storage.md) <small>(Containers & VMs)</small><br>[Container networking](../11-containers-and-vms/05-container-networking.md) <small>(Containers & VMs)</small><br>[Rootless containers and security](../11-containers-and-vms/06-rootless-containers-and-security.md) <small>(Containers & VMs)</small><br>[Pods, Quadlet and systemd](../11-containers-and-vms/07-pods-quadlet-and-systemd.md) <small>(Containers & VMs)</small><br>[Docker and compose](../11-containers-and-vms/08-docker-and-compose.md) <small>(Containers & VMs)</small> |
| Create and enforce MAC using SELinux | [SELinux concepts](../10-security/02-selinux-concepts.md) <small>(Security)</small><br>[SELinux file contexts](../10-security/03-selinux-file-contexts.md) <small>(Security)</small><br>[SELinux booleans and ports](../10-security/04-selinux-booleans-and-ports.md) <small>(Security)</small><br>[SELinux troubleshooting](../10-security/05-selinux-troubleshooting.md) <small>(Security)</small> |

## Users and Groups — 10%

| Objective | Where to read |
| --- | --- |
| Create and manage local user and group accounts | [User accounts](../05-users-and-groups/02-user-accounts.md) <small>(Users & groups)</small><br>[Groups](../05-users-and-groups/03-groups.md) <small>(Users & groups)</small><br>[Passwords, ageing, locking and expiry](../05-users-and-groups/04-passwords-ageing-locking-and-expiry.md) <small>(Users & groups)</small> |
| Manage personal and system-wide environment profiles | [The login environment](../05-users-and-groups/06-the-login-environment.md) <small>(Users & groups)</small> |
| Configure user resource limits | [Resource limits](../05-users-and-groups/08-resource-limits.md) <small>(Users & groups)</small> |
| Configure and manage ACLs | [ACLs and file attributes](../02-essential-commands/09-acls-and-file-attributes.md) <small>(Essential commands)</small><br>[Shared directories and collaboration](../05-users-and-groups/09-shared-directories-and-collaboration.md) <small>(Users & groups)</small> |
| Configure the system to use LDAP user and group accounts | [Centralised identity](../05-users-and-groups/10-centralised-identity.md) <small>(Users & groups)</small><br>[PAM](../05-users-and-groups/07-pam.md) <small>(Users & groups)</small> |

## Networking — 25%

| Objective | Where to read |
| --- | --- |
| Configure IPv4 and IPv6 networking and hostname resolution | [IPv4 addressing and subnetting](../09-networking/02-ipv4-addressing-and-subnetting.md) <small>(Networking)</small><br>[IPv6 essentials](../09-networking/03-ipv6-essentials.md) <small>(Networking)</small><br>[Interface names and the `ip` command](../09-networking/04-interface-names-and-the-ip-command.md) <small>(Networking)</small><br>[NetworkManager and `nmcli` (Red Hat family)](../09-networking/05-networkmanager-and-nmcli-red-hat-family.md) <small>(Networking)</small><br>[netplan (Ubuntu) and systemd-networkd (Debian)](../09-networking/06-netplan-ubuntu-and-systemd-networkd-debian.md) <small>(Networking)</small><br>[Hostnames and name resolution](../09-networking/07-hostnames-and-name-resolution.md) <small>(Networking)</small><br>[DNS concepts and lookup tools](../09-networking/08-dns-concepts-and-lookup-tools.md) <small>(Networking)</small> |
| Set and synchronize system time using time servers | [Time synchronisation](../09-networking/17-time-synchronisation.md) <small>(Networking)</small> |
| Monitor and troubleshoot networking | [Connectivity troubleshooting](../09-networking/12-connectivity-troubleshooting.md) <small>(Networking)</small><br>[Ports, sockets and listening services](../09-networking/11-ports-sockets-and-listening-services.md) <small>(Networking)</small><br>[Network performance](../12-performance/05-network-performance.md) <small>(Performance)</small> |
| Configure the OpenSSH server and client | [OpenSSH](../09-networking/16-openssh.md) <small>(Networking)</small> |
| Configure packet filtering, port redirection and NAT | [firewalld (Red Hat family)](../09-networking/13-firewalld-red-hat-family.md) <small>(Networking)</small><br>[nftables and iptables](../09-networking/14-nftables-and-iptables.md) <small>(Networking)</small><br>[ufw (Ubuntu)](../09-networking/15-ufw-ubuntu.md) <small>(Networking)</small><br>[IP forwarding, NAT and masquerading](../09-networking/10-ip-forwarding-nat-and-masquerading.md) <small>(Networking)</small> |
| Configure static routing | [Routing](../09-networking/09-routing.md) <small>(Networking)</small> |
| Configure bridge and bonding devices | [Bonds, bridges and VLANs](../09-networking/18-bonds-bridges-and-vlans.md) <small>(Networking)</small> |
| Implement reverse proxies and load balancers | [Web services, reverse proxies and TLS](../09-networking/19-web-services-reverse-proxies-and-tls.md) <small>(Networking)</small><br>**Gap:** reverse proxies are covered; load balancing is only touched on. |

## Storage — 20%

| Objective | Where to read |
| --- | --- |
| Configure and manage LVM storage | [LVM](../08-storage/06-lvm.md) <small>(Storage)</small><br>[LVM: snapshots, thin provisioning and RAID](../08-storage/07-lvm-snapshots-thin-provisioning-and-raid.md) <small>(Storage)</small> |
| Manage and configure the virtual file system | [The storage stack](../08-storage/01-the-storage-stack.md) <small>(Storage)</small><br>[Filesystems](../08-storage/04-filesystems.md) <small>(Storage)</small><br>[Mounting and `/etc/fstab`](../08-storage/05-mounting-and-etc-fstab.md) <small>(Storage)</small><br>[The filesystem hierarchy](../02-essential-commands/01-the-filesystem-hierarchy.md) <small>(Essential commands)</small> |
| Create, manage and troubleshoot filesystems | [Partitioning](../08-storage/03-partitioning.md) <small>(Storage)</small><br>[Filesystems](../08-storage/04-filesystems.md) <small>(Storage)</small><br>[Software RAID with mdadm](../08-storage/10-software-raid-with-mdadm.md) <small>(Storage)</small><br>[LUKS encryption](../08-storage/11-luks-encryption.md) <small>(Storage)</small><br>[Stratis and VDO](../08-storage/08-stratis-and-vdo.md) <small>(Storage)</small><br>[Storage troubleshooting and chapter self-test](../08-storage/15-storage-troubleshooting-and-chapter-self-test.md) <small>(Storage)</small> |
| Use remote filesystems and network block devices | [NFS](../08-storage/13-nfs.md) <small>(Storage)</small><br>[SMB/CIFS, SSHFS and autofs](../08-storage/14-smb-cifs-sshfs-and-autofs.md) <small>(Storage)</small><br>**Gap:** network block devices (iSCSI, NBD) are not covered yet. |
| Configure and manage swap space | [Swap](../08-storage/09-swap.md) <small>(Storage)</small> |
| Configure filesystem automounters | [SMB/CIFS, SSHFS and autofs](../08-storage/14-smb-cifs-sshfs-and-autofs.md) <small>(Storage)</small><br>[Mounting and `/etc/fstab`](../08-storage/05-mounting-and-etc-fstab.md) <small>(Storage)</small> |
| Monitor storage performance | [Disk I/O](../12-performance/04-disk-i-o.md) <small>(Performance)</small> |
