# awk programs: logic, arrays and reporting

## Control flow

`awk` has the control structures you would expect from C:

```bash
# if / else
awk '{ if ($3 > 100) print $1, "HIGH"; else print $1, "ok" }' file

awk -F: '{
  if      ($3 == 0)     type = "root"
  else if ($3 < 1000)   type = "system"
  else                  type = "regular"
  printf "%-15s %s\n", $1, type
}' /etc/passwd

# The ternary form, often neater
awk -F: '{print $1, ($3 < 1000 ? "system" : "user")}' /etc/passwd

# while and for
awk '{ i = 1; while (i <= NF) { print $i; i++ } }' file
awk '{ for (i = 1; i <= NF; i++) print i, $i }' file
awk '{ for (i = NF; i >= 1; i--) printf "%s ", $i; print "" }' file   # reverse fields

# next: skip to the next record
awk '/^#/ { next } { print }' file

# exit: stop processing, END still runs
awk 'NR > 100 { exit } { print }' file
```

`next` is the idiomatic way to skip comment and blank lines at the top of a program, keeping the rest of the logic uncluttered:

```bash
awk '/^[[:space:]]*#/ || NF == 0 { next } { print NR": "$0 }' /etc/ssh/sshd_config
```

## Arrays — where awk becomes genuinely powerful

`awk` arrays are **associative**: the index is a string, not a number. This makes counting and grouping trivial, and it is the feature that replaces long pipelines of `sort | uniq -c | sort -rn`.

```bash
# Count occurrences of each value in field 1
awk '{count[$1]++} END {for (k in count) print count[k], k}' file

# Sorted, highest first
awk '{count[$1]++} END {for (k in count) print count[k], k}' file | sort -rn

# Sum a value per key
awk '{sum[$1] += $2} END {for (k in sum) printf "%-20s %10.2f\n", k, sum[k]}' file

# Count unique values
awk '{seen[$1]} END {print length(seen)}' file

# Deduplicate, preserving the original order - this is a classic
awk '!seen[$0]++' file
```

**`awk '!seen[$0]++'` deserves its own explanation** because it looks like noise and is one of the most useful one-liners in Unix. For each line: `seen[$0]` is 0 the first time (so `!0` is true, and the line prints), then `++` makes it 1; on every later occurrence it is non-zero, so `!` is false and the line is skipped. The result is `sort -u` **without sorting** — duplicates removed, original order kept.

More array work:

```bash
# Group and count, with a header and a total
awk '{ svc[$5]++ }
     END {
       printf "%-20s %s\n", "SERVICE", "COUNT"
       for (s in svc) { printf "%-20s %d\n", s, svc[s]; total += svc[s] }
       printf "%-20s %d\n", "TOTAL", total
     }' /var/log/messages

# Two-dimensional: awk joins the indices with SUBSEP
awk '{ m[$1,$2]++ } END { for (k in m) { split(k, a, SUBSEP); print a[1], a[2], m[k] } }' file

# Check membership
awk 'BEGIN{ a["x"]=1 } "x" in a { print "found" }' /dev/null

# Delete an entry
awk '{ delete count[$1] }' file
```

## Several files at once

`FNR` resets per file while `NR` keeps counting, and that difference powers the most useful multi-file idiom — comparing two files:

```bash
# Lines in file2 that are NOT in file1
awk 'NR==FNR { seen[$0]; next } !($0 in seen)' file1 file2

# Lines present in both
awk 'NR==FNR { seen[$0]; next } $0 in seen' file1 file2

# Look up a value from one file while processing another
awk -F: 'NR==FNR { shell[$1] = $7; next } { print $1, shell[$1] }' /etc/passwd users.txt

# Print each file's name and line count
awk 'FNR==1 { print "==> " FILENAME }  { print FNR, $0 }' file1 file2
```

The `NR==FNR { ...; next }` block means "while reading the first file, do this and skip the rest of the program". Everything after it runs only for the second and subsequent files. It is worth memorising as a shape.

## Changing the record separator

Setting `RS` lets `awk` work on paragraphs or on whole files:

```bash
# Records separated by blank lines (paragraph mode)
awk 'BEGIN{RS=""} /error/ {print; print "---"}' logfile

# The whole file as one record
awk 'BEGIN{RS="\0"} {gsub(/foo\nbar/, "replaced"); print}' file

# Comma-separated records, one per line out
awk 'BEGIN{RS=","; ORS="\n"} {print}' data.txt
```

Paragraph mode (`RS=""`) is the clean way to process `ini`-style blocks, `ssh_config` host stanzas or `dmidecode` output.

## Writing to several files

```bash
# Split a log by severity, in one pass
awk '/ERROR/ {print > "errors.log"}
     /WARN/  {print > "warnings.log"}
     /INFO/  {print > "info.log"}' app.log

# Split by a field value
awk -F, '{print > ($1 ".csv")}' data.csv

# Pipe to a command
awk '{print $1 | "sort -u"}' file
awk 'END {close("sort -u")}' file
```

One pass through a large log writing several output files beats three separate `grep` runs.

## Complete worked reports

```bash
# Disk usage summary from df
df -h | awk 'NR>1 && $1 !~ /tmpfs/ {
  gsub(/%/,"",$5)
  status = ($5 > 90) ? "CRITICAL" : ($5 > 75 ? "WARN" : "ok")
  printf "%-25s %6s %6s%% %s\n", $1, $2, $5, status
}'

# Top 10 memory consumers, with a total
ps aux | awk 'NR>1 { mem[$11] += $6 }
  END { for (p in mem) printf "%10.1f MB  %s\n", mem[p]/1024, p }' | sort -rn | head

# Users by login shell
awk -F: '{shell[$7]++} END {for (s in shell) printf "%-20s %d\n", s, shell[s]}' \
  /etc/passwd | sort -k2 -rn

# nginx: requests per status code, with percentages
awk '{code[$9]++; total++}
     END {
       for (c in code) printf "%-6s %7d  %5.2f%%\n", c, code[c], code[c]*100/total
     }' /var/log/nginx/access.log | sort -k2 -rn

# nginx: bandwidth per client address
awk '{bytes[$1] += $10} END {for (ip in bytes) printf "%15s %12.2f MB\n", ip, bytes[ip]/1048576}' \
  /var/log/nginx/access.log | sort -k2 -rn | head

# Average response time, if it is the last field
awk '{sum += $NF; n++} END {if (n) printf "avg %.3f s over %d requests\n", sum/n, n}' \
  /var/log/nginx/access.log

# Find the longest line, and where it is
awk 'length > max {max = length; line = NR; text = $0}
     END {print "line " line " (" max " chars): " substr(text,1,60) "..."}' file
```

## awk as a `cut` that actually works

```bash
# ps output has variable spacing - cut fails, awk does not
ps aux | awk '$3 > 5.0 {print $2, $3, $11}'        # processes over 5% CPU

# ss output
ss -tulpn | awk 'NR>1 {print $1, $5}'

# ls output - though you should prefer find
ls -l | awk '$5 > 1048576 {print $9, $5}'

# Extract a column from mixed-width output
lsblk -b | awk 'NR>1 {print $1, $4/1024/1024/1024 " GB"}'
```

## Exam traps

1. **`for (k in array)` has no defined order.** Pipe to `sort` if order matters.
2. **`length(array)` is a GNU extension.** Portable code counts with `n++` in the loop.
3. **Writing to a file inside awk uses `>` once** — it truncates on the first write and appends after, which is the opposite of the shell's behaviour and surprises people.
4. **`$0` changes after `gsub` or after assigning to a field**, and assigning to any field rebuilds `$0` using `OFS`.
5. **`awk` and `gawk` differ.** `mawk` on minimal Debian lacks `strftime` and some gawk functions. Check with `awk --version`.
6. **Comparing a string field numerically.** `$3 > "100"` is a string comparison; `$3 > 100` is numeric. Quotes change the meaning.
