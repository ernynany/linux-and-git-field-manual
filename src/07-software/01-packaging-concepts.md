# Packaging concepts

## What a package is

A package is an archive plus metadata. The archive holds the files; the metadata says where they go, what else must be installed first, what this package provides to others, and what scripts to run around installation.

| Part | Holds |
| --- | --- |
| File payload | the binaries, libraries, configuration and documentation |
| Dependencies | what must be installed first |
| Provides | capabilities other packages may depend on |
| Conflicts / Obsoletes | what it cannot coexist with, what it replaces |
| Scriptlets | commands run before and after install or removal |
| Signature | a cryptographic signature from the publisher |
| Changelog | what changed, and why |

The critical idea is **dependency resolution**. You ask for one package; the tool works out the full set required, checks for conflicts, orders the installation, and does it as a transaction.

## Two toolchains, two layers each

Both families separate the **low-level** tool that handles one file from the **high-level** tool that handles repositories and dependencies.

| Layer | Red Hat | Debian |
| --- | --- | --- |
| **Low level** — one package file, no dependency resolution | `rpm` | `dpkg` |
| **High level** — repositories, dependencies, transactions | `dnf` (formerly `yum`) | `apt` (formerly `apt-get`) |
| Package file | `.rpm` | `.deb` |
| Database | `/var/lib/rpm/` | `/var/lib/dpkg/` |

**Use the high-level tool.** `rpm -i` and `dpkg -i` install a file without resolving its dependencies, which is how you get a half-broken system. `dnf install ./file.rpm` and `apt install ./file.deb` install the same file **and** pull in what it needs.

The low-level tools are for **querying** — "which package owns this file?", "what did this package install?" — and for repair when the high-level tool cannot run.

## Repositories

A repository is a directory of packages plus an index. The client downloads the index, resolves dependencies against it locally, and fetches only what it needs.

|  | Red Hat | Debian |
| --- | --- | --- |
| Configuration | `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list`, `/etc/apt/sources.list.d/*` |
| Index files | `repodata/repomd.xml` | `Packages.gz`, `Release` |
| Index refresh | automatic, cached with an expiry | explicit: `apt update` |
| Local index | `createrepo_c` | `dpkg-scanpackages` |

**The one operational difference that matters:** `apt` needs you to run `apt update` before it knows what exists. `dnf` refreshes its metadata on its own when the cache expires. Forgetting `apt update` and then wondering why a package "does not exist" is the most common Debian mistake.

## Versions and comparison

```
nginx-1.24.0-2.el9.x86_64.rpm
  │     │      │  │    └─ architecture
  │     │      │  └───── distribution tag
  │     │      └──────── package release (packaging changes)
  │     └────────────── upstream version
  └──────────────────── name

nginx_1.24.0-2ubuntu1_amd64.deb
```

**Release versus version:** the upstream version is the software's own; the release increments when the *packaging* changes without the software changing — a patch applied, a build fix, a spec correction. `1.24.0-2` is a repackaging of the same `1.24.0`.

An **epoch** overrides normal comparison when upstream versioning goes backwards. `1:1.0` is newer than `9.9` because the epoch is compared first. You will see it occasionally in `dnf` output as `1:` before the version.

```bash
# Compare two versions
rpmdev-vercmp 1.24.0-1.el9 1.24.0-2.el9     # RHEL, from rpmdevtools
dpkg --compare-versions 1.24.0-1 lt 1.24.0-2 && echo older   # Debian
```

## Package signing

Repositories sign their metadata, and packages are signed individually. The client verifies against imported public keys and refuses anything unsigned or wrongly signed.

```bash
# RHEL
rpm -qa gpg-pubkey*                               # imported keys
rpm -qi gpg-pubkey-fd431d51-4ae0493b | head
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
rpm -K package.rpm                                # verify a file's signature
rpm --checksig package.rpm

# Debian/Ubuntu
ls /etc/apt/keyrings/ /usr/share/keyrings/
apt-key list                                      # deprecated, still informative
gpg --show-keys /usr/share/keyrings/docker.gpg
```

**Never disable signature checking to make an install work.** `--nogpgcheck` and `--allow-unauthenticated` exist for building images and testing, not for production. If a signature fails, either the key is missing (import it) or something is genuinely wrong.

Modern Debian practice has moved away from the system-wide `apt-key` to **per-repository keyrings**, because a key added globally can sign packages for *any* repository:

```bash
# The modern, correct pattern
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
```

The `signed-by=` clause scopes the key to that one repository, which is the point.

## Configuration file handling

When a package update ships a changed configuration file and you have edited the local copy, the two families behave differently — and this is a real operational difference:

|  | Red Hat | Debian |
| --- | --- | --- |
| You edited it, package has a new one | keeps **yours**, writes the new one as `.rpmnew` | **prompts you**, or keeps yours depending on settings |
| You edited it, file removed from package | saves yours as `.rpmsave` | leaves it |
| Find the leftovers | `find /etc -name '*.rpmnew' -o -name '*.rpmsave'` | `find /etc -name '*.dpkg-dist' -o -name '*.dpkg-old'` |

```bash
# After any significant update, check for these - they are silently ignored
sudo find /etc -name '*.rpmnew' -o -name '*.rpmsave' 2>/dev/null
sudo find /etc -name '*.dpkg-*' 2>/dev/null
```

A `.rpmnew` file means **the vendor changed the default and you are not using it**. New directives in it may matter. Diff them:

```bash
sudo diff /etc/ssh/sshd_config /etc/ssh/sshd_config.rpmnew
```

This check after every upgrade is the difference between a system that drifts quietly and one you understand.

## Transactions and rollback

`dnf` records every transaction and can undo it. `apt` cannot.

```bash
# RHEL
sudo dnf history
sudo dnf history info 42
sudo dnf history undo 42
sudo dnf history rollback 40

# Debian - the nearest equivalents
less /var/log/apt/history.log
less /var/log/dpkg.log
sudo apt install package=1.2.3-1        # downgrade by pinning a version
```

This asymmetry should change how you behave: on Debian, **read the proposed changes before pressing `Y`**, because there is no undo. `apt` prints exactly what it will install, upgrade and remove; the list is worth reading when it is longer than you expected.

## Exam traps

1. **`rpm -i` or `dpkg -i`** instead of the high-level tool, leaving unmet dependencies.
2. **Forgetting `apt update`** before `apt install`.
3. **Disabling GPG checks** to force an install.
4. **Ignoring `.rpmnew` files** after an upgrade.
5. **`apt-key add`** instead of a scoped keyring — deprecated and insecure.
6. **Assuming `apt` can roll back.** It cannot; read before confirming.
