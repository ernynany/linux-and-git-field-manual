# Shell scripting fundamentals

"Create simple shell scripts" is an RHCSA objective and part of LFCS Essential Commands. The bar is lower than people fear — you need loops, conditionals, arguments and exit codes, not mastery.

## The execution model

A script is a text file the kernel hands to an interpreter. Three things must line up: the **shebang**, the **execute bit**, and the **path**.

```bash
#!/usr/bin/env bash
# ^ the shebang: which interpreter runs this file

echo "hello"
```

```bash
chmod +x script.sh
./script.sh                  # run it as a program - needs the execute bit
bash script.sh               # run it with bash explicitly - no execute bit needed
. script.sh                  # SOURCE it: runs in the CURRENT shell
source script.sh             # identical to the dot
```

**`./script.sh` runs in a child shell; `source script.sh` runs in yours.** A script that sets a variable or changes directory affects your session only when sourced. That is why `cd` inside a script never seems to work — it worked, in the child, which then exited.

| Shebang | Meaning |
| --- | --- |
| `#!/bin/bash` | this exact path; fine on Linux |
| **`#!/usr/bin/env bash`** | **find bash on `PATH` — more portable** |
| `#!/bin/sh` | POSIX shell; on Debian/Ubuntu this is **dash**, not bash |
| `#!/usr/bin/python3` | scripts in other languages work the same way |

**`#!/bin/sh` on Ubuntu is `dash`**, which has no arrays, no `[[ ]]`, no `local` in some forms, and no `${var^^}`. A script that works on RHEL (where `sh` is bash) breaks on Ubuntu. Write `#!/usr/bin/env bash` and mean it.

## Variables

```bash
name="alice"                 # NO spaces around =
count=5
path=/var/log

echo "$name"                 # alice
echo "${name}"               # identical; braces needed when ambiguous
echo "${name}_backup"        # alice_backup - without braces, $name_backup is a
                             #   different variable name entirely

readonly PI=3.14159          # cannot be changed
export EDITOR=vim            # visible to child processes
unset name
```

**`name = "alice"` with spaces is not an assignment** — bash reads it as running the command `name` with arguments `=` and `alice`. The error message (`name: command not found`) rarely makes the cause obvious.

```bash
# Command substitution
today=$(date +%F)
files=$(ls /etc | wc -l)
kernel=$(uname -r)
echo "Today is $today, kernel $kernel, $files files in /etc"

# Arithmetic
count=$((count + 1))
((count++))
result=$(( 10 * 3 / 2 ))

# Default values
echo "${1:-default}"         # use 'default' if $1 is unset or empty
echo "${LOGFILE:=/tmp/log}"  # assign the default if unset
echo "${REQUIRED:?must be set}"   # exit with an error if unset
```

Use `$( )` and never backticks: `$( )` nests, reads better, and does not mangle backslashes.

## Quoting — the thing that actually causes bugs

| Form | Behaviour |
| --- | --- |
| `"$var"` | **expand the variable, keep it as one word** |
| `'$var'` | literal `$var`, no expansion at all |
| `$var` | expand, then **split on whitespace and glob** |
| `"$@"` | all arguments, each as its own word |
| `"$*"` | all arguments joined into one word |

```bash
file="my report.txt"
rm $file                     # WRONG: tries to remove 'my' and 'report.txt'
rm "$file"                   # right

for f in $(ls); do ... done  # WRONG: breaks on spaces, globs filenames
for f in *; do ... done      # right
```

**Quote every variable expansion unless you have a specific reason not to.** This one habit removes most shell-script bugs. The exceptions are rare and deliberate — when you *want* word splitting.

```bash
# Why "$@" and not $@
show() { for a in "$@"; do echo "[$a]"; done; }
show "one two" three
#   [one two]
#   [three]
# With $@ unquoted you would get [one] [two] [three]
```

## Exit codes

Every command returns a number: **0 means success**, anything else is a failure. This is backwards from most programming languages and is the foundation of all shell logic.

```bash
ls /etc >/dev/null
echo $?                      # 0
ls /nonexistent 2>/dev/null
echo $?                      # 2

# In a script
exit 0                       # success
exit 1                       # generic failure
exit 2                       # misuse, by convention
```

| Code | Convention |
| --- | --- |
| 0 | success |
| 1 | general error |
| 2 | misuse of a builtin, bad arguments |
| 126 | found but not executable |
| 127 | **command not found** |
| 128+N | killed by signal N (`130` = Ctrl-C, `137` = SIGKILL) |

```bash
# Chaining on exit status
mkdir /tmp/work && cd /tmp/work          # cd only if mkdir succeeded
command_a || echo "a failed"             # run only on failure
command_a && echo ok || echo failed      # careful: see below

backup || { echo "backup failed" >&2; exit 1; }
```

**`a && b || c` is not an if/else.** If `b` itself fails, `c` also runs. Use a real `if` when it matters.

## Special variables

| Variable | Holds |
| --- | --- |
| `$0` | the script's own name |
| `$1`, `$2`, ... `${10}` | positional arguments (braces needed past 9) |
| `$#` | the number of arguments |
| `$@` | all arguments, individually (quote it) |
| `$*` | all arguments as one string |
| `$?` | the last command's exit status |
| `$$` | this script's PID |
| `$!` | the PID of the last background job |
| `$_` | the last argument of the previous command |
| `$RANDOM` | a random integer |
| `$LINENO` | the current line number — useful in traps |

```bash
#!/usr/bin/env bash
echo "Script: $0"
echo "Args: $# -> $*"
echo "First: ${1:-none}"
echo "PID: $$"
```

## A first complete script

```bash
#!/usr/bin/env bash
#
# backup-dir.sh - archive a directory with a timestamp
# Usage: backup-dir.sh <source-dir> [destination-dir]

set -euo pipefail

readonly SRC="${1:?usage: $0 <source-dir> [dest-dir]}"
readonly DEST="${2:-/var/backups}"
readonly STAMP="$(date +%Y%m%d-%H%M%S)"
readonly NAME="$(basename "$SRC")-${STAMP}.tar.gz"

if [[ ! -d "$SRC" ]]; then
    echo "error: $SRC is not a directory" >&2
    exit 1
fi

mkdir -p "$DEST"

echo "Archiving $SRC -> $DEST/$NAME"
tar -czf "$DEST/$NAME" -C "$(dirname "$SRC")" "$(basename "$SRC")"

printf 'Done: %s (%s)\n' "$DEST/$NAME" "$(du -h "$DEST/$NAME" | cut -f1)"
```

```bash
chmod +x backup-dir.sh
./backup-dir.sh /etc /tmp/backups
#   Archiving /etc -> /tmp/backups/etc-20261201-143022.tar.gz
#   Done: /tmp/backups/etc-20261201-143022.tar.gz (11M)

./backup-dir.sh
#   ./backup-dir.sh: line 8: 1: usage: ./backup-dir.sh <source-dir> [dest-dir]
```

Every element of that script appears in the sections that follow: `set -euo pipefail`, `[[ ]]`, `${1:?}`, `>&2`, `printf`.

## `echo` versus `printf`

```bash
echo "hello"
echo -n "no newline"
echo -e "tab\there"           # -e is NOT portable

printf '%s\n' "hello"
printf 'Name: %-10s Age: %3d\n' "alice" 30
printf '%.2f\n' 3.14159
printf '%s\n' "${array[@]}"   # one element per line
```

**Prefer `printf` in scripts.** `echo`'s handling of `-n`, `-e` and backslashes varies between shells and even between builtin and `/bin/echo`; `printf` is specified and consistent.

## Exam traps

1. **Spaces around `=`** in an assignment.
2. **Unquoted variables** that contain spaces.
3. **Forgetting `chmod +x`.**
4. **Expecting `cd` in a script** to change your shell's directory.
5. **Using `#!/bin/sh`** and then bash-only syntax.
6. **Thinking non-zero means success.** Zero is success.
7. **Using backticks** instead of `$( )`.
8. **`$10`** instead of `${10}` for the tenth argument.
