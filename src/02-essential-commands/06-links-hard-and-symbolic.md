# Links: hard and symbolic

## The concept you need first: inodes

A file on Linux is really two things. The **inode** holds all the metadata — permissions, owner, timestamps, size, and the list of disk blocks holding the data. The **filename** is just an entry in a directory that points to an inode number.

The filename is not part of the file. A directory entry is a label stuck onto an inode, and an inode can have several labels.

```bash
ls -i /etc/passwd          # the inode number
stat /etc/passwd | grep -i inode
df -i /                    # inode usage - a filesystem can run out of inodes
                           # while still showing free space
```

That last command is worth remembering: "no space left on device" when `df -h` shows free space means you have run out of **inodes**, usually from millions of tiny files in a mail or cache directory.

## Hard links

A hard link is an additional name for the same inode. Both names are equally real; neither is "the original".

```bash
echo 'content' > original.txt
ln original.txt hardlink.txt     # no flag = hard link

ls -li original.txt hardlink.txt
```

```
1835126 -rw-r--r--. 2 root root 8 Dec  1 10:00 hardlink.txt
1835126 -rw-r--r--. 2 root root 8 Dec  1 10:00 original.txt
```

Same inode number, and a **link count of 2**. Deleting either name leaves the data intact, because the inode is only freed when its link count reaches zero:

```bash
rm original.txt
cat hardlink.txt          # still prints 'content'
ls -li hardlink.txt       # link count is now 1
```

Rules and limits:

- **Cannot cross filesystems.** Inode numbers are only unique within one filesystem. `ln /boot/file /home/file` fails with "Invalid cross-device link" if those are separate filesystems.
- **Cannot link directories.** Only root can even attempt it, and no current filesystem allows it, because it would create loops the tools cannot handle.
- **No concept of a target.** Every name is equal. There is no way to ask "which was first".
- **Editing through one name changes the other**, because there is only one file.

## Symbolic links (symlinks, soft links)

A symlink is a tiny file whose contents are a **path string**. The kernel follows that path whenever the symlink is opened.

```bash
ln -s /etc/ssh/sshd_config  config-link     # -s = symbolic
ln -s ../shared/data  datalink              # relative target
ln -sf /new/target  existing-link           # -f: replace an existing link
ln -sn /new/dir existing-dirlink            # -n: don't follow if it's a dir symlink
```

```bash
ls -li config-link
```

```
1835200 lrwxrwxrwx. 1 root root 20 Dec  1 10:05 config-link -> /etc/ssh/sshd_config
```

Note: **different inode**, type `l`, and permissions always shown as `lrwxrwxrwx` — a symlink's own permissions are meaningless; access is controlled by the target.

Properties:

- **Can cross filesystems** — it is only a path string.
- **Can point to directories.** This is how `/bin -> usr/bin` works.
- **Can point to something that does not exist** — a "dangling" or "broken" link.
- **Breaks if the target moves or is deleted.**
- **Relative targets are resolved from the link's own directory**, not your current directory. This is the source of most broken symlinks.

## Side-by-side

|  | Hard link | Symbolic link |
| --- | --- | --- |
| Created with | `ln target name` | `ln -s target name` |
| Points to | an inode | a path string |
| Own inode | no — shares the target's | yes |
| Cross filesystems | no | yes |
| Link to a directory | no | yes |
| Survives target deletion | yes | no — becomes dangling |
| Survives target rename/move | yes | no |
| `ls -l` shows | identical to a normal file | `l` type and `-> target` |
| Link count increases | yes | no |
| Size reported | the file's size | the length of the path string |

## Working with links

```bash
# What does this link point to?
readlink config-link                 # /etc/ssh/sshd_config
readlink -f config-link              # resolve the FULL chain to a real path
realpath config-link                 # same idea, and canonicalises it
namei -l /var/www/html/index.html    # EVERY component, with permissions

# Find all hard links to a file (same inode, same filesystem)
find / -xdev -inum 1835126 2>/dev/null
find / -xdev -samefile /etc/passwd 2>/dev/null

# Find symlinks
find /etc -type l                    # all symlinks
find /etc -xtype l                   # BROKEN symlinks only
find /usr/bin -type l -ls | head

# Does this path contain a symlink anywhere?
namei -mo /var/log/messages
```

`namei -l` is the diagnostic to reach for when "permission denied" makes no sense — it walks every component of the path and shows the permissions of each, which exposes the parent directory that is actually blocking you.

## Commands that need to know about links

Most commands follow symlinks by default. The ones where it matters:

```bash
ls -l link                 # describes the LINK
ls -lL link                # describes the TARGET (-L dereferences)
stat link                  # the link
stat -L link               # the target
du -sh link                # the link's own size (tiny)
du -shL link               # the target's size
cp link copy               # copies the TARGET's contents
cp -d link copy            # copies the LINK itself
cp -a src/ dst/            # -a implies -d: links stay links
rsync -a src/ dst/         # links stay links
rsync -aL src/ dst/        # links replaced by what they point to
tar czf a.tgz dir/         # stores links as links
tar czhf a.tgz dir/        # -h: follow them, store the contents
rm link                    # removes the LINK, never the target
rm link/                   # trailing slash on a dir symlink - error, this is a safety net
```

## Where links are used in real systems

Knowing these makes several later chapters obvious:

```bash
ls -l /bin /sbin /lib                        # merged-/usr symlinks
ls -l /etc/systemd/system/multi-user.target.wants/   # enabled services are symlinks
ls -l /etc/alternatives/                     # the alternatives system
ls -l /dev/disk/by-uuid/                     # stable device names -> /dev/sdXN
ls -l /etc/localtime                         # -> a file under /usr/share/zoneinfo
ls -l /proc/self                             # -> your own process directory
```

**`systemctl enable` creates a symlink.** That is literally all it does: it links the unit file into a `.wants` directory. Seeing that makes systemd much less mysterious.

## Exam tasks and traps

1. **"Create a hard link and a soft link to the same file, then delete the original."** The hard link still works; the soft link is dangling. Demonstrate with `ls -li` and `cat`.
2. **"Why is this link broken?"** Usually a relative target created from the wrong directory. `readlink` shows the stored string; `readlink -f` returns nothing useful when it dangles.
3. **Cross-device link error.** The task wanted a symlink, or the two paths are on different filesystems — check with `df`.
4. **Copying a directory of symlinks.** Plain `cp -r` dereferences them and can explode in size. Use `cp -a`.
5. **Link count as evidence.** `ls -l` showing a link count above 1 on a regular file means hard links exist elsewhere; find them with `find -samefile`.
6. **`rm` on a symlink to a directory.** `rm mylink` removes the link. `rm -r mylink/` with a trailing slash is refused — a deliberate protection against deleting the target's contents.
