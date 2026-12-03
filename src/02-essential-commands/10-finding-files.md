# Finding files

`find` is the single most exam-relevant command in this chapter. It walks a directory tree and, for every entry, evaluates **tests**; entries passing all tests get an **action**.

```
find  <where>   <tests>              <action>
find  /var/log  -type f -mtime +30   -delete
```

The default action is `-print`, which is why `find /etc` just lists everything.

## Tests: by name

```bash
find /etc -name 'sshd_config'        # exact, case sensitive
find /etc -iname '*.CONF'            # case insensitive
find / -name '*.log' 2>/dev/null     # discard permission-denied noise
find /var -path '*/nginx/*.conf'     # match against the whole path
find /home -regex '.*/\.bash.*'      # regex on the full path
find . -name '*.txt' -not -name 'draft*'
```

**Always quote the pattern.** Unquoted, the shell expands it before `find` runs and the result is either wrong or an error.

```bash
find . -name *.log      # WRONG
find . -name '*.log'    # right
```

## Tests: by type

```bash
find /dev -type c       # character device
find . -type f          # regular file
find . -type d          # directory
find . -type l          # symbolic link
find . -xtype l         # BROKEN symlink
find /run -type s       # socket
find . -type p          # named pipe (FIFO)
find /dev -type b       # block device
```

## Tests: by time

This is where exam questions concentrate, and where the off-by-one errors live.

| Test | Unit | Meaning |
| --- | --- | --- |
| `-mtime n` | 24-hour days | contents modified |
| `-atime n` | days | contents accessed |
| `-ctime n` | days | inode changed (permissions, owner) |
| `-mmin n` | minutes | contents modified |
| `-amin`, `-cmin` | minutes | as above |
| `-newer FILE` | — | modified more recently than FILE |
| `-newermt 'DATE'` | — | modified after an absolute date |
| `-anewer`, `-cnewer` | — | the atime/ctime variants |

**The `+`/`-` rule:**

| Written | Means |
| --- | --- |
| `-mtime 3` | **exactly** in the 24-hour window 3 days ago (between 72 and 96 hours) |
| `-mtime +3` | **more than** 3 days ago (older) |
| `-mtime -3` | **less than** 3 days ago (newer) |

```bash
find /var/log -mtime +30 -type f          # older than 30 days
find /var/log -mtime -1                   # changed in the last 24 hours
find /etc -mmin -15                       # changed in the last 15 minutes
find . -newermt '2026-01-01'              # modified since 1 Jan 2026
find . ! -newermt '2026-01-01'            # modified BEFORE that date
find . -newermt '2026-01-01' ! -newermt '2026-02-01'   # a date range
find /etc -newer /var/log/boot.log        # changed since boot
```

`-newermt` is far more reliable than counting days, and it is the right answer whenever a task names a date.

## Tests: by size

```bash
find . -size +100M        # larger than 100 MiB
find . -size -1k          # smaller than 1 KiB
find . -size 0            # exactly zero - but prefer -empty
find . -empty             # empty files AND directories
find . -size +3072c       # larger than 3072 BYTES
```

| Suffix | Unit |
| --- | --- |
| `c` | bytes |
| `k` | kibibytes (1024) |
| `M` | mebibytes |
| `G` | gibibytes |
| *(none)* | **512-byte blocks** — the dangerous default |

**Sizes round up.** `-size -3k` means "fewer than 3 whole kibibytes", and a 2500-byte file counts as 3k, so it is *not* matched. Whenever a task specifies bytes, use `c`:

```bash
find . -maxdepth 1 -type f -size -3072c    # genuinely under 3000-ish bytes
```

## Tests: by owner and permission

```bash
find /home -user alice
find /srv -group devs
find / -uid 1001 2>/dev/null
find / -nouser -o -nogroup 2>/dev/null     # orphaned after an account was deleted

find / -perm -4000 -type f 2>/dev/null     # any setuid file
find / -perm -2000 -type f 2>/dev/null     # any setgid file
find /srv -perm 777                        # exactly 777
find /srv -perm /022                       # writable by group OR other
find /home -type d ! -perm 700
```

## Controlling the walk

```bash
find /etc -maxdepth 1 -name '*.conf'   # do not recurse
find / -mindepth 2 ...
find / -xdev -name core                # stay on ONE filesystem
find / -mount ...                      # same as -xdev
find /var -path /var/lib/docker -prune -o -name '*.log' -print   # skip a subtree
```

`-xdev` matters more than it looks: without it, `find /` descends into `/proc`, `/sys`, every NFS mount and every bind mount, which is slow and produces nonsense.

The `-prune` idiom reads oddly but is worth memorising: *"if the path is X, prune it; otherwise, if the test matches, print it."*

## Combining tests

```bash
find . -type f -name '*.log'                      # AND is implicit
find . -name '*.log' -o -name '*.txt'             # OR
find . ! -name '*.log'                            # NOT
find . \( -name '*.log' -o -name '*.txt' \) -mtime +7    # grouping
find . -type f \( -user alice -o -user bob \) -size +1M
```

The parentheses must be escaped (`\(`) or quoted (`'('`), because the shell would otherwise treat them as subshell syntax.

## Actions

```bash
find . -name '*.tmp' -print            # the default
find . -name '*.tmp' -print0           # NUL separated, for xargs -0
find . -name '*.tmp' -ls               # like ls -l on every hit
find . -name '*.tmp' -delete           # built-in delete
find . -type d -printf '%p %m %u\n'    # custom output
find . -printf '%s %p\n' | sort -rn | head   # largest files
```

Useful `-printf` codes: `%p` path, `%f` filename, `%s` size in bytes, `%m` octal mode, `%u` user, `%g` group, `%TY-%Tm-%Td` modification date, `%y` type.

## `-exec` and `xargs`

Two forms of `-exec`, and the difference is performance:

```bash
# One process per file - slow, but {} can appear anywhere
find . -name '*.conf' -exec cp {} {}.bak \;

# One process for many files - fast, {} must be last
find . -name '*.log' -exec rm -f {} +
find . -type f -exec chmod 644 {} +

# Ask before each one
find . -name '*.tmp' -ok rm {} \;
```

| Terminator | Behaviour |
| --- | --- |
| `\;` | run the command **once per file** |
| `+` | batch as many files as fit into **one** command |

Prefer `+` unless the command can only take one argument.

With `xargs`, always use the NUL-separated pair — it is the only form that survives spaces and newlines in filenames:

```bash
find . -name '*.log' -print0 | xargs -0 rm -f
find . -type f -print0 | xargs -0 grep -l 'ERROR'
find . -name '*.jpg' -print0 | xargs -0 -n1 -P4 convert-thumb   # 4 in parallel
find . -name '*.bak' -print0 | xargs -0 -I{} mv {} /archive/
```

## The recipes worth memorising

```bash
# Clean old logs, safely: LOOK then ACT
find /var/log -type f -name '*.log' -mtime +90 -ls
find /var/log -type f -name '*.log' -mtime +90 -delete

# Find the ten biggest files under a path
find /var -xdev -type f -printf '%s %p\n' 2>/dev/null | sort -rn | head -10

# Fix a web root
find /var/www -type d -exec chmod 755 {} +
find /var/www -type f -exec chmod 644 {} +

# Files changed since a package was installed
find /etc -newer /var/log/dnf.log -type f

# Move small files elsewhere
find . -maxdepth 1 -type f -size -3072c -exec mv -t /srv/small/ {} +

# Security sweep
find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls 2>/dev/null
find / -xdev -perm -0002 -type f -ls 2>/dev/null      # world-writable files

# Count files per directory, to find an inode hog
find /var -xdev -type d -exec sh -c 'echo "$(ls -A "$1" | wc -l) $1"' _ {} \; \
  2>/dev/null | sort -rn | head
```

## `locate` — instant, but stale

`locate` queries a prebuilt database rather than walking the disk, so it answers instantly but only knows what the last index run saw.

```bash
# Debian/Ubuntu
sudo apt install -y plocate     # or mlocate on older releases
# RHEL
sudo dnf install -y mlocate

sudo updatedb                   # rebuild the index NOW
locate sshd_config
locate -i README                # case insensitive
locate -r '\.conf$'             # regex
locate -c nginx                 # just count
locate -e missing.txt           # only report files that still exist
```

A file created a minute ago will not be found until `updatedb` runs. In an exam, if `locate` returns nothing, run `sudo updatedb` or fall back to `find`.

## Locating commands

```bash
which systemctl        # first match in $PATH
type -a systemctl      # the shell's full view: alias, function, builtin, file
whereis systemctl      # binary, source, man page
command -v systemctl   # POSIX, best for scripts

# Which package provides a command that is not installed?
# Debian/Ubuntu
apt-file search bin/htpasswd
# RHEL
dnf provides '*/htpasswd'
```

That last pair rescues you when a task needs a tool you cannot name.

## Exam traps

1. **Unquoted patterns.** `-name *.log` is expanded by the shell first.
2. **`-size` without a suffix** counts 512-byte blocks, and sizes round up. Use `c` for bytes.
3. **`-mtime 3` is not "3 days or older".** It is exactly that one day. You almost always want `+3`.
4. **`-delete` must come after the tests.** `find . -delete -name '*.log'` deletes everything, because `-delete` is evaluated first.
5. **Missing `2>/dev/null`.** Searching from `/` as a non-root user floods the screen with permission errors that hide the answer.
6. **`-exec ... \;` on thousands of files** can take minutes. Use `+`.
7. **`locate` after creating a file** finds nothing until `updatedb`.
