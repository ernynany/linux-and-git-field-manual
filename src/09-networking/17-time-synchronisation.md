# Time synchronisation

"Configure a system to use time services" is a named RHCSA objective and appears in LFCS. It also matters far more than its weight suggests: **Kerberos, TLS certificates, log correlation, database replication and `make` all break when clocks drift.** A five-minute skew is enough to make Active Directory authentication fail outright.

## Three clocks, not one

| Clock | What it is | Survives reboot? |
| --- | --- | --- |
| **Hardware clock (RTC)** | a battery-backed chip on the motherboard | **yes** |
| **System clock** | the kernel's time, counted since boot | no — read from the RTC at boot |
| **Network time** | what an NTP server says the real time is | n/a |

At boot the kernel reads the RTC into the system clock. A time daemon then steers the system clock towards network time, and periodically writes it back to the RTC. All your commands read the **system** clock.

```bash
timedatectl                       # the one command to start with
#   Local time: Mon 2026-12-01 14:23:11 UTC
#   Universal time: Mon 2026-12-01 14:23:11 UTC
#   RTC time: Mon 2026-12-01 14:23:10
#   Time zone: Etc/UTC (UTC, +0000)
#   System clock synchronized: yes
#   NTP service: active

sudo hwclock --show               # read the RTC directly
sudo hwclock --systohc            # write system clock -> RTC
sudo hwclock --hctosys            # write RTC -> system clock
date                              # the system clock
date -u                           # in UTC
```

**`System clock synchronized: yes` and `NTP service: active` are the two lines a grader looks for.** If either says `no`/`inactive`, the task is not complete.

## Timezones

```bash
timedatectl list-timezones
timedatectl list-timezones | grep -i london
sudo timedatectl set-timezone Europe/London
sudo timedatectl set-timezone UTC

ls -l /etc/localtime              # a symlink into /usr/share/zoneinfo
cat /etc/timezone                 # Debian/Ubuntu also keep this file
TZ='America/New_York' date        # one-off, without changing anything
```

**Run servers in UTC unless you have a specific reason not to.** It removes daylight-saving ambiguity from every log file you will ever read.

```bash
# Should the RTC hold local time? Almost always: no.
sudo timedatectl set-local-rtc 0        # RTC in UTC - correct for Linux
sudo timedatectl set-local-rtc 1        # only for dual-boot with Windows
```

## NTP concepts

| Term | Meaning |
| --- | --- |
| **NTP** | Network Time Protocol, UDP port **123** |
| **Stratum** | distance from a reference clock: stratum 0 is the atomic clock, 1 is directly attached, 2 reads from 1 |
| **Offset** | how far this machine's clock is from the server's |
| **Jitter** | variability in the measurements |
| **Drift** | the local oscillator's natural rate of error, measured and compensated |
| **Slew** | correcting gradually by speeding or slowing the clock |
| **Step** | jumping the clock to the correct time |
| **Pool** | a DNS name that returns rotating server addresses, e.g. `pool.ntp.org` |

**Slewing is safe; stepping is disruptive.** A backwards jump can confuse databases, make log timestamps go backwards and break `make`. Chrony slews small errors and only steps when the offset is large — by default only during the first few updates after startup.

## chrony — the default on both families

RHEL 8+, Fedora, and Ubuntu 23.10+ all ship **chrony**. Debian and older Ubuntu use `systemd-timesyncd` or `ntpsec`.

```bash
# RHEL
sudo dnf install -y chrony
# Debian/Ubuntu
sudo apt install -y chrony

sudo systemctl enable --now chronyd       # RHEL service name
sudo systemctl enable --now chrony        # Debian/Ubuntu service name
```

|  | RHEL family | Debian/Ubuntu |
| --- | --- | --- |
| Package | `chrony` | `chrony` |
| **Service** | **`chronyd`** | **`chrony`** |
| **Config** | **`/etc/chrony.conf`** | **`/etc/chrony/chrony.conf`** |
| Drop-ins | `/etc/chrony.d/*.conf` | `/etc/chrony/conf.d/*.conf` |

The service and config path differences are a classic distro trap.

```bash
# /etc/chrony.conf  (RHEL)   or   /etc/chrony/chrony.conf  (Debian)
pool 2.rhel.pool.ntp.org iburst
# or specific servers:
server ntp1.example.com iburst
server ntp2.example.com iburst

driftfile /var/lib/chrony/drift
makestep 1.0 3              # step (not slew) if off by >1s, in the first 3 updates
rtcsync                     # keep the RTC in step with the system clock
logdir /var/log/chrony

# To SERVE time to a local network:
allow 192.168.1.0/24
# local stratum 10          # keep serving even when we lose upstream
```

```bash
sudo systemctl restart chronyd
sudo chronyc sources
sudo chronyc tracking
```

`iburst` sends a rapid burst of initial requests so the first synchronisation happens in seconds rather than minutes. Put it on every `server`/`pool` line.

## Reading `chronyc`

```bash
chronyc sources -v                # the detailed, legended view
chronyc sources
chronyc sourcestats               # measured drift and skew per source
chronyc tracking                  # OUR clock's state
chronyc activity                  # how many sources are online/offline
chronyc ntpdata                   # raw protocol detail
```

<figure class="diagram"><svg viewBox="0 0 760 406" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;font-family:ui-sans-serif, system-ui, sans-serif"><text x="20" y="24" font-size="14" font-weight="600" fill="var(--dg-ink)">Reading the two symbols at the start of every chronyc sources line</text><text x="20" y="50" font-size="11.5" fill="var(--dg-axis)" style="font-family:ui-monospace, Menlo, monospace">^* ntp1.example.com   2   6   377   21   +143us[ +167us] +/- 12ms</text><text x="20" y="80" font-size="12" font-weight="600" fill="var(--dg-ink)">First symbol — where the time comes from</text><g><rect x="20" y="85" width="28" height="22" rx="4" fill="none" stroke="var(--dg-grid)"></rect><text x="34" y="100" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">^</text><text x="70" y="100" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Server</text><text x="200" y="100" font-size="11.5" fill="var(--dg-axis)">a normal NTP server you configured</text></g><g><rect x="20" y="113" width="28" height="22" rx="4" fill="none" stroke="var(--dg-grid)"></rect><text x="34" y="128" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">=</text><text x="70" y="128" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Peer</text><text x="200" y="128" font-size="11.5" fill="var(--dg-axis)">a symmetric peer, not a server you follow</text></g><g><rect x="20" y="141" width="28" height="22" rx="4" fill="none" stroke="var(--dg-grid)"></rect><text x="34" y="156" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">#</text><text x="70" y="156" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Local clock</text><text x="200" y="156" font-size="11.5" fill="var(--dg-axis)">hardware reference clock on this machine, such as GPS or PTP</text></g><text x="20" y="192" font-size="12" font-weight="600" fill="var(--dg-ink)">Second symbol — what chrony thinks of that source right now</text><g><rect x="20" y="197" width="28" height="22" rx="4" fill="var(--dg-c1)" fill-opacity="0.18" stroke="var(--dg-c1)"></rect><text x="34" y="212" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">*</text><text x="70" y="212" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Synced</text><text x="200" y="212" font-size="11.5" fill="var(--dg-axis)">the source the clock is currently steered by — exactly one line has this</text></g><g><rect x="20" y="225" width="28" height="22" rx="4" fill="var(--dg-c1)" fill-opacity="0.18" stroke="var(--dg-c1)"></rect><text x="34" y="240" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">+</text><text x="70" y="240" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Combined</text><text x="200" y="240" font-size="11.5" fill="var(--dg-axis)">acceptable, and blended into the final time estimate</text></g><g><rect x="20" y="253" width="28" height="22" rx="4" fill="none" stroke="var(--dg-grid)"></rect><text x="34" y="268" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">-</text><text x="70" y="268" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Excluded</text><text x="200" y="268" font-size="11.5" fill="var(--dg-axis)">reachable, but the combining algorithm left it out this round</text></g><g><rect x="20" y="281" width="28" height="22" rx="4" fill="var(--dg-warn)" fill-opacity="0.15" stroke="var(--dg-warn)"></rect><text x="34" y="296" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">?</text><text x="70" y="296" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Unreachable</text><text x="200" y="296" font-size="11.5" fill="var(--dg-axis)">no replies — firewall on UDP 123, wrong address, or the server is down</text></g><g><rect x="20" y="309" width="28" height="22" rx="4" fill="var(--dg-warn)" fill-opacity="0.15" stroke="var(--dg-warn)"></rect><text x="34" y="324" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">x</text><text x="70" y="324" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Falseticker</text><text x="200" y="324" font-size="11.5" fill="var(--dg-axis)">its time contradicts the majority — chrony has voted it out</text></g><g><rect x="20" y="337" width="28" height="22" rx="4" fill="none" stroke="var(--dg-grid)"></rect><text x="34" y="352" font-size="13" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">~</text><text x="70" y="352" font-size="12.5" font-weight="600" fill="var(--dg-ink)">Too variable</text><text x="200" y="352" font-size="11.5" fill="var(--dg-axis)">jitter too high to be trusted, often a congested or distant path</text></g><text x="20" y="388" font-size="11.5" fill="var(--dg-axis)">Healthy output: one ^* line and several ^+ lines. No ^* at all means the clock is not synchronised.</text></svg></figure>

```bash
chronyc tracking
#   Reference ID    : C0A80101 (ntp1.example.com)
#   Stratum         : 3
#   System time     : 0.000012 seconds slow of NTP time
#   Last offset     : +0.000003 seconds
#   RMS offset      : 0.000045 seconds
#   Frequency       : 12.345 ppm fast
#   Leap status     : Normal
```

| Line | What to check |
| --- | --- |
| `Reference ID` | **not `00000000`** — that means unsynchronised |
| `Stratum` | should be low; 16 means no synchronisation |
| `System time` | the current error; microseconds is healthy, seconds is not |
| `Frequency` | the measured oscillator error; stable is good |
| `Leap status` | `Normal`, or `Not synchronised` |

```bash
# Force an immediate correction (useful after a long outage)
sudo chronyc makestep
sudo chronyc -a makestep

# Add or remove a source at runtime
sudo chronyc add server ntp3.example.com iburst
sudo chronyc delete ntp3.example.com
sudo chronyc reload sources
```

## systemd-timesyncd (Debian, older Ubuntu)

A minimal SNTP client. It can only consume time, never serve it, and is less accurate than chrony — but it needs no configuration.

```bash
sudo systemctl status systemd-timesyncd
sudo timedatectl set-ntp true          # enable it
sudo timedatectl set-ntp false
timedatectl timesync-status
timedatectl show-timesync --all
```

```ini
# /etc/systemd/timesyncd.conf
[Time]
NTP=ntp1.example.com ntp2.example.com
FallbackNTP=pool.ntp.org
```

```bash
sudo systemctl restart systemd-timesyncd
timedatectl timesync-status
```

**chrony and systemd-timesyncd cannot both run.** Installing chrony on Ubuntu disables timesyncd automatically; if you install it by other means, disable timesyncd yourself.

## Setting the time by hand

```bash
sudo timedatectl set-ntp false         # must disable NTP first
sudo timedatectl set-time "2026-12-01 14:30:00"
sudo timedatectl set-time 14:30:00
sudo date -s "2026-12-01 14:30:00"
sudo hwclock --systohc
sudo timedatectl set-ntp true          # turn it back on
```

`timedatectl set-time` refuses while NTP is active, which is correct — the daemon would immediately undo it.

## A complete worked task

"Set the timezone to `Europe/London`, synchronise time from `192.168.122.1` and `pool.ntp.org`, and confirm synchronisation. RHEL."

```bash
# 1. Timezone
sudo timedatectl set-timezone Europe/London
timedatectl | grep "Time zone"

# 2. Sources
sudo dnf install -y chrony
sudo tee /etc/chrony.d/local.conf >/dev/null <<'EOF'
server 192.168.122.1 iburst
pool pool.ntp.org iburst
EOF

# 3. Start it
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd

# 4. Firewall, if this host will also SERVE time
sudo firewall-cmd --permanent --add-service=ntp && sudo firewall-cmd --reload

# 5. Verify - all three checks
sleep 10
chronyc sources -v
#   look for a ^* line
chronyc tracking | grep -E 'Reference ID|Stratum|Leap'
timedatectl | grep -E 'synchronized|NTP service'
#   System clock synchronized: yes
#   NTP service: active
```

## Troubleshooting

```bash
timedatectl
chronyc sources -v
chronyc tracking
sudo systemctl status chronyd
sudo journalctl -u chronyd -n 50
sudo ss -ulpn | grep 123
sudo chronyc activity
chronyc -n sources                 # numeric, skips slow reverse DNS
```

| Symptom | Cause |
| --- | --- |
| All sources show `?` | UDP 123 blocked, or no route to the servers |
| `Reference ID: 00000000` | not synchronised to anything yet |
| `Leap status: Not synchronised` | same — wait, or check sources |
| One source shows `x` | that server's time is wrong; remove it |
| Time correct but drifts back | two time daemons fighting |
| `set-time` refused | NTP is active; disable it first |
| Synchronised but the displayed time is wrong | wrong **timezone**, not wrong time — compare `date -u` |

**Check `date -u` before assuming the time is wrong.** If UTC is correct and local time is not, the fault is the timezone, and `timedatectl set-timezone` fixes it instantly.

```bash
# Is UDP 123 actually getting out?
sudo tcpdump -ni any port 123 -c 10
chronyc ntpdata 192.168.122.1
```

## Exam traps

1. **Wrong service name:** `chronyd` on RHEL, `chrony` on Debian/Ubuntu.
2. **Wrong config path:** `/etc/chrony.conf` versus `/etc/chrony/chrony.conf`.
3. **Forgetting `systemctl enable`**, so it does not start at boot.
4. **Not verifying with `chronyc sources`** — configuration alone is not synchronisation.
5. **Firewall blocking UDP 123**, especially when serving time.
6. **Leaving both chrony and timesyncd enabled.**
7. **Confusing timezone with time.**
8. **Forgetting `iburst`**, then concluding it is broken because sync takes ten minutes.
