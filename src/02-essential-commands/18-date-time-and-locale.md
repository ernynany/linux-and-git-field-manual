# Date, time and locale

## `date` — reading and formatting

```bash
date                       # Mon  1 Dec 18:07:42 CET 2026
date -u                    # the same moment in UTC
date -R                    # RFC 5322, for email headers
date -I                    # 2026-12-01   (ISO 8601 date)
date -Is                   # 2026-12-01T18:07:42+01:00
date +%s                   # Unix epoch seconds
```

Format strings start with `+`:

| Code | Produces | Code | Produces |
| --- | --- | --- | --- |
| `%Y` | 2026 | `%H` | hour, 00–23 |
| `%y` | 26 | `%I` | hour, 01–12 |
| `%m` | month, 01–12 | `%M` | minute |
| `%d` | day, 01–31 | `%S` | second |
| `%j` | day of year, 001–366 | `%N` | nanoseconds |
| `%B` / `%b` | December / Dec | `%p` | AM/PM |
| `%A` / `%a` | Tuesday / Tue | `%s` | epoch seconds |
| `%F` | `%Y-%m-%d` | `%T` | `%H:%M:%S` |
| `%Z` | time zone abbreviation, e.g. CET | `%z` | offset, e.g. +0100 |
| `%V` | ISO week number | `%u` | weekday, 1=Monday |

```bash
date +%F                           # 2026-12-01
date +%F_%T                        # 2026-12-01_18:07:42
date '+%Y-%m-%d %H:%M:%S'          # quoted, because of the space
date +%Z                           # CET
date +'%A, %d %B %Y'               # Tuesday, 01 December 2026
```

`date +%Z` is the one exams ask for when they say "write the time zone abbreviation to a file". `timedatectl` gives the full zone *name* (`Europe/Berlin`), which is a different answer — read the task carefully.

Timestamped filenames are the most common real use:

```bash
tar -czf "/backup/etc-$(date +%F).tar.gz" /etc
cp app.log "app-$(date +%F_%H%M%S).log"
logfile="/var/log/job-$(date +%Y%m%d).log"
```

## Date arithmetic

`date -d` parses almost anything and is far more capable than people expect:

```bash
date -d 'yesterday' +%F
date -d 'tomorrow' +%F
date -d '3 days ago' +%F
date -d 'next monday' +%F
date -d 'last friday' +%F
date -d '2026-12-25' +%A              # what day of the week is Christmas?
date -d '+2 weeks' +%F
date -d '1 month ago' +%Y-%m
date -d '2026-01-01 + 100 days' +%F

# Convert an epoch timestamp to something readable
date -d @1796150400
stat -c %Y file | xargs -I{} date -d @{}

# Difference between two dates, in days
echo $(( ( $(date -d '2026-12-25' +%s) - $(date +%s) ) / 86400 ))
```

That epoch conversion is genuinely useful: log files and `stat` output are full of Unix timestamps, and `date -d @<number>` turns them into something you can read.

## Setting the time

On a modern system you almost never set the clock by hand — you fix time synchronisation instead (see the Networking chapter). But when you must:

```bash
# The systemd way, and the correct answer on both families
sudo timedatectl set-time '2026-12-01 18:00:00'
sudo timedatectl set-time '18:00:00'

# The legacy way
sudo date -s '2026-12-01 18:00:00'
sudo date 120118002026              # MMDDhhmmYYYY
```

**`timedatectl set-time` refuses to work while NTP synchronisation is active**, which is correct behaviour and confuses people. Turn it off first if you really mean it:

```bash
sudo timedatectl set-ntp false
sudo timedatectl set-time '2026-12-01 18:00:00'
sudo timedatectl set-ntp true       # turn it back on
```

## `timedatectl` and time zones

```bash
timedatectl                         # the full status
timedatectl status

timedatectl list-timezones          # every zone
timedatectl list-timezones | grep -i berlin
sudo timedatectl set-timezone Europe/Berlin
sudo timedatectl set-timezone UTC

sudo timedatectl set-ntp true       # enable NTP synchronisation
sudo timedatectl set-local-rtc 0    # keep the hardware clock in UTC - do this
```

```
               Local time: Tue 2026-12-01 18:07:42 CET
           Universal time: Tue 2026-12-01 17:07:42 UTC
                 RTC time: Tue 2026-12-01 17:07:41
                Time zone: Europe/Berlin (CET, +0100)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

**Two lines decide whether time is healthy:** `System clock synchronized: yes` and `NTP service: active`. If either says no, go to the time-synchronisation section of the Networking chapter.

The time zone is stored as a symlink, which is worth knowing when `timedatectl` is unavailable — inside a container, for instance:

```bash
ls -l /etc/localtime
# /etc/localtime -> ../usr/share/zoneinfo/Europe/Berlin

# Set it by hand
sudo ln -sf /usr/share/zoneinfo/Europe/Berlin /etc/localtime

# Per-command, without changing anything system-wide
TZ='America/New_York' date
TZ='UTC' date
TZ='Asia/Tokyo' date -d '2026-12-25 09:00 CET'
```

That `TZ=... date` form answers "what time is the meeting in New York?" without touching the system.

## The hardware clock

```bash
sudo hwclock --show                 # read the RTC
sudo hwclock --systohc              # system clock  ->  RTC
sudo hwclock --hctosys              # RTC  ->  system clock (happens at boot)
sudo hwclock --utc --systohc        # write it as UTC
```

`--systohc` is the one you run after correcting the system time, so the correction survives a power-off. `--hctosys` happens automatically at boot and you should almost never run it by hand — on a synchronised host it would overwrite good NTP time with the RTC's drifted value.

**Always keep the RTC in UTC on servers** (`timedatectl set-local-rtc 0`). An RTC in local time shifts by an hour twice a year and causes log timestamps that make no sense.

## Locale

The locale controls language, character encoding, and how numbers, dates and sorting behave.

```bash
locale                              # current settings
locale -a                           # every available locale
locale -a | grep -i en_US
localectl                           # systemd's view
localectl list-locales

sudo localectl set-locale LANG=en_US.UTF-8
sudo localectl set-keymap us
sudo localectl set-x11-keymap gb
```

| Variable | Controls |
| --- | --- |
| `LANG` | the default for everything |
| `LC_ALL` | **overrides every other `LC_*`** — use for scripts, not as a setting |
| `LC_TIME` | date and time format |
| `LC_NUMERIC` | decimal separator — `.` or `,` |
| `LC_COLLATE` | **sort order** |
| `LC_MESSAGES` | the language of program output |
| `LC_CTYPE` | character classification |

Generating a locale that is missing:

```bash
# Debian/Ubuntu
sudo locale-gen en_US.UTF-8
sudo dpkg-reconfigure locales
sudo update-locale LANG=en_US.UTF-8

# RHEL - locales come from a package
sudo dnf install -y glibc-langpack-en
sudo localectl set-locale LANG=en_US.UTF-8
```

**Why this matters for scripts.** Locale changes the behaviour of `sort`, of `[a-z]` ranges, and of every command that prints a date. A script that works for you and fails for a colleague in another country is nearly always a locale problem.

```bash
# Sorting differs between locales
printf 'b\nA\na\nB\n' | LC_ALL=C sort        # A B a b   (byte order)
printf 'b\nA\na\nB\n' | LC_ALL=en_US.UTF-8 sort   # a A b B  (dictionary order)

# The fix: force a known locale in scripts
export LC_ALL=C
LC_ALL=C sort file
LC_ALL=C date +%A            # always English day names
```

`LC_ALL=C` is the standard defensive setting at the top of any script that parses command output. It makes behaviour deterministic everywhere.

Setting it for one user or the whole system:

```bash
echo 'export LANG=en_US.UTF-8' >> ~/.bashrc

sudo tee /etc/profile.d/lang.sh >/dev/null <<'EOF'
export LANG=en_US.UTF-8
EOF

# Or systemd-wide
cat /etc/locale.conf          # RHEL and current Ubuntu
cat /etc/default/locale       # Debian/Ubuntu legacy path
```

## Exam traps

1. **`date +%Z` versus `timedatectl`.** The first gives `CET`, the second `Europe/Berlin`. Tasks are specific about which they want.
2. **`timedatectl set-time` fails with NTP active.** That is not an error; disable NTP, or fix synchronisation instead.
3. **Forgetting `hwclock --systohc`.** The system time is right now and wrong after a power cycle.
4. **RTC in local time.** Causes hour-sized jumps at daylight-saving boundaries. `set-local-rtc 0`.
5. **Locale breaking `sort` in a script.** Set `LC_ALL=C` explicitly.
6. **`date` format strings need quoting** whenever they contain spaces or `%` sequences the shell might touch.
