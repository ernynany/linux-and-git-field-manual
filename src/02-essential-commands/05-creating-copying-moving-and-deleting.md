# Creating, copying, moving and deleting

## Creating

```bash
touch report.txt                  # create empty, or update timestamps if it exists
touch -t 202601011200 file        # set a specific time: CCYYMMDDhhmm
touch -d '2 hours ago' file
touch -d '2026-01-01 12:00' file
touch -r reference.txt file       # copy timestamps from another file
touch -a file                     # atime only
touch -m file                     # mtime only
touch -c file                     # do NOT create if missing

mkdir reports
mkdir -p /srv/app/{config,logs,data}   # -p: create parents, no error if exists
mkdir -m 750 secure                    # create with specific permissions

# Other ways to create a file
> newfile                          # redirect nothing into it (also TRUNCATES)
echo 'content' > file.txt
printf 'line1\nline2\n' > file.txt
cat > file.txt <<'EOF'
line one
line two
EOF

# Create a file of a specific size
truncate -s 100M sparse.img        # sparse: allocates no blocks
fallocate -l 100M real.img         # really allocates the space
dd if=/dev/zero of=test.img bs=1M count=100   # writes 100 MiB of zeros
```

`mkdir -p` is the one to default to in scripts: it is idempotent, so running it twice is not an error. Idempotency matters enormously once you reach Ansible.

## Copying

```bash
cp source.txt dest.txt
cp file1 file2 file3 /target/dir/
cp -r sourcedir/ destdir/          # -r or -R: recursive, required for directories
```

The flags that matter:

| Flag | Effect | Use when |
| --- | --- | --- |
| `-r`, `-R` | recurse into directories | always, for directories |
| `-a` | archive: `-dR --preserve=all` | **copying system files** — keeps perms, owner, timestamps, links, SELinux context |
| `-p` | preserve mode, ownership, timestamps | a lighter `-a` |
| `-i` | prompt before overwriting | interactive work |
| `-n` | never overwrite | safe bulk copies |
| `-u` | copy only if source is newer | sync-like behaviour |
| `-v` | verbose | watching progress |
| `-l` | hard link instead of copying | saving space |
| `-s` | symlink instead of copying | — |
| `--backup=numbered` | keep numbered backups of overwritten files | risky overwrites |
| `-Z` | set the default SELinux context for the destination | RHEL, see below |

```bash
cp -a /etc/nginx /etc/nginx.bak    # the correct way to back up a config tree
cp -av src/ dst/                   # same, with a running list
cp --backup=numbered new.conf /etc/app.conf    # old one kept as app.conf.~1~
```

**The SELinux copy trap, worth memorising.** On RHEL, a *copied* file inherits the context of its destination directory; a *moved* file keeps the context it had. So:

```bash
cp  ~/index.html /var/www/html/    # works: gets httpd_sys_content_t
mv  ~/index.html /var/www/html/    # 403 Forbidden: keeps user_home_t

# Fix after a move
sudo restorecon -Rv /var/www/html/
```

This single behaviour causes more "my web server returns 403" incidents than any other.

## Moving and renaming

There is no separate rename command — moving a file to a new name in the same directory *is* renaming.

```bash
mv old.txt new.txt                 # rename
mv file.txt /target/dir/           # move
mv file.txt /target/dir/new.txt    # move and rename
mv -i src dst                      # prompt before overwrite
mv -n src dst                      # never overwrite
mv -v *.log /var/log/archive/
mv report.txt{,.old}               # brace trick: rename to report.txt.old
```

A move within one filesystem is instant — only the directory entry changes. A move **across** filesystems is a copy followed by a delete, so it is slow and can fail halfway, leaving both copies. `df` tells you whether two paths are on the same filesystem.

For bulk renames:

```bash
# Portable loop
for f in *.txt; do mv -- "$f" "${f%.txt}.bak"; done

# The rename utility - note the two incompatible versions
# Debian/Ubuntu (Perl rename)
rename 's/\.txt$/.bak/' *.txt
# RHEL (util-linux rename): rename FROM TO FILES
rename .txt .bak *.txt
```

Those two `rename` commands take completely different arguments. Check which one you have with `rename --version` before using it on anything you care about.

## Deleting

```bash
rm file.txt
rm -i file.txt                     # prompt
rm -f file.txt                     # force: no prompt, no error if missing
rm -r directory/                   # recursive
rm -rf directory/                  # recursive and forced - the dangerous one
rm -- -weirdfile                   # -- ends option parsing, for names starting with -
rm ./-weirdfile                    # the other way to do it

rmdir empty_dir                    # only removes EMPTY directories
rmdir -p a/b/c                     # remove c, then b, then a, if each becomes empty
```

`rmdir` failing is useful information: it means the directory is not empty.

**Habits that prevent catastrophe:**

```bash
# 1. List before you delete - the read-only twin
find /var/log/old -type f -mtime +90 -ls        # LOOK
find /var/log/old -type f -mtime +90 -delete    # then act

# 2. echo the command first
echo rm -rf /srv/app/cache/*

# 3. Never let a variable be empty in a path
rm -rf "$DIR"/*        # if DIR is unset, this is  rm -rf /*
rm -rf "${DIR:?DIR is not set}"/*   # refuses to run instead
```

That `${DIR:?message}` form is the standard guard. It aborts with your message if the variable is unset or empty, and it belongs in every script that deletes anything.

There is **no undelete** on ext4 or XFS. The only recovery is a backup or a filesystem snapshot.

## `rsync` — the better copy

For anything large, remote, or repeated, `rsync` beats `cp`: it transfers only differences, it can resume, and it can mirror exactly.

```bash
rsync -av /source/ /dest/          # archive mode, verbose
rsync -av --dry-run /source/ /dest/   # the read-only twin: show what WOULD happen
rsync -avz /src/ user@host:/dst/   # over SSH, compressed
rsync -av --delete /src/ /dst/     # mirror: delete files not in source
rsync -av --progress bigfile user@host:/tmp/
rsync -av --exclude='*.tmp' --exclude='cache/' /src/ /dst/
rsync -av --link-dest=/backup/previous /src/ /backup/current/   # hard-link snapshots
```

**The trailing slash rule — the thing everyone gets wrong once:**

```bash
rsync -av /src  /dst/     # creates /dst/src/...
rsync -av /src/ /dst/     # puts the CONTENTS of src into /dst/
```

A trailing slash on the source means "the contents of this directory". No trailing slash means "this directory itself". Always `--dry-run` first when `--delete` is involved.

## Exam traps

1. **`cp` without `-a` on system files** loses ownership, permissions and SELinux context. Backing up `/etc/sudoers` with plain `cp` and restoring it can lock you out.
2. **`mv` across filesystems** is not atomic. If a task demands a safe replace, copy then rename within the same filesystem.
3. **`rm` does not free space if a process still holds the file open.** `df` stays full until the process closes it or restarts; `lsof +L1` finds the culprit.
4. **`rmdir` only removes empty directories.** The task said "delete the directory" — use `rm -r`.
5. **`cp -r` versus `cp -a` for `/home`.** Migrating home directories with `-r` gives every file to root. Use `-a`.
