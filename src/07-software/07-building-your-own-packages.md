# Building your own packages

Packaging is the right answer whenever software must be deployed to more than one machine. A package is trackable, removable, upgradeable and auditable; a `make install` is none of those.

This is beyond the LFCS objectives and at the edge of RHCSA, but it is core professional practice and worth a working knowledge.

## RPM: the directory layout

```bash
sudo dnf install -y rpm-build rpmdevtools rpmlint
rpmdev-setuptree
tree ~/rpmbuild
```

```
~/rpmbuild/
├── BUILD      where the source is unpacked and compiled
├── BUILDROOT  the staging directory - a fake root
├── RPMS       finished binary packages, by architecture
├── SOURCES    source tarballs and patches go here
├── SPECS      the .spec recipe
└── SRPMS      source packages
```

**Never build packages as root.** A bad `%install` section running as root writes into your real filesystem instead of `BUILDROOT`.

## A complete spec file

```bash
rpmdev-newspec ~/rpmbuild/SPECS/mytool.spec     # generates a template
vim ~/rpmbuild/SPECS/mytool.spec
```

```spec
Name:           mytool
Version:        1.0.0
Release:        1%{?dist}
Summary:        A small inventory reporting tool

License:        MIT
URL:            https://example.com/mytool
Source0:        %{name}-%{version}.tar.gz

BuildRequires:  gcc, make
Requires:       bash, python3 >= 3.9

%description
mytool collects host inventory and writes a JSON report.
It is intended to be run from a systemd timer.

%prep
%autosetup

%build
%make_build

%install
%make_install
install -D -m 0644 %{name}.service %{buildroot}%{_unitdir}/%{name}.service
install -D -m 0644 %{name}.conf    %{buildroot}%{_sysconfdir}/%{name}.conf

%files
%license LICENSE
%doc README.md
%{_bindir}/%{name}
%{_unitdir}/%{name}.service
%config(noreplace) %{_sysconfdir}/%{name}.conf

%post
%systemd_post %{name}.service

%preun
%systemd_preun %{name}.service

%postun
%systemd_postun_with_restart %{name}.service

%changelog
* Mon Dec 01 2026 Your Name <you@example.com> - 1.0.0-1
- Initial package
```

| Section | Does |
| --- | --- |
| `%prep` | unpack and patch the source; `%autosetup` does both |
| `%build` | compile |
| `%install` | install into `%{buildroot}` — **never into the real filesystem** |
| `%files` | **every** file the package owns; a missing entry is a build error |
| `%pre`, `%post`, `%preun`, `%postun` | scriptlets around install and removal |
| `%changelog` | required, and `rpmlint` complains without it |

`%config(noreplace)` is the directive that makes upgrades behave: the user's edited config is kept and the new one lands as `.rpmnew`. Without `noreplace`, an upgrade overwrites their configuration.

The macros save you from hard-coding paths:

```bash
rpm --eval '%{_bindir}'          # /usr/bin
rpm --eval '%{_sysconfdir}'      # /etc
rpm --eval '%{_unitdir}'         # /usr/lib/systemd/system
rpm --eval '%{_libdir}'          # /usr/lib64
rpm --eval '%{dist}'             # .el9
rpm --eval '%{_topdir}'          # ~/rpmbuild
```

## Building it

```bash
cp mytool-1.0.0.tar.gz ~/rpmbuild/SOURCES/

rpmlint ~/rpmbuild/SPECS/mytool.spec        # check before building

rpmbuild -ba ~/rpmbuild/SPECS/mytool.spec   # binary AND source packages
rpmbuild -bb ~/rpmbuild/SPECS/mytool.spec   # binary only
rpmbuild -bs ~/rpmbuild/SPECS/mytool.spec   # source only
rpmbuild -bp ~/rpmbuild/SPECS/mytool.spec   # stop after %prep - for debugging
rpmbuild -bi ~/rpmbuild/SPECS/mytool.spec   # stop after %install

ls ~/rpmbuild/RPMS/x86_64/
rpmlint ~/rpmbuild/RPMS/x86_64/mytool-1.0.0-1.el9.x86_64.rpm

# Inspect before installing
rpm -qip ~/rpmbuild/RPMS/x86_64/mytool-1.0.0-1.el9.x86_64.rpm
rpm -qlp ~/rpmbuild/RPMS/x86_64/mytool-1.0.0-1.el9.x86_64.rpm

sudo dnf install ~/rpmbuild/RPMS/x86_64/mytool-1.0.0-1.el9.x86_64.rpm
```

Building cleanly in a chroot, which is what real build systems do:

```bash
sudo dnf install -y mock
sudo usermod -aG mock "$USER"      # log out and back in
mock -r rocky-9-x86_64 ~/rpmbuild/SRPMS/mytool-1.0.0-1.el9.src.rpm
ls /var/lib/mock/rocky-9-x86_64/result/
```

`mock` builds in a minimal container, so it catches missing `BuildRequires` that your own machine happens to satisfy — the most common packaging bug.

## Rebuilding an existing source RPM

A frequent real task: you need a packaged application with one option changed.

```bash
dnf download --source nginx
rpm -i nginx-1.24.0-2.el9.src.rpm         # unpacks into ~/rpmbuild
vim ~/rpmbuild/SPECS/nginx.spec           # change the configure flags
sudo dnf builddep ~/rpmbuild/SPECS/nginx.spec
rpmbuild -ba ~/rpmbuild/SPECS/nginx.spec
```

**Bump the `Release:` field** when you do this, so your build sorts above the vendor's and does not get overwritten on the next update — `1%{?dist}` becomes `1.local1%{?dist}`.

## Debian packages

```bash
sudo apt install -y build-essential devscripts debhelper dh-make lintian
```

The quick route, for a simple binary:

```bash
mkdir -p mytool_1.0.0/DEBIAN
mkdir -p mytool_1.0.0/usr/bin mytool_1.0.0/etc

cp mytool mytool_1.0.0/usr/bin/
cp mytool.conf mytool_1.0.0/etc/

cat > mytool_1.0.0/DEBIAN/control <<'EOF'
Package: mytool
Version: 1.0.0
Section: utils
Priority: optional
Architecture: amd64
Depends: bash, python3 (>= 3.9)
Maintainer: Your Name <you@example.com>
Description: A small inventory reporting tool
 mytool collects host inventory and writes a JSON report.
 Continuation lines begin with a single space.
EOF

cat > mytool_1.0.0/DEBIAN/postinst <<'EOF'
#!/bin/sh
set -e
systemctl daemon-reload || true
EOF
chmod 755 mytool_1.0.0/DEBIAN/postinst

dpkg-deb --build --root-owner-group mytool_1.0.0
lintian mytool_1.0.0.deb
dpkg -I mytool_1.0.0.deb
dpkg -c mytool_1.0.0.deb
sudo apt install ./mytool_1.0.0.deb
```

The proper route, using `debhelper`:

```bash
cd mytool-1.0.0
dh_make --createorig -s -y -e you@example.com
vim debian/control debian/changelog debian/rules
debuild -us -uc           # build unsigned
lintian ../mytool_1.0.0-1_amd64.deb
```

| File | Holds |
| --- | --- |
| `debian/control` | name, dependencies, description |
| `debian/changelog` | versions — **the version comes from here** |
| `debian/rules` | the build recipe, a makefile |
| `debian/install` | which files go where |
| `debian/postinst`, `prerm` | scripts around install and removal |
| `debian/copyright` | licensing |

```bash
dch -i            # add a changelog entry and bump the version properly
```

## When to package and when not to

| Situation | Do |
| --- | --- |
| One machine, one-off, you will remember | `make install` with `--prefix=/opt/foo` |
| Several machines, or it will be upgraded | build a package |
| You need a vendor package with one change | rebuild the source package |
| Deploying your own application | build a package, or a container image |
| A quick trackable wrapper | `checkinstall` |

## Exam traps

1. **Building as root**, so `%install` writes to the real filesystem.
2. **A file installed but missing from `%files`** — `rpmbuild` fails with "Installed (but unpackaged) file(s) found".
3. **No `%config(noreplace)`**, so upgrades destroy user configuration.
4. **Missing `BuildRequires`** that your machine happens to have. Build with `mock`.
5. **Not bumping `Release:`** on a local rebuild, so the vendor's package replaces it.
6. **A `DEBIAN/control` description** whose continuation lines lack the leading space — the package will not build.
