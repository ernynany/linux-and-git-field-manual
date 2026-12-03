# journald

## What makes the journal different

`systemd-journald` collects everything — kernel messages, service output, syslog traffic, audit records — into a single **structured, indexed binary store**. Every entry carries metadata fields, which is why you can filter by unit, by PID, by boot or by priority without parsing text.

That also means `cat` and `grep` do not work on it. Use `journalctl`.

## Filtering

```bash
journalctl                           # everything, oldest first
journalctl -r                        # newest first
journalctl -n 50                     # last 50 lines
journalctl -f                        # follow, like tail -f
journalctl -e                        # jump to the end

journalctl -u nginx                  # one unit
journalctl -u nginx -u php-fpm       # several
journalctl -u nginx -f               # follow one unit
journalctl -u nginx --since today

journalctl -b                        # this boot
journalctl -b -1                     # the previous boot
journalctl --list-boots              # every boot the journal remembers

journalctl -p err                    # errors and worse
journalctl -p warning..err           # a range
journalctl -k                        # kernel messages only (like dmesg)

journalctl --since '2026-12-01 09:00' --until '2026-12-01 12:00'
journalctl --since '1 hour ago'
journalctl --since yesterday --until today
journalctl --since '09:00'           # today at 09:00

journalctl _PID=1234                 # by process ID
journalctl _UID=1000                 # by user
journalctl _COMM=sshd                # by command name
journalctl /usr/sbin/sshd            # by executable path
journalctl _SYSTEMD_UNIT=sshd.service
journalctl -t sudo                   # by syslog identifier
journalctl --user-unit=myapp         # a user unit
```

**`journalctl -xeu <unit>` is the one to memorise.** `-x` adds explanatory text, `-e` jumps to the end, `-u` selects the unit — it is the fastest way to see why a service just failed.

## Priority levels

| Number | Name | Use |
| --- | --- | --- |
| 0 | `emerg` | system unusable |
| 1 | `alert` | act immediately |
| 2 | `crit` | critical |
| 3 | `err` | error |
| 4 | `warning` | warning |
| 5 | `notice` | normal but notable |
| 6 | `info` | informational |
| 7 | `debug` | debugging |

`-p err` means "err **and anything more severe**" — so levels 0 to 3.

```bash
journalctl -p err -b --no-pager          # errors this boot
journalctl -p warning -b --since today
```

## Output formats

```bash
journalctl -o short                   # the default, syslog-like
journalctl -o short-precise           # microsecond timestamps
journalctl -o short-iso               # ISO 8601 timestamps - best for correlation
journalctl -o verbose                 # EVERY metadata field
journalctl -o json
journalctl -o json-pretty
journalctl -o cat                     # message text only, no metadata

journalctl --no-pager
journalctl --no-hostname
journalctl -q                         # suppress informational notices
```

`-o verbose` is how you discover which fields exist for filtering:

```bash
journalctl -u nginx -n 1 -o verbose
journalctl -N                         # list every field name in the journal
journalctl -F _SYSTEMD_UNIT           # every value that field has taken
```

## Persistence — a standard exam task

By default on some systems, the journal lives in `/run/log/journal`, which is **tmpfs and lost at reboot**. `journalctl -b -1` then returns "Specified boot ID not found".

```bash
# Is it persistent?
ls -ld /var/log/journal 2>/dev/null && echo persistent || echo volatile
journalctl --list-boots | wc -l
```

Making it persistent:

```bash
# Method 1 - the configuration file (preferred, and explicit)
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/persistent.conf >/dev/null <<'EOF'
[Journal]
Storage=persistent
SystemMaxUse=1G
SystemKeepFree=2G
MaxRetentionSec=1month
EOF
sudo systemctl restart systemd-journald

# Method 2 - just create the directory; Storage=auto then uses it
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald

# Verify
ls -ld /var/log/journal
journalctl --list-boots
```

`Storage=` options: `volatile` (RAM only), `persistent` (always on disk), `auto` (disk if `/var/log/journal` exists — the default), `none` (discard everything).

## Disk usage

```bash
journalctl --disk-usage
journalctl --verify                        # check integrity

sudo journalctl --vacuum-size=500M         # keep at most 500 MB
sudo journalctl --vacuum-time=2weeks       # discard older than 2 weeks
sudo journalctl --vacuum-files=5           # keep 5 journal files
sudo journalctl --rotate                   # rotate now
```

Limits in `/etc/systemd/journald.conf`:

| Setting | Controls |
| --- | --- |
| `SystemMaxUse=` | total disk the journal may use |
| `SystemKeepFree=` | free space it must leave |
| `SystemMaxFileSize=` | size of one journal file |
| `MaxRetentionSec=` | maximum age of entries |
| `MaxFileSec=` | rotate after this long |
| `RateLimitIntervalSec=`, `RateLimitBurst=` | drop messages from a flooding service |
| `ForwardToSyslog=` | also send to rsyslog |

The defaults cap the journal at 10% of the filesystem, so it will not fill a disk on its own — but a service logging in a tight loop can still hit the rate limit and have messages dropped, which looks like missing logs:

```bash
journalctl | grep -i 'suppressed'
# Suppressed 1234 messages from /system.slice/noisy.service
```

## Reading logs from elsewhere

```bash
# From a broken system's disk, mounted at /mnt
sudo journalctl -D /mnt/var/log/journal -b -1 -p err
sudo journalctl --file=/mnt/var/log/journal/*/system.journal

# From a rescue environment, with the root mounted
sudo journalctl --root=/mnt -xb

# Over SSH
journalctl -M container-name
systemctl -H user@host status nginx
```

`journalctl -D` on a mounted disk is how you investigate a machine that will not boot — covered further in the recovery section.

## Writing to the journal

```bash
logger 'Backup completed successfully'
logger -t backup -p user.info 'Backup finished in 42 seconds'
logger -t backup -p user.err 'Backup FAILED'
echo 'something happened' | logger -t myscript

journalctl -t backup --since today
```

In a systemd service, anything written to stdout or stderr goes to the journal automatically — so a script run by a unit needs no logging code at all, just `echo`.

```ini
[Service]
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp
```

## Correlating across sources

```bash
# Everything in a time window, regardless of source
journalctl --since '2026-12-01 14:00' --until '2026-12-01 14:05' -o short-iso

# One service plus the kernel
journalctl -u myapp -k --since '1 hour ago'

# Everything a PID did
journalctl _PID=1234 -o verbose

# Boot failures
journalctl -b -p err
journalctl -b --list-boots
for b in 0 -1 -2; do echo "=== boot $b ==="; journalctl -b $b -p err -n 10 --no-pager; done
```

The ability to ask "what else was happening at 14:02?" across the kernel, every service and the audit log at once is the journal's real advantage over separate text files.

## Exam traps

1. **`journalctl -b -1` failing** means the journal is volatile. Create `/var/log/journal`.
2. **`cat` on a journal file** produces binary noise. Use `journalctl`.
3. **`-p err` includes more severe levels**, not only `err`.
4. **Forgetting `--no-pager`** in a script makes it hang waiting for a keypress.
5. **Restart `systemd-journald`** after changing its configuration.
6. **Suppressed messages** from rate limiting look like missing logs.
7. **The journal is not `/var/log/messages`.** On a system with rsyslog, both exist and may differ.
