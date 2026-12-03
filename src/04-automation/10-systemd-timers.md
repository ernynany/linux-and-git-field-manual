# systemd timers

Timers are systemd's replacement for cron. Distributions have been migrating to them for years — `logrotate`, `dnf-makecache`, `fstrim` and `man-db` all run from timers now, not cron.

## Why timers

|  | cron | systemd timer |
| --- | --- | --- |
| Logging | mail, or you redirect it | **the journal, automatically** |
| Dependencies | none | `After=`, `Requires=`, `Wants=` |
| Missed runs | anacron, separately | **`Persistent=true`** |
| Randomised start | no | **`RandomizedDelaySec=`** |
| Resource limits | no | full cgroup controls |
| Test before scheduling | no | **run the service by hand** |
| Timezone support | system only | **per timer** |
| Status | parse logs | `systemctl status`, `list-timers` |
| Simplicity | **one line** | two files |

**Use cron for a one-line job on a machine you administer by hand. Use a timer for anything that matters** — anything whose failure you need to notice, that depends on another service, or that must catch up after downtime.

## The two files

A timer needs a `.service` (what to run) and a `.timer` (when). **They must share a base name.**

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Nightly backup
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=backup
Group=backup
Nice=10
IOSchedulingClass=idle
StandardOutput=journal
StandardError=journal
TimeoutStartSec=3600
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Run the nightly backup at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=900
AccuracySec=1min
Unit=backup.service

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer       # enable the TIMER, not the service
systemctl list-timers backup.timer
```

**Enable the `.timer`, never the `.service`.** Enabling the service makes it run at every boot. The timer is what schedules it.

**`[Install] WantedBy=timers.target`** is what makes `systemctl enable` work. Without it, enabling fails.

**`Type=oneshot`** tells systemd the service runs to completion rather than staying alive, so it is not reported as failed when it exits.

## `OnCalendar` syntax

```
DayOfWeek Year-Month-Day Hour:Minute:Second
```

```ini
OnCalendar=*-*-* 02:00:00              # 02:00 every day
OnCalendar=daily                       # the same, shorthand
OnCalendar=Mon *-*-* 03:30:00          # 03:30 every Monday
OnCalendar=Mon,Wed,Fri *-*-* 09:00:00  # three days a week
OnCalendar=Mon..Fri *-*-* 09:00:00     # weekdays  (.. is a RANGE)
OnCalendar=*-*-01 00:00:00             # the 1st of every month
OnCalendar=*-01,07-01 00:00:00         # 1 January and 1 July
OnCalendar=*:0/15                      # every 15 minutes
OnCalendar=*:0/5                       # every 5 minutes
OnCalendar=hourly                      # on the hour
OnCalendar=*-*-* 09..17:00:00          # hourly from 09:00 to 17:00
OnCalendar=2026-12-25 00:00:00         # once, on a fixed date
```

| Shorthand | Expands to |
| --- | --- |
| `minutely` | `*-*-* *:*:00` |
| `hourly` | `*-*-* *:00:00` |
| `daily` | `*-*-* 00:00:00` |
| `weekly` | `Mon *-*-* 00:00:00` |
| `monthly` | `*-*-01 00:00:00` |
| `yearly` | `*-01-01 00:00:00` |
| `quarterly` | `*-01,04,07,10-01 00:00:00` |

**`..` is a range and `,` is a list**, the same distinction as cron's `-` and `,`.

```bash
# VERIFY the expression before you schedule it - this is the killer feature
systemd-analyze calendar "Mon..Fri *-*-* 09:00:00"
#   Original form: Mon..Fri *-*-* 09:00:00
#   Normalized form: Mon..Fri *-*-* 09:00:00
#   Next elapse: Tue 2026-12-02 09:00:00 CET
#   From now: 10h left

systemd-analyze calendar --iterations=5 "*:0/15"
systemd-analyze calendar "daily"
systemd-analyze timestamp "tomorrow"
```

`systemd-analyze calendar` has no equivalent in cron, and it removes all guesswork from a complicated schedule.

## Other timer triggers

```ini
[Timer]
OnBootSec=5min                 # 5 minutes after boot
OnStartupSec=10min             # 10 minutes after systemd started
OnActiveSec=1h                 # 1 hour after the timer is activated
OnUnitActiveSec=6h             # 6 hours after the service LAST RAN
OnUnitInactiveSec=30min        # 30 minutes after it last finished
```

```ini
# "Every 6 hours, starting 15 minutes after boot" - a common pattern
[Timer]
OnBootSec=15min
OnUnitActiveSec=6h
```

**`OnCalendar` is wall-clock; `OnUnitActiveSec` is relative to the last run.** If a job takes two hours, `OnCalendar=*:0/60` starts another every hour regardless, while `OnUnitActiveSec=1h` waits an hour after the previous one finished.

## The options that matter

| Option | Effect |
| --- | --- |
| **`Persistent=true`** | **run immediately at boot if the last run was missed** — this is anacron |
| `RandomizedDelaySec=900` | spread the start over 15 minutes — **essential on a fleet** |
| `AccuracySec=1us` | precise timing; the default is 1 minute for power saving |
| `WakeSystem=true` | wake the machine from suspend |
| `Unit=other.service` | run a differently named service |
| `OnFailure=alert@%n.service` | run something else when the job fails |

**`RandomizedDelaySec` solves the thundering herd.** A thousand machines with `OnCalendar=daily` all hit the package mirror at midnight; with a 1-hour random delay they do not.

## Managing timers

```bash
systemctl list-timers                      # active timers, next and last run
systemctl list-timers --all
systemctl list-timers backup.timer
#   NEXT                        LEFT     LAST                        PASSED  UNIT
#   Tue 2026-12-02 02:07:31 CET 3h 7min  Mon 2026-12-01 02:04:12 CET 20h ago backup.timer

systemctl status backup.timer
systemctl status backup.service            # the last run's result and output
sudo systemctl start backup.service        # RUN IT NOW, to test
sudo systemctl stop backup.timer
sudo systemctl disable --now backup.timer

journalctl -u backup.service               # everything it ever printed
journalctl -u backup.service -n 50 --no-pager
journalctl -u backup.service --since today
journalctl -u backup.service -p err        # errors only

systemd-analyze verify /etc/systemd/system/backup.{service,timer}
```

**`systemctl start backup.service` runs the job immediately.** Being able to test a scheduled job on demand, and then read its full output with `journalctl -u`, is the single biggest practical advantage over cron.

## User timers

A timer that runs as a user, with no root involved.

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/sync.service <<'EOF'
[Unit]
Description=Sync my files

[Service]
Type=oneshot
ExecStart=%h/bin/sync.sh
EOF

cat > ~/.config/systemd/user/sync.timer <<'EOF'
[Unit]
Description=Sync hourly

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now sync.timer
systemctl --user list-timers
journalctl --user -u sync.service

# Keep running when the user is not logged in
sudo loginctl enable-linger "$USER"
```

**Without `loginctl enable-linger`, a user timer stops when the user logs out.** `%h` expands to the user's home directory.

## Converting a cron job

| cron | `OnCalendar=` |
| --- | --- |
| `0 2 * * *` | `*-*-* 02:00:00` |
| `*/15 * * * *` | `*:0/15` |
| `30 3 * * 0` | `Sun *-*-* 03:30:00` |
| `0 9-17 * * 1-5` | `Mon..Fri *-*-* 09..17:00:00` |
| `15 0 1 * *` | `*-*-01 00:15:00` |
| `@reboot` | `OnBootSec=1min` |
| `@daily` + anacron | `OnCalendar=daily` + `Persistent=true` |

## A complete worked task

"Replace a cron job that runs `/usr/local/bin/cleanup.sh` nightly at 23:00 with a systemd timer that catches up on missed runs and alerts on failure."

```bash
# 1. The service
sudo tee /etc/systemd/system/cleanup.service >/dev/null <<'EOF'
[Unit]
Description=Nightly cleanup
OnFailure=status-email@%n.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/cleanup.sh
Nice=19
IOSchedulingClass=idle
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/var/log /var/tmp
TimeoutStartSec=1800
EOF

# 2. The timer
sudo tee /etc/systemd/system/cleanup.timer >/dev/null <<'EOF'
[Unit]
Description=Run cleanup nightly at 23:00

[Timer]
OnCalendar=*-*-* 23:00:00
Persistent=true
RandomizedDelaySec=600

[Install]
WantedBy=timers.target
EOF

# 3. Validate BEFORE enabling
sudo systemd-analyze verify /etc/systemd/system/cleanup.service
systemd-analyze calendar "*-*-* 23:00:00"

# 4. Test the job itself
sudo systemctl daemon-reload
sudo systemctl start cleanup.service
sudo systemctl status cleanup.service
sudo journalctl -u cleanup.service -n 30 --no-pager

# 5. Only now, schedule it
sudo systemctl enable --now cleanup.timer
systemctl list-timers cleanup.timer

# 6. Remove the old cron job
sudo crontab -l | grep -v cleanup.sh | sudo crontab -
```

Step 4 before step 5 is the discipline that cron does not offer: prove the job works, then schedule it.

## Failure notification

```ini
# /etc/systemd/system/status-email@.service - a reusable failure handler
[Unit]
Description=Report the failure of %i

[Service]
Type=oneshot
ExecStart=/usr/local/bin/notify-failure.sh %i
```

```bash
#!/usr/bin/env bash
# /usr/local/bin/notify-failure.sh
unit="$1"
{
  echo "Unit $unit failed on $(hostname -f) at $(date -Is)"
  echo
  systemctl status --full "$unit" --no-pager
  echo
  journalctl -u "$unit" -n 50 --no-pager
} | mail -s "FAILED: $unit on $(hostname -s)" ops@example.com
```

Any unit can then reference it with `OnFailure=status-email@%n.service`. **cron has no equivalent** — you would have to build failure detection into every script.

## Troubleshooting

```bash
systemctl list-timers --all | grep mytimer
systemctl status mytimer.timer mytimer.service
sudo journalctl -u mytimer.service --since "1 day ago"
sudo systemd-analyze verify /etc/systemd/system/mytimer.*
systemd-analyze calendar "<your OnCalendar line>"
sudo systemctl daemon-reload
```

| Symptom | Cause |
| --- | --- |
| Timer not listed | not enabled, or `daemon-reload` not run |
| `Failed to enable` | no `[Install] WantedBy=timers.target` |
| Service runs at boot as well | you enabled the `.service` too |
| Never fires | the `OnCalendar` expression never matches — check with `systemd-analyze` |
| Missed runs not caught up | `Persistent=true` missing |
| Service reported failed on success | `Type=oneshot` missing |
| Names do not match | the `.timer` and `.service` must share a base name, or use `Unit=` |

## Exam traps

1. **Enabling the `.service` instead of the `.timer`.**
2. **Missing `[Install] WantedBy=timers.target`.**
3. **Forgetting `systemctl daemon-reload`** after creating or editing the files.
4. **Mismatched base names** between the timer and service.
5. **Omitting `Type=oneshot`.**
6. **Omitting `Persistent=true`** when the task says "catch up on missed runs".
7. **`,` where `..` was meant** in an `OnCalendar` range.
8. **Not testing with `systemctl start <service>`** before enabling the timer.
