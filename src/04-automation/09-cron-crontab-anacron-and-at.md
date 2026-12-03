# cron, crontab, anacron and at

"Schedule tasks using at and cron" is a named RHCSA objective and part of LFCS Operations and Deployment.

## The vocabulary

These four words are used interchangeably in conversation and mean different things.

| Term | What it is |
| --- | --- |
| **cron** | the **daemon** (`crond` / `cron`) that wakes every minute and runs what is due |
| **crontab** | two things: the **file** of schedule lines, and the **command** that edits it |
| **cron job** | **one line** in a crontab — a schedule plus a command |
| **anacron** | runs periodic jobs that were **missed** while the machine was off |
| **at** | runs a command **once**, at a given time |

So: the cron **daemon** reads a **crontab** file, which contains cron **jobs**. "I set up a cronjob" means "I added a line to a crontab".

```bash
# The daemon
systemctl status crond        # RHEL
systemctl status cron         # Debian/Ubuntu
sudo systemctl enable --now crond

# RHEL
sudo dnf install -y cronie
# Debian/Ubuntu
sudo apt install -y cron
```

Note the package and service names differ: **`cronie`/`crond` on RHEL, `cron`/`cron` on Debian.**

## The five fields

```
*  *  *  *  *  command to execute
│  │  │  │  │
│  │  │  │  └─ day of week  (0-7, both 0 and 7 are Sunday; names: sun,mon,...)
│  │  │  └──── month        (1-12; names: jan,feb,...)
│  │  └─────── day of month (1-31)
│  └────────── hour         (0-23)
└───────────── minute       (0-59)
```

| Syntax | Means | In the minute field |
| --- | --- | --- |
| `*` | every value | every minute |
| `5` | exactly this value | at minute 5 |
| **`1,4`** | **a list: this value OR that value** | **at minute 1 and at minute 4** |
| `1-5` | a range, inclusive | minutes 1,2,3,4,5 |
| `*/15` | a step across the whole range | 0,15,30,45 |
| `0-30/10` | a step within a range | 0,10,20,30 |
| `1,4,10-12` | lists and ranges combined | 1,4,10,11,12 |

**A comma is a list, not a range.** `1,4` means "minute 1 and minute 4" — two runs, forty-two minutes apart is wrong; they are three minutes apart. It does *not* mean "between 1 and 4"; that would be `1-4`.

```bash
1,4 * * * * /usr/local/bin/poll.sh
#   runs at 00:01, 00:04, 01:01, 01:04, 02:01, 02:04, ...
#   twice an hour, 48 times a day
```

Worked examples, read left to right:

```bash
0 2 * * *        /usr/local/bin/backup.sh        # 02:00 every day
30 3 * * 0       /usr/local/bin/weekly.sh        # 03:30 every Sunday
*/5 * * * *      /usr/local/bin/check.sh         # every 5 minutes
0 */4 * * *      /usr/local/bin/sync.sh          # every 4 hours, on the hour
0 9-17 * * 1-5   /usr/local/bin/business.sh      # hourly 09:00-17:00, Mon-Fri
15 0 1 * *       /usr/local/bin/monthly.sh       # 00:15 on the 1st of the month
0 0 1 1 *        /usr/local/bin/yearly.sh        # midnight, 1 January
@reboot          /usr/local/bin/startup.sh       # once at boot
```

| Shortcut | Equivalent |
| --- | --- |
| `@reboot` | once, at startup |
| `@yearly` / `@annually` | `0 0 1 1 *` |
| `@monthly` | `0 0 1 * *` |
| `@weekly` | `0 0 * * 0` |
| `@daily` / `@midnight` | `0 0 * * *` |
| `@hourly` | `0 * * * *` |

**If both day-of-month and day-of-week are restricted, cron runs when *either* matches**, not both. `0 0 13 * 5` runs on the 13th of every month **and** every Friday — not only on Friday the 13th.

## Managing crontabs

```bash
crontab -e                 # edit YOUR crontab (uses $EDITOR)
crontab -l                 # list it
crontab -r                 # DELETE it - no confirmation, be careful
crontab -l > ~/cron.bak    # back it up first, always
crontab ~/cron.bak         # restore / install from a file

sudo crontab -e -u alice   # edit another user's
sudo crontab -l -u alice
```

**`crontab -r` deletes everything immediately with no prompt**, and it is one keystroke from `crontab -e`. Back up first, every time.

```bash
EDITOR=vim crontab -e      # choose the editor for one invocation
```

## Where crontabs live

| Location | Owner | Format |
| --- | --- | --- |
| `/var/spool/cron/<user>` | per user (RHEL) | **5 fields + command** |
| `/var/spool/cron/crontabs/<user>` | per user (Debian) | 5 fields + command |
| **`/etc/crontab`** | system | **5 fields + USER + command** |
| **`/etc/cron.d/<name>`** | system, packaged | **5 fields + USER + command** |
| `/etc/cron.hourly/` | system | **scripts**, no schedule line |
| `/etc/cron.daily/` | system | scripts |
| `/etc/cron.weekly/` | system | scripts |
| `/etc/cron.monthly/` | system | scripts |

**System crontabs have a sixth field: the user to run as.** This is the most common cron mistake.

```bash
# ~/crontab (per user) - FIVE fields
0 2 * * * /usr/local/bin/backup.sh

# /etc/cron.d/backup (system) - SIX fields, user before the command
0 2 * * * root /usr/local/bin/backup.sh
```

Putting a five-field line in `/etc/cron.d/` makes cron treat `/usr/local/bin/backup.sh` as the username and the rest as the command, and it fails silently into the log.

```bash
# Drop-in files are the right way for packaged or managed jobs
sudo tee /etc/cron.d/myapp >/dev/null <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=ops@example.com

0 2 * * * root /usr/local/bin/backup.sh
*/10 * * * * nobody /usr/local/bin/check.sh
EOF
sudo chmod 644 /etc/cron.d/myapp
```

Files in `/etc/cron.d/` must be owned by root, mode 644, and have **no dot in the filename** — `myapp.conf` is ignored.

Scripts in `/etc/cron.daily/` need the execute bit and no extension:

```bash
sudo install -m 0755 myjob /etc/cron.daily/myjob
run-parts --test /etc/cron.daily      # which scripts WOULD run
```

## The environment — why cron jobs fail

**A cron job runs with almost no environment.** No `.bashrc`, no `.profile`, a minimal `PATH`, and `HOME` set but little else.

```bash
# See exactly what cron gives you
* * * * * env > /tmp/cron-env.txt
# ... wait a minute ...
cat /tmp/cron-env.txt
#   SHELL=/bin/sh
#   PATH=/usr/bin:/bin
#   PWD=/home/alice
#   HOME=/home/alice
#   LOGNAME=alice
```

| Fix | How |
| --- | --- |
| Command not found | **use absolute paths**, or set `PATH=` at the top of the crontab |
| Script behaves differently | it relied on something in `.bashrc`; set it explicitly |
| Wrong shell | `SHELL=/bin/bash` at the top of the crontab |
| No locale | `LANG=en_US.UTF-8` |
| Wrong directory | `cd /path && command`, never assume `cwd` |

```bash
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=ops@example.com
LANG=en_US.UTF-8

0 2 * * * /usr/local/bin/backup.sh
```

**"It works when I run it, but not from cron" is a `PATH` problem nine times out of ten.** Test with a stripped environment:

```bash
env -i /bin/sh -c '/usr/local/bin/myscript.sh'
```

## Output and logging

Cron **mails** any output to the job's owner. On a machine with no mail configured, that output is lost.

```bash
0 2 * * * /usr/local/bin/backup.sh                       # output mailed
0 2 * * * /usr/local/bin/backup.sh >/dev/null 2>&1       # all discarded
0 2 * * * /usr/local/bin/backup.sh >>/var/log/backup.log 2>&1   # logged
0 2 * * * /usr/local/bin/backup.sh 2>&1 | logger -t backup      # to the journal
MAILTO=""                                                 # disable mail entirely
```

**`>/dev/null 2>&1` throws away your errors too.** Prefer `| logger -t name` so failures land in the journal where you can find them.

```bash
# Did it run?
sudo journalctl -u crond -f                      # RHEL
sudo journalctl -u cron -f                       # Debian
sudo grep CRON /var/log/cron                     # RHEL
sudo grep CRON /var/log/syslog                   # Debian
journalctl -t backup --since today               # your own logger tag
```

## Access control

```bash
/etc/cron.allow     # if this EXISTS, only listed users may use cron
/etc/cron.deny      # otherwise, listed users may NOT

echo "alice" | sudo tee -a /etc/cron.allow
echo "bob"   | sudo tee -a /etc/cron.deny
```

If `cron.allow` exists, `cron.deny` is ignored entirely. An empty `cron.allow` blocks everyone except root.

## anacron

cron assumes the machine is always on. **anacron** catches up on jobs that were missed, which is why it exists on laptops and on servers that get rebooted.

```bash
# /etc/anacrontab
#period  delay  job-id       command
1        5      cron.daily   nice run-parts /etc/cron.daily
7        25     cron.weekly  nice run-parts /etc/cron.weekly
@monthly 45     cron.monthly nice run-parts /etc/cron.monthly
```

| Field | Meaning |
| --- | --- |
| period | in **days** |
| delay | minutes to wait after boot before running |
| job-id | a unique name; also the timestamp filename |
| command | what to run |

```bash
sudo anacron -T                    # test the configuration
sudo anacron -n                    # run due jobs NOW, ignoring the delay
sudo anacron -fn                   # force every job
ls -l /var/spool/anacron/          # when each job last ran
```

**anacron has no concept of time of day**, only days. Use it for "daily, whenever", and cron or a systemd timer for "at 02:00".

## `at` — once, later

```bash
sudo dnf install -y at && sudo systemctl enable --now atd    # RHEL
sudo apt install -y at && sudo systemctl enable --now atd    # Debian

at 14:30
#   at> /usr/local/bin/deploy.sh
#   at> <Ctrl-D>

echo "/usr/local/bin/deploy.sh" | at 14:30
at now + 1 hour -f script.sh
at 02:00 tomorrow -f maintenance.sh
at 10:00 2026-12-25 -f holiday.sh
at teatime                          # 16:00. Also: noon, midnight

atq                                 # list pending jobs
at -c 3                             # show job 3's full content and environment
atrm 3                              # remove job 3
batch                               # run when the load average drops below 1.5
```

`at` captures your **current environment** and replays it, which makes it behave much more like your interactive shell than cron does.

```bash
/etc/at.allow    /etc/at.deny        # same rules as cron.allow / cron.deny
```

**`at` is the safety net when changing a firewall remotely:**

```bash
echo "systemctl stop firewalld" | sudo at now + 5 minutes
# ... make your changes, confirm you still have access ...
sudo atrm $(atq | awk '{print $1}')
```

## A complete worked task

"Run `/usr/local/bin/report.sh` as user `alice` at 03:15 on weekdays, log output to the journal, and verify it is scheduled."

```bash
# As alice, or with -u alice
sudo crontab -l -u alice > /tmp/alice.cron.bak 2>/dev/null || true

sudo crontab -u alice -l 2>/dev/null | { cat; cat <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
15 3 * * 1-5 /usr/local/bin/report.sh 2>&1 | logger -t report
EOF
} | sudo crontab -u alice -

# Verify
sudo crontab -l -u alice
sudo ls -l /var/spool/cron/alice        # RHEL path
sudo systemctl is-active crond

# Prove the script runs correctly in a cron-like environment
sudo -u alice env -i /bin/bash -c '/usr/local/bin/report.sh'

# Watch for it
sudo journalctl -t report -f
```

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Job never runs | daemon stopped; `systemctl status crond` |
| `command not found` in the log | `PATH` — use absolute paths |
| Runs manually, fails from cron | environment; test with `env -i` |
| No output anywhere | mailed to a mailbox nobody reads; redirect it |
| `/etc/cron.d` file ignored | a dot in the filename, wrong permissions, or missing user field |
| `/etc/cron.daily` script ignored | not executable, or has an extension |
| Runs at the wrong time | timezone; cron uses the **system** timezone |
| Runs twice | the same job in both a user crontab and `/etc/cron.d` |
| Missing a trailing newline | **the last line of a crontab must end with a newline** |

```bash
# The checklist
systemctl status crond
sudo crontab -l -u USER
ls -l /etc/cron.d/ /etc/cron.daily/
sudo journalctl -u crond --since "1 hour ago"
timedatectl | grep "Time zone"
```

## Exam traps

1. **Forgetting the user field** in `/etc/cron.d` or `/etc/crontab`.
2. **Relative paths** in a cron command.
3. **Reading `1,4` as a range.** It is a list.
4. **Assuming day-of-month AND day-of-week** must both match. It is OR.
5. **A dot in a `/etc/cron.d` filename.**
6. **No execute bit** on a `/etc/cron.daily` script.
7. **`crontab -r`** instead of `-e`.
8. **`atd` not enabled**, so `at` jobs never fire.
9. **No trailing newline** at the end of the crontab file.
