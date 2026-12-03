# LFCS drill set

Twenty-five tasks, weighted the way the exam is weighted. **Cover the answer key.** Do them on a scratch VM, then reboot and check they all still hold.

| Domain | Exam weight | Tasks here |
| --- | --- | --- |
| Operations Deployment | 25% | 1–6 |
| Networking | 25% | 7–12 |
| Essential Commands | 20% | 13–17 |
| Storage | 20% | 18–22 |
| Users and Groups | 10% | 23–25 |

The LFCS lets you choose a RHEL-family or an Ubuntu system. **Every answer below gives both** where they differ.

## Tasks

**Operations Deployment**

1. Install the Apache web server, make it start at boot, and confirm it is listening.
2. Create a systemd service called `heartbeat.service` that runs `/usr/local/bin/heartbeat.sh` every time the system boots, after the network is up, and restarts it if it dies.
3. Make that script run every 10 minutes instead, using a systemd timer, and have a missed run catch up after a reboot.
4. Configure the system's journal to persist across reboots and cap itself at 500M.
5. Add a repository and install a package from it, with GPG checking on.
6. Set the system's time zone to `Europe/Lisbon`, enable NTP synchronisation against `pool.ntp.org`, and prove it is synchronised.

**Networking**

7. Give the interface a static address of `192.168.56.40/24`, gateway `192.168.56.1`, DNS `192.168.56.1` and `9.9.9.9`, persistently.
8. Set the system's hostname to `node1.lab.local` and make `node1` resolve locally without DNS.
9. Open TCP port 8080 in the firewall permanently, and verify from the host side.
10. Configure the SSH server to refuse root logins and password authentication, and allow only members of the group `admins`.
11. The machine cannot reach `example.com`. Diagnose it methodically and report at which layer it fails.
12. Make this machine forward IPv4 packets between its two interfaces, persistently.

**Essential Commands**

13. Find every file under `/var` larger than 50M modified in the last 7 days, and list them newest first.
14. From `/var/log/secure` (or `/var/log/auth.log`), produce a count of failed login attempts per source IP, sorted most-first.
15. Replace every occurrence of `oldhost.example.com` with `newhost.example.com` in all `.conf` files under `/etc/myapp`, keeping a backup of each.
16. Create a hard link and a symbolic link to `/etc/hosts` in `/tmp`, then show how to tell them apart.
17. Give the directory `/srv/shared` the behaviour that files created in it are always owned by group `devs` and can only be deleted by their owner.

**Storage**

18. On a new disk, create a partition, make it an LVM physical volume, create a volume group `vg_app` and a 4G logical volume `lv_data`, format it `ext4`, and mount it at `/data` persistently.
19. Grow `lv_data` to 6G, including the filesystem, with the volume still mounted.
20. Add a 1G swap logical volume and activate it persistently.
21. Create an `xfs` filesystem on another partition, mount it at `/archive`, and enable user and group quotas on it.
22. Configure `/data` so that the `devs` group has write access and a 2G quota applies to the user `anna`.

**Users and Groups**

23. Create the user `svcbot` as a system account with no login shell and no home directory, and a group `svcgrp` as its primary group.
24. Create `anna` with a password that expires in 60 days, warns 7 days before, and must be changed at first login. Add her to `wheel`/`sudo`.
25. Allow members of `devs` to run `systemctl restart httpd` as root without a password, and nothing else.

## Answer key — Operations Deployment

```bash
# 1
# RHEL family
sudo dnf install -y httpd
sudo systemctl enable --now httpd
# Debian/Ubuntu
sudo apt update && sudo apt install -y apache2
sudo systemctl enable --now apache2
# Verify (either)
systemctl is-enabled httpd; systemctl is-active httpd
ss -tlnp | grep ':80'
curl -I http://localhost

# 2
sudo tee /etc/systemd/system/heartbeat.service <<'EOF'
[Unit]
Description=Heartbeat
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/heartbeat.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
sudo chmod 755 /usr/local/bin/heartbeat.sh
sudo systemctl daemon-reload
sudo systemctl enable --now heartbeat.service
systemctl is-enabled heartbeat; systemctl status heartbeat --no-pager
#   After=network-online.target WITHOUT Wants= does nothing. You need both.

# 3
sudo sed -i '/^\[Install\]/,$d' /etc/systemd/system/heartbeat.service   # a timer-driven
sudo sed -i 's/^Type=simple/Type=oneshot/' /etc/systemd/system/heartbeat.service
#   unit is oneshot and has NO [Install] of its own
sudo tee /etc/systemd/system/heartbeat.timer <<'EOF'
[Unit]
Description=Heartbeat every 10 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=10min
Persistent=true

[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload
sudo systemctl disable --now heartbeat.service
sudo systemctl enable --now heartbeat.timer
systemctl list-timers heartbeat.timer --no-pager      # proof

# 4
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo sed -i 's/^#\?Storage=.*/Storage=persistent/;s/^#\?SystemMaxUse=.*/SystemMaxUse=500M/' \
     /etc/systemd/journald.conf
sudo systemctl restart systemd-journald
journalctl --disk-usage          # proof
journalctl --list-boots          # more than one boot = persistent

# 5 - RHEL family
sudo tee /etc/yum.repos.d/local.repo <<'EOF'
[local]
name=Local repo
baseurl=http://repo.lab.local/pub/
enabled=1
gpgcheck=1
gpgkey=http://repo.lab.local/RPM-GPG-KEY-local
EOF
sudo dnf repolist
sudo dnf install -y <package>
# 5 - Debian/Ubuntu (the modern, non-deprecated way)
curl -fsSL https://repo.example.com/key.gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/example.gpg
echo "deb [signed-by=/usr/share/keyrings/example.gpg] https://repo.example.com stable main" \
  | sudo tee /etc/apt/sources.list.d/example.list
sudo apt update && sudo apt install -y <package>
#   apt-key is DEPRECATED. Use signed-by with a keyring in /usr/share/keyrings.

# 6
sudo timedatectl set-timezone Europe/Lisbon
sudo timedatectl set-ntp true
# RHEL family uses chrony
sudo dnf install -y chrony
sudo sed -i 's/^pool .*/pool pool.ntp.org iburst/' /etc/chrony.conf
sudo systemctl enable --now chronyd
chronyc sources -v
chronyc tracking
# Debian/Ubuntu: chrony too, or systemd-timesyncd by default
sudo sed -i 's/^#\?NTP=.*/NTP=pool.ntp.org/' /etc/systemd/timesyncd.conf
sudo systemctl restart systemd-timesyncd
timedatectl show-timesync --all
# Proof either way
timedatectl
#   System clock synchronized: yes
#   NTP service: active
```

## Answer key — Networking

```bash
# 7 - RHEL family (NetworkManager)
nmcli con show                                 # find the connection NAME
sudo nmcli con mod "System eth0" \
  ipv4.addresses 192.168.56.40/24 \
  ipv4.gateway 192.168.56.1 \
  ipv4.dns "192.168.56.1 9.9.9.9" \
  ipv4.method manual
sudo nmcli con up "System eth0"
ip -br a; ip r; resolvectl status | grep -i 'dns servers'
#   ipv4.method manual is the step people forget; without it the static
#   addresses sit in the file and DHCP still wins.

# 7 - Ubuntu (netplan)
sudo tee /etc/netplan/01-static.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.56.40/24]
      routes:
        - to: default
          via: 192.168.56.1
      nameservers:
        addresses: [192.168.56.1, 9.9.9.9]
EOF
sudo chmod 600 /etc/netplan/01-static.yaml
sudo netplan try            # reverts automatically if you lose the link
sudo netplan apply
ip -br a; ip r
#   YAML is indentation-sensitive and tabs are illegal. 'netplan try' first.

# 8
sudo hostnamectl set-hostname node1.lab.local
echo '192.168.56.40  node1.lab.local  node1' | sudo tee -a /etc/hosts
hostnamectl; getent hosts node1; ping -c1 node1

# 9 - RHEL family (firewalld)
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
# 9 - Ubuntu (ufw)
sudo ufw allow 8080/tcp
sudo ufw status verbose
#   Verify from ANOTHER host, not localhost - localhost bypasses the firewall:
#     nc -zv 192.168.56.40 8080
#   firewall-cmd --add-port WITHOUT --permanent is lost at reboot;
#   WITH --permanent it does not apply until --reload. Do both.

# 10
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowGroups admins
EOF
sudo groupadd -f admins
sudo sshd -t                                  # ALWAYS test before restarting
sudo systemctl restart sshd                   # Ubuntu: ssh.service
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauth|allowgroups'
#   Keep your current session open and test the new one in a SECOND terminal.
#   On Ubuntu the unit is 'ssh', on RHEL it is 'sshd'.
#   A drop-in only works if sshd_config has 'Include /etc/ssh/sshd_config.d/*.conf'
#   AND the include line is near the top - first match wins in sshd_config.

# 11 - diagnose up the stack, one layer at a time
ip link show                        # L1/L2: is the link UP?
ip -br a                            # L3: do we have an address?
ip r                                # is there a default route?
ping -c2 192.168.56.1               # can we reach the gateway?
ping -c2 9.9.9.9                    # can we reach the internet by IP?
resolvectl status                   # which DNS servers are configured?
dig example.com                     # does name resolution work?
getent hosts example.com            # what the system resolver returns
curl -sS -o /dev/null -w '%{http_code}\n' http://example.com
ss -tlnp
sudo firewall-cmd --list-all
traceroute -n example.com
#   Reading the result:
#     gateway unreachable        -> L2/L3: cable, VLAN, address, netmask
#     9.9.9.9 ok, dig fails      -> DNS
#     dig ok, curl fails         -> firewall, proxy, or the remote service
#     nothing works, no route    -> missing default gateway

# 12
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward                    # proof: = 1
cat /proc/sys/net/ipv4/ip_forward
# If firewalld is managing it, masquerading too:
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --reload
#   'sysctl -w' alone does NOT survive a reboot.
```

## Answer key — Essential Commands

```bash
# 13
sudo find /var -type f -size +50M -mtime -7 -printf '%T@ %TY-%Tm-%Td %10s %p\n' \
  | sort -rn | cut -d' ' -f2-
#   Simpler, if ordering by name is acceptable:
sudo find /var -type f -size +50M -mtime -7 -exec ls -lh {} +
#   -size +50M is "greater than 50 MiB". -mtime -7 is "within the last 7 days".
#   -mtime +7 would be "older than 7 days" - the sign is the whole question.

# 14 - RHEL: /var/log/secure   Debian: /var/log/auth.log
sudo grep 'Failed password' /var/log/secure \
  | grep -oE 'from [0-9]+(\.[0-9]+){3}' | awk '{print $2}' \
  | sort | uniq -c | sort -rn | head
#   Or straight from the journal, which is distro-neutral:
sudo journalctl -u sshd --since '-7 days' --no-pager \
  | grep 'Failed password' \
  | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' \
  | sort | uniq -c | sort -rn | head
#   sort BEFORE uniq -c. uniq only collapses ADJACENT duplicates.

# 15
sudo find /etc/myapp -name '*.conf' -type f \
  -exec sed -i.bak 's/oldhost\.example\.com/newhost.example.com/g' {} +
#   Verify, and confirm the backups exist
grep -rn 'newhost' /etc/myapp
ls /etc/myapp/*.bak
#   Dry run FIRST, always:
#     grep -rn 'oldhost\.example\.com' /etc/myapp
#   sed -i.bak writes file.conf.bak beside each file. Escape the dots in the
#   pattern; unescaped '.' matches any character.

# 16
ln /etc/hosts /tmp/hosts.hard
ln -s /etc/hosts /tmp/hosts.soft
ls -li /etc/hosts /tmp/hosts.hard /tmp/hosts.soft
#   The hard link shares the INODE NUMBER (first column) and raises the link
#   count; the symlink has its own inode, type 'l', and shows '-> /etc/hosts'.
stat -c '%i %h %F %N' /etc/hosts /tmp/hosts.hard /tmp/hosts.soft
#   Hard links cannot cross filesystems and cannot point at a directory;
#   a symlink can do both, but breaks if the target is moved or deleted.

# 17
sudo groupadd -f devs
sudo mkdir -p /srv/shared
sudo chgrp devs /srv/shared
sudo chmod 2775 /srv/shared        # 2 = SETGID: new files inherit group devs
sudo chmod +t /srv/shared          # sticky: only the owner can delete
ls -ld /srv/shared
#   drwxrwsr-t. 2 root devs ... /srv/shared
#        ^  ^-- s = setgid on the group bit
#               t = sticky bit
#   Combined: chmod 3775 /srv/shared   (2=setgid + 1=sticky)
#   Test it:
sudo -u anna touch /srv/shared/f && ls -l /srv/shared/f    # group should be devs
```

## Answer key — Storage

```bash
# 18
lsblk                                          # identify the new disk, e.g. /dev/vdb
sudo parted -s /dev/vdb mklabel gpt
sudo parted -s /dev/vdb mkpart primary 1MiB 100%
sudo parted -s /dev/vdb set 1 lvm on
sudo partprobe /dev/vdb
sudo pvcreate /dev/vdb1
sudo vgcreate vg_app /dev/vdb1
sudo lvcreate -L 4G -n lv_data vg_app
sudo mkfs.ext4 /dev/vg_app/lv_data
sudo mkdir -p /data
UUID=$(sudo blkid -s UUID -o value /dev/vg_app/lv_data)
echo "UUID=$UUID  /data  ext4  defaults  0 2" | sudo tee -a /etc/fstab
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -a                                  # silence = correct
df -hT /data; pvs; vgs; lvs                    # proof
#   Mounting by UUID, not /dev/sdX: device names are not stable across reboots.
#   The LVM device-mapper path /dev/vg_app/lv_data IS stable, so it is also
#   acceptable in fstab - but UUID is never wrong.

# 19 - online grow, filesystem included, in one command
sudo lvextend -r -L 6G /dev/vg_app/lv_data
#   or:  sudo lvextend -r -l +100%FREE /dev/vg_app/lv_data
lvs; df -h /data                               # proof: both show 6G
#   -r (--resizefs) calls resize2fs for ext4 or xfs_growfs for xfs.
#   Without -r the LV grows and the filesystem does not - df is unchanged
#   and the task scores nothing. Manually it would be:
#     sudo resize2fs /dev/vg_app/lv_data        # ext4
#     sudo xfs_growfs /data                     # xfs takes the MOUNTPOINT
#   XFS CANNOT BE SHRUNK. ext4 can, but only unmounted.

# 20
sudo lvcreate -L 1G -n lv_swap vg_app
sudo mkswap /dev/vg_app/lv_swap
SWUUID=$(sudo blkid -s UUID -o value /dev/vg_app/lv_swap)
echo "UUID=$SWUUID  none  swap  defaults  0 0" | sudo tee -a /etc/fstab
sudo swapon -a
swapon --show; free -h                         # proof
#   Fields: 'none' as the mount point, 'swap' as the type, dump/pass 0 0.

# 21
sudo mkfs.xfs /dev/vdc1
sudo mkdir -p /archive
AUUID=$(sudo blkid -s UUID -o value /dev/vdc1)
echo "UUID=$AUUID  /archive  xfs  defaults,uquota,gquota  0 0" | sudo tee -a /etc/fstab
sudo findmnt --verify && sudo systemctl daemon-reload && sudo mount -a
sudo xfs_quota -x -c 'state' /archive          # proof
#   XFS quotas can ONLY be enabled at mount time, from fstab. There is no
#   quotaon for XFS, and remounting is not enough for the root filesystem -
#   a reboot is required there.

# 22 - ext4 quotas on /data
sudo chgrp devs /data && sudo chmod 2775 /data
# add quota options to the /data line in fstab:
sudo sed -i 's#\(UUID=.*/data.*\)defaults#\1defaults,usrquota,grpquota#' /etc/fstab
sudo mount -o remount /data
sudo quotacheck -cugm /data                    # build the quota files
sudo quotaon -v /data
sudo setquota -u anna 1500M 2G 0 0 /data       # soft 1.5G, hard 2G
sudo repquota -s /data                         # proof
quota -s -u anna
#   Packages: RHEL 'dnf install quota', Debian 'apt install quota'.
#   Soft limit = warn and start the grace period; hard limit = refuse writes.
#   XFS uses xfs_quota instead:
#     sudo xfs_quota -x -c 'limit bsoft=1500m bhard=2g anna' /archive
#     sudo xfs_quota -x -c 'report -h' /archive
```

## Answer key — Users and Groups

```bash
# 23
sudo groupadd -r svcgrp
sudo useradd -r -g svcgrp -s /usr/sbin/nologin -M -c 'Service bot' svcbot
id svcbot; getent passwd svcbot
#   svcbot:x:986:986:Service bot:/home/svcbot:/usr/sbin/nologin
#   -r system account (UID below 1000)   -g PRIMARY group
#   -M no home directory                 -s nologin shell
#   On RHEL the nologin path is /sbin/nologin; both exist on most systems.
#   Check with:  grep nologin /etc/shells ; ls -l /usr/sbin/nologin /sbin/nologin
sudo su - svcbot                              # must be refused

# 24
sudo useradd -m -c 'Anna' anna
echo 'Str0ngPass!' | sudo passwd --stdin anna        # RHEL
echo 'anna:Str0ngPass!' | sudo chpasswd              # Debian (and RHEL)
sudo chage -M 60 -W 7 anna
sudo chage -d 0 anna                                  # force change at next login
sudo usermod -aG wheel anna                           # RHEL family
sudo usermod -aG sudo  anna                           # Debian/Ubuntu
sudo chage -l anna                                    # proof
id anna
#   -aG, never plain -G. 'usermod -G wheel anna' REPLACES all her secondary
#   groups with wheel alone, silently removing her from everything else.
#   This is the single most destructive flag on the LFCS.
#   'passwd --stdin' is RHEL-only; chpasswd works everywhere.

# 25
sudo visudo -f /etc/sudoers.d/devs
#   contents:
#     %devs ALL=(root) NOPASSWD: /usr/bin/systemctl restart httpd
sudo chmod 0440 /etc/sudoers.d/devs
sudo visudo -c                                        # syntax check
sudo -l -U anna                                       # proof
#   % marks a GROUP; without it, 'devs' means a user called devs.
#   The file must be mode 0440 and must NOT contain a dot or a tilde in its
#   name, or sudo ignores it silently - /etc/sudoers.d/devs.conf is IGNORED.
#   ALWAYS edit with visudo; a syntax error in sudoers can lock out all sudo.
#   Recovery if you do break it:  pkexec visudo   or boot with rd.break.
```

## Self-marking

| Score | Reading |
| --- | --- |
| 22–25 | Book the exam. |
| 17–21 | Above the 67% pass mark, but with no margin. Redo the misses. |
| 11–16 | Re-read the chapters behind the failures and redo the whole set. |
| under 11 | Work through the manual chapter by chapter with a VM open. |

**Then reboot the VM and re-check all twenty-five.** Anything that did not survive is a task you would have scored zero on.

## Exam traps collected from this set

1. **`usermod -G` without `-a`**, wiping a user's other groups.
2. **`lvextend` without `-r`**, growing the volume but not the filesystem.
3. **`firewall-cmd` without `--permanent`**, or with it but without `--reload`.
4. **`nmcli con mod` without `ipv4.method manual`**, leaving DHCP in charge.
5. **`sysctl -w`** instead of a file in `/etc/sysctl.d/`.
6. **`After=network-online.target` without the matching `Wants=`.**
7. **A sudoers drop-in with a dot in its filename**, silently ignored.
8. **`uniq -c` without sorting first.**
9. **XFS quota options added after mounting** — they only take effect at mount time.
10. **Restarting `sshd` without `sshd -t`**, locking yourself out of the host.
11. **Mounting by `/dev/sdX`** instead of UUID.
12. **Forgetting `mount -a`** after editing `fstab`, so the error waits for the reboot.
