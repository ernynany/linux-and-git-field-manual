# Connectivity troubleshooting

## `ping`

```bash
ping -c4 192.168.1.1                 # 4 packets then stop  <- always use -c
ping -c4 -i0.2 192.168.1.1           # faster interval
ping -c4 -W1 192.168.1.1             # 1-second timeout per packet
ping -c4 -I enp0s8 192.168.1.1       # source from a specific interface
ping -c4 -s 1472 -M do 8.8.8.8       # MTU test: 1472 + 28 = 1500, do not fragment
ping -c100 -f 192.168.1.1            # flood (root only); finds loss fast
ping -6 2001:db8::1
ping -c4 -D 192.168.1.1              # timestamp each reply
```

Reading the output:

```
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=0.412 ms
--- 192.168.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3050ms
rtt min/avg/max/mdev = 0.398/0.421/0.455/0.021 ms
```

| Field | Tells you |
| --- | --- |
| `ttl=64` | hops remaining; 64 suggests Linux, 128 Windows, and a low value means many hops |
| `time=` | round-trip latency |
| `packet loss` | anything above 0% on a LAN is a problem |
| `mdev` | jitter — high values mean an unstable path |

| Error | Means |
| --- | --- |
| `Destination Host Unreachable` | a router on the path says it cannot get there |
| `Network is unreachable` | **your own machine** has no route |
| `Request timeout` | no reply — host down, or ICMP blocked |
| `Name or service not known` | DNS failure, not a network failure |

**A host that does not answer `ping` may be perfectly healthy.** Many firewalls and most cloud security groups drop ICMP by default. Confirm with a TCP test before declaring it down:

```bash
nc -zv host 22 || curl -sS -m3 -o /dev/null https://host/
```

## MTU and fragmentation

An MTU mismatch is the classic "ping works, SSH hangs after login, web pages load halfway" fault. Small packets get through; large ones are silently dropped.

```bash
# Binary-search the largest payload that survives
ping -c2 -M do -s 1472 8.8.8.8      # 1500-byte frames
ping -c2 -M do -s 1372 8.8.8.8      # 1400 - typical for VPN/tunnel paths
ping -c2 -M do -s 1272 8.8.8.8      # 1300
#   "Frag needed and DF set (mtu = 1400)"  <- the path MTU, revealed

ip link show enp0s3 | grep mtu
sudo ip link set enp0s3 mtu 1400              # temporary
sudo nmcli connection modify enp0s3 802-3-ethernet.mtu 1400   # persistent, RHEL
tracepath 8.8.8.8                             # shows MTU changes per hop
```

Add 28 bytes (20 IP + 8 ICMP) to the `-s` value to get the frame size.

## `traceroute` and `mtr`

```bash
traceroute 8.8.8.8
traceroute -n 8.8.8.8                # no DNS, much faster
traceroute -T -p 443 example.com     # TCP - gets through UDP-blocking firewalls
traceroute -I 8.8.8.8                # ICMP mode
traceroute -m 15 8.8.8.8             # cap at 15 hops
tracepath 8.8.8.8                    # no root needed, reports MTU

mtr 8.8.8.8                          # live, continuous
mtr -n --report --report-cycles 20 8.8.8.8     # scriptable report
mtr -T -P 443 example.com
```

**`* * *` at a middle hop is usually normal** — that router declines to send ICMP time-exceeded messages. It only matters if every hop from there on is also starred, which means the path truly ends there.

Likewise in `mtr`, 40% loss at hop 5 and 0% at hop 10 means hop 5 deprioritises ICMP, not that packets are lost. **Only loss at the final hop counts.**

## `tcpdump`

When everything else is ambiguous, look at the actual packets.

```bash
sudo dnf install -y tcpdump          # RHEL
sudo apt install -y tcpdump          # Debian/Ubuntu

sudo tcpdump -ni enp0s3                            # -n no DNS, -i interface
sudo tcpdump -ni any port 80
sudo tcpdump -ni enp0s3 host 192.168.1.50
sudo tcpdump -ni enp0s3 'tcp port 443 and host 10.0.0.5'
sudo tcpdump -ni enp0s3 icmp
sudo tcpdump -ni enp0s3 'tcp[tcpflags] & tcp-syn != 0'    # SYNs only
sudo tcpdump -ni enp0s3 -c 100 -w /tmp/capture.pcap       # write for Wireshark
sudo tcpdump -r /tmp/capture.pcap -n                      # read it back
sudo tcpdump -ni enp0s3 -A port 80                        # ASCII payload
sudo tcpdump -ni enp0s3 -X port 53                        # hex + ASCII
sudo tcpdump -ni enp0s3 'not port 22'                     # exclude your own SSH
```

**Always add `not port 22` when capturing over SSH**, or your own session floods the output.

Filter syntax worth knowing:

| Filter | Matches |
| --- | --- |
| `host 10.0.0.5` | either direction |
| `src host 10.0.0.5` / `dst host` | one direction |
| `net 10.0.0.0/24` | a subnet |
| `port 443`, `portrange 8000-8100` | ports |
| `tcp`, `udp`, `icmp`, `arp` | protocols |
| `and`, `or`, `not` | combine them |
| `vlan 10` | tagged traffic |

```bash
# The classic two-sided check
sudo tcpdump -ni enp0s8 host 10.0.0.5        # does it arrive?
sudo tcpdump -ni enp0s3 host 10.0.0.5        # does it leave?
```

Seeing a SYN leave with no SYN-ACK back means the far end is not answering — firewall, wrong address or dead service. Seeing SYN, SYN-ACK, then RST means something actively refused.

## `curl` for service-level testing

```bash
curl -v https://example.com                      # the whole handshake
curl -I https://example.com                      # headers only
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://example.com
curl -m5 --connect-timeout 3 https://example.com # bound the wait
curl -4 / curl -6                                # force a protocol
curl --resolve example.com:443:10.0.0.5 https://example.com/   # bypass DNS
curl -k https://self-signed.local                # skip certificate checks
curl -x http://proxy:3128 https://example.com    # via a proxy
curl --trace-time -v https://example.com 2>&1 | head -40
```

**`--resolve` is the right way to test a server before DNS points at it.** It sends the correct `Host:` header and SNI while connecting to an address you choose.

## The method

Work outward from the machine, and stop at the first failure.

```bash
# 1. Myself
ip -brief addr
ping -c1 127.0.0.1

# 2. My own address
ping -c1 $(hostname -I | awk '{print $1}')

# 3. My gateway
ip route | grep default
ping -c2 $(ip route | awk '/^default/{print $3; exit}')
ip neigh show        # is the gateway REACHABLE or FAILED?

# 4. The internet by address
ping -c2 1.1.1.1

# 5. DNS
dig +short example.com @1.1.1.1
getent hosts example.com

# 6. The service itself
nc -zv example.com 443
curl -sS -m5 -o /dev/null -w '%{http_code}\n' https://example.com
```

| Fails at | Look at |
| --- | --- |
| 1 | the kernel networking stack — very rare |
| 2 | no address configured; DHCP or static config |
| 3 | layer 2: cable, switch, VLAN, wrong prefix, ARP |
| 4 | routing, NAT, or an upstream problem |
| 5 | DNS configuration or resolver reachability |
| 6 | the remote service, or a firewall on either end |

## A complete worked task

"Users report the internal web app is 'slow sometimes'. Investigate."

```bash
# 1. Is it latency or loss? Run long enough to catch it.
mtr -n --report --report-cycles 100 10.0.0.5
#   loss at the final hop = real; loss only in the middle = ICMP deprioritisation

# 2. Is it the network or the application?
for i in $(seq 20); do
  curl -sS -o /dev/null \
    -w 'dns=%{time_namelookup} conn=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' \
    https://10.0.0.5/
  sleep 1
done
```

That breakdown is decisive:

| Slow phase | Means |
| --- | --- |
| `time_namelookup` | DNS is slow — a dead first nameserver |
| `time_connect` | the TCP handshake — network latency or loss |
| `time_appconnect` | the TLS handshake — OCSP, certificate chain, CPU |
| `time_starttransfer` | **the server is thinking** — the application, not the network |

```bash
# 3. If it is the network, look for retransmits
ss -ti dst 10.0.0.5 | grep -E 'retrans|rtt'
ip -s link show enp0s3            # errors and drops on the interface
sudo ethtool -S enp0s3 | grep -iE 'err|drop|discard'

# 4. If the interface shows errors, suspect the physical layer
sudo ethtool enp0s3 | grep -E 'Speed|Duplex|Link'
```

**A gigabit port running at 100 Mb/s half duplex is a bad cable.** It is also an extremely common cause of "the network got slow" and is invisible to every tool except `ethtool`.

## Exam traps

1. **Running `ping` without `-c`** and leaving it running forever.
2. **Concluding a host is down** because ICMP is blocked.
3. **Panicking over `* * *`** in the middle of a traceroute.
4. **Capturing over SSH without `not port 22`.**
5. **Forgetting `-n`** on `tcpdump`, `ss` and `traceroute`, making everything slow.
6. **Never checking MTU** when small packets work and large ones do not.
7. **Blaming the network** when `time_starttransfer` shows the server is slow.
