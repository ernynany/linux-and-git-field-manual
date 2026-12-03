# Troubleshooting and self-test

## The first five commands on any sick system

```bash
systemctl --failed                       # what is broken
journalctl -p err -b --no-pager | tail   # what it said
systemd-analyze blame | head             # what is slow
df -h; df -i                             # is a disk or inode table full
free -h                                  # is memory exhausted
```

Those five take twenty seconds and identify the cause most of the time.

## "The service will not start"

```bash
systemctl status myapp -l --no-pager     # the Process= line gives the exit code
sudo journalctl -xeu myapp               # -x explains, -e jumps to the end
systemctl cat myapp                      # is the unit what you think?
systemd-analyze verify /etc/systemd/system/myapp.service
systemctl is-enabled myapp               # masked?

# Run it by hand, as its own user - this is the step that finds the answer
systemctl show myapp -p ExecStart -p User -p WorkingDirectory
sudo -u appuser /usr/local/bin/myapp --config /etc/myapp.conf

# Is something else on the port?
sudo ss -tulpn | grep ':8080'

# RHEL: is SELinux denying it?
sudo ausearch -m AVC -ts recent
sudo journalctl -t setroubleshoot --since '10 min ago'
```

| Message | Means |
| --- | --- |
| `status=203/EXEC` | the binary does not exist, is not executable, or has a bad shebang |
| `status=200/CHDIR` | `WorkingDirectory=` does not exist |
| `status=217/USER` | the `User=` account does not exist |
| `status=1/FAILURE` | the program itself exited non-zero — read its own output |
| `Start request repeated too quickly` | rate-limited after repeated failures |
| `Unit is masked` | `systemctl unmask` |
| `Failed to determine user credentials` | `User=` is wrong |
| timeout after 90 seconds | wrong `Type=` — usually `forking` where `simple` was needed |

## "It worked before the reboot"

Almost always a missing persistence step:

```bash
systemctl is-enabled myapp               # was it only started, never enabled?
grep myfs /etc/fstab                     # was the mount only mounted?
sudo firewall-cmd --list-all --permanent # was the rule only runtime?
grep -r net.ipv4 /etc/sysctl.d/          # was the sysctl only -w?
sudo getenforce                          # was SELinux only setenforce 0?
systemctl get-default                    # was the target only isolated?
```

That list is the persistence checklist for the whole manual. Run it mentally at the end of every task.

## "The boot hangs"

```bash
# Watch it happen: remove 'quiet' and 'rhgb' at the GRUB menu, add
systemd.log_level=debug systemd.log_target=console

# Afterwards
journalctl -b -1 -p err                  # the failed boot
systemctl list-jobs                      # anything stuck in a queue
systemd-analyze critical-chain
systemctl --failed

# Skip the offending unit for one boot
systemd.mask=problem.service
```

A "start job is running for..." message with a 90-second or 1m30s countdown is nearly always a filesystem in `/etc/fstab` whose device is absent. Add `nofail` to it.

## "A cron job does not run"

```bash
crontab -l                               # is it there?
systemctl status crond                   # is cron running?
sudo journalctl -u crond --since today   # did cron try?
sudo grep CRON /var/log/cron             # RHEL
sudo grep CRON /var/log/syslog           # Debian

# Reproduce cron's environment
env -i /bin/sh -c '/path/to/script.sh'

# The usual suspects, in order
# 1. no absolute paths     2. unescaped %     3. output not redirected
# 4. script not executable 5. missing user field in /etc/cron.d/
# 6. a file extension in /etc/cron.daily/
```

## "The disk is full"

```bash
df -h                                    # which filesystem
df -i                                    # or is it inodes
du -xsh /* 2>/dev/null | sort -h | tail  # where
du -xsh /var/* | sort -h | tail
journalctl --disk-usage
sudo lsof +L1                            # deleted but still open

# Emergency relief, in this order
sudo truncate -s 0 /var/log/huge.log     # not rm
sudo journalctl --vacuum-size=200M
sudo find /var/log -name '*.gz' -mtime +30 -delete
sudo dnf clean all          # or: sudo apt clean
sudo rm -rf /var/cache/dnf/*
```

## Self-test

If you can do all of these from memory, the chapter is done.

1. Reset the root password on RHEL using `rd.break`, including the SELinux step, and prove you can log in afterwards.
2. Change the default boot target to `multi-user`, reboot, and verify.
3. Deploy a Python script at `/opt/app.py` as a service called `inventory`, running as a non-root user, restarting on failure, enabled at boot. Verify after a reboot.
4. Add a kernel parameter permanently on both families, and prove it with `/proc/cmdline`.
5. Schedule a backup at 02:00 daily that still runs if the machine was off, using a systemd timer. Then do the same with cron and explain the difference.
6. Write a cron job that runs at 11:15 on Mondays and Thursdays, writing a timestamped file. Explain why the timestamp needs `\%`.
7. Make the journal persistent, limit it to 500 MB, and show the previous boot's errors.
8. Break `/etc/fstab` with a wrong UUID, reboot into emergency mode, and repair it.
9. Rotate `/var/log/myapp.log` daily, keeping 14 compressed copies, reloading the service afterwards. Test with `logrotate -d`.
10. Find the three slowest units at boot and the one actually delaying it.

Answers to the trickier ones:

```bash
# 4
sudo grubby --update-kernel=ALL --args="audit=1"        # RHEL
sudo sed -i 's/^GRUB_CMDLINE_LINUX="/&audit=1 /' /etc/default/grub && \
  sudo update-grub                                       # Debian
# verify after reboot:
cat /proc/cmdline

# 5 - timer
# backup.service: Type=oneshot, ExecStart=/usr/local/bin/backup.sh
# backup.timer:   OnCalendar=*-*-* 02:00:00 / Persistent=true / WantedBy=timers.target
sudo systemctl enable --now backup.timer
systemctl list-timers backup.timer

# 6
crontab -e
# 15 11 * * 1,4 /usr/local/bin/report.sh > /var/log/report-$(date +\%F).log 2>&1
#       the \% is required: an unescaped % means newline in a crontab

# 7
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=500M\n' | \
  sudo tee /etc/systemd/journald.conf.d/persist.conf
sudo systemctl restart systemd-journald
journalctl -b -1 -p err

# 10
systemd-analyze blame | head -3
systemd-analyze critical-chain
```

## Exam traps for the whole chapter

1. `start` without `enable`.
2. No `daemon-reload` after editing a unit by hand.
3. Wrong `Type=` in a service unit.
4. Enabling the `.service` instead of the `.timer`.
5. Unescaped `%` in a crontab.
6. Missing user field in `/etc/cron.d/`.
7. A file extension in `/etc/cron.daily/`.
8. Editing `grub.cfg` instead of `/etc/default/grub`, or forgetting to regenerate.
9. Forgetting `touch /.autorelabel` after a RHEL password reset.
10. Not running `mount -a` after editing `/etc/fstab`.
11. `isolate` where `set-default` was required.
12. Never rebooting to verify.
