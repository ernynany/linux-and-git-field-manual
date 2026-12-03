# auditd

The Linux Audit framework records security-relevant events in the kernel itself, below any application. It is how you answer *"who deleted that file?"*, *"who changed sudoers?"* and *"what did that account do between 02:00 and 03:00?"*.

## Why not just use the journal

|  | journald / syslog | auditd |
| --- | --- | --- |
| Source | applications choosing to log | **the kernel, below the application** |
| Can an attacker avoid it? | yes — just do not log | **no** — the syscall is recorded regardless |
| Records syscalls | no | **yes** |
| Records file access | only if the app says so | **yes, by watch** |
| Required by | nobody | PCI-DSS, HIPAA, CIS, STIG |
| Cost | low | **can be significant** — rules must be targeted |

**auditd sees things the application never reports.** A process that reads `/etc/shadow` and exits silently leaves nothing in the journal and a complete record in the audit log.

```bash
sudo dnf install -y audit                 # RHEL - usually already present
sudo apt install -y auditd audispd-plugins   # Debian/Ubuntu

sudo systemctl enable --now auditd
sudo auditctl -s                          # status
#   enabled 1
#   failure 1
#   pid 812
#   rate_limit 0
#   backlog_limit 8192
#   lost 0
#   backlog 0
```

**`lost` greater than zero means events were dropped** — the backlog is too small for the rule set, and your audit trail has holes. Raise `backlog_limit` or reduce the rules.

**`auditd` is not restarted with `systemctl restart` on RHEL.** It traps the signal; use `service auditd restart` or `systemctl kill -s SIGUSR2 auditd` to reload rules.

## Rules

Three kinds, and they are written differently.

```bash
# 1. CONTROL - global settings
-D                        # delete all existing rules
-b 8192                   # backlog buffer size
-f 1                      # failure mode: 0=silent 1=printk 2=PANIC
--backlog_wait_time 60000

# 2. FILE WATCHES  -w path -p permissions -k key
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d/ -p wa -k scope
-w /var/log/audit/ -p wra -k auditlog
-w /etc/ssh/sshd_config -p warx -k sshd_config
-w /usr/bin/docker -p x -k docker_exec

# 3. SYSCALL RULES  -a action,filter -S syscall -F field=value -k key
-a always,exit -F arch=b64 -S unlink,unlinkat,rename,renameat -F auid>=1000 \
   -F auid!=unset -k delete
-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -F auid!=unset \
   -k rootcmd
-a always,exit -F arch=b64 -S openat -F exit=-EACCES -F auid>=1000 \
   -F auid!=unset -k access_denied
```

| `-p` flag | Watches for |
| --- | --- |
| `r` | read |
| `w` | **write** |
| `x` | execute |
| `a` | **attribute change** (owner, mode, ACL) |

**`-p wa` is the standard pair for a configuration file** — it catches both content changes and permission changes, and does not generate an event every time something merely reads it.

| Field | Matches |
| --- | --- |
| `arch=b64` | 64-bit syscalls — **always specify it** |
| **`auid`** | **the LOGIN uid — survives `su` and `sudo`** |
| `uid` / `euid` | the current (effective) uid |
| `auid>=1000` | real users, not system accounts |
| **`auid!=unset`** | **exclude daemons with no login uid — essential** |
| `exit=-EACCES` | only failed-with-permission-denied calls |
| `path=`, `dir=` | a path or a directory tree |
| `key=` / `-k` | a label to search by later |

**`auid` is the whole point of audit for accountability.** It records who *logged in*, not who the process currently claims to be. A user who logs in as `alice`, runs `sudo su -` and deletes a file is recorded with `auid=alice` even though `uid=root`. Nothing else on the system does this.

**Always include `-F auid!=unset`.** Without it, every daemon action matches `auid>=1000` is false but the unset value (`4294967295`) behaves unexpectedly in comparisons on some kernels, and you drown in noise.

## Managing rules

```bash
# Temporary - lost at reload
sudo auditctl -w /etc/passwd -p wa -k identity
sudo auditctl -l                          # list active rules
sudo auditctl -D                          # delete all

# Permanent
sudo vi /etc/audit/rules.d/audit.rules
sudo augenrules --load                    # compile rules.d/* and load
sudo auditctl -l                          # confirm

# Make the rules immutable until reboot - the LAST line
-e 2
```

**`-e 2` makes the rule set immutable.** No further changes, including by root, until the machine reboots. It is the difference between an audit trail and a suggestion, and it is required by several compliance baselines. Put it last, after every other rule.

```bash
ls /etc/audit/rules.d/
#   10-base-config.rules  30-stig.rules  99-finalize.rules
sudo augenrules --check                   # would loading change anything?
sudo cat /etc/audit/audit.rules           # the compiled result
```

Files in `rules.d/` are concatenated in lexical order, so `99-finalize.rules` containing `-e 2` always lands last.

## A practical rule set

```bash
sudo tee /etc/audit/rules.d/50-local.rules >/dev/null <<'EOF'
## Reset
-D
-b 8192
-f 1

## Identity and authorisation
-w /etc/passwd        -p wa -k identity
-w /etc/shadow        -p wa -k identity
-w /etc/group         -p wa -k identity
-w /etc/gshadow       -p wa -k identity
-w /etc/sudoers       -p wa -k scope
-w /etc/sudoers.d/    -p wa -k scope

## Authentication configuration
-w /etc/pam.d/        -p wa -k pam
-w /etc/security/     -p wa -k pam
-w /etc/ssh/sshd_config -p wa -k sshd

## Login records
-w /var/log/lastlog   -p wa -k logins
-w /var/run/faillock/ -p wa -k logins

## Privilege escalation
-w /usr/bin/sudo      -p x  -k privileged
-w /usr/bin/su        -p x  -k privileged

## Scheduled tasks
-w /etc/crontab       -p wa -k cron
-w /etc/cron.d/       -p wa -k cron
-w /var/spool/cron/   -p wa -k cron
-w /etc/systemd/system/ -p wa -k systemd

## Kernel modules
-w /sbin/insmod   -p x -k modules
-w /sbin/rmmod    -p x -k modules
-w /sbin/modprobe -p x -k modules
-a always,exit -F arch=b64 -S init_module,delete_module -k modules

## Deletions by real users
-a always,exit -F arch=b64 -S unlink,unlinkat,rename,renameat \
   -F auid>=1000 -F auid!=unset -k delete

## Permission changes by real users
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat,chown,fchown,lchown,fchownat \
   -F auid>=1000 -F auid!=unset -k perm_mod

## Failed access attempts
-a always,exit -F arch=b64 -S openat,open,truncate,ftruncate \
   -F exit=-EACCES -F auid>=1000 -F auid!=unset -k access
-a always,exit -F arch=b64 -S openat,open,truncate,ftruncate \
   -F exit=-EPERM -F auid>=1000 -F auid!=unset -k access

## Time changes
-a always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime -k time_change
-w /etc/localtime -p wa -k time_change
EOF

sudo augenrules --load
sudo auditctl -l | wc -l
```

**Target your rules.** A rule like `-a always,exit -F arch=b64 -S all` records every syscall on the system and will fill the disk within hours while making the machine noticeably slower.

## Searching: `ausearch`

```bash
sudo ausearch -k identity -i                    # by key, interpreted
sudo ausearch -k delete -ts today -i
sudo ausearch -ts recent -i                     # last 10 minutes
sudo ausearch -ts today -te now
sudo ausearch -ts 01/12/2026 00:00:00 -te 01/12/2026 23:59:59

sudo ausearch -ua alice -i                      # by LOGIN uid - the useful one
sudo ausearch -ui 1000 -i                       # by effective uid
sudo ausearch -f /etc/shadow -i                 # by file
sudo ausearch -x /usr/bin/vim -i                # by executable
sudo ausearch -p 1234 -i                        # by pid
sudo ausearch -m USER_LOGIN -i                  # by message type
sudo ausearch -m USER_LOGIN -sv no -i           # FAILED logins only
sudo ausearch -m avc -i                         # SELinux denials
sudo ausearch -m ADD_USER,DEL_USER,USER_CHAUTHTOK -i
sudo ausearch --raw -k delete | aureport -f -i  # pipe into a report
```

| Message type | Records |
| --- | --- |
| `USER_LOGIN` / `USER_LOGOUT` | sessions |
| `USER_AUTH` / `USER_ACCT` | authentication and account checks |
| `USER_CMD` | commands run via sudo |
| `CRED_ACQ` / `CRED_DISP` | credential acquisition |
| `ADD_USER` / `DEL_USER` / `USER_MGMT` | account changes |
| `SYSCALL` / `PATH` / `CWD` | the parts of a syscall record |
| `AVC` | SELinux denials |
| `ANOM_ABEND` | a process crashed |
| `SYSTEM_BOOT` / `SYSTEM_SHUTDOWN` | lifecycle |

## Reporting: `aureport`

```bash
sudo aureport                                   # a summary of everything
sudo aureport -au                               # authentication attempts
sudo aureport -au --failed --summary
sudo aureport -l                                # logins
sudo aureport -l --failed -i
sudo aureport -u --summary -i                   # by user
sudo aureport -f --summary -i                   # by file
sudo aureport -x --summary -i                   # by executable
sudo aureport -c                                # configuration changes
sudo aureport -m                                # account modifications
sudo aureport -k                                # by key
sudo aureport --start today --end now -i
sudo aureport -ts yesterday -te today --summary -i
```

```bash
sudo aureport -au --failed --summary -i
#   Failed Authentication Attempt Summary Report
#   total  acct
#   ====================
#   47     root
#   12     admin
#   3      alice
```

## A complete worked investigation

"Someone deleted `/etc/app/config.yml` at some point today. Who?"

```bash
# 1. Was a rule watching it? If not, start here for next time.
sudo auditctl -l | grep -E 'delete|/etc/app'

# 2. Search by the key
sudo ausearch -k delete -ts today -i | grep -B5 -A5 'config.yml'

# 3. Or search by the file directly
sudo ausearch -f /etc/app/config.yml -ts today -i
```

```
type=SYSCALL msg=audit(01/12/26 14:23:11.123:8821) : arch=x86_64 syscall=unlinkat
  success=yes exit=0 ppid=2310 pid=2422 auid=alice uid=root gid=root
  euid=root suid=root fsuid=root tty=pts1 ses=42 comm=rm
  exe=/usr/bin/rm subj=unconfined_u:unconfined_r:unconfined_t:s0 key=delete
type=CWD msg=audit(...): cwd=/etc/app
type=PATH msg=audit(...): item=1 name=config.yml inode=1234 mode=file,644
  ouid=root ogid=root
```

```bash
# 4. Read it: auid=alice ran /usr/bin/rm as root on pts1 at 14:23.
#    uid=root but auid=alice - she used sudo, and audit knows.

# 5. What else did that session do?
sudo ausearch --session 42 -i | head -50
sudo ausearch -ua alice -ts today -i | aureport -f -i --summary

# 6. How did she get in?
sudo ausearch -m USER_LOGIN -ua alice -ts today -i

# 7. Everything she ran via sudo
sudo ausearch -m USER_CMD -ua alice -ts today -i
```

**`--session` is the thread to pull.** One session id ties together the login, every command, and every file touched, regardless of how many times the user changed identity inside it.

## Log management

```ini
# /etc/audit/auditd.conf
log_file = /var/log/audit/audit.log
log_format = ENRICHED            # resolve uids/names AT WRITE TIME
max_log_file = 50                # MB
num_logs = 10
max_log_file_action = ROTATE     # ROTATE | KEEP_LOGS | SUSPEND | SINGLE
space_left = 500                 # MB
space_left_action = SYSLOG
admin_space_left = 100
admin_space_left_action = SINGLE
disk_full_action = SUSPEND       # or HALT, for high-assurance systems
flush = INCREMENTAL_ASYNC
freq = 50
```

**`log_format = ENRICHED` resolves user and group names as the record is written.** Without it, a record about a user who has since been deleted shows only a number you can no longer resolve.

**`disk_full_action = HALT`** is what a compliance baseline will ask for: the machine stops rather than continuing unaudited. Know that it exists, and know what it will do to you at 3am before enabling it.

```bash
sudo du -sh /var/log/audit/
sudo ls -lh /var/log/audit/
sudo service auditd rotate
```

## Shipping audit logs elsewhere

A local audit log is only as trustworthy as the machine it is on.

```bash
sudo dnf install -y audispd-plugins
```

```ini
# /etc/audit/plugins.d/au-remote.conf
active = yes
direction = out
path = /sbin/audisp-remote
type = always
```

```ini
# /etc/audit/audisp-remote.conf
remote_server = audit-collector.example.com
port = 60
transport = KRB5          # or TCP, with network_retry_time
```

**Ship audit logs off the host.** An attacker with root can edit `/var/log/audit/audit.log`; they cannot edit what already left the machine.

## Troubleshooting

```bash
sudo auditctl -s                          # enabled? lost events?
sudo auditctl -l                          # are my rules loaded?
sudo augenrules --check
sudo systemctl status auditd
sudo journalctl -u auditd -n 30
sudo ausearch -m DAEMON_ABORT -i
```

| Symptom | Cause |
| --- | --- |
| `lost` is climbing | `-b` backlog too small, or too many rules |
| Rules gone after reboot | written with `auditctl`, not in `rules.d/` |
| `Operation not permitted` adding a rule | `-e 2` is set; reboot to change rules |
| Nothing recorded for a file | no watch on it, or the rule came after `-e 2` |
| Disk filling rapidly | a rule is far too broad |
| `auditd` will not restart | use `service auditd restart`, not `systemctl` |
| Names show as numbers | `log_format` is not `ENRICHED` |

## Exam traps

1. **`auditctl` rules are temporary.** Permanent rules go in `/etc/audit/rules.d/`.
2. **Forgetting `augenrules --load`.**
3. **Putting `-e 2` anywhere but last**, so later rules are rejected.
4. **Omitting `-F arch=b64`**, so 32-bit syscalls slip past.
5. **Omitting `-F auid!=unset`**, producing enormous noise.
6. **`systemctl restart auditd`** instead of `service auditd restart`.
7. **A rule so broad it fills the disk.**
8. **Searching with `-ui` when `-ua` is what you want** — login uid, not effective uid.
