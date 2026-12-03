# The master command index

Every command in this manual, grouped by the job it does. **Where a command differs by distribution, the Debian/Ubuntu form is given beside the RHEL-family one**, separated by a `|`. Where only one form appears, it works on both.

This index is for looking something up when you half-remember it. The chapters are where the explanation lives.

## Getting help

| Job | Command |
| --- | --- |
| Manual page | `man <cmd>`; `man 5 <file>` (1 commands, 5 file formats, 8 admin) |
| Search the manuals | `man -k <word>`, `apropos <word>`; rebuild with `mandb` |
| One-line description | `whatis <cmd>` |
| Built-in help | `<cmd> --help`; `help <builtin>` for shell built-ins |
| Where a command lives | `which`, `type -a`, `command -v` |
| Which package owns a file | `rpm -qf /path` │ `dpkg -S /path` |
| What a package installed | `rpm -ql <pkg>` │ `dpkg -L <pkg>` |
| A package's docs | `rpm -qd <pkg>`; `ls /usr/share/doc/<pkg>/` |

## Files and directories

| Job | Command |
| --- | --- |
| List | `ls -l`; `-a` hidden, `-h` human, `-t` by time, `-S` by size, `-i` inode, `-Z` SELinux, `-d` the directory itself |
| Copy | `cp -a` archive; `-r`, `-p`, `-u` only newer, `--parents` keep the tree |
| Move, rename | `mv`; `-i` prompt, `-n` never overwrite |
| Delete | `rm -rf`; `rmdir` (empty only) |
| Create | `touch`; `mkdir -p`; `install -D -m 0644 src dst` |
| Links | `ln target name` (hard); `ln -s target name` (symbolic); `readlink -f` |
| Disk usage | `du -sh *`; `du -ah --max-depth=1`; `df -hT`; `df -i` (inodes) |
| Find | `find /path -name '*.conf' -type f -size +10M -mtime -7 -user anna` |
| Find and act | `find ... -exec cmd {} +`; `-delete`; `-printf '%s %p\n'` |
| Locate by database | `locate <name>`; refresh with `updatedb` |
| File type | `file <path>`; `stat <path>`; `stat -c '%a %U %G %n' <path>` |
| Compare | `diff -u a b`; `diff -r dirA dirB`; `cmp a b`; `sdiff a b` |
| Checksum | `sha256sum`, `md5sum`, `sha256sum -c sums.txt` |

## Reading and processing text

| Job | Command |
| --- | --- |
| Show | `cat`, `less`, `head -n 20`, `tail -n 20`, `tail -f`, `tac`, `nl` |
| Search | `grep -i -n -r -v -E -w -c -l -A3 -B3 -o 'pat' <file>` |
| Fields | `cut -d: -f1,3`; `awk -F: '{print $1, $3}'`; `awk -F: '$3>=1000'` |
| Replace | `sed 's/old/new/g'`; `sed -i.bak`; `sed -n '5,10p'`; `sed '/pat/d'` |
| Translate, squeeze | `tr 'a-z' 'A-Z'`; `tr -d '\r'`; `tr -s ' '` |
| Sort | `sort`; `-n` numeric, `-r` reverse, `-u` unique, `-k2` by field, `-t:` separator |
| Count duplicates | `sort \| uniq -c \| sort -rn` (sort **before** uniq) |
| Count | `wc -l`, `wc -w`, `wc -c` |
| Join, paste | `join a b`; `paste a b`; `column -t` |
| Build arguments | `xargs -r -n1`; `xargs -0` with `find -print0` |
| JSON | `jq '.key'`, `jq -r '.[] \| .name'` |

## Redirection and pipelines

| Job | Syntax |
| --- | --- |
| stdout to a file | `cmd > file` (truncate), `cmd >> file` (append) |
| stderr to a file | `cmd 2> file`; both: `cmd &> file` or `cmd > file 2>&1` |
| Discard | `cmd > /dev/null 2>&1` |
| Pipe | `cmd1 \| cmd2`; stderr too: `cmd1 \|& cmd2` |
| See and save | `cmd \| tee file`; `cmd \| tee -a file`; `cmd \| sudo tee /etc/x` |
| Here-document | `cmd <<'EOF' ... EOF` (quoted EOF stops variable expansion) |
| Here-string | `cmd <<< "text"` |
| Command substitution | `$(cmd)`; arithmetic: `$(( 2 + 2 ))` |
| Process substitution | `diff <(cmd1) <(cmd2)` |
| Chaining | `a && b` (if a succeeded), `a \|\| b` (if a failed), `a ; b` (always) |

## Permissions and ownership

| Job | Command |
| --- | --- |
| Change mode | `chmod 644 f`; `chmod u+rw,g-w,o= f`; `chmod -R`; `chmod a+X dir` |
| Change owner | `chown user:group f`; `chown -R`; `chgrp group f` |
| Default mask | `umask`; `umask 022`; set in `/etc/profile` or `~/.bashrc` |
| Setuid, setgid, sticky | `chmod u+s`, `chmod g+s` (2xxx), `chmod +t` (1xxx); combined `chmod 3775` |
| ACLs | `getfacl f`; `setfacl -m u:dave:rw f`; `setfacl -m d:u:dave:rw dir` (default) |
| Remove ACLs | `setfacl -x u:dave f`; `setfacl -b f` |
| Immutable | `chattr +i f`; `chattr -i f`; `lsattr f` |
| Trace a path's permissions | `namei -l /full/path` |

## Archives and transfer

| Job | Command |
| --- | --- |
| Create | `tar -czf a.tar.gz dir` (gzip), `-cjf` bzip2, `-cJf` xz |
| Preserve everything | `tar --selinux --acls --xattrs --numeric-owner -czpf a.tar.gz dir` |
| List, extract | `tar -tzf a.tar.gz`; `tar -xzf a.tar.gz -C /dest` |
| Compress a file | `gzip f`, `gunzip f.gz`, `bzip2`, `xz`, `zstd` |
| Zip | `zip -r a.zip dir`; `unzip a.zip -d /dest` |
| Copy a tree | `rsync -aAXH --numeric-ids --delete src/ dst/`; add `-n` to rehearse |
| Over the network | `rsync -avz -e ssh src/ user@host:/dst/`; `scp -r`; `sftp` |
| Raw copy | `dd if=/dev/sda of=disk.img bs=4M status=progress conv=fsync` |

## Processes and jobs

| Job | Command |
| --- | --- |
| Snapshot | `ps aux`; `ps -ef`; `ps -eo pid,ppid,user,ni,pcpu,pmem,comm --sort=-pcpu` |
| Tree | `ps -ejH`; `pstree -p` |
| Live | `top`; `top -H -p <pid>`; `htop` |
| Find by name | `pgrep -a <name>`; `pidof <name>` |
| Signal | `kill -TERM <pid>`; `kill -9` (last resort); `pkill -f <pattern>`; `killall` |
| List signals | `kill -l` |
| Priority | `nice -n 10 cmd`; `renice -n 15 -p <pid>` (only root lowers it) |
| Open files and sockets | `lsof -p <pid>`; `lsof -i :80`; `fuser -v /mnt` |
| Background and foreground | `cmd &`; `jobs`; `fg %1`; `bg %1`; `Ctrl-Z` |
| Survive logout | `nohup cmd &`; `setsid cmd`; `systemd-run --user --scope cmd`; `tmux`, `screen` |
| Limits | `ulimit -a`; `/etc/security/limits.d/*.conf`; `prlimit --pid <pid>` |

## Users and groups

| Job | Command |
| --- | --- |
| Who am I | `id`, `whoami`, `groups`, `who`, `w`, `last`, `lastlog` |
| Create user | `useradd -m -s /bin/bash -G grp1,grp2 -c 'Name' user` |
| System account | `useradd -r -s /usr/sbin/nologin -M -g grp user` |
| Modify | `usermod -aG grp user` (**always `-a`**); `usermod -L/-U`; `usermod -e YYYY-MM-DD` |
| Delete | `userdel -r user` (`-r` removes the home directory) |
| Password | `passwd user`; `echo 'u:p' \| chpasswd`; `passwd --stdin u` (RHEL only) |
| Lock, unlock | `passwd -l u` / `-u u`; `passwd -S u` to see the status |
| Ageing | `chage -l u`; `chage -M 60 -m 1 -W 7 -I 14 -E 2027-12-31 u`; `chage -d 0 u` |
| Groups | `groupadd`, `groupmod -n new old`, `groupdel`, `gpasswd -a user grp`, `newgrp` |
| Databases | `getent passwd`, `getent group`, `getent shadow`; files `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/gshadow` |
| Defaults | `/etc/default/useradd`, `/etc/login.defs`, `/etc/skel/` |
| Switch user | `su - user`; `sudo -i`; `sudo -u user cmd`; `sudo -l -U user` |
| sudo rules | `visudo`; `visudo -f /etc/sudoers.d/name`; `visudo -c`; mode **0440**, no dots in the filename |

## Shell and scripting

| Job | Syntax |
| --- | --- |
| Shebang | `#!/bin/bash` |
| Safety preamble | `set -euo pipefail` |
| Arguments | `$1`, `$@`, `$#`, `$0`; `shift`; `"${1:?usage}"` |
| Exit status | `$?`; `exit 2` |
| Test | `[ -f f ]`, `[ -d d ]`, `[ -r f ]`, `[ -z "$v" ]`, `[ "$a" = "$b" ]`, `[ "$n" -gt 3 ]` |
| Conditional | `if ...; then ... elif ...; else ...; fi` |
| Case | `case "$1" in a) ... ;; *) ... ;; esac` |
| Loops | `for i in ...; do ... done`; `while read -r l; do ... done < file`; `until` |
| Arithmetic | `$(( ))`; `for ((i=0;i<5;i++))` |
| Functions | `name() { ...; }`; `local var` |
| Defaults and checks | `${v:-default}`, `${v:=default}`, `${v:?error}`, `${#v}`, `${v##*/}` |
| Arrays | `arr=(a b c)`; `${arr[@]}`; `${#arr[@]}` |
| Debug | `bash -n script` (syntax), `bash -x script` (trace), `set -x` |
| Lint | `shellcheck script.sh` |
| Environment | `export VAR=v`; `env`; `printenv`; `unset VAR`; `source file` or `. file` |
| Startup files | login: `/etc/profile`, `~/.bash_profile`; interactive: `/etc/bashrc` │ `/etc/bash.bashrc`, `~/.bashrc` |
| History | `history`; `!!`; `!$`; `Ctrl-R`; `HISTSIZE`, `HISTCONTROL` |

## Scheduling

| Job | Command |
| --- | --- |
| Edit a personal crontab | `crontab -e`; list `crontab -l`; remove `crontab -r`; another user `-u name` |
| System crontab entry | a file in `/etc/cron.d/` — **has a user field**: `45 23 * * 1-5 anna /path` |
| Drop-in scripts | `/etc/cron.{hourly,daily,weekly,monthly}/` |
| Fields | `minute hour day-of-month month day-of-week`; `*/5` every five; `1,4` at 1 and 4 |
| Access control | `/etc/cron.allow`, `/etc/cron.deny`; `/etc/at.allow`, `/etc/at.deny` |
| Service | `systemctl enable --now crond` │ `cron` |
| One-off | `at 09:00 tomorrow`; `atq`; `atrm <n>`; `batch` |
| Catch up on missed runs | `anacron`, `/etc/anacrontab`; or a timer with `Persistent=true` |
| systemd timer | `systemctl list-timers --all`; `.timer` + matching `.service`; `OnCalendar=`, `OnUnitActiveSec=`, `Persistent=`, `RandomizedDelaySec=` |
| Check a calendar expression | `systemd-analyze calendar 'Mon..Fri *-*-* 23:45:00'` |
| Run something now, transiently | `systemd-run --on-active=30s --unit=once /path` |

## Services, boot and systemd

| Job | Command |
| --- | --- |
| State | `systemctl status <u>`; `is-active`; `is-enabled`; `is-failed` |
| Control | `systemctl start\|stop\|restart\|reload\|reload-or-restart <u>` |
| Boot behaviour | `systemctl enable --now <u>`; `disable --now`; `mask`; `unmask` |
| List | `systemctl list-units --type=service`; `--all`; `--failed`; `list-unit-files` |
| Dependencies | `systemctl list-dependencies <u>`; `--reverse` |
| Read a unit | `systemctl cat <u>`; `systemctl show <u> -p Property` |
| Edit a unit | `systemctl edit <u>` (drop-in); `systemctl edit --full <u>` |
| After any unit change | `systemctl daemon-reload` |
| Targets | `systemctl get-default`; `set-default multi-user.target`; `isolate` |
| Power | `systemctl reboot\|poweroff\|suspend\|rescue\|emergency` |
| Boot analysis | `systemd-analyze`; `blame`; `critical-chain`; `plot > boot.svg` |
| Logs | `journalctl -u <u> -f`; `-b`, `-b -1`, `-p err`, `--since '-1h'`, `-xe`, `-k` |
| Journal size | `journalctl --disk-usage`; `--vacuum-size=500M`; `--vacuum-time=7d` |
| Persist the journal | `mkdir -p /var/log/journal`; `Storage=persistent` in `/etc/systemd/journald.conf` |
| GRUB config | `/etc/default/grub`; `grub2-mkconfig -o /boot/grub2/grub.cfg` │ `update-grub` |
| Kernel entries | `grubby --info=ALL`; `grubby --default-kernel`; `grubby --set-default` |
| GRUB password | `grub2-setpassword` |
| Boot parameters | `rd.break`, `systemd.unit=rescue.target`, `systemd.unit=emergency.target`, `rw init=/bin/bash`, `nomodeset` |
| Initramfs | `dracut -f --regenerate-all`; `lsinitrd`; │ `update-initramfs -u -k all` |
| Hostname, locale, time | `hostnamectl`; `localectl`; `timedatectl` |

## Storage

| Job | Command |
| --- | --- |
| Survey | `lsblk -f`; `blkid`; `fdisk -l`; `df -hT`; `findmnt`; `lsscsi` |
| Partition | `fdisk /dev/sdb` (g, n, t, w); `parted -s /dev/sdb mklabel gpt mkpart ...`; `partprobe` |
| Physical volume | `pvcreate`, `pvs`, `pvdisplay`, `pvremove`, `pvmove` |
| Volume group | `vgcreate -s 16M vg /dev/sdb1`, `vgextend`, `vgreduce`, `vgs`, `vgdisplay` |
| Logical volume | `lvcreate -L 5G -n lv vg`; `-l 100%FREE`; `lvs`, `lvdisplay`, `lvremove` |
| Grow | `lvextend -r -L 10G /dev/vg/lv` (**`-r` resizes the filesystem**) |
| Shrink (ext4 only, unmounted) | `umount`; `e2fsck -f`; `resize2fs <dev> 5G`; `lvreduce -L 5G` |
| Snapshot | `lvcreate -s -L 1G -n snap /dev/vg/lv`; merge with `lvconvert --merge` |
| Make a filesystem | `mkfs.xfs`, `mkfs.ext4`, `mkfs.vfat`; label with `-L` |
| Tune | `tune2fs -l <dev>`; `xfs_info <mnt>`; `xfs_admin -L label` |
| Check and repair | `fsck -n`; `e2fsck -p/-y/-b 32768`; `xfs_repair -n` then `xfs_repair` |
| Grow a filesystem | `resize2fs <dev>` (ext4) │ `xfs_growfs <mountpoint>` (XFS; **cannot shrink**) |
| Mount | `mount /dev/vg/lv /data`; `mount -a`; `mount -o remount,rw /`; `umount` |
| Persistent mounts | `/etc/fstab`; verify with `findmnt --verify` then `mount -a` (silence = correct) |
| Useful fstab options | `defaults`, `noatime`, `nofail`, `_netdev`, `x-systemd.automount`, `x-systemd.device-timeout=10`, `uquota,gquota` |
| Swap | `mkswap`; `swapon -a`; `swapon --show`; `swapoff`; fstab `none swap defaults,pri=10 0 0` |
| Quotas (ext4) | mount `usrquota,grpquota`; `quotacheck -cugm`; `quotaon`; `setquota -u u 1G 2G 0 0 /m`; `repquota -s` |
| Quotas (XFS) | fstab `uquota,gquota`; `xfs_quota -x -c 'limit bsoft=1g bhard=2g u' /m`; `-c 'report -h'` |
| Encryption | `cryptsetup luksFormat`; `luksOpen`; `luksDump`; `/etc/crypttab` |
| NFS | `dnf install nfs-utils`; `showmount -e server`; fstab `nfs defaults,_netdev,nofail 0 0` |
| autofs | `/etc/auto.master.d/x.autofs` (**must end `.autofs`**) + a map file; `systemctl enable --now autofs` |
| Stratis | `stratis pool create`; `stratis fs create`; fstab needs `x-systemd.requires=stratisd.service` |
| LVM recovery | `vgscan`; `vgchange -ay`; `vgcfgrestore --list vg`; `/etc/lvm/archive/` |

## Networking

| Job | Command |
| --- | --- |
| Addresses | `ip a`; `ip -br a`; `ip addr add 10.0.0.5/24 dev eth0` (runtime only) |
| Links | `ip link`; `ip link set eth0 up/down`; `ethtool eth0` |
| Routes | `ip r`; `ip route add default via 10.0.0.1`; `ip -6 r` |
| Neighbours | `ip neigh`; `arp -n` |
| Persistent config (RHEL) | `nmcli con show`; `nmcli con mod <name> ipv4.addresses ... ipv4.gateway ... ipv4.dns ... ipv4.method manual`; `nmcli con up <name>` |
| Persistent config (Ubuntu) | `/etc/netplan/*.yaml`; `netplan try`; `netplan apply` |
| NetworkManager extras | `nmcli dev status`; `nmcli con add`; `nmtui`; files in `/etc/NetworkManager/system-connections/` |
| Hostname and hosts | `hostnamectl set-hostname n.example.com`; `/etc/hosts`; `getent hosts n` |
| DNS | `resolvectl status`; `dig name`; `dig +short`; `dig -x <ip>`; `host`; `nslookup`; `/etc/resolv.conf` |
| Sockets | `ss -tulnp`; `ss -s`; `ss -tn state established` |
| Reachability | `ping -c3`; `ping6`; `traceroute -n`; `mtr`; `tracepath` |
| Test a port | `nc -zv host 443`; `curl -v telnet://host:443`; `curl -I https://host` |
| Capture | `tcpdump -i eth0 -nn port 80 -c 50 -w cap.pcap` |
| Transfer | `curl -fsSLO <url>`; `wget`; `scp`; `rsync -e ssh`; `sftp` |
| Firewall (RHEL) | `firewall-cmd --permanent --add-service=http`; `--add-port=8080/tcp`; `--reload`; `--list-all`; `--get-active-zones`; `--add-masquerade` |
| Firewall (Ubuntu) | `ufw allow 80/tcp`; `ufw enable`; `ufw status verbose`; `ufw delete <n>` |
| Low level | `nft list ruleset`; `iptables -L -n -v` |
| SSH client | `ssh -i key user@host`; `ssh -p 2222`; `ssh -J jump host`; `~/.ssh/config` |
| SSH keys | `ssh-keygen -t ed25519`; `ssh-copy-id user@host`; `ssh-add`; `ssh-agent` |
| SSH server | `/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/*.conf`; **`sshd -t` before restarting**; `sshd -T` to dump the effective config |
| Time sync | `chronyc sources -v`; `chronyc tracking`; `chronyc makestep`; `/etc/chrony.conf`; `timedatectl` |
| IP forwarding | `/etc/sysctl.d/99-forward.conf` with `net.ipv4.ip_forward = 1`; `sysctl --system` |

## Packages and software

| Job | RHEL family | Debian family |
| --- | --- | --- |
| Refresh metadata | `dnf makecache` | `apt update` |
| Install | `dnf install -y pkg` | `apt install -y pkg` |
| Remove | `dnf remove pkg` | `apt remove pkg`; purge config with `apt purge` |
| Upgrade all | `dnf upgrade` | `apt upgrade`; `apt full-upgrade` |
| Search | `dnf search term`; `dnf info pkg` | `apt search term`; `apt show pkg` |
| What provides a file | `dnf provides /usr/bin/x` | `apt-file search /usr/bin/x` |
| List installed | `dnf list --installed`; `rpm -qa` | `apt list --installed`; `dpkg -l` |
| Files in a package | `rpm -ql pkg` | `dpkg -L pkg` |
| Which package owns | `rpm -qf /path` | `dpkg -S /path` |
| History and undo | `dnf history`; `dnf history undo <id>` | `/var/log/apt/history.log` (no undo) |
| Groups, modules | `dnf group list`; `dnf module list`, `dnf module enable x:9` | `tasksel` |
| Repositories | files in `/etc/yum.repos.d/*.repo`; `dnf repolist` | `/etc/apt/sources.list.d/*.list` with `signed-by=/usr/share/keyrings/x.gpg` |
| Local package file | `dnf install ./pkg.rpm`; `rpm -ivh`, `rpm -Uvh` | `apt install ./pkg.deb`; `dpkg -i` then `apt -f install` |
| Hold a version | `dnf versionlock add pkg` | `apt-mark hold pkg` |
| Clean the cache | `dnf clean all` | `apt clean`; `apt autoremove` |
| Sandboxed apps | `flatpak install flathub <id>`; `flatpak list`; `flatpak update` | same |

## Security and SELinux

| Job | Command |
| --- | --- |
| Mode | `getenforce`; `setenforce 0\|1` (runtime only); `/etc/selinux/config` for the permanent setting; `sestatus` |
| See labels | `ls -Z`; `ps -Z`; `id -Z`; `netstat -Z` |
| File contexts | `semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'` then `restorecon -Rv /web` |
| Restore defaults | `restorecon -Rv /path`; `/.autorelabel` + reboot for the whole system |
| Temporary relabel | `chcon -t type /path` (**lost on relabel — not a real fix**) |
| Ports | `semanage port -l \| grep http`; `semanage port -a -t http_port_t -p tcp 8299`; `-m` to modify |
| Booleans | `getsebool -a`; `setsebool -P httpd_can_network_connect on` (**`-P` persists**) |
| Diagnose a denial | `ausearch -m AVC -ts recent`; `sealert -a /var/log/audit/audit.log`; `journalctl -t setroubleshoot` |
| Tools package | `dnf install policycoreutils-python-utils setroubleshoot-server` |
| AppArmor (Ubuntu) | `aa-status`; `aa-complain`, `aa-enforce`; profiles in `/etc/apparmor.d/` |
| PAM | `/etc/pam.d/`; `authselect select sssd` (RHEL); `faillock --user u`; `pam_faillock` replaced `pam_tally2` in RHEL 9 |
| Audit | `auditctl -l`; `auditctl -w /etc/passwd -p wa -k passwd`; `ausearch -k passwd`; `aureport` |
| Integrity | `aide --init`; `aide --check`; `rpm -Va` |

## Performance, tuning and recovery

| Job | Command |
| --- | --- |
| Load and overview | `uptime`; `/proc/loadavg`; `nproc`; `vmstat 1 5`; `dstat` |
| CPU | `top`; `mpstat -P ALL 2`; `pidstat 2`; `ps --sort=-pcpu` |
| Memory | `free -h` (**read the `available` column**); `/proc/meminfo`; `ps --sort=-rss`; `smem` |
| Disk I/O | `iostat -xz 2`; `iotop -oPa`; `pidstat -d 2` |
| Network throughput | `iftop`; `nload`; `ss -s`; `sar -n DEV 1` |
| Historic data | `sar -u`, `sar -r`, `sar -b`; from the `sysstat` package |
| Benchmark | `dd ... oflag=direct conv=fdatasync`; `fio`; `hdparm -tT` |
| Trace | `strace -f -p <pid>`; `ltrace`; `perf top`; `perf record` |
| Resource limits | `systemctl set-property u.service CPUQuota=50% MemoryMax=512M`; `systemd-cgtop`; `systemd-cgls` |
| Tuning profiles | `tuned-adm list`; `tuned-adm profile throughput-performance`; `tuned-adm active`; `tuned-adm verify` |
| Kernel parameters | `sysctl -a`; `sysctl -w` (runtime); a file in `/etc/sysctl.d/` then `sysctl --system` (**persistent**) |
| Backups | `rsync --link-dest`; `tar --selinux --acls --xattrs`; `restic`, `borg`; `pg_dump -Fc`; `mysqldump --single-transaction` |
| Recovery | `rd.break` + `mount -o remount,rw /sysroot` + `chroot /sysroot` + `passwd` + `restorecon -v /etc/shadow` |
| Rescue media | `chroot /mnt/sysimage`; bind-mount `/dev /proc /sys /run` first |

## Containers and Ansible

| Job | Command |
| --- | --- |
| Images | `podman search`; `podman pull`; `podman images`; `podman rmi` |
| Run | `podman run -d --name web -p 8080:80 -v /data:/var/www:Z image` |
| Inspect | `podman ps -a`; `podman logs -f web`; `podman inspect web`; `podman exec -it web bash` |
| Lifecycle | `podman start\|stop\|restart\|rm web`; `podman system prune` |
| Rootless persistence | a **Quadlet** `.container` file in `~/.config/containers/systemd/`, then `systemctl --user daemon-reload` |
| Keep user services running | `loginctl enable-linger <user>` |
| Build | `podman build -t name:tag .`; `Containerfile` |
| Ansible setup | `ansible --version`; `ansible-config dump --only-changed`; `ansible.cfg` in the current directory wins |
| Inventory | `ansible-inventory --graph`; `--host <h>`; `[group:children]` for parents |
| Ad-hoc | `ansible all -m ping`; `ansible all -m setup`; `ansible web -m dnf -a 'name=x state=present' -b` |
| Find a module | `ansible-doc -l \| grep x`; `ansible-doc firewalld`; `ansible-doc -s firewalld` |
| Playbooks | `ansible-playbook --syntax-check p.yml`; `-C` dry run; `--list-tasks`; `--tags`; `-vvv` |
| Roles | `ansible-galaxy init roles/name`; `ansible-galaxy list`; system roles in `/usr/share/doc/rhel-system-roles/` |
| Vault | `ansible-vault create\|view\|edit\|rekey\|encrypt_string`; `--vault-password-file` |

## The distribution cheat sheet

The differences that actually come up, in one place.

| Job | RHEL / Rocky / Alma / Fedora | Debian / Ubuntu |
| --- | --- | --- |
| Package manager | `dnf` (`yum` is a symlink) | `apt` / `apt-get` |
| Low-level package tool | `rpm` | `dpkg` |
| Repository files | `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list.d/*.list` |
| Web server package and unit | `httpd` | `apache2` |
| SSH server unit | `sshd` | `ssh` |
| Cron unit | `crond` | `cron` |
| Firewall | `firewalld` / `firewall-cmd` | `ufw` |
| Network configuration | NetworkManager / `nmcli` | netplan (server), NetworkManager (desktop) |
| MAC framework | **SELinux** | **AppArmor** |
| Auth log | `/var/log/secure` | `/var/log/auth.log` |
| System log file | `/var/log/messages` | `/var/log/syslog` |
| Admin group in sudoers | `wheel` | `sudo` |
| nologin shell path | `/sbin/nologin` | `/usr/sbin/nologin` |
| Set a password non-interactively | `passwd --stdin u` or `chpasswd` | `chpasswd` only |
| Default root filesystem | XFS | ext4 |
| Initramfs tool | `dracut -f --regenerate-all` | `update-initramfs -u -k all` |
| GRUB config output | `grub2-mkconfig -o /boot/grub2/grub.cfg` | `update-grub` |
| GRUB commands | `grub2-*`, `grubby` | `grub-*` |
| Interactive shell rc | `/etc/bashrc` | `/etc/bash.bashrc` |
| Time sync | `chronyd` | `chrony` or `systemd-timesyncd` |
| Install from a local file | `dnf install ./x.rpm` | `apt install ./x.deb` |
| Tuning daemon | `tuned` (installed by default) | `tuned` (install it) |

**The `systemctl`, `journalctl`, `ip`, `ss`, `lsblk`, LVM and filesystem commands are the same everywhere.** That is most of this manual. The list above is genuinely the whole difference that matters day to day.
