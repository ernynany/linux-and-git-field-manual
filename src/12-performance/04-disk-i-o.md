# Disk I/O

## Measuring

```bash
iostat -xz 1 5
#   Device  r/s   w/s  rkB/s  wkB/s  r_await w_await aqu-sz  %util
#   nvme0n1 12.0  450  480.0 28000.0   0.21    1.84    0.85   42.1
#   sda      2.0  180    8.0  2400.0  18.40  210.33   38.20   99.8

iostat -xz -p sda 1 3                  # including partitions
iostat -dmx 1                          # in MB
sar -d -p 1 5                          # with friendly device names
sar -b 1 5                             # overall transfer rates
```

| Column | Means | Alarming when |
| --- | --- | --- |
| `r/s`, `w/s` | **IOPS** | near the device's rated limit |
| `rkB/s`, `wkB/s` | throughput | near the link's bandwidth |
| **`r_await`, `w_await`** | **average time per request, including queueing** | **above \~10 ms on SSD, \~20 ms on spinning disk** |
| **`aqu-sz`** | **average queue depth — saturation** | **persistently above \~2–4** |
| `%util` | percentage of time the device had a request outstanding | **meaningless alone on NVMe** |
| `rareq-sz` | average request size | tiny = random I/O |

**`%util` is misleading on anything that handles parallel requests.** An NVMe drive with 32 queues shows 100% `%util` while barely working. `await` and `aqu-sz` are the numbers that matter.

In the output above, `nvme0n1` at 42% with 1.8 ms `w_await` is healthy; `sda` at 99.8% with **210 ms** `w_await` and a queue depth of 38 is the bottleneck.

## Which process

```bash
sudo iotop -o                          # only processes doing I/O
sudo iotop -oPa                        # accumulated, per process
pidstat -d 1 5
#   PID   kB_rd/s  kB_wr/s  iodelay  Command
#   4411     0.00  28400.0     1420  postgres

sudo /usr/share/bcc/tools/biosnoop     # every block I/O, with latency
sudo /usr/share/bcc/tools/biolatency 10 1    # a latency histogram
sudo /usr/share/bcc/tools/ext4slower 10      # slow ext4 operations
sudo /usr/share/bcc/tools/xfsslower 10
sudo /usr/share/bcc/tools/filetop

# Processes blocked on I/O right now
ps -eo stat,pid,wchan:25,comm | awk '$1 ~ /^D/'
```

**`iodelay` in `pidstat -d` is time the process spent waiting**, which is the per-process equivalent of `%wa`. A high value identifies the victim; it does not always identify the cause.

**`biolatency` is the single best I/O diagnostic.** It prints a histogram, so you see whether you have uniformly slow I/O or a long tail of occasional 500 ms outliers — two completely different problems that look identical in an average.

## Device and filesystem information

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,ROTA,SCHED,RQ-SIZE,PHY-SEC
#   ROTA=1 means spinning, 0 means SSD
lsblk -t                               # topology and queue settings
cat /sys/block/sda/queue/rotational
cat /sys/block/sda/queue/scheduler
#   [none] mq-deadline kyber bfq
cat /sys/block/sda/queue/nr_requests
cat /sys/block/sda/queue/read_ahead_kb

sudo smartctl -a /dev/sda | head -30
sudo smartctl -H /dev/sda
sudo nvme smart-log /dev/nvme0
```

## I/O schedulers

```bash
cat /sys/block/sda/queue/scheduler
echo mq-deadline | sudo tee /sys/block/sda/queue/scheduler

# Persistently, with a udev rule
sudo tee /etc/udev/rules.d/60-scheduler.rules >/dev/null <<'EOF'
# NVMe: no scheduler
ACTION=="add|change", KERNEL=="nvme[0-9]n[0-9]", ATTR{queue/scheduler}="none"
# SSD
ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="0", \
  ATTR{queue/scheduler}="mq-deadline"
# Spinning disk
ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", \
  ATTR{queue/scheduler}="bfq"
EOF
sudo udevadm control --reload && sudo udevadm trigger
```

| Scheduler | Best for |
| --- | --- |
| **`none`** | **NVMe and fast SSDs — the device reorders better than the kernel can** |
| **`mq-deadline`** | **SATA SSDs; bounds worst-case latency** |
| `kyber` | fast devices, latency-targeted |
| `bfq` | spinning disks and desktops; good interactive fairness, costs throughput |

**Scheduling an NVMe drive wastes CPU and adds latency.** `none` is correct there, and it is usually already the default.

## Filesystem tuning

```bash
# Mount options that matter
findmnt -no OPTIONS /data
sudo mount -o remount,noatime /data
```

```
# /etc/fstab
UUID=...  /data  xfs   defaults,noatime,nodiratime         0 0
UUID=...  /var   ext4  defaults,noatime,data=writeback     0 2
```

| Option | Effect |
| --- | --- |
| **`noatime`** | **no access-time write on every read — a free win** |
| `relatime` | the default; updates atime at most daily |
| `nodiratime` | the same, for directories |
| `data=writeback` | ext4: faster, **weaker crash guarantees** |
| `barrier=0` | **do not**, unless you have a battery-backed controller |
| `discard` | inline TRIM — **prefer a weekly `fstrim.timer`** |
| `nobarrier` | XFS equivalent of the above; same warning |

```bash
systemctl enable --now fstrim.timer    # weekly TRIM, the right way
sudo fstrim -av
```

**`noatime` is nearly free and helps read-heavy workloads measurably.** `discard` as a mount option, by contrast, issues a TRIM on every delete and can stall; the weekly timer is better.

```bash
# XFS
xfs_info /data
sudo xfs_db -c frag -r /dev/vg/data    # fragmentation
sudo xfs_fsr /data                     # reorganise

# ext4
sudo tune2fs -l /dev/vg/data | head -30
sudo tune2fs -m 1 /dev/vg/data         # reduce the 5% root reserve
sudo e4defrag -c /data
```

## Read-ahead and queue depth

```bash
sudo blockdev --getra /dev/sda         # in 512-byte sectors
sudo blockdev --setra 256 /dev/sda     # 128 KB
cat /sys/block/sda/queue/read_ahead_kb
echo 128 | sudo tee /sys/block/sda/queue/read_ahead_kb

echo 256 | sudo tee /sys/block/sda/queue/nr_requests
```

**Large read-ahead helps sequential workloads and hurts random ones**, because it fetches pages nothing will use. Databases usually want it small; a media server wants it large.

## Benchmarking

```bash
sudo dnf install -y fio

# Random read IOPS - the number that matters for a database
fio --name=randread --rw=randread --bs=4k --size=2G --numjobs=4 \
    --runtime=60 --time_based --group_reporting --direct=1 \
    --ioengine=libaio --iodepth=32 --filename=/data/fio-test

# Sequential write throughput
fio --name=seqwrite --rw=write --bs=1M --size=4G --direct=1 \
    --ioengine=libaio --iodepth=16 --filename=/data/fio-test

# Mixed, like a real application
fio --name=mixed --rw=randrw --rwmixread=70 --bs=8k --size=2G \
    --numjobs=4 --runtime=120 --time_based --group_reporting \
    --direct=1 --ioengine=libaio --iodepth=16 --filename=/data/fio-test

rm -f /data/fio-test

# Quick and crude
sudo hdparm -tT /dev/sda
dd if=/dev/zero of=/data/test bs=1M count=2048 oflag=direct
dd if=/data/test of=/dev/null bs=1M iflag=direct
sync; rm -f /data/test
```

**`--direct=1` bypasses the page cache.** Without it you are benchmarking RAM, which is why naive `dd` tests report absurd numbers.

## Limiting a process's I/O

```bash
ionice -c 3 -p 1234                    # idle class: only when nothing else wants I/O
ionice -c 2 -n 7 -p 1234               # best-effort, lowest priority
ionice -c 2 -n 0 ./important.sh        # best-effort, highest
ionice -p 1234                         # query

# systemd, which is better because it persists
sudo systemctl set-property backup.service IOWeight=10
sudo systemctl set-property backup.service IOReadBandwidthMax="/dev/sda 10M"
sudo systemctl set-property backup.service IOWriteBandwidthMax="/dev/sda 10M"
systemd-cgtop -d 2
```

**`ionice` only works with the `bfq` or `cfq` scheduler.** With `none` or `mq-deadline` it silently does nothing, which is why the systemd cgroup properties are the reliable answer on modern systems.

## A complete worked diagnosis

"The application is slow at night. Load is high, CPU is idle."

```bash
# 1. Confirm it is I/O
vmstat 1 5
#    r  b  ...  wa st
#    0  9  ...  87  0        <- b=9, wa=87%: blocked on I/O

# 2. Which device?
iostat -xz 1 5
#   Device  r/s   w/s  r_await  w_await  aqu-sz  %util
#   sda     8.0  920    42.11   310.44   41.20   99.9    <- saturated
#   nvme0n1 2.0   14     0.09     0.21    0.01    1.2

# 3. Uniformly slow, or a bad tail?
sudo /usr/share/bcc/tools/biolatency 10 1
#        usecs        : count    distribution
#      256 -> 511     : 1204     |****                 |
#   262144 -> 524287  : 8821     |*********************|
#   -> a huge cluster at 250-500 ms: the device is overwhelmed, not occasionally slow

# 4. Which process?
sudo iotop -oPa -b -n3 | head -12
#   TID   PRIO USER  DISK READ  DISK WRITE  COMMAND
#   8812  be/4 root    0.00 B    14.22 G    /usr/bin/tar -czf /backup/...

# 5. Of course - the nightly backup
systemctl list-timers | grep -i backup
systemctl status backup.service

# 6. Mitigate NOW
sudo ionice -c 3 -p 8812
sudo renice -n 19 -p 8812
iostat -xz 1 3                          # await starts falling

# 7. Fix it durably in the unit
sudo systemctl set-property backup.service \
  IOWeight=10 \
  IOReadBandwidthMax="/dev/sda 50M" \
  IOWriteBandwidthMax="/dev/sda 50M" \
  CPUWeight=20 \
  Nice=19

systemctl show backup.service -p IOWeight -p Nice

# 8. And move it off the hot device next time
df -h /backup
#   consider writing backups to nvme0n1, or to the network

# 9. Verify tomorrow
sar -d -p -f /var/log/sa/sa$(date +%d) | grep -E 'sda|DEV' | head
```

Steps 6 and 7 again separate "restore service now" from "make it not happen again".

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| High `%util`, low `await` | the device is busy but keeping up — fine |
| High `await`, high `aqu-sz` | **genuine saturation** |
| High `await`, low queue depth | the device itself is slow — check SMART |
| Occasional huge latency | a failing disk, or SSD garbage collection |
| `D`-state processes | blocked in the kernel — find the device |
| Slow only on one filesystem | mount options, fragmentation, or it is full |
| `dd` reports absurd speed | no `oflag=direct`; you measured RAM |
| `ionice` has no effect | the scheduler is `none` or `mq-deadline` |
| I/O errors in `dmesg` | hardware — `smartctl`, then replace |

```bash
sudo smartctl -a /dev/sda | grep -E 'Reallocated|Pending|Uncorrect|Wear'
dmesg -T | grep -iE 'i/o error|ata.*failed|medium error'
sudo badblocks -sv -n /dev/sdb         # NON-destructive read-write test
```

## Exam traps

1. **Treating `%util` as the saturation metric.** Use `await` and `aqu-sz`.
2. **Benchmarking without `--direct=1`** and measuring the page cache.
3. **`ionice` with the wrong scheduler.**
4. **`discard` as a mount option** instead of `fstrim.timer`.
5. **`barrier=0`** without battery-backed write cache.
6. **Ignoring an average that hides a long tail** — use `biolatency`.
7. **Tuning the scheduler on NVMe**, where `none` is already correct.
