# IPv6 essentials

RHCSA says "configure IPv4 and IPv6 networking **and hostname resolution**" — IPv6 is explicitly on the blueprint, and it is the part candidates skip. You do not need to be an IPv6 architect; you need to read an address, set one statically, and know why a machine already has one you did not configure.

## Reading an address

IPv6 is **128 bits**, written as eight groups of four hex digits separated by colons.

```
2001:0db8:0000:0000:0000:0000:0000:0001
```

Two compression rules shorten it:

1. **Drop leading zeros** in each group: `0db8` → `db8`, `0000` → `0`.
2. **Replace one run of all-zero groups with `::`** — once only, in the whole address.

```
2001:db8::1          <- the same address
fe80::5054:ff:fe12:3456
::1                  <- loopback (IPv4's 127.0.0.1)
::                   <- the unspecified address (IPv4's 0.0.0.0)
```

**`::` may appear only once.** `2001::db8::1` is ambiguous and invalid, because you could not tell how many zero groups belong to each gap.

## Prefixes

IPv6 uses CIDR exactly like IPv4, but the numbers are bigger and the conventions are rigid.

| Prefix | Meaning |
| --- | --- |
| `/128` | a single host |
| **`/64`** | **a single subnet — effectively always** |
| `/56` | a typical home or small-site allocation (256 subnets) |
| `/48` | a typical organisation allocation (65,536 subnets) |
| `/32` | a provider allocation |

**Every normal IPv6 subnet is a `/64`.** The lower 64 bits are the interface identifier; autoconfiguration (SLAAC) depends on that split. Using `/112` or `/120` on a LAN breaks SLAAC and is a configuration smell. The exception is point-to-point links, where `/127` is common.

## Address types

| Range | Type | Notes |
| --- | --- | --- |
| `::1/128` | loopback |  |
| **`fe80::/10`** | **link-local** | auto-generated on every interface; never routed |
| `fc00::/7` (really `fd00::/8`) | unique local (ULA) | the IPv6 answer to RFC 1918 private addresses |
| `2000::/3` | global unicast | the public internet |
| `ff00::/8` | multicast | IPv6 has no broadcast at all |

**Every IPv6-capable interface gets an `fe80::` address automatically, whether you configured IPv6 or not.** Seeing one in `ip addr` is normal and means nothing is wrong. Link-local addresses are not routed, so they need a **zone index** when you use them:

```bash
ping6 fe80::5054:ff:fe12:3456%enp0s3     # the %enp0s3 says which interface
ssh fe80::1%eth0
```

## How a machine gets an IPv6 address

Three mechanisms, often at once:

| Method | How |
| --- | --- |
| **Link-local** | always, derived from the MAC or randomised |
| **SLAAC** | the router advertises a `/64`; the host builds its own address |
| **DHCPv6** | a server assigns an address, as in IPv4 |
| **Static** | you configure it |

```bash
ip -6 addr show enp0s3
#   inet6 2001:db8:1::10/64 scope global
#   inet6 fe80::5054:ff:fe12:3456/64 scope link

ip -6 route
ip -6 neigh                      # the IPv6 neighbour table (NDP, ARP's replacement)
sysctl net.ipv6.conf.enp0s3.accept_ra     # is SLAAC accepted on this interface?
```

You will often see two global addresses: a stable one and a **temporary privacy address** that rotates. That is `net.ipv6.conf.*.use_tempaddr` doing its job and is normal on desktops.

## Configuring IPv6

```bash
# --- Temporary, any distro ---
sudo ip -6 addr add 2001:db8:1::10/64 dev enp0s3
sudo ip -6 route add default via 2001:db8:1::1 dev enp0s3
sudo ip -6 addr del 2001:db8:1::10/64 dev enp0s3

# --- Persistent, RHEL family ---
sudo nmcli connection modify enp0s3 \
  ipv6.method manual \
  ipv6.addresses 2001:db8:1::10/64 \
  ipv6.gateway 2001:db8:1::1 \
  ipv6.dns "2001:4860:4860::8888"
sudo nmcli connection up enp0s3

# Automatic instead
sudo nmcli connection modify enp0s3 ipv6.method auto     # SLAAC / DHCPv6
sudo nmcli connection modify enp0s3 ipv6.method disabled # turn IPv6 off
```

```yaml
# --- Persistent, Ubuntu netplan: /etc/netplan/01-net.yaml ---
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 192.168.1.10/24
        - "2001:db8:1::10/64"
      routes:
        - to: default
          via: 192.168.1.1
        - to: "::/0"
          via: "2001:db8:1::1"
      nameservers:
        addresses: [1.1.1.1, "2606:4700:4700::1111"]
```

```bash
sudo netplan apply
```

## Testing IPv6

```bash
ping -6 2001:db8:1::1
ping6 ipv6.google.com              # older name, still works
ping -6 -I enp0s3 fe80::1          # specify the source interface
traceroute -6 ipv6.google.com
ss -6 -tulpn                       # IPv6 listening sockets
dig AAAA example.com +short        # the IPv6 address record
curl -6 https://example.com
curl -4 https://example.com        # force IPv4, to compare
```

**`curl -4` versus `curl -6` is the fastest way to prove an IPv6-specific fault.** If `-4` works and `-6` hangs, the problem is IPv6 routing or firewalling, not the service.

## Disabling IPv6 (and why you usually should not)

Teams often disable IPv6 to "simplify". It frequently breaks things instead, because some services bind to `::` and expect it.

```bash
# Per interface, persistent, RHEL
sudo nmcli connection modify enp0s3 ipv6.method disabled && sudo nmcli con up enp0s3

# System-wide via sysctl
echo 'net.ipv6.conf.all.disable_ipv6 = 1' | sudo tee /etc/sysctl.d/70-no-ipv6.conf
echo 'net.ipv6.conf.default.disable_ipv6 = 1' | sudo tee -a /etc/sysctl.d/70-no-ipv6.conf
sudo sysctl --system

# Via the kernel command line (most thorough)
sudo grubby --update-kernel=ALL --args="ipv6.disable=1"       # RHEL
# Debian/Ubuntu: add ipv6.disable=1 to GRUB_CMDLINE_LINUX in /etc/default/grub
sudo update-grub
```

**If you disable IPv6, remember `/etc/hosts`.** The line `::1  localhost` stays, and services that resolve `localhost` to `::1` then fail to connect. This is a genuinely common production outage.

## IPv4 and IPv6 side by side

| Concept | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Loopback | `127.0.0.1` | `::1` |
| Any address | `0.0.0.0` | `::` |
| Default route | `0.0.0.0/0` | `::/0` |
| Private range | `10/8`, `172.16/12`, `192.168/16` | `fd00::/8` |
| Neighbour discovery | ARP | NDP |
| Neighbour table | `ip neigh` | `ip -6 neigh` |
| Broadcast | yes | **none** — multicast only |
| Autoconfiguration | DHCP | SLAAC and/or DHCPv6 |
| DNS record | `A` | `AAAA` |
| Reverse DNS zone | `in-addr.arpa` | `ip6.arpa` |
| URL form | `http://192.168.1.1:80` | `http://[2001:db8::1]:80` |

**Square brackets in URLs are mandatory for IPv6**, because the colons would otherwise be read as the port separator.

## Exam traps

1. **Using a prefix other than `/64`** on a LAN and wondering why autoconfiguration stops.
2. **Using `::` twice** in one address.
3. **Pinging a link-local address without `%interface`.**
4. **Forgetting `ipv6.method manual`** in nmcli — setting `ipv6.addresses` alone does not switch off auto.
5. **Quoting in netplan:** addresses with colons need quotes in YAML, and `::/0` certainly does.
6. **Disabling IPv6 but leaving `::1 localhost`** in `/etc/hosts`.
7. **Testing with `ping` only**, when the task says to verify a service — use `curl -6` or `ss -6`.
