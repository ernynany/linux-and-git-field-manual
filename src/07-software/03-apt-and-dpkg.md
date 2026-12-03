# apt and dpkg

## `apt` versus `apt-get`

Both exist. `apt` is the newer, friendlier front end with a progress bar and colour; `apt-get` has a stable, scriptable interface.

**Use `apt` interactively, `apt-get` in scripts.** `apt` explicitly warns that its command-line interface is not stable between releases, so a script written around it can break on upgrade.

```bash
sudo apt install nginx            # interactive
sudo apt-get install -y nginx     # in a script
DEBIAN_FRONTEND=noninteractive sudo apt-get install -y nginx   # no prompts at all
```

That `DEBIAN_FRONTEND=noninteractive` is essential in automation — without it, a package that wants to ask a `debconf` question hangs forever waiting for input nobody will give.

## The update/upgrade distinction

This trips up everyone coming from `dnf`:

```bash
sudo apt update          # refresh the package LISTS. Installs nothing.
sudo apt upgrade         # install available upgrades, never removing anything
sudo apt full-upgrade    # upgrade, and REMOVE packages if needed to do it
sudo apt dist-upgrade    # the apt-get name for full-upgrade
```

**`apt update` is not optional and is not an upgrade.** Without it, `apt` works from a stale index and will tell you a package does not exist when it does. Always:

```bash
sudo apt update && sudo apt install nginx
```

`upgrade` versus `full-upgrade`: plain `upgrade` refuses to remove anything, so a package whose upgrade requires removing something else is simply held back (`apt` tells you so). `full-upgrade` allows the removal. Read what it proposes before agreeing.

## Installing and removing

```bash
sudo apt install nginx
sudo apt install nginx=1.24.0-1ubuntu1       # an exact version
sudo apt install ./local-package.deb         # a local file, WITH dependencies
sudo apt install -y --no-install-recommends nginx
sudo apt install --reinstall nginx

sudo apt remove nginx            # keeps configuration files
sudo apt purge nginx             # removes configuration files too
sudo apt autoremove              # orphaned dependencies
sudo apt autoremove --purge
sudo apt autoclean               # old .debs no longer downloadable
sudo apt clean                   # the whole download cache
```

**`remove` versus `purge`** is a real distinction with no Red Hat equivalent. After `apt remove nginx`, the configuration files remain, so reinstalling restores your old settings — occasionally helpful, occasionally a confusing surprise when a task expected defaults.

```bash
# Find packages removed but not purged - their config files still exist
dpkg -l | awk '$1 == "rc" {print $2}'
dpkg -l | awk '$1 == "rc" {print $2}' | xargs -r sudo apt purge -y
```

**`--no-install-recommends`** is worth knowing: Debian packages declare `Recommends` as well as `Depends`, and by default `apt` installs both. On a server this can pull in dozens of unwanted packages — installing `vim` can bring in an X11 stack. Make it the default if you like:

```bash
sudo tee /etc/apt/apt.conf.d/99norecommends >/dev/null <<'EOF'
APT::Install-Recommends "false";
APT::Install-Suggests "false";
EOF
```

## Searching and querying

```bash
apt search nginx
apt search --names-only nginx
apt show nginx
apt list --installed
apt list --installed | grep nginx
apt list --upgradable
apt list --all-versions nginx
apt policy nginx                  # which versions exist, and from where
apt depends nginx
apt rdepends nginx                # what depends on nginx

apt-cache search nginx
apt-cache policy nginx
apt-cache depends nginx
apt-cache rdepends --installed nginx
apt-cache madison nginx           # every version in every repository
```

`apt policy <package>` is the most useful of these. It shows the installed version, the candidate version, and every repository offering it with its priority — which answers "why is it not upgrading?" immediately.

```bash
apt policy nginx
```

```
nginx:
  Installed: 1.24.0-1ubuntu1
  Candidate: 1.26.0-1ubuntu1
  Version table:
     1.26.0-1ubuntu1 500
        500 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
 *** 1.24.0-1ubuntu1 100
        100 /var/lib/dpkg/status
```

## Finding which package provides a command

```bash
sudo apt install -y apt-file
sudo apt-file update
apt-file search bin/htpasswd
apt-file list nginx               # files a package would install
apt-file search --regexp '/usr/bin/host$'

# For an already-installed file
dpkg -S /usr/sbin/nginx

# Ubuntu prints a hint automatically for missing commands
command-not-found htpasswd
```

`apt-file` is the Debian equivalent of `dnf provides`, but it is **not installed by default** and needs its own index built with `apt-file update`.

## `dpkg` — querying and repair

```bash
# Query
dpkg -l                           # every package and its state
dpkg -l nginx
dpkg -l | grep nginx
dpkg -L nginx                     # files it installed
dpkg -S /usr/sbin/nginx           # which package owns this file
dpkg -s nginx                     # status and metadata
dpkg -p nginx                     # metadata from the available list
dpkg --get-selections             # every package and its selection state
dpkg -V nginx                     # verify checksums

# A package FILE rather than the database
dpkg -I package.deb               # metadata
dpkg -c package.deb               # contents
dpkg-deb -x package.deb /tmp/out  # extract without installing
```

The two-letter state codes in `dpkg -l` are worth knowing:

```
ii  nginx    1.24.0-1    amd64   small, powerful web server
^^
|└─ current state: i installed, c config-files only, n not installed,
|                  U unpacked, F half-configured, H half-installed
└── desired state: i install, h hold, r remove, p purge
```

| Code | Means |
| --- | --- |
| `ii` | installed correctly |
| `rc` | removed, **configuration files remain** |
| `iU` | unpacked but not configured — broken |
| `iF` | half-configured — broken |
| `hi` | held at this version |

```bash
# Find broken packages
dpkg -l | grep -v '^ii' | grep -v '^rc'
dpkg --audit
```

## Repairing a broken dpkg state

This sequence fixes the great majority of Debian package problems:

```bash
sudo dpkg --configure -a          # 1. finish any half-configured packages
sudo apt --fix-broken install     # 2. resolve missing dependencies
sudo apt update && sudo apt -f install
sudo apt autoremove

# If a postinst script is failing and blocking everything
sudo dpkg --remove --force-remove-reinstreq <package>

# Rebuild the available list
sudo dpkg --clear-avail
sudo apt-cache dumpavail | sudo dpkg --merge-avail
```

If a lock is held:

```bash
sudo lsof /var/lib/dpkg/lock-frontend
sudo fuser -v /var/lib/dpkg/lock
# Wait for the other process - unattended-upgrades often holds it.
# Only if nothing is running:
sudo rm /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock /var/cache/apt/archives/lock
sudo dpkg --configure -a
```

**Deleting the lock while a package operation is genuinely running will corrupt the database.** Check with `lsof` first, every time.

## Holding a version

```bash
sudo apt-mark hold nginx          # never upgrade this
sudo apt-mark unhold nginx
apt-mark showhold
sudo apt-mark auto nginx          # mark as automatically installed
sudo apt-mark manual nginx        # protect it from autoremove
apt-mark showmanual | head

# The dpkg-level equivalent
echo 'nginx hold' | sudo dpkg --set-selections
dpkg --get-selections | grep hold
```

## Unattended upgrades

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
cat /etc/apt/apt.conf.d/50unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades

sudo unattended-upgrade --dry-run --debug
sudo systemctl status unattended-upgrades
cat /var/log/unattended-upgrades/unattended-upgrades.log
```

The RHEL equivalent is `dnf-automatic`:

```bash
sudo dnf install -y dnf-automatic
sudo vim /etc/dnf/automatic.conf     # apply_updates = yes
sudo systemctl enable --now dnf-automatic.timer
```

## Logs

```bash
less /var/log/apt/history.log        # what was installed, upgraded, removed
less /var/log/apt/term.log           # the full terminal output
less /var/log/dpkg.log               # every dpkg action
zless /var/log/apt/history.log.*.gz

# What was installed in the last week
grep -A3 'Start-Date' /var/log/apt/history.log | grep Install

# When was this package installed?
grep ' install nginx' /var/log/dpkg.log
```

There is no `apt history undo`. To reverse an upgrade you downgrade explicitly:

```bash
apt policy nginx                               # find the old version string
sudo apt install nginx=1.24.0-1ubuntu1
sudo apt-mark hold nginx                       # stop it coming back
```

## Exam traps

1. **No `apt update`** before installing.
2. **`remove` where `purge` was required**, leaving configuration behind.
3. **`dpkg -i`** instead of `apt install ./file.deb`, leaving unmet dependencies.
4. **`apt-file` not installed or not indexed**, so searches return nothing.
5. **Deleting the dpkg lock** while a process holds it.
6. **No `DEBIAN_FRONTEND=noninteractive`** in a script, so it hangs on a prompt.
7. **`upgrade` where `full-upgrade` was needed**, leaving packages held back.
8. **Expecting rollback.** There is none; read what `apt` proposes.
