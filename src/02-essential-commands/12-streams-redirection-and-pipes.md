# Streams, redirection and pipes

## The three standard streams

Every process starts with three open file descriptors:

| FD | Name | Default | Purpose |
| --- | --- | --- | --- |
| 0 | **stdin** | the keyboard | input |
| 1 | **stdout** | the terminal | normal output |
| 2 | **stderr** | the terminal | errors and warnings |

Both 1 and 2 go to your screen by default, which is why they look like one stream — but they are separate, and separating them is the whole point of this section.

```bash
ls /etc /nope
# ls: cannot access '/nope': No such file or directory   <- fd 2
# /etc:                                                   <- fd 1
# adjtime  aliases  ...

ls /etc /nope 2>/dev/null     # errors discarded, listing kept
ls /etc /nope 1>/dev/null     # listing discarded, error kept
```

## Redirecting output

```bash
command > file         # stdout to file, TRUNCATING it
command >> file        # stdout appended
command 2> file        # stderr to file
command 2>> file       # stderr appended
command > out 2> err   # each to its own file
command &> file        # BOTH to one file (bash)
command &>> file       # both, appended (bash)
command > file 2>&1    # both, POSIX-portable form
command > /dev/null 2>&1   # discard everything
```

`/dev/null` is a kernel-provided black hole: writes succeed and vanish, reads return end-of-file immediately.

## `2>&1` and why order matters

`2>&1` means **"make file descriptor 2 point wherever 1 currently points"**. It copies the *current* destination, so it must come **after** you have redirected 1.

```bash
command > file 2>&1     # 1 goes to file, THEN 2 follows it  -> both in file
command 2>&1 > file     # 2 follows 1 (still the terminal), THEN 1 goes to file
                        # -> stdout in file, errors on screen
```

The second form is not a mistake — it is occasionally exactly what you want — but it is almost never what the person typing it meant. This appears on exams.

The practical uses:

```bash
# Log everything from a script
./deploy.sh > /var/log/deploy.log 2>&1

# Keep only the errors
./build.sh > /dev/null 2> build-errors.log

# Only the exit code matters
systemctl is-active nginx > /dev/null 2>&1 && echo running

# Pipe stderr instead of stdout
command 2>&1 >/dev/null | grep -i warning
```

## Redirecting input

```bash
command < file           # read stdin from a file
sort < unsorted.txt
wc -l < file.txt         # note: no filename in the output
mysql -u root < dump.sql
while read -r line; do echo "$line"; done < input.txt
```

`wc -l < file` versus `wc -l file` is a small but real difference: the first prints only the number, because `wc` never sees a filename. That makes it the better form inside a script.

## Here-documents and here-strings

A **here-document** feeds a block of literal text to a command's stdin. This is how you write multi-line files from a script.

```bash
cat > /etc/motd <<'EOF'
Welcome to the production server.
All activity is logged.
EOF
```

**The quoting of the delimiter decides whether variables expand**, and getting it wrong is a common bug:

```bash
name="world"

cat <<EOF          # UNquoted: variables and $(...) expand
Hello $name, today is $(date +%F)
EOF
# -> Hello world, today is 2026-12-01

cat <<'EOF'        # QUOTED: everything is literal
Hello $name, today is $(date +%F)
EOF
# -> Hello $name, today is $(date +%F)
```

Use `<<'EOF'` whenever the content contains `$` that must survive — shell scripts, `awk` programs, systemd units, crontabs.

```bash
cat <<-EOF         # <<- strips LEADING TABS (tabs only, not spaces)
	indented in the script
	but flush in the output
EOF
```

Writing a privileged file from an unprivileged shell needs `tee`, because redirection happens in **your** shell, before `sudo` runs:

```bash
sudo echo 'text' > /etc/file          # FAILS: the shell opens the file as you
echo 'text' | sudo tee /etc/file      # works
echo 'text' | sudo tee -a /etc/file   # append

sudo tee /etc/sysctl.d/99-custom.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
EOF
```

That `sudo tee ... >/dev/null <<'EOF'` pattern is the standard way to create a system config file in one command, and it is used throughout this manual.

A **here-string** is the single-line version:

```bash
grep root <<< "$(cat /etc/passwd)"
bc <<< '3 * 7'
tr a-z A-Z <<< "hello"
```

## Pipes

A pipe connects one process's stdout to the next process's stdin. Both run **at the same time**, which is why `grep x hugefile | head -5` returns instantly instead of reading the whole file.

```bash
ps aux | grep nginx
cat /var/log/syslog | grep -i error | wc -l
dmesg | tail -20
ss -tulpn | grep ':80'
```

**Pipes carry stdout only.** To pipe errors as well:

```bash
command 2>&1 | grep -i error      # both streams
command |& grep -i error          # bash shorthand for the same
```

`tee` splits a stream so it goes to a file *and* onward:

```bash
command | tee output.log                  # screen and file
command | tee -a output.log               # append
command | tee output.log | grep ERROR     # file gets everything, screen gets errors
make 2>&1 | tee build.log | tail -5
```

## Process substitution

Bash can present a command's output as if it were a filename. This solves problems that pipes cannot, because many commands need file *arguments*, not stdin.

```bash
# Compare the output of two commands - impossible with a plain pipe
diff <(ls /etc) <(ls /etc.bak)
diff <(sort file1) <(sort file2)
diff <(ssh host1 rpm -qa | sort) <(ssh host2 rpm -qa | sort)

# Feed several sources to one command
cat <(echo header) data.txt <(echo footer)

# The other direction: send output INTO a command
command > >(gzip > out.gz)
```

The `diff <(cmd) <(cmd)` idiom is one of the most useful things in this chapter: comparing two servers' package lists, two users' environments, or a config before and after a tool rewrote it.

## The pipeline exit status

By default `$?` after a pipeline is the status of the **last** command only:

```bash
false | true; echo $?           # 0 - the failure is invisible

set -o pipefail
false | true; echo $?           # 1

echo "${PIPESTATUS[@]}"         # the status of every stage: 1 0
```

`set -o pipefail` belongs in every serious script, alongside `set -e` and `set -u` — see the Automation chapter.

## Named pipes

A FIFO is a pipe with a filename, letting unrelated processes connect:

```bash
mkfifo /tmp/mypipe
ls -l /tmp/mypipe        # prw-r--r--   <- type p

# Terminal 1 - blocks until a writer appears
cat < /tmp/mypipe

# Terminal 2
echo 'hello' > /tmp/mypipe

rm /tmp/mypipe
```

## Useful special files

| Path | Behaviour |
| --- | --- |
| `/dev/null` | discards writes, reads return EOF |
| `/dev/zero` | reads return endless null bytes |
| `/dev/random` | cryptographic random bytes |
| `/dev/urandom` | the same, never blocks — use this one |
| `/dev/stdin`, `/dev/stdout`, `/dev/stderr` | the streams, as paths |
| `/dev/tty` | the terminal, even when stdout is redirected |
| `/dev/full` | writes fail with "No space left on device" — for testing |

```bash
dd if=/dev/zero of=test.img bs=1M count=100
head -c 32 /dev/urandom | base64          # a random password
echo 'always visible' > /dev/tty          # bypass a redirect
```

## Exam-pattern recipes

```bash
# Split the two streams into separate files
command > /opt/out.txt 2> /opt/err.txt

# Merge both into one file
command > /opt/all.txt 2>&1

# Throw away all output, save only the exit code
command > /dev/null 2>&1; echo $? > /opt/code.txt

# Save output AND watch it
command 2>&1 | tee /opt/all.txt

# Count errors without keeping them
command 2>&1 >/dev/null | wc -l
```

## Exam traps

1. **`>` truncates before the command runs.** `sort file > file` produces an empty file. Use `sort file > tmp && mv tmp file`, or `sort -o file file`.
2. **`2>&1` placement.** After the stdout redirect, not before.
3. **`sudo cmd > /etc/file` fails.** The redirect is performed by your shell. Use `sudo tee`.
4. **Pipes do not carry stderr.** Add `2>&1` before the pipe.
5. **An unquoted here-doc delimiter expands variables.** For literal content — scripts, awk programs, crontabs — quote it: `<<'EOF'`.
6. **`$?` after a pipeline** reports the last stage only. Use `pipefail` or `PIPESTATUS`.
