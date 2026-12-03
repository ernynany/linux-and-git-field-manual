# Performance methodology

## The first sixty seconds

When someone says "the server is slow", run these ten commands before forming an opinion. Each one takes a second and eliminates a whole category of cause.

```bash
uptime                     # load average: is it busy at all?
dmesg -T | tail -20        # OOM kills, I/O errors, hardware faults
vmstat 1 5                 # CPU, memory, swap, I/O at a glance
mpstat -P ALL 1 3          # per-CPU: is one core pinned?
pidstat 1 3                # which processes are using CPU
iostat -xz 1 3             # per-device disk: %util and await
free -h                    # memory and swap
sar -n DEV 1 3             # network throughput per interface
sar -n TCP,ETCP 1 3        # retransmits and failed connections
top -b -n1 | head -20      # the overall picture
```

```bash
sudo dnf install -y sysstat procps-ng       # RHEL
sudo apt install -y sysstat procps          # Debian/Ubuntu
sudo systemctl enable --now sysstat         # historical collection
```

**Install `sysstat` before you need it.** `sar` collects history every ten minutes; without it, you can only see the system as it is now, and "it was slow an hour ago" becomes unanswerable.

## The USE method

For every resource, ask three questions in this order:

|  | Means | Check with |
| --- | --- | --- |
| **Utilisation** | how much of the time it is busy | `%util`, `%usr+%sys`, memory used |
| **Saturation** | how much work is **queued** | run queue, `await`, swap-in rate, `nr_running` |
| **Errors** | failures | `dmesg`, `ifconfig` errors, `smartctl`, `nstat` |

**Saturation matters more than utilisation.** A disk at 100% `%util` with 1 ms `await` is fine — it is simply always busy. A disk at 60% `%util` with 200 ms `await` is in trouble. Utilisation tells you a resource is in use; saturation tells you something is waiting for it.

| Resource | Utilisation | Saturation | Errors |
| --- | --- | --- | --- |
| CPU | `mpstat` `%idle` | load average, `vmstat` `r` column | `mcelog`, `dmesg` |
| Memory | `free -h` | `vmstat` `si/so`, `pgscan` | OOM in `dmesg` |
| Disk | `iostat` `%util` | `iostat` `aqu-sz`, `await` | `smartctl`, `dmesg` |
| Network | `sar -n DEV` | `nstat` drops, `ss -ti` retransmits | `ip -s link` errors |

## Load average, read correctly

```bash
uptime
#   14:23:11 up 12 days,  3:41,  2 users,  load average: 4.52, 3.81, 2.19
#                                                        1min  5min  15min
nproc
#   4
cat /proc/loadavg
#   4.52 3.81 2.19 5/412 31204
#                  ^^^ runnable/total threads, last PID
```

**On Linux, load average counts processes that are runnable *or* in uninterruptible sleep.** That second part is the one people miss: a machine with four idle CPUs and a hung NFS mount can show a load average of 50. Load is not a CPU metric.

| Load vs cores | Means |
| --- | --- |
| Below `nproc` | spare capacity |
| Around `nproc` | fully used, not queuing |
| Above `nproc` | **work is waiting** — for CPU, or for I/O |
| Very high, CPUs idle | **blocked on I/O**, not CPU-bound |

```bash
# Is the load CPU or I/O?
vmstat 1 5
#   procs -------memory------ ---swap-- -----io---- -system-- ------cpu-----
#    r  b   swpd   free  buff  cache   si   so    bi    bo   in   cs us sy id wa st
#    4  0      0 812344  2104 918204    0    0     0    12  512  891 95  3  2  0  0
#    0  7      0 810112  2104 918204    0    0  8192   140  402  621  2  3 15 80  0

# First line: r=4, us=95   -> CPU bound
# Second line: b=7, wa=80  -> BLOCKED ON I/O
```

| `vmstat` column | Meaning |
| --- | --- |
| **`r`** | **processes waiting for CPU** — above `nproc` means CPU saturation |
| **`b`** | **processes blocked on I/O** — anything sustained is a problem |
| `si`/`so` | swap in/out per second — **non-zero is bad** |
| `bi`/`bo` | blocks in/out |
| `in`/`cs` | interrupts and context switches per second |
| `us`/`sy` | user and system CPU |
| **`wa`** | **CPU idle while waiting for I/O** |
| **`st`** | **steal — the hypervisor took our CPU** |

**Ignore the first line of `vmstat` output.** It is an average since boot and tells you nothing about now.

## Reading `top` properly

```bash
top
#   %Cpu(s):  2.1 us,  1.3 sy,  0.0 ni, 15.2 id, 81.2 wa,  0.1 hi,  0.1 si,  0.0 st
```

| Field | Means | Alarming when |
| --- | --- | --- |
| `us` | user space | high **and** the application should not be busy |
| `sy` | kernel | above \~30% — syscall storm, or driver trouble |
| `ni` | niced processes | rarely matters |
| `id` | idle |  |
| **`wa`** | **waiting for I/O** | **sustained above \~10%** |
| `hi`/`si` | hardware/software interrupts | `si` high — network interrupt load |
| **`st`** | **stolen by the hypervisor** | **above 0 on a VM: the host is oversubscribed** |

```bash
# Useful top keys, once it is running
# 1  per-CPU breakdown        M  sort by memory      P  sort by CPU
# T  sort by time             c  full command line   H  show threads
# x  highlight the sort column  V  process tree       k  kill
# W  save the configuration to ~/.config/procps/toprc

# Batch mode, for scripts
top -b -n1 -o %CPU | head -15
top -b -n1 -o %MEM | head -15
top -b -n1 -p "$(pgrep -d, nginx)"
```

**`st` above zero on a cloud VM means you are not getting the CPU you paid for.** No amount of tuning inside the guest fixes it; the answer is a different instance type or a less contended host.

## Better tools, where available

```bash
sudo dnf install -y htop btop atop nmon sysstat dstat bpftrace

htop                       # interactive, readable
btop                       # prettier, more information
atop                       # RECORDS HISTORY including exited processes
atop -r /var/log/atop/atop_20261201 -b 14:00
dstat -tcdngy 1
nmon
glances
pcp                        # Performance Co-Pilot, on RHEL
```

**`atop` is the one worth installing on a server.** It samples every ten minutes by default and records which processes existed, including ones that have since exited — which is the only way to answer "what was eating the CPU at 03:00 last night?"

```bash
sudo systemctl enable --now atop atop-rotate
ls /var/log/atop/
atop -r /var/log/atop/atop_$(date +%Y%m%d)
```

## Historical data with `sar`

```bash
sar                        # today's CPU, every 10 minutes
sar -u 1 5                 # CPU, live
sar -r                     # memory
sar -S                     # swap
sar -b                     # I/O transfer rates
sar -d -p                  # per-device I/O, with friendly names
sar -n DEV                 # network
sar -q                     # run queue and load average
sar -w                     # context switches
sar -f /var/log/sa/sa15    # a specific day of the month
sar -s 02:00:00 -e 04:00:00    # a time window
```

**`sar -f /var/log/sa/saNN` is how you investigate a problem that is already over.** Without `sysstat` running, that data does not exist.

## A triage script

```bash
#!/usr/bin/env bash
# perf-triage.sh - the first sixty seconds, automated
set -uo pipefail

hr() { printf '\n=== %s ===\n' "$1"; }

hr "Uptime and load";        uptime
hr "Cores";                  nproc
hr "Recent kernel messages"; dmesg -T 2>/dev/null | tail -15
hr "CPU / memory / IO";      vmstat 1 3 | tail -2
hr "Per-CPU";                mpstat -P ALL 1 1 2>/dev/null | tail -n +4
hr "Top CPU";                ps -eo pid,ppid,user,%cpu,%mem,comm --sort=-%cpu | head -8
hr "Top memory";             ps -eo pid,ppid,user,%cpu,%mem,rss,comm --sort=-%mem | head -8
hr "Memory";                 free -h
hr "Swap activity";          vmstat 1 2 | tail -1 | awk '{print "si="$7" so="$8}'
hr "Disk";                   iostat -xz 1 2 2>/dev/null | tail -n +7
hr "Filesystems";            df -hP -x tmpfs -x devtmpfs
hr "Inodes";                 df -iP -x tmpfs -x devtmpfs
hr "Network";                sar -n DEV 1 1 2>/dev/null | grep -vE 'lo|^$|Average'
hr "TCP retransmits";        nstat -az 2>/dev/null | grep -iE 'retrans|drop' | head
hr "Listening";              ss -tuln | head -15
hr "Failed units";           systemctl --failed --no-legend
hr "OOM kills";              dmesg -T 2>/dev/null | grep -i 'killed process' | tail -5
hr "D-state processes";      ps -eo stat,pid,comm | awk '$1 ~ /^D/'
```

**Processes in `D` state are blocked in the kernel and cannot be killed.** A list of them points straight at the stuck resource — usually a disk or an NFS mount.

```bash
# What is a D-state process waiting on?
sudo cat /proc/<pid>/stack
sudo cat /proc/<pid>/wchan; echo
ps -eo pid,stat,wchan:30,comm | awk '$2 ~ /^D/'
```

## The decision tree

| Observation | Next step |
| --- | --- |
| High load, high `us` | CPU bound — `pidstat`, `perf top` |
| High load, high `sy` | kernel — `strace -c`, `perf top`, check for a syscall storm |
| High load, high `wa`, low CPU | **I/O bound** — `iostat -xz`, `iotop` |
| High load, everything idle | **D-state processes** — a hung mount or device |
| `st` above 0 | the hypervisor is stealing CPU; nothing to fix in the guest |
| `si`/`so` non-zero | **swapping** — memory pressure |
| Low load, still slow | **a single thread**, a lock, or the network |
| Slow only sometimes | `atop`/`sar` history, or `mtr` for the network |
| Service slow, system idle | the application — use `curl -w` timing breakdown |

**"Low load but slow" is usually a single-threaded bottleneck or network latency**, and no amount of system tuning will touch it. `curl -w` splitting DNS, connect, TLS and time-to-first-byte (see the Networking chapter) separates these in one command.

## Exam traps

1. **Reading load average as a CPU metric.** It includes uninterruptible sleep.
2. **Using the first line of `vmstat`**, which is an average since boot.
3. **Tuning before measuring.**
4. **Ignoring `st`** on a VM and tuning the guest instead.
5. **No `sysstat` installed**, so there is no history when it matters.
6. **Treating 100% `%util` as a problem** without looking at `await`.
7. **Trying to `kill -9` a D-state process.** It will not die.
