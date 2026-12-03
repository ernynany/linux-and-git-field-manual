# Pods, Quadlet and systemd

## Pods

A **pod** is a group of containers sharing a network namespace, an IPC namespace and a lifecycle. It is the same concept Kubernetes uses, and Podman is named for it.

```bash
podman pod create --name app -p 8080:80
podman pod ls
#   POD ID  NAME  STATUS   INFRA ID  # OF CONTAINERS
#   a1b2c3  app   Running  d4e5f6    1

podman run -d --pod app --name web nginx
podman run -d --pod app --name cache redis

# Containers in a pod share localhost
podman exec web curl -sS http://localhost:6379 2>&1 | head -1
podman exec web nc -zv localhost 6379
```

**Containers in a pod reach each other on `localhost`.** They share one network namespace, so there is no inter-container networking to configure and no name resolution needed.

```bash
podman pod ps
podman pod inspect app
podman pod stop app
podman pod start app
podman pod restart app
podman pod rm -f app                      # removes every container in it
podman pod stats
podman ps --pod                           # show which pod each container is in
```

**Publish ports on the pod, not on the containers inside it.** `podman pod create -p 8080:80` owns the port; a `-p` on a container joining a pod is an error.

Every pod has an **infra container** (`k8s.gcr.io/pause` or `localhost/podman-pause`) that holds the namespaces open so individual containers can come and go without the pod losing its address.

```bash
podman ps -a --pod | grep infra
#   abc123  localhost/podman-pause:4.9  ...  a1b2c3-infra  app
```

## Generating and replaying Kubernetes YAML

```bash
podman generate kube app > app-pod.yaml
cat app-pod.yaml

podman pod rm -f app
podman play kube app-pod.yaml             # recreate it
podman play kube --down app-pod.yaml      # tear it down
podman play kube https://example.com/manifest.yaml
```

**`podman generate kube` is the bridge to Kubernetes.** Develop with pods locally, generate the manifest, and the same definition runs on a cluster.

## Quadlet — the right way to run containers as services

**`--restart=always` does not survive a reboot under Podman**, because there is no daemon to restart anything. The answer is a systemd unit, and since Podman 4.4 you write that unit as a **Quadlet** file rather than generating one.

|  | `podman generate systemd` | **Quadlet** |
| --- | --- | --- |
| Status | **deprecated** | the current way |
| You write | a container, then generate a unit | **a `.container` file** |
| Updating | regenerate and reinstall | edit the file, `daemon-reload` |
| Readability | a wall of `podman run` flags | declarative key/value |

```ini
# ~/.config/containers/systemd/web.container          (rootless)
# /etc/containers/systemd/web.container               (rootful)
[Unit]
Description=nginx web server
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/library/nginx:1.25.3
ContainerName=web
PublishPort=8080:80
Volume=web-content:/usr/share/nginx/html:Z
Environment=NGINX_HOST=example.com
Secret=dbpass,type=env,target=DB_PASSWORD
User=1001
HealthCmd=curl -sf http://localhost/ || exit 1
HealthInterval=30s
Memory=512m
PodmanArgs=--cap-drop=ALL --cap-add=NET_BIND_SERVICE
AutoUpdate=registry

[Service]
Restart=always
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

```bash
# Rootless
systemctl --user daemon-reload
systemctl --user start web                # note: 'web', not 'web.container'
systemctl --user status web
journalctl --user -u web -f
loginctl enable-linger "$USER"            # REQUIRED for boot start

# Rootful
sudo systemctl daemon-reload
sudo systemctl start web
sudo systemctl status web
```

**The service name drops the `.container` suffix.** A file called `web.container` produces a unit called `web.service`.

**`WantedBy=default.target` for rootless; `multi-user.target` for rootful.** Getting this wrong means the container does not start at boot and nothing says why.

## Quadlet for volumes, networks and pods

```ini
# ~/.config/containers/systemd/appdata.volume
[Volume]
VolumeName=appdata
Driver=local
```

```ini
# ~/.config/containers/systemd/appnet.network
[Network]
NetworkName=appnet
Subnet=10.89.5.0/24
Gateway=10.89.5.1
```

```ini
# ~/.config/containers/systemd/app.pod
[Pod]
PodName=app
PublishPort=8080:80
Network=appnet.network
```

```ini
# ~/.config/containers/systemd/db.container
[Unit]
Description=PostgreSQL

[Container]
Image=docker.io/library/postgres:16
Pod=app.pod
Volume=appdata.volume:/var/lib/postgresql/data
Environment=POSTGRES_DB=app
Secret=pgpass,type=env,target=POSTGRES_PASSWORD

[Service]
Restart=always

[Install]
WantedBy=default.target
```

**Quadlet resolves the dependencies for you.** Referring to `appdata.volume` and `appnet.network` makes systemd create them before the container starts, in the right order, with no `After=` lines to write.

## Automatic updates

```bash
# In the .container file
AutoUpdate=registry        # check the registry for a newer image digest
AutoUpdate=local           # use a locally rebuilt image
```

```bash
systemctl --user enable --now podman-auto-update.timer
sudo systemctl enable --now podman-auto-update.timer

podman auto-update --dry-run
#   UNIT         CONTAINER  IMAGE              POLICY    UPDATED
#   web.service  web        nginx:1.25.3       registry  pending
podman auto-update

# If the new image fails its health check, Podman rolls back automatically
systemctl --user status web
```

**Auto-update rolls back on a failed health check**, which is the reason to define one. Without a health check it has no way to tell a broken deployment from a working one.

## Running a pod as a service

```bash
mkdir -p ~/.config/containers/systemd

cat > ~/.config/containers/systemd/appnet.network <<'EOF'
[Network]
NetworkName=appnet
EOF

cat > ~/.config/containers/systemd/pgdata.volume <<'EOF'
[Volume]
VolumeName=pgdata
EOF

cat > ~/.config/containers/systemd/db.container <<'EOF'
[Unit]
Description=Application database

[Container]
Image=docker.io/library/postgres:16
ContainerName=db
Network=appnet.network
Volume=pgdata.volume:/var/lib/postgresql/data
Environment=POSTGRES_DB=app POSTGRES_PASSWORD=secret
HealthCmd=pg_isready -U postgres
HealthInterval=30s

[Service]
Restart=always

[Install]
WantedBy=default.target
EOF

cat > ~/.config/containers/systemd/web.container <<'EOF'
[Unit]
Description=Application web tier
Requires=db.service
After=db.service

[Container]
Image=docker.io/library/nginx:1.25.3
ContainerName=web
Network=appnet.network
PublishPort=8080:80
Environment=DB_HOST=db
HealthCmd=curl -sf http://localhost/ || exit 1
HealthInterval=30s

[Service]
Restart=always

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user start web                 # db starts first, via Requires=
systemctl --user list-units 'db*' 'web*'
```

## A complete worked task

"Run an application as a rootless service that starts at boot, restarts on failure, and is verified to survive a reboot."

```bash
# 1. Linger, so the user's services run without a login
loginctl enable-linger "$USER"
loginctl show-user "$USER" --property=Linger
#   Linger=yes

# 2. The Quadlet definitions
mkdir -p ~/.config/containers/systemd

cat > ~/.config/containers/systemd/content.volume <<'EOF'
[Volume]
VolumeName=content
EOF

cat > ~/.config/containers/systemd/web.container <<'EOF'
[Unit]
Description=nginx web server
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/library/nginx:1.25.3
ContainerName=web
PublishPort=8080:80
Volume=content.volume:/usr/share/nginx/html:Z
HealthCmd=curl -sf http://localhost/ >/dev/null || exit 1
HealthInterval=30s
HealthStartPeriod=10s
Memory=256m
PodmanArgs=--cap-drop=ALL --cap-add=NET_BIND_SERVICE --no-new-privileges
AutoUpdate=registry

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
EOF

# 3. Load and start
systemctl --user daemon-reload
systemctl --user start web
systemctl --user status web --no-pager

# 4. Content into the volume
echo '<h1>managed by systemd</h1>' | \
  podman exec -i web tee /usr/share/nginx/html/index.html >/dev/null
curl -sS http://localhost:8080/
#   <h1>managed by systemd</h1>

# 5. Confirm it is a real systemd service
systemctl --user is-enabled web
#   generated          <- Quadlet units report 'generated'; that is correct
systemctl --user cat web | head -20
journalctl --user -u web -n 20 --no-pager

# 6. Prove it restarts on failure
podman stop web
sleep 12
systemctl --user is-active web
#   active
curl -sS http://localhost:8080/

# 7. Prove it survives a REBOOT - the actual requirement
sudo reboot
# ... after it comes back, WITHOUT logging in as the user ...
ssh host 'systemctl --user -M alice@ is-active web'
#   active
curl -sS http://host:8080/

# 8. Automatic updates
systemctl --user enable --now podman-auto-update.timer
podman auto-update --dry-run
```

Step 7 is the requirement. `--restart=always` alone would have failed it; `enable-linger` plus a Quadlet unit passes.

## Migrating from `generate systemd`

```bash
# The old, deprecated way - you may still meet it
podman generate systemd --new --name --files web
mv container-web.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now container-web

# Convert to Quadlet: read the generated ExecStart and translate it
systemctl --user cat container-web | grep ExecStart
```

| `podman run` flag | Quadlet key |
| --- | --- |
| `--name` | `ContainerName=` |
| `-p` | `PublishPort=` |
| `-v` | `Volume=` |
| `-e` | `Environment=` |
| `--network` | `Network=` |
| `--user` | `User=` |
| `--memory` | `Memory=` |
| `--health-cmd` | `HealthCmd=` |
| `--pod` | `Pod=` |
| anything else | `PodmanArgs=` |

## Troubleshooting

```bash
systemctl --user daemon-reload
systemctl --user status web
journalctl --user -u web -n 50 --no-pager
systemctl --user cat web                        # the GENERATED unit
/usr/libexec/podman/quadlet -dryrun -user       # what Quadlet produces
/usr/libexec/podman/quadlet -dryrun             # rootful
loginctl show-user "$USER" --property=Linger
podman ps -a
```

| Symptom | Cause |
| --- | --- |
| `Unit web.service not found` | wrong directory, or no `daemon-reload` |
| Does not start at boot | no `enable-linger`, or wrong `WantedBy=` |
| Starts, then immediately stops | the container exits; read `journalctl -u` |
| `systemctl --user enable web` fails | Quadlet units are generated; `start` is enough with `[Install]` |
| Changes ignored | `daemon-reload` not run |
| Auto-update does nothing | no `AutoUpdate=` key, or the timer is not enabled |
| Rolled back after an update | the health check failed — working as intended |

**`/usr/libexec/podman/quadlet -dryrun -user` prints the unit files Quadlet would generate**, which is the fastest way to find a typo in a `.container` file.

## Exam traps

1. **Relying on `--restart=always`** to survive a reboot.
2. **No `loginctl enable-linger`** for a rootless service.
3. **Wrong `WantedBy=`** — `default.target` rootless, `multi-user.target` rootful.
4. **Files in the wrong directory** — `~/.config/containers/systemd/` or `/etc/containers/systemd/`.
5. **Forgetting `systemctl daemon-reload`.**
6. **Using the service name with `.container`** instead of without.
7. **Publishing a port on a container inside a pod** instead of on the pod.
8. **Using the deprecated `podman generate systemd`** for new work.
9. **`AutoUpdate=registry` with no health check**, so a broken image is never rolled back.
