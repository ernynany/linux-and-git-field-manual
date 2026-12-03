# Arrays and parameter expansion

Parameter expansion does in the shell, with no subprocess, what most people reach for `sed`, `cut` or `basename` to do. It is faster and it is one of the clearest signs of someone who actually knows bash.

## Indexed arrays

```bash
fruits=(apple banana cherry)
fruits+=(date)                       # append
fruits[10]="fig"                     # sparse: indices need not be contiguous

echo "${fruits[0]}"                  # apple
echo "${fruits[-1]}"                 # fig  (last element)
echo "${fruits[@]}"                  # all elements, each a separate word
echo "${#fruits[@]}"                 # 5    (count, NOT the highest index)
echo "${!fruits[@]}"                 # 0 1 2 3 10   (the indices)
echo "${fruits[@]:1:2}"              # banana cherry  (slice)

unset 'fruits[1]'
unset fruits
```

**`"${array[@]}"` with quotes is almost always what you want.** Without quotes, elements containing spaces split into several words; `"${array[*]}"` joins them all into one.

```bash
files=("my report.txt" "notes.txt")
for f in "${files[@]}"; do echo "[$f]"; done
#   [my report.txt]
#   [notes.txt]

for f in ${files[@]}; do echo "[$f]"; done     # WRONG
#   [my]
#   [report.txt]
#   [notes.txt]
```

Building arrays from commands:

```bash
# mapfile / readarray - the clean way (bash 4+)
mapfile -t lines < /etc/passwd            # -t strips the trailing newline
mapfile -t services < <(systemctl list-units --type=service --no-legend \
                          | awk '{print $1}')
echo "${#services[@]} services"

# Null-delimited, safe with any filename
mapfile -d '' -t logs < <(find /var/log -name '*.log' -print0)

# Splitting a string on a delimiter
IFS=',' read -ra parts <<< "a,b,c"
echo "${parts[1]}"                        # b

IFS=':' read -ra pathdirs <<< "$PATH"
printf '%s\n' "${pathdirs[@]}"
```

**`mapfile -t` is the correct way to read lines into an array.** The `-t` is essential, otherwise every element keeps its newline.

## Associative arrays (bash 4+)

```bash
declare -A config                    # MUST declare before use
config[host]="web01"
config[port]=8080
config=([host]="web01" [port]=8080 [env]="prod")

echo "${config[host]}"               # web01
echo "${!config[@]}"                 # the keys
echo "${config[@]}"                  # the values
echo "${#config[@]}"                 # 3

for key in "${!config[@]}"; do
    printf '%-8s = %s\n' "$key" "${config[$key]}"
done

[[ -v config[host] ]] && echo "host is set"
unset 'config[port]'
```

**Without `declare -A`, bash treats `config[host]` as an indexed array** and `host` evaluates arithmetically to 0 — so every key overwrites index 0. The failure is silent and extremely confusing.

A practical use: counting.

```bash
declare -A count
while IFS= read -r line; do
    ip="${line%% *}"
    (( count[$ip]++ ))
done < /var/log/nginx/access.log

for ip in "${!count[@]}"; do
    printf '%6d %s\n' "${count[$ip]}" "$ip"
done | sort -rn | head
```

## Parameter expansion — the reference

| Expansion | Does |
| --- | --- |
| `${var:-default}` | use `default` if unset or empty |
| `${var-default}` | use `default` only if **unset** (empty is kept) |
| `${var:=default}` | **assign** the default if unset or empty |
| `${var:?message}` | **exit with an error** if unset or empty |
| `${var:+value}` | use `value` **only if `var` is set** |
| `${#var}` | the string's length |
| `${var:offset}` | substring from offset |
| `${var:offset:length}` | substring |
| **`${var#pattern}`** | **remove the shortest match from the front** |
| **`${var##pattern}`** | **remove the longest match from the front** |
| **`${var%pattern}`** | **remove the shortest match from the end** |
| **`${var%%pattern}`** | **remove the longest match from the end** |
| `${var/old/new}` | replace the **first** match |
| `${var//old/new}` | replace **all** matches |
| `${var/#old/new}` | replace only at the start |
| `${var/%old/new}` | replace only at the end |
| `${var^}` / `${var^^}` | upper-case first / all |
| `${var,}` / `${var,,}` | lower-case first / all |
| `${!prefix*}` | names of all variables starting with `prefix` |

**Remember the shapes:** `#` is on the left of a US keyboard number and strips from the **front**; `%` is on the right and strips from the **end**. Doubling the character makes it greedy.

```bash
path="/var/log/nginx/access.log.gz"

echo "${path##*/}"      # access.log.gz    <- basename
echo "${path%/*}"       # /var/log/nginx   <- dirname
echo "${path##*.}"      # gz               <- the extension
echo "${path%.*}"       # /var/log/nginx/access.log  <- drop one extension
echo "${path%%.*}"      # /var/log/nginx/access      <- drop all extensions
echo "${path#/var/}"    # log/nginx/access.log.gz
```

**`${path##*/}` and `${path%/*}` replace `basename` and `dirname`** with no subprocess. In a loop over ten thousand files, that difference is measurable.

```bash
file="report-2026-12-01.csv"
echo "${file%.csv}"              # report-2026-12-01
echo "${file//-/_}"              # report_2026_12_01.csv
echo "${file:7:10}"              # 2026-12-01
echo "${#file}"                  # 24
echo "${file^^}"                 # REPORT-2026-12-01.CSV

# Trimming whitespace, no subprocess
s="   hello   "
s="${s#"${s%%[![:space:]]*}"}"   # leading
s="${s%"${s##*[![:space:]]}"}"   # trailing
printf '[%s]\n' "$s"             # [hello]

# Strip a percent sign from df output
pct="87%"
echo "${pct%\%}"                 # 87

# Defaults in practice
readonly LOGDIR="${LOGDIR:-/var/log/myapp}"
readonly DEBUG="${DEBUG:-0}"
readonly API_KEY="${API_KEY:?API_KEY must be set in the environment}"
```

## Indirect expansion and name references

```bash
name="HOME"
echo "${!name}"                  # /root   <- the value of $HOME

# Nameref (bash 4.3+), cleaner for functions
append_to() {
    local -n arr=$1
    arr+=("$2")
}
mylist=()
append_to mylist "item"
echo "${mylist[0]}"              # item
```

## A worked example

```bash
#!/usr/bin/env bash
# summarise-logs.sh - per-extension file counts and sizes in a directory
set -euo pipefail

readonly DIR="${1:-/var/log}"
declare -A count size

while IFS= read -r -d '' f; do
    base="${f##*/}"                      # basename
    ext="${base##*.}"                    # extension
    [[ "$ext" == "$base" ]] && ext="(none)"
    (( count[$ext]++ ))
    (( size[$ext] += $(stat -c%s "$f") ))
done < <(find "$DIR" -maxdepth 2 -type f -print0 2>/dev/null)

printf '%-12s %8s %12s\n' EXT FILES BYTES
for ext in "${!count[@]}"; do
    printf '%-12s %8d %12d\n' "$ext" "${count[$ext]}" "${size[$ext]}"
done | sort -k3 -rn
```

```bash
./summarise-logs.sh /var/log
#   EXT             FILES        BYTES
#   log                47     38291044
#   gz                112      9014882
#   (none)             23       402111
#   journal             4       134217
```

Every expansion in that script — `${f##*/}`, `${base##*.}`, `${!count[@]}` — avoids a subprocess that a naive version would spawn per file.

## Exam traps

1. **Forgetting `declare -A`** for an associative array.
2. **Unquoted `${array[@]}`.**
3. **Confusing `${#arr[@]}`** (count) with the highest index, on a sparse array.
4. **`mapfile` without `-t`**, leaving newlines on every element.
5. **Mixing up `#` and `%`** — front versus end.
6. **Mixing up `#` and `##`** — shortest versus longest match.
7. **Using `${var:-x}` when you meant `${var:=x}`** — the first does not assign.
8. **Associative arrays on bash 3**, which macOS still ships.
