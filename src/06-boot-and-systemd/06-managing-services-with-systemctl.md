# Managing services with systemctl

## The distinction that decides exam marks

**`start` affects now. `enable` affects the next boot. They are independent.**

```bash
sudo systemctl start nginx       # running now, gone after a reboot
sudo systemctl enable nginx      # starts at boot, not running now
sudo systemctl enable --now nginx    # BOTH - this is almost always what you want
sudo systemctl disable --now nginx   # stop and prevent at boot
```

Every service task on either exam is checked after a reboot. A service started but not enabled scores nothing. **Default to `enable --now`.**

## Everyday commands

```bash
systemctl status nginx              # state, PID, memory, cgroup, recent logs
systemctl status nginx -l --no-pager
systemctl status                    # the whole system

sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx        # stop then start
sudo systemctl reload nginx         # re-read config WITHOUT dropping connections
sudo systemctl reload-or-restart nginx    # reload if supported, else restart
sudo systemctl try-restart nginx    # restart only if already running
sudo systemctl kill nginx           # send SIGTERM to every process in the unit
sudo systemctl kill -s SIGKILL nginx

sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl mask nginx           # make it unstartable
sudo systemctl unmask nginx
sudo systemctl reenable nginx       # recreate the symlinks from [Install]

systemctl is-active nginx           # active / inactive / failed
systemctl is-enabled nginx
systemctl is-failed nginx
```

**Prefer `reload` over `restart` for anything serving traffic.** A reload re-reads the configuration without dropping connections; a restart kills every in-flight request. Not every service supports it — `systemctl show nginx -p CanReload` tells you.

## Listing and finding

```bash
systemctl list-units --type=service              # loaded and active
systemctl list-units --type=service --all        # including inactive
systemctl list-units --state=running
systemctl list-units --failed                    # the first thing to check
systemctl --failed                               # shorthand

systemctl list-unit-files --type=service         # every installed unit file
systemctl list-unit-files --state=enabled
systemctl list-unit-files --state=disabled
systemctl list-unit-files | grep ssh

systemctl list-dependencies nginx
systemctl list-dependencies nginx --reverse
systemctl list-sockets
systemctl list-timers --all
```

`systemctl --failed` is the single most useful diagnostic on a misbehaving system. Run it before anything else.

## Reading `systemctl status`

```
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
     Active: active (running) since Mon 2026-12-01 09:14:22 CET; 2h 14min ago
    Process: 1234 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
   Main PID: 1240 (nginx)
      Tasks: 5 (limit: 23456)
     Memory: 12.4M
        CPU: 1.203s
     CGroup: /system.slice/nginx.service
             ├─1240 nginx: master process /usr/sbin/nginx
             └─1241 nginx: worker process
```

| Line | Tells you |
| --- | --- |
| `Loaded:` | the unit file path, and whether it is **enabled** |
| `Active:` | current state and how long |
| `Process:` | the exit status of `ExecStartPre`/`ExecStart` — **read this on failure** |
| `Main PID:` | the process |
| `CGroup:` | every process in the unit |

The `Active:` states:

| State | Means |
| --- | --- |
| `active (running)` | normal for a daemon |
| `active (exited)` | a one-shot that completed successfully — **this is correct, not a fault** |
| `active (waiting)` | waiting on a socket or timer |
| `inactive (dead)` | stopped |
| `failed` | it exited non-zero, or was killed |
| `activating` / `deactivating` | in transition |

**`active (exited)` confuses people constantly.** A `Type=oneshot` unit that does its job and exits is supposed to look like that.

## When a service will not start

The order that finds the cause fastest:

```bash
# 1. What does systemd say?
systemctl status myapp -l --no-pager

# 2. What does the log say? -x adds explanatory help text
sudo journalctl -xeu myapp
sudo journalctl -u myapp --since '10 minutes ago' --no-pager

# 3. Is it masked, or not installed?
systemctl is-enabled myapp
systemctl cat myapp

# 4. Does the unit file parse?
systemd-analyze verify /etc/systemd/system/myapp.service

# 5. Run the ExecStart command by hand, as the service user
systemctl show myapp -p ExecStart -p User -p WorkingDirectory
sudo -u appuser /usr/local/bin/myapp --config /etc/myapp.conf

# 6. Permissions and SELinux on everything it touches
namei -l /usr/local/bin/myapp
ls -lZ /usr/local/bin/myapp /etc/myapp.conf
sudo ausearch -m AVC -ts recent

# 7. Is the port already taken?
sudo ss -tulpn | grep ':8080'
```

Step 5 is the one people skip and the one that most often reveals the answer: the service user cannot read its own configuration file, or the binary is not where the unit says it is.

## Failures and restarts

```bash
sudo systemctl reset-failed              # clear ALL failed states
sudo systemctl reset-failed myapp        # clear one

# A service that keeps restarting hits the rate limit and stops trying
systemctl show myapp -p StartLimitBurst -p StartLimitIntervalSec
sudo systemctl reset-failed myapp && sudo systemctl start myapp
```

"Start request repeated too quickly" means systemd gave up after `StartLimitBurst` failures within `StartLimitIntervalSec`. `reset-failed` clears the counter — but fix the underlying failure first, or it simply happens again.

## After editing a unit file

```bash
sudo systemctl daemon-reload             # REQUIRED after editing by hand
sudo systemctl restart myapp
```

`systemctl edit` runs `daemon-reload` for you; editing with `vim` does not. Forgetting it means systemd keeps using the old definition and your change appears to do nothing.

```bash
sudo systemctl daemon-reexec             # re-execute systemd itself
                                         # needed after editing system.conf
```

## Power and session control

```bash
sudo systemctl reboot
sudo systemctl poweroff
sudo systemctl halt
sudo systemctl suspend
sudo systemctl hibernate
sudo systemctl rescue                    # switch to single-user now
sudo systemctl emergency

# With a warning and a delay
sudo shutdown -h +10 'Maintenance in 10 minutes'
sudo shutdown -r now
sudo shutdown -c                         # cancel a pending shutdown
sudo wall 'Rebooting in 5 minutes'

# Reboot into the firmware setup menu
sudo systemctl reboot --firmware-setup
```

`shutdown -h +10` creates `/etc/nologin`, which blocks non-root logins until cancelled — worth knowing, because a cancelled shutdown sometimes leaves it behind and then nobody can log in.

## Remote and container operation

```bash
systemctl -H user@remotehost status nginx     # over SSH
systemctl -M container-name status nginx      # inside a machine/container
systemctl --user status myapp                 # the current user's own units
```

User units live in `~/.config/systemd/user/` and run as you without root. They stop at logout unless lingering is enabled:

```bash
sudo loginctl enable-linger alice
loginctl show-user alice
```

That pair matters for rootless Podman containers — see the Containers chapter.

## Boot performance

```bash
systemd-analyze                          # total boot time, split by phase
systemd-analyze blame                    # slowest units
systemd-analyze critical-chain           # the critical path
systemd-analyze critical-chain nginx.service
systemd-analyze plot > boot.svg          # a visual timeline
systemd-analyze dump | less
```

`blame` lists everything slow; `critical-chain` lists what actually delayed the boot. They are different, and `critical-chain` is the one to act on — a slow unit that nothing waits for costs you nothing.

## Exam traps

1. **`start` without `enable`.** The reboot check fails.
2. **No `daemon-reload`** after hand-editing a unit.
3. **`active (exited)` read as a failure.** It is correct for `Type=oneshot`.
4. **Editing the vendor unit** in `/usr/lib/systemd/system/`.
5. **"Start request repeated too quickly"** needs `reset-failed` *and* a fix.
6. **`restart` where `reload` was asked for.** They are different operations.
7. **A masked unit** failing with an unhelpful message — always check `is-enabled` first.
