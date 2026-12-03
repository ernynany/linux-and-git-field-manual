# Container concepts

## What a container actually is

A container is **an ordinary Linux process** with a restricted view of the system. There is no virtual machine, no hypervisor and no guest kernel. The kernel gives each container its own view of the filesystem, the process table, the network and the hostname, and limits what resources it may consume.

```bash
# Prove it: a container is just a process on the host
podman run -d --name web nginx
ps -ef | grep nginx                 # visible on the HOST process list
sudo lsns -p $(pgrep -f 'nginx: master' | head -1)
#   NS TYPE   NPROCS PID COMMAND
#   4026533... mnt      3  2341 nginx: master process
#   4026533... uts      3  2341
#   4026533... pid      3  2341
```

|  | Virtual machine | Container |
| --- | --- | --- |
| Runs | a **full guest OS with its own kernel** | **a process on the host kernel** |
| Isolation | hardware-level, via the hypervisor | kernel namespaces |
| Boot time | 30–60 seconds | **milliseconds** |
| Overhead | hundreds of MB, a full OS | megabytes |
| Density per host | tens | hundreds |
| Kernel | its own | **shared with the host** |
| Can run a different OS kernel | **yes** — Windows on Linux | no |
| Blast radius of a kernel exploit | that VM | **the whole host** |

**Containers share the host kernel. That is the whole trade-off.** It is why they start instantly and why a kernel vulnerability is a far more serious matter inside a container than inside a VM. For hostile multi-tenant workloads, that difference is the reason people still use VMs.

## The kernel features behind it

**Namespaces** give a process its own view of a global resource.

| Namespace | Isolates |
| --- | --- |
| `mnt` | the filesystem tree |
| `pid` | the process table — the container's first process is **PID 1** |
| `net` | interfaces, routes, firewall rules, ports |
| `uts` | hostname and domain name |
| `ipc` | shared memory and semaphores |
| **`user`** | **UID and GID mapping — what makes rootless containers possible** |
| `cgroup` | the cgroup hierarchy itself |
| `time` | the system clock offset |

```bash
lsns                                       # every namespace on the host
lsns -t net                                # just network namespaces
sudo nsenter -t <pid> -n ip addr           # run a command inside one
podman run --rm alpine ps aux
#   PID   USER     COMMAND
#   1     root     ps aux                  <- PID 1 inside the container
```

**cgroups** limit and account for resources.

```bash
podman run -d --name limited \
  --memory 512m --cpus 1.5 --pids-limit 100 nginx

podman stats --no-stream
#   NAME     CPU %   MEM USAGE/LIMIT   MEM %   NET IO    PIDS
#   limited  0.12%   12.4MB / 512MB    2.42%   1.2kB/0B  3

systemd-cgls | head -30
cat /sys/fs/cgroup/user.slice/.../memory.max
```

**Capabilities, seccomp and SELinux** restrict what the process may do even as root inside the container.

```bash
podman run --rm alpine capsh --print | head -2
podman inspect web --format '{{.HostConfig.CapDrop}}'
podman run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx
```

**Namespaces decide what you can see; cgroups decide how much you can use; capabilities and SELinux decide what you can do.** All three together are "a container" — there is no single kernel feature by that name.

## Images and layers

| Term | Meaning |
| --- | --- |
| **Image** | a read-only template: a filesystem plus metadata |
| **Container** | a **running (or stopped) instance** of an image, with a writable layer on top |
| **Layer** | one filesystem diff; images are stacks of them |
| **Registry** | where images are stored and fetched from |
| **Repository** | all the tags of one image name |
| **Tag** | a label for a version — `nginx:1.25`, `nginx:latest` |
| **Digest** | the immutable `sha256:` content hash |
| **Containerfile** | the build recipe (`Dockerfile` is the same thing) |

```bash
podman images
podman image tree nginx                     # the layer stack
podman inspect nginx --format '{{.RootFS.Layers}}'
podman history nginx
#   ID   CREATED      CREATED BY                      SIZE
#   ...  2 weeks ago  CMD ["nginx" "-g" "daemon off;"] 0B
#   ...  2 weeks ago  EXPOSE 80                        0B
#   ...  2 weeks ago  RUN apt-get install nginx        64MB
```

**The image is immutable; the container adds a thin writable layer.** Anything written inside a container goes into that layer and **disappears when the container is removed**. That is the single most important practical consequence, and it is why volumes exist.

```bash
podman run --name tmp alpine sh -c 'echo hello > /data.txt'
podman start -a tmp && podman exec tmp cat /data.txt   # still there
podman rm tmp                                          # ... and now it is gone
```

**Always pin a tag, and prefer a digest in production.** `latest` is not a version; it is whatever was pushed most recently, and it changes under you.

```bash
podman pull nginx:1.25.3                             # a real version
podman pull nginx@sha256:abc123...                   # immutable
podman inspect nginx:1.25.3 --format '{{index .RepoDigests 0}}'
```

## OCI — why the tools interoperate

The **Open Container Initiative** standardises the image format and the runtime interface, which is why an image built by Docker runs under Podman and vice versa.

| Layer | Examples |
| --- | --- |
| Image spec | the format of layers and metadata |
| Runtime spec | how to start a container from a bundle |
| Low-level runtime | **`runc`**, **`crun`** (faster, default on RHEL) |
| High-level engine | **`podman`**, `docker`, `containerd`, `CRI-O` |
| Build tools | `buildah`, `docker build`, `buildkit` |
| Image management | `skopeo` |
| Orchestration | Kubernetes, OpenShift, Nomad |

```bash
podman info --format '{{.Host.OCIRuntime.Name}}'
#   crun
podman --version && buildah --version && skopeo --version
```

**Podman's toolset is three programs, not one.** `podman` runs containers, `buildah` builds images with finer control than a Containerfile allows, and `skopeo` moves and inspects images between registries without pulling them.

```bash
skopeo inspect docker://docker.io/library/nginx:1.25
skopeo copy docker://nginx:1.25 docker://registry.internal/nginx:1.25
skopeo list-tags docker://docker.io/library/nginx | head
```

## Where containers are the wrong answer

| Use a container for | Use something else for |
| --- | --- |
| A stateless application process | a database you have not planned storage for |
| Reproducible build and test environments | anything needing a different kernel |
| Packaging an app with its dependencies | hostile multi-tenant isolation (use VMs) |
| Scaling identical workers horizontally | a desktop environment |
| Short-lived jobs | kernel modules and hardware drivers |

**A container is not a lightweight VM, and treating it as one causes most container problems.** Running `systemd`, `sshd`, `cron` and an application in one container recreates every operational difficulty you were trying to escape. One process per container, logs to stdout, configuration from the environment, state in a volume.

## Installing the tools

```bash
# RHEL / Fedora / Rocky / Alma
sudo dnf install -y podman buildah skopeo
sudo dnf install -y container-tools        # the whole group

# Debian / Ubuntu
sudo apt install -y podman buildah skopeo

podman info
podman info --format '{{.Host.Security.Rootless}}'
#   true
```

**No daemon to enable.** `systemctl status podman` shows an inactive socket unit, and that is correct — Podman needs no running service to work.

```bash
systemctl status podman.socket             # only needed for the Docker-compatible API
systemctl --user status podman.socket      # the rootless equivalent
```

## Exam traps

1. **Expecting a container to keep data after `podman rm`.** It does not.
2. **Using `:latest`** and being surprised when the version changes.
3. **Treating a container as a small VM** — one process, not an init system.
4. **Looking for a Podman daemon** to restart when something misbehaves.
5. **Assuming container isolation equals VM isolation.** It does not; the kernel is shared.
6. **Installing Docker on RHEL** when Podman is the supported tool.
