# Memory

## Reading `free` correctly

```bash
free -h
#                total   used   free   shared  buff/cache   available
#   Mem:          15Gi   4.2Gi  512Mi   128Mi      10Gi        10Gi
#   Swap:        4.0Gi      0B  4.0Gi
```

**`free` being near zero is normal and good.** Linux uses every spare page for the file cache, and hands it back instantly when an application needs it. The number that matters is **`available`**.

| Column | Means |
| --- | --- |
| `total` | physical RAM |
| `used` | `total - free - buff/cache` |
| **`free`** | **genuinely unused — wasted memory; low is fine** |
| `shared` | tmpfs and shared memory |
| `buff/cache` | the **page cache — reclaimable** |
| **`available`** | **what a new application could get without swapping — THE number to watch** |

```bash
free -m -s 2                           # refresh every 2 seconds
free -h --si
cat /proc/meminfo
grep -E '^(MemTotal|MemFree|MemAvailable|Cached|SwapTotal|SwapFree|Dirty)' /proc/meminfo
vmstat -s | head -15
```

**`available` below about 10% of total is the point at which to be concerned**, not `free`.

## Per-process memory

```bash
ps -eo pid,user,%mem,rss,vsz,comm --sort=-%mem | head -10
pmap -x <pid> | tail -1
sudo smem -tk -s rss | tail -15        # the best per-process view
sudo smem -P nginx -tk
cat /proc/<pid>/status | grep -E 'VmRSS|VmSize|VmSwap'
sudo cat /proc/<pid>/smaps_rollup
```

| Metric | Means |
| --- | --- |
| `VSZ` | virtual size — **address space reserved, mostly meaningless** |
| **`RSS`** | **resident set — physical RAM in use, but shared pages counted for every process** |
| **`PSS`** | **proportional set — shared pages divided among users; the honest number** |
| `USS` | unique — what would be freed if this process exited |

**Summing RSS across processes always over-counts**, because every process using libc counts the same pages. `smem` reports PSS, which adds up correctly.

```bash
sudo dnf install -y smem
sudo smem -tk
#   PID User  Command              Swap    USS     PSS     RSS
#   ...
#   -------------------------------------------------------------
#   142                             0     3.1G    4.2G    8.9G
```

## Swap

```bash
swapon --show
free -h | grep Swap
vmstat 1 5                             # the si and so columns
sar -S 1 5
sar -W 1 5                             # swap pages per second

# Which processes are swapped out?
for f in /proc/[0-9]*/status; do
  awk '/^Name|^VmSwap/{printf "%s ", $2}' "$f" 2>/dev/null; echo
done | awk 'NF==2 && $2+0 > 0' | sort -k2 -rn | head
```

**Swap being *used* is not a problem; swap being *active* is.** A process that allocated memory at boot and never touched it again can sit in swap harmlessly for months. Sustained `si`/`so` traffic in `vmstat` means the machine is thrashing, and that is a real emergency.

```bash
# Swappiness: how eagerly the kernel swaps anonymous pages
cat /proc/sys/vm/swappiness
#   60      (the default; 30 or 10 suits most servers)
sudo sysctl -w vm.swappiness=10
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-swappiness.conf

# Clear swap (needs enough free RAM to hold it)
sudo swapoff -a && sudo swapon -a
```

| `vm.swappiness` | Behaviour |
| --- | --- |
| 0 | swap only to avoid OOM |
| 1–10 | **servers with plenty of RAM** |
| 60 | the default; favours the page cache |
| 100 | swap as readily as dropping cache |

**`swappiness=0` does not disable swap**, and it makes the OOM killer more likely. Use 1 or 10 if you want to discourage it.

See the Storage chapter for creating and sizing swap.

## The OOM killer

```bash
dmesg -T | grep -i 'killed process'
#   [Mon Dec  1 03:14:22 2026] Out of memory: Killed process 4411 (java)
#   total-vm:8388608kB, anon-rss:6291456kB, file-rss:0kB, oom_score_adj:0

journalctl -k --since today | grep -i -A5 'out of memory'
grep -i oom /var/log/messages
dmesg -T | grep -B20 'Out of memory' | head -40     # the full victim table
```

**The OOM killer's choice of victim surprises people.** It scores each process by memory footprint adjusted by `oom_score_adj`, and the largest usually loses — which is frequently the database rather than the leaking process that caused the shortage.

```bash
cat /proc/<pid>/oom_score
cat /proc/<pid>/oom_score_adj

# Protect something important (-1000 to +1000)
echo -500 | sudo tee /proc/<pid>/oom_score_adj
# Permanently, in a systemd unit:
#   [Service]
#   OOMScoreAdjust=-500

# Make a sacrificial process the preferred victim
echo 1000 | sudo tee /proc/<pid>/oom_score_adj

# systemd-oomd: kill based on PRESSURE, before the kernel's OOM killer
systemctl status systemd-oomd
oomctl
```

```ini
# A unit that is killed before anything else
[Service]
OOMScoreAdjust=800
MemoryMax=2G
MemoryHigh=1500M
```

**`MemoryMax` in a systemd unit contains a leak to one service.** Without it, a leaking process takes down whatever else the kernel decides to kill.

## Pressure stall information

```bash
cat /proc/pressure/memory
#   some avg10=0.00 avg60=0.00 avg300=0.00 total=0
#   full avg10=0.00 avg60=0.00 avg300=0.00 total=0
cat /proc/pressure/cpu
cat /proc/pressure/io

watch -n1 'cat /proc/pressure/*'
```

**PSI is the best early warning signal the kernel offers.** `some` is the percentage of time at least one task was stalled on that resource; `full` is the percentage where *everything* was stalled. Memory `full` above zero means the machine is already thrashing.

## Page cache and dirty pages

```bash
grep -E 'Dirty|Writeback' /proc/meminfo
sysctl vm.dirty_ratio vm.dirty_background_ratio
#   vm.dirty_ratio = 20                 # writers BLOCK at this % of RAM
#   vm.dirty_background_ratio = 10      # background flush starts here

sudo sysctl -w vm.dirty_background_bytes=268435456   # 256MB
sudo sysctl -w vm.dirty_bytes=536870912              # 512MB
sync                                                  # flush everything now

# Drop caches - for BENCHMARKING only, never as a 'fix'
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches
#   1 = page cache, 2 = dentries+inodes, 3 = both
```

**Dropping caches is not a performance fix.** It throws away work the kernel did for you, and everything is slower until the cache refills. It is legitimate only to get a cold-cache baseline for a benchmark.

**On a large-memory machine, percentage-based dirty limits are too generous.** 20% of 256 GB is 51 GB of dirty pages that must eventually be written, producing multi-second stalls. Set `vm.dirty_bytes` instead.

## Finding a memory leak

```bash
# 1. Watch RSS over time
while true; do
  printf '%s %s\n' "$(date +%T)" \
    "$(ps -o rss= -p <pid> | awk '{printf "%.1f MB", $1/1024}')"
  sleep 60
done | tee /tmp/rss.log

# 2. Where is the memory?
pmap -x <pid> | sort -k2 -rn | head -20
sudo cat /proc/<pid>/smaps_rollup
sudo grep -A1 heap /proc/<pid>/smaps | head

# 3. For a C/C++ process
valgrind --leak-check=full --show-leak-kinds=all ./myapp
sudo dnf install -y gperftools && HEAPPROFILE=/tmp/prof ./myapp

# 4. Is it the kernel, not userspace?
sudo slabtop -s c
cat /proc/slabinfo | sort -k3 -rn | head
#   growing dentry or inode_cache = a filesystem metadata leak
```

**If `smem` totals are flat but `MemAvailable` keeps falling, the leak is in the kernel**, usually slab. `slabtop -s c` sorts by cache size and names the culprit.

## Huge pages

```bash
grep Huge /proc/meminfo
cat /sys/kernel/mm/transparent_hugepage/enabled
#   [always] madvise never

# Many databases want THP disabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"

# Explicit huge pages, for a database that asks for them
sudo sysctl -w vm.nr_hugepages=1024                  # 1024 x 2MB = 2GB
echo 'vm.nr_hugepages = 1024' | sudo tee /etc/sysctl.d/99-hugepages.conf
```

**MongoDB, Redis, Oracle and PostgreSQL all document disabling transparent huge pages.** THP's defragmentation stalls show up as unexplained latency spikes.

## A complete worked diagnosis

"A service was killed overnight and nobody knows why."

```bash
# 1. Was it OOM?
journalctl -k --since yesterday | grep -i 'out of memory' -A3
#   Out of memory: Killed process 4411 (java) total-vm:8388608kB,
#   anon-rss:6291456kB, oom_score_adj:0

# 2. The full picture at the time
dmesg -T | grep -B25 'Out of memory' | grep -E 'Tasks state|^\[.*\] \[' | head -20
#   lists every process and its RSS at the moment of the kill

# 3. What did memory look like leading up to it?
sar -r -f /var/log/sa/sa$(date -d yesterday +%d) | head -30
#   kbmemfree  kbavail  %memused  kbcached
#   ...        falling steadily from 08:00 onwards

sar -W -f /var/log/sa/sa$(date -d yesterday +%d)
#   pswpin/s pswpout/s rising -> it was thrashing before it died

# 4. Which process was growing?
atop -r /var/log/atop/atop_$(date -d yesterday +%Y%m%d) -b 02:00 -e 04:00 -m

# 5. Is it still growing now?
ps -eo pid,rss,etime,comm --sort=-rss | head -5
for i in $(seq 5); do ps -o rss= -p "$(pgrep -f java | head -1)"; sleep 60; done

# 6. Contain it, so the next leak kills only itself
sudo systemctl set-property myapp.service MemoryMax=4G MemoryHigh=3G
sudo systemctl set-property myapp.service OOMPolicy=restart
systemctl show myapp.service -p MemoryMax -p MemoryHigh

# 7. Protect what must not be killed
sudo systemctl set-property postgresql.service OOMScoreAdjust=-800

# 8. Add an early warning
cat > /usr/local/bin/mem-watch.sh <<'EOF'
#!/usr/bin/env bash
avail=$(awk '/MemAvailable/{print int($2/1024)}' /proc/meminfo)
total=$(awk '/MemTotal/{print int($2/1024)}' /proc/meminfo)
pct=$(( avail * 100 / total ))
(( pct < 10 )) && logger -t mem-watch -p daemon.warning \
  "MemAvailable ${pct}% (${avail}MB of ${total}MB)"
EOF
chmod +x /usr/local/bin/mem-watch.sh
```

Step 6 is the durable fix. `MemoryMax` means the leaking service hits its own limit and is restarted, instead of the kernel choosing the database as the victim.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `free` shows almost no free memory | **normal** — look at `available` |
| `available` falling steadily | a leak; find it with `smem` over time |
| Sustained `si`/`so` in `vmstat` | thrashing — add RAM or reduce the workload |
| A process killed with no application error | the OOM killer — check `dmesg` |
| The wrong process was killed | `oom_score_adj`; protect it, cap the real culprit |
| `MemAvailable` falls, no process grows | a kernel slab leak — `slabtop -s c` |
| Multi-second stalls on a large box | percentage-based dirty limits; use `vm.dirty_bytes` |
| Unexplained latency spikes in a database | transparent huge pages |

## Exam traps

1. **Reading `free` instead of `available`.**
2. **Summing RSS** across processes and double-counting shared pages.
3. **Dropping caches** as a fix.
4. **Thinking `swappiness=0` disables swap.**
5. **Assuming the OOM-killed process is the one that leaked.**
6. **No `MemoryMax`**, so one service can take down the machine.
7. **Leaving transparent huge pages on** for a database.
