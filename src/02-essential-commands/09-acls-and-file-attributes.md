# ACLs and file attributes

## Why ACLs exist

The `ugo/rwx` model allows exactly one user and one group per file. The moment a requirement is "alice and bob may write, the `qa` group may read, nobody else sees it", the classic bits cannot express it. **Access Control Lists** add as many user and group entries as you need.

The giveaway that an ACL is present is a `+` at the end of the permission string:

```bash
ls -l report.txt
# -rw-rw----+ 1 alice devs 1024 Dec  1 10:00 report.txt
#           ^ this plus sign
```

When permissions look correct but access behaves strangely, check for that `+` before anything else.

## Reading an ACL

```bash
getfacl report.txt
```

```
# file: report.txt
# owner: alice
# group: devs
user::rw-
user:bob:rw-
group::r--
group:qa:r--
mask::rw-
other::---
```

| Line | Meaning |
| --- | --- |
| `user::rw-` | the owner — same as the `u` bits |
| `user:bob:rw-` | a **named user** entry — the ACL's reason for existing |
| `group::r--` | the owning group — same as the `g` bits |
| `group:qa:r--` | a **named group** entry |
| `mask::rw-` | the ceiling on every entry except `user::` and `other::` |
| `other::---` | everyone else — same as the `o` bits |

## The mask — the part that confuses everyone

The **mask** is an upper limit. The effective permission of any named user, named group, or the owning group is the entry **ANDed with the mask**. An entry granting `rw-` under a mask of `r--` yields `r--`.

`getfacl` warns you when this is happening:

```
user:bob:rw-     #effective:r--
mask::r--
```

Any `#effective:` comment means some entry is being clipped. This is the number-one cause of "I added the ACL and it still does not work".

**The trap:** `chmod g+w file` on a file with an ACL does **not** change the owning group's entry — it changes the **mask**. That is why running `chmod` after `setfacl` appears to break the ACL. Either set permissions before the ACL, or recalculate afterwards:

```bash
setfacl -m m::rwx file         # set the mask explicitly
setfacl -R -m u:bob:rwX dir/   # -R recursive; capital X as with chmod
```

## Setting ACLs

```bash
# Grant a named user
setfacl -m u:bob:rw report.txt
# Grant a named group
setfacl -m g:qa:r report.txt
# Several at once, comma separated
setfacl -m u:bob:rw,g:qa:r,o::- report.txt
# Set the mask
setfacl -m m::rw report.txt

# Remove one entry
setfacl -x u:bob report.txt
# Remove ALL ACLs, back to plain ugo/rwx
setfacl -b report.txt

# Recursive
setfacl -R -m g:devs:rwX /srv/project

# Copy an ACL from one file to another
getfacl source.txt | setfacl --set-file=- dest.txt

# Back up and restore a whole tree's ACLs
getfacl -R /srv/project > /root/project.acl
setfacl --restore=/root/project.acl
```

## Default ACLs — inheritance

A **default ACL** on a directory is not used for access checks. It is the template applied to anything created inside. This is the ACL equivalent of the setgid bit, and it is far more capable.

```bash
# Every new file or directory inside gets devs:rwx
setfacl -d -m g:devs:rwx /srv/project

# Set both the access ACL and the default in one go
setfacl -m g:devs:rwX -d -m g:devs:rwX /srv/project

# View them - default entries are prefixed 'default:'
getfacl /srv/project

# Remove all default entries
setfacl -k /srv/project
```

```
# file: srv/project
# owner: root
# group: root
user::rwx
group::r-x
group:devs:rwx
mask::rwx
other::r-x
default:user::rwx
default:group::r-x
default:group:devs:rwx
default:mask::rwx
default:other::r-x
```

This solves the problem left at the end of the previous section: with a default ACL, a shared directory works correctly **regardless of each user's umask**, which setgid alone cannot guarantee.

## The complete shared-directory recipe, with ACLs

```bash
sudo mkdir -p /srv/engineering
sudo chown root:engineering /srv/engineering
sudo chmod 2770 /srv/engineering
sudo setfacl -m  g:engineering:rwx /srv/engineering
sudo setfacl -d -m g:engineering:rwx /srv/engineering
sudo setfacl -d -m o::--- /srv/engineering

# Verify as a real user
sudo -u alice touch /srv/engineering/t
getfacl /srv/engineering/t | grep -E 'engineering|effective'
```

## Filesystem support

ACLs need the filesystem to be mounted with ACL support. On current ext4 and XFS this is **on by default** — but if `setfacl` returns "Operation not supported", that is the cause:

```bash
mount | grep ' / '                    # look for acl in the options
tune2fs -l /dev/sda1 | grep 'Default mount options'   # ext4

# Enable explicitly in /etc/fstab
UUID=...  /srv  ext4  defaults,acl  0 2
sudo mount -o remount,acl /srv
```

Be aware that `cp` drops ACLs unless told otherwise, and `tar` needs a flag:

```bash
cp -a src dst                 # -a preserves ACLs
cp --preserve=all src dst
rsync -aA src/ dst/           # -A preserves ACLs, -X extended attributes
tar --acls --xattrs -czf backup.tgz /srv/project
```

Forgetting `-A` on an `rsync` that migrates a shared directory is a classic production mistake.

## File attributes — `chattr` and `lsattr`

A separate mechanism, below permissions entirely: attributes are enforced by the **filesystem**, and they apply to root as well.

```bash
lsattr /etc/passwd
lsattr -d /etc                 # the directory itself

sudo chattr +i /etc/resolv.conf     # immutable: nobody, not even root, may change it
sudo chattr -i /etc/resolv.conf     # remove
sudo chattr +a /var/log/audit.log   # append only
sudo chattr +A file                 # do not update atime
sudo chattr -R +i /etc/critical/
```

| Attribute | Effect |
| --- | --- |
| `i` | **immutable** — cannot be modified, deleted, renamed, or linked to; root included |
| `a` | **append only** — can be added to but not truncated or overwritten |
| `A` | atime is not updated |
| `d` | skipped by `dump` |
| `e` | extent format (ext4, informational) |
| `S` | writes are synchronous |

The immutable bit is genuinely useful: setting `+i` on `/etc/resolv.conf` is the traditional way to stop NetworkManager or `dhclient` overwriting it. It is also a classic troubleshooting puzzle — "root cannot edit this file" with correct permissions and no SELinux denial is nearly always `chattr +i`.

```bash
# Diagnose: why can root not write this?
ls -l   /etc/resolv.conf
lsattr  /etc/resolv.conf       # ----i--------- e-- means immutable
getfacl /etc/resolv.conf
ls -lZ  /etc/resolv.conf       # SELinux, on RHEL
findmnt -T /etc/resolv.conf    # is the filesystem read-only?
```

Those five commands, in that order, diagnose essentially every "permission denied despite correct permissions" problem you will meet.

## Extended attributes

ACLs and SELinux contexts are both stored in extended attributes, which you can inspect directly:

```bash
getfattr -d -m - /etc/passwd       # all extended attributes
getfattr -n security.selinux /etc/passwd
setfattr -n user.comment -v 'reviewed' file.txt
setfattr -x user.comment file.txt
```

The namespaces are `security.*` (SELinux and capabilities), `system.*` (ACLs), `trusted.*` (root only) and `user.*` (yours to use).

## Exam traps

1. **The `+` in `ls -l`.** Always run `getfacl` when you see it.
2. **`#effective:` lines.** The mask is clipping the entry. Set it with `setfacl -m m::rwx`.
3. **`chmod` after `setfacl`.** It rewrites the mask and appears to break the ACL. Order matters.
4. **Default ACLs apply to new files only.** Existing files need a separate recursive `-R` pass.
5. **`-d` sets the default, not the access ACL.** A task asking for both inheritance *and* immediate access needs two `-m` clauses.
6. **`chattr +i` on a file you later need to edit.** Remove it first; nothing else will work, and no error message mentions it.
