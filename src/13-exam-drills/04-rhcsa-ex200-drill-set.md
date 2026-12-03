# RHCSA EX200 drill set

Twenty-five tasks, one or more per published objective. **This is a RHEL-only exam**, so the answers use `dnf`, `firewalld`, `nmcli`, SELinux and `chrony` throughout, with no Debian alternative.

| Objective area | Tasks |
| --- | --- |
| Understand and use essential tools | 1–3 |
| Create simple shell scripts | 4–5 |
| Operate running systems | 6–9 |
| Configure local storage | 10–13 |
| Create and configure file systems | 14–16 |
| Deploy, configure and maintain systems | 17–20 |
| Manage basic networking | 21–22 |
| Manage users and groups | 23 |
| Manage security | 24–25 |

**Containers and virtualisation are not on the current EX200 objective list.** The objectives name Flatpak for application installation, not Podman. Learn containers anyway — they are in the Containers chapter of this manual and they matter at work — but do not spend exam preparation time on them at the expense of storage and SELinux.

## Tasks

1. Archive `/etc` into `/root/etc-backup.tar.gz`, preserving SELinux contexts and ACLs, then list its contents without extracting it.
2. Find every file on the system owned by the user `anna` and copy them to `/root/anna-files/`, preserving ownership, permissions and timestamps.
3. Configure key-based SSH login from this machine to `server2` as `anna`, with no password prompt.
4. Write `/usr/local/bin/users.sh` that takes one argument: if it is `--all` it lists every local user with a UID of 1000 or more; if it is a username it prints that user's UID and groups; with no argument or an unknown one it prints a usage message and exits with status 2.
5. Write `/usr/local/bin/bulk.sh` that reads a file of usernames, one per line, and creates each user with a home directory and an expired password, skipping any that already exist.
6. Make the system boot to `multi-user.target` by default, and show how to boot once into `rescue.target` without changing anything on disk.
7. Reset the root password on a system where it is unknown, leaving SELinux correct.
8. Start `logrotate.service` with a nice value of 10, and make a long-running process already on the system run at nice 15.
9. Configure the journal to keep 1G of logs persistently, and show every log entry of priority `err` or worse from the previous boot.
10. Add a new 20G disk. Create a 10G partition on it and make the rest a second partition, both GPT.
11. Create a volume group `vgdata` with a 16M extent size from that 10G partition, and a 5G logical volume `lvweb` inside it.
12. Extend `vgdata` using the second partition, then grow `lvweb` to 12G with its XFS filesystem.
13. Add 2G of swap on a logical volume, persistently, with a priority of 10.
14. Mount `lvweb` at `/var/www/html` persistently, with the correct SELinux context for web content.
15. Mount the NFS export `server2:/exports/data` at `/mnt/data` persistently, so that it does not stop the boot if `server2` is down.
16. Configure autofs so that `/net/shared` is mounted on demand from `server2:/exports/shared` and unmounted after 120 seconds idle.
17. Create a `cron` job that runs `/usr/local/bin/report.sh` at 23:45 every weekday as the user `anna`, and an equivalent systemd timer.
18. Configure the system to use the repository at `http://repo.lab.local/BaseOS/` with GPG checking, then install `httpd` from it.
19. Install a new kernel, make the previous one the default boot entry, and show the list of entries.
20. Set the system time zone to `America/Toronto`, synchronise with `time.lab.local`, and prove the clock is in sync.
21. Configure a static address `172.25.250.10/24`, gateway `172.25.250.254`, DNS `172.25.250.254`, hostname `web.lab.example.com`, persistently.
22. Allow HTTP and HTTPS through the firewall permanently, block everything else inbound except SSH, and verify.
23. Create the group `contractors`, the users `bob` and `cara` in it, give `bob` an account that expires on 31 December next year, and let the group run `dnf` as root without a password.
24. `httpd` must serve content from `/web/pages` on port 82. Make it work with SELinux enforcing.
25. Give the user `dave` read and write access to `/srv/finance/report.txt` using an ACL, without changing its owner, group or mode bits, and make every new file in `/srv/finance` inherit the same ACL.

## Answer key — essential tools and scripts

```bash
# 1
sudo tar --selinux --acls --xattrs -czpf /root/etc-backup.tar.gz /etc
tar -tzf /root/etc-backup.tar.gz | head
ls -lh /root/etc-backup.tar.gz
#   -c create  -z gzip  -p preserve permissions  -f file
#   --selinux --acls --xattrs is the trio that keeps a RHEL restore correct.
#   -t lists, -x extracts. Mixing up -t and -x on the exam wastes minutes.
#   bzip2 is -j, xz is -J.

# 2
sudo mkdir -p /root/anna-files
sudo find / -xdev -user anna -type f -exec cp -a --parents {} /root/anna-files/ \;
sudo ls -lR /root/anna-files | head
#   -a = archive: preserves mode, ownership, timestamps and symlinks.
#   --parents recreates the directory tree under the destination.
#   -xdev keeps find on one filesystem, so it does not walk /proc and /sys.

# 3
sudo -u anna ssh-keygen -t ed25519 -N '' -f /home/anna/.ssh/id_ed25519
sudo -u anna ssh-copy-id anna@server2
sudo -u anna ssh anna@server2 hostname          # must not prompt
#   If ssh-copy-id is unavailable, by hand:
#     cat ~/.ssh/id_ed25519.pub | ssh anna@server2 \
#       'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys
#        && chmod 600 ~/.ssh/authorized_keys && restorecon -R ~/.ssh'
#   Permissions are the usual failure: ~/.ssh must be 700 and
#   authorized_keys 600, owned by the user. SELinux context matters too -
#   restorecon -R ~/.ssh fixes a file created the wrong way.

# 4
sudo tee /usr/local/bin/users.sh <<'EOF'
#!/bin/bash
if [ $# -ne 1 ]; then
    echo "Usage: $(basename "$0") {--all|<username>}" >&2
    exit 2
fi

case "$1" in
    --all)
        awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $3}' /etc/passwd
        ;;
    -*)
        echo "Usage: $(basename "$0") {--all|<username>}" >&2
        exit 2
        ;;
    *)
        if id "$1" &>/dev/null; then
            echo "user:   $1"
            echo "uid:    $(id -u "$1")"
            echo "groups: $(id -nG "$1")"
        else
            echo "No such user: $1" >&2
            exit 2
        fi
        ;;
esac
EOF
sudo chmod 755 /usr/local/bin/users.sh
sudo restorecon -v /usr/local/bin/users.sh
# Test every branch - this is how the grader will test it
/usr/local/bin/users.sh --all
/usr/local/bin/users.sh anna
/usr/local/bin/users.sh; echo "exit=$?"        # must print usage and exit 2
/usr/local/bin/users.sh --bogus; echo "exit=$?"

# 5
sudo tee /usr/local/bin/bulk.sh <<'EOF'
#!/bin/bash
file="${1:?Usage: bulk.sh <userlist-file>}"
[ -r "$file" ] || { echo "Cannot read $file" >&2; exit 1; }

while read -r user; do
    [ -z "$user" ] && continue
    case "$user" in \#*) continue ;; esac
    if id "$user" &>/dev/null; then
        echo "skip: $user exists"
        continue
    fi
    useradd -m "$user" && chage -d 0 "$user" && echo "made: $user"
done < "$file"
EOF
sudo chmod 755 /usr/local/bin/bulk.sh
printf 'ed\nfay\n# comment\n' | sudo tee /root/users.txt
sudo /usr/local/bin/bulk.sh /root/users.txt
id ed; sudo chage -l fay | head -3             # proof
#   'while read' with '< "$file"' at the END of the loop, not a pipe into it -
#   a pipe runs the loop in a subshell and loses variables set inside.
#   read -r stops backslashes being eaten.
```

## Answer key — operating running systems

```bash
# 6
sudo systemctl set-default multi-user.target
systemctl get-default                          # proof
#   One-time rescue boot: at GRUB press e, append to the linux line
#     systemd.unit=rescue.target
#   then Ctrl-X. Nothing on disk changes.

# 7
#   At GRUB press e, append to the linux line:  rd.break enforcing=0
#   Ctrl-X, then:
#     mount -o remount,rw /sysroot
#     chroot /sysroot
#     passwd root
#     exit ; exit
#   Once booted:
sudo restorecon -v /etc/shadow
sudo setenforce 1
getenforce                                     # Enforcing

# 8
sudo systemd-run --nice=10 --unit=logrotate-nice systemctl start logrotate.service
#   or set it permanently on the unit:
sudo systemctl edit logrotate.service
#     [Service]
#     Nice=10
sudo systemctl daemon-reload
systemctl show logrotate.service -p Nice

# An already-running process
pgrep -f longjob
sudo renice -n 15 -p <pid>
ps -o pid,ni,comm -p <pid>                     # proof
#   Nice goes from -20 (most favoured) to +19 (least). Only root can LOWER
#   the nice value of a process; any user can raise it.
#   Starting something at a nice value:  nice -n 15 ./longjob

# 9
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo sed -i 's/^#\?Storage=.*/Storage=persistent/;s/^#\?SystemMaxUse=.*/SystemMaxUse=1G/' \
     /etc/systemd/journald.conf
sudo systemctl restart systemd-journald
journalctl --disk-usage
journalctl --list-boots
sudo journalctl -b -1 -p err --no-pager        # previous boot, err and worse
#   -b 0 is this boot, -b -1 the one before. -p takes emerg|alert|crit|err|
#   warning|notice|info|debug, and includes everything more severe.
#   Without persistent storage, -b -1 returns nothing at all.
```

## Answer key — storage and file systems

```bash
# 10
lsblk
sudo parted -s /dev/vdb mklabel gpt
sudo parted -s /dev/vdb mkpart primary 1MiB 10GiB
sudo parted -s /dev/vdb mkpart primary 10GiB 100%
sudo parted -s /dev/vdb set 1 lvm on
sudo parted -s /dev/vdb set 2 lvm on
sudo partprobe /dev/vdb
lsblk /dev/vdb                                 # proof: vdb1 and vdb2
#   Interactive alternative: sudo fdisk /dev/vdb  then g, n, +10G, n, w
#   After fdisk/parted, partprobe (or 'udevadm settle') makes the kernel
#   see the new partitions without a reboot.

# 11
sudo pvcreate /dev/vdb1
sudo vgcreate -s 16M vgdata /dev/vdb1
sudo lvcreate -L 5G -n lvweb vgdata
sudo vgdisplay vgdata | grep -i 'PE Size'      # proof: 16.00 MiB
pvs; vgs; lvs
#   -s sets the physical extent size. It can only be set at vgcreate time
#   and the exam does ask for a specific one.
#   -L takes a size (5G), -l takes extents or a percentage (-l 100%FREE).

# 12
sudo pvcreate /dev/vdb2
sudo vgextend vgdata /dev/vdb2
sudo mkfs.xfs /dev/vgdata/lvweb                # if not already formatted
sudo lvextend -r -L 12G /dev/vgdata/lvweb
vgs; lvs; df -h /var/www/html                  # proof
#   -r resizes the filesystem too; for XFS it runs xfs_growfs, which needs
#   the volume MOUNTED. XFS can never be shrunk.

# 13
sudo lvcreate -L 2G -n lvswap vgdata
sudo mkswap /dev/vgdata/lvswap
UU=$(sudo blkid -s UUID -o value /dev/vgdata/lvswap)
echo "UUID=$UU  none  swap  defaults,pri=10  0 0" | sudo tee -a /etc/fstab
sudo swapon -a
swapon --show                                  # proof: PRIO column shows 10
#   Higher pri is used first. Equal priorities stripe across devices.

# 14
sudo mkdir -p /var/www/html
UU=$(sudo blkid -s UUID -o value /dev/vgdata/lvweb)
echo "UUID=$UU  /var/www/html  xfs  defaults  0 0" | sudo tee -a /etc/fstab
sudo findmnt --verify && sudo systemctl daemon-reload && sudo mount -a
sudo restorecon -Rv /var/www/html              # the SELinux step
ls -Zd /var/www/html
#   system_u:object_r:httpd_sys_content_t:s0 /var/www/html
df -hT /var/www/html
#   A FRESHLY FORMATTED filesystem mounted over a directory hides that
#   directory's labels and starts unlabelled. restorecon -R after the first
#   mount is mandatory, and is the step most often forgotten.

# 15
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/data
echo 'server2:/exports/data  /mnt/data  nfs  defaults,_netdev,nofail,x-systemd.device-timeout=10  0 0' \
  | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
df -hT /mnt/data; findmnt /mnt/data            # proof
#   _netdev waits for the network; nofail stops a dead server blocking boot.
#   Better still, mount it on demand:
#     ...  nfs  defaults,_netdev,x-systemd.automount,x-systemd.idle-timeout=600  0 0

# 16
sudo dnf install -y autofs nfs-utils
echo '/net/shared  /etc/auto.shared  --timeout=120' | sudo tee /etc/auto.master.d/shared.autofs
echo '*  -rw,sync  server2:/exports/shared/&'        | sudo tee /etc/auto.shared
sudo systemctl enable --now autofs
ls /net/shared/sub                             # triggers the mount
mount | grep autofs                            # proof
#   The master-map file in /etc/auto.master.d/ MUST end in .autofs.
#   * is the wildcard key and & expands to whatever matched it, so
#   /net/shared/foo mounts server2:/exports/shared/foo.
#   An INDIRECT map's mount point must not be browsable beforehand - you
#   cannot 'ls /net/shared' and see the entries until you ask for one.
```

## Answer key — deploy, configure, maintain

```bash
# 17 - cron
sudo tee /etc/cron.d/report <<'EOF'
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
45 23 * * 1-5 anna /usr/local/bin/report.sh
EOF
sudo systemctl enable --now crond
run-parts --test /etc/cron.daily >/dev/null 2>&1
#   Or as the user:
sudo crontab -u anna -e
#     45 23 * * 1-5 /usr/local/bin/report.sh
sudo crontab -l -u anna                        # proof
#   /etc/cron.d entries have a USER FIELD (anna) between the schedule and the
#   command. A personal crontab does NOT. Putting the username in a personal
#   crontab makes it try to run a command called 'anna'.
#   Fields: minute hour day-of-month month day-of-week
#   1-5 in the last field is Monday to Friday.

# 17 - the systemd equivalent
sudo tee /etc/systemd/system/report.service <<'EOF'
[Unit]
Description=Nightly report

[Service]
Type=oneshot
User=anna
ExecStart=/usr/local/bin/report.sh
EOF
sudo tee /etc/systemd/system/report.timer <<'EOF'
[Unit]
Description=Report at 23:45 on weekdays

[Timer]
OnCalendar=Mon..Fri *-*-* 23:45:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
sudo systemd-analyze calendar 'Mon..Fri *-*-* 23:45:00'   # check the syntax
sudo systemctl daemon-reload
sudo systemctl enable --now report.timer
systemctl list-timers report.timer --no-pager  # proof

# 18
sudo tee /etc/yum.repos.d/lab.repo <<'EOF'
[baseos]
name=Lab BaseOS
baseurl=http://repo.lab.local/BaseOS/
enabled=1
gpgcheck=1
gpgkey=http://repo.lab.local/RPM-GPG-KEY-lab
EOF
sudo dnf repolist
sudo dnf clean all && sudo dnf makecache
sudo dnf install -y httpd
dnf repoquery --installed httpd
#   Or without hand-writing the file:
#     sudo dnf config-manager --add-repo http://repo.lab.local/BaseOS/
#   but that leaves gpgcheck=1 with no key, so you still edit the file.
#   Note: on RHEL 8/9 the subcommand is 'dnf config-manager'; on dnf5
#   (Fedora 41+) it is the same name but a different implementation.

# 19
sudo dnf install -y kernel
sudo grubby --info=ALL | grep -E '^(index|kernel|title)'
sudo grubby --default-kernel
sudo grubby --set-default /boot/vmlinuz-<previous-version>
sudo grubby --default-kernel                   # proof
#   Or by index:  sudo grub2-set-default 1  then  sudo grub2-mkconfig -o ...
#   grubby is the RHEL tool and is what the exam expects.
#   Never remove the running kernel; keep at least two installed:
#     grep installonly_limit /etc/dnf/dnf.conf

# 20
sudo timedatectl set-timezone America/Toronto
sudo dnf install -y chrony
sudo sed -i 's/^pool .*/server time.lab.local iburst/' /etc/chrony.conf
sudo systemctl enable --now chronyd
sudo chronyc makestep                          # force an immediate step
chronyc sources -v
chronyc tracking
timedatectl
#   Proof is 'System clock synchronized: yes' and a '^*' in chronyc sources.
#   ^* is the selected source, ^+ an acceptable one, ^? unreachable,
#   ^x a falseticker. See the Networking chapter for the full legend.
```

## Answer key — networking, users, security

```bash
# 21
nmcli con show
sudo nmcli con mod "System eth0" \
  ipv4.addresses 172.25.250.10/24 \
  ipv4.gateway 172.25.250.254 \
  ipv4.dns 172.25.250.254 \
  ipv4.method manual \
  connection.autoconnect yes
sudo nmcli con up "System eth0"
sudo hostnamectl set-hostname web.lab.example.com
ip -br a; ip r; resolvectl status; hostnamectl   # proof
#   ipv4.method manual, and connection.autoconnect yes, are both needed for
#   this to survive a reboot. The config lands in
#   /etc/NetworkManager/system-connections/<name>.nmconnection on RHEL 9+;
#   the old /etc/sysconfig/network-scripts/ifcfg-* format was removed.

# 22
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --set-target=DROP --zone=public   # careful
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
sudo firewall-cmd --get-active-zones
#   Verify FROM ANOTHER HOST:
#     nc -zv 172.25.250.10 80 443 22
#   Do not lock yourself out: add ssh BEFORE changing the target to DROP,
#   and never do this on an exam host whose grading ports you might block.
#   --permanent writes the config; --reload applies it. Check both with:
#     sudo firewall-cmd --list-all            # runtime
#     sudo firewall-cmd --permanent --list-all # on disk

# 23
sudo groupadd contractors
sudo useradd -m -G contractors bob
sudo useradd -m -G contractors cara
echo 'bob:Str0ngPass!' | sudo chpasswd
echo 'cara:Str0ngPass!' | sudo chpasswd
sudo usermod -e 2027-12-31 bob
sudo chage -l bob | grep -i 'account expires'  # proof
sudo tee /etc/sudoers.d/contractors <<'EOF'
%contractors ALL=(root) NOPASSWD: /usr/bin/dnf
EOF
sudo chmod 0440 /etc/sudoers.d/contractors
sudo visudo -c
sudo -l -U bob                                 # proof
#   usermod -e takes YYYY-MM-DD. chage -E does the same thing.
#   -aG, never -G, when adding to an EXISTING user's groups.

# 24 - the full SELinux + firewall + httpd task
sudo dnf install -y httpd policycoreutils-python-utils
sudo mkdir -p /web/pages
echo 'hello' | sudo tee /web/pages/index.html

# a. tell httpd where and on which port
sudo tee /etc/httpd/conf.d/pages.conf <<'EOF'
Listen 82
<VirtualHost *:82>
    DocumentRoot /web/pages
</VirtualHost>
<Directory /web/pages>
    Require all granted
</Directory>
EOF

# b. SELinux: the PORT
sudo semanage port -a -t http_port_t -p tcp 82
sudo semanage port -l | grep http_port_t       # proof

# c. SELinux: the FILE CONTEXT
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
sudo restorecon -Rv /web
ls -Zd /web /web/pages /web/pages/index.html

# d. the firewall
sudo firewall-cmd --permanent --add-port=82/tcp
sudo firewall-cmd --reload

# e. start it and prove it
sudo apachectl configtest
sudo systemctl enable --now httpd
curl http://localhost:82
ss -tlnp | grep ':82'
getenforce                                     # must still say Enforcing
#   The four gates are: config, SELinux port, SELinux file context, firewall.
#   Miss any one and it fails. If it still fails:
#     sudo ausearch -m AVC -ts recent
#     sudo sealert -a /var/log/audit/audit.log
#   semanage port -a fails with 'already defined' if the port is known to
#   another type; use -m to modify instead of -a to add.

# 25
sudo setfacl -m u:dave:rw /srv/finance/report.txt
getfacl /srv/finance/report.txt                # proof
ls -l /srv/finance/report.txt                  # note the trailing + on the mode

# inherit for new files
sudo setfacl -m d:u:dave:rw /srv/finance
sudo setfacl -R -m u:dave:rwX /srv/finance     # existing contents too
getfacl /srv/finance
sudo -u dave touch /srv/finance/new && getfacl /srv/finance/new
#   d: is the DEFAULT ACL and applies only to directories; it is inherited
#   by things created inside, not by what is already there - hence the -R.
#   X (capital) means "execute only if it is a directory or already
#   executable", which is what you want for a recursive grant.
#   The '+' at the end of 'ls -l' output is how you spot an ACL.
#   Remove one with  setfacl -x u:dave <file>, all with  setfacl -b <file>.
#   The filesystem must be mounted with ACL support - on RHEL, ext4 and xfs
#   have it on by default.
```

## Self-marking

| Score | Reading |
| --- | --- |
| 22–25 | Book it. |
| 18–21 | Around the 70% line. Redo the misses, then the full mock. |
| 12–17 | Target the weak objective areas, then redo all 25. |
| under 12 | Work through Storage, Security and Boot again with a VM open. |

**Task 24 is worth doing five times.** The pattern — config, SELinux port, SELinux context, firewall, then prove it — is the shape of half the RHCSA.

## Exam traps collected from this set

1. **Forgetting `restorecon -R` after mounting a new filesystem** over a labelled directory.
2. **`semanage port -a` when the port is already claimed**; use `-m`.
3. **Only doing the firewall, or only the SELinux port**, for a non-standard service port.
4. **`lvextend` without `-r`.**
5. **Setting an extent size after `vgcreate`** — it cannot be changed.
6. **A `/etc/cron.d` entry without the user field**, or a personal crontab with one.
7. **`nmcli con mod` without `ipv4.method manual`.**
8. **`setfacl` without `d:`**, so new files do not inherit.
9. **Leaving SELinux permissive**, which fails the security tasks outright.
10. **An autofs master file not ending in `.autofs`.**
11. **Not testing every branch of a script**, including the failure exit code.
12. **Not rebooting**, so none of it is proved.
