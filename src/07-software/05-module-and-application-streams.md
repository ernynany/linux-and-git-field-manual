# Module and application streams

## The problem these solved

RHEL supports a release for ten years, but nobody wants a ten-year-old PHP. **AppStream** splits the distribution in two:

| Repository | Holds | Lifecycle |
| --- | --- | --- |
| **BaseOS** | the core operating system — kernel, systemd, glibc, core utilities | the full major-release lifetime |
| **AppStream** | applications, languages, databases, developer tools | shorter, per-component |

Both are enabled by default and you install from them identically. The split matters when you build repository files — you need **both** — which is why the ISO-repository example in the previous section defines two entries.

```bash
dnf repolist
# baseos      Rocky Linux 9 - BaseOS
# appstream   Rocky Linux 9 - AppStream
```

## Modularity — and its retirement

On RHEL 8 and 9, AppStream additionally used **modules**: several versions of the same software, each a selectable "stream", of which only one could be enabled at a time.

**This matters for RHEL 8 and 9 and is worth knowing for exams on those versions. On RHEL 10 and Rocky 10 modularity is gone** — `dnf module list` prints a deprecation warning and an empty list, and on Fedora dnf5 reports that no module streams exist. Red Hat replaced it with separately versioned packages (`postgresql16-server` as a package name rather than `postgresql:16` as a stream).

If you are preparing for RHCSA on RHEL 9, learn this section. If you are on RHEL 10, read it once so the commands are not a surprise and move on.

## Module commands (RHEL 8 and 9)

```bash
dnf module list                          # every module and its streams
dnf module list nodejs
dnf module info nodejs
dnf module info --profile nodejs:18
dnf module provides node
```

```
Name     Stream      Profiles                     Summary
nodejs   18 [d]      common [d], development      Javascript runtime
nodejs   20          common [d], development      Javascript runtime
nodejs   22          common [d], development      Javascript runtime

[d] default  [e] enabled  [x] disabled  [i] installed
```

Those bracketed markers are the whole interface: `[d]` is the default stream, `[e]` is enabled, `[i]` is installed.

```bash
# Enable a stream, then install from it
sudo dnf module enable nodejs:20
sudo dnf install nodejs

# Or in one step
sudo dnf module install nodejs:20/common

# Switch streams - requires removing the old one first
sudo dnf module reset nodejs             # forget the stream choice
sudo dnf module install nodejs:22

# Or let dnf handle the switch
sudo dnf module switch-to nodejs:22

sudo dnf module disable nodejs
sudo dnf module remove nodejs:20
```

**`dnf module reset` is the command people miss.** Once a stream is enabled, `dnf` will not silently move you to a different one — it refuses with a conflict message. `reset` clears the choice so a new stream can be enabled.

```bash
# The full, reliable switch sequence
sudo dnf module reset nodejs
sudo dnf module enable nodejs:22
sudo dnf distro-sync nodejs
```

Common modules on RHEL 9: `nodejs`, `php`, `python39`/`python311`, `postgresql`, `mysql`, `mariadb`, `redis`, `ruby`, `nginx`, `perl`, `maven`, `container-tools`.

## The practical workflow

"Install PostgreSQL 15" on RHEL 9:

```bash
dnf module list postgresql
sudo dnf module reset postgresql
sudo dnf module enable postgresql:15
sudo dnf install -y postgresql-server

# Verify you got what you asked for
dnf module list postgresql | grep '\[e\]'
postgres --version
rpm -q postgresql-server
```

On RHEL 10, the same goal:

```bash
dnf search postgresql
sudo dnf install -y postgresql16-server
```

Simpler, and the reason modularity was retired.

## When a module blocks an install

```bash
# Symptom:
# Error: Problem: package X requires Y, but none of the providers can be installed

# Is a module stream constraining it?
dnf module list | grep -i '\[e\]'
sudo dnf module reset <module>

# Does a third-party repo need to override modular content?
# Add to that repo's .repo file:
module_hotfixes=1
```

`module_hotfixes=1` is what you add when, for example, the official nginx.org repository is ignored because the `nginx` module claims the package name. Without it, `dnf` prefers the module and your third-party repository appears to do nothing.

## CodeReady Builder / PowerTools

A repository of development packages — headers, build dependencies — disabled by default and required by much of EPEL:

```bash
# RHEL 9/10
sudo subscription-manager repos --enable codeready-builder-for-rhel-9-x86_64-rpms

# Rocky / Alma 9
sudo dnf config-manager --set-enabled crb

# Rocky / Alma 8
sudo dnf config-manager --set-enabled powertools

dnf repolist | grep -iE 'crb|codeready|powertools'
```

If an EPEL package fails to install with unresolvable dependencies, CRB being disabled is the first thing to check.

## Exam traps

1. **Forgetting to enable a stream** before installing, so you get the default version.
2. **Not running `dnf module reset`** before switching streams, and reading the conflict as a broken system.
3. **A repository file that defines only BaseOS**, so AppStream packages are unavailable.
4. **Assuming modularity exists on RHEL 10.** It does not.
5. **A third-party repo ignored** because a module owns the name — `module_hotfixes=1`.
6. **EPEL failing** because CRB or PowerTools is disabled.
