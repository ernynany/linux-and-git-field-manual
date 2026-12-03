# systemd timers

## Two files, always

A timer needs a **`.service`** that does the work and a **`.timer`** that schedules it. They share a base name, which is how they find each other.

```bash
# The work
sudo tee /etc/systemd/system/backup.service >/dev/null <<'EOF'
[Unit]
Description=Nightly backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=backup
Nice=19
IOSchedulingClass=idle
EOF

# The schedule
sudo tee /etc/systemd/system/backup.timer >/dev/null <<'EOF'
[Unit]
Description=Run the nightly backup at 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
```

**Enable the `.timer`, never the `.service`.** Enabling the service would start it at boot; enabling the timer is what schedules it. This is the single most common timer mistake.

```bash
systemctl list-timers --all
systemctl status backup.timer
systemctl status backup.service
sudo systemctl start backup.service     # run it now, by hand
```

```
NEXT                        LEFT     LAST                        PASSED  UNIT          ACTIVATES
Tue 2026-12-02 02:00:00 CET 7h left  Mon 2026-12-01 02:00:12 CET 16h ago backup.timer  backup.service
```

`systemctl list-timers` is the `crontab -l` of the systemd world, and it shows both the next and the last run — which cron cannot.

## `OnCalendar=` syntax

```
DayOfWeek Year-Month-Day Hour:Minute:Second
```

Every field accepts `*` for any, a list (`1,15`), a range (`1..5`), or a repetition (`/2`).

| Expression | Runs |
| --- | --- |
| `*-*-* 02:00:00` | every day at 02:00 |
| `02:00` | the same, shorthand |
| `daily` | 00:00:00 every day |
| `hourly` | on the hour |
| `weekly` | Monday 00:00 |
| `monthly` | the 1st at 00:00 |
| `yearly` | 1 January 00:00 |
| `Mon *-*-* 09:00:00` | Mondays at 09:00 |
| `Mon,Thu *-*-* 11:15:00` | Mondays and Thursdays at 11:15 |
| `Mon..Fri 08:00` | weekdays at 08:00 |
| `*-*-01 00:00:00` | the first of every month |
| `*-01,07-01 00:00:00` | 1 January and 1 July |
| `*-*-* *:00/15:00` | every 15 minutes |
| `*-*-* 00/6:00:00` | every 6 hours, from midnight |
| `Sat *-*-1..7 10:00:00` | the first Saturday of each month |
| `2027-01-01 00:00:00` | once, on that date |

**Always test the expression before trusting it:**

```bash
systemd-analyze calendar '*-*-* 02:00:00'
systemd-analyze calendar 'Mon..Fri 08:30'
systemd-analyze calendar --iterations=5 '*-*-* *:00/15:00'
```

```
  Original form: Mon..Fri 08:30
Normalized form: Mon..Fri *-*-* 08:30:00
    Next elapse: Tue 2026-12-02 08:30:00 CET
       (in UTC): Tue 2026-12-02 07:30:00 UTC
       From now: 14h left
```

That `Next elapse` line turns a guess into a fact, and `--iterations=5` shows the next five so you can confirm an interval is what you meant.

## Other trigger types

| Directive | Fires |
| --- | --- |
| `OnCalendar=` | at wall-clock times |
| `OnBootSec=` | this long after boot |
| `OnStartupSec=` | this long after systemd started |
| `OnActiveSec=` | this long after the timer activated |
| `OnUnitActiveSec=` | this long after the service last ran |
| `OnUnitInactiveSec=` | this long after the service last stopped |

```ini
[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
```

That pair means "five minutes after boot, then every hour after each run finishes" — which is subtly better than `OnCalendar=hourly` for a job whose duration varies, because runs never overlap.

## The directives that matter

| Directive | Effect |
| --- | --- |
| `Persistent=true` | if the machine was off at the scheduled time, **run on next boot** |
| `RandomizedDelaySec=` | spread the start over this window — essential across a fleet |
| `AccuracySec=1us` | fire precisely; the default is 1 minute, batched for power saving |
| `Unit=` | activate a service with a different name |
| `WakeSystem=true` | wake the machine from suspend |
| `OnClockChange=`, `OnTimezoneChange=` | fire when the clock or zone changes |

**`Persistent=true` is what makes timers better than cron for maintenance.** A cron job scheduled for 02:00 on a laptop that was asleep simply never runs. A persistent timer runs it at the next boot.

**`RandomizedDelaySec=` matters when you have more than one machine.** Without it, every server in the estate starts its backup at exactly 02:00 and the storage array falls over.

## Timers versus cron

|  | cron | systemd timer |
| --- | --- | --- |
| Setup | one line | two files |
| Logging | mail, or whatever you redirect | the journal, automatically |
| Missed runs | lost | `Persistent=true` |
| Dependencies | none | `After=`, `Requires=` |
| Resource limits | none | every `[Service]` directive |
| Randomised start | hand-rolled `sleep $RANDOM` | `RandomizedDelaySec=` |
| Run it manually | copy the command out | `systemctl start foo.service` |
| See when it next runs | work it out yourself | `systemctl list-timers` |
| Portability | every Unix | systemd only |
| Per-user | `crontab -e` | `systemctl --user` |

Use a timer when the job needs logging, dependencies, resource limits or missed-run handling — which is most production jobs. Use cron for something trivial, or when the exam asks for cron specifically.

## Inspecting and debugging

```bash
systemctl list-timers --all
systemctl status backup.timer
systemctl cat backup.timer
systemd-analyze calendar '<expression>'

# What happened on the last run?
sudo journalctl -u backup.service
sudo journalctl -u backup.service --since today
sudo journalctl -u backup.service -o short-precise

# Run it now, without waiting
sudo systemctl start backup.service

# Is the timer actually enabled?
systemctl is-enabled backup.timer
systemctl is-active backup.timer
```

When a timer "does not run":

1. `systemctl is-enabled backup.timer` — enabled, not just the service?
2. `systemctl list-timers --all | grep backup` — is it listed, with a sane `NEXT`?
3. `systemd-analyze calendar '<your expression>'` — does it mean what you think?
4. `journalctl -u backup.service` — did it run and fail?
5. `systemctl cat backup.timer` — is `[Install] WantedBy=timers.target` present?

Step 5 catches a silent failure: without an `[Install]` section the timer is `static` and `enable` does nothing.

## Transient timers

For one-off work, no files needed:

```bash
sudo systemd-run --on-active=30min /usr/local/bin/cleanup.sh
sudo systemd-run --on-calendar='*-*-* 03:00:00' --unit=nightly /usr/local/bin/job.sh
sudo systemd-run --on-boot=10min /usr/local/bin/warmup.sh

systemctl list-timers
sudo systemctl stop run-r1234.timer     # cancel one
```

## User timers

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/sync.service <<'EOF'
[Service]
Type=oneshot
ExecStart=%h/bin/sync-notes.sh
EOF

cat > ~/.config/systemd/user/sync.timer <<'EOF'
[Timer]
OnCalendar=*-*-* *:00/30:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now sync.timer
systemctl --user list-timers

# Keep running when not logged in
sudo loginctl enable-linger "$USER"
```

## Exam traps

1. **Enabling the `.service` instead of the `.timer`.**
2. **No `[Install] WantedBy=timers.target`** — the timer cannot be enabled.
3. **Not testing with `systemd-analyze calendar`.**
4. **Forgetting `Persistent=true`** when the task says missed runs must still happen.
5. **A `Type=oneshot` service showing `inactive`** after a successful run — that is correct.
6. **`daemon-reload` not run** after creating the files.
7. **Checking the `.timer` log** for the job's output. The output is in the `.service` journal.
