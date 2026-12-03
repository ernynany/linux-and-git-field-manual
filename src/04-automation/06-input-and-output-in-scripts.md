# Input and output in scripts

## The three standard streams

| FD | Name | Default |
| --- | --- | --- |
| 0 | **stdin** | the keyboard |
| 1 | **stdout** | the terminal — for **results** |
| 2 | **stderr** | the terminal — for **errors and progress** |

**Results go to stdout; everything else goes to stderr.** This is not a style preference. It is what makes a script usable in a pipeline: `mytool | grep x` must see only data, while the human still sees the progress messages.

```bash
echo "the answer"              # stdout - the result
echo "working..." >&2          # stderr - a message to the human
```

## Redirection

```bash
command > file                 # stdout to file, TRUNCATING it
command >> file                # stdout appended
command 2> file                # stderr to file
command 2>> file
command &> file                # BOTH to file (bash)
command > file 2>&1            # both, portable form
command >> file 2>&1
command < file                 # file as stdin
command 2>/dev/null            # discard errors
command &>/dev/null            # discard everything
command > out.txt 2> err.txt   # separate them

# Swap stdout and stderr
command 3>&1 1>&2 2>&3 3>&-
```

**`2>&1` must come after the stdout redirect.** `cmd 2>&1 > file` sends stderr to the *terminal* (where stdout pointed at that moment) and stdout to the file — the opposite of the intent. Read it left to right as "make 2 a copy of wherever 1 points right now".

```bash
command > file 2>&1            # both go to file          ✓
command 2>&1 > file            # stderr to terminal       ✗
```

```bash
# Pipe stderr as well as stdout
command 2>&1 | grep error
command |& grep error          # bash shorthand

# noclobber: refuse to overwrite
set -o noclobber
echo x > existing.txt          # refused
echo x >| existing.txt         # force
set +o noclobber
```

## Here-documents and here-strings

```bash
# Here-document: variables ARE expanded
name="alice"
cat <<EOF
Hello $name
Today is $(date +%F)
EOF

# Quoted delimiter: NOTHING is expanded - use this for config files
cat <<'EOF'
This $name stays literal
And so does $(this)
EOF

# <<- strips LEADING TABS (tabs only, not spaces) so you can indent
if true; then
	cat <<-EOF
		indented in the source
		flush in the output
	EOF
fi

# Here-string
grep "root" <<< "$(cat /etc/passwd)"
IFS=',' read -ra parts <<< "a,b,c"
```

**Quote the delimiter (`<<'EOF'`) whenever you are writing a config file.** Otherwise `$variables` and `` `backticks` `` in the content get expanded by your shell instead of landing in the file. This is the most common bug when generating nginx, systemd or Ansible files from a script.

```bash
# Writing a config as root
sudo tee /etc/myapp.conf >/dev/null <<'EOF'
[server]
listen = 0.0.0.0:8080
secret = $DO_NOT_EXPAND_THIS
EOF

# Mixing: expand only what you want
sudo tee /etc/myapp.conf >/dev/null <<EOF
[server]
listen = 0.0.0.0:${PORT}
hostname = $(hostname -f)
EOF
```

**`sudo tee file <<EOF` works; `sudo echo x > file` does not.** The redirection is performed by *your* shell, before `sudo` runs, so you need write permission on the file yourself. `tee` runs as root and does the writing.

## Reading input

```bash
read -r answer                           # one line into $answer
read -r -p "Continue? [y/N] " answer     # with a prompt
read -rs -p "Password: " pass; echo      # -s silent
read -r -t 10 -p "Quick! " answer        # -t timeout in seconds
read -r -n1 -p "Press a key" key         # -n1 one character
read -r first second rest                # split into several variables

# A confirmation helper
confirm() {
    local reply
    read -r -p "${1:-Are you sure?} [y/N] " reply
    [[ "$reply" =~ ^[Yy]$ ]]
}
confirm "Delete everything?" && rm -rf /tmp/stuff
```

**A script that runs from cron has no terminal.** Any `read` without `-t` hangs forever. Guard interactive prompts:

```bash
if [[ -t 0 ]]; then
    read -r -p "Continue? " answer
else
    answer="y"        # non-interactive: assume yes, or require a --yes flag
fi
```

`[[ -t 0 ]]` is true when stdin is a terminal; `[[ -t 1 ]]` for stdout, which is how tools decide whether to use colour.

## Logging

```bash
# To a file and the terminal at once
log() { printf '[%s] %s\n' "$(date +'%F %T')" "$*" | tee -a "$LOGFILE" >&2; }

# Redirect the WHOLE script's output, from inside the script
exec > >(tee -a /var/log/myscript.log) 2>&1
# everything after this line is logged and shown

# Or silently, to the log only
exec >> /var/log/myscript.log 2>&1

# To the journal - the right answer for a systemd service or timer
logger -t myscript "starting run"
logger -t myscript -p user.err "something failed"
journalctl -t myscript -n 20
```

**For anything run by systemd, just write to stdout and stderr.** The journal captures both automatically, with correct timestamps and unit attribution. Writing your own log file inside a systemd service is usually redundant.

```bash
# A levelled logger, worth keeping
readonly LOG_LEVEL="${LOG_LEVEL:-INFO}"
_log() {
    local level="$1"; shift
    local -A rank=([DEBUG]=0 [INFO]=1 [WARN]=2 [ERROR]=3)
    (( rank[$level] < rank[$LOG_LEVEL] )) && return 0
    printf '%s [%-5s] %s\n' "$(date +'%F %T')" "$level" "$*" >&2
}
debug() { _log DEBUG "$@"; }
info()  { _log INFO  "$@"; }
warn()  { _log WARN  "$@"; }
error() { _log ERROR "$@"; }

info "starting"
LOG_LEVEL=DEBUG ./script.sh      # turn on debug output without editing
```

## File descriptors

```bash
# Open a file on FD 3, write to it, close it
exec 3> /tmp/output.txt
echo "line one" >&3
echo "line two" >&3
exec 3>&-

# Read from FD 4
exec 4< /etc/passwd
read -r line <&4
exec 4<&-

# Keep the original stdout while redirecting
exec 5>&1                        # save stdout
exec > /tmp/log                  # redirect
echo "this goes to the file"
echo "this goes to the screen" >&5
exec 1>&5 5>&-                   # restore
```

## Locking — stop two copies running at once

```bash
# flock: the correct way, and it cleans up even if the script is killed
exec 9> /var/lock/myscript.lock
flock -n 9 || { echo "already running" >&2; exit 1; }
# ... the lock is held until the script exits and FD 9 closes ...

# Wrapping the whole script from cron
*/5 * * * * /usr/bin/flock -n /var/lock/myjob.lock /usr/local/bin/myjob.sh
```

**Use `flock`, not a PID file you write yourself.** A hand-rolled lock file is left behind when the script is killed, and the next run refuses to start. The kernel releases a `flock` automatically when the process dies.

## A worked example

```bash
#!/usr/bin/env bash
# report.sh - a system report, to stdout; progress to stderr
set -euo pipefail

exec 9>/var/lock/report.lock
flock -n 9 || { echo "another report is running" >&2; exit 1; }

say() { printf '%s\n' "$*" >&2; }

say "collecting..."

cat <<EOF
# System report
Generated: $(date -Is)
Host:      $(hostname -f)
Kernel:    $(uname -r)
Uptime:    $(uptime -p)

## Disks
$(df -hP -x tmpfs -x devtmpfs | sed 's/^/    /')

## Memory
$(free -h | sed 's/^/    /')

## Failed units
$(systemctl --failed --no-legend | sed 's/^/    /' || echo "    none")
EOF

say "done"
```

```bash
./report.sh > report.md          # the report lands in the file
#   collecting...                 <- progress still visible on the terminal
#   done

./report.sh | mail -s "Daily report" ops@example.com    # pipes cleanly
```

Because progress goes to stderr, the script works correctly whether its output is read by a human, a file, or a pipe.

## Exam traps

1. **`2>&1` before the stdout redirect.**
2. **`sudo echo x > /etc/file`**, which fails because your shell does the redirect.
3. **Unquoted here-doc delimiter** when writing a config containing `$`.
4. **Using spaces instead of tabs** with `<<-`.
5. **Writing results to stderr** or messages to stdout.
6. **An interactive `read`** in a script that cron will run.
7. **`>` instead of `>>`**, truncating a log every run.
8. **A hand-rolled PID lock file** instead of `flock`.
