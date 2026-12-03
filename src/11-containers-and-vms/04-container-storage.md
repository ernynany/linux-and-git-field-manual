# Container storage

## The three kinds of storage

| Kind | Lives | Survives `rm`? | Use for |
| --- | --- | --- | --- |
| **Writable layer** | inside the container | **no** | nothing you care about |
| **Named volume** | managed by Podman | **yes** | **databases, application state** |
| **Bind mount** | a host path you choose | yes | config files, development, logs |
| `tmpfs` | RAM only | no | secrets, scratch space |

**Anything written to the container's own filesystem is gone when the container is removed.** That is not a bug; it is the model. State goes in a volume.

## Named volumes

```bash
podman volume create pgdata
podman volume ls
podman volume inspect pgdata
#   "Mountpoint": "/home/alice/.local/share/containers/storage/volumes/pgdata/_data"

podman run -d --name db \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  docker.io/library/postgres:16

podman volume rm pgdata                   # must have no container using it
podman volume prune                       # all unused volumes
podman volume export pgdata -o pgdata.tar
podman volume import pgdata pgdata.tar
```

**Podman labels a named volume correctly for SELinux automatically.** That is one reason to prefer them over bind mounts on RHEL.

```bash
# Volumes with options
podman volume create --opt type=tmpfs --opt device=tmpfs --opt o=size=100m cache
podman volume create --opt type=nfs \
  --opt o=addr=10.0.0.5,rw --opt device=:/export/data nfsdata
```

## Bind mounts

```bash
podman run -d -v /host/path:/container/path:Z nginx
podman run -d -v /host/config.conf:/etc/app.conf:ro,Z nginx
podman run -d -v "$PWD":/app:Z -w /app alpine sh

# The explicit --mount form, which is clearer
podman run -d \
  --mount type=bind,source=/srv/web,target=/usr/share/nginx/html,ro,relabel=shared \
  nginx

# tmpfs - in RAM, never on disk
podman run -d --tmpfs /tmp:rw,size=64m,mode=1777 nginx
podman run -d --mount type=tmpfs,destination=/run,tmpfs-size=64m nginx
```

| Option | Means |
| --- | --- |
| `ro` / `rw` | read-only or read-write |
| **`:z`** | **shared SELinux label — several containers may use it** |
| **`:Z`** | **private SELinux label — only this container** |
| `U` | chown the source to the container's UID |
| `nosuid`, `nodev`, `noexec` | the usual mount hardening |
| `rslave`, `rshared` | mount propagation |

## SELinux and bind mounts — the `:Z` problem

This is the single most common container storage failure on RHEL.

```bash
mkdir -p /srv/web && echo hello > /srv/web/index.html
podman run -d -p 8080:80 -v /srv/web:/usr/share/nginx/html nginx
curl -sS http://localhost:8080/
#   403 Forbidden

sudo ausearch -m avc -ts recent -i | tail -3
#   avc: denied { read } for comm="nginx"
#   scontext=system_u:system_r:container_t:s0:c123,c456
#   tcontext=unconfined_u:object_r:var_t:s0 tclass=file
```

The container runs as `container_t` with a unique **MCS category pair** (`c123,c456`). It may only read files labelled `container_file_t` with a matching category. The host directory is `var_t`, so it is refused.

```bash
# The fix: :Z relabels the source with THIS container's category
podman run -d -p 8080:80 -v /srv/web:/usr/share/nginx/html:Z nginx
ls -dZ /srv/web
#   unconfined_u:object_r:container_file_t:s0:c123,c456 /srv/web
curl -sS http://localhost:8080/
#   hello
```

|  | `:z` (lowercase) | `:Z` (uppercase) |
| --- | --- | --- |
| Label applied | `container_file_t:s0` — **shared, no category** | `container_file_t:s0:cN,cM` — **private** |
| Other containers | may also access it | **cannot** |
| Use when | several containers share a directory | one container owns it |

**`:Z` on a directory the host also uses will break the host's access.** Relabelling `/var/www` with `:Z` makes it unreadable to the host's own Apache. Use `:z` for shared paths, and never use either on a system directory like `/etc` or `/home`.

```bash
# The permanent alternative: label it yourself
sudo semanage fcontext -a -t container_file_t '/srv/web(/.*)?'
sudo restorecon -Rv /srv/web
podman run -d -v /srv/web:/usr/share/nginx/html nginx   # no :Z needed

# Or turn off the check entirely - last resort, and it weakens isolation
podman run -d --security-opt label=disable -v /srv/web:/html nginx
```

## UID mapping in rootless containers

The second common storage failure: the file is readable, but by the wrong UID.

```bash
id -u
#   1000
podman unshare cat /proc/self/uid_map
#          0       1000          1
#          1     100000      65536
```

Inside a rootless container, **container root (0) maps to your UID, and container UID 1 maps to host UID 100000**, and so on. A container process running as UID 1001 writes files owned by host UID 101000.

```bash
podman run --rm -v ./data:/data:Z -u 1001 alpine touch /data/file
ls -l data/
#   -rw-r--r-- 101000 101000 0 Dec  1 14:00 file     <- not you
```

```bash
# Fix 1: let Podman chown the source for you
podman run -d -v ./data:/data:Z,U -u 1001 alpine

# Fix 2: map the container user to your host UID
podman run -d -v ./data:/data:Z --userns=keep-id alpine
podman run -d -v ./data:/data:Z --userns=keep-id:uid=1001,gid=1001 alpine

# Fix 3: work with the files from inside the user namespace
podman unshare chown 1001:1001 ./data
podman unshare ls -l ./data
```

**`podman unshare` runs a command inside your user namespace**, which is the only way to `chown` a file to a container-relative UID. `sudo chown 101000 file` works too, but `podman unshare chown 1001` says what you mean.

**`--userns=keep-id` is usually what you want for development**, where the container should read and write your own files as you.

## Backing up volume data

```bash
# Back up a named volume to a tar file
podman run --rm \
  -v pgdata:/source:ro \
  -v "$PWD":/backup:Z \
  alpine tar -czf /backup/pgdata-$(date +%F).tar.gz -C /source .

# Restore
podman volume create pgdata-new
podman run --rm \
  -v pgdata-new:/target \
  -v "$PWD":/backup:ro,Z \
  alpine tar -xzf /backup/pgdata-2026-12-01.tar.gz -C /target

# Podman's own form
podman volume export pgdata -o pgdata.tar
podman volume import pgdata-new pgdata.tar

# For a database, use the database's own tool instead
podman exec db pg_dump -U postgres mydb | gzip > mydb-$(date +%F).sql.gz
podman exec -i db psql -U postgres mydb < mydb.sql
```

**A filesystem copy of a running database's data directory is not a backup.** Use `pg_dump`, `mysqldump` or the engine's snapshot mechanism; copy the volume only when the container is stopped.

## Storage configuration

```bash
podman info --format '{{.Store.GraphDriverName}}'
#   overlay
podman info --format '{{.Store.GraphRoot}}'
podman system df
```

```toml
# ~/.config/containers/storage.conf  or  /etc/containers/storage.conf
[storage]
driver = "overlay"
runroot = "/run/containers/storage"
graphroot = "/var/lib/containers/storage"

[storage.options]
additionalimagestores = [ "/usr/lib/containers/storage" ]

[storage.options.overlay]
mountopt = "nodev,metacopy=on"
```

**Moving `graphroot` to a dedicated filesystem is worth doing on a busy host.** Container images fill `/var` quickly, and a full `/var` takes down more than containers.

```bash
# Move it properly, on RHEL with SELinux
sudo systemctl stop podman.socket 2>/dev/null
sudo mkdir -p /srv/containers
sudo rsync -aAXP /var/lib/containers/ /srv/containers/
sudo semanage fcontext -a -e /var/lib/containers /srv/containers
sudo restorecon -Rv /srv/containers
sudo sed -i 's|^graphroot.*|graphroot = "/srv/containers/storage"|' \
  /etc/containers/storage.conf
sudo podman info --format '{{.Store.GraphRoot}}'
```

## A complete worked task

"Run PostgreSQL with persistent data and a read-only configuration file from the host. Prove the data survives container replacement."

```bash
# 1. A named volume for the data
podman volume create pgdata

# 2. A host directory for configuration, labelled permanently
sudo mkdir -p /srv/pgconf
sudo tee /srv/pgconf/postgresql.conf >/dev/null <<'EOF'
listen_addresses = '*'
max_connections = 100
shared_buffers = 128MB
log_statement = 'ddl'
EOF
sudo semanage fcontext -a -t container_file_t '/srv/pgconf(/.*)?'
sudo restorecon -Rv /srv/pgconf

# 3. Run it
podman run -d --name db \
  -v pgdata:/var/lib/postgresql/data \
  -v /srv/pgconf/postgresql.conf:/etc/postgresql/postgresql.conf:ro \
  -e POSTGRES_PASSWORD=secret \
  -e PGDATA=/var/lib/postgresql/data/pgdata \
  -p 5432:5432 \
  docker.io/library/postgres:16 \
  -c config_file=/etc/postgresql/postgresql.conf

sleep 5
podman logs db | tail -3

# 4. Write some data
podman exec -i db psql -U postgres <<'EOF'
CREATE DATABASE app;
\c app
CREATE TABLE t (id serial primary key, name text);
INSERT INTO t (name) VALUES ('persisted');
EOF

podman exec db psql -U postgres -d app -c 'SELECT * FROM t;'
#    id |   name
#   ----+-----------
#     1 | persisted

# 5. DESTROY the container entirely
podman rm -f db
podman ps -a | grep db || echo "container is gone"

# 6. Recreate it, pointing at the same volume
podman run -d --name db \
  -v pgdata:/var/lib/postgresql/data \
  -v /srv/pgconf/postgresql.conf:/etc/postgresql/postgresql.conf:ro \
  -e POSTGRES_PASSWORD=secret \
  -e PGDATA=/var/lib/postgresql/data/pgdata \
  -p 5432:5432 \
  docker.io/library/postgres:16 \
  -c config_file=/etc/postgresql/postgresql.conf

sleep 5
podman exec db psql -U postgres -d app -c 'SELECT * FROM t;'
#    id |   name
#   ----+-----------
#     1 | persisted          <- the data survived

# 7. Back it up properly
podman exec db pg_dump -U postgres app | gzip > app-$(date +%F).sql.gz
ls -lh app-*.sql.gz
```

Steps 5 and 6 are the demonstration. The container was deleted and the data is still there, because it was never in the container.

## Troubleshooting

```bash
podman inspect <name> --format '{{range .Mounts}}{{.Type}} {{.Source}} -> {{.Destination}} {{.RW}}{{"\n"}}{{end}}'
podman volume inspect <vol> --format '{{.Mountpoint}}'
ls -lZ /host/path                         # SELinux label on the source
sudo ausearch -m avc -ts recent -i | grep container
podman unshare ls -ln /host/path          # UIDs as the container sees them
podman exec <name> ls -ln /container/path
podman system df
```

| Symptom | Cause |
| --- | --- |
| `Permission denied` on a bind mount, RHEL | missing `:Z` or `:z` |
| Files owned by 100000-something | rootless UID mapping; use `:U` or `--userns=keep-id` |
| Host can no longer read the directory | `:Z` relabelled it privately |
| Data gone after `podman rm` | it was in the writable layer, not a volume |
| Volume will not delete | a container still references it; `podman rm` that first |
| `/var` full | images and volumes; `podman system df`, then prune |
| Database corrupt after a volume copy | it was copied while running |

## Exam traps

1. **No `:Z` on a bind mount** with SELinux enforcing.
2. **`:Z` on a shared or system directory**, breaking the host.
3. **Expecting data in the container to persist.**
4. **Rootless UID confusion** — files owned by 101000.
5. **Copying a live database's data directory** and calling it a backup.
6. **Not checking `podman system df`** before `/var` fills.
7. **`chown` on the host** instead of `podman unshare chown`.
