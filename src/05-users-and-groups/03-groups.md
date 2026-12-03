# Groups

## Primary versus supplementary

Every user has exactly **one primary group** and any number of **supplementary groups**.

|  | Primary | Supplementary |
| --- | --- | --- |
| How many | exactly one | zero or more |
| Stored in | field 4 of `/etc/passwd` | field 4 of `/etc/group` |
| Used for | the group owner of **files the user creates** | permission checks only |
| Changed with | `usermod -g` | `usermod -aG`, `gpasswd -a` |
| Shown by `id` as | `gid=` | `groups=` |

The practical difference: when alice creates a file, its group owner is her **primary** group. Her supplementary groups grant her access to other people's files but never determine what she creates — unless the directory has the setgid bit, which overrides this.

```bash
id alice
# uid=1001(alice) gid=1001(alice) groups=1001(alice),1005(devs),10(wheel)
#                 ^^^ primary      ^^^^^^^^^^^^^^^^^^ all groups

id -gn alice      # alice      - primary group name
id -Gn alice      # alice devs wheel
groups alice      # the same
```

## Creating and removing

```bash
sudo groupadd devs
sudo groupadd -g 1500 devs            # a specific GID
sudo groupadd -r sysgroup             # a system group, GID below 1000

sudo groupmod -n developers devs      # rename
sudo groupmod -g 1600 devs            # change the GID

sudo groupdel devs                    # remove
```

`groupdel` refuses to remove a group that is someone's **primary** group. Change their primary group first:

```bash
sudo groupdel devs
# groupdel: cannot remove the primary group of user 'alice'

sudo usermod -g users alice
sudo groupdel devs
```

Changing a GID leaves files behind, exactly as with UIDs:

```bash
sudo groupmod -g 1600 devs
sudo find / -xdev -gid 1500 -exec chgrp 1600 {} + 2>/dev/null
```

## Managing membership

Three commands do the same job. Know all three, because tasks phrase it differently:

```bash
# usermod - the portable one, and the one to default to
sudo usermod -aG devs alice           # ADD (note the -a)
sudo usermod -G devs,wheel alice      # REPLACE the whole supplementary list

# gpasswd - purpose-built, and safer because there is no -a to forget
sudo gpasswd -a alice devs            # add
sudo gpasswd -d alice devs            # delete
sudo gpasswd -M alice,bob,carol devs  # set the member list exactly
sudo gpasswd -A alice devs            # make alice a group administrator

# Debian/Ubuntu only
sudo adduser alice devs
sudo deluser alice devs
```

**`gpasswd -a` cannot destroy other memberships**, which makes it the safer choice when you are tired. `usermod -aG` is the one that appears in exam answers because it works everywhere.

To remove someone from a group with `usermod` you must list every group they should keep, which is exactly the dangerous pattern — so use `gpasswd -d` instead:

```bash
sudo gpasswd -d alice devs            # clear and safe
```

## The change does not apply to existing sessions

This is the most reported "bug" in this chapter and it is not a bug. Group membership is read at login and copied into the process. Adding a user to a group changes the files, not the running shell.

```bash
sudo usermod -aG docker alice

# In alice's existing shell:
id                 # docker is NOT listed
groups             # not listed either

# Three ways to pick it up:
newgrp docker      # start a subshell with docker as the primary group
su - alice         # a fresh login session
# or simply log out and back in
```

`newgrp` changes the **primary** group for that subshell, which also changes what new files are owned by — useful, but not identical to a fresh login. For verifying a task, prefer `su - alice` or a new SSH session.

```bash
# Verify from the outside, which always reflects the files
id alice
getent group docker
```

## The groups that grant privilege

These are the ones worth knowing by name:

| Group | On | Grants |
| --- | --- | --- |
| `wheel` | RHEL | sudo access, via the default `/etc/sudoers` rule |
| `sudo` | Debian/Ubuntu | the same |
| `adm` | both | read access to most of `/var/log` |
| `docker` | both | **effectively root** — see below |
| `libvirt`, `kvm` | both | manage virtual machines |
| `systemd-journal` | both | read the full journal |
| `lp`, `dialout`, `audio`, `video` | both | device access |

**Membership of `docker` is equivalent to root.** Anyone in it can run `docker run -v /:/host -it alpine chroot /host`, which is a root shell on the host. Treat it as a privileged group and audit it:

```bash
getent group docker wheel sudo adm
```

The wheel/sudo split is the single most common cross-distribution mistake:

```bash
# RHEL
sudo usermod -aG wheel alice
# Debian/Ubuntu
sudo usermod -aG sudo alice

# Check which group your sudoers actually trusts, rather than assuming
sudo grep -E '^%' /etc/sudoers /etc/sudoers.d/* 2>/dev/null
```

## Group passwords and `newgrp`

A group can have a password, letting a non-member join it temporarily. This is rare and generally discouraged, but it appears in the manual pages and occasionally in exams:

```bash
sudo gpasswd devs             # set a group password
newgrp devs                   # a non-member is prompted for it
sudo gpasswd -r devs          # remove the group password
sudo gpasswd -R devs          # disable newgrp access to the group entirely
```

## Auditing group membership

```bash
# Every group a user belongs to
id -nG alice

# Every member of a group, primary AND supplementary - the complete answer
{ getent group devs | cut -d: -f4 | tr ',' '\n'
  getent passwd | awk -F: -v gid="$(getent group devs | cut -d: -f3)" \
    '$4 == gid {print $1}'
} | sort -u | grep -v '^$'

# All groups on the system
getent group | cut -d: -f1 | sort

# Groups with no members at all
getent group | awk -F: '$4 == "" {print $1}'

# Who can use sudo
getent group wheel sudo 2>/dev/null

# Duplicate GIDs
cut -d: -f3 /etc/group | sort -n | uniq -d
```

That first compound command is worth keeping: listing a group's members by reading `/etc/group` alone **misses everyone whose primary group it is**, which is the single most common auditing error in this area.

## Exam traps

1. **`usermod -G` without `-a`.** The most destructive mistake in this chapter.
2. **Primary members are not in `/etc/group`.** Audit with `id`, or the compound command above.
3. **Changes need a new login.** Verify with `su - alice`, not in your own shell.
4. **`wheel` on RHEL, `sudo` on Debian.** Check `/etc/sudoers` rather than assuming.
5. **`groupdel` refuses a primary group.** Reassign the user first.
6. **Changing a GID orphans files.** `find -gid` and `chgrp`.
