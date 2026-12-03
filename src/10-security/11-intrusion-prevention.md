# Intrusion prevention

## What actually stops brute force

| Measure | Stops | Cost |
| --- | --- | --- |
| **Key-only SSH** | **everything password-based — the real fix** | key management |
| `ufw limit` / firewalld rich rule | high-rate attempts from one source | trivial |
| fail2ban | repeated failures from one source, across services | a daemon to run |
| `pam_faillock` | repeated failures **per account** | can be used to lock people out deliberately |
| Non-standard SSH port | automated scanners only | nothing real; do not rely on it |
| Source-restricted firewall | **everything from outside your networks** | needs a bastion |

**Disabling password authentication for SSH removes the entire attack.** Everything else in this section is for the services where you cannot do that.

```bash
# The single most effective line in this chapter
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 20
EOF
sudo sshd -t && sudo systemctl reload sshd
sudo sshd -T | grep -iE 'passwordauth|permitroot|maxauth'
```

See the Networking chapter's OpenSSH section for the full treatment, including key deployment, `sshd -T`, and the drop-in ordering trap.

## Firewall rate limiting

The cheapest defence, with no extra daemon.

```bash
# Ubuntu - one command
sudo ufw limit 22/tcp
sudo ufw status verbose | grep 22
#   22/tcp   LIMIT IN   Anywhere

# RHEL - a rich rule
sudo firewall-cmd --permanent --add-rich-rule=\
'rule service name="ssh" limit value="5/m" accept'
sudo firewall-cmd --reload

# RHEL - restrict by source instead, which is better still
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-rich-rule=\
'rule family="ipv4" source address="10.0.0.0/8" service name="ssh" accept'
sudo firewall-cmd --reload

# nftables, with a self-expiring set
sudo nft add table inet filter
sudo nft 'add set inet filter ssh_flood { type ipv4_addr; flags dynamic,timeout; timeout 10m; }'
sudo nft 'add rule inet filter input tcp dport 22 ct state new \
  add @ssh_flood { ip saddr limit rate over 5/minute } drop'
```

**`ufw limit` allows six connections per thirty seconds per source**, then drops. It stops automated scanning without any configuration and without a daemon.

## fail2ban

fail2ban watches log files, matches failure patterns, and adds temporary firewall bans.

```bash
sudo dnf install -y epel-release && sudo dnf install -y fail2ban   # RHEL
sudo apt install -y fail2ban                                       # Debian/Ubuntu

sudo systemctl enable --now fail2ban
sudo fail2ban-client status
#   Status
#   |- Number of jail:  1
#   `- Jail list:   sshd
```

**Never edit `/etc/fail2ban/jail.conf`.** It is replaced by package updates. Put your configuration in `jail.local` or `jail.d/`.

```bash
sudo tee /etc/fail2ban/jail.local >/dev/null <<'EOF'
[DEFAULT]
# Never ban these
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8 192.168.0.0/16

bantime  = 1h
findtime = 10m
maxretry = 5
bantime.increment = true          # each repeat offence bans for longer
bantime.factor = 2
bantime.maxtime = 1w

# RHEL uses firewalld; Debian/Ubuntu commonly nftables or iptables
banaction = firewallcmd-rich-rules
banaction_allports = firewallcmd-rich-rules
backend = systemd

destemail = security@example.com
sender = fail2ban@example.com
action = %(action_mwl)s           # ban + email with the log lines

[sshd]
enabled = true
port = ssh
maxretry = 3
bantime = 2h

[sshd-ddos]
enabled = false

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log

[nginx-botsearch]
enabled = true
port = http,https
logpath = /var/log/nginx/access.log
maxretry = 2

[postfix]
enabled = false
EOF

sudo systemctl restart fail2ban
```

**`ignoreip` with your own networks in it, first.** The most common fail2ban incident is an administrator banning their own office range during a bad-password morning.

**`bantime.increment = true` is worth enabling.** A first offence gets an hour; a persistent scanner is eventually banned for a week, without you tuning anything.

```bash
# Operating it
sudo fail2ban-client status
sudo fail2ban-client status sshd
#   Status for the jail: sshd
#   |- Filter
#   |  |- Currently failed: 2
#   |  |- Total failed:     1847
#   |  `- Journal matches:  _SYSTEMD_UNIT=sshd.service
#   `- Actions
#      |- Currently banned: 7
#      |- Total banned:     213
#      `- Banned IP list:   203.0.113.5 198.51.100.22 ...

sudo fail2ban-client set sshd unbanip 203.0.113.5
sudo fail2ban-client set sshd banip 203.0.113.99
sudo fail2ban-client unban --all
sudo fail2ban-client reload
sudo fail2ban-client reload sshd
sudo fail2ban-client get sshd bantime

# Test a filter against a log WITHOUT banning anything
sudo fail2ban-regex /var/log/secure /etc/fail2ban/filter.d/sshd.conf
sudo fail2ban-regex systemd-journal /etc/fail2ban/filter.d/sshd.conf
#   Results
#   |- Matched line(s): 1847
#   `- Missed line(s):  12
```

**`fail2ban-regex` before enabling any custom filter.** A filter that matches nothing silently protects nothing, and a filter that matches too much bans your users.

```bash
# A custom jail for an application
sudo tee /etc/fail2ban/filter.d/myapp.conf >/dev/null <<'EOF'
[Definition]
failregex = ^.*authentication failed for user .* from <HOST>.*$
ignoreregex =
EOF

sudo tee /etc/fail2ban/jail.d/myapp.conf >/dev/null <<'EOF'
[myapp]
enabled = true
port = 8080
logpath = /var/log/myapp/auth.log
maxretry = 5
findtime = 5m
bantime = 1h
EOF

sudo fail2ban-regex /var/log/myapp/auth.log /etc/fail2ban/filter.d/myapp.conf
sudo fail2ban-client reload
```

`<HOST>` is fail2ban's placeholder for the address to ban; the filter must capture it.

## Account lockout with `pam_faillock`

fail2ban bans by **source address**; `pam_faillock` locks by **account**. They solve different halves of the problem, and running both is normal.

|  | fail2ban | pam\_faillock |
| --- | --- | --- |
| Blocks | an IP address | a **user account** |
| Works across | every service with a log | every PAM service |
| Stops | one attacker from many attempts | **distributed** guessing at one account |
| Risk | banning your own address | **locking out a real user** |

The full configuration is in the PAM section. The essentials:

```bash
sudo authselect enable-feature with-faillock && sudo authselect apply-changes
sudo faillock                                  # who is locked out
sudo faillock --user alice --reset             # release them
```

**A distributed attack defeats fail2ban and is caught by faillock.** Ten thousand addresses each trying once never trips a per-source threshold, but they all target the same handful of usernames.

## Other hardening worth doing

```bash
# Disable unused services - the simplest reduction in attack surface
systemctl list-units --type=service --state=running
sudo systemctl disable --now cups avahi-daemon rpcbind 2>/dev/null

# Legal banner, which matters in some jurisdictions
sudo tee /etc/issue.net >/dev/null <<'EOF'
Authorised access only. All activity is monitored and logged.
EOF
echo 'Banner /etc/issue.net' | sudo tee /etc/ssh/sshd_config.d/20-banner.conf
sudo systemctl reload sshd

# Idle session timeout
echo 'readonly TMOUT=900; export TMOUT' | sudo tee /etc/profile.d/timeout.sh
# and for SSH specifically:
sudo tee /etc/ssh/sshd_config.d/30-idle.conf >/dev/null <<'EOF'
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

# Restrict su to wheel
echo 'auth required pam_wheel.so use_uid' | sudo tee -a /etc/pam.d/su

# Restrict at and cron
sudo bash -c 'echo root > /etc/cron.allow; chmod 600 /etc/cron.allow'
sudo bash -c 'echo root > /etc/at.allow;   chmod 600 /etc/at.allow'

# Kernel hardening
sudo tee /etc/sysctl.d/99-hardening.conf >/dev/null <<'EOF'
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
net.ipv6.conf.all.accept_redirects = 0
kernel.randomize_va_space = 2
kernel.dmesg_restrict = 1
kernel.kptr_restrict = 2
fs.suid_dumpable = 0
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
EOF
sudo sysctl --system
```

**`TMOUT` set `readonly` cannot be unset by the user.** Without `readonly`, anyone can type `unset TMOUT` and stay logged in forever.

## Watching for attempts

```bash
# Failed SSH logins, by source
sudo journalctl -u sshd --since today | grep -i 'failed password' | \
  awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head

# Failed logins, by account
sudo journalctl -u sshd --since today | grep -i 'failed password' | \
  awk '{for(i=1;i<=NF;i++) if($i=="for") print $(i+1)}' | sort | uniq -c | sort -rn

# Invalid usernames - pure scanning
sudo journalctl -u sshd --since today | grep -ci 'invalid user'

# Successful logins today - the list to actually read
sudo journalctl -u sshd --since today | grep -i 'accepted'
last -a | head -20
lastb | head -20                     # FAILED login attempts
lastlog | awk '$2 != "**Never"'      # who has ever logged in

# Who is on the box right now
w
who -a
```

**`lastb` is the one people forget.** It reads `/var/log/btmp` and shows failed logins, which `last` does not.

```bash
# A daily digest, by timer
sudo tee /usr/local/bin/auth-digest.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
printf '=== Failed SSH, by source (24h) ===\n'
journalctl -u sshd --since "24 hours ago" | grep -i 'failed password' |
  awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head -20
printf '\n=== Successful logins (24h) ===\n'
journalctl -u sshd --since "24 hours ago" | grep -i accepted
printf '\n=== sudo use (24h) ===\n'
journalctl -t sudo --since "24 hours ago" | grep -v 'NOT in sudoers' | tail -30
printf '\n=== sudo DENIED (24h) ===\n'
journalctl -t sudo --since "24 hours ago" | grep 'NOT in sudoers' || echo none
printf '\n=== Currently banned ===\n'
fail2ban-client status sshd 2>/dev/null | grep 'Banned IP' || echo "fail2ban not running"
EOF
sudo chmod +x /usr/local/bin/auth-digest.sh
```

## A complete worked task

"Harden SSH on an internet-facing host: keys only, no root, rate limited, fail2ban, and prove each part."

```bash
# 1. Keys must work BEFORE anything else
ssh-copy-id admin@server
ssh -o PasswordAuthentication=no admin@server 'echo KEY AUTH OK'

# 2. Harden sshd - keep your current session open
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 20
AllowGroups sshusers
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
EOF

sudo groupadd -f sshusers && sudo usermod -aG sshusers admin
sudo sshd -t && sudo systemctl reload sshd
sudo sshd -T | grep -iE 'permitroot|passwordauth|allowgroups|maxauth'

# 3. Firewall rate limiting
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-rich-rule=\
'rule service name="ssh" limit value="6/m" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

# 4. fail2ban
sudo dnf install -y epel-release && sudo dnf install -y fail2ban
sudo tee /etc/fail2ban/jail.local >/dev/null <<'EOF'
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8
bantime = 2h
findtime = 10m
maxretry = 3
bantime.increment = true
backend = systemd
banaction = firewallcmd-rich-rules

[sshd]
enabled = true
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd

# 5. Account lockout as well
sudo authselect enable-feature with-faillock
sudo authselect apply-changes

# 6. VERIFY each control, from another machine
ssh -o PreferredAuthentications=password admin@server    # must be refused
ssh root@server                                          # must be refused
ssh guest@server                                         # not in sshusers: refused
ssh admin@server 'echo still works'                      # must succeed

# 7. Confirm fail2ban actually bans (from a throwaway address)
for i in $(seq 5); do ssh -o PasswordAuthentication=yes \
  -o PubkeyAuthentication=no baduser@server 2>/dev/null; done
sudo fail2ban-client status sshd | grep Banned
```

Step 6 tests each control by trying to break it. Testing only that your own login still works proves nothing about whether anything was actually tightened.

## Troubleshooting

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo journalctl -u fail2ban -n 50
sudo fail2ban-regex systemd-journal /etc/fail2ban/filter.d/sshd.conf
sudo tail -f /var/log/fail2ban.log
sudo firewall-cmd --list-rich-rules
sudo nft list ruleset | grep -i f2b
```

| Symptom | Cause |
| --- | --- |
| fail2ban starts but bans nothing | wrong `logpath`, or `backend` should be `systemd` |
| `Failed to execute ban jail 'sshd'` | wrong `banaction` for the firewall in use |
| Banned yourself | add your range to `ignoreip`; unban from the console |
| Bans vanish after restart | normal unless `dbpurgeage` keeps them |
| Jail disabled after an update | configuration was in `jail.conf`, not `jail.local` |
| A real user is locked out | `faillock --user X --reset` |

**On RHEL with systemd journald and no `/var/log/secure`, set `backend = systemd`.** fail2ban reading a file that does not exist starts cleanly and does nothing.

## Exam traps

1. **Editing `jail.conf` instead of `jail.local`.**
2. **No `ignoreip`**, then banning your own address.
3. **Wrong `backend`**, so no log lines are ever matched.
4. **Wrong `banaction`** for firewalld versus nftables.
5. **Not running `fail2ban-regex`** on a custom filter.
6. **Relying on a non-standard port** as a security measure.
7. **Disabling password auth before proving keys work.**
8. **Confusing fail2ban (per source) with faillock (per account).**
