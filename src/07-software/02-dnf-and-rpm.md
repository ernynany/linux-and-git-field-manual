# dnf and rpm

## Which generation am I on?

```bash
ls -l /usr/bin/dnf        # dnf5 is a direct binary; dnf4 links to dnf-3
dnf --version
```

|  | dnf4 | dnf5 |
| --- | --- | --- |
| Ships on | **RHEL 10, Rocky 10, AlmaLinux 10 and earlier** | **Fedora 41+** |
| Add a repository | `dnf config-manager --add-repo URL` | `dnf config-manager addrepo --from-repofile=URL` |
| Enable a repo | `dnf config-manager --set-enabled crb` | `dnf config-manager setopt crb.enabled=1` |
| Disable a repo | `dnf config-manager --set-disabled crb` | `dnf config-manager setopt crb.enabled=0` |
| Where the change lands | edits the `.repo` file in place | a drop-in under `/etc/dnf/repos.override.d/` |

Using the wrong form produces an immediate error — dnf5 rejects `--add-repo` as an unknown argument, dnf4 rejects `setopt` — so you find out at once rather than silently doing nothing.

**Because dnf5 writes overrides to a separate file, do not check whether a repository is enabled by grepping the `.repo` file.** Use `dnf repolist --all`, which reports the effective state on both generations.

Everything below is dnf4 syntax unless noted, because that is what RHEL and its rebuilds ship. [Source: a tested dnf4/dnf5 comparison](https://computingforgeeks.com/dnf-cheat-sheet/).

## Installing and removing

```bash
sudo dnf install nginx
sudo dnf install nginx httpd mariadb-server     # several at once
sudo dnf install -y nginx                       # no prompt
sudo dnf install ./local-package.rpm            # a local file, WITH dependencies
sudo dnf install https://example.com/pkg.rpm    # straight from a URL
sudo dnf install 'nginx >= 1.24'                # a version constraint
sudo dnf install nginx-1.24.0-2.el9             # an exact version

sudo dnf remove nginx
sudo dnf autoremove                             # orphaned dependencies
sudo dnf remove --noautoremove nginx            # leave the dependencies

sudo dnf reinstall nginx                        # restore modified files
sudo dnf downgrade nginx                        # the previous version
sudo dnf swap nginx httpd                       # remove one, install the other atomically
```

**`dnf install ./file.rpm` is the correct way to install a downloaded package.** It resolves dependencies from the configured repositories, which `rpm -i` does not.

## Updating

```bash
sudo dnf check-update                    # what is available; exit 100 if updates exist
sudo dnf update                          # everything  (alias of upgrade)
sudo dnf upgrade
sudo dnf upgrade nginx                   # one package
sudo dnf upgrade --security              # security errata only
sudo dnf upgrade-minimal --security      # the smallest version jump that fixes it
sudo dnf update --refresh                # force a metadata refresh first
sudo dnf distro-sync                     # align everything with the repositories

sudo dnf updateinfo list security
sudo dnf updateinfo info RHSA-2026:1234
```

That `check-update` exit code is useful in scripts: `0` means nothing to do, `100` means updates are available, anything else is an error.

## Searching and querying

```bash
dnf search nginx
dnf search all 'reverse proxy'           # also search descriptions
dnf info nginx
dnf list installed
dnf list available
dnf list nginx
dnf list --upgrades
dnf provides /usr/sbin/nginx             # WHICH PACKAGE provides this path
dnf provides '*/htpasswd'

dnf repoquery --requires nginx           # what it needs
dnf repoquery --whatrequires openssl     # what needs openssl
dnf repoquery --list nginx               # files it would install
dnf repoquery --installed --qf '%{name}-%{version}'
dnf repoquery --unsatisfied              # broken dependencies
dnf repoquery --duplicates
```

`dnf provides` is the one to remember: you need a command, you do not know its package, and `dnf provides '*/command'` tells you.

## Groups

```bash
dnf group list
dnf group list --hidden
dnf group info 'Development Tools'
sudo dnf group install 'Development Tools'
sudo dnf install @'Development Tools'            # the @ shorthand
sudo dnf group remove 'Development Tools'
sudo dnf group upgrade 'Server with GUI'
```

`@"Development Tools"` is the RHEL equivalent of Debian's `build-essential`, and it is what you install before building from source.

## History and rollback

This is `dnf`'s best feature and has no Debian equivalent.

```bash
sudo dnf history                         # every transaction
sudo dnf history info 42                 # what transaction 42 did
sudo dnf history list nginx              # transactions touching nginx
sudo dnf history undo 42                 # reverse it
sudo dnf history redo 42
sudo dnf history rollback 40             # back to the state after transaction 40
sudo dnf history userinstalled           # what was installed deliberately
```

After any upgrade that breaks something, `dnf history undo last` is usually a faster recovery than diagnosing it under pressure.

## Cache and cleanup

```bash
sudo dnf clean all                       # everything
sudo dnf clean packages                  # downloaded rpms only
sudo dnf clean metadata
sudo dnf makecache                       # rebuild the metadata cache now
du -sh /var/cache/dnf

# Keep downloaded packages (off by default on RHEL)
sudo sed -i 's/^keepcache=.*/keepcache=1/' /etc/dnf/dnf.conf
```

Useful `/etc/dnf/dnf.conf` settings:

```
[main]
gpgcheck=1
installonly_limit=3          # how many kernels to keep
clean_requirements_on_remove=True
best=True
skip_if_unavailable=False
max_parallel_downloads=10
fastestmirror=True
defaultyes=False
```

`installonly_limit=3` is the setting that stops `/boot` filling with old kernels.

## Downloading without installing

```bash
sudo dnf download nginx                          # needs dnf-plugins-core
sudo dnf download --resolve nginx                # and its dependencies
sudo dnf download --source nginx                 # the source rpm
sudo dnf reinstall --downloadonly --downloaddir=/tmp/pkgs nginx
```

## `rpm` — querying and verifying

`rpm` is for questions about what is installed, and for repair.

```bash
# Query the installed database  (-q)
rpm -qa                                  # every installed package
rpm -qa | wc -l
rpm -q nginx                             # is it installed, and which version
rpm -qi nginx                            # full information
rpm -ql nginx                            # files it installed
rpm -qc nginx                            # its CONFIG files only
rpm -qd nginx                            # its documentation
rpm -qf /usr/sbin/nginx                  # WHICH PACKAGE owns this file
rpm -q --changelog nginx | head -30
rpm -q --requires nginx
rpm -q --provides nginx
rpm -q --scripts nginx                   # the install/remove scriptlets
rpm -qa --last | head                    # most recently installed
rpm -qa --qf '%{NAME} %{VERSION}-%{RELEASE} %{INSTALLTIME:date}\n' | sort

# Query a FILE rather than the database  (-p)
rpm -qip package.rpm
rpm -qlp package.rpm
rpm -qp --requires package.rpm

# Verify  (-V)
rpm -V nginx                             # has anything changed since install?
rpm -Va                                  # verify EVERYTHING - slow but revealing
rpm -Vf /usr/sbin/nginx
```

`rpm -V` output is a nine-character code; a dot means unchanged.

| Char | Means |
| --- | --- |
| `S` | size differs |
| `M` | mode (permissions) differs |
| `5` | **MD5 checksum differs** — the file's content changed |
| `D` | device number differs |
| `L` | symlink path differs |
| `U` | owner differs |
| `G` | group differs |
| `T` | modification time differs |
| `P` | capabilities differ |
| `c` (in column 10) | this is a config file — changes expected |
| `missing` | the file is gone |

```bash
# Find hand-edited system files, ignoring config files and timestamps
sudo rpm -Va --nomtime --nordev 2>/dev/null | grep -v '^..5......  c'

# Has a binary been tampered with?
rpm -Vf /usr/sbin/sshd
```

That first command is a genuinely useful audit: it shows every packaged file whose content differs from what the vendor shipped.

## `rpm` for installation and repair

Use these only when `dnf` cannot run:

```bash
sudo rpm -ivh package.rpm                # install, verbose, with a progress bar
sudo rpm -Uvh package.rpm                # upgrade, or install if absent
sudo rpm -Fvh *.rpm                      # freshen: upgrade only what is installed
sudo rpm -e nginx                        # erase
sudo rpm -e --nodeps nginx               # ignore dependencies - dangerous
sudo rpm -ivh --force package.rpm        # overwrite existing files

# Repair a broken rpm database
sudo rpm --rebuilddb
sudo rm -f /var/lib/rpm/__db*
sudo rpm --rebuilddb
```

**`--nodeps` and `--force` are the two flags that break systems.** They exist for recovery; using them to make an install "work" leaves a system that `dnf` can no longer reason about.

## Verifying your work

After any package task:

```bash
rpm -q nginx                             # installed?
dnf list installed nginx
systemctl is-enabled nginx               # enabled, if it is a service?
systemctl is-active nginx
dnf repolist                             # is the repository actually enabled?
```

## Exam traps

1. **`rpm -i` on a downloaded package.** Use `dnf install ./file.rpm`.
2. **dnf4 versus dnf5 syntax** for `config-manager`.
3. **Checking `enabled=` in a `.repo` file** on dnf5, where overrides live elsewhere. Use `dnf repolist --all`.
4. **`--nodeps`** to force past a dependency error.
5. **`rpm -qa | grep foo`** where `rpm -q foo` is exact and faster.
6. **Not running `dnf clean all`** after changing repository configuration, so stale metadata persists.
7. **Installing a package but not enabling its service.**
