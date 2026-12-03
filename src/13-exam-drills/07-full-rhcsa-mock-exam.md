# Full RHCSA mock exam

**Three hours. Twenty tasks. 300 marks. Pass is 210.**

RHEL, Rocky, Alma or CentOS Stream 9 or 10, freshly installed, minimal, with **two spare disks** and SELinux enforcing. If you have a second machine, call it `server2` and use it for the NFS tasks; if not, skip tasks 15 and 16 and mark out of 270 (pass 189).

**Set a timer. Do not look at the mark scheme. Reboot before marking.**

## Setting up the machine

```bash
# Snapshot first so the mock can be repeated
sudo virsh snapshot-create-as rhcsa-lab mock-clean "before the mock"

# Seed the starting state
sudo useradd -m frank
sudo mkdir -p /srv/finance /web/pages /opt/data
sudo bash -c 'echo confidential > /srv/finance/report.txt'
sudo chmod 640 /srv/finance/report.txt
sudo bash -c 'for i in $(seq 1 25); do
  dd if=/dev/urandom of=/opt/data/f$i bs=1M count=2 status=none
done'
sudo chown frank:frank /opt/data/f1 /opt/data/f2 /opt/data/f3

# Then, deliberately, forget the root password:
#   change it to something random you do not write down, and reboot.
#   Task 1 is to get back in.
sudo bash -c 'openssl rand -base64 18 | passwd --stdin root'
sudo reboot
```

**Task 1 is unrecoverable if you cannot do the password reset.** That is the point of putting it first.

## The paper

**Boot, access and essential tools**

1. *(20)* You do not know the root password. Regain root access, set it to `RedHat2026!`, and leave SELinux correct and enforcing.
2. *(10)* Make the system boot to `multi-user.target` by default. Show the command that would boot it once into `rescue.target` without changing anything on disk.
3. *(10)* Produce `/root/frank-files.txt` listing every file on the system owned by `frank`, one absolute path per line, excluding `/proc`, `/sys` and other virtual filesystems.
4. *(10)* Create `/root/opt-backup.tar.gz` from `/opt/data`, preserving SELinux contexts, ACLs and extended attributes.

**Scripting**

5. *(15)* Write `/usr/local/bin/diskreport.sh`. With no argument it prints every mounted filesystem over 70% full as `mountpoint percentage`. With `-q` it prints nothing and exits 1 if any filesystem is over 70%, 0 otherwise. With anything else it prints a usage line to stderr and exits 2.

**Users, groups and access**

6. *(15)* Create the group `finance` and the users `gina` and `hugo` with it as a supplementary group. `gina`'s password must expire in 45 days with a 5-day warning; `hugo`'s account must expire on the last day of next June.
7. *(10)* Members of `finance` may run `/usr/bin/dnf` and `/usr/sbin/lvs` as root without a password, and nothing else.
8. *(15)* Give `frank` read and write access to `/srv/finance/report.txt` via an ACL without changing its owner, group or mode. Every new file created in `/srv/finance` must grant `frank` the same access automatically.

**Storage**

9. *(15)* On the first spare disk, create a GPT label and two partitions: one of 4G flagged for LVM, the rest as a second partition also flagged for LVM.
10. *(15)* Create the volume group `vgmock` with an **8M** extent size from the first partition, and a 2G logical volume `lvweb` formatted `xfs`.
11. *(15)* Extend `vgmock` with the second partition and grow `lvweb` to 5G, filesystem included, online.
12. *(15)* Mount `lvweb` at `/web/pages` persistently by UUID. The web server must be able to serve from it with SELinux enforcing.
13. *(10)* Add 1G of swap from a logical volume in `vgmock`, persistent, with priority 5.
14. *(10)* Create a 1G `ext4` filesystem on the second spare disk, mount it at `/opt/reports` persistently, and set it so a filesystem check runs on it at boot.
15. *(10)* Mount `server2:/exports/data` at `/mnt/remote` persistently, without the boot failing if `server2` is unreachable.
16. *(10)* Configure autofs so `/net/home/<user>` mounts `server2:/exports/home/<user>` on demand, with a 90-second idle timeout.

**Deploy, configure, maintain**

17. *(20)* `httpd` must serve `/web/pages/index.html` containing `rhcsa mock` on **port 8299**, reachable from another host, with SELinux enforcing. Enabled at boot.
18. *(15)* Schedule `/usr/local/bin/diskreport.sh` to run as `gina` at 06:20 every Monday and Thursday, appending its output to `/var/log/diskreport.log`. Use either cron or a systemd timer, and make the log file writable by `gina`.
19. *(15)* Set the time zone to `Pacific/Auckland`, synchronise the clock using chrony against `0.pool.ntp.org` and `1.pool.ntp.org`, and make the journal persistent with a 400M cap.
20. *(15)* Apply the `throughput-performance` tuned profile, set `vm.swappiness` to 20 permanently, and limit `httpd.service` to 40% of one CPU.

*Total: 300 marks.*

## Mark scheme

**Reboot first.** Then check each one on the rebooted system.

| # | Marks | The check | Full marks if |
| --- | --- | --- | --- |
| 1 | 20 | `su - root`; `getenforce`; `ls -Z /etc/shadow` | root password works, `Enforcing`, context is `shadow_t` |
| 2 | 10 | `systemctl get-default` | `multi-user.target`; the rescue answer is `systemd.unit=rescue.target` on the GRUB linux line |
| 3 | 10 | `wc -l /root/frank-files.txt; head /root/frank-files.txt` | lists `/opt/data/f1`–`f3` and frank's home, no `/proc` noise |
| 4 | 10 | `tar -tzf /root/opt-backup.tar.gz \| head` | archive lists; built with `--selinux --acls --xattrs` |
| 5 | 15 | run all three forms, check `$?` each time | correct output, exit 1/0 for `-q`, usage to stderr and exit 2 otherwise |
| 6 | 15 | `id gina; id hugo; chage -l gina; chage -l hugo` | both in `finance`, 45/5 on gina, correct expiry date on hugo |
| 7 | 10 | `sudo -l -U gina` | exactly those two commands, `NOPASSWD`, nothing else |
| 8 | 15 | `getfacl /srv/finance/report.txt`; create a new file and re-check | `user:frank:rw-` present, default ACL on the directory, mode bits unchanged |
| 9 | 15 | `parted /dev/vdb print` | GPT, two partitions, both with the `lvm` flag |
| 10 | 15 | `vgdisplay vgmock \| grep 'PE Size'; lvs; blkid` | PE Size `8.00 MiB`, `lvweb` present, type `xfs` |
| 11 | 15 | `vgs; lvs; df -h /web/pages` | VG has both PVs, LV is 5G, **and `df` shows 5G** |
| 12 | 15 | `df -hT /web/pages; grep UUID /etc/fstab; ls -Zd /web/pages` | mounted by UUID after reboot, context `httpd_sys_content_t` |
| 13 | 10 | `swapon --show` | 1G from an LV, `PRIO` 5, in fstab |
| 14 | 10 | `findmnt /opt/reports; grep reports /etc/fstab; tune2fs -l <dev> \| grep -i check` | ext4 mounted after reboot, fstab pass field is `2` |
| 15 | 10 | `findmnt /mnt/remote; grep remote /etc/fstab` | mounted, options include `_netdev` and `nofail` |
| 16 | 10 | `ls /net/home/gina; mount \| grep autofs` | mounts on access, master file ends `.autofs`, timeout 90 |
| 17 | 20 | `curl http://localhost:8299`; `semanage port -l \| grep 8299`; `firewall-cmd --list-all`; `getenforce` | returns `rhcsa mock`, port labelled `http_port_t`, 8299 open, Enforcing, enabled at boot |
| 18 | 15 | `crontab -l -u gina` or `systemctl list-timers`; `ls -l /var/log/diskreport.log` | schedule correct (Mon and Thu 06:20), log writable by gina |
| 19 | 15 | `timedatectl; chronyc sources -v; journalctl --list-boots; journalctl --disk-usage` | Auckland, both servers listed, one selected `^*`, several boots listed |
| 20 | 15 | `tuned-adm active; sysctl vm.swappiness; systemctl show httpd -p CPUQuota` | `throughput-performance`, `20`, `CPUQuotaPerSecUSec=400ms` |

```bash
# A rough self-marker to run after the reboot
cat > /root/mark-rhcsa.sh <<'EOF'
#!/bin/bash
tot=0
ck() { # ck <marks> <label> <command...>
  local m=$1 lab=$2; shift 2
  if "$@" &>/dev/null; then tot=$((tot+m)); printf '%3d/%-3d  PASS  %s\n' "$m" "$m" "$lab"
  else printf '%3d/%-3d  FAIL  %s\n' 0 "$m" "$lab"; fi
}
ck 10 "default target"   bash -c '[ "$(systemctl get-default)" = multi-user.target ]'
ck 10 "frank file list"  test -s /root/frank-files.txt
ck 10 "opt archive"      tar -tzf /root/opt-backup.tar.gz
ck 15 "diskreport.sh"    test -x /usr/local/bin/diskreport.sh
ck 15 "users+aging"      bash -c 'id -nG gina | grep -qw finance && id -nG hugo | grep -qw finance'
ck 10 "sudoers"          bash -c 'sudo -l -U gina 2>/dev/null | grep -q /usr/bin/dnf'
ck 15 "acl"              bash -c 'getfacl -c /srv/finance/report.txt 2>/dev/null | grep -q "user:frank:rw"'
ck 15 "partitions"       bash -c 'lsblk -no NAME /dev/vdb | grep -q vdb2'
ck 15 "vg extent size"   bash -c 'vgdisplay vgmock 2>/dev/null | grep -q "8.00 MiB"'
ck 15 "lv grown"         bash -c '[ "$(lvs --noheadings -o lv_size --units g vgmock/lvweb | tr -d " g")" \> "4" ]'
ck 15 "web mount"        bash -c 'findmnt -n /web/pages && ls -Zd /web/pages | grep -q httpd_sys_content_t'
ck 10 "swap prio"        bash -c 'swapon --show=NAME,PRIO --noheadings | grep -q " *5"'
ck 10 "ext4 reports"     findmnt -n /opt/reports
ck 20 "httpd 8299"       bash -c 'curl -s http://localhost:8299 | grep -q "rhcsa mock" && [ "$(getenforce)" = Enforcing ]'
ck 15 "schedule"         bash -c 'crontab -l -u gina 2>/dev/null | grep -q diskreport || systemctl list-timers --all | grep -q diskreport'
ck 15 "time+journal"     bash -c 'timedatectl | grep -q Pacific/Auckland && [ "$(journalctl --list-boots | wc -l)" -gt 1 ]'
ck 15 "tuned+sysctl"     bash -c 'tuned-adm active | grep -q throughput-performance && [ "$(sysctl -n vm.swappiness)" = 20 ]'
echo "-----"
echo "scored $tot of 265 automatically (tasks 1, 15 and 16 are marked by hand)"
EOF
chmod +x /root/mark-rhcsa.sh
sudo /root/mark-rhcsa.sh
```

## What your score means

| Score (of 300) | Reading |
| --- | --- |
| 255–300 | Comfortable. Book it. |
| 210–254 | A pass. Find the lost marks and close them before exam day. |
| 150–209 | Close, and almost always persistence or SELinux. Redo those tasks. |
| under 150 | Go back to the RHCSA drill set and the Storage and Security chapters. |

## Where the marks usually go

From the shape of this paper, these are the five highest-value things to get right:

|  | Marks at stake | Why it is lost |
| --- | --- | --- |
| Task 1, root reset | 20 | Never practised; or `enforcing=0` forgotten |
| Task 17, the full service build | 20 | One of the four gates missed — config, SELinux port, context, firewall |
| Tasks 9–14, storage | 75 | `lvextend` without `-r`; `mount -a` not run; `restorecon` not run after mounting |
| Tasks 12 and 17, SELinux | 35 | A new filesystem mounted over a labelled directory and never relabelled |
| Everything, after the reboot | all of it | configured at runtime, never persisted |

**Storage is a quarter of this paper and it is the part most improved by repetition.** If you do nothing else between now and the exam, build and destroy a volume group ten times.

## The debrief

1. **Did task 1 cost you more than ten minutes?** It should take four. Rehearse it until it does.
2. **How many marks did the reboot cost you?** That number is your persistence discipline, measured.
3. **Did you run `restorecon -Rv` after mounting a filesystem over a directory?** Tasks 12 and 17 both depend on it.
4. **Did you check `getenforce` at the end?** A permissive system fails both SELinux tasks.
5. **Did you grow the filesystem, or only the logical volume?** `df`, not `lvs`, is the proof.
6. **Did you verify task 17 from another host, or only from `localhost`?** `localhost` bypasses the firewall entirely, so it proves nothing about task 17's firewall half.
7. **Which three tasks would you do differently with the time again?**

**Revert the snapshot and repeat within a week.** Three sittings of this paper, each from a clean snapshot, is worth more than thirty hours of reading.
