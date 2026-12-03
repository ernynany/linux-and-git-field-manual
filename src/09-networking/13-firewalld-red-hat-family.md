# firewalld (Red Hat family)

RHCSA names this explicitly: "configure firewall settings using `firewall-cmd` / `firewalld`". It is close to guaranteed to appear.

## Concepts

firewalld is a front end to `nftables` (`iptables` on RHEL 7). You do not write packet-filter rules; you place **interfaces and sources into zones**, and allow **services or ports** in those zones.

| Term | Meaning |
| --- | --- |
| **Zone** | a named trust level with its own rule set |
| **Service** | a named bundle of ports, defined in an XML file |
| **Runtime config** | what is active now; lost on reload or reboot |
| **Permanent config** | what is on disk; applied at reload and boot |
| **Rich rule** | a more expressive rule: source, logging, rate limits, reject |
| **Direct rule** | a raw nftables/iptables rule passed through — a last resort |
| **Policy** | rules between zones (firewalld 0.9+) |

**The runtime/permanent split is the single biggest source of lost marks.** Every `firewall-cmd` affects runtime only unless you add `--permanent`, and `--permanent` affects disk only until you `--reload`.

| You want | Command |
| --- | --- |
| Test now, discard on reboot | `firewall-cmd --add-service=http` |
| Apply at boot but not now | `firewall-cmd --permanent --add-service=http` |
| **Both** | the `--permanent` form, then `firewall-cmd --reload` |
| Copy runtime to permanent | `firewall-cmd --runtime-to-permanent` |

## The built-in zones

```bash
firewall-cmd --get-zones
#   block dmz drop external home internal nm-shared public trusted work
```

| Zone | Incoming traffic | Typical use |
| --- | --- | --- |
| `drop` | **dropped silently**, no reply | maximum paranoia |
| `block` | rejected with ICMP | a slightly friendlier drop |
| `public` | **the default** — only explicitly allowed services | internet-facing servers |
| `external` | like public, **with masquerading on** | a router's outside interface |
| `dmz` | limited services | a screened subnet |
| `work` / `home` / `internal` | more permitted by default (SSH, mDNS, DHCPv6) | trusted LANs |
| `trusted` | **everything accepted** | use with great care |

```bash
firewall-cmd --get-default-zone
firewall-cmd --get-active-zones
firewall-cmd --list-all                    # the default zone
firewall-cmd --zone=public --list-all
firewall-cmd --list-all-zones | less
```

## Status and service control

```bash
sudo systemctl status firewalld
sudo systemctl enable --now firewalld
firewall-cmd --state
sudo firewall-cmd --reload                 # apply permanent config
sudo firewall-cmd --complete-reload        # also drops active connections
sudo firewall-cmd --panic-on               # emergency: drop EVERYTHING
sudo firewall-cmd --panic-off
firewall-cmd --query-panic
```

**`--panic-on` will disconnect your SSH session.** It exists for incident response, not for testing.

## Allowing services and ports

```bash
# By service name - PREFERRED, it is self-documenting
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service={http,https,ssh}
sudo firewall-cmd --reload

# By port number
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=5000-5100/udp
sudo firewall-cmd --reload

# Remove
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload

# Check
firewall-cmd --list-services
firewall-cmd --list-ports
firewall-cmd --query-service=http
firewall-cmd --get-services                # every service firewalld knows
firewall-cmd --info-service=http           # which ports it covers
```

## Zones and interfaces

```bash
firewall-cmd --get-zone-of-interface=enp0s3
sudo firewall-cmd --permanent --zone=internal --change-interface=enp0s8
sudo firewall-cmd --permanent --zone=public --add-interface=enp0s3
sudo firewall-cmd --permanent --zone=internal --remove-interface=enp0s8
sudo firewall-cmd --set-default-zone=public        # takes effect immediately
sudo firewall-cmd --reload
```

**Use `--change-interface`, not `--add-interface`.** `add` leaves the interface in its old zone as well, giving you two zones' rules at once.

The NetworkManager-aware way, which survives everything:

```bash
sudo nmcli connection modify enp0s8 connection.zone internal
sudo nmcli connection up enp0s8
firewall-cmd --get-active-zones
```

## Source-based zones

```bash
# Trust a specific network, regardless of which interface it arrives on
sudo firewall-cmd --permanent --zone=internal --add-source=10.0.0.0/24
sudo firewall-cmd --permanent --zone=drop --add-source=203.0.113.66/32
sudo firewall-cmd --reload
firewall-cmd --zone=internal --list-sources
```

firewalld matches a packet against **source first, then interface**, then falls back to the default zone.

## Rich rules

When "allow this service" is not enough.

```bash
# Allow SSH only from one network
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" source address="192.168.1.0/24" service name="ssh" accept'

# Reject a host, with an ICMP reply
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" source address="10.0.0.99/32" reject'

# Rate-limit and log
sudo firewall-cmd --permanent --add-rich-rule=\
'rule service name="ssh" log prefix="SSH: " level="info" limit value="3/m" accept'

# Allow a port from one source only
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" source address="10.0.0.0/8" port port="3306" protocol="tcp" accept'

# Port forward via a rich rule
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" forward-port port="8080" protocol="tcp" to-port="80" to-addr="10.0.0.5"'

sudo firewall-cmd --reload
firewall-cmd --list-rich-rules
sudo firewall-cmd --permanent --remove-rich-rule='rule ...'   # exact text required
```

**Rich rules are evaluated before the zone's plain service and port list**, so an explicit `reject` for a source wins over a blanket `--add-service`.

## Custom services

```bash
sudo firewall-cmd --permanent --new-service=myapp
sudo firewall-cmd --permanent --service=myapp --set-description="My application"
sudo firewall-cmd --permanent --service=myapp --add-port=9000/tcp
sudo firewall-cmd --permanent --service=myapp --add-port=9001/udp
sudo firewall-cmd --reload
sudo firewall-cmd --permanent --add-service=myapp
sudo firewall-cmd --reload

cat /etc/firewalld/services/myapp.xml
```

Built-in definitions live in `/usr/lib/firewalld/services/`; your own go in `/etc/firewalld/services/`. Never edit the former — package updates overwrite it.

## A complete worked task

"Allow HTTP and HTTPS from anywhere. Allow SSH only from `192.168.122.0/24`. Allow port 8080/tcp. Make it all permanent."

```bash
# 1. Web, open to all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https

# 2. SSH restricted - remove the blanket allow first
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" source address="192.168.122.0/24" service name="ssh" accept'

# 3. The extra port
sudo firewall-cmd --permanent --add-port=8080/tcp

# 4. Apply
sudo firewall-cmd --reload

# 5. Verify
firewall-cmd --list-all
#   services: dhcpv6-client http https
#   ports: 8080/tcp
#   rich rules:
#       rule family="ipv4" source address="192.168.122.0/24" service name="ssh" accept

# 6. Prove it from another host
nc -zv 192.168.122.50 80      # open
nc -zv 192.168.122.50 22      # open from inside that subnet, refused from outside
```

**Step 2 is the one candidates miss.** Adding a rich rule for SSH does nothing if `--add-service=ssh` is still present allowing it from everywhere.

## Troubleshooting

```bash
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --get-active-zones
sudo firewall-cmd --list-all-zones | grep -B5 -A10 'interfaces:'
sudo nft list ruleset | less              # what firewalld actually generated
sudo journalctl -u firewalld -n 50
sudo firewall-cmd --permanent --list-all  # permanent vs runtime - COMPARE THEM

# Log dropped packets to find what is being blocked
sudo firewall-cmd --set-log-denied=all
sudo journalctl -k -f | grep -i reject
sudo firewall-cmd --set-log-denied=off    # remember to turn it off
```

| Symptom | Cause |
| --- | --- |
| Rule works now, gone after reboot | no `--permanent` |
| `--permanent` added, no effect | no `--reload` |
| Rule ignored | the interface is in a different zone than you think |
| Service allowed but unreachable | it is bound to `127.0.0.1`, or SELinux |
| Everything blocked suddenly | panic mode is on |
| Works for one subnet only | a source-based zone is matching first |

**`--set-log-denied=all` plus `journalctl -k -f` shows you exactly which packets are being dropped**, which is faster than reasoning about zones.

## Exam traps

1. **Forgetting `--permanent`.**
2. **Forgetting `--reload`** after `--permanent`.
3. **Using `--add-interface` instead of `--change-interface`.**
4. **Restricting a service by rich rule but leaving the plain service allowed.**
5. **Assuming the default zone applies** when the interface is in another zone.
6. **Not enabling firewalld itself** — `systemctl enable --now firewalld`.
7. **Forgetting UDP** for DNS, NTP and DHCP.
8. **Not verifying from another machine.**
9. **Locking yourself out by removing the SSH service** on a remote box.
