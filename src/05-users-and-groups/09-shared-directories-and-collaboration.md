# Shared directories and collaboration

This is the task that pulls together everything in this chapter and the permissions sections of Essential commands. It appears on both exams, and it is one of the few places where getting three things right still leaves it broken.

## The problem

Alice and Bob are both in the `engineering` group. You create `/srv/engineering`, make it group-writable, and they still cannot edit each other's files. Two things are wrong:

1. **Files inherit the creator's primary group**, not the directory's. Alice's file is owned by group `alice`, so Bob — who is not in group `alice` — has only "other" access.
2. **The default umask strips group write.** With `umask 022`, new files are `644` — group-readable, not group-writable.

The setgid bit fixes the first. The umask or an ACL fixes the second.

## The complete recipe

```bash
# 1. The group
sudo groupadd engineering
sudo usermod -aG engineering alice
sudo usermod -aG engineering bob

# 2. The directory, owned by the group, setgid, group-writable, closed to others
sudo mkdir -p /srv/engineering
sudo chown root:engineering /srv/engineering
sudo chmod 2770 /srv/engineering
#            ^ 2 = setgid: new entries inherit group 'engineering'
#             770 = rwx for owner and group, nothing for others

# 3. Make new files group-WRITABLE, not just group-readable.
#    Option A: a default ACL - works regardless of each user's umask
sudo setfacl -m  g:engineering:rwx /srv/engineering
sudo setfacl -d -m g:engineering:rwx /srv/engineering
sudo setfacl -d -m o::--- /srv/engineering

#    Option B: rely on umask 002 for those users (fragile - see below)

# 4. Verify - as the actual users, not as root
ls -ld /srv/engineering
# drwxrws---+ 2 root engineering ... /srv/engineering
#       ^ s = setgid          ^ + = an ACL is present

sudo -u alice touch /srv/engineering/alice-file
sudo -u bob   touch /srv/engineering/bob-file
ls -l /srv/engineering
# both should show group 'engineering' and -rw-rw----

sudo -u bob   sh -c 'echo edited >> /srv/engineering/alice-file' && echo 'bob can edit'
sudo -u alice sh -c 'echo edited >> /srv/engineering/bob-file'   && echo 'alice can edit'
```

Step 4 is the task. Without it you do not know whether it works, and on an exam "it looks right" is not a pass.

## Why the ACL is better than the umask

Both approaches work, but they fail differently:

|  | setgid + `umask 002` | setgid + default ACL |
| --- | --- | --- |
| Depends on | every user's umask | nothing |
| Breaks when | a user sets `umask 022` in `.bashrc` | — |
| Applies to files created by scripts, cron, services | only if their umask is right | yes |
| Survives a user copying a file in | depends | yes |
| Visible in `ls -l` | no | yes, the `+` |

If the task says "group members must be able to edit each other's files", the ACL is the robust answer. If it specifies a umask, set the umask.

Setting the umask for the group, if you go that way:

```bash
sudo tee /etc/profile.d/engineering-umask.sh >/dev/null <<'EOF'
if id -nG | grep -qw engineering; then
    umask 002
fi
EOF
sudo chmod 644 /etc/profile.d/engineering-umask.sh
```

Remember this runs for **login shells only** — so it does not help a cron job or a service.

## Fixing an existing directory

setgid and default ACLs apply to **newly created** entries only. An existing tree needs a separate pass:

```bash
# Ownership
sudo chgrp -R engineering /srv/engineering

# Directories get setgid and group rwx; files get group rw
sudo find /srv/engineering -type d -exec chmod 2775 {} +
sudo find /srv/engineering -type f -exec chmod 664 {} +

# Or with ACLs, recursively
sudo setfacl -R -m  g:engineering:rwX /srv/engineering
sudo setfacl -R -d -m g:engineering:rwX /srv/engineering
```

Note the capital `X` — it adds execute to directories and to files that already have it, never to plain data files. Using `rwx` instead would make every text file executable.

## Variations the exams ask for

**A drop box — anyone may add, only the owner may delete:**

```bash
sudo mkdir -p /srv/dropbox
sudo chmod 1777 /srv/dropbox
#            ^ 1 = sticky bit
ls -ld /srv/dropbox      # drwxrwxrwt
```

**Shared and protected — group inheritance plus deletion protection:**

```bash
sudo chmod 3770 /srv/engineering    # 2 setgid + 1 sticky = 3
ls -ld /srv/engineering             # drwxrws--T
```

**Read-only for a second group:**

```bash
sudo setfacl -m  g:auditors:rx /srv/engineering
sudo setfacl -d -m g:auditors:rx /srv/engineering
```

**One user excluded despite being in the group:**

```bash
sudo setfacl -m u:contractor:--- /srv/engineering
```

A named-user ACL entry is checked before the group entry, so this denies them specifically.

## On RHEL, do not forget SELinux

A shared directory outside the standard locations needs a context, or services that touch it will be denied even though the permissions are perfect:

```bash
ls -ldZ /srv/engineering

# If a web server or Samba must read it
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/engineering(/.*)?'
sudo restorecon -Rv /srv/engineering

# And a boolean, for home-directory sharing
sudo setsebool -P httpd_enable_homedirs on
```

The Security chapter covers this properly. The rule to remember here: **a file *moved* into the directory keeps its old context; a file *copied* in inherits the right one.** Run `restorecon -Rv` after any move.

## A verification script

Worth keeping — it checks every layer in order:

```bash
#!/usr/bin/env bash
DIR="${1:?usage: $0 <directory> <group> <user1> <user2>}"
GRP="${2:?}"; U1="${3:?}"; U2="${4:?}"

echo "--- Directory ---"
ls -ld "$DIR"
stat -c '%a %U:%G' "$DIR"
[[ $(stat -c '%a' "$DIR") == 2* || $(stat -c '%a' "$DIR") == 3* ]] \
  && echo '  setgid: OK' || echo '  setgid: MISSING'

echo "--- ACLs ---"
getfacl -p "$DIR" 2>/dev/null | grep -E 'group|default|mask'

echo "--- Membership ---"
for u in "$U1" "$U2"; do
  id -nG "$u" | grep -qw "$GRP" && echo "  $u in $GRP: OK" || echo "  $u in $GRP: MISSING"
done

echo "--- Live test ---"
sudo -u "$U1" touch "$DIR/.t1" 2>/dev/null && echo "  $U1 can create: OK"
sudo -u "$U2" sh -c "echo x >> '$DIR/.t1'" 2>/dev/null \
  && echo "  $U2 can edit $U1's file: OK" || echo "  $U2 can edit $U1's file: FAILED"
stat -c '  group of new file: %G' "$DIR/.t1"
sudo rm -f "$DIR/.t1"

echo "--- SELinux ---"
command -v getenforce >/dev/null && { getenforce; ls -ldZ "$DIR"; }
```

## Exam traps

1. **Forgetting setgid.** Files get the creator's primary group and nobody else can touch them.
2. **setgid set, but umask is `022`.** Group members can read but not write. Use a default ACL.
3. **Applying setgid to an existing tree** and expecting old files to change. They do not.
4. **`chmod 770` after setting setgid** silently removes it. Write all four digits.
5. **Not testing as the real users.** Everything works as root.
6. **Group membership not picked up** because the user has an existing session.
7. **SELinux on RHEL** blocking a service from the directory despite correct permissions.
