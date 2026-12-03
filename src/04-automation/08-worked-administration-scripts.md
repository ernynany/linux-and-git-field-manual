# Worked administration scripts

Seven scripts that solve real problems, each demonstrating the patterns from the previous sections. Read them, type them, break them.

## 1. Bulk user creation from a CSV

A standing RHCSA-style task, and a genuine first-day-at-work job.

```bash
#!/usr/bin/env bash
# adduser-bulk.sh - create users from a CSV: username,fullname,groups,shell
set -euo pipefail

readonly CSV="${1:?usage: $0 users.csv}"
readonly DEFAULT_SHELL="/bin/bash"

(( EUID == 0 )) || { echo "must run as root" >&2; exit 1; }
[[ -r "$CSV" ]] || { echo "cannot read $CSV" >&2; exit 1; }

created=0 skipped=0

while IFS=, read -r user fullname groups shell; do
    [[ -z "$user" || "$user" == \#* ]] && continue      # skip blanks and comments
    shell="${shell:-$DEFAULT_SHELL}"

    if id "$user" &>/dev/null; then
        printf 'skip    %s (already exists)\n' "$user"
        (( ++skipped )); continue
    fi

    useradd -m -c "$fullname" -s "$shell" "$user"

    if [[ -n "$groups" ]]; then
        # create any group that does not yet exist
        IFS=';' read -ra glist <<< "$groups"
        for g in "${glist[@]}"; do
            getent group "$g" >/dev/null || groupadd "$g"
        done
        usermod -aG "${groups//;/,}" "$user"
    fi

    # force a password change at first login
    chage -d 0 "$user"
    printf 'created %-12s shell=%-12s groups=%s\n' "$user" "$shell" "${groups:-none}"
    (( ++created ))
done < "$CSV"

printf '\n%d created, %d skipped\n' "$created" "$skipped"
```

```bash
cat > users.csv <<'EOF'
# username,fullname,groups(;separated),shell
alice,Alice Smith,developers;docker,/bin/bash
bob,Bob Jones,developers,
carol,Carol White,,/usr/sbin/nologin
EOF

sudo ./adduser-bulk.sh users.csv
#   created alice        shell=/bin/bash    groups=developers;docker
#   created bob          shell=/bin/bash    groups=developers
#   created carol        shell=/usr/sbin/nologin groups=none
#
#   3 created, 0 skipped
```

`usermod -aG` — the `-a` is critical. Without it, the user is **removed** from every group not listed.

## 2. Service watchdog

```bash
#!/usr/bin/env bash
# watchdog.sh - restart a service if it is down, with alerting
set -euo pipefail

readonly SVC="${1:?usage: $0 <service> [max-restarts]}"
readonly MAX="${2:-3}"
readonly STATE="/var/lib/watchdog/${SVC}.count"

mkdir -p "$(dirname "$STATE")"
[[ -f "$STATE" ]] || echo 0 > "$STATE"

if systemctl is-active --quiet "$SVC"; then
    echo 0 > "$STATE"                       # healthy: reset the counter
    exit 0
fi

count=$(<"$STATE")
if (( count >= MAX )); then
    logger -t watchdog -p daemon.err "$SVC down, $count restarts already, giving up"
    exit 1
fi

(( ++count ))
echo "$count" > "$STATE"
logger -t watchdog -p daemon.warning "$SVC is down, restart attempt $count/$MAX"

if systemctl restart "$SVC"; then
    sleep 3
    if systemctl is-active --quiet "$SVC"; then
        logger -t watchdog "$SVC restarted successfully"
        exit 0
    fi
fi

logger -t watchdog -p daemon.err "$SVC failed to restart"
systemctl status "$SVC" --no-pager -l | logger -t watchdog
exit 1
```

`$(<"$STATE")` reads a file into a variable without spawning `cat` — a small but worthwhile habit.

**systemd can do this natively**, and usually should: `Restart=on-failure`, `StartLimitBurst=` and `StartLimitIntervalSec=` in the unit file. Write the script when you need the alerting or the state tracking.

## 3. Backup with rotation

```bash
#!/usr/bin/env bash
# backup.sh - tar a set of paths, keep N generations, verify the archive
set -euo pipefail

readonly DEST="${BACKUP_DEST:-/var/backups}"
readonly KEEP="${BACKUP_KEEP:-7}"
readonly STAMP="$(date +%Y%m%d-%H%M%S)"
readonly ARCHIVE="${DEST}/backup-${STAMP}.tar.gz"
readonly SOURCES=(/etc /home /var/www)

log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" >&2; }
trap 'log "failed at line $LINENO"' ERR

mkdir -p "$DEST"

# Refuse to start without room: need roughly the source size
needed=$(du -sc "${SOURCES[@]}" 2>/dev/null | tail -1 | cut -f1)
avail=$(df -P "$DEST" | tail -1 | awk '{print $4}')
if (( avail < needed )); then
    log "not enough space: need ~${needed}K, have ${avail}K"
    exit 1
fi

log "creating $ARCHIVE"
tar -czf "$ARCHIVE" \
    --exclude='*.tmp' --exclude='*/cache/*' --exclude='*/.git/*' \
    --warning=no-file-changed \
    "${SOURCES[@]}" 2>/dev/null || true     # tar exits 1 on "file changed"

# VERIFY - a backup you have not verified is not a backup
if ! gzip -t "$ARCHIVE"; then
    log "archive is corrupt, removing"
    rm -f "$ARCHIVE"
    exit 1
fi
log "archive OK: $(du -h "$ARCHIVE" | cut -f1), $(tar -tzf "$ARCHIVE" | wc -l) entries"

# Rotate: keep the newest $KEEP
mapfile -t old < <(ls -1t "${DEST}"/backup-*.tar.gz 2>/dev/null | tail -n +$((KEEP + 1)))
for f in "${old[@]:-}"; do
    [[ -n "$f" ]] || continue
    log "removing old backup $f"
    rm -f -- "$f"
done

log "done, $(ls -1 "${DEST}"/backup-*.tar.gz | wc -l) backups retained"
```

**The `gzip -t` verification step is the point of this script.** Backups that have never been tested fail exactly when you need them.

## 4. Certificate expiry monitor

```bash
#!/usr/bin/env bash
# cert-expiry.sh - warn about certificates expiring within N days
set -euo pipefail

readonly WARN_DAYS="${WARN_DAYS:-30}"
readonly HOSTS=("example.com:443" "api.example.com:443" "mail.example.com:993")
status=0

for target in "${HOSTS[@]}"; do
    host="${target%%:*}"
    port="${target##*:}"

    end=$(echo | timeout 10 openssl s_client -connect "$target" -servername "$host" 2>/dev/null \
          | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2) || {
        printf '%-28s UNREACHABLE\n' "$target"; status=2; continue; }

    [[ -n "$end" ]] || { printf '%-28s NO CERT\n' "$target"; status=2; continue; }

    end_epoch=$(date -d "$end" +%s)
    now_epoch=$(date +%s)
    days=$(( (end_epoch - now_epoch) / 86400 ))

    if   (( days < 0 ));          then printf '%-28s EXPIRED %d days ago\n' "$target" "$(( -days ))"; status=2
    elif (( days < WARN_DAYS ));  then printf '%-28s EXPIRES in %d days\n' "$target" "$days"; status=1
    else                               printf '%-28s ok (%d days)\n' "$target" "$days"
    fi
done

exit "$status"
```

```bash
./cert-expiry.sh
#   example.com:443              ok (67 days)
#   api.example.com:443          EXPIRES in 12 days
#   mail.example.com:993         UNREACHABLE
```

Exit codes `0`/`1`/`2` map directly onto Nagios-style monitoring conventions, so this drops straight into a monitoring system or a systemd timer.

## 5. Log analysis

```bash
#!/usr/bin/env bash
# analyse-access.sh - top talkers, status codes and slow URLs from an access log
set -euo pipefail
readonly LOG="${1:-/var/log/nginx/access.log}"
readonly TOP="${2:-10}"

[[ -r "$LOG" ]] || { echo "cannot read $LOG" >&2; exit 1; }

reader() { [[ "$LOG" == *.gz ]] && zcat "$LOG" || cat "$LOG"; }

printf '=== Requests: %s ===\n' "$(reader | wc -l)"

printf '\n=== Top %d client IPs ===\n' "$TOP"
reader | awk '{print $1}' | sort | uniq -c | sort -rn | head -"$TOP"

printf '\n=== Status codes ===\n'
reader | awk '{print $9}' | sort | uniq -c | sort -rn

printf '\n=== Top %d URLs ===\n' "$TOP"
reader | awk '{print $7}' | sort | uniq -c | sort -rn | head -"$TOP"

printf '\n=== 4xx and 5xx ===\n'
reader | awk '$9 ~ /^[45]/ {print $9, $7}' | sort | uniq -c | sort -rn | head -"$TOP"

printf '\n=== Requests per hour ===\n'
reader | awk -F'[:[]' '{print $2":"$3}' | sort | uniq -c

printf '\n=== Bytes transferred ===\n'
reader | awk '{s += $10} END {printf "%.2f GB\n", s/1024/1024/1024}'
```

## 6. Health check with structured output

```bash
#!/usr/bin/env bash
# healthcheck.sh - emit JSON for a monitoring agent
set -euo pipefail

load=$(awk '{print $1}' /proc/loadavg)
cores=$(nproc)
mem_pct=$(free | awk '/^Mem:/ {printf "%.1f", $3/$2*100}')
disk_pct=$(df -P / | awk 'NR==2 {gsub(/%/,"",$5); print $5}')
uptime_s=$(awk '{print int($1)}' /proc/uptime)
failed=$(systemctl list-units --state=failed --no-legend | wc -l)

status="ok"
(( $(echo "$load > $cores" | bc -l) )) && status="warn"
(( disk_pct > 90 )) && status="critical"
(( failed > 0 ))    && status="warn"

cat <<EOF
{
  "host": "$(hostname -f)",
  "timestamp": "$(date -Is)",
  "status": "$status",
  "load1": $load,
  "cores": $cores,
  "memory_used_pct": $mem_pct,
  "disk_root_pct": $disk_pct,
  "uptime_seconds": $uptime_s,
  "failed_units": $failed
}
EOF
```

```bash
./healthcheck.sh | jq .
./healthcheck.sh | jq -r 'select(.status != "ok") | "\(.host): \(.status)"'
```

**Emitting JSON makes a script composable.** Anything downstream can filter with `jq` rather than parsing your prose.

## 7. Package drift report

```bash
#!/usr/bin/env bash
# pkg-drift.sh - what is out of date, on either distribution family
set -euo pipefail

if command -v dnf >/dev/null; then
    printf '=== Updates available (dnf) ===\n'
    dnf -q check-update || true          # exit 100 means updates exist
    printf '\n=== Security updates ===\n'
    dnf -q updateinfo list security 2>/dev/null || echo "none"
    printf '\n=== Reboot required? ===\n'
    if command -v needs-restarting >/dev/null; then
        needs-restarting -r || echo "REBOOT REQUIRED"
    fi
elif command -v apt >/dev/null; then
    printf '=== Updates available (apt) ===\n'
    apt list --upgradable 2>/dev/null | tail -n +2
    printf '\n=== Security updates ===\n'
    apt list --upgradable 2>/dev/null | grep -i security || echo "none"
    printf '\n=== Reboot required? ===\n'
    [[ -f /var/run/reboot-required ]] && cat /var/run/reboot-required \
        || echo "no reboot needed"
else
    echo "unknown package manager" >&2; exit 1
fi
```

`dnf check-update` exits **100** when updates are available — not 0. Under `set -e` that aborts the script, which is why `|| true` is there.

## What these have in common

| Pattern | Appears in |
| --- | --- |
| `set -euo pipefail` | all of them |
| Arguments with defaults, `${1:?}` for required | all |
| `log()` to stderr, results to stdout | 2, 3, 6 |
| Verify, do not assume | 3 (`gzip -t`), 2 (recheck after restart) |
| Meaningful exit codes | 4, 6 |
| Distribution detection by `command -v` | 7 |
| `trap` for cleanup or error reporting | 3 |

## Exam traps

1. **`usermod -G` without `-a`**, removing the user from other groups.
2. **Not checking whether a user or group already exists** before creating it.
3. **Assuming a command exits 0 on success** — `dnf check-update` returns 100.
4. **Never verifying a backup.**
5. **Hard-coded paths** instead of parameters with defaults.
6. **Writing results to stderr**, making the script unusable in a pipeline.
