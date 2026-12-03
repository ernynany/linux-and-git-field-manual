# Log mining

Everything so far, applied to the formats you will actually meet.

## Know your log format first

**nginx / Apache combined log format:**

```
203.0.113.45 - alice [01/Dec/2026:18:07:42 +0100] "GET /app/user/42 HTTP/1.1" 200 5120 "https://example.com/" "Mozilla/5.0 hacker-bot/1.2"
```

| Field | Contains | Field | Contains |
| --- | --- | --- | --- |
| `$1` | client IP | `$7` | the request **path** |
| `$2` | identd (always `-`) | `$8` | protocol |
| `$3` | authenticated user | `$9` | **status code** |
| `$4` | `[timestamp` | `$10` | **bytes sent** |
| `$5` | `timezone]` | `$11` | referrer |
| `$6` | `"METHOD` | `$NF` | the end of the user agent |

The quoted request occupies three fields because `awk` splits on spaces, which is why the path is `$7` and not `$6`.

**syslog / `/var/log/messages`:**

```
Dec  1 18:07:42 node1 sshd[12345]: Failed password for invalid user admin from 203.0.113.45 port 51234 ssh2
```

Fields 1–3 are the timestamp, `$4` the host, `$5` the program and PID, and the message follows.

## Web log analysis

```bash
LOG=/var/log/nginx/access.log

# Top 20 client addresses
awk '{print $1}' $LOG | sort | uniq -c | sort -rn | head -20

# Requests per status code
awk '{print $9}' $LOG | sort | uniq -c | sort -rn

# All 5xx errors
awk '$9 ~ /^5/' $LOG

# Most requested paths
awk '{print $7}' $LOG | sort | uniq -c | sort -rn | head -20

# Paths that returned 404, by frequency
awk '$9 == 404 {print $7}' $LOG | sort | uniq -c | sort -rn | head

# Bandwidth per client, in MB
awk '{b[$1] += $10} END {for (i in b) printf "%15s %10.2f MB\n", i, b[i]/1048576}' $LOG \
  | sort -k2 -rn | head

# Requests per hour
awk -F'[:[]' '{print $2":"$3}' $LOG | sort | uniq -c

# A specific address's activity
awk '$1 == "203.0.113.45"' $LOG

# Requests matching a path prefix AND a user agent - the LFCS-style task
awk '$7 ~ /^\/app\/user/ && $NF ~ /hacker-bot\/1\.2"$/' $LOG

# POST requests only
awk '$6 == "\"POST"' $LOG

# Status code summary with percentages
awk '{c[$9]++; n++} END {for (k in c) printf "%-5s %7d %6.2f%%\n", k, c[k], c[k]*100/n}' \
  $LOG | sort -k2 -rn
```

## Authentication and security

```bash
# RHEL: /var/log/secure      Debian/Ubuntu: /var/log/auth.log
AUTH=/var/log/secure

# Failed SSH logins, by source address
sudo grep 'Failed password' $AUTH | \
  grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -rn | head

# Which usernames are being tried
sudo grep 'Failed password' $AUTH | awk '{for(i=1;i<=NF;i++) if($i=="for") print $(i+1)}' \
  | sort | uniq -c | sort -rn | head

# Successful logins
sudo grep 'Accepted' $AUTH | awk '{print $1,$2,$3,$9,$11}'

# sudo usage
sudo grep 'sudo:' $AUTH | grep -v 'pam_unix' | awk '{print $5, $NF}' | sort | uniq -c

# Accounts created or deleted
sudo grep -E 'useradd|userdel|usermod' $AUTH

# The same, from the journal, which is usually better
sudo journalctl -u sshd --since '24 hours ago' | grep -c 'Failed password'
sudo journalctl _SYSTEMD_UNIT=sshd.service --since today -p warning
```

## Systemd journal

The journal is structured, so filter with `journalctl`'s own options first and only then pipe to text tools:

```bash
journalctl -u nginx --since '1 hour ago'
journalctl -p err -b                       # errors since boot
journalctl --since '2026-12-01 00:00' --until '2026-12-01 12:00'
journalctl -u sshd -o json-pretty | head -40
journalctl -f -u myapp
journalctl -k                              # kernel messages

# Count errors per unit since boot
journalctl -p err -b -o json | \
  jq -r '._SYSTEMD_UNIT // "none"' | sort | uniq -c | sort -rn

# Which units failed
systemctl --failed
```

`jq` is not installed by default on a minimal RHEL and will not be on the exam, so know the plain-text route too.

## Time-bounded extraction

```bash
# Between two timestamps, using sed's range addressing
sed -n '/2026-12-01 10:00/,/2026-12-01 11:00/p' app.log

# Everything after a marker
awk '/Starting deployment/,0' app.log

# The last N minutes of a syslog-format file
awk -v cutoff="$(date -d '30 minutes ago' '+%b %e %H:%M')" \
  '$0 >= cutoff' /var/log/messages

# Today only
grep "$(date '+%b %e')" /var/log/messages
```

Note `%e` rather than `%d` for syslog dates: syslog pads single-digit days with a **space**, not a zero.

## Searching current and rotated logs together

```bash
# Both, in one command
{ cat /var/log/messages; zcat -f /var/log/messages-*.gz 2>/dev/null; } | grep -i error

# Or separately
grep -i error /var/log/messages
zgrep -i error /var/log/messages-*.gz

# Everything, oldest first
zcat -f $(ls -tr /var/log/messages*) | grep -i error
```

`zcat -f` handles both compressed and uncompressed files, which makes mixed globs work.

## Finding what changed

```bash
# Diff two servers' configurations
diff <(ssh host1 'rpm -qa | sort') <(ssh host2 'rpm -qa | sort')
diff <(ssh host1 'systemctl list-unit-files --state=enabled | sort') \
     <(ssh host2 'systemctl list-unit-files --state=enabled | sort')

# What changed in /etc since a package was installed
find /etc -newer /var/log/dnf.log -type f 2>/dev/null

# Config files modified since installation (RHEL)
rpm -Va --nomtime --nordev 2>/dev/null | grep '^..5'

# Debian equivalent
debsums -c 2>/dev/null
```

`rpm -Va` checking for `5` in the first column means "the file's MD5 differs from the package", which is the fastest way to find hand-edited system files.

## A reusable log summary script

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG="${1:?usage: $0 <access.log>}"

echo "=== Requests: $(wc -l < "$LOG") ==='"

echo; echo '=== Status codes ==='
awk '{c[$9]++; n++} END {for (k in c) printf "  %-5s %7d  %5.1f%%\n", k, c[k], c[k]*100/n}' \
  "$LOG" | sort -k2 -rn

echo; echo '=== Top 10 clients ==='
awk '{print $1}' "$LOG" | sort | uniq -c | sort -rn | head -10 | sed 's/^/  /'

echo; echo '=== Top 10 paths ==='
awk '{print $7}' "$LOG" | sort | uniq -c | sort -rn | head -10 | sed 's/^/  /'

echo; echo '=== 4xx and 5xx ==='
awk '$9 ~ /^[45]/ {print $9, $7}' "$LOG" | sort | uniq -c | sort -rn | head -10 | sed 's/^/  /'

echo; echo '=== Bandwidth ==='
awk '{s += $10} END {printf "  %.2f MB total\n", s/1048576}' "$LOG"
```

## When the pipeline gets too long

If a pipeline has more than about four stages, `awk` can usually do the whole thing in one pass, faster and more readably:

```bash
# Four processes
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# One process, same answer
awk '{c[$1]++} END {for (ip in c) print c[ip], ip}' access.log | sort -rn | head
```

On a one-gigabyte log the difference is minutes, not seconds — `sort` has to buffer everything, while `awk` holds only the counts.

## Exam traps

1. **Field numbers depend on the exact format.** Count them on a real line first: `head -1 file | awk '{for(i=1;i<=NF;i++) print i, $i}'`.
2. **The quoted request spans three fields.** The path is `$7`.
3. **Syslog pads the day with a space.** Use `date '+%b %e'`, not `%d`.
4. **Rotated logs are compressed.** Add `zgrep` or `zcat -f`.
5. **`sort` before `uniq -c`**, always.
6. **Timestamps sort correctly only in ISO format.** Syslog's `Dec 1` sorts before `Dec 10` but after `Aug 1`.
