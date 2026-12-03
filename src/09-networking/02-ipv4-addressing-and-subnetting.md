# IPv4 addressing and subnetting

You will not be asked to subnet on a whiteboard in LFCS or RHCSA, but you will be asked to set an address with the right prefix, and you will constantly need to answer *"are these two hosts on the same subnet?"* Getting that wrong produces a machine that can ping its neighbour but not its gateway, which looks like a routing fault and is not.

## The address

An IPv4 address is **32 bits**, written as four 8-bit decimal numbers ("octets") separated by dots. Each octet is 0–255.

```
192  .  168  .    1  .   10
11000000.10101000.00000001.00001010
```

Every address is split into a **network part** and a **host part**. The netmask says where the split falls.

```
Address:   192.168.1.10
Netmask:   255.255.255.0        (/24)
Network:   192.168.1.0         <- the subnet itself
Broadcast: 192.168.1.255       <- everyone on the subnet
Usable:    192.168.1.1 - 192.168.1.254
```

**CIDR notation** (`/24`) is just the count of leading 1 bits in the netmask. `192.168.1.10/24` says the first 24 bits identify the network and the last 8 identify the host.

## The table to memorise

| CIDR | Netmask | Block size | Usable hosts |
| --- | --- | --- | --- |
| `/8` | 255.0.0.0 | 16,777,216 | 16,777,214 |
| `/16` | 255.255.0.0 | 65,536 | 65,534 |
| `/22` | 255.255.252.0 | 1,024 | 1,022 |
| `/23` | 255.255.254.0 | 512 | 510 |
| **`/24`** | **255.255.255.0** | **256** | **254** |
| `/25` | 255.255.255.128 | 128 | 126 |
| `/26` | 255.255.255.192 | 64 | 62 |
| `/27` | 255.255.255.224 | 32 | 30 |
| `/28` | 255.255.255.240 | 16 | 14 |
| `/29` | 255.255.255.248 | 8 | 6 |
| `/30` | 255.255.255.252 | 4 | 2 |
| `/31` | 255.255.255.254 | 2 | 2 (point-to-point) |
| `/32` | 255.255.255.255 | 1 | 1 (a single host) |

The pattern in the last octet runs **128, 192, 224, 240, 248, 252, 254, 255** as the prefix goes `/25` through `/32`. Block size is `256 − last octet of the mask`. Usable hosts is `block size − 2`, because the first address is the network and the last is the broadcast.

## Doing it in your head

*"Which subnet is 192.168.1.100/26 in?"*

1. `/26` → mask 255.255.255.**192** → block size `256 − 192 = 64`.
2. Subnets step in 64s: `.0`, `.64`, `.128`, `.192`.
3. 100 falls between 64 and 127.
4. Network `192.168.1.64`, broadcast `192.168.1.127`, usable `.65`–`.126`.

*"Are 10.0.5.20/22 and 10.0.7.200/22 on the same subnet?"*

1. `/22` → mask 255.255.**252**.0 → block size in the **third** octet is `256 − 252 = 4`.
2. Third-octet subnets step in 4s: 0, 4, 8, 12…
3. Both 5 and 7 fall in the 4–7 block. **Yes, same subnet** (`10.0.4.0/22`).

## Letting the machine do it

```bash
# ipcalc
# RHEL:  sudo dnf install -y ipcalc        (note: RHEL's ipcalc differs from Debian's!)
# Debian/Ubuntu: sudo apt install -y ipcalc

ipcalc 192.168.1.100/26
#   Address:   192.168.1.100        11000000.10101000.00000001.01 100100
#   Netmask:   255.255.255.192 = 26
#   Network:   192.168.1.64/26
#   HostMin:   192.168.1.65
#   HostMax:   192.168.1.126
#   Broadcast: 192.168.1.127
#   Hosts/Net: 62

# RHEL's ipcalc uses different flags
ipcalc -b -n -m 192.168.1.100/26     # broadcast, network, netmask

# sipcalc, if available, is identical on both
sipcalc 192.168.1.100/26

# Pure shell, no package needed
python3 -c "import ipaddress as i; n=i.ip_network('192.168.1.100/26', strict=False); print(n, n[0], n[-1], n.num_addresses)"
#   192.168.1.64/26 192.168.1.64 192.168.1.127 64

# Are two addresses in the same network?
python3 -c "import ipaddress as i; print(i.ip_address('10.0.7.200') in i.ip_network('10.0.4.0/22'))"
#   True
```

**Watch out:** RHEL's `ipcalc` and Debian's `ipcalc` are different programs with different options. On RHEL, `ipcalc 192.168.1.100/26` alone prints almost nothing; you need the flags. The Python one-liner above works identically everywhere and is worth keeping in your head.

## Reserved and special ranges

| Range | Meaning |
| --- | --- |
| `10.0.0.0/8` | private (RFC 1918) — 16.7M addresses |
| `172.16.0.0/12` | private — `172.16.x` through `172.31.x` |
| `192.168.0.0/16` | private — the home/lab range |
| `127.0.0.0/8` | loopback; `127.0.0.1` is this machine |
| `169.254.0.0/16` | link-local (APIPA) — **means DHCP failed** |
| `224.0.0.0/4` | multicast |
| `0.0.0.0` | "any address" when binding; "default" in a route |
| `255.255.255.255` | limited broadcast |

**A `169.254.x.x` address is a diagnosis, not a configuration.** It means the interface came up, asked for DHCP and got no answer. Check the cable, the VLAN, and whether a DHCP server is actually on that segment.

The `172.16.0.0/12` range trips people constantly: it is **not** all of `172.x`. It covers `172.16.0.0` to `172.31.255.255`. `172.32.5.1` is a public address.

## Seeing it on a live system

```bash
ip -brief addr
#   lo      UNKNOWN  127.0.0.1/8 ::1/128
#   enp0s3  UP       192.168.1.10/24 fe80::5054:ff:fe12:3456/64

ip -4 addr show enp0s3
ip -brief -4 addr
hostname -I                       # just the addresses, space separated

# What address will the kernel use to reach a given destination?
ip route get 8.8.8.8
#   8.8.8.8 via 192.168.1.1 dev enp0s3 src 192.168.1.10 uid 1000
```

**`ip route get` is the most underused troubleshooting command in Linux.** It answers "which interface, which gateway, which source address" for any destination in one line, without sending a packet. Use it before `ping`.

## Worked example: planning a small network

"Split `192.168.10.0/24` into four equal subnets for four departments."

Four subnets needs 2 extra bits: `/24 + 2 = /26`. Block size `256 − 192 = 64`.

| Subnet | Network | Usable range | Broadcast |
| --- | --- | --- | --- |
| Sales | 192.168.10.0/26 | .1 – .62 | .63 |
| Engineering | 192.168.10.64/26 | .65 – .126 | .127 |
| Finance | 192.168.10.128/26 | .129 – .190 | .191 |
| Ops | 192.168.10.192/26 | .193 – .254 | .255 |

```bash
# Verify with the machine rather than trusting the arithmetic
for n in 0 64 128 192; do ipcalc -n -b 192.168.10.$n/26 2>/dev/null || \
  python3 -c "import ipaddress as i,sys; n=i.ip_network('192.168.10.$n/26'); print(n, n[1], n[-2], n[-1])"; done
```

## Exam traps

1. **Setting an address without the prefix.** `ip addr add 192.168.1.10 dev enp0s3` silently gives you `/32`, and nothing works. Always write `192.168.1.10/24`.
2. **A prefix that disagrees with the gateway's subnet**, so the gateway looks unreachable.
3. **Assuming `172.x` is private.** Only `172.16`–`172.31`.
4. **Treating `169.254.x.x` as a working address.**
5. **Confusing the two `ipcalc` programs** across distributions.
6. **Using the network or broadcast address as a host address.**
