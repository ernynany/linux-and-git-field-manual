# Navigating and listing

## Moving around

```bash
pwd                   # where am I
pwd -P                # resolve symlinks: the real physical path

cd /etc/ssh           # absolute
cd ssh                # relative to here
cd ..                 # parent
cd ../..              # two up
cd                    # home, same as cd ~
cd ~alice             # alice's home directory
cd -                  # back to the previous directory (toggles)
```

`cd -` is worth building into your fingers: it alternates between two directories, which is most of what you do when comparing a config file with its backup.

For jumping between more than two places, use the directory stack:

```bash
pushd /var/log        # go there, remember where you were
pushd /etc/nginx      # go there, remember both
dirs -v               # list the stack with index numbers
popd                  # return to the previous one
```

## `ls` — the flags that matter

| Flag | Effect |
| --- | --- |
| `-l` | long format: permissions, links, owner, group, size, time, name |
| `-a` | include hidden entries, `.` and `..` included |
| `-A` | hidden entries but **not** `.` and `..` — usually what you want |
| `-h` | human-readable sizes (needs `-l`) |
| `-d` | the directory itself, not its contents |
| `-t` | sort by modification time, newest first |
| `-S` | sort by size, largest first |
| `-r` | reverse the sort |
| `-R` | recurse into subdirectories |
| `-i` | show inode numbers |
| `-n` | numeric UID/GID instead of names |
| `-F` | append a type indicator: `/` dir, `*` executable, `@` symlink |
| `--time=atime` | show access time instead of modification time |
| `-Z` | show the SELinux context (RHEL) |

The combinations you will use constantly:

```bash
ls -lh                # the default working view
ls -lAh               # include hidden files
ls -lt | head         # ten most recently changed
ls -lSh | head        # ten largest
ls -ld /var/log       # the directory's own permissions, not its contents
ls -li                # with inode numbers - for comparing hard links
ls -lZ /var/www/html  # SELinux contexts (RHEL) - essential when debugging 403s
ls -l --time-style=full-iso   # unambiguous timestamps
```

**`ls -ld` is the one people forget.** Without `-d`, asking about a directory lists what is inside it; with `-d`, you see the directory's own permissions — which is what almost every permission question is actually about.

## Reading the long listing

```
-rw-r--r--.  1 root root  2104 Nov 28 09:14 /etc/ssh/sshd_config
drwxr-xr-x.  2 alice devs  4096 Nov 30 16:02 /srv/project
lrwxrwxrwx.  1 root root     7 Oct  1 12:00 /bin -> usr/bin
```

Field by field:

| Field | Example | Meaning |
| --- | --- | --- |
| type | `-`, `d`, `l`, `b`, `c`, `s`, `p` | file, directory, symlink, block device, character device, socket, named pipe |
| permissions | `rw-r--r--` | owner, group, others — three triplets |
| ACL marker | `.` or `+` | `.` = SELinux context only; `+` = an ACL is present |
| link count | `1`, `2` | hard links for a file; for a directory, 2 + number of subdirectories |
| owner | `root` | user who owns it |
| group | `devs` | group that owns it |
| size | `2104` | bytes; for a directory, the size of its index, not its contents |
| timestamp | `Nov 28 09:14` | modification time by default |
| name |  | with `-> target` for symlinks |

That trailing `+` is important and easy to miss — it means `ls -l` is not telling you the whole permission story and you need `getfacl`.

## `stat` — everything `ls` leaves out

```bash
stat /etc/passwd
```

```
  File: /etc/passwd
  Size: 2847       Blocks: 8    IO Block: 4096   regular file
Device: fd00h/64768d  Inode: 1835126   Links: 1
Access: (0644/-rw-r--r--)  Uid: (0/root)   Gid: (0/root)
Access: 2026-11-30 08:12:44.000000000 +0100
Modify: 2026-11-28 09:14:02.000000000 +0100
Change: 2026-11-28 09:14:02.000000000 +0100
 Birth: 2026-10-01 11:00:19.000000000 +0100
```

The three timestamps are examined in exams and misunderstood everywhere:

| Name | Changes when | Not changed by |
| --- | --- | --- |
| **atime** (Access) | the file's contents are read | often suppressed for performance — see `relatime` |
| **mtime** (Modify) | the file's **contents** change | changing permissions or ownership |
| **ctime** (Change) | the **inode** changes: permissions, owner, link count, or contents | nothing you can set directly |

You cannot set `ctime`. `touch` sets `atime` and `mtime`. This is why `ctime` is used in forensic work.

Custom output formats are useful in scripts:

```bash
stat -c '%n %s %U %G %a' /etc/passwd     # name size owner group octal-perms
stat -c '%a' /etc/ssh/sshd_config        # just the octal permissions: 600
stat -c '%Y' file                        # mtime as a Unix timestamp
stat -f /home                            # the FILESYSTEM, not the file
```

`stat -c '%a'` is the cleanest way to check a permission requirement in a script or a verification step.

## Identifying what a file is

Linux does not use filename extensions to decide file types. `file` reads the content:

```bash
file /etc/passwd          # ASCII text
file /usr/bin/ls          # ELF 64-bit LSB pie executable, dynamically linked
file /dev/sda             # block special
file backup.dat           # gzip compressed data  <- despite the .dat name
file -i report            # MIME type: text/plain; charset=us-ascii
file -b *                 # brief: no filename prefix
```

This solves a classic exam task: you are given an archive with a misleading name and asked to extract it. `file` tells you what it really is.

## Listing a tree

```bash
tree -L 2 /etc            # two levels deep
tree -d /var              # directories only
tree -a                   # include hidden
tree -h --du /var/log     # with sizes, directories totalled
```

`tree` is frequently absent on minimal installs:

```bash
# Debian/Ubuntu
sudo apt install -y tree
# RHEL
sudo dnf install -y tree

# Or do without it
find /etc -maxdepth 2 -type d | sort
find /etc -maxdepth 1 -printf '%y %p\n' | sort
```

## Wildcards in practice

All of these are the shell's work, not `ls`'s — see the expansion section above:

```bash
ls /etc/*.conf                    # top level only
ls /etc/**/*.conf                 # any depth, with shopt -s globstar
ls -d /etc/[a-c]*                 # entries starting a, b or c
ls /var/log/*.{log,gz}            # two extensions
```

## Common mistakes

1. **`ls -l` on a directory lists its contents.** Add `-d` when you care about the directory itself.
2. **The `+` means an ACL.** If permissions look right but access fails, run `getfacl`.
3. **Directory size is not content size.** `ls -l` on a directory shows a few kilobytes regardless. Use `du -sh`.
4. **`ls` output is for humans.** Never parse it in a script — filenames can contain spaces and newlines. Use `find -print0` with `xargs -0`, or a `for` loop over a glob.
5. **`cd` into a symlinked directory.** `pwd` shows the symlink path; `pwd -P` shows the real one. `cd ..` from a symlink goes to the *logical* parent, which may surprise you.
