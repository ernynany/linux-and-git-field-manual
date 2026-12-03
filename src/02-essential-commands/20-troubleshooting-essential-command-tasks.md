# Troubleshooting essential-command tasks

## "Permission denied" when the permissions look correct

Run these five, in this order. One of them is always the answer:

```bash
namei -l /full/path/to/file      # 1. is a PARENT directory blocking you?
getfacl /full/path/to/file       # 2. is an ACL overriding the bits?
lsattr /full/path/to/file        # 3. is it immutable (chattr +i)?
ls -lZ /full/path/to/file        # 4. SELinux context (RHEL)
findmnt -T /full/path/to/file    # 5. is the filesystem mounted read-only?
```

| Symptom in the output | Cause | Fix |
| --- | --- | --- |
| a parent directory without `x` | path traversal blocked | `chmod o+x` on that directory |
| a `+` in `ls -l`, `#effective:` in `getfacl` | ACL mask clipping | `setfacl -m m::rwx` |
| `----i--------` in `lsattr` | immutable | `sudo chattr -i` |
| context like `user_home_t` under `/var/www` | SELinux | `restorecon -Rv` |
| `ro` in `findmnt` options | read-only mount | `mount -o remount,rw` |

And always confirm by becoming the user who is failing:

```bash
sudo -u alice cat /srv/data/file
sudo -u alice -s        # a full shell as them
```

## "No space left on device" but `df -h` shows space

```bash
df -i                            # inodes exhausted?
sudo lsof +L1                    # deleted files still held open by a process
findmnt -T /path                 # is this actually the filesystem you think?
du -xsh /* 2>/dev/null | sort -h # where did it go
```

The deleted-but-open case is the one that surprises people: you removed a 40 GB log, `df` did not change, and the space returns only when the process holding it restarts.

```bash
sudo lsof +L1 | awk '{print $1, $2, $7, $9}'
sudo systemctl restart rsyslog           # or whatever holds it
# Or truncate it in place instead of deleting next time:
sudo truncate -s 0 /var/log/huge.log
```

The inode case usually means millions of small files:

```bash
sudo find /var -xdev -type d -exec sh -c \
  'echo "$(ls -A "$1" 2>/dev/null | wc -l) $1"' _ {} \; 2>/dev/null \
  | sort -rn | head
```

## "Command not found"

```bash
type -a mycommand                # alias, function, builtin or file?
echo "$PATH"                     # is its directory in the path?
ls -l /usr/local/bin/mycommand   # does it exist, and is it executable?
file /usr/local/bin/mycommand    # is it the right architecture?
head -1 script.sh                # is the shebang correct?
cat -A script.sh | head -1       # CRLF line endings?

# Which package would provide it?
dnf provides '*/mycommand'       # RHEL
apt-file search bin/mycommand    # Debian/Ubuntu
```

**`bad interpreter: No such file or directory`** on a script that clearly exists almost always means Windows line endings — the shebang reads `#!/bin/bash\r` and there is no such file:

```bash
sed -i 's/\r$//' script.sh
```

If `sudo mycommand` fails but `mycommand` works, `sudo` uses a reduced `secure_path`:

```bash
sudo grep secure_path /etc/sudoers
sudo env PATH="$PATH" mycommand
```

## A script works interactively but fails from cron

This is the most common real-world version of "it works on my machine". Cron runs with a nearly empty environment, a different shell, no terminal, and `$HOME` possibly unset.

```bash
# Reproduce it
env -i /bin/sh -c '/path/to/script.sh'
```

The fixes, in order of how often they are the answer:

1. Use **absolute paths** for every command and file in the script.
2. Set `PATH` explicitly at the top of the script.
3. Do not rely on `~`, `$HOME`, or the current directory — `cd` somewhere explicit.
4. Redirect output, or you will never see the error: `>> /var/log/job.log 2>&1`.
5. Remember `%` must be escaped in a crontab — `\%`.

## A file is being written but you cannot find it

```bash
sudo lsof -p "$(pgrep -f myapp)"      # every file the process has open
ls -l /proc/"$(pgrep -f myapp)"/fd    # the same, from /proc
sudo lsof -p PID | grep -i log
```

## Output is missing or truncated

```bash
command 2>&1 | less          # was it on stderr all along?
command | cat                # is the tool buffering because it sees a pipe?
stdbuf -oL command | grep x  # force line buffering
unbuffer command | grep x    # from the 'expect' package
```

Many tools buffer their output in 4 KB blocks when stdout is a pipe rather than a terminal, which makes `grep` on a live stream look frozen. `stdbuf -oL` fixes it.

## Filenames that fight back

```bash
ls -b                        # show escape sequences
ls -Q                        # quote the names
find . -name '-*'            # files whose name starts with a dash
rm -- -weirdfile             # -- ends option parsing
rm ./-weirdfile              # or anchor it with ./

# Files with spaces or newlines: never parse ls
find . -type f -print0 | xargs -0 ...
while IFS= read -r -d '' f; do printf '%s\n' "$f"; done < <(find . -print0)
```

## The general method

When a task fails and the cause is not obvious:

1. **Read the whole error message.** Linux errors are usually accurate and specific; people skim them.
2. **Reproduce the smallest version.** One file, one user, one command.
3. **Run it as the affected user**, not as root — `sudo -u`.
4. **Check the four layers in order**: path permissions, ACLs, attributes, SELinux/AppArmor.
5. **Look at logs with timestamps**: `journalctl -f` in one terminal while you reproduce in another.
6. **Use `strace` when nothing else explains it**: `sudo timeout 10 strace -f -e trace=openat,stat <command>` shows exactly which file it failed to open and why.

That last one feels advanced but is often the fastest route: it tells you the actual failing syscall rather than the program's interpretation of it.

## A quick self-test for this chapter

If you can do all of these from memory, the chapter is done:

- Find every file in `/var` over 100 MB not modified in 60 days, and list them before deleting.
- Create a shared directory where `devs` members can edit each other's files, and prove it works with two accounts.
- Hard link and symlink the same file, delete the original, and explain both outcomes.
- Convert a `.tar.bz2` to a `.tar.gz` and verify the contents match.
- Redirect a command's stdout and stderr to two different files, then to one file, then discard both while keeping the exit code.
- Explain why `chmod 077 file` makes a file unreadable to its owner.
- Find which file descriptor a running process is writing its log to.
