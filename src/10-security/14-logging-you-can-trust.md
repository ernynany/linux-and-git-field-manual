# Logging you can trust

RHCSA names "preserve system journals" as an objective, and every incident investigation depends on logs that are complete, readable and not under the attacker's control.

## The two systems

|  | **journald** | **rsyslog** |
| --- | --- | --- |
| Format | binary, indexed | **plain text** |
| Default storage | `/run/log/journal` — **volatile, lost at reboot** | `/var/log/*` — persistent |
| Query | `journalctl` with rich filters | `grep` |
| Metadata | unit, PID, UID, boot id, SELinux context | the line, and little else |
| Remote shipping | needs `systemd-journal-remote` | **built in, mature** |
| Present on | every systemd distribution | RHEL by default, Ubuntu optional |

Most systems run both: journald collects everything, and forwards to rsyslog, which writes the familiar text files.

```bash
systemctl status systemd-journald rsyslog
ls -ld /var/log/journal          # exists = persistent; missing = volatile
```

## Making the journal persistent

**This is the RHCSA objective, and it is one command.** By default on a minimal install the journal lives in `/run`, which is tmpfs — every reboot destroys the evidence.

```bash
# Check
journalctl --list-boots
#   0 abc123... Mon 2026-12-01 09:00 - Mon 2026-12-01 14:30
#   (only one boot listed = NOT persistent)

# Fix, method 1: the directory is the switch
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald

# Fix, method 2: explicit configuration
sudo sed -i 's/^#\?Storage=.*/Storage=persistent/' /etc/systemd/journald.conf
sudo systemctl restart systemd-journald

# Verify
ls -ld /var/log/journal/$(cat /etc/machine-id)
journalctl --list-boots          # should list several after a reboot
journalctl --disk-usage
```

| `Storage=` | Means |
| --- | --- |
| `volatile` | `/run` only — lost at reboot |
| `persistent` | `/var/log/journal`, created if missing |
| **`auto`** | **persistent if `/var/log/journal` exists — the default** |
| `none` | discard everything |

**`Storage=auto` is why creating the directory is sufficient.**

```ini
# /etc/systemd/journald.conf
[Journal]
Storage=persistent
Compress=yes
Seal=yes                       # FSS tamper detection - see below
SystemMaxUse=2G                # total disk the journal may use
SystemKeepFree=1G
SystemMaxFileSize=128M
MaxRetentionSec=3month         # delete entries older than this
MaxFileSec=1week               # rotate at least weekly
ForwardToSyslog=yes
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

**`RateLimitBurst` silently drops messages from a chatty service.** If logs appear to have gaps during an incident, check for `Suppressed N messages` entries.

## Reading the journal

```bash
journalctl                             # everything, oldest first
journalctl -e                          # jump to the end
journalctl -f                          # follow
journalctl -n 50                       # last 50 lines
journalctl -r                          # newest first

# By unit, user, boot
journalctl -u sshd
journalctl -u sshd -u nginx            # several units
journalctl _UID=1000
journalctl _PID=1234
journalctl _COMM=sudo
journalctl -b                          # this boot
journalctl -b -1                       # the PREVIOUS boot - after a crash
journalctl -k                          # kernel messages only

# By time
journalctl --since today
journalctl --since "2026-12-01 09:00" --until "2026-12-01 10:00"
journalctl --since "1 hour ago"
journalctl --since yesterday --until now

# By priority
journalctl -p err                      # err and worse
journalctl -p warning..err
journalctl -p 3 -b

# Output formats
journalctl -o short-iso                # ISO timestamps - easier to correlate
journalctl -o json-pretty
journalctl -o cat                      # just the messages
journalctl -o verbose                  # every field
journalctl -u nginx -o json | jq -r '.MESSAGE'

# Combining
journalctl -u sshd -p err --since today -o short-iso --no-pager
journalctl -t sudo --since "1 hour ago" -g 'NOT in sudoers'   # -g greps
```

| Priority | Number |
| --- | --- |
| `emerg` | 0 |
| `alert` | 1 |
| `crit` | 2 |
| `err` | 3 |
| `warning` | 4 |
| `notice` | 5 |
| `info` | 6 |
| `debug` | 7 |

**`journalctl -b -1 -p err` is the first command after an unexplained reboot.** It shows the errors from the boot that ended, which `journalctl -p err` alone would not.

```bash
# Field discovery - what can I filter on?
journalctl -N                          # all field names
journalctl -F _SYSTEMD_UNIT            # all values of one field
journalctl --facility=auth
```

## Journal maintenance

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=500M     # shrink to 500MB
sudo journalctl --vacuum-time=30d      # delete older than 30 days
sudo journalctl --vacuum-files=5       # keep 5 journal files
sudo journalctl --rotate               # rotate now
sudo journalctl --verify               # check integrity
```

## Tamper detection with FSS

Forward Secure Sealing cryptographically seals journal entries so that past records cannot be altered undetectably, even by root.

```bash
sudo journalctl --setup-keys
#   The new key pair has been generated. The verification key is:
#   abcdef-123456-789abc-def012/18b4a0-35a4e900
#   Please write down the above verification key and store it securely.

# Later, verify
sudo journalctl --verify --verify-key=abcdef-123456-789abc-def012/18b4a0-35a4e900
#   PASS: /var/log/journal/.../system.journal
```

**Write the verification key down somewhere off the machine.** Its whole value is that it is not on the host an attacker controls.

## rsyslog

```bash
sudo systemctl status rsyslog
sudo rsyslogd -N1                      # CHECK CONFIG - like nginx -t
```

```
# /etc/rsyslog.conf  and /etc/rsyslog.d/*.conf
#  facility.priority        action
auth,authpriv.*             /var/log/auth.log
*.*;auth,authpriv.none      /var/log/syslog
kern.*                      /var/log/kern.log
mail.*                      -/var/log/mail.log      # - = async write
cron.*                      /var/log/cron.log
*.emerg                     :omusrmsg:*             # to every logged-in user
local0.*                    /var/log/myapp.log
```

| Facility | Used by |
| --- | --- |
| `auth`, `authpriv` | **login, sudo, sshd, PAM** |
| `cron` | cron and at |
| `daemon` | system services |
| `kern` | the kernel |
| `mail` | MTAs |
| `syslog` | syslog itself |
| `user` | user programs |
| `local0`–`local7` | **yours, for your own applications** |

```bash
# Send a message yourself
logger "a test message"
logger -p local0.info -t myapp "application started"
logger -p auth.warning -t myscript "unusual event"
journalctl -t myapp -n 5
```

## Shipping logs off the host

**A log an attacker can edit is not evidence.** Getting logs onto a second machine, in real time, is the single most important logging decision.

```bash
# --- On the COLLECTOR ---
sudo tee /etc/rsyslog.d/10-server.conf >/dev/null <<'EOF'
module(load="imtcp")
input(type="imtcp" port="514")

# One file per sending host
template(name="RemoteHost" type="string"
         string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")

if $fromhost-ip != '127.0.0.1' then {
    action(type="omfile" dynaFile="RemoteHost")
    stop
}
EOF

sudo mkdir -p /var/log/remote
sudo systemctl restart rsyslog
sudo firewall-cmd --permanent --add-port=514/tcp && sudo firewall-cmd --reload
sudo semanage port -l | grep syslogd_port_t      # 514 is already labelled

# --- On each CLIENT ---
sudo tee /etc/rsyslog.d/90-forward.conf >/dev/null <<'EOF'
# Queue to disk if the collector is unreachable, so nothing is lost
action(type="omfwd"
       target="logs.example.com" port="514" protocol="tcp"
       queue.type="LinkedList"
       queue.filename="fwdRule1"
       queue.maxdiskspace="1g"
       queue.saveonshutdown="on"
       action.resumeRetryCount="-1")
EOF

sudo rsyslogd -N1
sudo systemctl restart rsyslog
logger -t test "forwarding check from $(hostname)"

# --- Verify on the collector ---
ssh logs.example.com 'tail -5 /var/log/remote/*/test.log'
```

**The disk queue is what makes this reliable.** Without `queue.filename`, messages generated while the collector is down are lost. With it, they are spooled locally and delivered when it returns.

**Use TCP, or better TLS**, not UDP. UDP silently drops under load, which is exactly when you need the logs.

```bash
# TLS-encrypted forwarding
sudo dnf install -y rsyslog-gnutls
```

```
global(
  DefaultNetstreamDriver="gtls"
  DefaultNetstreamDriverCAFile="/etc/pki/rsyslog/ca.pem"
  DefaultNetstreamDriverCertFile="/etc/pki/rsyslog/client-cert.pem"
  DefaultNetstreamDriverKeyFile="/etc/pki/rsyslog/client-key.pem"
)
action(type="omfwd" target="logs.example.com" port="6514" protocol="tcp"
       StreamDriver="gtls" StreamDriverMode="1" StreamDriverAuthMode="x509/name"
       StreamDriverPermittedPeers="logs.example.com")
```

The journald-native equivalent:

```bash
sudo dnf install -y systemd-journal-remote
sudo systemctl enable --now systemd-journal-upload
# /etc/systemd/journal-upload.conf:  URL=https://logs.example.com:19532
```

## logrotate

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d/
```

```
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true
    endscript
}
```

| Directive | Does |
| --- | --- |
| `daily`/`weekly`/`monthly` | how often |
| `size 100M` | or by size instead |
| `rotate N` | how many to keep |
| `compress` | gzip old logs |
| `delaycompress` | leave the most recent uncompressed (a process may still hold it) |
| `missingok` | do not error if the file is absent |
| `notifempty` | skip empty files |
| `create MODE U G` | recreate with these permissions |
| `copytruncate` | copy and truncate instead of renaming — for apps that cannot reopen |
| `postrotate` | run after rotating — usually a reload |

```bash
sudo logrotate -d /etc/logrotate.d/myapp      # DEBUG: show what would happen
sudo logrotate -f /etc/logrotate.d/myapp      # force a rotation now
cat /var/lib/logrotate/logrotate.status       # when each file last rotated
systemctl list-timers logrotate.timer
```

**`logrotate -d` before trusting a new config.** It prints exactly what it would do and changes nothing.

**Use `postrotate` with a reload, not `copytruncate`, where the application supports it.** `copytruncate` has a window in which writes are lost.

## What to actually watch

```bash
# Authentication
journalctl -t sshd --since today -g 'Failed password'
journalctl -t sshd --since today -g 'Accepted'
journalctl -t sudo --since today -g 'NOT in sudoers'
lastb | head

# Privilege and account changes
journalctl --since today -g 'useradd|usermod|userdel|groupadd|passwd'
sudo ausearch -m ADD_USER,DEL_USER,USER_MGMT -ts today -i

# Service failures and crashes
systemctl --failed
journalctl -p err -b
journalctl -k -p warning -b
coredumpctl list

# SELinux
sudo ausearch -m avc -ts today -i | head

# Disk and resource pressure
journalctl -k -g 'Out of memory|oom-kill'
journalctl -k -g 'I/O error|EXT4-fs error|XFS'
```

**`journalctl -k -g 'oom-kill'` explains a great many mysterious service deaths.** The OOM killer leaves nothing in the application's own log.

## A complete worked task

"Make the journal persistent, cap it at 2 GB, retain three months, and forward everything to a central collector."

```bash
# 1. Persistent journal
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal

sudo tee /etc/systemd/journald.conf.d/50-local.conf >/dev/null <<'EOF'
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=2G
SystemKeepFree=1G
MaxRetentionSec=3month
ForwardToSyslog=yes
EOF

sudo systemctl restart systemd-journald

# 2. Verify persistence
ls -ld /var/log/journal/$(cat /etc/machine-id)
journalctl --disk-usage
#   Archived and active journals take up 184.0M in the file system.

# 3. Forward to the collector, with a disk queue
sudo tee /etc/rsyslog.d/90-forward.conf >/dev/null <<'EOF'
action(type="omfwd" target="logs.example.com" port="514" protocol="tcp"
       queue.type="LinkedList" queue.filename="fwd"
       queue.maxdiskspace="1g" queue.saveonshutdown="on"
       action.resumeRetryCount="-1")
EOF

sudo rsyslogd -N1 && sudo systemctl restart rsyslog
sudo firewall-cmd --permanent --add-port=514/tcp --zone=public 2>/dev/null

# 4. Prove forwarding works
logger -t verify "forwarding test $(date -Is) from $(hostname)"
ssh logs.example.com "grep -r 'forwarding test' /var/log/remote/ | tail -1"

# 5. Prove persistence survives a reboot - the actual requirement
sudo reboot
# ... after it comes back ...
journalctl --list-boots | head
#   -1 abc123... (the boot before)
#    0 def456... (now)
#   two or more entries = it persisted
```

Step 5 is the verification the grader performs. One boot in the list means it did not work.

## Troubleshooting

```bash
journalctl --disk-usage
journalctl --verify
sudo systemctl status systemd-journald rsyslog
sudo rsyslogd -N1
sudo journalctl -u rsyslog -n 30
ls -ld /var/log/journal
sudo ss -tulpn | grep 514
```

| Symptom | Cause |
| --- | --- |
| Journal empty after reboot | `/var/log/journal` does not exist |
| `Suppressed N messages` | rate limiting; raise `RateLimitBurst` |
| Journal filling the disk | no `SystemMaxUse`; run `--vacuum-size` |
| Nothing arriving at the collector | firewall, SELinux port label, or UDP drops |
| Forwarded logs stop when the link breaks | no disk queue configured |
| `/var/log/messages` empty but journal has entries | `ForwardToSyslog=no` |
| Rotated log stays empty | the app holds the old fd; needs `postrotate` reload |

## Exam traps

1. **Not creating `/var/log/journal`** when asked to preserve journals.
2. **Forgetting to restart `systemd-journald`** after the change.
3. **Not rebooting to verify** — `--list-boots` is the proof.
4. **No `SystemMaxUse`**, letting the journal fill `/var`.
5. **UDP forwarding**, losing messages under load.
6. **No disk queue**, losing messages when the collector is down.
7. **`copytruncate`** where a `postrotate` reload would be correct.
8. **Forgetting the firewall and SELinux port** on the collector.
