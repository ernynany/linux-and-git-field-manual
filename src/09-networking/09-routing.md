# Routing

## How the kernel decides

For every outgoing packet the kernel consults the routing table and picks **the most specific matching route** — the one with the longest prefix. Only if two routes are equally specific does the **metric** break the tie (lower wins).

```bash
ip route
#   default via 192.168.1.1 dev enp0s3 proto static metric 100
#   10.0.0.0/8 via 192.168.1.254 dev enp0s3 proto static metric 100
#   192.168.1.0/24 dev enp0s3 proto kernel scope link src 192.168.1.10
```

Reading that table:

| Route | Covers | Chosen for |
| --- | --- | --- |
| `192.168.1.0/24 ... scope link` | the local subnet | `192.168.1.x` — sent directly, no gateway |
| `10.0.0.0/8 via 192.168.1.254` | a remote network | `10.1.2.3` |
| `default via 192.168.1.1` | `0.0.0.0/0` — everything else | `8.8.8.8` |

The `/24` route was created automatically when you assigned the address — that is what `proto kernel scope link` means. **`scope link` means "reachable directly on this wire, no router needed".**

For `10.1.2.3`, both `10.0.0.0/8` (8 bits) and `default` (0 bits) match. `/8` is more specific, so it wins. Longest-prefix match, always.

```bash
# Stop guessing - ask the kernel
ip route get 10.1.2.3
#   10.1.2.3 via 192.168.1.254 dev enp0s3 src 192.168.1.10 uid 1000
ip route get 8.8.8.8
ip route get 192.168.1.50
```

## Terminology

| Term | Meaning |
| --- | --- |
| **Default gateway** | the router for anything not otherwise matched |
| **Static route** | one you configured by hand |
| **Metric** | preference between equal routes; lower wins |
| **Scope link** | the destination is on the same wire |
| **`proto kernel`** | the kernel added it automatically with the address |
| **`proto static`** | you (or NetworkManager) added it |
| **`proto dhcp`** | a DHCP server supplied it |
| **Blackhole route** | silently discard matching packets |
| **Routing table** | one of several; `main` is the usual one |

## Temporary routes with `ip`

```bash
sudo ip route add 10.0.0.0/8 via 192.168.1.254
sudo ip route add 172.16.5.0/24 via 192.168.1.254 dev enp0s3 metric 50
sudo ip route add 10.1.0.0/16 dev enp0s8                 # on-link, no gateway
sudo ip route add default via 192.168.1.1
sudo ip route replace default via 192.168.1.2            # swap the default
sudo ip route del 10.0.0.0/8
sudo ip route flush cache

# Special routes
sudo ip route add blackhole 198.51.100.0/24              # drop silently
sudo ip route add unreachable 203.0.113.0/24             # reply ICMP unreachable
sudo ip route add prohibit 192.0.2.0/24
```

All temporary. Reboot and they are gone.

## Persistent routes, RHEL family

```bash
# A single extra route
sudo nmcli connection modify enp0s3 +ipv4.routes "10.0.0.0/8 192.168.1.254"

# With a metric
sudo nmcli connection modify enp0s3 +ipv4.routes "172.16.0.0/12 192.168.1.254 50"

# Replace the whole list
sudo nmcli connection modify enp0s3 ipv4.routes "10.0.0.0/8 192.168.1.254, 172.16.0.0/12 192.168.1.253"

# Remove one
sudo nmcli connection modify enp0s3 -ipv4.routes "10.0.0.0/8 192.168.1.254"

sudo nmcli connection up enp0s3
ip route
```

The format inside the quotes is `destination gateway [metric]`, and multiple routes are comma-separated.

## Persistent routes, Ubuntu netplan

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.0.0.0/8
          via: 192.168.1.254
          metric: 100
        - to: 172.16.0.0/12
          via: 192.168.1.253
          on-link: true
```

```bash
sudo netplan apply && ip route
```

## Persistent routes, Debian

```ini
# /etc/systemd/network/10-enp0s3.network
[Route]
Destination=10.0.0.0/8
Gateway=192.168.1.254
Metric=100
```

```bash
# or ifupdown: /etc/network/interfaces
iface enp0s3 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1
    up ip route add 10.0.0.0/8 via 192.168.1.254
    down ip route del 10.0.0.0/8
```

## Two interfaces, one default gateway

A machine with two NICs must have **exactly one default route**, or traffic leaves by an unpredictable path and return packets are dropped by anti-spoofing filters.

```bash
# Typical: enp0s3 faces the internet, enp0s8 faces a storage network
sudo nmcli connection modify enp0s8 ipv4.never-default yes
sudo nmcli connection modify enp0s8 ipv4.gateway ""
sudo nmcli connection up enp0s8

ip route | grep default        # should print exactly ONE line
```

```yaml
# netplan equivalent
enp0s8:
  addresses: [10.10.0.5/24]
  dhcp4: false
  # simply no 'default' route entry
```

**Two default routes is one of the most common real-world misconfigurations.** The symptom is intermittent connectivity that "works sometimes". `ip route | grep -c default` should return `1`.

## Policy routing (source-based)

When a machine genuinely needs two uplinks, each with its own gateway, you need multiple routing tables.

```bash
# Name a table
echo '100 uplink2' | sudo tee -a /etc/iproute2/rt_tables

# Build it
sudo ip route add default via 10.10.0.1 dev enp0s8 table uplink2
sudo ip route add 10.10.0.0/24 dev enp0s8 scope link table uplink2

# Use it for traffic sourced from enp0s8's address
sudo ip rule add from 10.10.0.5/32 table uplink2

# Inspect
ip rule show
ip route show table uplink2
ip route get 8.8.8.8 from 10.10.0.5
```

This is beyond RHCSA but appears in RHCE-level work and in any real multi-homed server. The rule says "packets whose source is this address use that table", which makes replies leave by the interface they arrived on.

## Checking the path

```bash
ip route get 8.8.8.8                 # the local decision
traceroute 8.8.8.8                   # every hop
traceroute -T -p 443 example.com     # TCP, gets through firewalls that block UDP
mtr 8.8.8.8                          # continuous traceroute + packet loss
mtr --report --report-cycles 10 8.8.8.8
tracepath 8.8.8.8                    # no root needed, shows MTU changes
```

**`mtr` is better than `traceroute` for intermittent problems**, because it keeps probing and shows loss per hop. Loss at an intermediate hop but not the final one is usually that router deprioritising ICMP, not a real fault — only loss that persists to the destination matters.

## A complete worked task

"This host must reach `10.50.0.0/16` through `192.168.122.254` permanently, while keeping its existing default gateway. RHEL."

```bash
# 1. Look before you change
ip route
ip route get 10.50.1.1          # currently goes via the default gateway

# 2. Add the route to the profile
sudo nmcli connection modify enp0s3 +ipv4.routes "10.50.0.0/16 192.168.122.254"
sudo nmcli connection up enp0s3

# 3. Verify it took effect AND that the default survived
ip route
#   default via 192.168.122.1 dev enp0s3 ...
#   10.50.0.0/16 via 192.168.122.254 dev enp0s3 ...
ip route get 10.50.1.1
#   10.50.1.1 via 192.168.122.254 dev enp0s3 src 192.168.122.50
ip route | grep -c default
#   1

# 4. Confirm it is really persistent
nmcli -g ipv4.routes connection show enp0s3
```

Step 4 is the one people skip. `ip route` shows the running state; `nmcli -g ipv4.routes` proves the configuration was saved.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `Network is unreachable` | no route matches — usually no default gateway |
| `No route to host` | a route exists but ARP fails — check `ip neigh` |
| Some destinations work, others do not | a missing or wrong static route |
| Intermittent connectivity | **two default routes** |
| Works outbound, no replies | asymmetric routing; needs policy routing |
| Route vanishes at reboot | added with `ip`, not persisted |
| Gateway unreachable | wrong prefix — the gateway is not in your subnet |

```bash
ip route
ip route get <destination>
ip neigh
ip rule show
traceroute <destination>
```

**A gateway outside your own subnet cannot work.** If you have `192.168.1.10/24` and a gateway of `192.168.2.1`, the kernel has no way to reach it. Check the prefix before suspecting the router.

## Exam traps

1. **Using `ip route add` for a persistent requirement.**
2. **Two default routes** from two DHCP interfaces.
3. **A gateway outside the local subnet**, caused by a wrong prefix.
4. **Wrong nmcli route syntax** — it is `"destination gateway"`, space separated, quoted.
5. **Forgetting `nmcli connection up`.**
6. **Not verifying with `ip route get`**, which is the only authoritative check.
7. **Trusting `traceroute` loss at a middle hop** as proof of a fault.
