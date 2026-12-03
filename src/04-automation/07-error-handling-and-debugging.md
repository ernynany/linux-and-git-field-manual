# Error handling and debugging

The default shell behaviour is to carry on after a failure. A script that `cd`s into a directory that does not exist and then runs `rm -rf *` demonstrates why that matters.

## `set -euo pipefail`

```bash
set -e          # exit on any command that returns non-zero
set -u          # treat an unset variable as an error
set -o pipefail # a pipeline fails if ANY stage fails, not just the last
set -x          # print each command before running it (debugging)

# The standard opening line
set -euo pipefail
```

| Option | Without it | With it |
| --- | --- | --- |
| `-e` | failures are ignored, the script carries on | the script stops at the first failure |
| `-u` | `$TYPO` silently expands to empty | an undefined variable is a hard error |
| `pipefail` | `false \| true` succeeds | the pipeline reports the failure |

```bash
# Why pipefail matters
false | true;                 echo "$?"      # 0   - the failure is hidden
set -o pipefail
false | true;                 echo "$?"      # 1   - correct

# A real case
curl -sf https://example.com/data.json | jq '.items' > out.json
# Without pipefail, out.json is empty and the script continues happily.
```

**`set -u` catches typos.** `rm -rf "$PREFX/data"` with a typo in the variable name expands to `rm -rf /data` without it, and errors out with it.

## Where `set -e` does *not* help

This is the part people get wrong, and why `set -e` alone is not sufficient.

```bash
set -e

# 1. Commands in a condition are exempt - by design
if failing_command; then ... fi      # does not exit, correctly
failing_command || true              # does not exit
failing_command && something         # does not exit

# 2. Any command but the last in a pipeline (unless pipefail)
false | true                         # does not exit without pipefail

# 3. A function called in a condition loses -e INSIDE it
check() { false; echo "still here"; }
if check; then :; fi                 # prints "still here"

# 4. local/declare masks the exit status
local x=$(false)                     # does not exit

# 5. Arithmetic evaluating to zero returns 1
(( count++ ))                        # EXITS if count was 0!
(( count++ )) || true                # the fix
count=$((count + 1))                 # or avoid (( )) for this
```

**`(( i++ ))` when `i` is 0 returns exit status 1** because the *value* of the expression is 0. Under `set -e` that kills the script. Use `(( i++ )) || true`, or `(( ++i ))` which evaluates to the new value.

```bash
# Handling expected failures explicitly
if ! systemctl is-active --quiet nginx; then
    echo "nginx is not running" >&2
fi

rc=0
some_command || rc=$?
case "$rc" in
    0) echo "ok" ;;
    1) echo "recoverable" ;;
    *) echo "fatal: $rc" >&2; exit "$rc" ;;
esac
```

## Traps

A `trap` runs a command when the shell receives a signal or on exit.

```bash
trap 'cleanup' EXIT              # always, however the script ends
trap 'echo interrupted' INT      # Ctrl-C
trap 'echo terminated' TERM      # kill
trap 'error_handler $LINENO' ERR # any command that fails under set -e
trap - EXIT                      # remove a trap
trap -p                          # list current traps
```

| Signal | When |
| --- | --- |
| `EXIT` | the script ends, for any reason — **the one to use for cleanup** |
| `ERR` | a command fails (with `set -e`) |
| `INT` (2) | Ctrl-C |
| `TERM` (15) | `kill` |
| `HUP` (1) | the terminal closed; often used to mean "reload" |
| `KILL` (9) | **cannot be trapped** |

```bash
#!/usr/bin/env bash
set -euo pipefail

readonly TMPDIR_=$(mktemp -d)

cleanup() {
    local rc=$?
    rm -rf "$TMPDIR_"
    (( rc != 0 )) && echo "failed with status $rc" >&2
    return "$rc"
}
trap cleanup EXIT

err_trap() {
    echo "ERROR at line $1: command '$BASH_COMMAND' exited $2" >&2
}
trap 'err_trap "$LINENO" "$?"' ERR

# Work here. The temporary directory is removed no matter what happens.
echo "data" > "$TMPDIR_/file"
false                                  # triggers the ERR trap, then EXIT
```

```
ERROR at line 20: command 'false' exited 1
failed with status 1
```

**`trap cleanup EXIT` is the single most valuable line in a production script.** It runs on success, on error, on Ctrl-C and on `set -e` abort. Temporary files and lock files stop accumulating.

```bash
# Capture the exit status FIRST inside the handler
cleanup() {
    local rc=$?          # must be the first line - anything else overwrites $?
    ...
}
```

`$BASH_COMMAND` holds the command that is running, which is what makes the `ERR` trap useful.

## Debugging

```bash
bash -x script.sh                # trace every command
bash -n script.sh                # SYNTAX CHECK ONLY, runs nothing
bash -v script.sh                # print lines as they are read
bash -xv script.sh

# From inside the script
set -x                           # trace on
set +x                           # trace off

# Trace just one section
set -x
risky_part
set +x
```

**`bash -n` before running anything** is the shell equivalent of `nginx -t`. It catches an unclosed quote or a missing `fi` without executing a single command.

```bash
# A far more useful trace prefix
export PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}() '
bash -x script.sh
#   + script.sh:12:main() readonly SRC=/etc
#   + script.sh:15:backup() tar -czf /tmp/etc.tar.gz /etc
```

The default `PS4` is just ` +  `, which tells you nothing about where you are. Setting it to include file, line and function turns `-x` from noise into a usable trace.

```bash
# Trace to a file instead of the terminal
exec 5> /tmp/trace.log
BASH_XTRACEFD=5
set -x
```

## ShellCheck

```bash
sudo dnf install -y ShellCheck      # RHEL (EPEL)
sudo apt install -y shellcheck      # Debian/Ubuntu

shellcheck script.sh
shellcheck -S error script.sh       # errors only
shellcheck -x script.sh             # follow sourced files
shellcheck -f gcc script.sh         # editor-friendly output
```

```
In script.sh line 12:
rm -rf $dir/*
       ^--^ SC2086: Double quote to prevent globbing and word splitting.
```

**Run ShellCheck on every script you write.** It finds unquoted variables, useless `cat`, `$(ls)` loops and dozens of other real bugs, and it explains each one. Suppress a warning deliberately with a comment:

```bash
# shellcheck disable=SC2086
rm -rf $intentionally_split
```

## Retries and timeouts

```bash
# Bound any command's runtime
timeout 30 curl -sf https://example.com/
timeout -k 5 30 long_command          # SIGTERM at 30s, SIGKILL 5s later
[[ $? -eq 124 ]] && echo "timed out"

# Retry with backoff
retry() {
    local tries="$1" delay="$2"; shift 2
    local n=0
    until "$@"; do
        (( ++n >= tries )) && { echo "failed after $n attempts: $*" >&2; return 1; }
        echo "attempt $n failed, retrying in ${delay}s" >&2
        sleep "$delay"
        delay=$(( delay * 2 ))
    done
}

retry 5 2 curl -sf https://example.com/health
```

## A complete worked example

```bash
#!/usr/bin/env bash
#
# sync-backup.sh - rsync a directory to a remote host, safely
# Usage: sync-backup.sh SRC USER@HOST:DEST

set -euo pipefail

readonly PROGNAME="${0##*/}"
TMPDIR_=""

log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" >&2; }
die() { log "FATAL: $*"; exit 1; }

cleanup() {
    local rc=$?
    [[ -n "$TMPDIR_" && -d "$TMPDIR_" ]] && rm -rf "$TMPDIR_"
    if (( rc == 0 )); then log "completed"; else log "aborted (status $rc)"; fi
}
trap cleanup EXIT
trap 'die "interrupted at line $LINENO"' INT TERM
trap 'log "error at line $LINENO: $BASH_COMMAND"' ERR

[[ $# -eq 2 ]] || die "usage: $PROGNAME SRC USER@HOST:DEST"
readonly SRC="$1" DEST="$2"

[[ -d "$SRC" ]]             || die "not a directory: $SRC"
command -v rsync >/dev/null || die "rsync is not installed"

TMPDIR_=$(mktemp -d)

exec 9>"/var/lock/${PROGNAME}.lock"
flock -n 9 || die "another run is in progress"

log "dry run"
rsync -azn --delete --stats "$SRC/" "$DEST/" | tail -20 >&2

log "syncing $SRC -> $DEST"
if ! rsync -az --delete --partial "$SRC/" "$DEST/"; then
    die "rsync failed"
fi

log "verifying"
rsync -azn --delete "$SRC/" "$DEST/" | grep -qv '^$' \
    && log "warning: differences remain" || log "verified clean"
```

Every defensive element earns its place: the lock stops concurrent runs, the `EXIT` trap removes the temporary directory however the script ends, `set -euo pipefail` stops it continuing after a failure, and the dry run shows what `--delete` is about to do before it does it.

## Exam traps

1. **No `set -euo pipefail`**, so the script carries on after a failure.
2. **`(( i++ ))` under `set -e`** when `i` is 0.
3. **`local x=$(cmd)`** hiding the exit status.
4. **Not capturing `$?` first** in a trap handler.
5. **Trapping `KILL`**, which is impossible.
6. **Forgetting `pipefail`** and missing a failure mid-pipeline.
7. **No cleanup trap**, leaving temporary files and locks behind.
8. **Never running `bash -n` or ShellCheck.**
