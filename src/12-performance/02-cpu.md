# CPU

## Measuring

```bash
nproc                                  # usable cores
lscpu                                  # topology, flags, cache, NUMA
lscpu -e                               # per-CPU: socket, core, node, frequency
cat /proc/cpuinfo | grep -c processor

mpstat -P ALL 1 3                      # PER-CPU utilisation - the useful one
#   CPU  %usr %nice %sys %iowait %irq %soft %steal %idle
#   all  24.1  0.00  3.2    0.10 0.00  0.50   0.00  72.1
#     0  98.0  0.00  2.0    0.00 0.00  0.00   0.00   0.0    <- one core pinned
#     1   1.0  0.00  1.0    0.00 0.00  0.00   0.00  98.0

pidstat 1 5                            # per-process CPU over time
pidstat -t 1 5                         # per THREAD
pidstat -u -p $(pgrep -d, nginx) 1 5
sar -u 1 5
sar -P ALL 1 3
```

**`mpstat -P ALL` is what distinguishes a single-threaded bottleneck from a busy machine.** One core at 100% with the rest idle looks like 25% overall utilisation in `top`, and no amount of adding cores will help.

```bash
# Which process, which thread
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,comm --sort=-%cpu | head
ps -eLo pid,tid,pcpu,comm --sort=-pcpu | head        # threads
top -H -p <pid>
pidstat -t -p <pid> 1
```

## Context switches and interrupts

```bash
vmstat 1 5                             # the 'in' and 'cs' columns
pidstat -w 1 5                         # context switches per process
#   PID   cswch/s  nvcswch/s  Command
#   1234    12.00    8500.00  myapp            <- 8500 INVOLUNTARY per second

sar -w 1 5
cat /proc/interrupts | head -20
watch -n1 'cat /proc/interrupts | head -20'
```

| Metric | Means |
| --- | --- |
| `cswch/s` | **voluntary** — the process gave up the CPU, usually waiting for I/O |
| **`nvcswch/s`** | **involuntary — the scheduler preempted it: too many runnable threads** |
| `in` | interrupts per second — high means device or timer load |

**High involuntary context switches mean CPU contention**, not a slow process. The fix is fewer runnable threads, not a faster CPU.

## Profiling with `perf`

```bash
sudo dnf install -y perf               # RHEL
sudo apt install -y linux-tools-common linux-tools-$(uname -r)   # Debian/Ubuntu

sudo perf top                          # live, where the CPU is going
sudo perf top -p <pid>
sudo perf top -e cycles:k              # kernel only

sudo perf record -F 99 -a -g -- sleep 30
sudo perf report --stdio | head -40
sudo perf report                       # interactive

sudo perf stat -a -- sleep 10
#     12,345,678,901  cycles
#      9,876,543,210  instructions   #  0.80  insn per cycle
#        123,456,789  cache-misses   #  12.3% of all cache refs
#            1,234     context-switches

sudo perf stat -p <pid> -- sleep 10
sudo perf sched record -- sleep 5 && sudo perf sched latency | head
```

**`perf top` answers "which function is burning the CPU" in one command.** When the answer is a kernel symbol, the problem is usually a syscall storm; when it is an application symbol, it is the application.

```bash
# Flame graphs, for anything non-trivial
sudo perf record -F 99 -a -g -- sleep 30
sudo perf script > out.perf
# then with Brendan Gregg's FlameGraph scripts:
./stackcollapse-perf.pl out.perf | ./flamegraph.pl > flame.svg
```

## Syscall-level investigation

```bash
sudo strace -c -p <pid>                # COUNT syscalls for a while, then Ctrl-C
#   % time  seconds   usecs/call  calls   errors  syscall
#    85.21  2.145000          12  178750          futex
#     8.03  0.202100           4   50525          read

sudo strace -f -e trace=openat -p <pid>
sudo strace -T -p <pid>                # time spent in each call
sudo ltrace -c -p <pid>                # library calls

# Much lower overhead than strace
sudo dnf install -y bcc-tools bpftrace
sudo /usr/share/bcc/tools/execsnoop     # every new process
sudo /usr/share/bcc/tools/opensnoop     # every file opened
sudo /usr/share/bcc/tools/runqlat       # run queue latency histogram
sudo /usr/share/bcc/tools/profile -F 99 30
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'
```

**`strace` slows the target by an order of magnitude or more.** Use `strace -c` for a short sample to find the hot syscall, then switch to `bpftrace` or a BCC tool for anything sustained on a production system.

## Scheduling priority

RHCSA names "adjust process scheduling" as an objective.

```bash
nice -n 10 ./batch-job.sh              # start with lower priority
nice -n -5 ./important.sh              # higher priority - needs root
renice -n 10 -p 1234                   # change a running process
renice -n 5 -u alice                   # every process of a user
renice -n 5 -g developers

ps -eo pid,ni,pri,comm --sort=-ni | head
chrt -p 1234                           # scheduling policy
```

| Nice value | Priority |
| --- | --- |
| **-20** | highest — root only |
| 0 | the default |
| **+19** | lowest |

**Only root can lower a nice value.** A user may make their own process nicer, never more important. Each step of 1 changes the CPU share by roughly 10%.

```bash
# Real-time scheduling - use with great care
sudo chrt -f 50 ./latency-critical     # SCHED_FIFO
sudo chrt -r 50 ./rt-task              # SCHED_RR
chrt -o -p 0 1234                      # back to SCHED_OTHER
chrt -m                                # show the valid priority ranges
```

**A SCHED\_FIFO process that never yields will hang the machine.** It outranks everything, including kernel threads. `kernel.sched_rt_runtime_us` caps real-time tasks at 95% of each second specifically to leave you a way back in.

## Finding and killing CPU hogs

Also an explicit RHCSA objective.

```bash
ps -eo pid,ppid,user,%cpu,%mem,etime,comm --sort=-%cpu | head -10
top -b -n1 -o %CPU | head -15
pidstat 1 3 | sort -k8 -rn | head

# Signals, in increasing severity
kill -TERM <pid>            # 15 - polite; the default
kill -INT <pid>             # 2  - as if Ctrl-C
kill -HUP <pid>             # 1  - often means 'reload configuration'
kill -QUIT <pid>            # 3  - terminate and dump core
kill -KILL <pid>            # 9  - LAST RESORT, no cleanup
kill -STOP <pid> ; kill -CONT <pid>    # pause and resume

pkill -f 'python.*worker'
pkill -u alice
killall -TERM nginx
pkill --signal HUP sshd

# Whole process groups and sessions
kill -TERM -<pgid>
systemctl kill myapp.service
systemctl kill -s SIGKILL myapp.service
```

**Always try `TERM` before `KILL`.** `SIGKILL` gives the process no chance to flush buffers, close files or remove locks, which turns a slow shutdown into a corrupted database. And `kill -9` cannot kill a `D`-state process at all — it is in the kernel, not in userspace.

```bash
# Stop something eating the machine without killing it
kill -STOP <pid>            # frozen; investigate at leisure
renice -n 19 -p <pid>       # or just make it irrelevant
kill -CONT <pid>
```

## CPU affinity and NUMA

```bash
taskset -cp 1234                       # which CPUs may this process use?
taskset -cp 0-3 1234                   # pin it to cores 0-3
taskset -c 0,1 ./myapp                 # start it pinned

numactl --hardware
#   available: 2 nodes (0-1)
#   node 0 cpus: 0 1 2 3   node 0 size: 32768 MB
#   node 1 cpus: 4 5 6 7   node 1 size: 32768 MB
#   node distances:  0: 10 21   1: 21 10

numactl --cpunodebind=0 --membind=0 ./myapp
numastat
numastat -p <pid>
```

**On a NUMA machine, memory attached to the other socket is roughly twice as slow to reach.** `numastat -p <pid>` showing a lot of `numa_miss` means the process is running on one node and using the other's memory — pin it, or let the kernel's automatic balancing handle it.

## CPU frequency and power

```bash
sudo dnf install -y kernel-tools
cpupower frequency-info
cpupower frequency-set -g performance       # or powersave, schedutil
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
grep MHz /proc/cpuinfo
turbostat --interval 5                      # Intel: real frequencies and C-states
```

**A laptop-derived `powersave` governor on a server costs real throughput.** `tuned-adm profile throughput-performance` sets this and much else correctly — see the tuned section.

## A complete worked diagnosis

"Load average is 12 on a 4-core box and users report slowness."

```bash
# 1. Is it CPU or I/O?
vmstat 1 5
#    r  b   swpd  free  ...  wa st
#   11  0      0  2.1G  ...   1  0        <- r=11 on 4 cores: CPU SATURATION

# 2. Is it one core or all of them?
mpstat -P ALL 1 3
#   all  94.2 ... 2.1 idle          <- all four, genuinely busy

# 3. Who?
pidstat 1 3 | sort -k8 -rn | head -5
#   PID   %usr %system  %CPU  Command
#   4411  96.2    1.1   97.3  python3
#   4412  95.8    1.0   96.8  python3
#   4413  94.1    1.2   95.3  python3

# 4. What are they, and who started them?
ps -o pid,ppid,user,lstart,cmd -p 4411,4412,4413
systemctl status 4411
pstree -p 4411

# 5. What are they actually doing?
sudo perf top -p 4411
#   42.11%  python3.12  [.] _PyEval_EvalFrameDefault
#   18.03%  libm.so.6   [.] __ieee754_exp_fma
#   -> genuine computation, not a lock or a syscall storm

sudo strace -c -p 4411 & sleep 10; kill %1
#   almost no syscalls -> CPU-bound in user space, as expected

# 6. Mitigate NOW, without killing the work
for p in 4411 4412 4413; do sudo renice -n 19 -p $p; done
uptime                                  # interactive responsiveness returns

# 7. Fix it properly: bound it for next time
sudo systemctl set-property batch.service CPUQuota=200%
sudo systemctl set-property batch.service CPUWeight=20
systemctl show batch.service -p CPUQuotaPerSecUSec -p CPUWeight

# 8. Confirm
systemd-cgtop
mpstat -P ALL 1 3
```

Step 6 before step 7 is deliberate: `renice` restores service in one second, and the durable fix can then be applied without pressure.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| One core at 100%, others idle | single-threaded application |
| High `sy` | syscall storm — `strace -c` or `perf top` |
| High `si` (soft IRQ) | network interrupt load; check IRQ affinity and RSS |
| High `st` | hypervisor contention; nothing to fix in the guest |
| High `nvcswch/s` | too many runnable threads for the cores |
| Load high, CPU idle | I/O wait or D-state processes |
| CPU frequency stuck low | the `powersave` governor, or thermal throttling |
| Slow only on one NUMA node | memory locality — `numastat -p` |

```bash
# Thermal throttling
turbostat --interval 5 | head
dmesg -T | grep -i 'thermal\|throttl'
cat /sys/class/thermal/thermal_zone*/temp
```

## Exam traps

1. **Reading overall CPU% and missing one pinned core.**
2. **`kill -9` as the first action.**
3. **Trying to kill a `D`-state process.**
4. **Non-root attempting a negative nice value.**
5. **Running `strace` on a busy production process** and making it slower.
6. **Ignoring `st`** on a virtual machine.
7. **Using `chrt -f`** without understanding that it can hang the machine.
