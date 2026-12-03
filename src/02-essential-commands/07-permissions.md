# Permissions

## The model

Every file and directory has an **owning user**, an **owning group**, and three sets of permissions: for the owner (`u`), for members of the owning group (`g`), and for everyone else (`o`).

```
-rw-r-----  1 alice  devs  2048 Dec  1 10:00 budget.csv
 ^^^ ^^^ ^^^
  u   g   o
```

Here `alice` can read and write, members of `devs` can read, everyone else gets nothing.

## How access is decided — and it is not what people assume

The kernel checks **exactly one** triplet, in this order, and then stops:

1. Are you the owner? → use the **user** bits. Stop.
2. Are you in the owning group? → use the **group** bits. Stop.
3. Otherwise → use the **other** bits.

The consequence catches everyone once: `----rwxrwx` means the owner can do **nothing**, while everybody else has full access. Being the owner does not give you the group's or others' permissions — it replaces them.

```bash
touch demo; chmod 077 demo
ls -l demo              # ----rwxrwx
cat demo                # Permission denied, as the owner
```

Two exceptions sit above all of this: **root bypasses file permission checks entirely** (it still obeys SELinux and immutable attributes), and **SELinux or AppArmor can deny** something the permission bits allow.

## What the bits mean — files versus directories

This is the part that is genuinely different and genuinely tested.

| Bit | On a file | On a directory |
| --- | --- | --- |
| `r` (4) | read the contents | **list the names** inside it |
| `w` (2) | modify the contents | **create, delete and rename** entries inside it |
| `x` (1) | execute it as a program | **enter it**, and access things inside by name |

Four consequences that explain most permission puzzles:

- **`x` without `r` on a directory**: you can `cd` into it and open a file whose name you already know, but `ls` fails. This is how `/home/alice` with `711` works — others can reach `~alice/public` but cannot browse.
- **`r` without `x` on a directory**: `ls` shows the names, but you cannot `stat` or open any of them. `ls -l` returns question marks.
- **Deleting a file needs `w` on its *directory*, not on the file.** You can delete a read-only file you do not own if you can write to the directory. This is why `/tmp` needs the sticky bit.
- **You need `x` on every directory in the path.** `/a/b/c/file` requires `x` on `/`, `/a`, `/a/b` and `/a/b/c`. `namei -l` shows which one is blocking you.

```bash
# Demonstrate the deletion rule
sudo mkdir /tmp/t && sudo chmod 777 /tmp/t
sudo touch /tmp/t/rootfile && sudo chmod 444 /tmp/t/rootfile
rm /tmp/t/rootfile      # succeeds: you can write to the directory
```

## Octal notation

Each triplet is a sum: `r`=4, `w`=2, `x`=1.

| Octal | Symbolic | Meaning |
| --- | --- | --- |
| 7 | `rwx` | read, write, execute |
| 6 | `rw-` | read, write |
| 5 | `r-x` | read, execute |
| 4 | `r--` | read only |
| 3 | `-wx` | write, execute |
| 2 | `-w-` | write only |
| 1 | `--x` | execute only |
| 0 | `---` | nothing |

The values you will actually use:

| Mode | Typical use |
| --- | --- |
| `644` | a normal file: owner writes, everyone reads |
| `600` | a private file — SSH private keys, `shadow`-like data |
| `755` | a program, or a directory everyone may enter and list |
| `750` | a directory for the owner and one group |
| `700` | a private directory — `~/.ssh` **must** be this |
| `775` | a group-writable project directory |
| `440` | `/etc/sudoers` |
| `1777` | `/tmp` — note the leading sticky bit |

## `chmod`

**Octal form** sets all three triplets at once:

```bash
chmod 644 report.txt
chmod 600 ~/.ssh/id_ed25519
chmod 755 /usr/local/bin/deploy.sh
chmod 700 ~/.ssh
```

**Symbolic form** changes only what you name, which is safer on system files:

```bash
chmod u+x script.sh         # add execute for the owner
chmod g-w file              # remove write from the group
chmod o= file               # set others to nothing
chmod a+r file              # all three triplets gain read
chmod u=rw,g=r,o= file      # set each explicitly
chmod g+s /srv/shared       # setgid (next section)
chmod +x script.sh          # add x where umask allows
```

| Who | What | Operator |
| --- | --- | --- |
| `u` owner, `g` group, `o` others, `a` all | `r`, `w`, `x`, `s`, `t`, `X` | `+` add, `-` remove, `=` set exactly |

The capital **`X`** is the one people do not know and should:

```bash
# Add execute ONLY to directories and to files that already have some x bit
chmod -R u+rwX,g+rX,o+rX /srv/project
```

This is the correct way to fix a tree recursively. `chmod -R 755` would make every text file executable; `X` does not.

Other useful forms:

```bash
chmod -R 750 /srv/app                   # recursive
chmod --reference=good.conf bad.conf    # copy another file's mode
chmod -v 644 file                       # report what changed
find /srv -type d -exec chmod 755 {} +  # directories one way,
find /srv -type f -exec chmod 644 {} +  # files another
```

That last pair is the standard recipe for correcting a web root.

## `chown` and `chgrp`

```bash
sudo chown alice file                  # change owner
sudo chown alice:devs file             # owner and group
sudo chown :devs file                  # group only
sudo chgrp devs file                   # group only, the dedicated command
sudo chown -R alice:devs /srv/project  # recursive
sudo chown --reference=good.txt bad.txt
sudo chown -h alice symlink            # the LINK itself, not its target
```

**Only root can give a file away.** An ordinary user cannot `chown` their file to someone else — this prevents quota evasion. A user *can* `chgrp` to a group they belong to.

## Checking permissions

```bash
ls -l file                     # symbolic
stat -c '%a %U %G %n' file     # octal, owner, group, name
namei -l /var/www/html/index.html   # every path component

# Can a specific user actually read this?
sudo -u alice test -r /srv/data/file && echo yes || echo no
sudo -u alice cat /srv/data/file

# What groups is a user in - the usual cause of group-permission confusion
id alice
groups alice
```

Running the failing command **as the user who is failing** is the fastest diagnosis there is. `sudo -u alice <command>` settles most arguments in seconds.

## The `find` recipes for permissions

These appear in exams verbatim:

```bash
find / -perm 4000 -type f 2>/dev/null         # setuid binaries - exactly this mode
find / -perm -4000 -type f 2>/dev/null        # setuid bit SET, other bits anything
find / -perm /222 -type f 2>/dev/null         # writable by ANY of u, g, o
find /srv -perm 777 -type f                   # exactly 777
find /home -type d ! -perm 700                # home dirs that are not private
find / -nouser -o -nogroup 2>/dev/null        # orphaned by a deleted account
```

The three prefixes are the whole trick:

| Form | Means |
| --- | --- |
| `-perm 644` | **exactly** 644 |
| `-perm -644` | **all** of these bits are set, others may be too |
| `-perm /644` | **any** of these bits is set |

## Exam traps

1. **`chmod -R 777` as a fix.** It is never the answer, it is a security finding, and on an exam it will fail the SELinux half of the task anyway.
2. **`~/.ssh` permissions.** SSH silently refuses keys if `~/.ssh` is not `700` or the private key is not `600`. The failure message blames authentication, not permissions. This is the single most common SSH task failure.
3. **Forgetting `x` on a parent directory.** The file is `644` and still unreadable, because a directory above it lacks `x`. `namei -l` finds it immediately.
4. **Assuming the owner always wins.** `chmod 077` proves otherwise.
5. **A `+` in `ls -l`.** An ACL is overriding what you see; run `getfacl`.
6. **Permissions look right, access still denied, on RHEL.** It is SELinux. `ls -lZ`, then the Security chapter.
