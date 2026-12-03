# grep

`grep` prints lines matching a pattern. Its name comes from the `ed` command `g/re/p` — globally, regular expression, print — which tells you exactly what it does.

```bash
grep 'pattern' file
grep 'pattern' file1 file2 file3
command | grep 'pattern'
```

## The flags that matter

| Flag | Effect |
| --- | --- |
| `-i` | ignore case |
| `-v` | **invert** — print non-matching lines |
| `-c` | count matching lines, print no lines |
| `-n` | prefix each line with its number |
| `-l` | print only the **names** of files with a match |
| `-L` | print names of files **without** a match |
| `-w` | match whole words only |
| `-x` | match whole lines only |
| `-o` | print only the matched part, one per line |
| `-r` / `-R` | recurse into directories (`-R` follows symlinks) |
| `-E` | extended regex |
| `-F` | **fixed strings** — no regex at all, and much faster |
| `-P` | Perl-compatible regex |
| `-q` | quiet — no output, just an exit status |
| `-A n` | n lines **after** each match |
| `-B n` | n lines **before** |
| `-C n` | n lines of context either side |
| `-m n` | stop after n matches |
| `-e` | specify a pattern (repeatable) |
| `-f FILE` | read patterns from a file |
| `--include=GLOB` | only search matching filenames |
| `--exclude=GLOB`, `--exclude-dir=` | skip them |
| `-a` | treat binary files as text |
| `-z` | NUL-separated input |

## The combinations you will actually use

```bash
grep -i error /var/log/messages
grep -in error /var/log/messages            # with line numbers
grep -c error /var/log/messages             # just the count
grep -v '^#' /etc/ssh/sshd_config           # drop comments
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config   # drop comments AND blanks
grep -w root /etc/passwd                    # whole word
grep -rn 'TODO' /srv/app/                   # recursive, with line numbers
grep -rl 'api_key' /etc                     # which FILES contain it
grep -A5 -B5 'Segfault' /var/log/messages   # with context
grep -o '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' access.log
```

Context flags are how you read a stack trace or an error that spans several lines:

```bash
grep -A20 'Traceback' /var/log/app.log      # the 20 lines after each traceback
journalctl -u nginx | grep -B3 -A10 'emerg'
```

## `-q` and exit status, for scripts

`grep` exits 0 if it found something, 1 if not, 2 on error. That makes it a test:

```bash
if grep -q '^PermitRootLogin no' /etc/ssh/sshd_config; then
    echo 'root login is disabled'
fi

# The idempotent append - the most useful grep idiom in system administration
grep -qxF 'net.ipv4.ip_forward = 1' /etc/sysctl.conf || \
  echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf

# Fail a script early if a required setting is missing
grep -q 'required_setting' /etc/app.conf || { echo 'not configured' >&2; exit 1; }
```

In `grep -qxF`: `-q` suppresses output, `-x` requires the whole line to match, `-F` treats the pattern as a literal string. Together they mean "is this exact line already present?" — which is precisely what you need before appending.

## `-F` — fixed strings

When the pattern contains regex metacharacters you want taken literally:

```bash
grep -F '192.168.1.1' access.log          # the dots are literal dots
grep -F '$HOME/bin' ~/.bashrc
grep -F '[ERROR]' app.log                 # brackets are literal
grep -Ff ip-blocklist.txt access.log      # every line of the file as a literal pattern
```

`-F` is also substantially faster on large files, because no regex engine is involved. Use it whenever you are searching for a plain string.

## Multiple patterns

```bash
grep -e 'error' -e 'warning' -e 'critical' /var/log/messages
grep -E 'error|warning|critical' /var/log/messages      # usually cleaner

# From a file, one pattern per line
grep -f patterns.txt /var/log/messages

# AND, by chaining
grep 'nginx' access.log | grep '500'
grep -E 'nginx.*500|500.*nginx' access.log    # order-independent, one pass
```

There is no AND operator in `grep`. Chain two greps, or use `awk`.

## Searching a directory tree

```bash
grep -rn 'pattern' /etc
grep -rn --include='*.conf' 'Listen' /etc
grep -rn --exclude-dir={.git,node_modules,venv} 'TODO' /srv/app
grep -rl 'password' /etc 2>/dev/null
grep -ril 'api_key' . --include='*.py'
```

The `--exclude-dir` list matters: without it, a recursive grep of a project spends most of its time in `.git` and `node_modules`.

For very large trees, `grep -r` is slow. If `ripgrep` is available it is dramatically faster and respects `.gitignore`:

```bash
rg 'pattern'                    # recursive by default
rg -i 'pattern' --type conf
```

It is not installed by default on either family and will not be on an exam, so know `grep -r` properly.

## Compressed and binary files

```bash
zgrep -i error /var/log/messages-*.gz
bzgrep 'pattern' archive.bz2
xzgrep 'pattern' archive.xz

# Search both current and rotated logs together
grep -i error /var/log/messages; zgrep -i error /var/log/messages-*.gz

grep -a 'pattern' /var/log/binary.log       # treat binary as text
grep -c '' file                             # count lines, including unmatched
strings binary | grep 'pattern'             # the safer approach
```

## Worked examples from real tasks

```bash
# Accounts with a real login shell
grep -vE '/(nologin|false)$' /etc/passwd

# Accounts with UID >= 1000 (ordinary users)
awk -F: '$3 >= 1000 && $3 < 65534' /etc/passwd     # grep cannot compare numbers

# Which users have no password set
sudo awk -F: '$2 == "" {print $1}' /etc/shadow

# Locked accounts
sudo grep -E '^[^:]+:[!*]' /etc/shadow | cut -d: -f1

# Failed SSH logins, and the top offending addresses
sudo grep 'Failed password' /var/log/secure | \
  grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -rn | head

# Active configuration directives only
grep -Ev '^\s*(#|$)' /etc/httpd/conf/httpd.conf

# Which config file sets a directive
grep -rn 'PermitRootLogin' /etc/ssh/

# Find hard-coded secrets
grep -rniE '(password|secret|api[_-]?key)\s*[=:]' /srv/app --include='*.py'

# HTTP 5xx responses in an nginx access log (status is field 9)
awk '$9 ~ /^5/' /var/log/nginx/access.log
```

Notice how often the answer switches to `awk`: **`grep` matches text, it cannot compare numbers.** `grep '$3 >= 1000'` is meaningless. The moment a task involves a numeric comparison or a specific field, reach for `awk`.

## Colour and readability

```bash
grep --color=auto 'pattern' file            # usually aliased already
grep --color=always 'pattern' file | less -R
alias grep='grep --color=auto'
```

`--color=always` with `less -R` keeps the highlighting through a pager, which makes long log reviews much easier.

## Exam traps

1. **Forgetting `-E`** and wondering why `(a|b)` does not work.
2. **`grep` cannot do numeric comparison.** Use `awk`.
3. **No AND operator.** Chain greps.
4. **Unquoted patterns** get expanded by the shell.
5. **`-r` without `--exclude-dir`** descends into `.git` and takes minutes.
6. **`grep -c` counts matching LINES, not matches.** For matches, use `grep -o pattern file | wc -l`.
7. **Rotated logs are compressed.** A plain `grep /var/log/*` silently misses them.
