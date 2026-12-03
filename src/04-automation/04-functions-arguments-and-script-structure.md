# Functions, arguments and script structure

## Functions

```bash
# Two syntaxes; the first is portable, use it
greet() {
    echo "hello, ${1:-world}"
}

function greet {        # bash-only
    echo "hello"
}

greet                   # hello, world
greet alice             # hello, alice
```

A function's arguments are `$1`, `$2`, `$@` — **its own**, shadowing the script's. `$0` is still the script name, not the function name; use `${FUNCNAME[0]}` for that.

```bash
log() {
    printf '[%s] %s\n' "$(date +%T)" "$*" >&2
}

die() {
    log "FATAL: $*"
    exit 1
}

require_root() {
    (( EUID == 0 )) || die "must run as root"
}

require_cmd() {
    command -v "$1" >/dev/null || die "required command not found: $1"
}

require_root
require_cmd rsync
log "starting"
```

`log`, `die`, `require_root` and `require_cmd` are worth memorising — they fit at the top of almost any administration script.

## Local variables

```bash
count_files() {
    local dir="$1"            # LOCAL - does not leak out
    local n
    n=$(find "$dir" -type f | wc -l)
    echo "$n"
}

total=$(count_files /etc)
```

**Declare every function variable `local`.** Without it, a variable named `i` inside a function silently clobbers the caller's `i`, and the resulting bug is maddening to find.

```bash
# A trap with local and set -e
bad() {
    local result=$(risky_command)     # exit status is LOST - it is local's
}
good() {
    local result                      # declare first
    result=$(risky_command) || return 1    # then assign, and the status is real
}
```

`local x=$(cmd)` returns `local`'s exit status, not the command's, so `set -e` will not catch a failure. Split the declaration from the assignment.

## Returning values

A function's `return` sets an **exit status** (0–255), not a value. To return data, print it and capture with `$( )`.

```bash
# Status
is_installed() {
    rpm -q "$1" &>/dev/null       # the last command's status becomes the return
}
is_installed httpd && echo "present"

# Explicit status
validate_port() {
    local p="$1"
    [[ "$p" =~ ^[0-9]+$ ]] || return 1
    (( p >= 1 && p <= 65535 )) || return 2
    return 0
}
validate_port 8080; echo "$?"      # 0
validate_port abc;  echo "$?"      # 1
validate_port 99999; echo "$?"     # 2

# Data
get_primary_ip() {
    ip route get 1.1.1.1 2>/dev/null | awk '{print $7; exit}'
}
myip=$(get_primary_ip)

# Several values: print them, or use a nameref (bash 4.3+)
set_both() {
    local -n _a=$1 _b=$2
    _a="first"; _b="second"
}
set_both x y
echo "$x $y"        # first second
```

## Handling arguments

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    cat >&2 <<EOF
Usage: ${0##*/} [-v] [-n COUNT] [-o FILE] TARGET

  -v         verbose
  -n COUNT   number of iterations (default 1)
  -o FILE    write output here
  -h         this help
EOF
    exit "${1:-2}"
}

verbose=0
count=1
outfile=""

while getopts ":vn:o:h" opt; do
    case "$opt" in
        v) verbose=1 ;;
        n) count="$OPTARG" ;;
        o) outfile="$OPTARG" ;;
        h) usage 0 ;;
        :) echo "option -$OPTARG needs an argument" >&2; usage ;;
        \?) echo "unknown option: -$OPTARG" >&2; usage ;;
    esac
done
shift $((OPTIND - 1))        # drop the parsed options

[[ $# -ge 1 ]] || usage
target="$1"

(( verbose )) && echo "target=$target count=$count outfile=${outfile:-stdout}"
```

| `getopts` piece | Meaning |
| --- | --- |
| `"vn:o:h"` | `v` and `h` take no argument; `n` and `o` take one (the colon) |
| **leading `:`** | **silent error mode** — you handle `:` and `\?` yourself |
| `$OPTARG` | the argument to the current option |
| `$OPTIND` | index of the next argument to process |
| `shift $((OPTIND-1))` | **required** — removes options, leaving positional arguments in `$@` |

**`getopts` handles short options only.** For `--long-options` you parse by hand:

```bash
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose) verbose=1; shift ;;
        -n|--count)   count="$2"; shift 2 ;;
        --count=*)    count="${1#*=}"; shift ;;
        -h|--help)    usage 0 ;;
        --)           shift; break ;;
        -*)           echo "unknown option: $1" >&2; usage ;;
        *)            break ;;
    esac
done
```

## Script structure

A layout that scales from ten lines to a thousand:

```bash
#!/usr/bin/env bash
#
# deploy.sh - deploy the application to a target host
#
# Usage: deploy.sh [-v] [-b BRANCH] HOST
# Exit:  0 ok, 1 error, 2 usage

set -euo pipefail
IFS=$'\n\t'

#--- constants ---------------------------------------------------------
readonly PROGNAME="${0##*/}"
readonly PROGDIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
readonly LOGFILE="/var/log/${PROGNAME%.sh}.log"
readonly DEFAULT_BRANCH="main"

#--- helpers -----------------------------------------------------------
log()  { printf '[%s] %s\n' "$(date +'%F %T')" "$*" | tee -a "$LOGFILE" >&2; }
die()  { log "ERROR: $*"; exit 1; }
usage() { sed -n '2,8p' "$0" >&2; exit "${1:-2}"; }

cleanup() {
    local rc=$?
    [[ -n "${TMPDIR_:-}" && -d "${TMPDIR_:-}" ]] && rm -rf "$TMPDIR_"
    (( rc == 0 )) && log "finished ok" || log "finished with status $rc"
}
trap cleanup EXIT

#--- main --------------------------------------------------------------
main() {
    local branch="$DEFAULT_BRANCH" verbose=0 host

    while getopts ":vb:h" opt; do
        case "$opt" in
            v) verbose=1 ;;
            b) branch="$OPTARG" ;;
            h) usage 0 ;;
            *) usage ;;
        esac
    done
    shift $((OPTIND - 1))

    [[ $# -eq 1 ]] || usage
    host="$1"

    (( verbose )) && set -x

    command -v rsync >/dev/null || die "rsync not installed"
    TMPDIR_=$(mktemp -d)

    log "deploying branch $branch to $host"
    # ... real work here ...
    log "deployed"
}

main "$@"
```

| Element | Why |
| --- | --- |
| Header comment with usage and exit codes | the next person, including you |
| `set -euo pipefail` | fail fast; see the error-handling section |
| `readonly` constants at the top | one place to change things |
| `PROGDIR` with `BASH_SOURCE` | find sibling files regardless of `cwd` |
| `log` / `die` | consistent output, all on stderr |
| `trap cleanup EXIT` | temporary files always removed |
| **`main "$@"` at the bottom** | **the script parses fully before anything runs** |

**`main "$@"` on the last line matters more than it looks.** Bash reads a script incrementally; if you edit a running script, the shell can execute a mixture of old and new lines. Wrapping the work in `main` and calling it last means the whole file is parsed before anything executes.

## Sourcing a library

```bash
# lib/common.sh
log() { printf '[%s] %s\n' "$(date +%T)" "$*" >&2; }
die() { log "FATAL: $*"; exit 1; }

# In the script
readonly PROGDIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
# shellcheck source=lib/common.sh
source "${PROGDIR}/lib/common.sh"
```

`${BASH_SOURCE[0]}` is the script's own path even when sourced, unlike `$0`. That is what makes `PROGDIR` reliable.

## Exam traps

1. **Forgetting `local`**, so a function clobbers the caller's variables.
2. **`local x=$(cmd)`**, which hides the command's exit status.
3. **Expecting `return` to pass back a value.** It passes a status.
4. **Forgetting `shift $((OPTIND-1))`** after `getopts`.
5. **Missing the leading `:`** in the `getopts` option string, so errors are unhandled.
6. **Defining a function after it is called.** Definitions must precede use.
7. **Using `$0` to locate the script's directory** instead of `BASH_SOURCE`.
