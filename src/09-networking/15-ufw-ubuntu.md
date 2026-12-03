# ufw (Ubuntu)

`ufw` — "Uncomplicated Firewall" — is Ubuntu's front end to iptables/nftables. It is simpler than firewalld and has no concept of zones: there is one rule list, evaluated top to bottom.

## firewalld versus ufw at a glance

|  | firewalld (RHEL) | ufw (Ubuntu) |
| --- | --- | --- |
| Model | zones | a single ordered rule list |
| Default | enabled, `public` zone | **installed but disabled** |
| Persistence | `--permanent` + `--reload` | **automatic** — every rule persists |
| Reload needed | yes | no |
| Service names | `--add-service=http` | `ufw allow http` |
| Rule order | zones, then rich rules | explicit, by number |

**ufw rules are persistent the moment you add them.** There is no `--permanent` flag and no reload step — the opposite of firewalld, and the most common mistake when moving between the two families.

## Getting started

```bash
sudo apt install -y ufw                # usually present already
sudo ufw status
#   Status: inactive                   <- the default on Ubuntu Server

# ALWAYS allow SSH before enabling, on a remote machine
sudo ufw allow OpenSSH
sudo ufw enable
#   Command may disrupt existing ssh connections. Proceed (y|n)? y

sudo ufw status verbose
sudo ufw status numbered               # needed for deleting by number
sudo ufw disable
```

**`sudo ufw enable` without allowing SSH first will lock you out of a remote server.** The prompt warns you; the warning is real.

## Default policies

```bash
sudo ufw default deny incoming         # the sane baseline
sudo ufw default allow outgoing
sudo ufw default deny forward          # unless this box is a router
sudo ufw status verbose
#   Default: deny (incoming), allow (outgoing), disabled (routed)
```

## Allowing traffic

```bash
# By application profile - ufw reads /etc/ufw/applications.d/
sudo ufw app list
#   Apache, Apache Full, Apache Secure, Nginx Full, OpenSSH, ...
sudo ufw app info 'Nginx Full'
sudo ufw allow 'Nginx Full'
sudo ufw allow OpenSSH

# By service name from /etc/services
sudo ufw allow http
sudo ufw allow https
sudo ufw allow ssh

# By port
sudo ufw allow 8080
sudo ufw allow 8080/tcp
sudo ufw allow 53/udp
sudo ufw allow 5000:5100/tcp           # a range

# From a specific source
sudo ufw allow from 192.168.1.0/24
sudo ufw allow from 192.168.1.0/24 to any port 22
sudo ufw allow from 192.168.1.0/24 to any port 3306 proto tcp
sudo ufw allow from 10.0.0.5 to any port 5432 proto tcp comment 'app server'

# On a specific interface
sudo ufw allow in on enp0s8 to any port 3306
```

## Denying and limiting

```bash
sudo ufw deny 23                       # drop silently
sudo ufw reject 23                     # reply with ICMP unreachable
sudo ufw deny from 203.0.113.66
sudo ufw deny out 25                   # block outbound SMTP

# Rate limiting - 6 connections per 30 s per source
sudo ufw limit ssh
sudo ufw limit 22/tcp
```

**`ufw limit ssh` is a one-command brute-force defence** and is worth applying on any internet-facing host. It is a thin wrapper around the netfilter `recent` module.

## Rule order and insertion

ufw evaluates top to bottom and stops at the first match, so order is everything.

```bash
sudo ufw status numbered
#   [ 1] 22/tcp      ALLOW IN  Anywhere
#   [ 2] 80/tcp      ALLOW IN  Anywhere
#   [ 3] Anywhere    DENY IN   203.0.113.66

# Rule 3 is useless - rules 1 and 2 already matched. Insert it first:
sudo ufw delete 3
sudo ufw insert 1 deny from 203.0.113.66

sudo ufw status numbered
```

```bash
# Deleting
sudo ufw delete 2                      # by number (numbers shift after each delete!)
sudo ufw delete allow 8080/tcp         # by the original rule text
sudo ufw reset                         # wipe everything, back to defaults
```

**Delete from the highest number downwards.** Deleting rule 2 renumbers everything below it, so a script that deletes 2 then 3 removes the wrong rule.

## Logging

```bash
sudo ufw logging on
sudo ufw logging medium                # off | low | medium | high | full
sudo tail -f /var/log/ufw.log
sudo journalctl -k -f | grep -i '\[UFW'
#   [UFW BLOCK] IN=enp0s3 OUT= SRC=203.0.113.66 DST=192.168.1.10 PROTO=TCP DPT=23
```

`[UFW BLOCK]` lines are the direct answer to "what is being dropped".

## IPv6

```bash
grep IPV6 /etc/default/ufw
#   IPV6=yes                           <- the default; keep it

sudo ufw allow 80                      # applies to BOTH v4 and v6
sudo ufw allow from 2001:db8::/32 to any port 22
sudo ufw status | grep v6
```

A plain `ufw allow` covers both families; `ufw status` shows a separate `(v6)` line for each.

## A complete worked task

"Ubuntu server: allow SSH only from `192.168.1.0/24` with rate limiting, allow HTTP and HTTPS from anywhere, block everything else inbound, and log blocks."

```bash
# 1. Defaults
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. SSH, restricted and rate limited - BEFORE enabling
sudo ufw limit from 192.168.1.0/24 to any port 22 proto tcp comment 'admin net'

# 3. Web
sudo ufw allow 80/tcp comment 'http'
sudo ufw allow 443/tcp comment 'https'

# 4. Logging
sudo ufw logging medium

# 5. Enable
sudo ufw enable

# 6. Verify
sudo ufw status verbose
#   Status: active
#   Default: deny (incoming), allow (outgoing), disabled (routed)
#   To                 Action      From
#   22/tcp             LIMIT IN    192.168.1.0/24   # admin net
#   80/tcp             ALLOW IN    Anywhere         # http
#   443/tcp            ALLOW IN    Anywhere         # https

# 7. Prove it from another host
nc -zv server 80           # open
nc -zv server 22           # open from 192.168.1.x, times out elsewhere
nc -zv server 3306         # times out
sudo tail -5 /var/log/ufw.log
```

## Troubleshooting

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo iptables -L -n -v | head -40      # what ufw actually generated
sudo nft list ruleset | grep -i ufw
sudo tail -50 /var/log/ufw.log
grep -v '^#' /etc/default/ufw | grep -v '^$'
sudo ufw show raw
sudo ufw show added                    # rules as commands, before enabling
```

| Symptom | Cause |
| --- | --- |
| Rules listed but not enforced | `ufw` is `inactive` — run `ufw enable` |
| A deny rule has no effect | an allow rule above it matched first |
| Locked out after enabling | SSH was not allowed first |
| Forwarded traffic dropped | `DEFAULT_FORWARD_POLICY="DROP"` in `/etc/default/ufw` |
| Rules gone after a reset | `ufw reset` wipes everything |
| Service allowed but unreachable | bound to `127.0.0.1`, or AppArmor |

## Exam traps

1. **Enabling ufw before allowing SSH** on a remote host.
2. **Adding a deny rule below an allow rule** that already matches.
3. **Looking for a `--permanent` flag** — ufw has none and needs none.
4. **Deleting rules by number from the top**, shifting the rest.
5. **Forgetting `ufw enable`** entirely — rules exist but do nothing.
6. **Forgetting `DEFAULT_FORWARD_POLICY`** when the box routes traffic.
7. **Assuming ufw exists on RHEL.** It does not; that is firewalld.
