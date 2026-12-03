# awk fundamentals

`awk` is a small programming language for text in columns. It is the tool to reach for the moment a task involves **fields**, **numeric comparison**, or **arithmetic** — all three of which `grep` and `sed` cannot do.

## The model

`awk` reads input one **record** at a time (a line, by default) and splits each record into **fields** (on whitespace, by default). For every record it checks your **patterns**; where a pattern matches, it runs the matching **action**.

```
awk 'PATTERN { ACTION }' file
```

- A pattern with no action means `{ print }`.
- An action with no pattern runs on **every** record.

```bash
awk '{print}' file                 # print every line - same as cat
awk '/error/' file                 # pattern only - same as grep error
awk '{print $1}' file              # action only - the first field of every line
awk '/error/ {print $1}' file      # both
```

## Fields

| Variable | Is |
| --- | --- |
| `$0` | the entire record (the whole line) |
| `$1`, `$2`, `$3` … | field 1, 2, 3 |
| `$NF` | the **last** field |
| `$(NF-1)` | the second to last |
| `NF` | the **number** of fields on this line |
| `NR` | the record number — line number overall |
| `FNR` | the record number within the current file |
| `FS` | input field separator (default: whitespace) |
| `OFS` | output field separator (default: space) |
| `RS` | input record separator (default: newline) |
| `ORS` | output record separator (default: newline) |
| `FILENAME` | the current file's name |

```bash
awk '{print $1, $3}' file          # fields 1 and 3, comma = OFS between them
awk '{print $NF}' file             # last field of every line
awk '{print NF}' file              # how many fields on each line
awk '{print NR, $0}' file          # number every line, like cat -n
awk 'NR==5' file                   # just line 5
awk 'NR>=10 && NR<=20' file        # lines 10 to 20
awk 'END {print NR}' file          # count lines, like wc -l
```

**`print $1, $3` versus `print $1 $3`** — the comma inserts `OFS` (a space); without it the fields are concatenated with nothing between. This catches everyone once.

## Field separators

```bash
awk -F: '{print $1}' /etc/passwd            # colon separated
awk -F, '{print $2}' data.csv               # comma
awk -F'\t' '{print $1}' data.tsv            # tab
awk -F'[,:]' '{print $2}' file              # a regex: comma OR colon
awk -F' +' '{print $2}' file                # one or more spaces
awk 'BEGIN {FS=":"} {print $1}' /etc/passwd # the same as -F:
awk 'BEGIN {FS=":"; OFS="-"} {print $1,$3}' /etc/passwd   # change both
```

The default separator is special: **runs of whitespace**, with leading and trailing whitespace ignored. That is why `awk '{print $1}'` works correctly on the ragged output of `ps` and `ls` where `cut -d' '` fails completely.

```bash
ps aux | awk '{print $2, $11}'        # works, despite variable spacing
ps aux | cut -d' ' -f2                # does not - consecutive spaces count
```

This is the single best reason to learn `awk`.

## Patterns

```bash
# Regular expression against the whole line
awk '/error/' file
awk '!/debug/' file                      # NOT matching

# Regular expression against one field
awk '$1 ~ /^web/' file                   # field 1 starts with 'web'
awk '$5 !~ /ok/' file                    # field 5 does not contain 'ok'

# Numeric and string comparison
awk -F: '$3 >= 1000' /etc/passwd         # UID at least 1000
awk -F: '$3 == 0 {print $1}' /etc/passwd # every account with UID 0
awk '$NF == "/bin/bash"' /etc/passwd
awk 'NF > 5' file                        # lines with more than 5 fields
awk 'NF == 0' file                       # blank lines
awk 'length($0) > 80' file               # lines longer than 80 characters

# Combining
awk -F: '$3 >= 1000 && $3 < 65534' /etc/passwd
awk '$1 == "ERROR" || $1 == "FATAL"' app.log

# Ranges, like sed
awk '/BEGIN/,/END/' file
awk 'NR==10, NR==20' file
```

The comparison operators are `==`, `!=`, `<`, `<=`, `>`, `>=` for both numbers and strings, plus `~` and `!~` for regex match. `awk` decides numeric or string comparison by what the data looks like, which is almost always what you want.

## `BEGIN` and `END`

`BEGIN` runs before the first record, `END` after the last:

```bash
awk 'BEGIN {print "Starting"} {print} END {print "Done:", NR, "lines"}' file

# A formatted report
awk -F: 'BEGIN {printf "%-20s %s\n", "USER", "SHELL"}
         $3 >= 1000 {printf "%-20s %s\n", $1, $NF}' /etc/passwd

# Sum a column
awk '{sum += $1} END {print sum}' numbers.txt

# Average
awk '{sum += $1} END {if (NR > 0) print sum/NR}' numbers.txt

# Count lines without wc
awk 'END {print NR}' file
```

`BEGIN` is also where you set `FS`, `OFS` and any initial variables — and `BEGIN` alone, with no input file, makes `awk` a calculator:

```bash
awk 'BEGIN {print 2^10}'               # 1024
awk 'BEGIN {printf "%.2f\n", 22/7}'    # 3.14
```

## `print` and `printf`

```bash
awk '{print $1, $2}' file              # fields separated by OFS
awk '{print $1 " -> " $2}' file        # explicit string concatenation
awk '{print}' file                     # the whole line

# printf gives you control, and no automatic newline
awk '{printf "%s has %d items\n", $1, $2}' file
awk '{printf "%-20s %10.2f\n", $1, $2}' file     # left-aligned, then right
awk '{printf "%5d %s\n", NR, $0}' file
```

| Specifier | Prints |
| --- | --- |
| `%s` | a string |
| `%d` | an integer |
| `%f` | a float; `%.2f` for two decimals |
| `%e` | scientific notation |
| `%x` | hexadecimal |
| `%%` | a literal percent sign |
| `%-20s` | left-aligned in 20 columns |
| `%10d` | right-aligned in 10 columns |

`printf` is what turns `awk` output into something you can hand to someone. **`printf` does not add a newline** — you must write `\n` yourself.

## Variables and arithmetic

```bash
awk '{x = $1 * 2; print x}' file
awk '{total = total + $1} END {print total}' file
awk '{total += $1} END {print total}' file            # shorthand
awk '{print $1, $2, $1+$2}' file
awk '{print $1/1024 " MB"}' file
awk '{printf "%.1f%%\n", ($2/$3)*100}' file

# Pass a shell variable in with -v
threshold=100
awk -v t="$threshold" '$2 > t' file
awk -v user="$USER" '$1 == user' /etc/passwd
awk -v OFS='\t' '{print $1, $2}' file
```

**Use `-v` rather than embedding shell variables in the awk program.** Writing `awk "{print \$1 > $file}"` with double quotes invites the shell to mangle `$1`; `-v` keeps the program in single quotes and passes the value cleanly.

Variables need no declaration. An unset variable is `0` in numeric context and `""` in string context, which is why `total += $1` works without initialising `total`.

## Built-in functions

```bash
# String functions
awk '{print length($0)}' file               # length of the line
awk '{print toupper($1), tolower($2)}' file
awk '{print substr($0, 1, 10)}' file        # first 10 characters
awk '{print index($0, "error")}' file       # position of a substring
awk '{gsub(/old/, "new"); print}' file      # global substitute in $0
awk '{sub(/^ +/, ""); print}' file          # first match only
awk '{n = split($0, parts, ":"); print parts[1], n}' file

# Numeric functions
awk '{print int($1)}' file
awk 'BEGIN {print sqrt(16), int(3.9), 2^8}'

# System and time
awk 'BEGIN {print strftime("%Y-%m-%d")}'    # gawk
awk '{print; system("")}'                   # force a flush, useful when tailing
```

`gsub` and `sub` modify `$0` in place, so a bare `print` afterwards shows the changed line. This makes `awk` a capable replacement for `sed` when you also need field logic.

## Reading a script from a file

For anything longer than one line, keep the program in a file:

```bash
cat > report.awk <<'EOF'
BEGIN { FS=":"; printf "%-15s %-6s %s\n", "USER", "UID", "SHELL" }
$3 >= 1000 && $3 < 65534 { printf "%-15s %-6d %s\n", $1, $3, $7; count++ }
END { print "---"; print count " regular users" }
EOF

awk -f report.awk /etc/passwd
```

## Exam traps

1. **Double quotes around the awk program.** The shell expands `$1` to nothing. **Always single-quote.**
2. **`print $1 $2` versus `print $1, $2`.** The comma gives you a separator; without it the fields run together.
3. **`-F` only sets the input separator.** To change the output too, set `OFS`.
4. **Fields are 1-indexed**, and `$0` is the whole line.
5. **`printf` needs an explicit `\n`.**
6. **`awk` ignores leading whitespace with the default FS** but not with `-F' '`. The two are different.
7. **`$NF` is the last field; `NF` is how many there are.** Dropping the `$` is a classic slip.
