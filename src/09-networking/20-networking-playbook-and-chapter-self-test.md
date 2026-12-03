# Networking playbook and chapter self-test

## The thirty-second health check

Paste this on any machine to get a complete picture at once.

```bash
#!/bin/bash
echo "=== HOSTNAME ===";     hostnamectl | head -3
echo "=== INTERFACES ===";   ip -brief addr
echo "=== ROUTES ===";       ip route
echo "=== DNS ===";          cat /etc/resolv.conf | grep -v '^#'
echo "=== LISTENING ===";    ss -tulpn
echo "=== NEIGHBOURS ===";   ip neigh
echo "=== FIREWALL ===";     sudo firewall-cmd --list-all 2>/dev/null || sudo ufw status verbose
echo "=== TIME ===";         timedatectl | grep -E 'synchronized|NTP'
echo "=== CONNECTIVITY ==="
ping -c1 -W1 "$(ip route | awk '/^default/{print $3; exit}')" &>/dev/null \
  && echo "gateway OK" || echo "GATEWAY FAIL"
ping -c1 -W2 1.1.1.1 &>/dev/null && echo "internet OK" || echo "INTERNET FAIL"
getent hosts example.com &>/dev/null && echo "DNS OK" || echo "DNS FAIL"
```

## The decision tree

| Question | Command | If it fails |
| --- | --- | --- |
| Does the interface have an address? | `ip -brief addr` | configure it: `nmcli` / netplan |
| Is the link physically up? | `ip link` → `LOWER_UP` | cable, switch port, virtual NIC attachment |
| Is there a default route? | `ip route \| grep default` | add a gateway |
| Exactly one default route? | `ip route \| grep -c default` | remove the extra one |
| Can I reach the gateway? | `ping` + `ip neigh` | layer 2: VLAN, prefix, ARP |
| Can I reach the internet by IP? | `ping 1.1.1.1` | upstream routing or NAT |
| Does DNS work? | `getent hosts example.com` | `/etc/resolv.conf`, resolver reachability |
| Is the service listening? | `ss -tulpn \| grep <port>` | start it; check the bind address |
| Is it bound to the right address? | `ss -tulpn` → `0.0.0.0` not `127.0.0.1` | the application's own config |
| Does the firewall allow it? | `firewall-cmd --list-all` / `ufw status` | open the port |
| Can another host reach it? | `nc -zv host port` **from elsewhere** | everything above, plus the network between |
| Is SELinux blocking it? | `ausearch -m avc -ts recent` | `setsebool`, `semanage port`, `restorecon` |

## Command index for this chapter

| Job | Command |
| --- | --- |
| Addresses, briefly | `ip -brief addr` |
| Which path to a destination | `ip route get 8.8.8.8` |
| ARP / neighbour table | `ip neigh` |
| Physical link state | `ethtool enp0s3` |
| Configure persistently, RHEL | `nmcli con mod ... && nmcli con up ...` |
| Configure persistently, Ubuntu | edit `/etc/netplan/*.yaml`, `netplan try` |
| Configure persistently, Debian | `/etc/systemd/network/*.network`, `networkctl reload` |
| Hostname | `hostnamectl set-hostname` |
| Resolution as applications see it | `getent hosts name` |
| DNS query, directly | `dig @server name type +short` |
| Listening sockets | `ss -tulpn` |
| Who holds a port | `lsof -i :PORT` or `fuser -n tcp PORT` |
| Test a port from outside | `nc -zv host port` |
| Packet capture | ` tcpdump -ni IFACE 'filter'  ` |
| Path and loss | `mtr -n --report host` |
| Firewall, RHEL | `firewall-cmd --permanent ... && firewall-cmd --reload` |
| Firewall, Ubuntu | `ufw allow ...` (persistent immediately) |
| Raw packet filter | `nft list ruleset` |
| Enable forwarding | `/etc/sysctl.d/99-*.conf` + `sysctl --system` |
| SSH effective config | `sshd -T` |
| Time state | `timedatectl` and `chronyc sources -v` |
| Bond state | `cat /proc/net/bonding/bond0` |
| Validate fstab-style config | `nginx -t`, `apachectl configtest`, `sshd -t`, `nft -c -f` |

## Chapter self-test

Use two VMs on the same virtual network. Do each from memory, then verify.

**Addressing and configuration**

1. Give `enp0s3` the static address `192.168.100.10/24`, gateway `192.168.100.1`, DNS `192.168.100.1` and `1.1.1.1`, search domain `lab.local` — persistently. Reboot and confirm it survived.
2. Add `2001:db8:100::10/64` to the same interface, persistently.
3. Add a second IP, `192.168.100.11/24`, to the same interface.
4. Switch the interface to DHCP, confirm, then switch it back to static.
5. Set the hostname to `node1.lab.local` so that `hostname -f` returns the FQDN.

**Routing**

6. Add a persistent route for `10.50.0.0/16` via `192.168.100.254`. Verify with `ip route get`.
7. Configure a second interface with an address but **no** default route, and prove `ip route | grep -c default` returns `1`.
8. Enable IPv4 and IPv6 forwarding persistently, and prove it survives a reboot.

**Name resolution**

9. Make `db.lab.local` resolve to `192.168.100.20` without DNS, and verify with `getent hosts`.
10. Find the MX records for a public domain, then confirm the answer against an authoritative server.

**Firewalls**

11. RHEL: allow HTTP and HTTPS from anywhere, SSH only from `192.168.100.0/24`. Verify with `firewall-cmd --list-all` and from the second VM.
12. RHEL: put `enp0s8` in the `internal` zone persistently, using NetworkManager.
13. Ubuntu: the same policy as task 11 with `ufw`, including rate-limited SSH.
14. Write an nftables ruleset that allows SSH, HTTP and HTTPS with a default `drop` policy, validate it with `nft -c -f`, and make it persistent.

**Services**

15. Configure key-based SSH for a user, disable password and root login, and verify with `sshd -T`.
16. Change SSH to port 2222 on RHEL — including SELinux and the firewall.
17. Set up an SSH tunnel so that `localhost:8080` reaches port 80 on the second VM.
18. Serve a web page from a non-default document root on RHEL, including the SELinux context.
19. Put nginx in front of a service on `127.0.0.1:3000` as a reverse proxy, with a self-signed certificate on 443 and a redirect from 80.
20. Synchronise time from a specific NTP server and confirm with `chronyc sources -v` that you have a `^*` line.

**Advanced**

21. Build a bond from two interfaces in active-backup mode, then prove failover by downing the active port.
22. Create a bridge, move the physical interface and its address onto it, without losing connectivity.
23. Create VLAN interface `enp0s3.10` with an address, persistently.
24. Turn the VM into a router: forwarding on, masquerade on the outside interface, and prove internet access from a client on the inside network.
25. Break `/etc/netplan` or the nmcli profile deliberately, lose connectivity, and recover from the console.

**Pace:** tasks 1–20 in under 90 minutes is LFCS/RHCSA speed. Tasks 21–25 are RHCE-adjacent and worth doing slowly.

## Answer-checking commands

For each task, the verification is as important as the configuration.

```bash
# Did it persist?  (the grader reboots - you should too)
sudo reboot
# then re-run every check

ip -brief addr && ip route && cat /etc/resolv.conf
nmcli -g ipv4.addresses,ipv4.gateway,ipv4.dns,ipv4.routes connection show enp0s3
sudo netplan get
findmnt --verify
sudo firewall-cmd --list-all && sudo firewall-cmd --permanent --list-all   # compare!
sudo sshd -T | grep -iE 'port|permitroot|password'
timedatectl && chronyc tracking
cat /proc/net/bonding/bond0
sysctl net.ipv4.ip_forward
```

**Compare runtime and permanent firewall configuration.** `firewall-cmd --list-all` versus `firewall-cmd --permanent --list-all` catches the most common error in the whole chapter in one line.

## The ten mistakes that cost the most marks

1. `ip addr add` used where the task said **persistent**.
2. `nmcli connection modify` without `nmcli connection up`.
3. `firewall-cmd` without `--permanent`, or `--permanent` without `--reload`.
4. Two default routes.
5. A service bound to `127.0.0.1` with the firewall opened anyway.
6. SELinux: missing `restorecon`, `semanage port`, or `httpd_can_network_connect`.
7. Editing `/etc/resolv.conf` where NetworkManager or netplan rewrites it.
8. Forgetting `_netdev,nofail` on network mounts (see the Storage chapter).
9. Testing only from the machine itself.
10. Never rebooting to confirm the configuration survives.
