# Ports, sockets and listening services

## Concepts

A **port** is a 16-bit number (1–65535) that identifies a service on a host. A **socket** is the full endpoint: protocol + address + port. A server *binds* to a socket and *listens*; a client *connects* from an ephemeral port.

| Range | Name | Notes |
| --- | --- | --- |
| 1–1023 | well-known / privileged | **binding requires root** or `CAP_NET_BIND_SERVICE` |
| 1024–49151 | registered | application ports: 3306, 5432, 8080 |
| 49152–65535 | ephemeral | the client side of a connection |

```bash
cat /proc/sys/net/ipv4/ip_local_port_range    # this host's ephemeral range
grep -w 443 /etc/services                     # the name/number registry
getent services ssh
#   ssh  22/tcp
```

**The bind address matters as much as the port.**

| Bound to | Reachable from |
| --- | --- |
| `0.0.0.0:80` | **everywhere** |
| `127.0.0.1:80` | **this machine only** |
| `192.168.1.10:80` | only via that interface |
| `[::]:80` | all IPv6, and usually all IPv4 too |
| `*:80` | all addresses |

A service bound to `127.0.0.1` with a wide-open firewall is still unreachable from outside, and this is the cause of a large share of "the firewall must be blocking it" reports.

## Ports worth memorising

| Port | Service | Port | Service |
| --- | --- | --- | --- |
| 20/21 | FTP | 389 | LDAP |
| **22** | **SSH** | 443 | HTTPS |
| 23 | Telnet | 445 | SMB |
| 25 | SMTP | 465/587 | SMTP submission |
| **53** | **DNS** (TCP+UDP) | 514 | syslog |
| 67/68 | DHCP | 636 | LDAPS |
| **80** | **HTTP** | 993/995 | IMAPS / POP3S |
| 110 | POP3 | 2049 | NFS |
| 123 | NTP | 3306 | MySQL/MariaDB |
| 143 | IMAP | 5432 | PostgreSQL |
| 161 | SNMP | 6379 | Redis |
| 162 | SNMP trap | 8080 | HTTP alternate |

## `ss` — the command to use

```bash
ss -tulpn                      # THE one to memorise
```

Breaking it down: `-t` TCP, `-u` UDP, `-l` listening only, `-p` show the process, `-n` numeric (do not resolve names).

```bash
ss -tulpn
#   Netid State  Local Address:Port  Peer Address:Port  Process
#   tcp   LISTEN 0.0.0.0:22         0.0.0.0:*          users:(("sshd",pid=901,fd=3))
#   tcp   LISTEN 127.0.0.1:3306     0.0.0.0:*          users:(("mariadbd",pid=1203,fd=19))

ss -ta                         # all TCP sockets, including established
ss -s                          # summary counts by protocol and state
ss -tp                         # established TCP with processes
ss -4 -tuln                    # IPv4 only
ss -6 -tuln                    # IPv6 only
ss -x                          # Unix domain sockets
ss -ti                         # TCP internals: cwnd, rtt, retransmits
ss -tm                         # socket memory usage

# Filters
ss -tuln sport = :80
ss -t state established
ss -t state established '( dport = :443 or sport = :443 )'
ss dst 192.168.1.50
ss -tn dst 10.0.0.0/8
ss -K dst 192.168.1.50         # forcibly close matching sockets (needs root)
```

**`ss -tulpn` answers "is it running and where is it listening" in one line.** Run it before touching the firewall.

## `lsof` — the other angle

```bash
sudo lsof -i                        # all network connections
sudo lsof -i :80                    # who is on port 80
sudo lsof -i tcp:22
sudo lsof -i @192.168.1.50          # connections to a host
sudo lsof -nP -i                    # no DNS, no port names - much faster
sudo lsof -u alice -i               # one user's connections
sudo lsof -p 1234                   # everything one process has open
```

`-nP` is worth making a habit: without it, `lsof` does reverse DNS on every address and can hang for a minute.

## "Address already in use"

```bash
sudo ss -tulpn | grep :8080
sudo lsof -i :8080
sudo fuser -n tcp 8080
sudo fuser -k -n tcp 8080           # kill whatever holds it
```

If nothing holds it but binding still fails, the socket is in `TIME_WAIT`:

```bash
ss -tan state time-wait | head
# The application should set SO_REUSEADDR; most do. Waiting ~60 s also works.
```

## `nmap` — scanning from outside

The only reliable way to know what is reachable is to test from another machine.

```bash
sudo dnf install -y nmap         # RHEL
sudo apt install -y nmap         # Debian/Ubuntu

nmap -sT 192.168.1.10                  # TCP connect scan
sudo nmap -sS 192.168.1.10             # SYN scan, faster, needs root
nmap -p 22,80,443 192.168.1.10
nmap -p- 192.168.1.10                  # all 65535 ports
nmap -sU -p 53,123 192.168.1.10        # UDP
nmap -sV -p 22,80 192.168.1.10         # identify service versions
nmap -sn 192.168.1.0/24                # host discovery only, no port scan
nmap -A 192.168.1.10                   # aggressive: OS, versions, scripts
```

**Only scan machines you are responsible for.** Port scanning third-party hosts is, depending on jurisdiction, a criminal offence and at minimum a contract violation.

## Testing a single port without nmap

```bash
nc -zv 192.168.1.10 22                 # netcat: is the port open?
nc -zv -u 192.168.1.10 53              # UDP
nc -zv 192.168.1.10 20-25              # a range
timeout 2 bash -c '</dev/tcp/192.168.1.10/22' && echo open || echo closed
curl -sS -m5 -o /dev/null -w '%{http_code}\n' http://192.168.1.10/
curl -v telnet://192.168.1.10:22
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

The `/dev/tcp` trick is a bash builtin — it works when `nc` is not installed, which on a minimal RHEL image it usually is not.

## Finding what owns a port, end to end

```bash
# 1. Is anything listening, and where?
sudo ss -tulpn | grep :443

# 2. Which unit is that process?
systemctl status 901
sudo systemctl status nginx

# 3. Is the firewall allowing it?
sudo firewall-cmd --list-all            # RHEL
sudo ufw status verbose                 # Ubuntu
sudo nft list ruleset | grep 443

# 4. Can an outside machine reach it?
#    from ANOTHER host:
nc -zv 192.168.1.10 443
```

Those four checks, in that order, resolve almost every "my service is unreachable" problem.

## A complete worked task

"A web server is unreachable on port 8080. Diagnose it."

```bash
# 1. Is the service running?
systemctl is-active myapp

# 2. Is it listening, and on what address?
sudo ss -tulpn | grep 8080
#   tcp LISTEN 127.0.0.1:8080 ... users:(("myapp",pid=2311,fd=6))
#   ^^^ THERE is the fault: bound to loopback only

# 3. Confirm locally
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/
#   200
curl -sS -m3 -o /dev/null -w '%{http_code}\n' http://192.168.1.10:8080/
#   curl: (7) Failed to connect

# 4. Fix: bind to all addresses in the application's own config, then
sudo systemctl restart myapp
sudo ss -tulpn | grep 8080
#   tcp LISTEN 0.0.0.0:8080

# 5. Now open the firewall
sudo firewall-cmd --add-port=8080/tcp --permanent && sudo firewall-cmd --reload

# 6. Verify from another host
nc -zv 192.168.1.10 8080
```

**Note the order.** The firewall was changed last, and only after proving the service was reachable locally. Opening a port for a service bound to loopback achieves nothing.

## Exam traps

1. **Opening the firewall for a service bound to `127.0.0.1`.**
2. **Using `netstat`** on a box that does not have `net-tools`.
3. **Forgetting `-p`** on `ss`, so you cannot see which process owns the port.
4. **Forgetting `sudo`** — without it, `ss -p` hides other users' processes.
5. **Testing from the server itself**, which bypasses the firewall entirely.
6. **Forgetting UDP.** DNS, NTP and DHCP need `-u` and UDP firewall rules.
7. **Assuming a privileged port "just works"** for a non-root service.
