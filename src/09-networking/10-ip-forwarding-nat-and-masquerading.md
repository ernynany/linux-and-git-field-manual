# IP forwarding, NAT and masquerading

This is "configure IPv4 and IPv6 forwarding" on the RHCSA blueprint, and it is how a Linux box becomes a router, a VPN gateway or a container host.

## Concepts

**Forwarding** is a kernel switch: with it off, the machine drops any packet that is not addressed to itself. With it on, the machine consults its routing table and passes the packet along. It is off by default, which is correct for a server and wrong for a router.

**NAT** (Network Address Translation) rewrites addresses in the packet so that a whole private network can share one public address.

| Kind | Rewrites | Used for |
| --- | --- | --- |
| **SNAT** | the **source** address of outbound packets | giving private hosts internet access, with a fixed public IP |
| **MASQUERADE** | source, using the outgoing interface's current address | the same, when that address is dynamic (DHCP, PPP) |
| **DNAT** | the **destination** of inbound packets | port forwarding: exposing an internal service |

**Masquerade is SNAT for a changing address.** It costs slightly more CPU because the kernel looks up the interface address per connection, but it survives a DHCP renewal. Use SNAT when the public address is static, MASQUERADE otherwise.

**Connection tracking** (`conntrack`) is what makes NAT work: the kernel remembers each translated connection so replies can be rewritten back. This is also why a NAT box with too many connections runs out of table space.

## Enabling forwarding

```bash
# Check the current state
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
#   0   <- off

# Temporary
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1

# Persistent - the correct way on both families
sudo tee /etc/sysctl.d/99-forwarding.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl --system

# Verify it really took
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```

**Never edit `/etc/sysctl.conf` on a modern system** — put a file in `/etc/sysctl.d/` instead. Files there are read in lexical order, so `99-` wins over distribution defaults.

**On RHEL, firewalld can turn forwarding on for you.** Enabling masquerade in a zone sets `ip_forward` as a side effect, which means a working setup can hide a missing sysctl. Set the sysctl explicitly so the configuration is self-documenting and survives a firewalld change.

## NAT with firewalld (RHEL family)

```bash
# Masquerade everything leaving the external zone
sudo firewall-cmd --zone=public --add-masquerade --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-masquerade
#   yes

# Put the interfaces in the right zones first
sudo firewall-cmd --zone=public   --change-interface=enp0s3 --permanent   # outside
sudo firewall-cmd --zone=internal --change-interface=enp0s8 --permanent   # inside
sudo firewall-cmd --reload
sudo firewall-cmd --get-active-zones
```

Port forwarding (DNAT):

```bash
# Forward this host's port 8080 to an internal server
sudo firewall-cmd --zone=public --permanent \
  --add-forward-port=port=8080:proto=tcp:toport=80:toaddr=10.0.0.5
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-forward-ports

# Forward to a different local port (no toaddr)
sudo firewall-cmd --permanent --add-forward-port=port=2222:proto=tcp:toport=22
sudo firewall-cmd --reload
```

**Forwarding to another host requires masquerade as well as the forward-port rule**, or the internal server replies directly to the client and the connection fails.

## NAT with nftables (Debian/Ubuntu, and anywhere)

```bash
# Masquerade: everything leaving enp0s3
sudo nft add table inet nat
sudo nft 'add chain inet nat postrouting { type nat hook postrouting priority srcnat; }'
sudo nft add rule inet nat postrouting oifname "enp0s3" masquerade

# SNAT with a fixed address instead
sudo nft add rule inet nat postrouting oifname "enp0s3" snat to 203.0.113.10

# DNAT: port forward 8080 -> 10.0.0.5:80
sudo nft 'add chain inet nat prerouting { type nat hook prerouting priority dstnat; }'
sudo nft add rule inet nat prerouting iifname "enp0s3" tcp dport 8080 dnat to 10.0.0.5:80

sudo nft list ruleset

# Make it persistent
sudo nft list ruleset | sudo tee /etc/nftables.conf
sudo systemctl enable --now nftables
```

With `iptables` (legacy, still widely documented):

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j SNAT --to-source 203.0.113.10
sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 8080 \
  -j DNAT --to-destination 10.0.0.5:80
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT

# Persist
sudo apt install -y iptables-persistent        # Debian/Ubuntu
sudo netfilter-persistent save
```

## ufw masquerading (Ubuntu)

`ufw` has no command for this; it must be edited into its config files.

```bash
# 1. Enable forwarding in ufw's defaults
sudo sed -i 's/^DEFAULT_FORWARD_POLICY=.*/DEFAULT_FORWARD_POLICY="ACCEPT"/' \
  /etc/default/ufw

# 2. Add NAT rules at the TOP of /etc/ufw/before.rules
sudo tee /tmp/nat.rules >/dev/null <<'EOF'
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 10.0.0.0/24 -o enp0s3 -j MASQUERADE
COMMIT
EOF
sudo sed -i "1r /tmp/nat.rules" /etc/ufw/before.rules

# 3. Enable forwarding in sysctl (as above), then
sudo ufw disable && sudo ufw enable
sudo iptables -t nat -L -n -v | head
```

The `*nat ... COMMIT` block must come **before** the existing `*filter` block in `before.rules`.

## A complete worked task: turn a host into a router

"`enp0s3` faces the internet. `enp0s8` serves `10.0.0.0/24`. Give that network internet access. RHEL."

```bash
# 1. Forwarding, persistently
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward        # must show 1

# 2. Address on the inside interface
sudo nmcli connection modify enp0s8 ipv4.method manual \
  ipv4.addresses 10.0.0.1/24 ipv4.never-default yes
sudo nmcli connection up enp0s8

# 3. Zones
sudo firewall-cmd --permanent --zone=public   --change-interface=enp0s3
sudo firewall-cmd --permanent --zone=internal --change-interface=enp0s8

# 4. Masquerade on the outside
sudo firewall-cmd --permanent --zone=public --add-masquerade
sudo firewall-cmd --reload

# 5. Verify from the router
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --query-masquerade
ip route

# 6. Verify from a client on 10.0.0.0/24
#    client needs: address 10.0.0.x/24, gateway 10.0.0.1, a working DNS server
#    then:  ping -c2 1.1.1.1   and   traceroute 1.1.1.1
#    the first hop should be 10.0.0.1
```

**Test from the client, not the router.** The router itself reaches the internet regardless of whether forwarding works; only a client proves it.

## Troubleshooting

```bash
sysctl net.ipv4.ip_forward                   # 1?
sudo firewall-cmd --zone=public --query-masquerade
sudo nft list ruleset | grep -A5 postrouting
sudo conntrack -L | head                     # live translated connections
sudo conntrack -S                            # drops, insert failures
sudo tcpdump -ni enp0s3 'host 10.0.0.5'      # is anything leaving?
sudo tcpdump -ni enp0s8 icmp
cat /proc/sys/net/netfilter/nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count
```

| Symptom | Cause |
| --- | --- |
| Client reaches the router but nothing beyond | `ip_forward` is 0 |
| Packets leave but no replies arrive | masquerade/SNAT missing |
| Works until reboot | sysctl not persisted |
| Port forward reaches the server, no reply to the client | missing masquerade, or the server has no route back |
| `nf_conntrack: table full` | busy NAT box; raise `nf_conntrack_max` |
| Works for ICMP, not TCP | a FORWARD chain rule is blocking it |

**The two-sided check:** `tcpdump` on the inside interface shows the client's packet arriving; `tcpdump` on the outside shows it leaving with a rewritten source. If it arrives but never leaves, forwarding or FORWARD filtering is the problem. If it leaves with the private source address intact, NAT is missing.

## Exam traps

1. **Enabling forwarding only with `sysctl -w`**, so it dies at reboot.
2. **Editing `/etc/sysctl.conf`** instead of adding a file in `/etc/sysctl.d/`.
3. **Forgetting `sysctl --system`** after writing the file.
4. **Masquerade on the wrong zone or interface** — it goes on the **outbound** side.
5. **Port forwarding without masquerade** when the target is another host.
6. **Interfaces in the wrong firewalld zones.**
7. **Testing only from the router.**
8. **Forgetting IPv6** when the task says "and IPv6" — that is a separate sysctl.
