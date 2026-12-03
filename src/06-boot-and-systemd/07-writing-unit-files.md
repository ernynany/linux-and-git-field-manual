# Writing unit files

## The anatomy of a service unit

```bash
sudo vim /etc/systemd/system/myapp.service
```

```ini
[Unit]
Description=My Application Server
Documentation=https://example.com/docs man:myapp(8)
After=network-online.target postgresql.service
Wants=network-online.target
Requires=postgresql.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment="NODE_ENV=production" "PORT=8080"
EnvironmentFile=-/etc/myapp/env
ExecStartPre=/usr/local/bin/myapp --check-config
ExecStart=/usr/local/bin/myapp --config /etc/myapp/config.yaml
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/usr/local/bin/myapp --graceful-stop
Restart=on-failure
RestartSec=5s
TimeoutStartSec=30s
TimeoutStopSec=30s
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp
LimitNOFILE=65536

# Sandboxing - cheap and worth having
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/myapp /var/log/myapp
ProtectKernelTunables=true
ProtectControlGroups=true
RestrictSUIDSGID=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

## `Type=` — getting this wrong is the usual bug

| Type | Use when | systemd considers it started |
| --- | --- | --- |
| `simple` | the process stays in the foreground (**default**) | immediately after fork |
| `exec` | like `simple`, but safer | after the binary has been executed |
| `forking` | the process **daemonises** and the parent exits | when the parent exits |
| `oneshot` | a command that runs and exits | when it exits |
| `notify` | the program calls `sd_notify()` | when it sends READY=1 |
| `dbus` | it registers a D-Bus name | when the name appears |
| `idle` | like `simple`, delayed until other jobs finish | — |

**The two mistakes:**

- A daemon that forks, declared `Type=simple`: systemd watches the parent, the parent exits immediately, and systemd thinks the service died. Symptom: it starts and instantly shows `failed` or restarts in a loop.
- A foreground program declared `Type=forking`: systemd waits for a fork that never happens, then times out. Symptom: it hangs for 90 seconds then reports a timeout.

Modern applications should run in the foreground with `Type=simple`. If you must use `forking`, add `PIDFile=` so systemd can track the right process:

```ini
Type=forking
PIDFile=/run/myapp/myapp.pid
```

`Type=oneshot` is for scripts that do a job and exit. Add `RemainAfterExit=yes` so the unit shows as `active (exited)` afterwards rather than `inactive`:

```ini
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/apply-firewall-rules.sh
```

## `Restart=`

| Value | Restarts after |
| --- | --- |
| `no` | never (default) |
| `on-success` | a clean exit only |
| `on-failure` | non-zero exit, a signal, a timeout — **the usual choice** |
| `on-abnormal` | signal or timeout, not a non-zero exit |
| `on-watchdog` | watchdog timeout |
| `on-abort` | an uncaught signal |
| `always` | any exit at all |

```ini
Restart=on-failure
RestartSec=5s
StartLimitBurst=5
StartLimitIntervalSec=60
```

Those last two prevent an infinite restart loop: five failures in sixty seconds and systemd stops trying. Without a limit, a service that fails instantly will restart thousands of times a minute and fill the journal.

## Environment variables

```ini
Environment="VAR1=value1" "VAR2=value with spaces"
EnvironmentFile=/etc/myapp/env
EnvironmentFile=-/etc/myapp/optional-env     # the - means 'ignore if missing'
```

```bash
# /etc/myapp/env  - plain KEY=value, no export, no shell
DATABASE_URL=postgres://localhost/mydb
LOG_LEVEL=info
```

**`ExecStart=` is not run by a shell.** No pipes, no redirection, no `&&`, no globs, no variable expansion beyond systemd's own `$VAR` and `${VAR}`. If you need shell features, call a shell explicitly:

```ini
ExecStart=/bin/bash -c '/usr/local/bin/myapp | /usr/bin/logger -t myapp'
```

## Running as an unprivileged user

```ini
User=myapp
Group=myapp

# Let systemd create and own the runtime directories
RuntimeDirectory=myapp              # /run/myapp
StateDirectory=myapp                # /var/lib/myapp
CacheDirectory=myapp                # /var/cache/myapp
LogsDirectory=myapp                 # /var/log/myapp
ConfigurationDirectory=myapp        # /etc/myapp
```

Those directives create the directories with the right ownership and clean up `RuntimeDirectory` on stop. They are much better than a `mkdir` in `ExecStartPre`.

A service running as a non-root user **cannot bind to ports below 1024** unless you grant the capability:

```ini
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
```

## Sandboxing

These cost nothing and remove whole categories of risk:

| Directive | Effect |
| --- | --- |
| `NoNewPrivileges=true` | setuid binaries cannot escalate |
| `PrivateTmp=true` | its own `/tmp`, invisible to others |
| `ProtectSystem=strict` | the entire filesystem read-only except what you allow |
| `ProtectHome=true` | `/home`, `/root`, `/run/user` are empty to it |
| `ReadWritePaths=` | the exceptions to `ProtectSystem` |
| `ProtectKernelTunables=true` | `/proc/sys` read-only |
| `ProtectKernelModules=true` | cannot load modules |
| `PrivateDevices=true` | a minimal `/dev` |
| `RestrictAddressFamilies=AF_INET AF_INET6` | only these socket types |
| `SystemCallFilter=@system-service` | a seccomp allowlist |

```bash
systemd-analyze security myapp.service     # scores the unit and suggests more
systemd-analyze security                   # every service, ranked
```

`systemd-analyze security` is worth running on anything you write — it gives a numeric exposure score and names the directives that would improve it.

## Drop-ins — changing a packaged unit

```bash
sudo systemctl edit nginx.service
```

You get an empty editor; what you write becomes `/etc/systemd/system/nginx.service.d/override.conf`:

```ini
[Service]
LimitNOFILE=65536
Restart=always
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
systemctl cat nginx          # vendor file, then your drop-in
```

**To clear a list-valued directive, assign it empty first.** Directives like `ExecStart=` accumulate, so this is how you replace rather than append:

```ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/my-nginx-wrapper
```

```bash
sudo systemctl revert nginx.service      # remove all drop-ins and overrides
```

## Template units

One unit file, many instances. The `@` marks a template and `%i` is the instance name:

```bash
sudo vim /etc/systemd/system/backup@.service
```

```ini
[Unit]
Description=Backup job for %i

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh %i
```

```bash
sudo systemctl start backup@database.service
sudo systemctl start backup@webroot.service
sudo systemctl enable backup@database.service
```

| Specifier | Expands to |
| --- | --- |
| `%i` | the instance name, as given |
| `%I` | the same, with escaping undone |
| `%n` | the full unit name |
| `%H` | the hostname |
| `%u` / `%U` | the `User=` name / its UID |
| `%h` | the user's home directory |
| `%t` | the runtime directory (`/run`) |

This is how `getty@tty1.service`, `sshd@.service` and `serial-getty@ttyS0.service` work.

## Validating before you deploy

```bash
systemd-analyze verify /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
systemctl cat myapp.service
systemctl show myapp.service -p ExecStart -p User -p Type -p Restart
sudo systemctl start myapp && systemctl status myapp
sudo journalctl -xeu myapp
```

`systemd-analyze verify` catches typos in directive names, which otherwise fail silently — systemd logs a warning and ignores the line, so your setting simply has no effect.

## A complete worked deployment

"Deploy `/opt/inventory/app.py` as a service running as `inventory`, restarting on failure, listening on 8080, starting at boot."

```bash
# 1. Service account
sudo useradd -r -s /sbin/nologin -d /opt/inventory -M inventory

# 2. Application and ownership
sudo mkdir -p /opt/inventory /var/lib/inventory
sudo chown -R inventory:inventory /opt/inventory /var/lib/inventory

# 3. The unit
sudo tee /etc/systemd/system/inventory.service >/dev/null <<'EOF'
[Unit]
Description=Inventory API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=inventory
Group=inventory
WorkingDirectory=/opt/inventory
Environment="PORT=8080"
ExecStart=/usr/bin/python3 /opt/inventory/app.py
Restart=on-failure
RestartSec=5s
StateDirectory=inventory
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/inventory

[Install]
WantedBy=multi-user.target
EOF

# 4. Validate, enable, start
systemd-analyze verify /etc/systemd/system/inventory.service
sudo systemctl daemon-reload
sudo systemctl enable --now inventory

# 5. SELinux, on RHEL
sudo restorecon -Rv /opt/inventory
sudo semanage port -a -t http_port_t -p tcp 8080 2>/dev/null || \
  sudo semanage port -m -t http_port_t -p tcp 8080

# 6. Firewall
sudo firewall-cmd --add-port=8080/tcp --permanent && sudo firewall-cmd --reload

# 7. Verify properly
systemctl is-enabled inventory
systemctl is-active inventory
ss -tulpn | grep 8080
curl -s localhost:8080/health
sudo journalctl -u inventory -n 20

# 8. The real test
sudo reboot
# then: systemctl is-active inventory && curl -s localhost:8080/health
```

Steps 5 to 8 are what distinguish a complete answer. A service that runs but is blocked by SELinux or the firewall, or that does not come back after a reboot, is not deployed.

## Exam traps

1. **Wrong `Type=`.** `simple` for foreground, `forking` for daemons, `oneshot` for scripts.
2. **Shell syntax in `ExecStart=`.** No pipes or redirection without an explicit shell.
3. **No `daemon-reload`** after writing the file.
4. **Missing `[Install]`** means the unit cannot be enabled.
5. **A non-root `User=` binding a low port** without `AmbientCapabilities`.
6. **Relative paths.** `ExecStart` needs an absolute path.
7. **A typo in a directive name** is silently ignored. Run `systemd-analyze verify`.
8. **Appending to `ExecStart=` in a drop-in** without the empty assignment first.
