# Network performance

## Measuring

```bash
sar -n DEV 1 5                         # throughput per interface
#   IFACE  rxpck/s txpck/s  rxkB/s  txkB/s  %ifutil
#   eth0   45821.0 12044.0 62840.1  8921.3    51.5

sar -n EDEV 1 5                        # ERRORS per interface
sar -n TCP,ETCP 1 5                    # connections and retransmits
sar -n SOCK 1 5

ip -s link show eth0
#   RX: bytes packets errors dropped overrun mcast
#   TX: bytes packets errors dropped carrier collsns

nstat -az | grep -iE 'retrans|drop|overflow|listen'
ss -s                                  # socket summary
ss -ti                                 # per-connection TCP internals
```

| Metric | Means | Alarming when |
| --- | --- | --- |
| `%ifutil` | link utilisation | above \~70% sustained |
| `rxdrop/s`, `txdrop/s` | **packets dropped by the host** | anything non-zero |
| `rxerr/s`, `txerr/s` | hardware errors | anything non-zero |
| `TcpRetransSegs` | **TCP retransmissions** | above \~0.1% of segments |
| `ListenOverflows` | **the accept queue overflowed** | **anything non-zero** |
| `ListenDrops` | connections dropped before accept | anything non-zero |

**`ListenOverflows` above zero means the application is not accepting connections fast enough**, and clients are getting connection failures or long delays. The fix is a larger backlog plus a faster application, not kernel tuning alone.

```bash
nstat -az TcpExtListenOverflows TcpExtListenDrops TcpRetransSegs
watch -n1 'nstat -az | grep -iE "listen|retrans"'
```

## Separating latency from bandwidth

```bash
# Latency
ping -c 100 -i 0.2 target | tail -2
mtr -n --report --report-cycles 100 target

# Bandwidth - needs iperf3 on both ends
sudo dnf install -y iperf3

# On the server
iperf3 -s

# On the client
iperf3 -c server                       # TCP, 10 seconds
iperf3 -c server -t 60 -P 4            # 4 parallel streams
iperf3 -c server -R                    # reverse: test download
iperf3 -c server -u -b 1G              # UDP at 1 Gb/s - shows loss and jitter
iperf3 -c server --bidir
```

**A single TCP stream cannot fill a high-latency link.** Throughput is bounded by `window / RTT`; at 100 ms RTT with a 64 KB window, that is about 5 Mb/s regardless of the link speed. `-P 4` tells you whether the limit is the link or the window.

```bash
# The bandwidth-delay product: the window you need
# bytes = bandwidth(bits/s) / 8 * RTT(s)
# 1 Gb/s at 50 ms  ->  1e9/8 * 0.05  =  6.25 MB
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem
ss -ti dst target | grep -oE 'cwnd:[0-9]+|rtt:[0-9.]+'
```

## Per-connection TCP state

```bash
ss -ti
#   ESTAB 0 0 10.0.0.5:22 10.0.0.9:51234
#     cubic wscale:7,7 rto:204 rtt:3.45/1.2 mss:1448 cwnd:10
#     bytes_sent:184021 bytes_acked:184021 retrans:0/3 rcv_space:14480

ss -tm                                 # socket memory
ss -tn state established '( dport = :443 )' | wc -l
ss -tn state time-wait | wc -l
ss -lnt '( sport = :443 )'
#   State  Recv-Q  Send-Q  Local Address:Port
#   LISTEN 128     511     0.0.0.0:443
#          ^^^ pending connections; if it equals Send-Q the backlog is FULL
```

| `ss -ti` field | Means |
| --- | --- |
| `rtt:a/b` | round-trip time and its variance |
| `cwnd` | congestion window in segments |
| **`retrans:x/y`** | **current/total retransmissions — the loss indicator** |
| `rto` | retransmission timeout |
| `bbr`/`cubic` | the congestion control algorithm |

**On a listening socket, `Recv-Q` is the number of connections waiting to be accepted and `Send-Q` is the backlog size.** When they are equal, new connections are being dropped.

## Interface-level tuning

```bash
sudo ethtool eth0 | grep -E 'Speed|Duplex|Link'
sudo ethtool -S eth0 | grep -iE 'drop|err|miss|discard|no_buf'
sudo ethtool -g eth0                   # ring buffer sizes
#   Pre-set maximums:  RX: 4096  TX: 4096
#   Current:           RX: 256   TX: 256      <- small; raise it
sudo ethtool -G eth0 rx 4096 tx 4096

sudo ethtool -k eth0                   # offload features
sudo ethtool -K eth0 gro on gso on tso on
sudo ethtool -c eth0                   # interrupt coalescing
sudo ethtool -l eth0                   # queue counts
sudo ethtool -L eth0 combined 8        # match queues to cores
```

**`rx_no_buffer_count` or `rx_dropped` climbing means the ring buffer is too small** for the traffic rate. Raising it with `ethtool -G` is usually the first and best network fix on a busy host.

```bash
# Spread interrupts across cores
cat /proc/interrupts | grep eth0
sudo systemctl enable --now irqbalance
# Or pin manually:
echo 2 | sudo tee /proc/irq/<N>/smp_affinity_list

# Receive Packet Steering, when the NIC has one queue
echo ff | sudo tee /sys/class/net/eth0/queues/rx-0/rps_cpus
```

## Kernel network tuning

```bash
sudo tee /etc/sysctl.d/99-network-perf.conf >/dev/null <<'EOF'
# Socket buffers
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
net.ipv4.tcp_rmem = 4096 87380 134217728
net.ipv4.tcp_wmem = 4096 65536 134217728

# Backlogs
net.core.netdev_max_backlog = 16384
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192

# Connection handling
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 10240 65535
net.ipv4.tcp_max_tw_buckets = 262144

# Congestion control
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq

# Keepalive
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5

# Conntrack, on a NAT box or busy firewall
net.netfilter.nf_conntrack_max = 1048576
EOF

sudo sysctl --system
sysctl net.ipv4.tcp_congestion_control
sysctl -a 2>/dev/null | grep -E 'somaxconn|netdev_max_backlog'
```

| Parameter | Fixes |
| --- | --- |
| **`net.core.somaxconn`** | **`ListenOverflows` — the accept queue is too small** |
| `net.core.netdev_max_backlog` | packets dropped between the NIC and the stack |
| `tcp_rmem`/`tcp_wmem` | poor throughput on high-latency links |
| **`tcp_congestion_control = bbr`** | **throughput on lossy or long paths** |
| `ip_local_port_range` | "cannot assign requested address" on an outbound-heavy host |
| `tcp_tw_reuse` | TIME\_WAIT exhaustion |
| `nf_conntrack_max` | `nf_conntrack: table full, dropping packet` |

**`somaxconn` is only half the fix.** The application must also ask for a larger backlog in its own configuration — nginx's `listen ... backlog=`, for instance. Raising the kernel limit alone changes nothing.

**BBR usually helps on the internet and rarely hurts.** It is the default on much of Google's infrastructure and is a one-line change with `fq` as the queueing discipline.

```bash
sysctl net.ipv4.tcp_available_congestion_control
sudo modprobe tcp_bbr
```

## Capturing traffic

```bash
sudo tcpdump -ni eth0 -c 1000 -w /tmp/cap.pcap 'not port 22'
sudo tcpdump -r /tmp/cap.pcap -nn | head
sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'
sudo tcpdump -ni any 'icmp[icmptype] = icmp-unreach'

# Analyse retransmissions
tshark -r /tmp/cap.pcap -Y 'tcp.analysis.retransmission' | wc -l
tshark -r /tmp/cap.pcap -q -z conv,tcp | head -20
tshark -r /tmp/cap.pcap -q -z io,stat,1
```

See the Networking chapter for the full `tcpdump` treatment.

## A complete worked diagnosis

"A web server handles 2,000 requests/second fine and falls over at 3,000."

```bash
# 1. Is the link saturated?
sar -n DEV 1 5 | grep eth0
#   %ifutil 18.2        <- no, plenty of bandwidth

# 2. Are packets being dropped?
sar -n EDEV 1 5 | grep eth0
#   rxdrop/s 0.00  txdrop/s 0.00       <- not at the interface
sudo ethtool -S eth0 | grep -iE 'drop|no_buf'
#   rx_no_buffer_count: 0

# 3. Is TCP unhappy?
nstat -az | grep -iE 'listen|retrans'
#   TcpExtListenOverflows        18422      <- THERE IT IS
#   TcpExtListenDrops            18422
#   TcpRetransSegs                  112

# 4. Confirm at the socket
ss -lnt '( sport = :443 )'
#   State   Recv-Q  Send-Q  Local Address:Port
#   LISTEN     511     511  0.0.0.0:443
#              ^^^ equal to the backlog: the queue is FULL

# 5. What is the backlog, and who set it?
sysctl net.core.somaxconn
#   net.core.somaxconn = 4096
grep -r backlog /etc/nginx/
#   listen 443 ssl;             <- nginx never asked for more than the default 511

# 6. Raise BOTH
sudo tee /etc/sysctl.d/99-net.conf >/dev/null <<'EOF'
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.core.netdev_max_backlog = 16384
EOF
sudo sysctl --system

sudo sed -i 's/listen 443 ssl;/listen 443 ssl backlog=8192;/' \
  /etc/nginx/conf.d/site.conf
sudo nginx -t && sudo systemctl reload nginx

# 7. Verify the socket actually took it
ss -lnt '( sport = :443 )'
#   LISTEN  0  8192  0.0.0.0:443        <- Send-Q is now 8192

# 8. Is the application actually keeping up, or just queueing more?
nstat -az TcpExtListenOverflows        # should stop climbing
for i in $(seq 20); do
  curl -sS -o /dev/null -w '%{time_connect} %{time_starttransfer}\n' https://localhost/
done
#   if time_starttransfer is still high, the APPLICATION is the limit

# 9. Load test to confirm the new ceiling
ab -n 100000 -c 500 https://localhost/ 2>&1 | grep -E 'Requests per second|Failed'
```

Step 8 matters: a bigger queue stops the connection failures but does not make the application faster. If latency is still high, the next step is worker count, not kernel tuning.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `ListenOverflows` climbing | backlog too small, or the application is too slow to accept |
| `rx_dropped` climbing | NIC ring buffer too small — `ethtool -G` |
| High retransmits | packet loss on the path — `mtr` |
| Poor throughput, low latency | window too small, or single-stream limits |
| `Cannot assign requested address` | ephemeral ports exhausted |
| `nf_conntrack: table full` | raise `nf_conntrack_max` |
| Throughput fine, latency terrible | bufferbloat — use `fq_codel` |
| 100 Mb/s on a gigabit port | **a bad cable or failed negotiation** — `ethtool` |
| High `si` CPU | interrupt load — `irqbalance`, RSS, coalescing |

```bash
# Bufferbloat
tc qdisc show dev eth0
sudo tc qdisc replace dev eth0 root fq_codel
```

## Exam traps

1. **Raising `somaxconn` without changing the application's backlog.**
2. **Benchmarking with one TCP stream** on a high-latency link.
3. **Ignoring `nstat` counters**, which name the problem directly.
4. **Tuning the kernel when the application is the bottleneck.**
5. **Missing a 100 Mb/s negotiation**, visible only in `ethtool`.
6. **Forgetting `nf_conntrack_max`** on a NAT gateway.
7. **Testing with `ping`** when the issue is throughput, or `iperf3` when it is latency.
