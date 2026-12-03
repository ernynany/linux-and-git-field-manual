# Troubleshooting and self-test

## "Package not found"

```bash
# Debian - almost always a stale index
sudo apt update
apt-cache search <term>
apt policy <package>
grep -r '' /etc/apt/sources.list /etc/apt/sources.list.d/

# RHEL
dnf repolist                       # is the repository enabled at all?
dnf repolist --all                 # including disabled ones
sudo dnf clean all && sudo dnf makecache
dnf search <term>
dnf provides '*/<command>'

# Is it in a repository you have not enabled?
sudo dnf config-manager --set-enabled crb      # RHEL/Rocky 9
sudo dnf install -y epel-release
sudo add-apt-repository universe               # Ubuntu
```

## "Unable to resolve dependencies"

```bash
# RHEL
sudo dnf install --best --allowerasing <package>
dnf repoquery --unsatisfied
sudo dnf distro-sync
dnf module list | grep '\[e\]'     # is a module stream constraining it?
sudo dnf module reset <module>

# Debian
sudo apt --fix-broken install
sudo apt install -f
apt-cache policy <package>
sudo aptitude install <package>     # offers alternative resolutions interactively
```

`aptitude` is worth installing for exactly this: when `apt` says a dependency cannot be satisfied, `aptitude` proposes several ways forward and lets you pick.

## "GPG check FAILED"

```bash
# Import the key - do NOT disable the check
sudo rpm --import https://example.com/RPM-GPG-KEY
rpm -qa gpg-pubkey* --qf '%{summary}\n'

# Debian
curl -fsSL https://example.com/key.gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/example.gpg
# and add signed-by= to the source line

# Only for a genuinely untrusted local build, and only once
sudo dnf install --nogpgcheck ./package.rpm
```

If the key is correct and the check still fails, the package has been tampered with or corrupted in transit. Re-download before doing anything else.

## "Transaction check error: file conflicts"

```bash
# Which package owns the conflicting file?
rpm -qf /path/to/conflicting/file
dpkg -S /path/to/conflicting/file

# Usually a file installed outside the package manager - from a source build
rpm -Va | grep missing

# Last resort, understanding what it does
sudo rpm -ivh --replacefiles package.rpm
sudo dpkg -i --force-overwrite package.deb
```

This error nearly always means someone ran `make install` into `/usr` earlier. The fix is to remove the source-installed files, not to force the package.

## "dpkg was interrupted"

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
sudo apt update && sudo apt upgrade
dpkg --audit
dpkg -l | grep -v '^ii' | grep -v '^rc'
```

## Locked database

```bash
# Debian
sudo lsof /var/lib/dpkg/lock-frontend
sudo fuser -v /var/cache/apt/archives/lock
ps aux | grep -E 'apt|dpkg|unattended'
# Wait. unattended-upgrades commonly holds it for several minutes.

# RHEL
sudo fuser -v /var/cache/dnf
ps aux | grep -E 'dnf|yum|PackageKit'
sudo systemctl stop packagekit        # a frequent culprit on desktops
```

Only remove a lock file after confirming with `lsof` that nothing holds it.

## "No space left on device" during an update

```bash
df -h /boot /var /
df -i

# /boot full - clean old kernels
sudo dnf remove --oldinstallonly --setopt installonly_limit=2 kernel
sudo apt autoremove --purge

# /var full - clean the package cache
sudo dnf clean all
sudo apt clean
sudo journalctl --vacuum-size=200M
du -sh /var/cache/* /var/log/* | sort -h | tail
```

## Diagnosing "it installed but does not work"

```bash
rpm -ql <package> | head -30            # what did it actually install?
dpkg -L <package> | head -30
rpm -qc <package>                       # where is its configuration?
systemctl list-unit-files | grep <name> # did it bring a service?
systemctl status <name>
rpm -q --scripts <package>              # did a post-install script fail?
journalctl -xe
```

A package installing a service does **not** enable it on RHEL — Red Hat's policy is that packages do not start services. Debian's policy is the opposite. This difference catches people moving between the families.

## Self-test

1. Configure a repository from a mounted ISO, on both families, so it survives a reboot. Install a package from it to prove it works.
2. Find which package provides `/usr/bin/htpasswd` when it is not installed, on both families.
3. List every file a package installed, then find every one that has been modified since.
4. Install a specific older version of a package and prevent it from being upgraded.
5. On RHEL 9, switch the `nodejs` module from stream 18 to stream 22 and verify.
6. Build `nginx` from source into `/opt/nginx` with SSL support, and list exactly what it installs without installing it.
7. Clean up old kernels so `/boot` is below 50% used, without removing the running kernel.
8. Undo the last `dnf` transaction.
9. Add a third-party apt repository with a properly scoped signing key.
10. Install a Flatpak application for the current user only, and show where it landed.

Answers to the less obvious ones:

```bash
# 2
dnf provides '*/htpasswd'
sudo apt install -y apt-file && sudo apt-file update && apt-file search bin/htpasswd

# 3
rpm -ql nginx
rpm -V nginx                      # any line starting ..5 has changed content
dpkg -L nginx && dpkg -V nginx

# 4
sudo dnf install -y nginx-1.24.0-2.el9
sudo dnf install -y 'dnf-command(versionlock)' && sudo dnf versionlock add nginx
sudo apt install -y nginx=1.24.0-1ubuntu1 && sudo apt-mark hold nginx

# 6
./configure --prefix=/opt/nginx --with-http_ssl_module
make -j"$(nproc)"
make install DESTDIR=/tmp/stage && find /tmp/stage -type f

# 8
sudo dnf history
sudo dnf history undo last

# 10
flatpak install --user flathub org.gimp.GIMP
flatpak list --user
ls ~/.local/share/flatpak/app/
```

## Exam traps for the whole chapter

1. No `apt update` before installing.
2. `rpm -i` or `dpkg -i` instead of the high-level tool.
3. A `.repo` file with no `name=`.
4. `gpgcheck=0` used to work around a missing key.
5. No `dnf clean all` after changing repository configuration.
6. An ISO repository with no `/etc/fstab` entry.
7. Installing a package but not enabling its service on RHEL.
8. `--prefix=/usr` on a source build.
9. Missing `-devel`/`-dev` packages when compiling.
10. Forgetting to reboot after a kernel update.
11. Not verifying with `rpm -q` / `dpkg -l` that the package is actually installed.
