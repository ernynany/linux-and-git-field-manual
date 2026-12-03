# Processes

## Concepts

A **process** is a running program with its own memory, file descriptors, environment and identity.

| Term | Meaning |
| --- | --- |
| **PID** | process ID, unique while it runs |
| **PPID** | the parent's PID — every process except PID 1 has one |
| **PID 1** | `systemd`, started by the kernel; it adopts orphans |
| **UID / EUID** | the real and effective user — a setuid program differs between them |
| **Thread** | a unit of execution sharing the process's memory |
| **Zombie** | finished, but its parent has not read the exit status |
| **Orphan** | its parent died; re-parented to PID 1 |
| **Daemon** | a background service with no controlling terminal |

Processes are created by **fork** (duplicate yourself) followed by **exec** (replace your image with a new program). This is why every process has a parent and why the tree in `pstree` exists.

## Process states

The `STAT` column in `ps` is one of the fastest diagnostics available:

| Code | State | Meaning |
| --- | --- | --- |
| `R` | running | on a CPU, or ready to run |
| `S` | interruptible sleep | waiting for something, normal for idle daemons |
| `D` | **uninterruptible sleep** | blocked in the kernel, nearly always disk or NFS I/O |
| `T` | stopped | suspended with `Ctrl-Z` or SIGSTOP |
| `Z` | zombie | finished, awaiting its parent |
| `I` | idle | an idle kernel thread |

Suffixes: `<` high priority, `N` low priority, `s` session leader, `l` multi-threaded, `+` in the foreground process group.

**A process in `D` state cannot be killed**, not even with `SIGKILL` — it is inside a kernel call. Many `D` processes at once means your storage is stuck; look at the disk or the NFS server, not the process.

## `ps`

`ps` accepts three incompatible option syntaxes for historical reasons. Learn two invocations and ignore the rest:

```bash
ps aux             # BSD style: every process, every user, with %CPU and %MEM
ps -ef             # UNIX style: every process, with PPID
```

```bash
ps aux | head -3
# USER  PID %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
# root    1  0.0  0.4 173292 13992 ?    Ss   09:14   0:03 /usr/lib/systemd/systemd
```

| Column | Meaning |
| --- | --- |
| `%CPU` | share of one CPU's time since the process started — an average, not a live reading |
| `VSZ` | virtual memory reserved (can be huge and meaningless) |
| `RSS` | **resident set size** — physical RAM actually used. This is the number that matters |
| `TTY` | controlling terminal; `?` means none, i.e. a daemon |
| `STAT` | the state codes above |
| `TIME` | total CPU time consumed |

The forms worth keeping:

```bash
ps -ef --forest                 # the process tree
ps auxf                         # the same, BSD style
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head
ps -eo pid,comm,rss --sort=-rss | head        # biggest memory users
ps -u alice                     # one user's processes
ps -C sshd                      # by command name
ps -p 1234 -o cmd=              # the full command line of one PID
ps -eLf                         # one line per THREAD
ps -eo pid,stat,cmd | awk '$2 ~ /^Z/'         # zombies
```

`ps -eo ... --sort=-%cpu` is the exam answer to "identify CPU-intensive processes", and `--sort=-rss` to the memory version.

## `pstree`

```bash
pstree                 # the whole tree
pstree -p              # with PIDs
pstree -u              # show user changes
pstree -a              # with command-line arguments
pstree -p 1234         # one subtree
pstree -s 1234         # the ancestry of one PID
```

`pstree -s <pid>` answers "what started this?" in one line, which is the quickest way to find out why a stray process exists.

## `top` and `htop`

```bash
top
top -u alice           # one user
top -p 1234,5678       # specific PIDs
top -b -n 1            # batch mode: one snapshot, for scripts
top -H                 # threads
```

Inside `top`:

| Key | Action |
| --- | --- |
| `P` | sort by CPU |
| `M` | sort by memory |
| `T` | sort by cumulative time |
| `k` | kill a process (asks for the PID) |
| `r` | renice a process |
| `u` | filter by user |
| `1` | show each CPU core separately |
| `c` | toggle full command line |
| `H` | toggle threads |
| `W` | save your settings to `~/.toprc` |
| `q` | quit |

The load average on the top line is the number of processes **running or waiting for disk** averaged over 1, 5 and 15 minutes. Compare it against your core count:

```bash
nproc                  # how many cores
uptime                 # load averages
cat /proc/loadavg
```

A load of 4.0 on 4 cores is fully busy; on 1 core it is badly overloaded. A high load with low CPU usage means processes are blocked on I/O — look for `D` states.

`htop` is far nicer if available (`apt install htop` / `dnf install htop`), with mouse support, tree view (`F5`) and search (`F3`).

## Finding processes

```bash
pgrep nginx                     # PIDs matching a name
pgrep -l nginx                  # with names
pgrep -a nginx                  # with full command lines
pgrep -u alice                  # by user
pgrep -f '/usr/bin/python3 app.py'    # match the FULL command line
pgrep -c sshd                   # count
pgrep -P 1234                   # children of a PID

pidof nginx                     # similar, exact name match

# What is using this file or directory?
sudo lsof /var/log/messages
sudo lsof +D /var/log           # everything under a directory
sudo fuser -v /var/log/messages
sudo fuser -km /mnt/data        # KILL everything using a mount - before unmounting

# What is listening on a port?
sudo ss -tulpn | grep ':80'
sudo lsof -i :80
```

`pgrep -f` matters: without `-f`, only the executable name is matched, so a Python service shows as `python3` and `pgrep myapp` finds nothing.

## Signals

A signal is an asynchronous notification. `kill` sends one; it does not necessarily kill.

| Number | Name | Default action | Catchable |
| --- | --- | --- | --- |
| 1 | `SIGHUP` | terminate — but daemons conventionally **reload their config** | yes |
| 2 | `SIGINT` | terminate (what `Ctrl-C` sends) | yes |
| 3 | `SIGQUIT` | terminate and dump core | yes |
| 9 | `SIGKILL` | **kill immediately** | **no** |
| 15 | `SIGTERM` | terminate politely — the default | yes |
| 18 | `SIGCONT` | continue a stopped process | — |
| 19 | `SIGSTOP` | **suspend** | **no** |
| 20 | `SIGTSTP` | suspend (what `Ctrl-Z` sends) | yes |

```bash
kill -l                   # list every signal
kill 1234                 # SIGTERM, the default
kill -15 1234             # the same, explicitly
kill -9 1234              # SIGKILL
kill -HUP 1234            # reload config
kill -SIGTERM 1234        # by full name

killall nginx             # by exact process name
killall -9 -u alice       # every process of a user
pkill nginx               # by pattern
pkill -9 -f 'python3 app.py'
pkill -u alice            # all of alice's processes
pkill -HUP rsyslogd
```

**Always try SIGTERM first.** `SIGKILL` gives the process no chance to flush buffers, close files or remove lock files, which is how databases become corrupt and stale PID files block a restart. Escalate only when a process ignores SIGTERM:

```bash
kill 1234
sleep 5
kill -0 1234 2>/dev/null && kill -9 1234   # still alive? then force
```

`kill -0` sends no signal at all — it just tests whether the process exists and you may signal it. It is the standard liveness check in scripts.

**Zombies cannot be killed** — they are already dead. They hold only a PID table entry. Kill or restart the *parent* so it reaps them:

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'   # find zombies and their parents
kill -HUP <ppid>
```

A handful of zombies is harmless. Thousands mean a buggy parent that never calls `wait()`.

## Inspecting a running process

```bash
ls -l /proc/1234/exe            # the binary
ls -l /proc/1234/cwd            # working directory
ls -l /proc/1234/fd             # open file descriptors
cat /proc/1234/cmdline | tr '\0' ' '
cat /proc/1234/environ | tr '\0' '\n'    # its environment
cat /proc/1234/status           # UIDs, memory, threads, signals
cat /proc/1234/limits           # its resource limits

sudo lsof -p 1234               # the friendly version of /proc/PID/fd
sudo strace -p 1234             # trace system calls live
sudo strace -f -e trace=openat -p 1234    # -f follows children
sudo timeout 5 strace -p 1234   # always bound it, or it hangs your terminal
sudo ltrace -p 1234             # library calls
```

`strace` writes to **stderr**, so to capture it you need `2>` or `-o`:

```bash
sudo strace -o /tmp/trace.log -f -p 1234
sudo strace -f -e trace=kill -p 1234 2> /tmp/signals.log
```

The `/proc/1234/fd` listing is the fastest way to answer "which log file is this process actually writing to" and "why is the disk still full after I deleted the file" — a deleted-but-open file shows as `(deleted)`.

```bash
sudo lsof +L1            # every open file with no directory entry left
```

## Exam traps

1. **`kill -9` as a first resort.** It corrupts state. The task usually wants a graceful stop, and for a service it wants `systemctl stop`, not `kill` at all.
2. **`pgrep name` misses interpreted services.** Use `pgrep -f`.
3. **Zombies are not the problem.** Fix the parent.
4. **`D` state cannot be killed.** Investigate storage.
5. **`%CPU` in `ps` is a lifetime average.** For a live reading use `top`.
6. **`VSZ` is not memory usage.** Read `RSS`.
7. **`strace` output vanishing.** It goes to stderr; redirect with `2>` and bound it with `timeout`.
