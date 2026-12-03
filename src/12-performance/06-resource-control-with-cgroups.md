# Resource control with cgroups

## The model

**cgroups v2** is a single unified hierarchy that systemd manages for you. Every process belongs to exactly one cgroup, and limits apply to the whole group.

```bash
mount | grep cgroup
#   cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime)
stat -fc %T /sys/fs/cgroup
#   cgroup2fs                      (v1 would say 'tmpfs')

cat /sys/fs/cgroup/cgroup.controllers
#   cpuset cpu io memory hugetlb pids rdma misc

systemd-cgls                           # the tree
systemd-cgls -u myapp.service
systemd-cgtop                          # LIVE resource use per cgroup
systemd-cgtop -d 2 --order=memory
```

**`systemd-cgtop` is `top` for services.** It answers "which service is using the CPU" directly, without working backwards from PIDs.

```
# The systemd slice hierarchy
-.slice                        the root
  system.slice                 system services
    nginx.service
    postgresql.service
  user.slice                   logged-in users
    user-1000.slice
      session-3.scope
  machine.slice                VMs and containers
```

```bash
systemctl status user-1000.slice
systemd-cgls /user.slice
cat /proc/self/cgroup
#   0::/user.slice/user-1000.slice/session-3.scope
```

## Setting limits on a service

```bash
# At runtime, persistently - the easiest way
sudo systemctl set-property nginx.service CPUQuota=200%
sudo systemctl set-property nginx.service MemoryMax=2G
sudo systemctl set-property nginx.service MemoryHigh=1500M
sudo systemctl set-property nginx.service TasksMax=500
sudo systemctl set-property nginx.service IOWeight=50

# Temporarily, until reboot
sudo systemctl set-property --runtime nginx.service CPUQuota=50%

# See what was written
systemctl cat nginx.service
ls /etc/systemd/system/nginx.service.d/
systemctl show nginx.service -p CPUQuotaPerSecUSec -p MemoryMax -p TasksMax
```

**`systemctl set-property` writes a drop-in file under `/etc/systemd/system/<unit>.d/`** and applies the change immediately. It is the right way to add limits to a packaged unit without editing it.

```ini
# Or write the drop-in yourself:
# /etc/systemd/system/myapp.service.d/limits.conf
[Service]
# CPU
CPUWeight=100                  # relative share, 1-10000; default 100
CPUQuota=200%                  # HARD cap: 2 full cores
AllowedCPUs=0-3                # pin to these cores

# Memory
MemoryMin=512M                 # protected from reclaim
MemoryLow=1G                   # reclaim only under pressure
MemoryHigh=3G                  # THROTTLE above this
MemoryMax=4G                   # HARD limit: OOM-kill above this
MemorySwapMax=0                # no swap for this service

# I/O
IOWeight=100                   # relative share, 1-10000
IOReadBandwidthMax=/dev/sda 50M
IOWriteBandwidthMax=/dev/sda 50M
IOReadIOPSMax=/dev/sda 1000

# Processes
TasksMax=4096                  # fork-bomb protection
LimitNOFILE=65536              # open files
LimitNPROC=4096

# Behaviour under pressure
OOMPolicy=restart
OOMScoreAdjust=-500
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart myapp
```

| Pair | Difference |
| --- | --- |
| **`MemoryHigh`** | **soft — the kernel throttles and reclaims hard, but does not kill** |
| **`MemoryMax`** | **hard — exceed it and the service is OOM-killed** |
| `CPUWeight` | relative share, only matters under contention |
| `CPUQuota` | absolute cap, applies even when the machine is idle |
| `IOWeight` | relative share |
| `IOWriteBandwidthMax` | absolute cap |

**Set `MemoryHigh` below `MemoryMax`.** The service then slows down under pressure and has a chance to shed load or garbage-collect before anything is killed.

**`CPUQuota=200%` means two cores**, not 200% of one. A quota larger than `nproc * 100%` is meaningless.

## Transient units

```bash
# Run something under a limit, right now
systemd-run --scope -p CPUQuota=50% -p MemoryMax=1G ./heavy-job.sh
systemd-run --unit=batch -p CPUQuota=100% -p Nice=19 ./batch.sh
systemd-run --user --scope -p MemoryMax=2G firefox

# Move a RUNNING process into a limited scope
sudo systemd-run --scope --unit=contain -p CPUQuota=25% \
  --pid=1234 2>/dev/null || {
    # or just use the direct cgroup interface:
    sudo mkdir -p /sys/fs/cgroup/limited
    echo "50000 100000" | sudo tee /sys/fs/cgroup/limited/cpu.max   # 50%
    echo 1234 | sudo tee /sys/fs/cgroup/limited/cgroup.procs
  }

systemd-run --on-active=30s --unit=once /usr/local/bin/task.sh
systemd-run --on-calendar='*:0/15' --unit=periodic /usr/local/bin/poll.sh
```

**`systemd-run --scope` is the quickest way to bound an ad-hoc job.** Running a large `rsync` or `tar` under `-p IOWeight=10` keeps it from flattening the machine, with nothing to clean up afterwards.

## Working with cgroups directly

```bash
sudo mkdir /sys/fs/cgroup/mygroup

# Enable controllers for children
echo "+cpu +memory +io +pids" | sudo tee /sys/fs/cgroup/cgroup.subtree_control

# Set limits
echo "200000 100000" | sudo tee /sys/fs/cgroup/mygroup/cpu.max   # 2 cores
echo "1G"            | sudo tee /sys/fs/cgroup/mygroup/memory.max
echo "800M"          | sudo tee /sys/fs/cgroup/mygroup/memory.high
echo "100"           | sudo tee /sys/fs/cgroup/mygroup/pids.max

# Add a process
echo 1234 | sudo tee /sys/fs/cgroup/mygroup/cgroup.procs

# Read the accounting
cat /sys/fs/cgroup/mygroup/cpu.stat
cat /sys/fs/cgroup/mygroup/memory.current
cat /sys/fs/cgroup/mygroup/memory.events
#   low 0
#   high 1204           <- throttled 1204 times
#   max 0
#   oom 0
#   oom_kill 0
cat /sys/fs/cgroup/mygroup/io.stat
cat /sys/fs/cgroup/mygroup/memory.pressure

sudo rmdir /sys/fs/cgroup/mygroup      # must be empty first
```

**`memory.events` is the diagnostic.** A climbing `high` count means the service is being throttled by `MemoryHigh` and is slower than it should be; `oom_kill` above zero means `MemoryMax` is too low.

## Per-user and per-slice limits

```bash
# Cap everything one user can do
sudo systemctl set-property user-1000.slice CPUQuota=400% MemoryMax=8G TasksMax=2000

# Cap all system services as a group
sudo systemctl set-property system.slice CPUQuota=800%

# A custom slice, shared by several services
sudo tee /etc/systemd/system/batch.slice >/dev/null <<'EOF'
[Unit]
Description=Batch jobs

[Slice]
CPUWeight=20
CPUQuota=200%
MemoryMax=4G
IOWeight=10
EOF

# Put services into it
sudo systemctl set-property backup.service Slice=batch.slice
sudo systemctl set-property reindex.service Slice=batch.slice
sudo systemctl daemon-reload
systemd-cgls /batch.slice
```

**A slice is how you give a whole class of work a budget.** Every batch job together gets two cores and 4 GB, no matter how many of them run.

## Accounting

```bash
# Accounting must be ON to see per-unit usage
sudo systemctl set-property myapp.service CPUAccounting=yes \
  MemoryAccounting=yes IOAccounting=yes TasksAccounting=yes

# Or globally
sudo tee /etc/systemd/system.conf.d/accounting.conf >/dev/null <<'EOF'
[Manager]
DefaultCPUAccounting=yes
DefaultMemoryAccounting=yes
DefaultIOAccounting=yes
DefaultTasksAccounting=yes
EOF
sudo systemctl daemon-reexec

systemctl show myapp.service -p CPUUsageNSec -p MemoryCurrent -p TasksCurrent
systemd-cgtop
```

**Setting a limit enables accounting for that controller automatically**, but querying usage without any limit set requires turning accounting on explicitly.

## A complete worked task

"A nightly reindex job starves the database. Bound it so it can never do that again, without stopping it from running."

```bash
# 1. Observe the problem
systemd-cgtop -b -n3 | head -10
#   Control Group          Tasks  %CPU  Memory  Input/s  Output/s
#   /system.slice/reindex.service  8   780.1   12.4G    2.1M     680.4M
#   /system.slice/postgresql.service 24  12.0    3.1G   400.0K     2.1M

# 2. A slice for background work
sudo tee /etc/systemd/system/batch.slice >/dev/null <<'EOF'
[Unit]
Description=Low-priority batch work
Before=slices.target

[Slice]
CPUWeight=20
CPUQuota=150%
MemoryHigh=3G
MemoryMax=4G
IOWeight=10
TasksMax=512
EOF

sudo systemctl daemon-reload

# 3. Put the job in it, and give it a low priority besides
sudo mkdir -p /etc/systemd/system/reindex.service.d
sudo tee /etc/systemd/system/reindex.service.d/limits.conf >/dev/null <<'EOF'
[Service]
Slice=batch.slice
Nice=19
IOSchedulingClass=idle
OOMScoreAdjust=500
EOF

# 4. Protect the database
sudo mkdir -p /etc/systemd/system/postgresql.service.d
sudo tee /etc/systemd/system/postgresql.service.d/protect.conf >/dev/null <<'EOF'
[Service]
CPUWeight=1000
IOWeight=1000
MemoryMin=4G
OOMScoreAdjust=-800
EOF

sudo systemctl daemon-reload
sudo systemctl restart reindex postgresql

# 5. Verify the limits are actually applied
systemctl show reindex.service -p Slice -p Nice -p OOMScoreAdjust
#   Slice=batch.slice
#   Nice=19
#   OOMScoreAdjust=500
systemctl show batch.slice -p CPUQuotaPerSecUSec -p MemoryMax -p IOWeight
cat /sys/fs/cgroup/batch.slice/cpu.max
#   150000 100000

# 6. Watch it under load
systemd-cgtop -d 2
#   /batch.slice/reindex.service  8  148.2  2.9G  ...   <- capped at 150%
#   /system.slice/postgresql...  24   62.1  3.4G  ...   <- responsive again

# 7. Confirm it is being throttled rather than killed
cat /sys/fs/cgroup/batch.slice/memory.events
#   high 842          <- throttled, which is what we wanted
#   oom_kill 0        <- never killed
cat /sys/fs/cgroup/batch.slice/cpu.stat | grep throttled
```

Step 7 is the check that distinguishes a good limit from a bad one: `high` climbing with `oom_kill` at zero means the job is being slowed, not destroyed.

## Troubleshooting

```bash
systemd-cgls
systemd-cgtop
systemctl show <unit> | grep -iE 'cpu|memory|io|tasks'
cat /sys/fs/cgroup/system.slice/<unit>/memory.events
cat /sys/fs/cgroup/system.slice/<unit>/cpu.stat
cat /proc/<pid>/cgroup
stat -fc %T /sys/fs/cgroup
```

| Symptom | Cause |
| --- | --- |
| Limits appear to do nothing | cgroups v1; check `stat -fc %T /sys/fs/cgroup` |
| Service killed after adding a limit | `MemoryMax` too low — check `memory.events` |
| Service suddenly slow | `MemoryHigh` throttling, or `CPUQuota` |
| `systemd-cgtop` shows no data | accounting is off |
| `fork: resource temporarily unavailable` | `TasksMax` reached |
| Limit lost after a package update | you edited the unit instead of a drop-in |
| `CPUQuota` ignored | asked for more than `nproc * 100%` |

```bash
# Force cgroups v2 on an older system
sudo grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=1"
sudo reboot
```

## Exam traps

1. **Editing a packaged unit** instead of using `set-property` or a drop-in.
2. **`MemoryMax` with no `MemoryHigh`**, so the service is killed rather than slowed.
3. **`CPUQuota=200%` on a single-core box.**
4. **Expecting accounting without enabling it.**
5. **Forgetting `daemon-reload`** after writing a drop-in.
6. **Setting limits on the service and not the slice**, when the whole class needs bounding.
7. **Assuming `ulimit`/`limits.conf` applies to a systemd service.** It does not.
