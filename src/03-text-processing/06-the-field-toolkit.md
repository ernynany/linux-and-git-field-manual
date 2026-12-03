# The field toolkit

Small, fast tools that each do one thing. They compose into pipelines that would take a page of code in a programming language.

## `cut` — extract columns

```bash
cut -d: -f1 /etc/passwd            # field 1, colon delimited
cut -d: -f1,3 /etc/passwd          # fields 1 and 3
cut -d: -f1-3 /etc/passwd          # a range
cut -d: -f3- /etc/passwd           # field 3 to the end
cut -d: -f1 --complement /etc/passwd   # everything EXCEPT field 1
cut -c1-10 file                    # characters 1 to 10
cut -c5- file                      # from character 5
cut -d, -f2 --output-delimiter=' ' data.csv
```

**`cut` has one serious limitation: the delimiter is a single character and repeats are not collapsed.** On output with variable spacing — `ps`, `ls -l`, `df` — it simply does not work:

```bash
ps aux | cut -d' ' -f2        # produces mostly empty output
ps aux | awk '{print $2}'     # works

# You can pre-squeeze the spaces, but awk is cleaner
ps aux | tr -s ' ' | cut -d' ' -f2
```

Use `cut` for genuinely delimited data (`/etc/passwd`, CSV, TSV) and `awk` for everything else.

## `sort`

```bash
sort file                      # lexicographic
sort -n file                   # NUMERIC - 2 sorts before 10
sort -h file                   # human sizes: 2K before 1M
sort -r file                   # reverse
sort -u file                   # unique: sort and remove duplicates
sort -f file                   # fold case
sort -b file                   # ignore leading blanks
sort -V file                   # version sort: v1.9 before v1.10
sort -R file                   # random shuffle

sort -k2 file                  # by field 2 to the end of the line
sort -k2,2 file                # by field 2 ONLY
sort -t: -k3,3n /etc/passwd    # colon separated, numeric on field 3
sort -k2,2 -k1,1 file          # field 2, then field 1 as a tie-break
sort -k3,3nr file              # field 3, numeric, descending

sort -o file file              # safe in-place sort
sort -c file                   # is it already sorted?
sort -m sorted1 sorted2        # merge two already-sorted files
```

**`-n` versus the default is the most common sorting bug.** Without `-n`, `10` sorts before `9` because it compares character by character.

**`-k2` versus `-k2,2`** is the second most common. `-k2` means "from field 2 to the end of the line"; `-k2,2` means field 2 alone. When a sort gives unexpected results, this is usually why.

`-h` is the one people do not know and should:

```bash
du -sh /var/* | sort -h        # correctly orders 900K, 2M, 1G
df -h | sort -h -k5
```

## `uniq` — and why it needs `sort` first

`uniq` only collapses **adjacent** duplicate lines. Unsorted input gives wrong answers, which is why `sort | uniq` is almost always written together.

```bash
sort file | uniq               # remove duplicates
sort file | uniq -c            # with a count of each
sort file | uniq -d            # only lines that appeared more than once
sort file | uniq -u            # only lines that appeared exactly once
sort file | uniq -i            # case insensitive
uniq -f1 file                  # skip the first field when comparing
uniq -w10 file                 # compare only the first 10 characters

# The canonical frequency pipeline
sort file | uniq -c | sort -rn | head -20
```

That last line — **sort, count, sort by count, take the top** — is the most-used pipeline in log analysis, and worth knowing by heart.

```bash
# Top client addresses in an access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Most frequent error messages
grep -i error /var/log/messages | awk '{$1=$2=$3=""; print}' | \
  sort | uniq -c | sort -rn | head

# Which shells are in use
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn
```

Remember the `awk` alternative from the previous section — `awk '{c[$1]++} END{for(k in c) print c[k], k}'` does the same in one pass and is faster on large files.

## `tr` — translate and delete characters

`tr` works on **characters**, not strings or lines, and only reads stdin.

```bash
tr 'a-z' 'A-Z' < file          # uppercase
tr '[:lower:]' '[:upper:]' < file
tr -d '\r' < file              # strip carriage returns
tr -d '[:space:]' < file       # remove all whitespace
tr -s ' ' < file               # SQUEEZE runs of spaces into one
tr -s '\n' < file              # collapse blank lines
tr ':' '\n' <<< "$PATH"        # split PATH onto separate lines
tr -c '[:alnum:]' '_' < file   # replace everything NOT alphanumeric
tr -cd '[:print:]\n' < file    # strip non-printable characters
```

```bash
# A random password
tr -dc 'A-Za-z0-9!@#$%' < /dev/urandom | head -c 20; echo

# Count words by frequency
tr -cs '[:alpha:]' '\n' < book.txt | tr '[:upper:]' '[:lower:]' | \
  sort | uniq -c | sort -rn | head
```

`tr` cannot do strings: `tr 'cat' 'dog'` maps c→d, a→o, t→g. For string replacement use `sed`.

## `paste`, `join` and `comm`

```bash
# paste: merge files side by side
paste file1 file2              # tab separated
paste -d, file1 file2          # comma
paste -s file                  # all lines onto ONE line
paste -d' ' -s file
paste - - < file               # pair up consecutive lines

# join: a relational join on a common field
join file1 file2               # on field 1 - BOTH MUST BE SORTED
join -t: -1 1 -2 1 users.txt shells.txt
join -a1 file1 file2           # also show unmatched lines from file1
join -t, -1 2 -2 1 a.csv b.csv # field 2 of a, field 1 of b

# comm: compare two sorted files, three columns
comm sorted1 sorted2           # col1: only in 1, col2: only in 2, col3: both
comm -12 sorted1 sorted2       # only lines in BOTH
comm -23 sorted1 sorted2       # only in file1
comm -13 sorted1 sorted2       # only in file2
```

`comm` is the quickest way to compare two package lists or two user lists, and the suppression flags read backwards until you learn them: **the numbers say which columns to hide.**

```bash
# Packages on host1 that are missing on host2
ssh host1 'rpm -qa | sort' > /tmp/h1
ssh host2 'rpm -qa | sort' > /tmp/h2
comm -23 /tmp/h1 /tmp/h2
```

`join` requires both inputs sorted on the join field. If the output is empty or wrong, that is almost always the reason.

## `column`, `fmt`, `fold`, `pr`

```bash
column -t file                       # align into columns - makes output readable
column -t -s: /etc/passwd
mount | column -t
df -h | column -t

fold -w 80 file                      # hard-wrap at 80 characters
fold -s -w 80 file                   # wrap at spaces instead of mid-word
fmt -w 72 file                       # reflow paragraphs
pr -t -3 file                        # three columns
nl file                              # number lines
```

`column -t` is the one to remember: piping almost any ragged output through it turns a mess into a table.

## `split` and `csplit`

```bash
split -l 1000 big.log part-           # 1000 lines per file
split -b 100M big.iso part-           # 100 MB chunks
split -n 4 file part-                 # into 4 pieces
split -d -l 1000 big.log part-        # numeric suffixes
cat part-* > reassembled              # put it back together

csplit file '/^CHAPTER/' '{*}'        # split at every pattern match
```

## `shuf`, `head`, `tail`, `tac`, `rev`

```bash
shuf file                     # random order
shuf -n 5 file                # 5 random lines
shuf -i 1-100 -n 10           # 10 random numbers
tac file                      # reverse line order
rev file                      # reverse the CHARACTERS of each line
```

`rev` has one classic use — extracting the last fields of a line when the count varies:

```bash
echo 'a.b.c.example.com' | rev | cut -d. -f1-2 | rev    # example.com
```

## `xargs` — turning a list into arguments

```bash
find . -name '*.log' | xargs rm -f              # breaks on spaces
find . -name '*.log' -print0 | xargs -0 rm -f   # correct

cat hosts.txt | xargs -I{} ssh {} 'uptime'
cat urls.txt | xargs -n1 -P4 curl -sO           # 4 downloads in parallel
xargs -a list.txt -I{} echo 'Processing {}'
seq 1 10 | xargs -n3                            # group into threes
ls *.txt | xargs -t -I{} mv {} /archive/        # -t echoes each command first
```

| Flag | Effect |
| --- | --- |
| `-0` | input is NUL separated (pairs with `find -print0`) |
| `-n N` | at most N arguments per command |
| `-I{}` | substitute `{}` with each item, one at a time |
| `-P N` | run N commands in parallel |
| `-t` | print each command before running it |
| `-r` | do nothing if the input is empty |
| `-p` | prompt before each command |

**Always use `-print0` with `-0`.** Without it, a filename containing a space becomes two arguments, and `rm` deletes the wrong things.

## A pipeline cookbook

```bash
# Sum a column
awk '{s+=$1} END{print s}' numbers.txt

# Unique values in a CSV column
cut -d, -f3 data.csv | sort -u

# Count entries per group, top 10
cut -d, -f1 data.csv | sort | uniq -c | sort -rn | head -10

# Longest lines
awk '{print length, $0}' file | sort -rn | head -5 | cut -d' ' -f2-

# Remove duplicate lines, keep original order
awk '!seen[$0]++' file

# Transpose a two-column file into one line
paste -s -d' ' file

# Second-to-last field of each line
awk '{print $(NF-1)}' file

# Strip comments and blanks from a config
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config

# Make any ragged output readable
<command> | column -t
```

## Exam traps

1. **`uniq` without `sort`.** Only adjacent duplicates are collapsed.
2. **`sort` without `-n`** on numbers gives `1, 10, 2`.
3. **`-k2` includes everything to end of line.** Use `-k2,2`.
4. **`cut -d' '` on `ps` or `df` output.** Use `awk`.
5. **`join` on unsorted files** silently returns nothing useful.
6. **`xargs` without `-0`** breaks on filenames with spaces.
7. **`tr` does characters, not strings.** Use `sed` for string replacement.
