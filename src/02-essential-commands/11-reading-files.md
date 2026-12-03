# Reading files

## `cat` and its relatives

```bash
cat file.txt                 # print the whole file
cat file1 file2 > both.txt   # conCATenate - the actual purpose
cat -n file.txt              # number every line
cat -b file.txt              # number non-blank lines only
cat -A file.txt              # show tabs as ^I, line ends as $, control chars
cat -s file.txt              # squeeze repeated blank lines
tac file.txt                 # print lines in reverse order
```

`cat -A` earns its place when a config file looks right but is rejected: it exposes trailing whitespace, Windows line endings (`^M$`) and tabs where spaces were expected.

```bash
cat -A script.sh | head
# line one^M$    <- CRLF: this script will fail with 'bad interpreter'
```

The fix for Windows line endings:

```bash
sed -i 's/\r$//' script.sh
# or, if installed
dos2unix script.sh
```

**Do not use `cat` just to feed one file into a pipe.** `cat file | grep x` works, but `grep x file` is one process fewer, and `grep x < file` is the pipe-free form.

## Paging with `less`

`less` is the standard pager and the same interface `man` uses, so learning it pays twice.

```bash
less /var/log/messages
less +F /var/log/messages      # start in follow mode, like tail -f
less +G file                   # open at the end
less -N file                   # show line numbers
less -S file                   # chop long lines instead of wrapping
journalctl -u sshd | less
```

| Key | Action |
| --- | --- |
| Space / `b` | page forward / back |
| `j` / `k` | one line down / up |
| `g` / `G` | first / last line |
| `/text` | search forward |
| `?text` | search backward |
| `n` / `N` | next / previous match |
| `&text` | show **only** matching lines |
| `F` | follow new content; `Ctrl-C` to stop |
| `-S` then Enter | toggle line wrapping |
| `v` | open the file in `$EDITOR` |
| `q` | quit |

`&error` inside `less` is a hidden gem: it filters a long log to matching lines without leaving the pager.

`more` also exists; it is more limited and cannot scroll backwards reliably. Use `less` everywhere.

## `head` and `tail`

```bash
head file.txt                # first 10 lines
head -n 25 file.txt          # first 25
head -c 100 file.txt         # first 100 bytes
head -n -5 file.txt          # everything EXCEPT the last 5 lines

tail file.txt                # last 10 lines
tail -n 50 file.txt
tail -n +20 file.txt         # from line 20 to the end
tail -c 1k file.txt
```

`tail -f` is the command you will use most in operations:

```bash
tail -f /var/log/nginx/access.log
tail -F /var/log/app.log            # -F also survives log rotation
tail -f file1 file2                 # several at once, with headers
tail -f /var/log/syslog | grep -i error
tail -n 100 -f /var/log/messages    # last 100 lines, then follow
```

**Use `-F`, not `-f`, on anything that logrotate touches.** With `-f`, the command keeps following the old, now-renamed inode and goes silent forever. `-F` reopens the path.

For systemd journals, the equivalent is:

```bash
journalctl -u nginx -f
```

Combining `head` and `tail` extracts a line range:

```bash
head -n 120 file | tail -n 21     # lines 100 to 120
sed -n '100,120p' file            # the same, more directly
awk 'NR>=100 && NR<=120' file     # and again
```

## Counting

```bash
wc file.txt          # lines, words, bytes, name
wc -l file.txt       # lines
wc -w file.txt       # words
wc -c file.txt       # bytes
wc -m file.txt       # characters (differs from bytes in UTF-8)
wc -L file.txt       # length of the longest line

ls | wc -l                            # count entries
find /etc -type f | wc -l             # count files
grep -c ERROR /var/log/messages       # grep counts natively - faster
```

Use `grep -c` rather than `grep | wc -l`: one process fewer, and it is the form exam graders expect.

## Numbering, and viewing non-text

```bash
nl file.txt                  # number lines, with more control than cat -n
nl -ba file.txt              # number blank lines too

od -c binary.dat | head      # octal dump as characters
od -A x -t x1z file | head   # hex offsets, hex bytes, with ASCII
xxd file | head              # friendlier hex dump
xxd -r hexdump > restored    # reverse it

strings binary.dat | head    # printable strings inside a binary
strings -n 10 core | grep -i password
```

`strings` is how you get useful information out of a core dump or an unknown binary without a debugger.

## Reading compressed files without unpacking

Every major text tool has a compressed twin. This matters because rotated logs are gzipped.

| Plain | gzip | bzip2 | xz | zstd |
| --- | --- | --- | --- | --- |
| `cat` | `zcat` | `bzcat` | `xzcat` | `zstdcat` |
| `less` | `zless` | `bzless` | `xzless` | — |
| `grep` | `zgrep` | `bzgrep` | `xzgrep` | — |
| `diff` | `zdiff` | `bzdiff` | `xzdiff` | — |
| `more` | `zmore` | — | — | — |

```bash
zless /var/log/messages-20261101.gz
zgrep -i 'error' /var/log/*.gz
zcat access.log.gz | awk '{print $1}' | sort | uniq -c | sort -rn | head

# Search both current and rotated logs in one go
grep -i error /var/log/messages; zgrep -i error /var/log/messages-*.gz
```

## Comparing files

```bash
diff old.conf new.conf          # the classic ed-style output
diff -u old.conf new.conf       # unified: the format everyone reads
diff -y old.conf new.conf       # side by side
diff -q old.conf new.conf       # just say whether they differ
diff -r dir1/ dir2/             # recursive
diff -i -w old new              # ignore case and whitespace

cmp file1 file2                 # byte comparison, works on binaries
cmp -l file1 file2              # every differing byte

sdiff old new                   # interactive side-by-side merge
vimdiff old new                 # in vim

# Checksums - the right way to verify a download or a restore
sha256sum file.iso
sha256sum -c file.iso.sha256
md5sum file1 file2
```

A unified diff of a config file before and after a change is the fastest way to document what you did — and the fastest way to undo it:

```bash
cp /etc/ssh/sshd_config{,.orig}
# ... make changes ...
diff -u /etc/ssh/sshd_config.orig /etc/ssh/sshd_config
```

## Reading the special files

```bash
cat /etc/os-release               # distribution name and version
cat /etc/redhat-release           # RHEL family only
lsb_release -a                    # if installed
cat /proc/version                 # kernel and build details
cat /proc/cmdline                 # the kernel boot parameters in use
cat /proc/mounts                  # the authoritative mount list
cat /proc/loadavg
cat /etc/shells                   # valid login shells
```

`/etc/os-release` is the portable one and works on every distribution — use it in scripts rather than probing for `/etc/redhat-release`:

```bash
. /etc/os-release
echo "$ID $VERSION_ID"       # e.g. rhel 9.4   or   ubuntu 24.04
```

## Exam traps

1. **`tail -f` dies silently on rotation.** Use `-F`.
2. **Rotated logs are compressed.** `grep` over `/var/log/*` misses the `.gz` files; add `zgrep`.
3. **`head -n -5`** (everything but the last five) is easy to confuse with `tail -n +5`. Read the sign carefully.
4. **`cat -A` before assuming a config is correct.** CRLF endings cause "command not found" and "bad interpreter" errors whose message never mentions line endings.
5. **`wc -l` counts newlines.** A file whose last line has no trailing newline is reported one short.
