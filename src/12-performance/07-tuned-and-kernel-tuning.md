# tuned and kernel tuning

## tuned

`tuned` applies a coherent set of kernel, scheduler, disk and power settings from a named profile. It is the right first step on RHEL because it gets a dozen knobs right at once, and because it can switch dynamically.

```bash
sudo dnf install -y tuned                  # RHEL
sudo apt install -y tuned                  # Debian/Ubuntu
sudo systemctl enable --now tuned

tuned-adm active
#   Current active profile: virtual-guest
tuned-adm list
tuned-adm recommend
#   virtual-guest
tuned-adm profile_info throughput-performance

sudo tuned-adm profile throughput-performance
sudo tuned-adm off
sudo tuned-adm verify                      # has anything drifted?
```

| Profile | For |
| --- | --- |
| `balanced` | the general default |
| **`throughput-performance`** | **servers: maximum throughput, no power saving** |
| `latency-performance` | low, predictable latency; disables deep C-states |
| **`network-latency`** | **latency-performance plus network tuning** |
| `network-throughput` | bulk network transfer |
| `virtual-guest` | **the default inside a VM** |
| `virtual-host` | a KVM hypervisor |
| `powersave` | laptops |
| `desktop` | interactive responsiveness |
| `accelerator-performance` | GPU workloads |

**`throughput-performance` on a bare-metal server is usually a free win.** It sets the CPU governor to `performance`, raises `vm.dirty_ratio` sensibly, disables THP defragmentation stalls and adjusts the scheduler, all with one command.

```bash
# What did the profile actually change?
cat /usr/lib/tuned/throughput-performance/tuned.conf
sudo tuned-adm verify -i

# A custom profile that inherits from another
sudo mkdir -p /etc/tuned/myapp
sudo tee /etc/tuned/myapp/tuned.conf >/dev/null <<'EOF'
[main]
include=throughput-performance
summary=Tuning for myapp

[sysctl]
vm.swappiness=1
vm.dirty_background_bytes=268435456
vm.dirty_bytes=536870912
net.core.somaxconn=8192

[vm]
transparent_hugepages=never

[disk]
readahead=>4096
elevator=mq-deadline

[cpu]
governor=performance
energy_perf_bias=performance
min_perf_pct=100
EOF

sudo tuned-adm profile myapp
sudo tuned-adm active
sudo tuned-adm verify
```

**`include=` is how you customise without losing the vendor's work.** Writing a profile from scratch means re-deriving everything Red Hat already tested.

## sysctl

```bash
sysctl -a                                  # everything (thousands)
sysctl vm.swappiness
sysctl -a --pattern 'vm\.dirty'
sysctl -w vm.swappiness=10                 # until reboot
sysctl --system                            # reload every config file
sysctl -p /etc/sysctl.d/99-tuning.conf     # one file
```

```bash
# Persistent settings go in a FILE, never in /etc/sysctl.conf
sudo tee /etc/sysctl.d/99-tuning.conf >/dev/null <<'EOF'
# Memory
vm.swappiness = 10
vm.dirty_background_bytes = 268435456
vm.dirty_bytes = 536870912
vm.vfs_cache_pressure = 50
vm.min_free_kbytes = 262144

# Filesystem
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288
fs.aio-max-nr = 1048576

# Kernel
kernel.pid_max = 4194304
kernel.threads-max = 4194304
EOF

sudo sysctl --system
sysctl vm.swappiness fs.file-max
```

| Parameter | Fixes |
| --- | --- |
| `vm.swappiness` | over-eager swapping |
| `vm.vfs_cache_pressure` | lower keeps dentry/inode cache longer — good for file servers |
| `vm.min_free_kbytes` | allocation failures under burst load |
| `fs.file-max` | system-wide "too many open files" |
| **`fs.inotify.max_user_watches`** | **the one that breaks IDEs, `tail -f` farms and file watchers** |
| `kernel.pid_max` | running out of PIDs on a container host |

**Files in `/etc/sysctl.d/` are read in lexical order**, and `99-` wins. Do not edit `/etc/sysctl.conf`; on some distributions it is no longer read at all.

```bash
# Which file set a value?
grep -rn swappiness /etc/sysctl.conf /etc/sysctl.d/ /usr/lib/sysctl.d/ 2>/dev/null
systemd-analyze cat-config sysctl.d | grep -B2 swappiness
```

## Kernel command-line parameters

Some things cannot be changed at runtime.

```bash
cat /proc/cmdline

# RHEL
sudo grubby --info=ALL | head
sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"
sudo grubby --update-kernel=ALL --remove-args="quiet rhgb"
sudo grubby --default-kernel

# Debian/Ubuntu
sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="/GRUB_CMDLINE_LINUX_DEFAULT="transparent_hugepage=never /' \
  /etc/default/grub
sudo update-grub

sudo reboot
cat /proc/cmdline                          # verify it took
```

| Parameter | Does |
| --- | --- |
| `transparent_hugepage=never` | disable THP for databases |
| `elevator=none` | legacy; prefer a udev rule |
| `isolcpus=4-7` | reserve cores from the scheduler |
| `nohz_full=4-7` | no timer ticks on those cores |
| `intel_idle.max_cstate=1` | lower latency, higher power |
| `mitigations=off` | **faster, and gives up CPU vulnerability mitigations** |
| `systemd.unified_cgroup_hierarchy=1` | force cgroups v2 |
| `console=ttyS0,115200n8` | serial console — add this to every VM |

**`mitigations=off` can recover 10–30% on syscall-heavy workloads** and removes protection against Spectre, Meltdown and relatives. It is defensible on an isolated single-tenant box and indefensible on a shared one.

## A sensible general-purpose baseline

```bash
#!/usr/bin/env bash
# baseline-tune.sh - sane defaults for a general Linux server
set -euo pipefail
(( EUID == 0 )) || { echo "run as root" >&2; exit 1; }

# 1. tuned does most of the work
dnf install -y tuned 2>/dev/null || apt install -y tuned
systemctl enable --now tuned
if systemd-detect-virt -q; then
    tuned-adm profile virtual-guest
else
    tuned-adm profile throughput-performance
fi

# 2. The handful tuned does not cover
tee /etc/sysctl.d/99-baseline.conf >/dev/null <<'EOF'
vm.swappiness = 10
vm.vfs_cache_pressure = 50
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288
net.core.somaxconn = 4096
net.core.netdev_max_backlog = 16384
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq
EOF
sysctl --system >/dev/null

# 3. Limits for services
mkdir -p /etc/systemd/system.conf.d
tee /etc/systemd/system.conf.d/limits.conf >/dev/null <<'EOF'
[Manager]
DefaultLimitNOFILE=65536
DefaultLimitNPROC=65536
DefaultCPUAccounting=yes
DefaultMemoryAccounting=yes
DefaultIOAccounting=yes
EOF
systemctl daemon-reexec

# 4. Weekly TRIM on SSDs
systemctl enable --now fstrim.timer

# 5. Historical data, so the next problem is diagnosable
dnf install -y sysstat atop 2>/dev/null || apt install -y sysstat atop
systemctl enable --now sysstat atop 2>/dev/null || true

# 6. Report
echo "profile:    $(tuned-adm active | cut -d: -f2)"
echo "swappiness: $(sysctl -n vm.swappiness)"
echo "congestion: $(sysctl -n net.ipv4.tcp_congestion_control)"
echo "governor:   $(cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor 2>/dev/null || echo n/a)"
```

## A complete worked task

"A PostgreSQL server has unpredictable latency spikes. Tune the host for it."

```bash
# 1. Measure first - what is actually stalling?
cat /proc/pressure/io /proc/pressure/memory
sar -d -p 1 10 | grep -E 'await|dev'
grep -E 'AnonHugePages|Dirty' /proc/meminfo

# 2. Transparent huge pages - the classic cause of database latency spikes
cat /sys/kernel/mm/transparent_hugepage/enabled
#   [always] madvise never          <- the problem

# 3. Dirty page limits - 20% of 128GB is 25GB of deferred writes
sysctl vm.dirty_ratio vm.dirty_background_ratio
#   vm.dirty_ratio = 20

# 4. A tuned profile that fixes both, inheriting the vendor's work
sudo mkdir -p /etc/tuned/postgres
sudo tee /etc/tuned/postgres/tuned.conf >/dev/null <<'EOF'
[main]
include=throughput-performance
summary=PostgreSQL host

[vm]
transparent_hugepages=never

[sysctl]
vm.swappiness=1
vm.dirty_background_bytes=67108864
vm.dirty_bytes=268435456
vm.overcommit_memory=2
vm.overcommit_ratio=80
vm.nr_hugepages=8192
kernel.shmmax=68719476736
kernel.shmall=16777216
fs.aio-max-nr=1048576

[cpu]
governor=performance
energy_perf_bias=performance

[disk]
readahead=>256
EOF

sudo tuned-adm profile postgres
sudo tuned-adm verify

# 5. Belt and braces for THP - tuned's [vm] section plus the kernel line
sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"

# 6. Bound the database's own resources
sudo systemctl set-property postgresql.service \
  MemoryMin=8G OOMScoreAdjust=-800 IOWeight=1000 CPUWeight=1000

# 7. Reboot and verify every change
sudo reboot

cat /sys/kernel/mm/transparent_hugepage/enabled
#   always madvise [never]
sysctl vm.swappiness vm.dirty_bytes
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
#   performance
tuned-adm active
tuned-adm verify
systemctl show postgresql -p MemoryMin -p OOMScoreAdjust

# 8. Measure AGAIN, and compare
cat /proc/pressure/io
sar -d -p 1 10 | grep -E 'await'
# plus the application's own latency percentiles
```

Step 8 is the whole point. A tuning change without a before-and-after measurement is a guess, however confident it sounds.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `tuned-adm verify` fails | something else changed a value tuned manages |
| sysctl setting reverts | tuned or another file overrides it |
| Kernel parameter has no effect | needs a reboot; check `/proc/cmdline` |
| Setting lost after an update | written to `/etc/sysctl.conf` instead of `/etc/sysctl.d/` |
| `too many open files` | `fs.file-max`, `LimitNOFILE`, or `ulimit -n` |
| `inotify watch limit reached` | `fs.inotify.max_user_watches` |
| Governor stuck at `powersave` | tuned profile, or firmware power settings |

**When tuned and your own `sysctl.d` file disagree, tuned usually wins**, because it reapplies on profile activation. Put the value in the tuned profile's `[sysctl]` section instead of fighting it.

## Exam traps

1. **Editing `/etc/sysctl.conf`** instead of adding a file in `/etc/sysctl.d/`.
2. **Forgetting `sysctl --system`.**
3. **Expecting a kernel command-line change without rebooting.**
4. **Writing a tuned profile from scratch** instead of `include=`.
5. **Not running `tuned-adm verify`** to confirm nothing drifted.
6. **Leaving THP on** for a database.
7. **`mitigations=off`** on a shared or internet-facing host.
8. **Tuning without measuring before and after.**
