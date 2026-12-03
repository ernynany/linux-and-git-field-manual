# Conditionals

## `if` and the three bracket forms

```bash
if command; then
    echo "it succeeded"
elif other_command; then
    echo "the other one succeeded"
else
    echo "neither"
fi
```

**`if` tests an exit code, not a boolean.** `if grep -q root /etc/passwd` works because `grep` exits 0 when it finds a match. There is no `true`/`false` type involved.

| Form | What it is | Use it? |
| --- | --- | --- |
| `[ ... ]` | the `test` command, POSIX | portable scripts only |
| **`[[ ... ]]`** | a **bash keyword** | **yes, in bash scripts** |
| `(( ... ))` | arithmetic evaluation | yes, for numbers |
| `test ...` | the same as `[ ]` | rarely |

```bash
[[ -f /etc/passwd ]] && echo "exists"
(( count > 5 )) && echo "more than five"
```

**Use `[[ ]]` in bash.** It does not word-split unquoted variables, it supports `&&`, `||`, `<`, `>` and pattern matching, and an empty variable does not break the syntax:

```bash
empty=""
[ $empty = "x" ]      # SYNTAX ERROR: becomes [ = "x" ]
[[ $empty = "x" ]]    # fine, returns false
```

The spaces inside the brackets are **mandatory**. `[[-f file]]` is a command named `[[-f`.

## File tests

| Test | True when |
| --- | --- |
| `-e PATH` | exists (any type) |
| **`-f PATH`** | **exists and is a regular file** |
| **`-d PATH`** | **exists and is a directory** |
| `-L PATH` | is a symbolic link |
| `-b` / `-c` | block / character device |
| `-S` / `-p` | socket / named pipe |
| **`-r` / `-w` / `-x`** | **readable / writable / executable by me** |
| `-s PATH` | exists and is **not empty** |
| `-u` / `-g` / `-k` | setuid / setgid / sticky bit set |
| `-O` / `-G` | I own it / my group owns it |
| `F1 -nt F2` | F1 is newer than F2 |
| `F1 -ot F2` | F1 is older than F2 |
| `F1 -ef F2` | same file (hard link or same inode) |

```bash
[[ -f /etc/passwd ]]        && echo "regular file"
[[ -d /var/log ]]           && echo "directory"
[[ -s /var/log/messages ]]  && echo "not empty"
[[ -w /etc/hosts ]]         || echo "cannot write - need root"
[[ ! -e /tmp/lock ]]        && echo "no lock file"
[[ /tmp/a -nt /tmp/b ]]     && echo "a is newer"
```

## String tests

| Test | True when |
| --- | --- |
| `-z "$s"` | **zero length** (empty) |
| `-n "$s"` | **non-zero** length |
| `"$a" = "$b"` | equal (`==` also works in `[[ ]]`) |
| `"$a" != "$b"` | not equal |
| `"$a" < "$b"` | sorts before (in `[[ ]]` only) |
| `"$s" == pattern` | **glob match** — unquoted right side |
| `"$s" =~ regex` | **regex match** — bash only |

```bash
name="alice"
[[ -z "$name" ]]     && echo "empty"
[[ -n "$name" ]]     && echo "set"
[[ "$name" == "alice" ]] && echo "exact match"

# Glob matching - note the right side is NOT quoted
file="report.txt"
[[ "$file" == *.txt ]]   && echo "a text file"
[[ "$file" == report* ]] && echo "starts with report"

# Regex matching, with capture groups in BASH_REMATCH
ip="192.168.1.10"
if [[ "$ip" =~ ^([0-9]{1,3})\.([0-9]{1,3})\.([0-9]{1,3})\.([0-9]{1,3})$ ]]; then
    echo "looks like an IPv4 address, first octet ${BASH_REMATCH[1]}"
fi
```

**Quoting the right side turns a pattern into a literal.** `[[ "$f" == "*.txt" ]]` is true only for a file literally named `*.txt`. This catches everyone once.

## Numeric tests

| `[[ ]]` operator | `(( ))` operator | Meaning |
| --- | --- | --- |
| `-eq` | `==` | equal |
| `-ne` | `!=` | not equal |
| `-lt` | `<` | less than |
| `-le` | `<=` | less or equal |
| `-gt` | `>` | greater than |
| `-ge` | `>=` | greater or equal |

```bash
count=10
[[ $count -gt 5 ]]  && echo "more than five"
(( count > 5 ))     && echo "same thing, more readable"
(( count % 2 == 0 )) && echo "even"

# In (( )) you do not need $ on variable names
(( count++ ))
(( total = count * 3 ))
```

**Inside `[[ ]]`, `<` and `>` compare strings, not numbers.** `[[ 10 > 9 ]]` is **false**, because "10" sorts before "9". Use `-gt`, or use `(( ))`. This is a genuine source of production bugs.

```bash
[[ 10 > 9 ]]  && echo yes || echo no     # no   <- string comparison!
[[ 10 -gt 9 ]] && echo yes || echo no    # yes
(( 10 > 9 ))  && echo yes || echo no     # yes
```

Bash has no floating-point arithmetic. Use `bc` or `awk`:

```bash
(( $(echo "3.7 > 2.1" | bc -l) )) && echo "greater"
awk 'BEGIN { exit !(3.7 > 2.1) }' && echo "greater"
```

## Combining tests

```bash
# Inside [[ ]]
[[ -f /etc/passwd && -r /etc/passwd ]] && echo "readable file"
[[ "$user" == "root" || "$EUID" -eq 0 ]] && echo "running as root"
[[ ! -d /tmp/x ]] && mkdir /tmp/x
[[ ( "$a" -gt 1 && "$a" -lt 10 ) || "$a" -eq 99 ]]

# Inside [ ] you must use -a and -o, which are deprecated
[ -f /etc/passwd -a -r /etc/passwd ]
```

## `case`

Cleaner than a chain of `elif` when matching one value against several patterns.

```bash
case "$1" in
    start)
        echo "starting"
        ;;
    stop|halt)                 # several patterns, | separated
        echo "stopping"
        ;;
    re*)                       # glob patterns work
        echo "restarting"
        ;;
    [0-9]*)
        echo "starts with a digit"
        ;;
    "")
        echo "no argument given" >&2
        exit 1
        ;;
    *)                         # the default - always include it
        echo "usage: $0 {start|stop|restart}" >&2
        exit 2
        ;;
esac
```

| Terminator | Behaviour |
| --- | --- |
| `;;` | stop here — the normal case |
| `;&` | **fall through** to the next block unconditionally |
| `;;&` | continue testing the remaining patterns |

```bash
# Case-insensitive matching
shopt -s nocasematch
case "$answer" in
    y|yes) echo "affirmative" ;;
    n|no)  echo "negative" ;;
esac
shopt -u nocasematch
```

## A worked example

```bash
#!/usr/bin/env bash
# check-service.sh - report on a service and its port
set -euo pipefail

readonly SVC="${1:?usage: $0 <service> [port]}"
readonly PORT="${2:-}"

if ! systemctl list-unit-files | grep -q "^${SVC}\.service"; then
    printf 'error: no such service: %s\n' "$SVC" >&2
    exit 1
fi

if systemctl is-active --quiet "$SVC"; then
    printf '%-12s running\n' "$SVC"
else
    printf '%-12s STOPPED\n' "$SVC"
fi

if systemctl is-enabled --quiet "$SVC" 2>/dev/null; then
    printf '%-12s enabled at boot\n' "$SVC"
else
    printf '%-12s NOT enabled at boot\n' "$SVC"
fi

if [[ -n "$PORT" ]]; then
    if ss -tuln | grep -q ":${PORT}\b"; then
        printf '%-12s listening on %s\n' "$SVC" "$PORT"
    else
        printf '%-12s NOT listening on %s\n' "$SVC" "$PORT"
        exit 1
    fi
fi
```

```bash
./check-service.sh sshd 22
#   sshd         running
#   sshd         enabled at boot
#   sshd         listening on 22
```

Note `systemctl is-active --quiet` — it is designed for exactly this: no output, just an exit code.

## Exam traps

1. **Missing spaces** inside the brackets.
2. **Using `>` for numeric comparison** inside `[[ ]]`.
3. **Quoting the right side** of a `==` glob match.
4. **Unquoted variables in `[ ]`** that may be empty.
5. **Forgetting `fi`, `esac` or `;;`.**
6. **Assuming `if` takes a boolean.** It takes a command.
7. **Using `-a`/`-o`** instead of `&&`/`||` in `[[ ]]`.
8. **No `*)` default** in a `case`.
