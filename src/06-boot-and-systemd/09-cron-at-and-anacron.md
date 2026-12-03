# cron, at and anacron

## Three words that are not the same thing

| Term | Is |
| --- | --- |
| **cron** | the **daemon** — a long-running process that wakes every minute and runs whatever is due |
| **cron job** | **one scheduled task**: a single line consisting of a schedule and a command |
| **crontab** | both the **table file** that holds a user's cron jobs, and the **command** that manages it |

So: cron runs your cron jobs, which are stored in a crontab, which you edit with `crontab -e`. A crontab holds many cron jobs; a cron job never holds a crontab.

```bash
# The daemon
systemctl status crond        # RHEL  (package: cronie)
systemctl status cron         # Debian/Ubuntu  (package: cron)
```

## The five time fields

```
*  *  *  *  *   command
│  │  │  │  │
│  │  │  │  └─ day of week   0-7   (0 and 7 are both Sunday; names: sun,mon,...)
│  │  │  └──── month         1-12  (names: jan,feb,...)
│  │  └─────── day of month  1-31
│  └────────── hour          0-23
└───────────── minute        0-59
```

Each field accepts:

| Form | Means |
| --- | --- |
| `*` | every value |
| `5` | exactly 5 |
| `1,15,30` | a **list** of exact values |
| `1-5` | a **range**, inclusive |
| `*/15` | a **step** — every 15th value from the start of the range |
| `0-30/5` | a step within a range |
| `mon`, `jan` | three-letter names, in the day-of-week and month fields |

Worked examples:

| Line | Runs |
| --- | --- |
| `0 2 * * *` | every day at 02:00 |
| `*/15 * * * *` | every 15 minutes |
| `0 */4 * * *` | every 4 hours, on the hour |
| `30 3 * * 0` | Sundays at 03:30 |
| `0 9 * * 1-5` | weekdays at 09:00 |
| `15 11 * * 1,4` | **11:15 on Mondays and Thursdays** |
| `0 0 1 * *` | the 1st of every month, midnight |
| `0 0 1 1 *` | 1 January, midnight |
| `5 0 * * *` | every day at 00:05 |
| `0 8-18/2 * * 1-5` | weekdays, every 2 hours from 08:00 to 18:00 |

**The `1,4` form is a list of exact values, not a range.** `* * * * 1,4` means Monday **and** Thursday — two days a week, not Monday through Thursday. A range would be written `1-4`.

**The day-of-week/day-of-month trap.** When *both* field 3 and field 5 are restricted (neither is `*`), cron runs the job when **either** matches — an OR, not an AND:

```
0 0 13 * 5     # runs on the 13th of every month, AND on every Friday
0 0 * * 5      # Fridays only
0 0 13 * *     # the 13th only
```

This surprises almost everyone the first time.

Shorthand strings:

| String | Equivalent |
| --- | --- |
| `@reboot` | once, when cron starts after boot |
| `@yearly`, `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily`, `@midnight` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |

## User crontabs

```bash
crontab -e                 # edit yours - ALWAYS use this, never edit the file
crontab -l                 # list yours
crontab -r                 # DELETE yours entirely - no confirmation
crontab -i -r              # delete, but ask first
crontab myfile             # replace yours from a file

sudo crontab -u alice -e   # edit alice's
sudo crontab -u alice -l
```

**`crontab -r` deletes everything with no prompt**, and `-r` sits next to `-e` on the keyboard. Use `crontab -i -r`, or alias it. Back up first:

```bash
crontab -l > ~/crontab-$(date +%F).bak
```

User crontabs live in `/var/spool/cron/` (RHEL) or `/var/spool/cron/crontabs/` (Debian). **Do not edit them directly** — `crontab -e` validates the syntax and signals the daemon; a hand-edited file may be ignored entirely.

## System crontabs — the extra field

`/etc/crontab` and files in `/etc/cron.d/` have a **sixth field: the user to run as**.

```bash
sudo vim /etc/cron.d/backup
```

```
# m  h  dom mon dow  user     command
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=admin@example.com

0    2  *   *   *    root     /usr/local/bin/backup.sh
15   11 *   *   1,4  deploy   /usr/local/bin/weekly-deploy.sh
```

Forgetting the user field in `/etc/cron.d/` makes cron treat the username as the command, and the job silently never runs. This is the most common system-crontab mistake.

The drop-in directories need no schedule at all — just put an executable script in one:

```bash
ls /etc/cron.hourly/ /etc/cron.daily/ /etc/cron.weekly/ /etc/cron.monthly/

sudo tee /etc/cron.daily/cleanup >/dev/null <<'EOF'
#!/bin/bash
find /var/tmp -type f -mtime +30 -delete
EOF
sudo chmod +x /etc/cron.daily/cleanup
```

**Scripts there must be executable and must have no file extension.** `run-parts` ignores anything containing a dot, so `cleanup.sh` never runs while `cleanup` does. This is the exact same rule as `/etc/sudoers.d/`.

```bash
run-parts --test /etc/cron.daily     # list what WOULD run
```

## The environment — the cause of most cron failures

Cron runs jobs with a **minimal environment**: a short `PATH`, no startup files, no terminal, and possibly no `HOME`. A script that works perfectly when you type it fails from cron.

```
# cron's default, roughly
SHELL=/bin/sh
PATH=/usr/bin:/bin
HOME=<the user's home>
LOGNAME=<user>
```

The fixes, in order of how often they are the answer:

```bash
# 1. Absolute paths for EVERY command and file
0 2 * * * /usr/bin/python3 /opt/scripts/backup.py

# 2. Set PATH at the top of the crontab
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# 3. Capture output, or you will never see the error
0 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1

# 4. Source the environment explicitly if the script needs it
0 2 * * * . /etc/profile; /opt/scripts/backup.sh

# 5. Reproduce the failure before guessing
env -i /bin/sh -c '/opt/scripts/backup.sh'
```

**`%` is special in a crontab.** An unescaped `%` means a newline, and everything after the first one becomes stdin for the command. `date +%F` inside a crontab must be written `date +\%F`:

```
# WRONG - stops at the %
0 2 * * * tar -czf /backup/db-$(date +%F).tgz /var/lib/mysql

# RIGHT
0 2 * * * tar -czf /backup/db-$(date +\%F).tgz /var/lib/mysql
```

This single character causes more broken cron jobs than anything else. Put the command in a script and call the script — then you never have to think about it.

## Mail and output

By default cron mails any output to the job's owner. On a server with no mail system configured, that output vanishes.

```
MAILTO=admin@example.com      # send it here
MAILTO=""                     # discard it
```

Redirect explicitly instead — it is reliable and greppable:

```
0 2 * * * /opt/backup.sh >> /var/log/backup.log 2>&1
0 3 * * * /opt/report.sh > /dev/null 2>&1          # discard everything
```

## Access control

```bash
# If cron.allow exists, ONLY the users listed may use cron
sudo tee /etc/cron.allow >/dev/null <<'EOF'
root
alice
EOF

# Otherwise, cron.deny lists who may NOT
sudo tee /etc/cron.deny >/dev/null <<'EOF'
bob
EOF

# Same pattern for at
ls -l /etc/at.allow /etc/at.deny
```

`cron.allow` wins if both exist. An empty `cron.allow` blocks everyone except root.

## Verifying a cron job

```bash
crontab -l                                   # is it there?
sudo systemctl status crond                  # is the daemon running?

# RHEL
sudo journalctl -u crond --since today
sudo grep CRON /var/log/cron
# Debian/Ubuntu
sudo journalctl -u cron --since today
sudo grep CRON /var/log/syslog

# Did it run, and what did it say?
sudo journalctl -t CRON --since today
tail -50 /var/log/backup.log

# Test the command exactly as cron will run it
sudo -u alice env -i /bin/sh -c '/opt/scripts/backup.sh'
```

The log tells you whether cron **started** the job. Whether the job **succeeded** is only in whatever you redirected its output to — which is why step 3 above matters.

## `at` — run once

```bash
sudo systemctl enable --now atd

at 15:30                        # then type commands, Ctrl-D to finish
at now + 1 hour
at 02:00 tomorrow
at 10:00 2026-12-25
at midnight
at teatime                      # 16:00, genuinely

echo '/opt/scripts/deploy.sh' | at 23:00
at -f /opt/scripts/deploy.sh 23:00

atq                             # list pending jobs
at -l                           # the same
at -c 3                         # show job 3 in full, environment included
atrm 3                          # remove job 3
```

`at` captures your **current environment**, which makes it behave much more like an interactive shell than cron does — a useful property when a cron job mysteriously fails.

`batch` is the same idea but waits for load to drop:

```bash
echo '/opt/heavy-job.sh' | batch
```

## `anacron` — for machines that are not always on

cron assumes the machine is running at the scheduled time. `anacron` works in days rather than clock times and runs a missed job when the machine next comes up.

```bash
cat /etc/anacrontab
```

```
SHELL=/bin/sh
PATH=/sbin:/bin:/usr/sbin:/usr/bin
RANDOM_DELAY=45
START_HOURS_RANGE=3-22

# period  delay  job-identifier  command
1         5      cron.daily      nice run-parts /etc/cron.daily
7         25     cron.weekly     nice run-parts /etc/cron.weekly
@monthly  45     cron.monthly    nice run-parts /etc/cron.monthly
```

| Field | Means |
| --- | --- |
| period | in days, or `@monthly` |
| delay | minutes to wait after anacron starts |
| identifier | the name of the timestamp file in `/var/spool/anacron/` |
| command | what to run |

```bash
sudo anacron -T               # test the configuration
sudo anacron -n               # run due jobs now, ignoring the delay
sudo anacron -fn              # force everything
ls -l /var/spool/anacron/     # last-run timestamps
```

On a laptop or a VM that is not always running, anacron (or a systemd timer with `Persistent=true`) is the correct choice. On an always-on server, cron is fine.

## Exam traps

1. **Editing `/var/spool/cron/` directly.** Use `crontab -e`.
2. **Missing the user field in `/etc/cron.d/`.** The job never runs, silently.
3. **Unescaped `%`.** Write `\%`, or put it in a script.
4. **No absolute paths.** Cron's `PATH` is minimal.
5. **No output redirection**, so the failure is invisible.
6. **A file extension in `/etc/cron.daily/`.** `run-parts` ignores it.
7. **`1,4` read as a range.** It is a list: Monday and Thursday.
8. **Both day fields set** means OR, not AND.
9. **`crontab -r`** instead of `-e`. Back up first.
