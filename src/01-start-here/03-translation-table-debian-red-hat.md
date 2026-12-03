# Translation table: Debian ↔ Red Hat

Most of Linux is identical across families — `systemctl`, `ip`, `ssh`, `lvm`, `find`, every text tool, every permission command. The divergence is concentrated in five places: **package management, network configuration, the firewall, the mandatory access control system, and a handful of package and path names**. Learn these tables and a RHEL administrator can work on Ubuntu the same afternoon.

## Package management

This is the largest divergence and the one exams test hardest.

| Job | Debian / Ubuntu | RHEL / Rocky / Fedora |
| --- | --- | --- |
| Refresh repository metadata | `apt update` | automatic; force with `dnf clean expire-cache` |
| Install a package | `apt install <pkg>` | `dnf install <pkg>` |
| Remove, keep config files | `apt remove <pkg>` | `dnf remove <pkg>` |
| Remove including config | `apt purge <pkg>` | no equivalent — `dnf remove`, then delete `.rpmsave` files by hand |
| Upgrade everything | `apt upgrade`, or `apt full-upgrade` to allow removals | `dnf upgrade` |
| Search | `apt search <term>` | `dnf search <term>` |
| Show package details | `apt show <pkg>` | `dnf info <pkg>` |
| List installed | `dpkg -l`, `apt list --installed` | `rpm -qa` |
| Which package owns this file | `dpkg -S /path/file` | `rpm -qf /path/file` |
| List files a package installed | `dpkg -L <pkg>` | `rpm -ql <pkg>` |
| List config files only | `dpkg -L <pkg>` then filter | `rpm -qc <pkg>` |
| Install a local package file | `apt install ./file.deb` | `dnf install ./file.rpm` |
| Verify a package against the database | `debsums <pkg>` | `rpm -V <pkg>` |
| Download without installing | `apt download <pkg>` | `dnf download <pkg>` |
| Clear the download cache | `apt clean` | `dnf clean all` |
| Remove orphaned dependencies | `apt autoremove` | `dnf autoremove` |
| Transaction history | `/var/log/apt/history.log` | `dnf history` |
| Roll back a transaction | not supported natively | `dnf history undo <id>` |
| Freeze a version | `apt-mark hold <pkg>` | `dnf versionlock add <pkg>` (plugin) |
| Add a repository | `add-apt-repository`, or a file in `/etc/apt/sources.list.d/` | `dnf config-manager`, or a file in `/etc/yum.repos.d/` |
| Install build dependencies | `apt build-dep <pkg>` | `dnf builddep <spec>` |
| What requires this package | `apt-cache rdepends <pkg>` | `dnf repoquery --whatrequires <pkg>` |
| Provide a command → package | `apt-file search <path>` | `dnf provides <path>` |

The Red Hat family is midway between two generations of `dnf`, and the syntax differs. Fedora ships **dnf5**, where several subcommands changed shape — `dnf config-manager addrepo --from-repofile=URL` rather than `dnf config-manager --add-repo URL`. RHEL 10, Rocky 10 and AlmaLinux 10 still ship **dnf4** and keep the flag form. Check which you have with `ls -l /usr/bin/dnf`. The Software chapter covers both.

## Network configuration

| Job | Debian / Ubuntu | RHEL |
| --- | --- | --- |
| Configuration layer | netplan on Ubuntu, `ifupdown` on Debian, NetworkManager on desktop | NetworkManager, always |
| Where the config lives | `/etc/netplan/*.yaml`, or `/etc/network/interfaces` | `/etc/NetworkManager/system-connections/*.nmconnection` |
| Apply changes | `netplan apply`, or `ifup`/`ifdown` | `nmcli connection up <name>`, or `nmcli device reapply <dev>` |
| Preferred CLI | `ip` to inspect, netplan to configure | `nmcli` for both |
| Resolver | `systemd-resolved`; real file at `/run/systemd/resolve/resolv.conf` | NetworkManager writes `/etc/resolv.conf` directly |
| Check resolver state | `resolvectl status` | `cat /etc/resolv.conf`, `nmcli dev show <dev>` |

The trap: on Ubuntu, editing `/etc/resolv.conf` directly has no lasting effect because it is a symlink into `systemd-resolved`. On RHEL, editing it works until NetworkManager next rewrites it — set `dns=none` in `NetworkManager.conf` to make it stick.

## Firewall

| Job | Debian / Ubuntu | RHEL |
| --- | --- | --- |
| Default tool | `ufw` on Ubuntu; raw `nftables` on Debian | `firewalld` |
| Allow a port | `ufw allow 80/tcp` | `firewall-cmd --add-port=80/tcp --permanent` |
| Allow a named service | `ufw allow http` | `firewall-cmd --add-service=http --permanent` |
| Make it survive reboot | automatic | `--permanent` **and** `firewall-cmd --reload` |
| Show the active rules | `ufw status verbose` | `firewall-cmd --list-all` |
| Turn it on at boot | `ufw enable` | `systemctl enable --now firewalld` |

Both sit on top of `nftables` in current releases, so `nft list ruleset` shows the real kernel rules on either family — the one command that always tells the truth.

## Mandatory access control

| Job | Debian / Ubuntu (AppArmor) | RHEL (SELinux) |
| --- | --- | --- |
| Current state | `aa-status` | `sestatus`, `getenforce` |
| Set permissive temporarily | `aa-complain /path/to/binary` | `setenforce 0` |
| Set enforcing | `aa-enforce /path/to/binary` | `setenforce 1` |
| Persist the mode | `/etc/default/grub` parameter, or per-profile | `/etc/selinux/config` |
| Profiles / policy location | `/etc/apparmor.d/` | `/etc/selinux/targeted/` |
| Why was this denied | `journalctl -k`, `/var/log/syslog` | `ausearch -m AVC -ts recent`, `sealert` |
| Label a file correctly | not applicable — path-based | `restorecon -Rv /path`, `semanage fcontext` |

The conceptual difference matters more than the commands: **AppArmor is path-based**, so moving a file changes which rules apply. **SELinux is label-based**, so a file carries its context with it — which is why a file copied into `/var/www/html` from a home directory serves fine, but one *moved* there keeps the wrong label and returns 403.

## Package and path names for the same software

| Software | Debian / Ubuntu | RHEL |
| --- | --- | --- |
| Apache package / service / config | `apache2` / `apache2` / `/etc/apache2/` | `httpd` / `httpd` / `/etc/httpd/` |
| Cron implementation | `cron` | `cronie` |
| MariaDB service | `mariadb` | `mariadb` |
| SSH server package | `openssh-server` | `openssh-server` |
| General system log | `/var/log/syslog` | `/var/log/messages` |
| Authentication log | `/var/log/auth.log` | `/var/log/secure` |
| Administrator group in sudoers | `sudo` | `wheel` |
| Default root filesystem type | `ext4` | `xfs` |
| Network tools metapackage | `net-tools`, `dnsutils` | `net-tools`, `bind-utils` |
| Development toolchain | `build-essential` | `@"Development Tools"` group |

## The five traps this table exists to prevent

1. **`wheel` versus `sudo`.** Adding a user to `wheel` on Ubuntu grants nothing; adding them to `sudo` on RHEL grants nothing. Check which group `/etc/sudoers` actually references before you add anyone to anything.
2. **XFS cannot shrink.** `resize2fs` grows and shrinks ext4; `xfs_growfs` only grows. Plan RHEL logical volume sizes accordingly, because the only way back is backup, recreate, restore.
3. **`apt remove` is not `apt purge`.** Reinstalling a package after `remove` restores the old configuration file, which is occasionally a nasty surprise during an exam task that expects defaults.
4. **`--permanent` without `--reload`.** The firewall rule exists in the saved configuration and not in the kernel. The task is marked wrong even though the config file is right.
5. **`dnf` has history, `apt` does not.** On RHEL you can undo. On Debian you cannot, so read the proposed changes before answering `Y`.
