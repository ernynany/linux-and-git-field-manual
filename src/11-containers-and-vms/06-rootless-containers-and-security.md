# Rootless containers and security

## Why rootless matters

With Docker, the daemon runs as root and anyone in the `docker` group can start a container that mounts `/` and writes to `/etc/shadow`. **Membership of the `docker` group is equivalent to root**, and it is the most commonly overlooked privilege escalation on a Linux host.

```bash
# The classic demonstration - do not run this on anything you care about
docker run -v /:/host -it alpine chroot /host sh     # now you are root on the host
```

Rootless Podman removes that path entirely: there is no daemon, and the container cannot exceed the privileges of the user who started it.

|  | Rootful | Rootless |
| --- | --- | --- |
| Daemon | Docker: yes; Podman: no | no |
| Container root is | **real host root** | **your unprivileged UID** |
| Escape means | host root | your user account |
| Ports below 1024 | yes | needs a sysctl |
| Storage | `/var/lib/containers` | `~/.local/share/containers` |
| Performance | native | slightly slower networking and I/O |

## How the UID mapping works

```bash
cat /etc/subuid
#   alice:100000:65536
cat /etc/subgid
#   alice:100000:65536
```

That line grants `alice` 65,536 subordinate UIDs starting at 100000. Inside her containers:

| Container UID | Host UID |
| --- | --- |
| 0 (root) | **1000 (alice)** |
| 1 | 100000 |
| 1001 | 101000 |
| 65535 | 165534 |

```bash
podman unshare cat /proc/self/uid_map
#          0       1000          1
#          1     100000      65536

podman run --rm alpine id
#   uid=0(root) gid=0(root)        <- root INSIDE
ps -o user,pid,comm -C sleep       # ... but on the host:
#   alice   2341  sleep            <- just alice
```

**Container root is your user; everything else is a subordinate UID.** That is the whole security property.

```bash
# Grant ranges to a new user
sudo usermod --add-subuids 200000-265535 --add-subgids 200000-265535 bob
grep bob /etc/subuid /etc/subgid
podman system migrate                   # tell Podman the ranges changed

# Allow the user's containers to run when they are not logged in
sudo loginctl enable-linger alice
loginctl show-user alice --property=Linger
#   Linger=yes
```

**`loginctl enable-linger` is required for rootless containers to survive logout.** Without it, systemd kills the user's session scope and every container with it.

## Hardening a container

```bash
podman run -d \
  --name app \
  --user 1001:1001 \
  --read-only \
  --tmpfs /tmp:rw,size=64m,noexec,nosuid \
  --tmpfs /run:rw,size=16m \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt=no-new-privileges \
  --security-opt seccomp=/usr/share/containers/seccomp.json \
  --memory 512m --memory-swap 512m \
  --pids-limit 100 \
  --cpus 1.0 \
  myapp:1.0
```

| Option | Removes |
| --- | --- |
| **`--user`** | **running as root inside the container** |
| **`--read-only`** | writing anywhere except declared mounts |
| **`--cap-drop=ALL`** | **every Linux capability; add back only what is needed** |
| `--security-opt=no-new-privileges` | setuid escalation inside the container |
| `--pids-limit` | fork bombs |
| `--memory`, `--cpus` | resource exhaustion |
| `--security-opt seccomp=` | dangerous syscalls |

```bash
# What capabilities does it actually have?
podman run --rm --cap-drop=ALL alpine capsh --print | head -2
podman inspect app --format '{{.HostConfig.CapDrop}} {{.HostConfig.CapAdd}}'
podman run --rm alpine grep CapEff /proc/self/status
```

**`--read-only` plus explicit `--tmpfs` mounts is the strongest easy win.** Most applications only need to write to `/tmp` and a data volume; making everything else read-only stops a compromised process modifying its own binaries or configuration.

## What never to do

```bash
# Every one of these is an escape route
podman run --privileged ...                   # disables essentially all isolation
podman run --cap-add=SYS_ADMIN ...            # effectively root
podman run --cap-add=ALL ...
podman run -v /:/host ...                     # the whole host filesystem
podman run -v /var/run/docker.sock:/var/run/docker.sock ...   # control the engine
podman run --pid=host ...                     # see and signal host processes
podman run --network=host --privileged ...
podman run --security-opt label=disable ...   # turn off SELinux for the container
podman run --userns=host ...                  # no user namespace at all
```

**`--privileged` is not "make it work".** It disables SELinux labelling, grants all capabilities, allows device access and removes the seccomp filter. If a container needs `--privileged`, find out exactly which capability it needs and grant that one.

```bash
# Find out what it actually needs: run permissive and watch
sudo ausearch -m avc -ts recent -i | grep container
podman run --rm --cap-drop=ALL --cap-add=CHOWN,SETUID,SETGID myapp:1.0
```

## SELinux and containers

On RHEL every container runs as `container_t` with a unique MCS category pair, so containers cannot read each other's files even if the DAC permissions would allow it.

```bash
ps -eZ | grep container_t
#   system_u:system_r:container_t:s0:c123,c456 ... nginx

podman inspect web --format '{{.ProcessLabel}}'
#   system_u:system_r:container_t:s0:c123,c456
podman inspect web --format '{{.MountLabel}}'

getsebool -a | grep container
#   container_connect_any --> off
#   container_manage_cgroup --> off
#   container_use_devices --> off

sudo setsebool -P container_manage_cgroup on   # needed to run systemd in a container
```

**Two containers get different MCS categories, so one cannot read the other's volumes.** That protection disappears with `--security-opt label=disable`, which is why that flag is on the list above.

## Auditing images

```bash
# Does it run as root?
podman inspect myapp:1.0 --format '{{.Config.User}}'
#   (empty means root - fix the image)

# Vulnerability scanning
trivy image --severity HIGH,CRITICAL myapp:1.0
grype myapp:1.0
podman run --rm -v "$PWD:/src:Z" aquasec/trivy fs /src

# Secrets accidentally baked in
podman history --no-trunc myapp:1.0 | grep -iE 'password|token|key'
podman run --rm -it --entrypoint sh myapp:1.0 -c 'env'

# Image signing and verification
podman image trust show
sudo podman image trust set -t signedBy \
  -f /etc/pki/containers/registry.pub registry.internal:5000
skopeo copy --sign-by ops@example.com \
  docker://myapp:1.0 docker://registry.internal:5000/myapp:1.0
```

```toml
# /etc/containers/policy.json - require signatures
{
  "default": [{"type": "reject"}],
  "transports": {
    "docker": {
      "registry.internal:5000": [
        {"type": "signedBy", "keyType": "GPGKeys",
         "keyPath": "/etc/pki/containers/registry.pub"}
      ],
      "registry.access.redhat.com": [{"type": "insecureAcceptAnything"}]
    }
  }
}
```

**`"default": [{"type": "reject"}]` means no image runs unless a rule allows it.** It is the container equivalent of a default-deny firewall, and it stops a typo'd registry name pulling something unexpected.

## Secrets

```bash
# Podman's built-in secret store
printf 'supersecret' | podman secret create dbpass -
podman secret ls
podman secret inspect dbpass

podman run -d --secret dbpass myapp:1.0
#   mounted read-only at /run/secrets/dbpass, owned by the container user

podman run -d --secret source=dbpass,type=env,target=DB_PASSWORD myapp:1.0
podman secret rm dbpass
```

**Never pass a secret with `-e`.** It is visible in `podman inspect`, in the container's `/proc/1/environ`, and in any crash dump.

```bash
# What NOT to do
podman run -e DB_PASSWORD=secret123 myapp
podman inspect myapp --format '{{.Config.Env}}'
#   [... DB_PASSWORD=secret123 ...]          <- there it is

# Acceptable alternatives
podman run --env-file /root/.app.env myapp          # file mode 600
podman run --secret dbpass myapp                    # better
```

## A complete hardened deployment

```bash
# 1. A dedicated unprivileged user
sudo useradd -r -m -s /usr/sbin/nologin appsvc
sudo usermod --add-subuids 200000-265535 --add-subgids 200000-265535 appsvc
sudo loginctl enable-linger appsvc

# 2. A secret
sudo -u appsvc bash -c 'printf "%s" "$(openssl rand -base64 24)" | \
  podman secret create dbpass -'

# 3. Run it hardened
sudo -u appsvc podman run -d \
  --name app \
  --user 1001:1001 \
  --read-only \
  --tmpfs /tmp:rw,size=64m,noexec,nosuid,nodev \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt=no-new-privileges \
  --memory 512m --memory-swap 512m \
  --pids-limit 100 \
  --cpus 1.0 \
  --secret dbpass \
  -p 127.0.0.1:8080:8080 \
  --health-cmd 'curl -sf http://localhost:8080/health || exit 1' \
  registry.internal:5000/team/myapp:1.0

# 4. Verify EVERY control
sudo -u appsvc podman inspect app --format 'user={{.Config.User}}'
#   user=1001:1001
sudo -u appsvc podman inspect app --format 'readonly={{.HostConfig.ReadonlyRootfs}}'
#   readonly=true
sudo -u appsvc podman inspect app --format 'caps={{.HostConfig.CapDrop}}'
sudo -u appsvc podman exec app sh -c 'touch /test 2>&1' || echo "rootfs is read-only"
sudo -u appsvc podman exec app cat /run/secrets/dbpass >/dev/null && echo "secret present"
sudo -u appsvc podman inspect app --format '{{.Config.Env}}' | grep -i pass || \
  echo "no secret in the environment"

# 5. On the host, confirm it is NOT root
ps -eo user,pid,comm | grep -E 'myapp|node|python' | head
#   200999   3412  myapp             <- a subordinate UID, not root

# 6. Confirm the port is loopback-only
ss -tulpn | grep 8080
#   tcp LISTEN 127.0.0.1:8080
```

Step 5 is the demonstration: even if the application is compromised, the attacker holds an unprivileged subordinate UID with no capabilities and a read-only filesystem.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `cannot find UID/GID` | no `/etc/subuid` entry; `usermod --add-subuids` then `podman system migrate` |
| Containers die at logout | `loginctl enable-linger` not set |
| `operation not permitted` inside the container | a dropped capability it genuinely needs |
| Application cannot write | `--read-only` without a tmpfs for its scratch directory |
| Works with `--privileged`, not without | find the specific capability; do not ship `--privileged` |
| `permission denied` on a volume | SELinux label, or the UID mapping |
| Secret not found | `--secret` not passed, or created by a different user |

```bash
podman unshare cat /proc/self/uid_map
grep "^$USER:" /etc/subuid /etc/subgid
podman system migrate
loginctl show-user "$USER" --property=Linger
sudo ausearch -m avc -ts recent -i | grep container_t
podman run --rm --cap-drop=ALL alpine capsh --print
```

## Exam traps

1. **Adding a user to the `docker` group** and treating it as unprivileged.
2. **`--privileged`** to make something work.
3. **No `/etc/subuid` entry** for a new user running rootless containers.
4. **No `enable-linger`**, so containers stop at logout.
5. **Secrets in `-e`**, visible in `podman inspect`.
6. **`--security-opt label=disable`** instead of `:Z`.
7. **An image with no `USER`**, running as root inside.
8. **`--read-only` without a writable `/tmp`.**
