# Docker and compose

## The differences that matter

|  | Docker | Podman |
| --- | --- | --- |
| Architecture | **client + root daemon** | **no daemon; a fork/exec of the CLI** |
| Default privilege | root (via the daemon) | **rootless** |
| `docker` group | **equivalent to root** | no such group |
| Restart at boot | the daemon does it | **systemd must** |
| Pods | no | **yes** |
| Kubernetes YAML | no | `generate kube` / `play kube` |
| On RHEL 8+ | **not shipped** | the supported tool |
| Compose | `docker compose`, built in | `podman-compose`, or Quadlet |
| Logs | `docker logs` via the daemon | `podman logs`, or the journal |

**The command line is nearly identical.** `alias docker=podman` works for day-to-day use, and the `podman-docker` package installs that alias plus a Docker-compatible socket.

```bash
sudo dnf install -y podman-docker
docker ps                                 # actually Podman
#   Emulate Docker CLI using podman. Create /etc/containers/nodocker to quiet msg.
sudo touch /etc/containers/nodocker
```

## Installing Docker where it is the right choice

```bash
# Ubuntu / Debian - the official repository, not the distro package
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update && sudo apt install -y \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
sudo docker run --rm hello-world

# Rootless Docker, if you must use Docker
dockerd-rootless-setuptool.sh install
export DOCKER_HOST=unix:///run/user/$UID/docker.sock
```

**Adding a user to the `docker` group grants them root.** If you do it, understand that you have made them an administrator; there is no middle ground.

```bash
sudo usermod -aG docker alice             # alice is now effectively root
# The safer alternative:
sudo -u alice dockerd-rootless-setuptool.sh install
```

## Docker Compose

```yaml
# compose.yaml  (docker-compose.yml is the older name)
services:
  db:
    image: docker.io/library/postgres:16
    container_name: app-db
    environment:
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/pgpass
    secrets:
      - pgpass
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M

  web:
    image: docker.io/library/nginx:1.25.3
    container_name: app-web
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro,Z
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro,Z
    networks:
      - backend
      - frontend
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  pgdata:

networks:
  backend:
    internal: true
  frontend:

secrets:
  pgpass:
    file: ./secrets/pgpass.txt
```

```bash
docker compose up -d                      # start everything
docker compose up -d --build              # rebuild first
docker compose ps
docker compose logs -f
docker compose logs -f web
docker compose exec web sh
docker compose restart web
docker compose stop
docker compose down                       # stop and remove containers + networks
docker compose down -v                    # ... AND the volumes. Careful.
docker compose config                     # the merged, validated configuration
docker compose pull
docker compose top
```

**`depends_on` with `condition: service_healthy` is the only form worth using.** Plain `depends_on` waits for the container to *start*, not for the service inside it to be ready, which is why applications so often fail on their first database connection.

**`docker compose down -v` deletes your volumes.** It is one character away from `down`, and it is how people lose development databases.

## Compose with Podman

Three options, in increasing order of how well they work:

```bash
# 1. podman-compose - a Python reimplementation, mostly compatible
sudo dnf install -y podman-compose
podman-compose up -d
podman-compose ps
podman-compose down

# 2. Real docker-compose against Podman's socket
systemctl --user enable --now podman.socket
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock
docker compose up -d                      # the real tool, Podman underneath

# 3. Convert it to Quadlet - the right answer for a server
podman-compose generate systemd 2>/dev/null || true
# ... or translate by hand, service by service, as .container files
```

**Compose is a development tool.** On a server, a Quadlet unit per service gives you systemd's dependency ordering, restart policy, resource control, journal integration and boot behaviour, none of which Compose provides.

## Converting Compose to Quadlet

| Compose key | Quadlet |
| --- | --- |
| `image:` | `Image=` |
| `container_name:` | `ContainerName=` |
| `ports:` | `PublishPort=` |
| `volumes:` | `Volume=` |
| `environment:` | `Environment=` |
| `networks:` | `Network=name.network` |
| `depends_on:` | `Requires=` and `After=` in `[Unit]` |
| `restart:` | `Restart=` in `[Service]` |
| `healthcheck:` | `HealthCmd=`, `HealthInterval=` |
| `deploy.resources.limits` | `Memory=`, `CPUQuota=` |
| `secrets:` | `Secret=` |

```bash
# A one-off run of a compose stack, converted
podman play kube <(podman-compose convert 2>/dev/null)   # where supported
```

## Docker commands you will still meet

```bash
docker system df
docker system prune -a --volumes
docker stats
docker inspect <name>
docker logs --tail 100 -f <name>
docker exec -it <name> sh
docker builder prune
docker buildx build --platform linux/amd64,linux/arm64 -t app:1.0 --push .
docker context ls
docker info --format '{{.ServerVersion}} {{.Driver}}'

# The daemon, which Podman does not have
sudo systemctl status docker
sudo journalctl -u docker -n 50
cat /etc/docker/daemon.json
```

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "storage-driver": "overlay2",
  "default-address-pools": [{"base": "172.30.0.0/16", "size": 24}],
  "live-restore": true,
  "userns-remap": "default",
  "no-new-privileges": true
}
```

**`log-opts` with `max-size` is not the default, and its absence fills disks.** A chatty container's `json-file` log grows without limit until `/var/lib/docker` is full.

**`live-restore: true` lets containers keep running while the daemon restarts**, which removes one of Docker's most annoying properties. `userns-remap` gives you something close to rootless isolation.

## A worked migration

"Move a two-service Compose stack onto a RHEL server with Podman and systemd."

```bash
# 1. Read what Compose actually resolves to
docker compose config > resolved.yaml
less resolved.yaml

# 2. Create the Quadlet equivalents
mkdir -p ~/.config/containers/systemd

cat > ~/.config/containers/systemd/backend.network <<'EOF'
[Network]
NetworkName=backend
Internal=true
EOF

cat > ~/.config/containers/systemd/pgdata.volume <<'EOF'
[Volume]
VolumeName=pgdata
EOF

printf '%s' "$(openssl rand -base64 24)" | podman secret create pgpass -

cat > ~/.config/containers/systemd/db.container <<'EOF'
[Unit]
Description=app database

[Container]
Image=docker.io/library/postgres:16
ContainerName=app-db
Network=backend.network
Volume=pgdata.volume:/var/lib/postgresql/data
Environment=POSTGRES_DB=app
Secret=pgpass,type=env,target=POSTGRES_PASSWORD
HealthCmd=pg_isready -U postgres
HealthInterval=10s
HealthRetries=5
Memory=512m

[Service]
Restart=unless-stopped

[Install]
WantedBy=default.target
EOF

cat > ~/.config/containers/systemd/web.container <<'EOF'
[Unit]
Description=app web
Requires=db.service
After=db.service

[Container]
Image=docker.io/library/nginx:1.25.3
ContainerName=app-web
Network=backend.network
PublishPort=127.0.0.1:8080:80
Volume=%h/app/html:/usr/share/nginx/html:ro,Z
HealthCmd=curl -sf http://localhost/ || exit 1
HealthInterval=30s

[Service]
Restart=unless-stopped

[Install]
WantedBy=default.target
EOF

# 3. Validate before starting
/usr/libexec/podman/quadlet -dryrun -user | head -40

# 4. Start and verify
loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user start web
systemctl --user list-units 'db*' 'web*' --no-pager
curl -sS http://localhost:8080/

# 5. Prove the dependency ordering worked
journalctl --user -u db -u web --since "5 min ago" -o short-iso | head
#   db starts and becomes healthy BEFORE web

# 6. Prove it survives a reboot
sudo reboot
# ... then ...
systemctl --user is-active db web
```

`%h` in a Quadlet file expands to the user's home directory, which keeps the unit portable between users.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `Cannot connect to the Docker daemon` | the daemon is stopped, or you are not in the `docker` group |
| `docker compose` not found | the plugin is not installed; `docker-compose` (hyphen) is the old standalone |
| Compose works, `podman-compose` does not | an unsupported key; check `podman-compose --version` and the key |
| Containers lost after a daemon restart | `live-restore` is off |
| `/var/lib/docker` full | no `log-opts max-size`, plus unused images |
| Service starts before its database is ready | `depends_on` without `condition: service_healthy` |
| Volume deleted unexpectedly | somebody ran `compose down -v` |

## Exam traps

1. **Treating the `docker` group as unprivileged.**
2. **`docker compose down -v`** and losing data.
3. **`depends_on` without a health condition.**
4. **Expecting Compose to manage boot ordering** — it does not; systemd does.
5. **Installing Docker on RHEL** where Podman is supported.
6. **No log rotation** in `daemon.json`.
7. **`docker-compose` versus `docker compose`** — the hyphenated one is the deprecated standalone.
