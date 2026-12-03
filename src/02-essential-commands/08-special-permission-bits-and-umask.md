# Special permission bits and umask

Beyond `rwx` there are three more bits, written as a fourth octal digit in front of the usual three.

| Bit | Octal | Symbol | On a file | On a directory |
| --- | --- | --- | --- | --- |
| setuid | 4000 | `s` in the user triplet | run with the **file owner's** identity | no effect on Linux |
| setgid | 2000 | `s` in the group triplet | run with the **file group's** identity | **new entries inherit the directory's group** |
| sticky | 1000 | `t` in the other triplet | no effect | **only the owner may delete** entries |

## setuid

A setuid binary runs as its owner rather than as you. This is how an unprivileged user can change their own password — `/usr/bin/passwd` is owned by root and setuid, so it runs as root and can write to `/etc/shadow`.

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x. 1 root root 32656 ... /usr/bin/passwd
#    ^ s instead of x in the owner triplet

ls -l /usr/bin/sudo /usr/bin/su /usr/bin/mount
```

Setting and clearing it:

```bash
sudo chmod u+s /usr/local/bin/tool     # symbolic
sudo chmod 4755 /usr/local/bin/tool    # octal
sudo chmod u-s /usr/local/bin/tool
```

A capital **`S`** instead of lowercase `s` means the bit is set but the underlying `x` is not — almost always a mistake:

```
-rwSr--r--    # setuid set, but not executable: useless
-rwsr-xr-x    # correct
```

**setuid is a security liability.** Any bug in a setuid-root program is a path to root. Audit them:

```bash
sudo find / -xdev -perm -4000 -type f -ls 2>/dev/null
```

Two things it does **not** do: it has no effect on directories on Linux, and **it is ignored on shell scripts** on every modern kernel. A setuid shell script does nothing; if you need privilege, use `sudo` rules instead.

## setgid

On a *file*, setgid is the group-identity equivalent of setuid. On a **directory** it does something different and far more useful: every file created inside inherits the directory's group, and every subdirectory created inside also inherits the setgid bit.

This is the foundation of shared project directories:

```bash
sudo groupadd devs
sudo mkdir -p /srv/project
sudo chgrp devs /srv/project
sudo chmod 2775 /srv/project      # 2 = setgid, 775 = rwxrwxr-x

ls -ld /srv/project
# drwxrwsr-x. 2 root devs ... /srv/project
#       ^ s in the group triplet
```

Now any member of `devs` who creates a file there produces a file owned by group `devs`, so the others can read and write it. Without setgid, each file would get the creator's own primary group and collaboration would break silently.

```bash
sudo chmod g+s /srv/project       # symbolic equivalent
sudo chmod g-s /srv/project       # remove
```

Setgid only affects **newly created** entries. Fix the existing ones separately:

```bash
sudo chgrp -R devs /srv/project
sudo find /srv/project -type d -exec chmod 2775 {} +
sudo find /srv/project -type f -exec chmod 664 {} +
```

## The sticky bit

On a world-writable directory, the sticky bit restricts deletion: you may only delete an entry if you own the entry, own the directory, or are root. Without it, write permission on the directory lets anyone delete anyone's files.

`/tmp` is the canonical example:

```bash
ls -ld /tmp
# drwxrwxrwt. 15 root root ... /tmp
#          ^ t instead of x in the other triplet

sudo chmod +t /srv/shared-dropbox
sudo chmod 1777 /srv/shared-dropbox
sudo chmod -t /srv/shared-dropbox
```

A capital **`T`** again means the bit is set without the underlying `x`.

The canonical shared-upload directory is `1777`; the canonical shared *team* directory is `2775`. Combining both gives `3775`, which is occasionally what a task wants: group-inheriting and deletion-protected.

## Reading the fourth digit

```bash
stat -c '%a %n' /tmp /usr/bin/passwd /srv/project
# 1777 /tmp
# 4755 /usr/bin/passwd
# 2775 /srv/project
```

When you set a four-digit mode, the leading digit replaces **all three** special bits. `chmod 755 dir` on a setgid directory silently removes the setgid bit. To keep it, use symbolic form (`chmod g+w dir`) or write all four digits.

## umask

New files do not get the permissions you might expect, because the **umask** removes bits from a base value.

|  | Base | Reason |
| --- | --- | --- |
| New file | `666` (`rw-rw-rw-`) | files are never created executable |
| New directory | `777` (`rwxrwxrwx`) | directories need `x` to be usable |

The umask is **subtracted** (strictly, its bits are cleared):

| umask | New file | New directory | Typical on |
| --- | --- | --- | --- |
| `022` | `644` | `755` | root, and most system accounts |
| `002` | `664` | `775` | ordinary users on RHEL and Ubuntu (user private groups) |
| `027` | `640` | `750` | hardened systems — nothing for "other" |
| `077` | `600` | `700` | maximum privacy, one user per machine |

```bash
umask                  # show, e.g. 0022
umask -S               # symbolic: u=rwx,g=rx,o=rx
umask 027              # set for this shell and its children
umask 0027             # same

# Prove it
umask 022; touch f1; mkdir d1; ls -l f1; ls -ld d1   # 644, 755
umask 077; touch f2; mkdir d2; ls -l f2; ls -ld d2   # 600, 700
```

**Making a umask permanent** depends on the scope you want:

```bash
# One user
echo 'umask 027' >> ~/.bashrc

# All users, login shells - both families
sudo tee /etc/profile.d/99-umask.sh >/dev/null <<'EOF'
umask 027
EOF
sudo chmod 644 /etc/profile.d/99-umask.sh

# System-wide default used by login and PAM
# RHEL: /etc/login.defs -> UMASK 077
# Debian/Ubuntu: /etc/login.defs -> UMASK 022, plus pam_umask
sudo grep -i '^UMASK' /etc/login.defs
```

A drop-in under `/etc/profile.d/` is the portable answer and the one exams accept. Note that `/etc/profile.d/` scripts run for **login** shells only — the Users & groups chapter explains which startup file runs when, and it matters here.

**umask does not apply to `cp` or `tar` restoring existing permissions**, and it does not apply when a program sets an explicit mode (which is why `ssh-keygen` always produces a `600` private key regardless of your umask).

## Putting it together: a shared team directory

The complete, correct recipe — a frequent exam task and a daily real-world one:

```bash
# 1. The group
sudo groupadd engineering
sudo usermod -aG engineering alice
sudo usermod -aG engineering bob

# 2. The directory: group-owned, setgid, group-writable
sudo mkdir -p /srv/engineering
sudo chgrp engineering /srv/engineering
sudo chmod 2770 /srv/engineering

# 3. Make sure new files are group-writable
#    (users need umask 002, or an ACL - see the next section)

# 4. Verify
ls -ld /srv/engineering        # drwxrws---. root engineering
sudo -u alice touch /srv/engineering/test
ls -l /srv/engineering/test    # group should be 'engineering'
```

If step 4 shows the wrong group, the setgid bit is missing. If the file is group-readable but not group-**writable**, the users' umask is `022` and you need either `umask 002` or a default ACL — the next section.

## Exam traps

1. **`chmod 775` wipes setgid.** Always write the fourth digit, or use symbolic form, when a special bit must survive.
2. **Capital `S` or `T`.** The special bit is set but `x` is missing. Re-read the task — it almost certainly wants lowercase.
3. **setuid on a script does nothing.** Kernels ignore it. Use `sudo`.
4. **setgid fixes new files only.** Existing files need `chgrp -R`.
5. **umask set in `.bashrc` does not apply to a login shell task.** Use `/etc/profile.d/` for system-wide, and test with `su - user`, not `su user`.
6. **`find -perm -4000` versus `-perm 4000`.** The first finds every setuid file; the second only those whose mode is *exactly* `4000`, which is almost none.
