# Alternatives, Flatpak, Snap and AppImage

## The alternatives system

When several packages provide the same command — `java`, `python`, `vi`, `editor` — the alternatives system decides which one a generic name points to, using a chain of symlinks.

```bash
# RHEL
sudo alternatives --list
sudo alternatives --display java
sudo alternatives --config java              # choose interactively
sudo alternatives --set java /usr/lib/jvm/java-17-openjdk/bin/java
sudo alternatives --install /usr/bin/foo foo /opt/foo/bin/foo 100
sudo alternatives --remove foo /opt/foo/bin/foo

# Debian/Ubuntu - same tool, different spelling
sudo update-alternatives --list java
sudo update-alternatives --display java
sudo update-alternatives --config java
sudo update-alternatives --config editor
sudo update-alternatives --install /usr/bin/foo foo /opt/foo/bin/foo 100
sudo update-alternatives --set editor /usr/bin/vim.basic
```

The last number is a **priority**: in automatic mode, the highest priority wins. Choosing one manually switches the link to manual mode, where it stays until you set it back:

```bash
sudo update-alternatives --auto java
```

The mechanism is just symlinks, which is worth seeing once:

```bash
ls -l /usr/bin/java
# -> /etc/alternatives/java
ls -l /etc/alternatives/java
# -> /usr/lib/jvm/java-17-openjdk/bin/java
```

`update-alternatives --config editor` is the Debian answer to "make `visudo` and `crontab -e` use vim".

## Flatpak

**Flatpak is on the current RHCSA objective list**, which surprises people working from older guides. It is a distribution-independent format for desktop applications: each app ships with its dependencies and runs in a sandbox.

```bash
# RHEL
sudo dnf install -y flatpak
# Debian/Ubuntu
sudo apt install -y flatpak

# Add the main repository
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remotes
flatpak remote-ls flathub | head

# Install, run, update, remove
flatpak search gimp
flatpak install flathub org.gimp.GIMP
flatpak install --user flathub org.gimp.GIMP     # just for this user
flatpak run org.gimp.GIMP
flatpak list
flatpak list --app                                # applications only, not runtimes
flatpak info org.gimp.GIMP
flatpak update
flatpak update org.gimp.GIMP
flatpak uninstall org.gimp.GIMP
flatpak uninstall --unused                        # orphaned runtimes

# Repository management
flatpak remote-delete flathub
flatpak remote-modify --disable flathub
```

Sandbox permissions are the interesting part:

```bash
flatpak info --show-permissions org.gimp.GIMP
flatpak override --user --filesystem=home org.gimp.GIMP
flatpak override --user --nofilesystem=home org.gimp.GIMP
flatpak override --show org.gimp.GIMP
flatpak override --reset org.gimp.GIMP
```

**System versus user installs** is the distinction an exam would test: `--system` (the default, needs root, available to everyone) versus `--user` (into `~/.local/share/flatpak`, no root needed).

```bash
flatpak list --system
flatpak list --user
du -sh /var/lib/flatpak ~/.local/share/flatpak 2>/dev/null
```

## Snap

Ubuntu's equivalent, installed by default there and uncommon on RHEL.

```bash
sudo apt install -y snapd         # usually already present on Ubuntu

snap find nextcloud
sudo snap install nextcloud
sudo snap install --classic code          # classic = no confinement
sudo snap install --channel=edge foo
snap list
snap list --all                            # including old revisions
snap info nextcloud
sudo snap refresh                          # update everything
sudo snap refresh nextcloud
sudo snap revert nextcloud                 # back to the previous revision
sudo snap remove nextcloud
sudo snap remove --purge nextcloud         # and its data

snap changes                               # recent operations
snap connections nextcloud                 # its interface permissions
sudo snap connect nextcloud:removable-media
```

Two practical annoyances worth knowing:

```bash
# Snaps auto-update, which some people need to control
sudo snap set system refresh.hold="$(date -d '+60 days' --iso-8601=seconds)"
sudo snap set system refresh.timer=sat,02:00

# Old revisions accumulate and consume real space
df -h | grep snap
snap list --all | awk '/disabled/{print $1, $3}' | \
  while read -r name rev; do sudo snap remove "$name" --revision="$rev"; done
sudo snap set system refresh.retain=2
```

That loop is worth keeping: snap keeps old revisions by default and they show up as dozens of loop-mounted filesystems in `df`.

## AppImage

The simplest of the three: a single executable file with everything inside. Nothing is installed and nothing is managed.

```bash
wget https://example.com/App-1.0-x86_64.AppImage
chmod +x App-1.0-x86_64.AppImage
./App-1.0-x86_64.AppImage

./App.AppImage --appimage-extract            # unpack it to inspect
./App.AppImage --appimage-mount              # mount it read-only
```

To remove one, delete the file. There is no package database entry, no update mechanism and no dependency tracking — which makes AppImages fine for a one-off tool and poor for anything you must maintain.

## Language package managers

Every language has its own, and they install outside the system package manager entirely:

```bash
# Python - ALWAYS use a virtual environment on a system you care about
python3 -m venv /opt/myapp/venv
source /opt/myapp/venv/bin/activate
pip install requests
deactivate
pipx install black            # for command-line tools, isolated automatically

# Node
npm install -g typescript
npm list -g --depth=0

# Ruby
gem install bundler

# Rust, Go
cargo install ripgrep
go install github.com/user/tool@latest
```

**Never `sudo pip install` on a system Python.** It writes into the directories the distribution's package manager owns, and the two will eventually disagree in ways that break system tools written in Python — including, on RHEL, `dnf` itself. Current distributions block it (`externally-managed-environment`) for exactly this reason. Use a virtual environment, or `pipx`, or the distribution's package.

## Choosing a format

| Format | Good for | Avoid when |
| --- | --- | --- |
| **Distribution package** | anything on a server; anything you must audit | the version you need is not packaged |
| **Flatpak** | desktop applications, sandboxed, newer versions | servers, command-line tools |
| **Snap** | Ubuntu desktop and some server applications | you need control over update timing |
| **AppImage** | a one-off portable tool | anything needing updates or integration |
| **Source build** | full control over build options | you will need to maintain or remove it |
| **Your own package** | deploying to more than one machine | a true one-off |
| **Container** | isolating an application with its whole stack | something the host itself needs |

For a server, the default should always be the distribution package. Everything else is a deliberate exception with a reason.

## Exam traps

1. **Flatpak is on the RHCSA objectives.** Know `remote-add`, `install`, `list`, `uninstall`, and `--user` versus `--system`.
2. **`update-alternatives` on Debian, `alternatives` on RHEL** — the command name differs.
3. **Setting an alternative manually** disables automatic selection until `--auto`.
4. **`sudo pip install`** breaking the system Python.
5. **Snap revisions** silently consuming disk space.
6. **Assuming Flatpak and Snap are interchangeable** with distribution packages for services. They are not.
