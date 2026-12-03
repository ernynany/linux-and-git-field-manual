# DNS concepts and lookup tools

## How a lookup actually works

When your machine resolves `www.example.com`, it asks its **recursive resolver** (the server in `/etc/resolv.conf`). That resolver walks the hierarchy on your behalf:

1. Ask a **root** server: "who handles `.com`?"
2. Ask the **`.com` TLD** server: "who handles `example.com`?"
3. Ask `example.com`'s **authoritative** server: "what is `www.example.com`?"
4. Cache the answer for its **TTL** and return it.

| Term | Meaning |
| --- | --- |
| **Recursive resolver** | does the walking for you; what you point clients at |
| **Authoritative server** | holds the real records for a zone |
| **Zone** | a domain and the records you are responsible for |
| **TTL** | how many seconds an answer may be cached |
| **Delegation** | a parent zone pointing at a child's nameservers |
| **Glue record** | the A record for a nameserver inside the zone it serves |
| **NXDOMAIN** | the name does not exist |
| **SERVFAIL** | the server tried and failed — often DNSSEC or a broken upstream |
| **Negative caching** | "does not exist" is cached too |

**TTL explains most "I changed DNS and nothing happened" reports.** If the old record had a TTL of 86400, resolvers worldwide may serve it for another day. Lower the TTL *before* you plan a change, not during it.

## Record types you must know

| Type | Holds | Example |
| --- | --- | --- |
| **A** | an IPv4 address | `www → 93.184.216.34` |
| **AAAA** | an IPv6 address | `www → 2606:2800:220:1:...` |
| **CNAME** | an alias to another name | `www → example.com.` |
| **MX** | mail servers, with priority | `10 mail.example.com.` |
| **NS** | the zone's nameservers | `ns1.example.com.` |
| **PTR** | reverse: address → name | `34.216.184.93.in-addr.arpa` |
| **TXT** | arbitrary text; SPF, DKIM, verification | `"v=spf1 -all"` |
| **SRV** | service location and port | `_ldap._tcp` |
| **SOA** | zone metadata: serial, refresh, expiry |  |
| **CAA** | which CAs may issue certificates |  |

**A CNAME cannot coexist with other records at the same name**, which is why you cannot put a CNAME at the zone apex (`example.com` itself needs SOA and NS records there).

The trailing dot matters: `example.com.` is absolute; `example.com` inside a zone file gets the zone name appended, producing `example.com.example.com`.

## `dig` — the tool to learn

```bash
# RHEL
sudo dnf install -y bind-utils
# Debian/Ubuntu
sudo apt install -y dnsutils
```

```bash
dig example.com                      # full output
dig example.com +short               # just the answer   <- use this constantly
dig example.com A +short
dig example.com AAAA +short
dig example.com MX +short
dig example.com NS +short
dig example.com TXT +short
dig example.com SOA
dig example.com ANY

# Ask a SPECIFIC server - bypasses your local config entirely
dig @1.1.1.1 example.com +short
dig @192.168.1.1 internal.lab.local +short

# Reverse lookup
dig -x 93.184.216.34 +short

# Trace the full delegation path from the root
dig example.com +trace

# Useful modifiers
dig example.com +noall +answer       # answer section only
dig example.com +nocmd +noall +answer +ttlid
dig example.com +dnssec              # show DNSSEC records
dig example.com +tcp                 # force TCP
dig +norecurse @ns1.example.com example.com    # ask authoritatively
```

Reading the important parts of full `dig` output:

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; ANSWER SECTION:
example.com.    3600    IN    A    93.184.216.34
;; Query time: 23 msec
;; SERVER: 192.168.1.1#53(192.168.1.1)
```

| Field | Tells you |
| --- | --- |
| `status: NOERROR` | success; `NXDOMAIN` = no such name; `SERVFAIL` = broken |
| `3600` | the TTL remaining |
| `SERVER:` | **which resolver answered** — check this when results surprise you |
| `Query time` | how slow the resolver is |

**`dig +trace` is the diagnostic for "the record is right but nobody sees it".** It walks from the root and shows exactly where the delegation breaks.

## The other lookup tools

```bash
host example.com                     # concise, human-friendly
host -t MX example.com
host 93.184.216.34                   # reverse

nslookup example.com                 # interactive-capable; fine, but dig is better
nslookup example.com 1.1.1.1

resolvectl query example.com         # goes through systemd-resolved, honours cache
resolvectl --type=MX query example.com

getent hosts example.com             # what APPLICATIONS see - nsswitch order
getent ahosts example.com

# No tools installed? Python is
python3 -c "import socket; print(socket.gethostbyname('example.com'))"
python3 -c "import socket; print(socket.getaddrinfo('example.com', 443))"
```

| Tool | Consults `/etc/hosts`? | Consults the resolved cache? |
| --- | --- | --- |
| `dig`, `host`, `nslookup` | **no** | **no** — talks to the server directly |
| `resolvectl query` | yes | yes |
| `getent hosts` | **yes** | yes |
| `ping`, `curl`, any program | yes | yes |

This table is the whole reason DNS troubleshooting confuses people. Keep it.

## Running a caching resolver

Useful in a lab, and `dnsmasq` is a common LFCS appearance.

```bash
# dnsmasq - lightweight caching resolver + DHCP
sudo dnf install -y dnsmasq          # RHEL
sudo apt install -y dnsmasq          # Debian/Ubuntu

sudo tee /etc/dnsmasq.d/lab.conf >/dev/null <<'EOF'
domain-needed
bogus-priv
server=1.1.1.1
server=8.8.8.8
local=/lab.local/
address=/web01.lab.local/192.168.122.50
cache-size=1000
listen-address=127.0.0.1,192.168.122.1
EOF

sudo systemctl enable --now dnsmasq
dig @127.0.0.1 web01.lab.local +short
#   192.168.122.50

# Open the firewall if serving others
sudo firewall-cmd --add-service=dns --permanent && sudo firewall-cmd --reload
```

For a full authoritative server, BIND is the standard:

```bash
sudo dnf install -y bind bind-utils           # RHEL
sudo apt install -y bind9 bind9-utils         # Debian/Ubuntu
sudo systemctl enable --now named             # RHEL
sudo systemctl enable --now named             # Debian 12+ (was bind9)

sudo named-checkconf                          # validate named.conf
sudo named-checkzone example.com /var/named/example.com.zone
sudo rndc reload
```

**`named-checkconf` and `named-checkzone` before every reload.** BIND refuses to load a broken zone and keeps serving the old one, which looks like "my change did nothing".

## A complete worked task

"Find which mail servers handle `example.com`, confirm the answer comes from an authoritative server, and check the TTL."

```bash
# 1. The answer from your resolver
dig example.com MX +short

# 2. Who is authoritative?
dig example.com NS +short
#   a.iana-servers.net.
#   b.iana-servers.net.

# 3. Ask one of them directly, without recursion
dig @a.iana-servers.net example.com MX +noall +answer

# 4. TTL and which server answered
dig example.com MX | grep -E 'ANSWER SECTION' -A3
dig example.com MX | grep SERVER
```

## Troubleshooting

| Symptom | Next step |
| --- | --- |
| `NXDOMAIN` | the name genuinely does not exist; check spelling and the zone |
| `SERVFAIL` | resolver problem — try `dig @1.1.1.1`; often DNSSEC |
| `connection timed out; no servers could be reached` | the resolver is unreachable; firewall or wrong IP |
| Right answer from `dig`, wrong from `ping` | `/etc/hosts` or the local cache |
| Stale answer | TTL not expired, or `resolvectl flush-caches` needed |
| Works for external, fails for internal names | `search` domain missing, or split-horizon DNS |
| Slow but eventually works | first nameserver dead |

```bash
# The four-command triage
dig @1.1.1.1 example.com +short      # is DNS reachable at all?
dig example.com +short               # does my resolver work?
getent hosts example.com             # does the system agree?
cat /etc/resolv.conf                 # what is configured?
```

## Exam traps

1. **Verifying with `dig` when the task is about system resolution.** Use `getent hosts`.
2. **Forgetting the trailing dot** in zone files.
3. **Putting a CNAME at the zone apex.**
4. **Not reloading or checking the zone** after editing it.
5. **Ignoring the TTL** and expecting an instant change.
6. **Blocking port 53** on the firewall of a machine serving DNS — both TCP and UDP.
7. **Assuming `dig` is installed.** It is in `bind-utils` (RHEL) or `dnsutils` (Debian).
