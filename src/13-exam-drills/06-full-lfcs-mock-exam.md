# Full LFCS mock exam

**Two hours. Twenty tasks. 100 marks. Pass is 67.**

Set a timer. Do not look at the mark scheme until the timer stops. **Reboot before you check**, exactly as the real grader will.

## Setting up the machine

```bash
# A fresh VM of your chosen distribution, with TWO spare disks.
# Snapshot it first so you can repeat the mock:
sudo virsh snapshot-create-as lab1 mock-clean "before the mock"

# Seed the starting state the paper assumes:
sudo useradd -m carl 2>/dev/null
sudo mkdir -p /srv/project /opt/archive
sudo bash -c 'for i in $(seq 1 40); do
  dd if=/dev/urandom of=/srv/project/file$i.dat bs=1M count=3 status=none
done'
sudo bash -c 'printf "server=old.example.com\nport=9000\n" > /srv/project/app.conf'
sudo bash -c 'printf "server=old.example.com\ndebug=1\n" > /srv/project/db.conf'
sudo touch -d '20 days ago' /srv/project/file1.dat /srv/project/file2.dat
```

If you cannot spare two disks, make loop devices and treat them as `/dev/vdb` and `/dev/vdc`:

```bash
sudo truncate -s 8G /var/tmp/d1.img && sudo losetup -fP --show /var/tmp/d1.img
sudo truncate -s 8G /var/tmp/d2.img && sudo losetup -fP --show /var/tmp/d2.img
```

## The paper

**Essential Commands**

1. *(4)* Produce `/root/big.txt` listing every file under `/srv/project` larger than 2M, one per line, sorted largest first, with the size in human-readable form.
2. *(4)* Change every occurrence of `old.example.com` to `new.example.com` in all `.conf` files under `/srv/project`, leaving a `.bak` copy of each original.
3. *(5)* Create `/opt/archive/project.tar.gz` containing `/srv/project`, preserving permissions and extended attributes. Prove it can be listed.
4. *(4)* Create `/root/report.txt` containing one line per user with a UID of 1000 or more, in the form `username:uid:primary-group`, sorted by UID.
5. *(4)* Make `/srv/project/app.conf` immutable so that even root cannot modify or delete it, then show the command that proves it.

**Users and Groups** *(10 marks)*

6. *(5)* Create the group `engineering` and the users `dina` and `eli` in it as a supplementary group, each with their own primary group, a home directory, and a password that must be changed at first login.
7. *(5)* Carl's account must be locked, his shell set to `/usr/sbin/nologin` (or `/sbin/nologin`), and his password set to expire 30 days from today. Do not delete the account.

**Storage** *(20 marks)*

8. *(5)* On the first spare disk, create a GPT partition table and one partition using the whole disk, flagged for LVM.
9. *(5)* Create the volume group `vgmock` on that partition and a 3G logical volume `lvproj` inside it. Format it `xfs`.
10. *(5)* Mount `lvproj` at `/srv/project` persistently, by UUID, with the existing data preserved.
11. *(5)* Add 1G of swap from a logical volume in `vgmock`, persistently.

**Networking** *(25 marks)*

12. *(6)* Configure the primary interface with the static address `192.168.80.25/24`, gateway `192.168.80.1`, DNS `192.168.80.1` and `1.1.1.1`, persistently. Keep the machine reachable.
13. *(5)* Set the hostname to `mock.lab.local` and make `mock` and `mock.lab.local` resolve locally.
14. *(5)* Allow TCP ports 80 and 443 through the firewall permanently; everything else inbound except SSH must be refused.
15. *(5)* Configure SSH to refuse root login and password authentication. Keep your own access working.
16. *(4)* Make the system forward IPv4 packets, persistently.

**Operations Deployment** *(25 marks)*

17. *(6)* Install the web server, serve the single line `mock ok` at `http://localhost/`, and make it start at boot.
18. *(7)* Create a service `mockwatch.service` running `/usr/local/bin/mockwatch.sh` (which you also write; it appends the date to `/var/log/mockwatch.log` once and exits) driven by a timer that fires every 5 minutes, catches up after downtime, and is enabled at boot.
19. *(6)* Set the time zone to `Asia/Tokyo`, enable NTP synchronisation, and make the journal persistent with a 300M cap.
20. *(6)* Make `/srv/project` writable by the `engineering` group, with new files in it inheriting that group, and deletable only by their owners.

## Mark scheme

**Reboot the machine before marking.** Then run each check. Full marks only if the check passes on the rebooted system.

| # | Marks | The check | Full marks if |
| --- | --- | --- | --- |
| 1 | 4 | `cat /root/big.txt` | every file over 2M listed, largest first, sizes human-readable |
| 2 | 4 | `grep -r new.example /srv/project; ls /srv/project/*.bak` | both `.conf` files changed, both `.bak` files present |
| 3 | 5 | `tar -tzf /opt/archive/project.tar.gz \| head` | the archive lists; made with `--xattrs --acls` (and `--selinux` on RHEL) |
| 4 | 4 | `cat /root/report.txt` | one line per UID ≥ 1000, correct format, sorted numerically |
| 5 | 4 | `lsattr /srv/project/app.conf` | the `i` attribute is set; `sudo rm` on it fails |
| 6 | 5 | `id dina; id eli; chage -l dina` | both in `engineering`, own primary groups, `Last password change: password must be changed` |
| 7 | 5 | `passwd -S carl; getent passwd carl; chage -l carl` | status `L`, nologin shell, expiry 30 days out, account still exists |
| 8 | 5 | `lsblk; parted /dev/vdb print` | GPT label, one partition spanning the disk, `lvm` flag set |
| 9 | 5 | `pvs; vgs; lvs; blkid \| grep lvproj` | `vgmock` exists, `lvproj` is 3G, type is `xfs` |
| 10 | 5 | `df -hT /srv/project; grep UUID /etc/fstab; ls /srv/project` | mounted by UUID from fstab, survived the reboot, the 40 files are there |
| 11 | 5 | `swapon --show; free -h` | 1G swap active from an LV, present in fstab |
| 12 | 6 | `ip -br a; ip r; resolvectl status` | correct address, gateway and both DNS servers, after reboot |
| 13 | 5 | `hostnamectl; getent hosts mock` | FQDN set, both names resolve from `/etc/hosts` |
| 14 | 5 | `firewall-cmd --list-all` or `ufw status verbose` | 80, 443 and ssh allowed, default inbound denied, permanent |
| 15 | 5 | `sshd -T \| grep -Ei 'permitrootlogin\|passwordauth'` | both `no`; you can still log in with a key |
| 16 | 4 | `sysctl net.ipv4.ip_forward` | `= 1` after the reboot, set from a file under `/etc/sysctl.d/` |
| 17 | 6 | `curl http://localhost; systemctl is-enabled httpd` | returns `mock ok`, service enabled and active |
| 18 | 7 | `systemctl list-timers mockwatch.timer; cat /var/log/mockwatch.log` | timer enabled with `Persistent=true`, log has at least one entry |
| 19 | 6 | `timedatectl; journalctl --disk-usage; journalctl --list-boots` | Tokyo, NTP synchronised, more than one boot listed, cap honoured |
| 20 | 6 | `ls -ld /srv/project` | mode shows `rws` on the group and `t` at the end, group is `engineering` |

```bash
# The whole mark scheme as one script you can run after the reboot
cat > /root/mark.sh <<'EOF'
#!/bin/bash
p() { printf '%-4s %-8s %s\n' "$1" "$2" "$3"; }
echo "--- post-reboot marking ---"
p 1  "$( [ -s /root/big.txt ] && echo PASS || echo FAIL )" "/root/big.txt"
p 2  "$( grep -rq new.example /srv/project && ls /srv/project/*.bak &>/dev/null \
        && echo PASS || echo FAIL )" "conf rewrite + backups"
p 3  "$( tar -tzf /opt/archive/project.tar.gz &>/dev/null && echo PASS || echo FAIL )" "archive"
p 4  "$( [ -s /root/report.txt ] && echo PASS || echo FAIL )" "user report"
p 5  "$( lsattr /srv/project/app.conf 2>/dev/null | grep -q 'i' && echo PASS || echo FAIL )" "immutable"
p 6  "$( id -nG dina 2>/dev/null | grep -qw engineering && echo PASS || echo FAIL )" "dina in engineering"
p 7  "$( passwd -S carl 2>/dev/null | awk '{print $2}' | grep -q '^L' && echo PASS || echo FAIL )" "carl locked"
p 8  "$( lsblk -no TYPE /dev/vdb1 &>/dev/null && echo PASS || echo FAIL )" "partition"
p 9  "$( lvs vgmock/lvproj &>/dev/null && echo PASS || echo FAIL )" "lvproj"
p 10 "$( findmnt -n /srv/project &>/dev/null && echo PASS || echo FAIL )" "mounted after reboot"
p 11 "$( swapon --show --noheadings | grep -q . && echo PASS || echo FAIL )" "swap"
p 12 "$( ip -br a | grep -q 192.168.80.25 && echo PASS || echo FAIL )" "static ip"
p 13 "$( hostname -f | grep -q mock.lab.local && echo PASS || echo FAIL )" "hostname"
p 14 "$( { firewall-cmd --list-ports 2>/dev/null; firewall-cmd --list-services 2>/dev/null; \
          ufw status 2>/dev/null; } | grep -qE 'http|80' && echo PASS || echo FAIL )" "firewall"
p 15 "$( sshd -T 2>/dev/null | grep -qi '^permitrootlogin no' && echo PASS || echo FAIL )" "sshd"
p 16 "$( [ "$(sysctl -n net.ipv4.ip_forward)" = 1 ] && echo PASS || echo FAIL )" "ip_forward"
p 17 "$( curl -s http://localhost | grep -q 'mock ok' && echo PASS || echo FAIL )" "web"
p 18 "$( systemctl is-enabled mockwatch.timer &>/dev/null && echo PASS || echo FAIL )" "timer"
p 19 "$( timedatectl | grep -q 'Asia/Tokyo' && echo PASS || echo FAIL )" "timezone"
p 20 "$( stat -c '%A %G' /srv/project | grep -q 'engineering' && echo PASS || echo FAIL )" "shared dir"
EOF
chmod +x /root/mark.sh
sudo /root/mark.sh
```

**The script is a coarse check.** It confirms the headline state but not every detail — for instance it does not verify that task 2 kept the backups' contents, or that task 12's DNS servers are both present. Mark those by hand against the table.

## What your score means

| Score | Reading |
| --- | --- |
| 85–100 | Comfortably past. Book the exam. |
| 67–84 | A pass, but thin. Find where the time went and redo those tasks. |
| 50–66 | Close. Usually a persistence or a verification problem, not knowledge. |
| under 50 | Work through the drill set again before attempting another mock. |

## The debrief, which matters more than the score

Answer these honestly:

1. **How many marks did you lose to things that did not survive the reboot?** If the answer is more than five, your problem is persistence, not Linux.
2. **Did you reboot with time to spare?** If you rebooted in the last five minutes, you got lucky.
3. **Which single task ate the most time, and did you cap it?**
4. **How many tasks did you verify with a different command than you configured with?**
5. **Did you read all twenty before starting?** Task 20 depends on the group created in task 6, and task 10 depends on tasks 8 and 9. If you did 10 before 8, you noticed.
6. **Did anything in the firewall or SSH task lock you out?** On the real exam that is unrecoverable for the remaining tasks on that host.

**Repeat the mock on a reverted snapshot within a week.** The second attempt should be at least fifteen points higher and twenty minutes faster. If it is not, the gap is knowledge, and the chapter to re-read is whichever domain you lost most marks in.
