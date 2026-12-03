# How a packet leaves a Linux machine

Almost every networking problem is really the question *"which of these eight steps failed?"*. Learn the steps and the diagnosis becomes mechanical instead of guesswork.

<figure class="diagram"><svg viewBox="0 0 760 600" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;font-family:ui-sans-serif, system-ui, sans-serif"><text x="20" y="24" font-size="14" font-weight="600" fill="var(--dg-ink)">A packet&#x27;s path out of a Linux box, and the command that owns each step</text><g><rect x="20" y="46" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1"></rect><text x="32" y="70" font-size="13" font-weight="600" fill="var(--dg-ink)">1 · Application</text><text x="32" y="86" font-size="11.5" fill="var(--dg-axis)">the program that wants to talk to something</text><text x="420" y="80" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">curl, ssh, dig, nc</text></g><path d="M 204,103 L 216,103 L 210,111 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="112" width="380" height="56" rx="6" fill="var(--dg-warn)" fill-opacity="0.12" stroke="var(--dg-warn)" stroke-width="1"></rect><text x="32" y="136" font-size="13" font-weight="600" fill="var(--dg-ink)">2 · Name resolution</text><text x="32" y="152" font-size="11.5" fill="var(--dg-axis)">turns a hostname into an IP address</text><text x="420" y="146" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">/etc/nsswitch.conf, /etc/hosts, resolvectl</text></g><path d="M 204,169 L 216,169 L 210,177 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="178" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1"></rect><text x="32" y="202" font-size="13" font-weight="600" fill="var(--dg-ink)">3 · Socket and port</text><text x="32" y="218" font-size="11.5" fill="var(--dg-axis)">which process is bound to which port</text><text x="420" y="212" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ss -tulpn, lsof -i</text></g><path d="M 204,235 L 216,235 L 210,243 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="244" width="380" height="56" rx="6" fill="var(--dg-warn)" fill-opacity="0.12" stroke="var(--dg-warn)" stroke-width="1"></rect><text x="32" y="268" font-size="13" font-weight="600" fill="var(--dg-ink)">4 · Firewall (netfilter)</text><text x="32" y="284" font-size="11.5" fill="var(--dg-axis)">allow, drop or rewrite the packet</text><text x="420" y="278" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">firewall-cmd (RHEL), ufw (Ubuntu), nft</text></g><path d="M 204,301 L 216,301 L 210,309 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="310" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1"></rect><text x="32" y="334" font-size="13" font-weight="600" fill="var(--dg-ink)">5 · Routing table</text><text x="32" y="350" font-size="11.5" fill="var(--dg-axis)">picks the outgoing interface and gateway</text><text x="420" y="344" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ip route, ip route get ADDR</text></g><path d="M 204,367 L 216,367 L 210,375 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="376" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1"></rect><text x="32" y="400" font-size="13" font-weight="600" fill="var(--dg-ink)">6 · IP address on the interface</text><text x="32" y="416" font-size="11.5" fill="var(--dg-axis)">the source address the packet carries</text><text x="420" y="410" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ip addr, nmcli, netplan apply</text></g><path d="M 204,433 L 216,433 L 210,441 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="442" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1"></rect><text x="32" y="466" font-size="13" font-weight="600" fill="var(--dg-ink)">7 · Link layer and NIC driver</text><text x="32" y="482" font-size="11.5" fill="var(--dg-axis)">is the interface up, is the cable in</text><text x="420" y="476" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ip link, ethtool, dmesg</text></g><path d="M 204,499 L 216,499 L 210,507 Z" fill="var(--dg-grid)"></path><g><rect x="20" y="508" width="380" height="56" rx="6" fill="none" stroke="var(--dg-grid)" stroke-width="1" stroke-dasharray="4 3"></rect><text x="32" y="532" font-size="13" font-weight="600" fill="var(--dg-ink)">8 · The network beyond</text><text x="32" y="548" font-size="11.5" fill="var(--dg-axis)">switches, routers, the far end</text><text x="420" y="542" font-size="11.5" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ping, traceroute, mtr, tcpdump</text></g><text x="20" y="586" font-size="11.5" fill="var(--dg-axis)">Steps 2 and 4, tinted, cause most reports that &#x27;the network is down&#x27;. Check them before blaming the wire.</text></svg></figure>

## The layers, in the language the exams use

The classic teaching model is OSI's seven layers; what Linux actually implements is the four-layer **TCP/IP model**. You need the vocabulary of both because documentation mixes them freely.

| TCP/IP layer | OSI equivalent | What lives here | Linux examples |
| --- | --- | --- | --- |
| Application | 5–7 | the protocol you care about | HTTP, SSH, DNS, SMTP |
| Transport | 4 | ports, reliability | TCP, UDP |
| Internet | 3 | addressing and routing | IPv4, IPv6, ICMP |
| Link | 1–2 | the local segment | Ethernet, ARP, VLANs, Wi-Fi |

**"Layer 2" means the local switch and MAC addresses. "Layer 3" means IP addresses and routers. "Layer 4" means TCP/UDP ports. "Layer 7" means the application protocol.** When a colleague says "it's a layer 2 problem", they mean the machine cannot even reach its own switch.

## Terminology you must be fluent in

| Term | Meaning |
| --- | --- |
| **Interface** | a network device as the kernel sees it — `eth0`, `enp0s3`, `lo`, `wlan0` |
| **MAC address** | the 48-bit hardware address, e.g. `52:54:00:12:34:56`; unique on a segment |
| **IP address** | the layer-3 identity, e.g. `192.168.1.10` |
| **Netmask / prefix** | which part of the address is the network: `/24` = `255.255.255.0` |
| **Subnet** | a range of addresses that can talk without a router |
| **Default gateway** | where to send anything not on your own subnet |
| **Route** | a rule: "for this destination, use this interface and gateway" |
| **ARP** | how IPv4 finds the MAC address behind an IP on the local segment |
| **NDP** | IPv6's replacement for ARP |
| **Port** | a 16-bit number identifying a service on a host: 22, 80, 443 |
| **Socket** | an endpoint: an address + a port + a protocol |
| **DNS** | the system that maps names to addresses |
| **DHCP** | a server handing out addresses, gateways and DNS servers automatically |
| **MTU** | the largest frame the link accepts, normally 1500 bytes |
| **Loopback** | `lo`, `127.0.0.1`, `::1` — the machine talking to itself |
| **NAT** | rewriting addresses so many hosts share one public address |
| **netfilter** | the kernel's packet-filtering framework; `nftables`, `firewalld` and `ufw` all drive it |

## The one distinction that matters most

|  | Temporary | Persistent |
| --- | --- | --- |
| RHEL family | `ip addr add`, `ip route add` | `nmcli con mod` + `nmcli con up` |
| Ubuntu | `ip addr add`, `ip route add` | `/etc/netplan/*.yaml` + `netplan apply` |
| Debian | `ip addr add`, `ip route add` | `systemd-networkd` units, or `/etc/network/interfaces` |

**An `ip` command is a live edit of the running kernel. It survives nothing.** Reboot, `systemctl restart NetworkManager`, or a DHCP renewal and it is gone. Use `ip` to test a theory in thirty seconds; then make the change properly with `nmcli` or netplan.

The reverse mistake is just as common: editing a config file and expecting the running system to change. It will not, until you reload.

```bash
# RHEL family: make the connection re-read its config
sudo nmcli connection up enp0s3
# or
sudo nmcli device reapply enp0s3

# Ubuntu
sudo netplan apply
sudo netplan try            # applies, then reverts after 120 s unless confirmed

# Debian with systemd-networkd
sudo systemctl restart systemd-networkd
```

`netplan try` is worth remembering: it gives you 120 seconds to confirm the change before it rolls back, which is the difference between a mistake and a lost SSH session on a remote host.

## A thirty-second triage you can run on any box

```bash
ip -brief addr          # do I have an address?
ip route                # do I have a default gateway?
ping -c2 192.168.1.1    # can I reach the gateway?      (layers 1-3)
ping -c2 1.1.1.1        # can I reach the internet?     (routing/NAT)
ping -c2 example.com    # does DNS work?                (layer 7 config)
ss -tulpn               # what is listening locally?
sudo firewall-cmd --list-all    # RHEL: what is the firewall allowing?
sudo ufw status verbose         # Ubuntu: same question
```

Read the results in order. The first failure is the problem; everything after it is a symptom.

| First failure | Problem is at |
| --- | --- |
| No address from `ip addr` | step 6 — configuration or DHCP |
| No default route | step 5 — routing |
| Gateway unreachable | step 7 or 8 — link, cable, switch, VLAN |
| `1.1.1.1` fails but gateway works | step 8 — upstream routing or NAT |
| IP works but names do not | step 2 — **DNS, almost always** |
| Name resolves, connection refused | step 3 or 4 — service not running, or firewall |

**"It's always DNS" is a joke because it is usually true.** If `ping 1.1.1.1` works and `ping example.com` does not, stop looking at the network and go read `/etc/resolv.conf`.

## Exam traps

1. **Using `ip` to make a change the task said must be persistent.** The grader reboots.
2. **Editing a config file and never reloading**, so the running state is unchanged.
3. **Forgetting the firewall** when a service "does not respond" — it is listening, you just cannot reach it.
4. **Testing with `ping` only.** ICMP is often blocked while TCP works fine; use `curl` or `nc -zv` to test an actual port.
5. **Not checking `ss -tulpn`** to see whether the service is bound to `127.0.0.1` instead of `0.0.0.0`.
