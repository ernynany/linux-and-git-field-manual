# Troubleshooting and self-test

## "My pattern does not match anything"

Work down this list; the answer is almost always in the first three:

```bash
# 1. Is it a BRE/ERE problem? Try -E
grep -E 'pattern' file

# 2. Did the shell eat the pattern? Single-quote it
grep 'pattern with $ and *' file

# 3. See exactly what IS there - invisible characters
cat -A file | head
head -1 file | od -c | head

# 4. Case?
grep -i 'pattern' file

# 5. Windows line endings make '$' never match where you expect
file file                      # 'with CRLF line terminators'
sed -i 's/\r$//' file

# 6. Is it really whitespace, or a tab?
grep -P '\t' file
cat -T file

# 7. Is the file what you think it is?
file file
ls -l file
```

**The CRLF case is worth its own note.** A file with Windows line endings has an invisible `\r` before every newline, so `grep 'bash$'` never matches a line ending `bash\r`. `cat -A` shows it as `^M$`.

## "My `sed` changed the wrong thing"

```bash
# Always preview with -n ... p
sed -n 's/old/new/p' file

# See the before and after
diff <(cat file) <(sed 's/old/new/g' file)

# Recover from the backup you made
mv file.bak file
```

If you did not make a backup and the file is a packaged config:

```bash
# RHEL - extract the original from the package
rpm -qf /etc/ssh/sshd_config            # which package owns it
sudo dnf reinstall openssh-server

# Debian/Ubuntu
dpkg -S /etc/ssh/sshd_config
sudo apt install --reinstall -o Dpkg::Options::="--force-confask" openssh-server
```

## "The field numbers are wrong"

Count them against a real line rather than guessing:

```bash
head -1 access.log | awk '{for (i = 1; i <= NF; i++) printf "%d: %s\n", i, $i}'
head -1 /etc/passwd | awk -F: '{for (i = 1; i <= NF; i++) printf "%d: %s\n", i, $i}'
```

Thirty seconds here saves ten minutes of wrong answers.

## "It works in the terminal but not in the script"

| Symptom | Cause | Fix |
| --- | --- | --- |
| `$1` is empty in awk | the awk program is in double quotes | single-quote it |
| pattern matches different files | an unquoted glob | quote the pattern |
| `sort` orders differently | locale | `LC_ALL=C sort` |
| `[a-z]` matches accented letters | locale | `[[:lower:]]` or `LC_ALL=C` |
| works as you, fails in cron | `PATH` and environment | use absolute paths |
| output appears late or not at all | pipe buffering | `stdbuf -oL` |

```bash
# The defensive header for any text-processing script
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
```

## Performance on large files

```bash
# Slow: four processes, and sort buffers everything
awk '{print $1}' huge.log | sort | uniq -c | sort -rn | head

# Fast: one pass, counts held in memory
awk '{c[$1]++} END {for (k in c) print c[k], k}' huge.log | sort -rn | head

# Stop reading early when you only need the start
sed '1000q' huge.log
awk 'NR > 1000 {exit} {print}' huge.log
head -1000 huge.log

# Use -F for literal searches: no regex engine
grep -F 'string' huge.log

# Avoid cat as the first stage
grep x file          # not:  cat file | grep x

# Parallelise across files
find /var/log -name '*.log' -print0 | xargs -0 -P4 grep -l 'pattern'
```

The general rule: **fewer processes, less buffering, stop as early as possible.**

## Choosing the right tool

| The task | Use |
| --- | --- |
| find lines containing text | `grep` |
| find lines, count them | `grep -c` |
| which files contain it | `grep -rl` |
| replace text | `sed` |
| delete or insert lines | `sed` |
| extract a column from delimited data | `cut` |
| extract a column from ragged output | `awk` |
| compare numbers, do arithmetic | `awk` |
| group, count or sum by a key | `awk` with an array |
| remove duplicates, sorted | `sort -u` |
| remove duplicates, keep order | `awk '!seen[$0]++'` |
| frequency ranking | `sort \| uniq -c \| sort -rn` |
| translate or delete characters | `tr` |
| align output into columns | `column -t` |
| compare two sorted lists | `comm` |
| join two files on a key | `join` |

## Self-test

If you can write all of these from memory, the chapter is done. Each is a realistic exam task.

1. Print every account in `/etc/passwd` whose UID is 1000 or greater, as `username:shell`.
2. Show the active (non-comment, non-blank) lines of `/etc/ssh/sshd_config`.
3. Set `PermitRootLogin` to `no`, whether the line is currently commented out, set to `yes`, or absent.
4. From an nginx access log, list the top ten client addresses by number of requests.
5. From the same log, list every request whose path begins `/app/user` **and** whose user agent ends `hacker-bot/1.2"`.
6. Replace every line of a log matching `^container\.web.*Running.*24h$` with `SENSITIVE LINE REMOVED`, keeping a backup.
7. Report total bytes served per client address, in megabytes, sorted descending.
8. Remove duplicate lines from a file without changing the order of what remains.
9. Count how many times each HTTP status code appears, with percentages.
10. Find every file under `/etc` modified more recently than `/var/log/dnf.log`.

Answers, in the same order:

```bash
# 1
awk -F: '$3 >= 1000 && $3 < 65534 {print $1":"$7}' /etc/passwd

# 2
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config

# 3
sudo sed -i.bak -E 's/^#?\s*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
grep -q '^PermitRootLogin no' /etc/ssh/sshd_config || \
  echo 'PermitRootLogin no' | sudo tee -a /etc/ssh/sshd_config

# 4
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# 5
awk '$7 ~ /^\/app\/user/ && $NF ~ /hacker-bot\/1\.2"$/' access.log

# 6
sed -i.bak -E 's/^container\.web.*Running.*24h$/SENSITIVE LINE REMOVED/' server.log

# 7
awk '{b[$1] += $10} END {for (i in b) printf "%15s %10.2f MB\n", i, b[i]/1048576}' \
  access.log | sort -k2 -rn

# 8
awk '!seen[$0]++' file

# 9
awk '{c[$9]++; n++} END {for (k in c) printf "%-5s %7d %6.2f%%\n", k, c[k], c[k]*100/n}' \
  access.log | sort -k2 -rn

# 10
find /etc -newer /var/log/dnf.log -type f 2>/dev/null
```
