# Performance and recovery self-test

Twenty tasks. Do them on a scratch VM you can afford to break, then check your answer against the key. **The recovery tasks are the ones to repeat until they are muscle memory.**

## Tasks

1. Report the system's load averages and say whether a load of 3.0 is a problem on this machine. Show the command that justifies the answer.
2. Find the process using the most CPU time since boot (not the most right now).
3. A process is using 40% CPU. Show which of its threads is responsible.
4. Report how much memory is genuinely available for new work, and explain why `free -h` "used" is not that number.
5. Show the ten processes using the most resident memory, sorted.
6. Determine whether this machine has swapped at all since boot, and how much it is swapping now.
7. Find which disk is busiest and what its average request latency is.
8. Identify which process is generating the most disk writes.
9. Measure the sequential write throughput of `/var` without destroying any data.
10. Show every listening TCP socket with the process that owns it.
11. Cap a user's web service at 50% of one CPU and 512M of memory, persistently.
12. Apply the `throughput-performance` tuned profile and prove it took effect.
13. Set `vm.swappiness` to 10 permanently and verify after a reboot.
14. Write an `rsync` backup of `/etc` to `/backup` that keeps 7 daily rotations with hard links.
15. Create a systemd timer that runs that backup at 02:15 daily and survives a missed window.
16. Reset the root password on a machine whose password you do not know, leaving SELinux correct.
17. Boot the machine into `rescue.target` without editing any file on disk.
18. Someone has added a line to `/etc/fstab` referencing a nonexistent UUID. Recover from the resulting boot failure and make the same mistake harmless in future.
19. Rebuild the initramfs for every installed kernel and confirm a named driver is inside the current one.
20. From rescue media, chroot into the installed system and regenerate the GRUB configuration.

## Answer key

```bash
# 1
uptime
cat /proc/loadavg
nproc                        # load 3.0 on 8 CPUs is fine; on 2 CPUs it is not
#   The threshold is the CPU count. Load is runnable + uninterruptible tasks,
#   so high load with idle CPUs means I/O or D-state waits, not CPU shortage.

# 2
ps -eo pid,comm,time --sort=-time | head
#   TIME is cumulative CPU; top's %CPU is instantaneous.

# 3
top -H -p <pid>
ps -L -p <pid> -o pid,tid,pcpu,comm --sort=-pcpu

# 4
free -h
#   The 'available' column. 'used' excludes cache but 'free' is not the
#   headroom either: reclaimable page cache counts as available.
grep MemAvailable /proc/meminfo

# 5
ps -eo pid,user,rss,comm --sort=-rss | head -11
top -o %MEM

# 6
grep -E 'pswpin|pswpout' /proc/vmstat     # nonzero = it has swapped
vmstat 1 5                                # si/so columns = now
swapon --show

# 7
iostat -xz 2 3
#   %util for busy; r_await / w_await for latency. On RHEL: dnf install sysstat

# 8
pidstat -d 2 3
iotop -oPa                     # -o only active, -a accumulated

# 9
dd if=/dev/zero of=/var/testfile bs=1M count=1024 oflag=direct conv=fdatasync
rm -f /var/testfile
#   oflag=direct bypasses the page cache; without it you measure RAM.
fio --name=w --filename=/var/fiotest --rw=write --bs=1M --size=1G --direct=1
rm -f /var/fiotest

# 10
ss -tlnp
ss -tulnp                      # add UDP

# 11
sudo systemctl set-property webapp.service CPUQuota=50% MemoryMax=512M
#   or, as a drop-in:
sudo systemctl edit webapp.service
#     [Service]
#     CPUQuota=50%
#     MemoryMax=512M
sudo systemctl daemon-reload && sudo systemctl restart webapp
systemctl show webapp.service -p CPUQuota -p MemoryMax
systemd-cgtop

# 12
sudo dnf install -y tuned      # Debian/Ubuntu: sudo apt install tuned
sudo systemctl enable --now tuned
sudo tuned-adm profile throughput-performance
tuned-adm active
tuned-adm verify

# 13
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
sysctl vm.swappiness
cat /proc/sys/vm/swappiness
#   NOT 'sysctl -w', which is lost at reboot.

# 14
sudo mkdir -p /backup
sudo rsync -aAXH --numeric-ids --delete \
     --link-dest=/backup/daily.1 \
     /etc/ /backup/daily.0/
#   Rotation, oldest first:
sudo rm -rf /backup/daily.7
for i in 6 5 4 3 2 1 0; do
  [ -d /backup/daily.$i ] && sudo mv /backup/daily.$i /backup/daily.$((i+1))
done

# 15
sudo tee /etc/systemd/system/backup.service <<'EOF'
[Unit]
Description=Daily /etc backup

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/backup.sh
EOF

sudo tee /etc/systemd/system/backup.timer <<'EOF'
[Unit]
Description=Run the daily backup at 02:15

[Timer]
OnCalendar=*-*-* 02:15:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers backup.timer
sudo systemctl start backup.service        # test it NOW, do not wait for 02:15
journalctl -u backup.service -n 30
#   Persistent=true is what makes a missed window run on the next boot.

# 16
#   GRUB: press e, append to the linux line:   rd.break enforcing=0
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
exit
exit
#   then, once booted:
restorecon -v /etc/shadow
setenforce 1
getenforce

# 17
#   GRUB: press e, append:   systemd.unit=rescue.target
#   Ctrl-X. Nothing on disk changes; the next boot is normal.
#   From a running system the equivalent is:  systemctl rescue

# 18
#   Boot stops in emergency mode.
mount -o remount,rw /
journalctl -xb | grep -i -A5 'dependency failed'
blkid                                      # the real UUIDs
vi /etc/fstab                              # fix or comment the bad line
findmnt --verify
systemctl daemon-reload
mount -a                                   # MUST be silent
systemctl reboot
#   Harmless in future: add nofail to every non-essential mount
#     UUID=...  /data  xfs  defaults,nofail,x-systemd.device-timeout=10  0 0

# 19
sudo dracut -f --regenerate-all
lsinitrd /boot/initramfs-$(uname -r).img | grep -i virtio
#   Debian/Ubuntu:  sudo update-initramfs -u -k all

# 20
#   Boot the install ISO -> Troubleshooting -> Rescue a system
chroot /mnt/sysimage
grub2-mkconfig -o /boot/grub2/grub.cfg            # BIOS
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg   # UEFI (RHEL)
#   If the rescue environment did not mount it for you:
vgchange -ay
mount /dev/vg/root /mnt/sysimage
mount /dev/sda1 /mnt/sysimage/boot
for d in /dev /proc /sys /run; do mount --bind $d /mnt/sysimage$d; done
chroot /mnt/sysimage
```

## Scoring

| Score | Reading |
| --- | --- |
| 18–20 | Ready. Rehearse 16 and 18 once a month so they stay automatic. |
| 13–17 | Solid. Re-read the sections behind the tasks you missed. |
| 8–12 | Work through the chapter again with a VM open beside it. |
| under 8 | Start with methodology, then recovery. Those two carry the most marks. |

**If you got 16 and 18 wrong, treat that as a failing score regardless of the total.** They are the two tasks most likely to appear, and both are pure procedure — nothing to reason out, only to have practised.
