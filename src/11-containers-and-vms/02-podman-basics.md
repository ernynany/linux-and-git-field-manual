# Podman basics

## Running containers

```bash
podman run nginx                              # foreground, attached
podman run -d nginx                           # detached, prints the ID
podman run -d --name web nginx                # with a name - always name them
podman run -it alpine sh                      # interactive shell
podman run --rm alpine echo hello             # remove when it exits
podman run -d -p 8080:80 --name web nginx     # publish host:container
podman run -d --restart=always --name web nginx
```

| Flag | Does |
| --- | --- |
| `-d` | detach — run in the background |
| `-it` | interactive with a TTY — for a shell |
| **`--rm`** | **delete the container when it exits** — use it for one-off commands |
| `--name` | a stable name instead of a random one |
| `-p H:C` | publish host port H to container port C |
| `-P` | publish every `EXPOSE`d port to random host ports |
| `-v` / `--mount` | storage |
| `-e K=V` | an environment variable |
| `--env-file f` | environment variables from a file |
| `-u` | run as this user |
| `-w` | working directory inside the container |
| `--network` | which network to join |
| `--restart` | `no`, `on-failure`, `always`, `unless-stopped` |
| `--memory`, `--cpus` | resource limits |
| `--entrypoint` | override the image's entrypoint |
| `--health-cmd` | a health check command |

**Name every container you intend to keep.** `podman run -d nginx` gives you `vibrant_hopper`, and the next one gives you a different random name; scripts that reference them break constantly.

```bash
# A realistic run
podman run -d \
  --name web \
  -p 8080:80 \
  -v web-content:/usr/share/nginx/html:Z \
  -e NGINX_HOST=example.com \
  --memory 512m --cpus 1 \
  --restart=unless-stopped \
  --health-cmd 'curl -sf http://localhost/ || exit 1' \
  --health-interval 30s \
  docker.io/library/nginx:1.25
```

## Listing and inspecting

```bash
podman ps                                     # running only
podman ps -a                                  # including stopped
podman ps -a --format "table {{.Names}} {{.Status}} {{.Ports}}"
podman ps --filter status=exited
podman ps -q                                  # IDs only, for scripting
podman ps --sort created

podman inspect web                            # everything, as JSON
podman inspect web --format '{{.State.Status}}'
podman inspect web --format '{{.NetworkSettings.IPAddress}}'
podman inspect web --format '{{json .Config.Env}}' | jq
podman inspect web --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'

podman logs web
podman logs -f web                            # follow
podman logs --tail 50 --timestamps web
podman logs --since 10m web

podman top web                                # processes inside
podman stats                                  # live resource usage
podman stats --no-stream
podman port web                               # published ports
podman diff web                               # what changed vs the image
podman healthcheck run web
```

**`podman inspect --format` with a Go template is how you script against containers.** Parsing `podman ps` output breaks; the template does not.

## Lifecycle

```bash
podman stop web                               # SIGTERM, then SIGKILL after 10s
podman stop -t 30 web                         # give it 30 seconds
podman start web
podman restart web
podman kill web                               # SIGKILL immediately
podman kill -s HUP web                        # send a specific signal
podman pause web                              # freeze (cgroup freezer)
podman unpause web
podman rm web                                 # must be stopped first
podman rm -f web                              # stop and remove
podman rm -a -f                               # ALL containers
podman wait web                               # block until it exits, print the code
```

**`podman stop` sends SIGTERM and waits.** An application that ignores SIGTERM takes the full ten seconds and is then killed, which looks like a slow shutdown and is actually a bug in the application's signal handling.

## Executing inside a running container

```bash
podman exec web ls /etc/nginx
podman exec -it web sh                        # a shell inside
podman exec -it web bash                      # if the image has bash
podman exec -u root -it web sh                # as root, even if the container is not
podman exec -it -w /app web sh
podman exec web env
podman attach web                             # attach to PID 1's stdio - careful
```

**`podman exec` runs a *new* process; `podman attach` connects to PID 1.** Pressing Ctrl-C while attached signals the main process and usually stops the container. Detach with `Ctrl-P Ctrl-Q` instead.

```bash
# Debugging an image with no shell (distroless, scratch)
podman run --rm -it --pid=container:web --net=container:web \
  --cap-add SYS_PTRACE nicolaka/netshoot
```

That joins a debugging container to the target's namespaces, giving you `ss`, `tcpdump` and `strace` against a container that has none.

## Copying files

```bash
podman cp web:/etc/nginx/nginx.conf ./nginx.conf
podman cp ./index.html web:/usr/share/nginx/html/
podman cp web:/var/log/nginx/. ./logs/
```

**Files copied into a running container live in the writable layer and vanish with it.** `podman cp` is for pulling something out to look at, not for configuring a container.

## Cleaning up

```bash
podman ps -a --filter status=exited -q | xargs -r podman rm
podman container prune                        # all stopped containers
podman image prune                            # dangling images
podman image prune -a                         # ALL unused images
podman volume prune                           # unused volumes
podman network prune
podman system prune                           # containers, images, networks
podman system prune -a --volumes              # everything unused - careful

podman system df                              # what is using the space
#   TYPE          TOTAL  ACTIVE  SIZE     RECLAIMABLE
#   Images        12     3       2.4GB    1.8GB (75%)
#   Containers    8      2       124MB    98MB (79%)
#   Local Volumes 5      2       1.1GB    640MB (58%)
```

**`podman system df` before any prune.** It tells you what you are about to free, and `--volumes` is the flag that deletes data.

## Where everything lives

|  | Rootless (`~`) | Rootful (`/`) |
| --- | --- | --- |
| Images and containers | `~/.local/share/containers/storage` | `/var/lib/containers/storage` |
| Runtime state | `$XDG_RUNTIME_DIR/containers` | `/run/containers` |
| Config | `~/.config/containers/` | `/etc/containers/` |
| Registries | `~/.config/containers/registries.conf` | `/etc/containers/registries.conf` |
| Volumes | `~/.local/share/containers/storage/volumes` | `/var/lib/containers/storage/volumes` |

**Rootless and rootful Podman are completely separate worlds.** An image pulled as your user is invisible to `sudo podman`, and vice versa. This causes a great deal of confusion; `podman images` showing nothing after `sudo podman pull` is working as designed.

```bash
podman info --format '{{.Store.GraphRoot}}'
sudo podman info --format '{{.Store.GraphRoot}}'
#   /home/alice/.local/share/containers/storage
#   /var/lib/containers/storage
```

## Health checks

```bash
podman run -d --name web \
  --health-cmd 'curl -sf http://localhost/ || exit 1' \
  --health-interval 30s \
  --health-retries 3 \
  --health-start-period 10s \
  --health-timeout 5s \
  nginx

podman healthcheck run web
podman inspect web --format '{{.State.Health.Status}}'
#   healthy
podman inspect web --format '{{range .State.Health.Log}}{{.Output}}{{end}}'
podman ps --format "table {{.Names}}\t{{.Status}}"
#   NAMES  STATUS
#   web    Up 2 minutes (healthy)
```

## A complete worked task

"Run nginx serving custom content on host port 8080, with a memory limit, restarting automatically, and verify every part."

```bash
# 1. Content in a named volume
podman volume create web-content
podman volume inspect web-content --format '{{.Mountpoint}}'
echo '<h1>Hello from a container</h1>' | \
  sudo tee "$(podman volume inspect web-content --format '{{.Mountpoint}}')/index.html"

# 2. Run it
podman run -d \
  --name web \
  -p 8080:80 \
  -v web-content:/usr/share/nginx/html:Z \
  --memory 256m \
  --restart=unless-stopped \
  --health-cmd 'curl -sf http://localhost/ >/dev/null || exit 1' \
  --health-interval 30s \
  docker.io/library/nginx:1.25

# 3. Verify, one check per requirement
podman ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
#   web   Up 5 seconds (starting)   0.0.0.0:8080->80/tcp

curl -sS http://localhost:8080/
#   <h1>Hello from a container</h1>

podman inspect web --format '{{.HostConfig.Memory}}'
#   268435456                       (256MB)
podman inspect web --format '{{.HostConfig.RestartPolicy.Name}}'
#   unless-stopped

sleep 35 && podman inspect web --format '{{.State.Health.Status}}'
#   healthy

# 4. Prove the restart policy works
podman exec web nginx -s stop
sleep 3 && podman ps --filter name=web
#   ... restarted ...

# 5. Prove the data outlives the container
podman rm -f web
podman run -d --name web2 -p 8080:80 -v web-content:/usr/share/nginx/html:Z nginx:1.25
curl -sS http://localhost:8080/
#   <h1>Hello from a container</h1>      <- still there
```

Step 5 is the one that demonstrates the thing people get wrong: the content survived because it was in a **volume**, not in the container.

## Troubleshooting

```bash
podman logs <name>                            # start here, always
podman logs --tail 100 -f <name>
podman inspect <name> --format '{{.State.ExitCode}} {{.State.Error}}'
podman events --since 10m                     # what has been happening
podman run --rm -it --entrypoint sh <image>   # poke around the image
podman top <name>
podman stats --no-stream
journalctl --user -u 'podman*' -n 50          # rootless, via systemd
```

| Symptom | Cause |
| --- | --- |
| Exits immediately | the main process finished; `podman logs` says why |
| `Error: short-name resolution` | no registry in the name — use `docker.io/library/nginx` |
| `port is already allocated` | another container or host process has it |
| `permission denied` on a bind mount | missing `:Z` for SELinux, or UID mismatch |
| Cannot bind port 80 rootless | ports below 1024 need `net.ipv4.ip_unprivileged_port_start` |
| Container gone after reboot | `--restart` is not enough; needs a systemd unit |
| `podman images` empty after `sudo podman pull` | separate rootless and rootful stores |
| OOMKilled | `--memory` too low; check `podman inspect` for `OOMKilled` |

```bash
# Allow rootless binding to low ports
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80
echo 'net.ipv4.ip_unprivileged_port_start=80' | \
  sudo tee /etc/sysctl.d/99-rootless-ports.conf
```

**`--restart=always` does not survive a reboot under Podman.** There is no daemon to restart containers at boot; you need a systemd unit. That is the Quadlet section later in this chapter.

## Exam traps

1. **Not naming containers**, then losing track of them.
2. **Forgetting `--rm`** on one-off commands, accumulating stopped containers.
3. **Expecting `--restart=always` to survive a reboot** without a systemd unit.
4. **Missing `:Z`** on a bind mount with SELinux enforcing.
5. **Mixing rootless and rootful** and wondering where the image went.
6. **Using `podman attach`** and stopping the container with Ctrl-C.
7. **Short image names**, which resolve unpredictably or not at all.
