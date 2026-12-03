# Images and building

## Registries and image names

A fully qualified image name has four parts:

```
docker.io  /  library  /  nginx  :  1.25.3
registry      namespace   name     tag

registry.redhat.io/rhel9/nginx-120:latest
quay.io/podman/stable:v4.9
registry.internal:5000/team/app@sha256:abc123...
```

```bash
cat /etc/containers/registries.conf
```

```toml
unqualified-search-registries = ["registry.access.redhat.com", "docker.io"]

[[registry]]
location = "registry.internal:5000"
insecure = true                      # plain HTTP - lab only

[[registry]]
location = "docker.io"
[[registry.mirror]]
location = "mirror.internal:5000"
```

**Podman refuses ambiguous short names by default on RHEL** and prompts you to choose, which breaks scripts. Always write the registry.

```bash
podman pull nginx
#   ? Please select an image:
#     registry.access.redhat.com/nginx:latest
#     docker.io/library/nginx:latest

podman pull docker.io/library/nginx:1.25.3      # unambiguous
```

```bash
podman login registry.redhat.io
podman login -u alice --password-stdin quay.io < ~/.quay-token
podman logout --all
cat ${XDG_RUNTIME_DIR}/containers/auth.json     # where credentials are cached

podman search nginx
podman search --list-tags docker.io/library/nginx | head
skopeo list-tags docker://docker.io/library/nginx | jq -r '.Tags[]' | tail -20
```

## Managing images

```bash
podman images
podman images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.Created}}"
podman images --filter dangling=true
podman pull docker.io/library/nginx:1.25.3
podman pull --all-tags docker.io/library/nginx     # rarely what you want

podman inspect nginx:1.25.3
podman image tree nginx:1.25.3
podman history nginx:1.25.3 --no-trunc

podman tag nginx:1.25.3 registry.internal:5000/web/nginx:1.25.3
podman push registry.internal:5000/web/nginx:1.25.3
podman rmi nginx:1.25.3
podman rmi -f $(podman images -q)                  # everything

# Move images without a registry
podman save -o nginx.tar nginx:1.25.3
podman load -i nginx.tar
podman save --format oci-archive -o nginx.oci nginx:1.25.3

# Registry to registry, without pulling locally
skopeo copy docker://docker.io/library/nginx:1.25.3 \
            docker://registry.internal:5000/web/nginx:1.25.3
skopeo inspect docker://docker.io/library/nginx:1.25.3 | jq '.Labels'
```

**`skopeo copy` does not need local disk space for the image.** Mirroring a 2 GB image between registries with `podman pull` then `podman push` writes it to disk twice; `skopeo` streams it.

## The Containerfile

`Containerfile` and `Dockerfile` are the same format. Podman looks for both.

```dockerfile
# syntax reference
FROM docker.io/library/python:3.12-slim

LABEL maintainer="ops@example.com" \
      org.opencontainers.image.source="https://git.example.com/app" \
      org.opencontainers.image.version="2.1.0"

ARG APP_VERSION=2.1.0                 # build-time only
ENV APP_HOME=/app \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"       # runtime

WORKDIR /app

# Install dependencies FIRST, in their own layer, so they cache
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Application code LAST - it changes most often
COPY src/ ./src/

# A non-root user
RUN useradd -r -u 1001 -g root appuser && chown -R appuser:root /app
USER 1001

EXPOSE 8080
VOLUME ["/app/data"]

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request;urllib.request.urlopen('http://localhost:8080/health')"

ENTRYPOINT ["python", "-m", "src.main"]
CMD ["--port", "8080"]
```

| Instruction | Does |
| --- | --- |
| `FROM` | the base image — **always first** |
| `RUN` | execute at **build** time, creating a layer |
| `COPY` | copy from the build context |
| `ADD` | like COPY, plus URL fetch and auto-extract — **prefer COPY** |
| `WORKDIR` | set the directory for subsequent instructions |
| `ENV` | an environment variable, at build **and** run time |
| `ARG` | a variable at **build time only** |
| `USER` | run subsequent instructions and the container as this user |
| `EXPOSE` | **documentation only** — it publishes nothing |
| `VOLUME` | declare a mount point |
| **`ENTRYPOINT`** | **the executable — hard to override** |
| **`CMD`** | **default arguments — easily overridden** |
| `HEALTHCHECK` | how to tell whether it is working |
| `LABEL` | metadata |
| `ONBUILD` | run this when someone builds FROM this image |

**`ENTRYPOINT` is what runs; `CMD` is the default arguments to it.** `podman run myimage --port 9090` replaces the CMD and keeps the entrypoint. `podman run --entrypoint sh myimage` replaces the entrypoint. Use the **exec form** (`["cmd", "arg"]`) rather than shell form (`cmd arg`), because the shell form wraps the process in `/bin/sh -c` and breaks signal handling — your application never receives SIGTERM.

**`EXPOSE` publishes nothing.** It is documentation that `podman run -P` can act on. Publishing is `-p` at run time.

## Layer caching — the thing that makes builds fast

Each instruction creates a layer. A layer is reused if the instruction and everything before it are unchanged.

```dockerfile
# BAD - any source change re-installs every dependency
COPY . /app
RUN pip install -r /app/requirements.txt

# GOOD - dependencies cache until requirements.txt itself changes
COPY requirements.txt /app/
RUN pip install -r /app/requirements.txt
COPY . /app
```

**Order instructions from least to most frequently changed.** Dependencies before code; code last.

```dockerfile
# Combine RUN steps so the cleanup is in the SAME layer
RUN dnf install -y httpd && \
    dnf clean all && \
    rm -rf /var/cache/dnf

# This does NOT save space - the files exist in layer 1 forever
RUN dnf install -y httpd
RUN dnf clean all
```

**Deleting a file in a later layer does not reclaim its space.** The earlier layer still contains it, and anyone can extract it — which is also how secrets end up permanently embedded in images.

## Multi-stage builds

```dockerfile
# Stage 1: build, with the whole toolchain
FROM docker.io/library/golang:1.22 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /out/app ./cmd/app

# Stage 2: ship, with nothing but the binary
FROM registry.access.redhat.com/ubi9/ubi-micro:latest
COPY --from=builder /out/app /usr/local/bin/app
USER 1001
ENTRYPOINT ["/usr/local/bin/app"]
```

```bash
podman build -t app:2.1.0 .
podman images app
#   REPOSITORY  TAG    SIZE
#   app         2.1.0  14.2 MB         <- not 900 MB

podman build --target builder -t app:build .      # stop at a stage, for debugging
```

**Multi-stage builds are the single biggest image-size win.** The compiler, the package cache and the source code stay in the build stage and never ship.

## Building

```bash
podman build -t myapp:1.0 .
podman build -t myapp:1.0 -f Containerfile.prod .
podman build -t myapp:1.0 --build-arg APP_VERSION=2.1.0 .
podman build -t myapp:1.0 --no-cache .
podman build -t myapp:1.0 --pull .                # always refresh the base image
podman build -t myapp:1.0 --squash .              # collapse layers
podman build --platform linux/arm64 -t myapp:1.0 .
podman build -t myapp:1.0 --secret id=npmrc,src=$HOME/.npmrc .

# .containerignore (or .dockerignore) - keep the context small
cat > .containerignore <<'EOF'
.git
.gitignore
node_modules
*.log
.env
README.md
tests/
EOF
```

**A `.containerignore` matters more than it looks.** Without one, `podman build .` sends the entire directory, `.git` included, to the build — slow, and a way to leak history and credentials into an image.

**Never `COPY` a secret into an image.** Use `--secret`, which mounts it only for that `RUN` and leaves no layer:

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

## Buildah — building without a Containerfile

```bash
container=$(buildah from registry.access.redhat.com/ubi9/ubi-minimal)
buildah run $container -- microdnf install -y nginx
buildah copy $container ./index.html /usr/share/nginx/html/
buildah config --port 8080 --cmd '["nginx","-g","daemon off;"]' $container
buildah config --author "ops" --label version=1.0 $container
buildah commit $container myapp:1.0
buildah rm $container

buildah images
buildah containers
buildah bud -t myapp:1.0 .              # 'build using dockerfile' - same as podman build
```

**Buildah is scriptable in a way a Containerfile is not.** When the build needs a loop, a conditional, or data from elsewhere in your system, a shell script driving `buildah` is cleaner than a Containerfile full of `RUN` tricks.

## Base image choices

| Base | Size | For |
| --- | --- | --- |
| `scratch` | 0 | a static binary and nothing else |
| `ubi9/ubi-micro` | \~25 MB | Red Hat's minimal, no package manager |
| `ubi9/ubi-minimal` | \~90 MB | **`microdnf` available — the usual RHEL choice** |
| `ubi9/ubi` | \~210 MB | full `dnf`, for compatibility |
| `alpine` | \~7 MB | tiny, but **musl libc** breaks some binaries |
| `debian:slim` | \~80 MB | glibc, familiar tooling |
| `distroless` | \~20 MB | runtime only, no shell — hard to debug, very secure |

**Alpine's musl libc is the catch.** Python wheels, Go cgo binaries and anything glibc-linked may fail or behave subtly differently. The saving is real; so is the debugging time.

**Red Hat UBI images are freely redistributable** and get RHEL's security updates, which is why they are the default choice on RHEL.

## Inspecting and scanning

```bash
podman inspect myapp:1.0 --format '{{.Config.Cmd}} {{.Config.Entrypoint}}'
podman inspect myapp:1.0 --format '{{.Config.User}}'
podman inspect myapp:1.0 --format '{{json .Config.Labels}}' | jq
podman history myapp:1.0
podman image tree myapp:1.0

# What is actually in it?
podman run --rm -it --entrypoint sh myapp:1.0
podman unshare                                   # enter the user namespace
podman image mount myapp:1.0                     # mount it read-only and look
podman image unmount myapp:1.0

# Vulnerability scanning
podman run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image myapp:1.0
trivy image --severity HIGH,CRITICAL myapp:1.0
grype myapp:1.0
```

## A complete worked build

"Build a small, non-root Python application image, verify it, and push it to an internal registry."

```bash
mkdir -p ~/app/src && cd ~/app

cat > requirements.txt <<'EOF'
flask==3.0.0
EOF

cat > src/main.py <<'EOF'
from flask import Flask
app = Flask(__name__)

@app.get("/")
def index():
    return "hello from a container\n"

@app.get("/health")
def health():
    return "ok\n"
EOF

cat > Containerfile <<'EOF'
FROM docker.io/library/python:3.12-slim AS base

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/

RUN useradd -r -u 1001 appuser && chown -R appuser /app
USER 1001

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request;urllib.request.urlopen('http://localhost:8080/health')"

ENTRYPOINT ["python", "-m", "flask", "--app", "src.main", "run"]
CMD ["--host", "0.0.0.0", "--port", "8080"]
EOF

cat > .containerignore <<'EOF'
.git
__pycache__
*.pyc
.venv
EOF

# 1. Build
podman build -t myapp:1.0 .
podman images myapp

# 2. Verify it runs as a non-root user - the thing most images get wrong
podman run --rm myapp:1.0 id 2>/dev/null || \
  podman run --rm --entrypoint id myapp:1.0
#   uid=1001(appuser) gid=1001 groups=1001

# 3. Verify it actually works
podman run -d --name test -p 8080:8080 myapp:1.0
sleep 2
curl -sS http://localhost:8080/
#   hello from a container
curl -sS http://localhost:8080/health
#   ok

# 4. Health check
sleep 32
podman inspect test --format '{{.State.Health.Status}}'
#   healthy

# 5. Check the size and the layers
podman images myapp --format '{{.Size}}'
podman history myapp:1.0 | head

# 6. Tag and push
podman tag myapp:1.0 registry.internal:5000/team/myapp:1.0
podman tag myapp:1.0 registry.internal:5000/team/myapp:latest
podman login registry.internal:5000
podman push registry.internal:5000/team/myapp:1.0
skopeo inspect docker://registry.internal:5000/team/myapp:1.0 | jq '.Digest'

# 7. Clean up
podman rm -f test
```

Step 2 is worth insisting on. An image that runs as root inside the container is a far larger problem when something escapes, and the check takes one command.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Build is slow every time | instructions ordered so the cache never hits |
| Image is enormous | no multi-stage build, or cleanup in a separate `RUN` |
| `COPY failed: no such file` | the file is excluded by `.containerignore`, or outside the context |
| Application ignores SIGTERM | shell-form `ENTRYPOINT`, so `sh -c` is PID 1 |
| Works in the build, fails at run | something set with `ARG` instead of `ENV` |
| `permission denied` running the binary | missing `chmod +x`, or the `USER` cannot read it |
| Secret found inside the image | it was `COPY`ed; use `--secret` and rebuild from scratch |
| `manifest unknown` on push | the tag does not exist locally, or the repository path is wrong |

```bash
podman build --no-cache --log-level=debug -t myapp:1.0 . 2>&1 | tail -40
podman run --rm -it --entrypoint sh myapp:1.0     # look inside
podman history --no-trunc myapp:1.0 | grep -i secret
```

## Exam traps

1. **Shell-form `ENTRYPOINT`**, breaking signal handling.
2. **Expecting `EXPOSE` to publish a port.**
3. **`COPY . .` before installing dependencies**, destroying the cache.
4. **Cleanup in a separate `RUN`**, saving nothing.
5. **No `USER`**, so the container runs as root.
6. **Secrets in `COPY` or `ARG`** — both end up in the image history.
7. **Short image names** in `FROM`.
8. **No `.containerignore`**, sending `.git` into the build.
