# Loops

## `for`

```bash
# Over a literal list
for name in alice bob carol; do
    echo "user: $name"
done

# Over files - use a GLOB, never ls
for f in /etc/*.conf; do
    echo "config: $f"
done

# Over command output (careful - see the warning below)
for svc in $(systemctl list-units --type=service --state=running --no-legend | awk '{print $1}'); do
    echo "running: $svc"
done

# Over arguments
for arg in "$@"; do
    echo "arg: $arg"
done

# Numeric ranges
for i in {1..10}; do echo "$i"; done
for i in {0..100..10}; do echo "$i"; done     # step of 10
for i in {a..e}; do echo "$i"; done

# C-style
for ((i = 0; i < 10; i++)); do
    echo "$i"
done
```

**Never loop over `$(ls)`.** It breaks on filenames containing spaces or newlines, and it applies glob expansion to the results. Use a glob directly:

```bash
for f in *.txt; do ... done                    # right
for f in $(ls *.txt); do ... done              # wrong

# A glob that matches nothing expands to itself, so guard it:
shopt -s nullglob          # unmatched globs expand to nothing
for f in /tmp/*.log; do echo "$f"; done
shopt -u nullglob

# Or test inside the loop
for f in /tmp/*.log; do
    [[ -e "$f" ]] || continue
    echo "$f"
done
```

A brace range cannot take variables: `{1..$n}` does not expand. Use `seq` or a C-style loop.

```bash
n=5
for i in $(seq 1 "$n"); do echo "$i"; done
for ((i = 1; i <= n; i++)); do echo "$i"; done     # preferred
```

## `while`

```bash
# Counting
i=0
while (( i < 5 )); do
    echo "$i"
    ((i++))
done

# Wait for a condition
while ! ss -tuln | grep -q ':8080'; do
    echo "waiting for the service..."
    sleep 2
done

# Forever, with a break
while true; do
    check_something || break
    sleep 60
done
```

## Reading a file line by line — do it correctly

This is the single most-botched pattern in shell scripting.

```bash
# THE correct idiom
while IFS= read -r line; do
    echo "line: $line"
done < /etc/passwd
```

| Part | Why |
| --- | --- |
| `IFS=` | stop leading and trailing whitespace being stripped |
| `-r` | **do not interpret backslashes** — almost always what you want |
| `< file` | redirect the file into the loop, not a pipe |

```bash
# Splitting fields on a delimiter
while IFS=: read -r user _ uid gid _ home shell; do
    (( uid >= 1000 )) && printf '%-12s uid=%-6s home=%-20s shell=%s\n' \
        "$user" "$uid" "$home" "$shell"
done < /etc/passwd

# Reading command output: process substitution, NOT a pipe
while IFS= read -r line; do
    echo "$line"
done < <(df -h)

# Null-delimited, the only safe way with arbitrary filenames
while IFS= read -r -d '' file; do
    echo "found: $file"
done < <(find /var/log -name '*.log' -print0)
```

**A pipe into `while` runs the loop in a subshell.** Variables set inside are lost when it ends:

```bash
count=0
find /etc -name '*.conf' | while read -r f; do ((count++)); done
echo "$count"            # 0  <- the subshell's count is gone

count=0
while read -r f; do ((count++)); done < <(find /etc -name '*.conf')
echo "$count"            # the real number
```

Process substitution `< <(command)` is the fix. (Bash's `shopt -s lastpipe` also works, but only when job control is off, so it is unreliable in interactive use.)

## `until`

`while` with the condition inverted — loop *until* it becomes true.

```bash
until ping -c1 -W1 server &>/dev/null; do
    echo "waiting for server..."
    sleep 5
done
echo "server is up"

# With a timeout, which you should always add
tries=0
until curl -sf http://localhost:8080/health >/dev/null; do
    (( ++tries > 30 )) && { echo "timed out" >&2; exit 1; }
    sleep 2
done
```

**Always bound a wait loop.** An unbounded `until` in a startup script hangs the boot.

## `break` and `continue`

```bash
for f in /var/log/*.log; do
    [[ -s "$f" ]] || continue            # skip empty files
    [[ $(stat -c%s "$f") -gt 1000000 ]] && { echo "big: $f"; break; }
    echo "checking $f"
done

# Breaking out of nested loops
for a in 1 2 3; do
    for b in x y z; do
        [[ "$a$b" == "2y" ]] && break 2    # break out of BOTH loops
        echo "$a$b"
    done
done
```

## Loops over more than one machine

```bash
# Sequential
for host in web01 web02 db01; do
    echo "=== $host ==="
    ssh -o ConnectTimeout=5 "$host" 'uptime' || echo "FAILED: $host" >&2
done

# Parallel with background jobs
for host in web01 web02 db01; do
    ssh "$host" 'uptime' > "/tmp/${host}.out" 2>&1 &
done
wait                                  # block until all background jobs finish
for host in web01 web02 db01; do
    printf '=== %s ===\n' "$host"; cat "/tmp/${host}.out"
done

# Parallel with xargs, bounded concurrency
printf '%s\n' web01 web02 db01 | xargs -P4 -I{} ssh {} 'uptime'
```

For anything more than this, use Ansible — that is the whole point of the second half of this chapter.

## Worked examples

```bash
#!/usr/bin/env bash
# rotate-logs.sh - compress logs older than N days, delete archives older than M
set -euo pipefail

readonly DIR="${1:-/var/log/myapp}"
readonly COMPRESS_AFTER="${2:-7}"
readonly DELETE_AFTER="${3:-90}"

[[ -d "$DIR" ]] || { echo "no such directory: $DIR" >&2; exit 1; }

compressed=0
while IFS= read -r -d '' f; do
    gzip -- "$f" && (( ++compressed ))
done < <(find "$DIR" -maxdepth 1 -type f -name '*.log' \
           -mtime +"$COMPRESS_AFTER" -print0)

deleted=0
while IFS= read -r -d '' f; do
    rm -f -- "$f" && (( ++deleted ))
done < <(find "$DIR" -maxdepth 1 -type f -name '*.log.gz' \
           -mtime +"$DELETE_AFTER" -print0)

printf 'compressed %d, deleted %d\n' "$compressed" "$deleted"
```

```bash
#!/usr/bin/env bash
# disk-alert.sh - warn about filesystems above a threshold
set -euo pipefail
readonly LIMIT="${1:-85}"
status=0

while read -r fs size used avail pct mount; do
    pct="${pct%\%}"                   # strip the trailing %
    if (( pct >= LIMIT )); then
        printf 'WARNING %-20s %3s%% used (%s free)\n' "$mount" "$pct" "$avail"
        status=1
    fi
done < <(df -hP -x tmpfs -x devtmpfs | tail -n +2)

exit "$status"
```

```bash
./disk-alert.sh 80
#   WARNING /var                  87% used (2.1G free)
echo $?
#   1        <- usable directly from cron or a monitoring check
```

`df -P` forces POSIX output so long device names do not wrap onto two lines and break the field order — a real bug in naive versions of this script.

## Exam traps

1. **Looping over `$(ls)`.**
2. **`read` without `-r`**, mangling backslashes.
3. **`read` without `IFS=`**, stripping whitespace.
4. **Piping into `while`** and losing variables to the subshell.
5. **`{1..$n}`**, which does not expand.
6. **Unquoted `"$f"`** inside the loop body.
7. **No timeout** on a wait loop.
8. **Forgetting `done`**, or writing `do` on the wrong line without a semicolon.
