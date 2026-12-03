# User accounts

## Creating

```bash
sudo useradd alice                        # minimal - see the Debian warning below
sudo useradd -m alice                     # -m: create the home directory
sudo useradd -m -c 'Alice Chen' -s /bin/bash alice
sudo useradd -m -u 1500 -g devs -G wheel,docker -s /bin/bash alice
```

| Flag | Sets |
| --- | --- |
| `-m` | create the home directory (and copy `/etc/skel`) |
| `-M` | do **not** create a home directory |
| `-d /path` | home directory path |
| `-u 1500` | a specific UID |
| `-g group` | **primary** group |
| `-G g1,g2` | **supplementary** groups |
| `-s /bin/bash` | login shell |
| `-c 'text'` | GECOS comment |
| `-e 2027-01-01` | account expiry date |
| `-f 30` | inactive days after password expiry |
| `-r` | a **system** account: UID below 1000, no home, no ageing |
| `-N` | do not create a user private group |
| `-k /path` | use a different skeleton directory |
| `-p 'hash'` | pre-hashed password (never a plaintext one) |

**The one real distribution difference in this chapter.** On RHEL, `useradd alice` creates the home directory by default. On Debian and Ubuntu it does **not** — you must pass `-m`, or the user logs in to a non-existent home and lands in `/`.

```bash
# Portable, and correct on both
sudo useradd -m -s /bin/bash alice

# Check what the defaults actually are on this machine
useradd -D
grep -E '^(CREATE_HOME|UMASK|HOME_MODE|USERGROUPS_ENAB)' /etc/login.defs
```

Debian also ships `adduser`, an interactive Perl wrapper that prompts for everything and is friendlier:

```bash
sudo adduser alice          # Debian/Ubuntu only - interactive
sudo adduser alice devs     # add an existing user to a group
```

`adduser` does not exist on RHEL (where `adduser` is merely a symlink to `useradd`), so **use `useradd` for anything that must work on both** — and on an exam.

## Defaults and skeleton files

```bash
useradd -D                              # show current defaults
sudo useradd -D -s /bin/bash            # change the default shell
sudo useradd -D -b /home                # change the default home base
cat /etc/default/useradd                # the file -D edits
cat /etc/login.defs                     # UID ranges, umask, ageing defaults
```

Whatever is in `/etc/skel` is copied into every new home directory created with `-m`:

```bash
ls -la /etc/skel
# .bashrc  .bash_profile  .bash_logout

# Give every future user a standard config
sudo cp company-vimrc /etc/skel/.vimrc
sudo mkdir -p /etc/skel/.config
```

Changing `/etc/skel` affects **future** accounts only. Existing users are untouched.

## User private groups

Both families create a group with the same name as each new user and make it their primary group. This looks redundant but is deliberate: it lets the default umask be `002` (group-writable) without exposing files to anyone, because the user is the only member of their own group. It is what makes the shared-directory setgid pattern work safely.

```bash
id alice
# uid=1001(alice) gid=1001(alice) groups=1001(alice),1005(devs)

sudo useradd -N -g users bob     # opt out: primary group 'users' instead
```

## Modifying

```bash
sudo usermod -c 'Alice Chen, Engineering' alice      # comment
sudo usermod -s /bin/zsh alice                       # shell
sudo usermod -l alicec alice                         # rename the LOGIN
sudo usermod -u 2000 alice                           # change UID
sudo usermod -g engineering alice                    # change primary group
sudo usermod -d /srv/alice -m alice                  # move the home directory
sudo usermod -e 2027-06-30 alice                     # account expiry
sudo usermod -e '' alice                             # remove expiry
sudo usermod -L alice                                # lock the password
sudo usermod -U alice                                # unlock
sudo usermod -s /sbin/nologin alice                  # block interactive login
```

**The `-aG` trap — learn this before you touch a production system:**

```bash
sudo usermod -aG docker alice        # APPEND to supplementary groups - correct
sudo usermod -G docker alice         # REPLACE every supplementary group - destructive
```

Without `-a`, `usermod -G` sets the supplementary list to exactly what you typed, silently removing the user from `wheel`, `sudo` and everything else. The usual way this is discovered is that someone loses sudo access. **`-a` is only valid with `-G`**; there is no `-aG` for any other option.

Always verify afterwards:

```bash
id alice
sudo usermod -aG devs alice && id -nG alice
```

Changing the UID does not update files elsewhere on the system:

```bash
sudo usermod -u 2000 alice           # home directory is fixed up automatically
sudo find / -xdev -uid 1001 -exec chown 2000 {} +   # everything else is not
```

## Deleting

```bash
sudo userdel alice                   # account only; home directory stays
sudo userdel -r alice                # account AND home directory and mail spool
sudo userdel -f alice                # force, even if logged in - dangerous
```

The correct removal procedure, in order:

```bash
# 1. What do they own, outside their home directory?
sudo find / -xdev \( -user alice -o -group alice \) -ls 2>/dev/null

# 2. Are they logged in or running anything?
who | grep alice
sudo pgrep -au alice

# 3. Stop their processes
sudo pkill -u alice
sleep 5
sudo pkill -9 -u alice

# 4. Archive the home directory before deleting it
sudo tar -czf /backup/alice-$(date +%F).tar.gz /home/alice

# 5. Remove
sudo userdel -r alice

# 6. Find anything now orphaned
sudo find / -xdev -nouser -o -nogroup 2>/dev/null
```

Step 6 matters: files left with a numeric owner will be silently inherited by the next account that gets that UID.

**Lock rather than delete when you can.** It is reversible, preserves ownership, and is what most organisations' leaver process actually requires:

```bash
sudo usermod -L -e 1 -s /sbin/nologin alice
# -L locks the password, -e 1 expires the account, -s blocks the shell
```

## System and service accounts

```bash
sudo useradd -r -s /sbin/nologin -d /var/lib/myapp -M myapp
sudo useradd -r -s /usr/sbin/nologin myapp      # Debian path
```

`-r` gives a UID below 1000, no password ageing, and no home directory by default. Service accounts should never have a usable shell.

## Creating several accounts at once

```bash
# A loop
for u in alice bob carol; do
    sudo useradd -m -s /bin/bash -G devs "$u"
    echo "$u:$(openssl rand -base64 12)" | sudo chpasswd
done

# newusers: from a passwd-format file
cat > /tmp/newusers.txt <<'EOF'
dave:InitialPass1:::Dave Smith:/home/dave:/bin/bash
eve:InitialPass2:::Eve Jones:/home/eve:/bin/bash
EOF
sudo newusers /tmp/newusers.txt
sudo shred -u /tmp/newusers.txt      # it contained plaintext passwords

# chpasswd: set many passwords at once
echo 'alice:NewPass123' | sudo chpasswd
sudo chpasswd < /tmp/passwords.txt
sudo chpasswd -e < /tmp/hashes.txt   # -e: the input is already hashed
```

Never leave a file of plaintext passwords on disk. `shred -u` overwrites before unlinking.

## Verifying your work

Every account task should end with these:

```bash
id alice
getent passwd alice
sudo chage -l alice
ls -ld /home/alice                   # should be drwx------ alice alice
sudo -u alice whoami                 # can they actually become this user?
sudo lslogins alice                  # a good summary, if available
```

`ls -ld /home/alice` catches a surprisingly common failure: a home directory created by hand as root, left owned by root, so the user cannot write to their own home.

```bash
sudo mkdir /home/alice
sudo chown alice:alice /home/alice
sudo chmod 700 /home/alice
sudo cp -a /etc/skel/. /home/alice/
sudo chown -R alice:alice /home/alice
# On RHEL, also:
sudo restorecon -Rv /home/alice
```

## Exam traps

1. **`useradd` without `-m` on Debian/Ubuntu.** No home directory.
2. **`usermod -G` without `-a`.** Wipes every other group.
3. **`userdel` without `-r`** leaves the home directory and the task is marked incomplete.
4. **A home directory owned by root.** Always check with `ls -ld`.
5. **Changing a UID leaves old files behind.** `find -uid` and `chown`.
6. **`adduser` does not exist on RHEL.** Use `useradd`.
7. **Forgetting `restorecon` after creating a home directory by hand on RHEL.** SSH key authentication will then fail with no useful message.
