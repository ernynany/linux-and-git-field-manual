# Repositories

"Configure access to a repository, then install a package from it" is an explicit RHCSA objective and a recurring LFCS task. Learn the file format — writing the file by hand is faster and more reliable than the helper commands.

## Red Hat: `.repo` files

```bash
ls /etc/yum.repos.d/
dnf repolist                       # enabled repositories
dnf repolist --all                 # including disabled ones
dnf repolist -v                    # with URLs and package counts
dnf repoinfo baseos
```

A repository file:

```bash
sudo tee /etc/yum.repos.d/local.repo >/dev/null <<'EOF'
[local-base]
name=Local BaseOS Mirror
baseurl=http://repo.example.com/rhel9/BaseOS/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[local-appstream]
name=Local AppStream Mirror
baseurl=http://repo.example.com/rhel9/AppStream/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
EOF

sudo dnf clean all
sudo dnf repolist
sudo dnf makecache
```

| Directive | Means |
| --- | --- |
| `[id]` | the short id used on the command line |
| `name=` | a human description — **required** |
| `baseurl=` | the URL; `http://`, `https://`, `ftp://` or `file:///` |
| `metalink=` / `mirrorlist=` | a URL returning a list of mirrors |
| `enabled=` | `1` or `0` |
| `gpgcheck=` | verify package signatures — keep this `1` |
| `repo_gpgcheck=` | verify the metadata signature too |
| `gpgkey=` | where to find the public key |
| `priority=` | 1–99, lower wins (needs the priorities plugin) |
| `enabled_metadata=` | allow `dnf provides` to search this repo |
| `skip_if_unavailable=` | do not fail everything if this repo is down |
| `module_hotfixes=` | let this repo override modular content |
| `exclude=` | packages this repo must not supply |
| `includepkgs=` | the only packages it may supply |

**Three things fail exam tasks here:**

1. **A missing `name=` line.** `dnf` errors out confusingly.
2. **`gpgcheck=1` with no valid `gpgkey=`.** Import the key, do not set `gpgcheck=0`.
3. **Not running `dnf clean all`** after editing, so stale metadata is used.

For a local directory or a mounted ISO:

```bash
sudo mkdir -p /mnt/iso
sudo mount -o loop,ro /root/rhel9.iso /mnt/iso

sudo tee /etc/yum.repos.d/iso.repo >/dev/null <<'EOF'
[iso-baseos]
name=RHEL 9 ISO BaseOS
baseurl=file:///mnt/iso/BaseOS/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[iso-appstream]
name=RHEL 9 ISO AppStream
baseurl=file:///mnt/iso/AppStream/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
EOF

# Make the mount permanent, or the repo breaks at the reboot check
echo '/root/rhel9.iso  /mnt/iso  iso9660  loop,ro  0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

That `/etc/fstab` line is the persistence half of the task, and it is the half people skip.

The helper commands, for both dnf generations:

```bash
# dnf4 - RHEL/Rocky/Alma
sudo dnf config-manager --add-repo http://repo.example.com/rhel9/BaseOS/
sudo dnf config-manager --set-enabled crb
sudo dnf config-manager --set-disabled epel

# dnf5 - Fedora
sudo dnf config-manager addrepo --from-repofile=https://example.com/foo.repo
sudo dnf config-manager setopt epel.enabled=0
sudo dnf config-manager unsetopt epel.enabled
```

Importing a key:

```bash
sudo rpm --import https://example.com/RPM-GPG-KEY-example
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
rpm -qa gpg-pubkey* --qf '%{summary}\n'
```

EPEL — Extra Packages for Enterprise Linux — is the repository you will want on nearly every RHEL system:

```bash
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb      # EPEL often needs CodeReady Builder
sudo dnf repolist
```

## Debian: sources files

Two formats exist. The classic one-line format:

```bash
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d/
```

```
deb [arch=amd64 signed-by=/etc/apt/keyrings/example.gpg] \
    http://repo.example.com/ubuntu noble main restricted
deb-src http://repo.example.com/ubuntu noble main
```

| Field | Means |
| --- | --- |
| `deb` / `deb-src` | binary packages / source packages |
| `[options]` | `arch=`, `signed-by=`, `trusted=` |
| URL | the repository root |
| suite | `noble`, `bookworm`, `stable`, `noble-updates` |
| components | `main`, `restricted`, `universe`, `multiverse` (Ubuntu); `main`, `contrib`, `non-free` (Debian) |

And the newer **deb822** format, which current Ubuntu uses by default:

```bash
cat /etc/apt/sources.list.d/ubuntu.sources
```

```
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

Adding a third-party repository, the correct modern way:

```bash
# 1. The key, in its own keyring - never apt-key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 2. The source, scoped to that key
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. Refresh and verify
sudo apt update
apt policy docker-ce
```

**`signed-by=` matters.** A key added to the global trusted set can sign packages for *any* repository, so a compromised third-party key becomes a compromise of everything. Scoping it to one source removes that.

PPAs, on Ubuntu only:

```bash
sudo add-apt-repository ppa:user/ppa-name
sudo add-apt-repository --remove ppa:user/ppa-name
sudo add-apt-repository universe
sudo apt update
```

## Priorities and pinning

When two repositories offer the same package, something must decide.

**Red Hat** uses the priorities plugin:

```bash
sudo dnf install -y dnf-plugins-core
# In the .repo file:
#   priority=10      (1-99; LOWER wins; default 99)
```

**Debian** uses a richer pinning system:

```bash
apt-cache policy                  # current priorities
apt policy nginx

sudo tee /etc/apt/preferences.d/nginx-pin >/dev/null <<'EOF'
Package: nginx*
Pin: origin nginx.org
Pin-Priority: 900
EOF

sudo tee /etc/apt/preferences.d/no-backports >/dev/null <<'EOF'
Package: *
Pin: release a=noble-backports
Pin-Priority: 100
EOF
```

| Priority | Effect |
| --- | --- |
| `< 0` | never install |
| `1–99` | install only if nothing is installed already |
| `100–499` | install unless another version is available from elsewhere |
| `500` | the normal default |
| `990` | the target release default |
| `> 1000` | **allow downgrades** to reach it |

```bash
apt-cache policy nginx            # confirm the pin took effect
```

A pin that does not appear in `apt-cache policy` is not working — usually a typo in the `Pin:` line, which fails silently.

## Building a local repository

Useful for an air-gapped network, and a realistic exam scenario.

**Red Hat:**

```bash
sudo dnf install -y createrepo_c
sudo mkdir -p /srv/repo
sudo cp /path/to/*.rpm /srv/repo/
sudo createrepo_c /srv/repo

# After adding more packages
sudo createrepo_c --update /srv/repo

# Serve it
sudo dnf install -y httpd
sudo ln -s /srv/repo /var/www/html/repo
sudo systemctl enable --now httpd
sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload
sudo restorecon -Rv /srv/repo        # SELinux: without this, httpd gets 403

# Mirror an upstream repository
sudo dnf install -y dnf-utils
sudo reposync --repoid=baseos --download-metadata -p /srv/mirror/
```

**Debian:**

```bash
sudo apt install -y dpkg-dev
sudo mkdir -p /srv/repo
sudo cp /path/to/*.deb /srv/repo/
cd /srv/repo && sudo dpkg-scanpackages . /dev/null | gzip -9c | \
  sudo tee Packages.gz > /dev/null

# Then on the client
echo 'deb [trusted=yes] http://repo.example.com/ ./' | \
  sudo tee /etc/apt/sources.list.d/local.list
sudo apt update
```

`[trusted=yes]` skips signature verification — acceptable for a local unsigned mirror on a trusted network, not for anything else. For a signed local repository use `reprepro` or `aptly`.

## Verifying repository tasks

```bash
# RHEL
dnf repolist
dnf repoinfo <repo-id>
sudo dnf clean all && sudo dnf makecache
dnf list available --repo=<repo-id> | head
sudo dnf install -y <a-package-only-in-that-repo>

# Debian
apt policy
apt policy <package>
sudo apt update
apt list -a <package>
```

Installing a package that exists **only** in the new repository is the proof the task actually worked.

## Exam traps

1. **A missing `name=`** in a `.repo` file.
2. **`gpgcheck=0`** used to work around a missing key.
3. **No `dnf clean all`** after editing repository configuration.
4. **An ISO repository with no `/etc/fstab` entry** — it breaks at the reboot check.
5. **No `apt update`** after adding a Debian source.
6. **`apt-key add`** instead of a scoped keyring.
7. **Forgetting `restorecon`** on a web-served repository directory on RHEL.
8. **A silent typo in an apt pin.** Verify with `apt-cache policy`.
