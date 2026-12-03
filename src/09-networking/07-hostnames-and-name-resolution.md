# Hostnames and name resolution

"Configure hostname resolution" is a named RHCSA objective and appears in LFCS. The whole topic is about one question: **when a program asks for `server.example.com`, who answers, and in what order?**

## Hostname concepts

| Term | Meaning |
| --- | --- |
| **Hostname** | the short name of the machine: `web01` |
| **Domain** | the DNS suffix: `example.com` |
| **FQDN** | fully qualified domain name: `web01.example.com` |
| **Static hostname** | what you configured; survives reboots |
| **Transient hostname** | set by DHCP or the kernel at runtime |
| **Pretty hostname** | a free-form label: `Alice's Laptop` |

```bash
hostnamectl                        # all three, plus machine ID and OS
hostnamectl status
hostname                           # short name
hostname -f                        # FQDN  -- requires working resolution
hostname -I                        # all IP addresses
cat /etc/hostname

# Set it, persistently, on any systemd distro
sudo hostnamectl set-hostname web01.example.com
sudo hostnamectl set-hostname "Build Server" --pretty
sudo hostnamectl set-hostname web01 --static
```

**`hostnamectl set-hostname` is identical on RHEL and Debian**, which is rare and worth remembering. It writes `/etc/hostname` and updates the running kernel in one step. The old `hostname web01` command changes only the running value and is lost at reboot.

After changing the hostname, add it to `/etc/hosts` or `hostname -f` will fail:

```bash
sudo hostnamectl set-hostname web01.example.com
echo '192.168.1.10  web01.example.com web01' | sudo tee -a /etc/hosts
hostname -f
#   web01.example.com
```

## The resolution order: `/etc/nsswitch.conf`

This file decides **which source is consulted, in which order**, for every kind of lookup — not just hosts, but users, groups and more.

```bash
grep ^hosts /etc/nsswitch.conf
#   hosts: files dns myhostname
```

| Source | Means |
| --- | --- |
| `files` | `/etc/hosts` |
| `dns` | the servers in `/etc/resolv.conf` |
| `myhostname` | systemd's built-in answer for the local hostname and `localhost` |
| `resolve` | ask `systemd-resolved` over D-Bus |
| `mdns4_minimal` | multicast DNS (`.local` names, Avahi) |

**`files` comes before `dns`, so `/etc/hosts` always wins.** That is both the fix and the trap: an old entry in `/etc/hosts` silently overrides correct DNS, and no amount of `dig` will show it, because `dig` ignores `/etc/hosts` entirely.

```bash
# dig asks DNS directly - it does NOT follow nsswitch
dig +short web01.example.com

# getent DOES follow nsswitch - this is what your applications see
getent hosts web01.example.com
getent ahosts web01.example.com      # both IPv4 and IPv6, with the order used
```

**When `dig` and `ping` disagree, use `getent hosts`.** `getent` is the only tool that reproduces what a normal program actually experiences.

## `/etc/hosts`

```
127.0.0.1       localhost localhost.localdomain
::1             localhost localhost.localdomain
192.168.1.10    web01.example.com web01
192.168.1.11    db01.example.com db01
```

Format: **address, then FQDN, then any short aliases**, whitespace separated.

```bash
sudo vim /etc/hosts
getent hosts db01                    # verify immediately; no service to restart
```

There is no daemon and no cache — edits take effect on the next lookup. Use it for a handful of fixed entries, a lab, or to pin a name during a migration. Do not build infrastructure on it.

## `/etc/resolv.conf`

```
search example.com lab.local
nameserver 192.168.1.1
nameserver 1.1.1.1
options timeout:2 attempts:2 rotate
```

| Directive | Meaning |
| --- | --- |
| `nameserver` | a DNS server to query; **maximum of three are used** |
| `search` | domains to append to short names |
| `domain` | a single search domain (obsolete; use `search`) |
| `options timeout:N` | seconds before trying the next server (default 5) |
| `options attempts:N` | tries per server (default 2) |
| `options rotate` | round-robin rather than always first |
| `options ndots:N` | how many dots before a name is tried as absolute |

With `search example.com`, typing `ping web01` tries `web01.example.com` first.

**You almost never edit `/etc/resolv.conf` directly on a modern system.** Something regenerates it:

```bash
ls -l /etc/resolv.conf
#   lrwxrwxrwx. 1 root root 39 ... /etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf
```

| If it is managed by | Set DNS with |
| --- | --- |
| NetworkManager (RHEL) | `nmcli con mod <con> ipv4.dns "1.1.1.1"` then `con up` |
| netplan (Ubuntu) | `nameservers:` in the YAML, then `netplan apply` |
| systemd-resolved | `/etc/systemd/resolved.conf`, then restart |
| ifupdown (Debian) | `dns-nameservers` in `/etc/network/interfaces` |
| nothing | edit it directly — check with `ls -l` first |

```bash
# Tell NetworkManager to stop managing resolv.conf (RHEL)
sudo tee /etc/NetworkManager/conf.d/90-dns-none.conf >/dev/null <<'EOF'
[main]
dns=none
EOF
sudo systemctl reload NetworkManager
# now /etc/resolv.conf is yours to edit
```

## systemd-resolved

Default on Ubuntu and on Fedora; available but usually not the resolver of record on RHEL.

```bash
systemctl status systemd-resolved
resolvectl status                    # per-interface DNS servers and domains
resolvectl status enp0s3
resolvectl query example.com
resolvectl statistics
sudo resolvectl flush-caches         # clear the DNS cache
resolvectl dns                       # which servers are in use
resolvectl domain

# Set DNS for one interface at runtime
sudo resolvectl dns enp0s3 1.1.1.1 8.8.8.8
sudo resolvectl domain enp0s3 example.com
```

```ini
# /etc/systemd/resolved.conf  -- persistent
[Resolve]
DNS=1.1.1.1 8.8.8.8
FallbackDNS=9.9.9.9
Domains=example.com
DNSSEC=allow-downgrade
DNSStubListener=yes
```

```bash
sudo systemctl restart systemd-resolved
resolvectl status
```

**`systemd-resolved` caches.** If a DNS record changed and the machine still has the old answer, `resolvectl flush-caches` is the fix — and the reason "it works from `dig` but not from the application" happens, since `dig` bypasses the cache by talking to the server directly.

The `127.0.0.53` address you see in `/etc/resolv.conf` on Ubuntu is the resolved stub listener, not a real DNS server. `resolvectl status` shows the real upstream servers behind it.

## A complete worked task

"Set the hostname to `web01.lab.local`. Make `db01.lab.local` resolve to `192.168.122.20` without DNS. Set the DNS servers to `192.168.122.1` and `1.1.1.1`, persistently, on RHEL."

```bash
# 1. Hostname
sudo hostnamectl set-hostname web01.lab.local
hostnamectl | head -3

# 2. Local resolution for db01
echo '192.168.122.20  db01.lab.local db01' | sudo tee -a /etc/hosts
getent hosts db01
#   192.168.122.20  db01.lab.local db01

# 3. DNS, the NetworkManager way
sudo nmcli connection modify enp0s3 ipv4.dns "192.168.122.1 1.1.1.1"
sudo nmcli connection modify enp0s3 ipv4.dns-search lab.local
sudo nmcli connection up enp0s3

# 4. Verify all three
hostname -f
cat /etc/resolv.conf
getent hosts db01 && getent hosts google.com
```

## Troubleshooting resolution

```bash
# Does DNS work at all, bypassing everything local?
dig @1.1.1.1 example.com +short

# Does the configured resolver work?
dig example.com +short

# What does the system actually do?
getent hosts example.com

# What is the configuration?
cat /etc/resolv.conf
grep ^hosts /etc/nsswitch.conf
grep -v '^#' /etc/hosts | grep -v '^$'
resolvectl status
```

| Symptom | Cause |
| --- | --- |
| `ping IP` works, `ping name` fails | DNS — check `/etc/resolv.conf` |
| `dig` works, applications fail | `/etc/hosts` override, or nsswitch order |
| Wrong address returned | stale `/etc/hosts` entry, or a cached record |
| Resolution works then stops | `/etc/resolv.conf` regenerated by NM or netplan |
| `hostname -f` returns the short name | no matching line in `/etc/hosts` |
| Slow lookups, then success | first `nameserver` is unreachable; lower `timeout` |

**"Everything takes exactly five seconds then works" means the first nameserver is dead.** The resolver times out and falls through to the second. Remove the dead one rather than lowering the timeout.

## Exam traps

1. **Editing `/etc/resolv.conf`** on a system where NetworkManager or netplan rewrites it.
2. **Forgetting `/etc/hosts`** after setting a hostname, so `hostname -f` fails.
3. **Using `dig` to verify** a task about resolution — use `getent hosts`.
4. **Putting the short name before the FQDN** in `/etc/hosts`; the FQDN comes first.
5. **Listing more than three nameservers** — only the first three are used.
6. **Not flushing the resolved cache** after a record change.
7. **Using `hostname web01`** instead of `hostnamectl set-hostname`.
