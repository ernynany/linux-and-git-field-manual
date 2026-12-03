# Interface names and the `ip` command

`ip` is the single most important networking command on Linux. It replaced an entire generation of tools, and the old ones are not installed by default on a modern minimal install.

## The deprecated tools and their replacements

| Old (`net-tools`) | Modern (`iproute2`) | Notes |
| --- | --- | --- |
| `ifconfig` | `ip addr`, `ip link` | `ifconfig` cannot show secondary addresses properly |
| `route` | `ip route` |  |
| `arp` | `ip neigh` |  |
| `netstat` | `ss` | `ss` is dramatically faster on busy hosts |
| `netstat -r` | `ip route` |  |
| `netstat -i` | `ip -s link` |  |
| `iptunnel` | `ip tunnel` |  |
| `ipmaddr` | `ip maddr` |  |
| `brctl` | `ip link ... type bridge` |  |

```bash
# If you really need the old ones:
sudo dnf install -y net-tools      # RHEL
sudo apt install -y net-tools      # Debian/Ubuntu
```

**Learn `ip` and `ss`, not `ifconfig` and `netstat`.** On a minimal RHEL 9/10 or Ubuntu Server install, `ifconfig: command not found` is the default experience, and on an exam you will not have time to install packages.

## Predictable interface names

Modern distributions no longer call the first NIC `eth0`. Names are derived from the hardware's physical location so they stay the same across reboots and card additions.

| Prefix | Meaning |
| --- | --- |
| `en` | Ethernet |
| `wl` | wireless LAN |
| `ww` | wireless WAN (mobile broadband) |

| Suffix scheme | Example | Derived from |
| --- | --- | --- |
| `o<index>` | `eno1` | onboard firmware index |
| `s<slot>` | `ens3` | PCI hotplug slot |
| `p<bus>s<slot>` | `enp0s3` | PCI bus and slot |
| `p<bus>s<slot>f<fn>` | `enp2s0f1` | multi-port card, function 1 |
| `x<MAC>` | `enx52540012aa` | MAC address |

So `enp0s3` is "Ethernet, PCI bus 0, slot 3". Containers and some clouds still use `eth0`.

```bash
# See the mapping to hardware
ip -brief link
udevadm info /sys/class/net/enp0s3 | grep ID_NET_NAME
lspci | grep -i ethernet
sudo lshw -class network -short

# Revert to eth0-style naming (rarely a good idea)
sudo grubby --update-kernel=ALL --args="net.ifnames=0 biosdevname=0"   # RHEL
# Debian/Ubuntu: add to GRUB_CMDLINE_LINUX in /etc/default/grub, then:
sudo update-grub
```

## `ip link` — the interface itself

```bash
ip link                              # all interfaces
ip -brief link                       # the readable summary
ip link show enp0s3
ip -s link show enp0s3               # with packet/byte/error counters

sudo ip link set enp0s3 up
sudo ip link set enp0s3 down
sudo ip link set enp0s3 mtu 9000     # jumbo frames
sudo ip link set enp0s3 address 52:54:00:aa:bb:cc    # change the MAC
sudo ip link set enp0s3 promisc on   # promiscuous mode, for capture
sudo ip link set enp0s3 name lan0    # rename (must be down first)
```

Reading the state line:

```
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
```

| Flag | Means |
| --- | --- |
| `UP` | administratively enabled — **you** turned it on |
| `LOWER_UP` | the physical link is present — **the cable is in** |
| `NO-CARRIER` | enabled but nothing on the other end |
| `state DOWN` | not enabled |

**`UP` without `LOWER_UP` means the cable is unplugged, the switch port is dead, or the virtual NIC is not attached to a network.** This distinction saves enormous amounts of time: it separates "I misconfigured it" from "the physical world is wrong".

## `ip addr` — addresses

```bash
ip addr                              # everything
ip -brief addr                       # the one to use day to day
ip -4 addr                           # IPv4 only
ip -6 addr                           # IPv6 only
ip addr show enp0s3
ip addr show scope global            # skip loopback and link-local

# Temporary changes (lost on reboot)
sudo ip addr add 192.168.1.50/24 dev enp0s3
sudo ip addr add 192.168.1.51/24 dev enp0s3   # a second address on one NIC
sudo ip addr del 192.168.1.51/24 dev enp0s3
sudo ip addr flush dev enp0s3                 # remove ALL addresses
```

Adding a second address to one interface is normal and supported — there is no need for the old `eth0:1` alias syntax.

## `ip route` — routing

```bash
ip route                             # the IPv4 routing table
ip -6 route
ip route show table all              # every table, including local

sudo ip route add 10.0.0.0/8 via 192.168.1.254
sudo ip route add default via 192.168.1.1
sudo ip route add 10.1.0.0/16 dev enp0s8          # on-link, no gateway
sudo ip route del 10.0.0.0/8
sudo ip route replace default via 192.168.1.1

# THE diagnostic command
ip route get 8.8.8.8
ip route get 192.168.1.50
```

## `ip neigh` — the ARP / NDP table

```bash
ip neigh                             # who is on my local segment
ip neigh show dev enp0s3
sudo ip neigh flush all              # force re-discovery
sudo ip neigh del 192.168.1.1 dev enp0s3
sudo ip neigh add 192.168.1.99 lladdr 52:54:00:11:22:33 dev enp0s3   # static entry
```

| State | Meaning |
| --- | --- |
| `REACHABLE` | confirmed recently |
| `STALE` | known but not recently confirmed — normal |
| `FAILED` | **the address did not answer ARP — it is not there** |
| `INCOMPLETE` | still asking |

**A `FAILED` entry for your default gateway is a layer-2 problem**, not a routing problem. The machine is shouting on the wire and nobody is answering.

## `ethtool` — the physical layer

```bash
sudo ethtool enp0s3
#   Speed: 1000Mb/s
#   Duplex: Full
#   Link detected: yes

sudo ethtool -i enp0s3               # driver and firmware version
sudo ethtool -S enp0s3               # detailed hardware statistics
sudo ethtool -p enp0s3 10            # blink the port LED for 10 s
sudo ethtool -s enp0s3 speed 1000 duplex full autoneg off   # force (temporary)
sudo ethtool -k enp0s3               # offload features
```

`Link detected: no` is the definitive answer to "is anything plugged in". `Speed: 100Mb/s` on a gigabit port usually means a bad cable or a negotiation failure, and it is a classic cause of "the network is slow".

## Useful `ip` options

```bash
ip -brief addr          # compact, aligned output
ip -c addr              # colourised
ip -j addr              # JSON  <- for scripts
ip -j -p addr           # JSON, pretty-printed
ip -s link              # statistics
ip -d link show enp0s3  # details: bridge, vlan, bond parameters
ip -o addr              # one line per record, for grep/awk

# Scripting example: get the primary IPv4 address reliably
ip -j -4 addr show enp0s3 | jq -r '.[0].addr_info[0].local'
ip route get 1.1.1.1 | awk '{print $7; exit}'
```

**`ip -j` plus `jq` is the correct way to parse interface data in a script.** Parsing the human-readable output with `awk` breaks when the format changes; the JSON does not.

## A complete worked task

"Temporarily give `enp0s8` the address `10.10.0.5/24` and route `10.20.0.0/16` through `10.10.0.1`. Verify, then remove it all."

```bash
sudo ip link set enp0s8 up
sudo ip addr add 10.10.0.5/24 dev enp0s8
sudo ip route add 10.20.0.0/16 via 10.10.0.1 dev enp0s8

# Verify
ip -brief addr show enp0s8
#   enp0s8  UP   10.10.0.5/24
ip route get 10.20.5.5
#   10.20.5.5 via 10.10.0.1 dev enp0s8 src 10.10.0.5

# Clean up
sudo ip route del 10.20.0.0/16
sudo ip addr flush dev enp0s8
sudo ip link set enp0s8 down
```

## Exam traps

1. **Omitting the prefix** on `ip addr add`, which silently means `/32`.
2. **Forgetting `ip link set ... up`.** An address on a down interface does nothing.
3. **Expecting `ip` changes to survive a reboot.** They never do.
4. **Reaching for `ifconfig`** on a box that does not have it.
5. **Renaming an interface that is still up** — it must be down first.
6. **Reading `UP` and concluding the cable is connected.** Check `LOWER_UP`.
7. **Ignoring `ip neigh`** when the gateway is unreachable.
