# Container networking

## Network modes

| Mode | Behaviour |
| --- | --- |
| **`bridge`** | **the default for rootful** — a private network, NAT to the host |
| **`slirp4netns`** | the old rootless default — userspace networking, slow |
| **`pasta`** | **the modern rootless default** (Podman 5+) — much faster |
| `host` | **no isolation** — the container uses the host's network stack |
| `none` | loopback only |
| `container:NAME` | share another container's network namespace |
| `macvlan` / `ipvlan` | the container gets an address **on the physical LAN** |

```bash
podman run -d --network bridge nginx
podman run -d --network host nginx            # binds host ports directly
podman run -d --network none alpine sleep 300
podman run -d --network container:web alpine  # shares web's network

podman info --format '{{.Host.NetworkBackend}}'
#   netavark                                   (CNI on older versions)
```

**`--network host` removes network isolation entirely.** The container binds host ports directly with no `-p`, which is occasionally what you want for a monitoring agent and almost never what you want for an application.

## Publishing ports

```bash
podman run -d -p 8080:80 nginx                # host 8080 -> container 80
podman run -d -p 127.0.0.1:8080:80 nginx      # LOOPBACK ONLY - safer default
podman run -d -p 8080:80/udp nginx
podman run -d -p 8080-8090:80-90 nginx        # a range
podman run -d -p 80 nginx                     # random host port
podman run -d -P nginx                        # publish every EXPOSEd port

podman port web
#   80/tcp -> 0.0.0.0:8080
ss -tulpn | grep 8080
```

**`-p 8080:80` binds `0.0.0.0` and is reachable from the network.** If the service is only for the host, write `-p 127.0.0.1:8080:80`. A great many containers are exposed to the internet by this one omission.

**Publishing a port does not open the firewall.**

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
# Ubuntu
sudo ufw allow 8080/tcp
```

## Custom networks and container DNS

```bash
podman network create appnet
podman network create --subnet 10.89.1.0/24 --gateway 10.89.1.1 appnet
podman network create --internal isolated     # NO outbound access
podman network ls
podman network inspect appnet
podman network rm appnet
podman network prune

podman run -d --name db  --network appnet postgres:16
podman run -d --name web --network appnet -p 8080:80 nginx

# Containers on a user-defined network resolve each other BY NAME
podman exec web getent hosts db
#   10.89.1.3       db
podman exec web curl -sS http://db:5432 2>&1 | head -1
```

**Name resolution works on user-defined networks, not on the default one.** This is the main reason to create a network rather than using the default bridge: your application can connect to `db:5432` instead of hunting for an IP address that changes on every restart.

```bash
# Aliases, and joining several networks
podman run -d --name db --network appnet:alias=database,alias=postgres postgres:16
podman network connect backend db
podman network disconnect appnet db
podman inspect db --format '{{json .NetworkSettings.Networks}}' | jq 'keys'
```

## Rootless networking

```bash
podman unshare --rootless-netns ip addr
podman info --format '{{.Host.RootlessNetworkCmd}}'
#   pasta
```

Three consequences of rootless networking that surprise people:

**1. Ports below 1024 are not bindable by default.**

```bash
podman run -d -p 80:80 nginx
#   Error: rootlessport cannot expose privileged port 80

sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80
echo 'net.ipv4.ip_unprivileged_port_start=80' | \
  sudo tee /etc/sysctl.d/99-rootless.conf
```

**2. The container sees the wrong source address for incoming connections.** With `slirp4netns` every client appears to be `10.0.2.100`; `pasta` preserves the real address, which is one of the main reasons it replaced it.

```bash
# Preserve source addresses with slirp4netns
podman run -d --network slirp4netns:port_handler=slirp4netns -p 8080:80 nginx
```

**3. Reaching the host from inside a container** needs a special name.

```bash
podman run --rm alpine ping -c1 host.containers.internal
podman run --rm --add-host=host.docker.internal:host-gateway alpine \
  ping -c1 host.docker.internal
```

## macvlan — a real address on the LAN

```bash
podman network create -d macvlan \
  --subnet 192.168.1.0/24 \
  --gateway 192.168.1.1 \
  -o parent=enp0s3 \
  lan

podman run -d --name web --network lan --ip 192.168.1.50 nginx
ping 192.168.1.50                      # from ANOTHER machine - it works
```

**The host itself cannot reach a macvlan container.** That is a kernel limitation, not a configuration error: traffic from the parent interface to a macvlan child on the same interface is not bridged. Use a second macvlan interface on the host if you need it.

## Inspecting and debugging

```bash
podman inspect web --format '{{.NetworkSettings.IPAddress}}'
podman inspect web --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}}: {{$v.IPAddress}}{{"\n"}}{{end}}'
podman port web
podman network inspect appnet | jq '.[0].subnets'

# From inside
podman exec web ip addr
podman exec web ip route
podman exec web cat /etc/resolv.conf
podman exec web getent hosts db

# When the image has no tools
podman run --rm -it --network container:web nicolaka/netshoot ss -tulpn
podman run --rm -it --network container:web nicolaka/netshoot tcpdump -ni any

# From the host
sudo nsenter -t $(podman inspect -f '{{.State.Pid}}' web) -n ss -tulpn
ip -brief addr | grep -E 'podman|cni|veth'
sudo nft list ruleset | grep -A5 netavark
```

**`--network container:web` with a debugging image is the technique to remember.** It puts `netshoot` inside the target's network namespace, giving you `tcpdump`, `dig` and `ss` against a container that contains none of them.

## A complete worked task

"Run a web application and a database on a private network. The database must not be reachable from outside the host; the application must be."

```bash
# 1. A private network
podman network create appnet --subnet 10.89.5.0/24
podman network inspect appnet | jq -r '.[0].subnets[0].subnet'

# 2. The database: on the network, NO published port
podman volume create pgdata
podman run -d --name db \
  --network appnet \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=app \
  docker.io/library/postgres:16

# 3. The application: on the same network, port published to the host
podman run -d --name web \
  --network appnet \
  -p 8080:80 \
  -e DB_HOST=db \
  docker.io/library/nginx:1.25

# 4. Prove name resolution works between them
podman exec web getent hosts db
#   10.89.5.3       db
podman exec db getent hosts web
#   10.89.5.4       web

# 5. Prove the app reaches the database
podman exec web sh -c 'nc -zv db 5432' 2>&1
#   db (10.89.5.3:5432) open

# 6. Prove the database is NOT exposed - the actual requirement
podman port db
#   (no output)
ss -tulpn | grep 5432 || echo "5432 not listening on the host"
nc -zv localhost 5432 2>&1 | tail -1
#   connection refused

# 7. Prove the app IS exposed
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:8080/
#   200
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload
#   then from another machine:
#   curl -sS http://thishost:8080/

# 8. Prove the isolation holds when the IP changes
podman restart db
sleep 3
podman inspect db --format '{{.NetworkSettings.Networks.appnet.IPAddress}}'
podman exec web getent hosts db        # the NAME still resolves
```

Step 8 is the point of using a named network: the address changed and nothing broke, because the application connects to `db`, not to an address.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Containers cannot resolve each other by name | they are on the **default** network; create one |
| `port is already allocated` | another container or host process has it |
| Cannot bind a port below 1024 rootless | `net.ipv4.ip_unprivileged_port_start` |
| Reachable from the host, not from the network | the **firewall**, or bound to `127.0.0.1` |
| Every client appears as the same IP | `slirp4netns`; switch to `pasta` |
| No outbound network from a container | `--internal` network, or host forwarding is off |
| Host cannot reach a macvlan container | expected; a kernel limitation |
| DNS fails inside the container | check `/etc/resolv.conf` and `aardvark-dns` |

```bash
podman network ls
podman network inspect <net>
podman inspect <ctr> --format '{{json .NetworkSettings}}' | jq
podman exec <ctr> cat /etc/resolv.conf
systemctl status aardvark-dns 2>/dev/null
ps aux | grep aardvark
sysctl net.ipv4.ip_forward
sudo nft list ruleset | grep -i netavark | head
```

**`aardvark-dns` is the process that answers container name lookups.** If name resolution between containers stops working, check that it is running and that the containers really are on a user-defined network.

## Exam traps

1. **Expecting name resolution on the default network.** Create a network.
2. **`-p 8080:80` when `-p 127.0.0.1:8080:80` was meant**, exposing a service publicly.
3. **Publishing a port and forgetting the firewall.**
4. **Binding a privileged port rootless** without the sysctl.
5. **Publishing a database port** that nothing outside needs.
6. **Using `--network host`** to avoid thinking about ports.
7. **Hard-coding a container IP address** instead of using its name.
