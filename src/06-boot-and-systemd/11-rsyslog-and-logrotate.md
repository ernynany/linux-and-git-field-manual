# rsyslog and logrotate

## Why rsyslog still exists

The journal is excellent locally but binary, machine-specific and awkward to ship. `rsyslog` writes plain text files and forwards to a central server, which is why almost every distribution runs both: journald collects, rsyslog persists and forwards.

```bash
systemctl status rsyslog
ls /var/log/
```

| RHEL | Debian/Ubuntu | Holds |
| --- | --- | --- |
| `/var/log/messages` | `/var/log/syslog` | general system messages |
| `/var/log/secure` | `/var/log/auth.log` | authentication |
| `/var/log/maillog` | `/var/log/mail.log` | mail |
| `/var/log/cron` | in syslog | cron |
| `/var/log/boot.log` | `/var/log/boot.log` | boot messages |
| `/var/log/dmesg` | `/var/log/kern.log` | kernel |

## Facilities and priorities

Every syslog message carries a **facility** (who sent it) and a **priority** (how bad).

| Facility | Source |
| --- | --- |
| `auth`, `authpriv` | authentication; `authpriv` is the private one |
| `cron` | the cron daemon |
| `daemon` | system daemons |
| `kern` | the kernel |
| `mail` | mail subsystem |
| `syslog` | syslog itself |
| `user` | generic user-level messages |
| `local0`–`local7` | **yours to use** for applications |

Priorities are the same eight levels as the journal: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`.

## Configuration

```bash
cat /etc/rsyslog.conf
ls /etc/rsyslog.d/
```

Rules are `facility.priority    destination`:

```
*.info;mail.none;authpriv.none;cron.none    /var/log/messages
authpriv.*                                  /var/log/secure
mail.*                                     -/var/log/maillog
cron.*                                      /var/log/cron
*.emerg                                     :omusrmsg:*
local7.*                                    /var/log/boot.log
```

| Syntax | Means |
| --- | --- |
| `mail.err` | mail messages of priority `err` **and above** |
| `mail.=err` | **exactly** `err` |
| `mail.!err` | everything except `err` and above |
| `mail.none` | nothing from mail — used to exclude from a catch-all |
| `*.*` | everything |
| `-/var/log/file` | the `-` means asynchronous writes — faster, may lose on crash |

Adding your own rule, as a drop-in:

```bash
sudo tee /etc/rsyslog.d/40-myapp.conf >/dev/null <<'EOF'
# Everything from local3 goes to its own file, and nowhere else
local3.*    /var/log/myapp.log
& stop
EOF

sudo systemctl restart rsyslog
logger -p local3.info -t myapp 'test message'
tail /var/log/myapp.log
```

`& stop` prevents the message also landing in `/var/log/messages` — without it, it goes to both.

## Filtering on content

More precise than facility and priority:

```bash
sudo tee /etc/rsyslog.d/50-filters.conf >/dev/null <<'EOF'
# By program name
:programname, isequal, "sshd"    /var/log/sshd.log

# By message content
:msg, contains, "Failed password"    /var/log/auth-failures.log

# Discard noise entirely
:msg, contains, "CRON"    stop

# Modern expression syntax
if $programname == 'nginx' and $syslogseverity <= 3 then /var/log/nginx-errors.log
EOF
```

## Central logging

**On the collecting server:**

```bash
sudo tee /etc/rsyslog.d/00-server.conf >/dev/null <<'EOF'
module(load="imtcp")
input(type="imtcp" port="514")

# One directory per sending host
template(name="RemoteLogs" type="string"
  string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")
*.* ?RemoteLogs
& stop
EOF

sudo systemctl restart rsyslog
sudo firewall-cmd --add-port=514/tcp --permanent && sudo firewall-cmd --reload
# Debian/Ubuntu: sudo ufw allow 514/tcp
```

**On each client:**

```bash
sudo tee /etc/rsyslog.d/90-forward.conf >/dev/null <<'EOF'
# @@ = TCP (reliable), @ = UDP (fire and forget)
*.* @@logserver.example.com:514

# Queue on disk if the server is unreachable
$ActionQueueFileName fwdRule1
$ActionQueueMaxDiskSpace 1g
$ActionQueueSaveOnShutdown on
$ActionQueueType LinkedList
$ActionResumeRetryCount -1
EOF

sudo systemctl restart rsyslog
logger 'test from client'
```

The queue directives matter: without them a network outage silently loses every message. With them, rsyslog buffers to disk and replays when the server returns.

```bash
# Check the configuration before restarting
sudo rsyslogd -N1
```

## logrotate

Logs grow until they fill the disk. `logrotate` runs daily and rotates, compresses and deletes them.

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d/
systemctl status logrotate.timer       # it is a systemd timer on current releases
```

```bash
sudo tee /etc/logrotate.d/myapp >/dev/null <<'EOF'
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true
    endscript
}
EOF
```

| Directive | Effect |
| --- | --- |
| `daily`, `weekly`, `monthly`, `yearly` | how often |
| `size 100M` | rotate when it exceeds this, regardless of time |
| `rotate N` | keep N old copies, then delete |
| `compress` | gzip the rotated files |
| `delaycompress` | compress on the **next** rotation — needed when a process still writes to the old file |
| `missingok` | do not error if the file is absent |
| `notifempty` | do not rotate an empty file |
| `create MODE USER GROUP` | recreate the file after rotating |
| `copytruncate` | copy then truncate in place — for apps that cannot reopen |
| `sharedscripts` | run the scripts once, not once per matched file |
| `postrotate`/`endscript` | commands to run after rotating |
| `dateext` | name rotated files with a date rather than `.1`, `.2` |
| `maxage N` | delete rotated files older than N days |
| `su user group` | rotate as this user |

**`copytruncate` versus `postrotate`** is the decision that matters. A process holding the old file open keeps writing to it after a rename, so the new file stays empty:

- If the application can reopen its log on a signal, use `postrotate` with a reload. This is the clean option, and what `nginx`, `httpd` and `rsyslog` all support.
- If it cannot, use `copytruncate`. It copies the content then truncates the original in place, so the file descriptor stays valid — at the cost of a small window where messages can be lost.

Testing — always, before trusting it:

```bash
sudo logrotate -d /etc/logrotate.d/myapp     # DEBUG: say what would happen, change nothing
sudo logrotate -v /etc/logrotate.d/myapp     # verbose, and actually do it
sudo logrotate -f /etc/logrotate.d/myapp     # force a rotation now
sudo logrotate -f -v /etc/logrotate.conf     # everything

cat /var/lib/logrotate/logrotate.status      # when each file was last rotated
cat /var/lib/logrotate.status                # Debian path
```

`logrotate -d` is the read-only twin, and running it first will save you from a configuration that deletes logs you meant to keep.

## Finding what is filling the disk

```bash
du -sh /var/log/* | sort -h | tail -20
find /var/log -type f -size +100M -exec ls -lh {} +
journalctl --disk-usage

# Deleted but still held open - space not returned
sudo lsof +L1 | grep -i log
```

The emergency fix for a full disk, in the right order:

```bash
# 1. Truncate, do NOT delete - deleting an open file frees nothing
sudo truncate -s 0 /var/log/huge.log

# 2. Trim the journal
sudo journalctl --vacuum-size=200M

# 3. Remove old compressed rotations
sudo find /var/log -name '*.gz' -mtime +30 -delete

# 4. Then fix the cause, and the rotation policy
```

**`truncate -s 0` rather than `rm`** is the key point: removing a file a process has open frees no space until that process restarts.

## Exam traps

1. **`logrotate` not tested with `-d`** before deployment.
2. **Missing `postrotate` reload** — the service keeps writing to the rotated file.
3. **`copytruncate` used where a reload would work**, losing messages unnecessarily.
4. **No `& stop`** on a custom rsyslog rule, so messages appear in two places.
5. **`rsyslogd -N1` not run** before restarting after a config change.
6. **`rm` on a large open log file** does not free space. `truncate -s 0`.
7. **RHEL and Debian use different log filenames** — `messages`/`secure` versus `syslog`/`auth.log`.
