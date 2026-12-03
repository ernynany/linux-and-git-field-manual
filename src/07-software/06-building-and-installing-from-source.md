# Building and installing from source

An explicit LFCS objective, and a real skill: you will meet software with no package for your distribution, or you will need a version the repositories do not carry.

## Install the toolchain first

```bash
# RHEL
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y gcc gcc-c++ make cmake autoconf automake libtool pkgconf-pkg-config

# Debian/Ubuntu
sudo apt update
sudo apt install -y build-essential
sudo apt install -y autoconf automake libtool pkg-config cmake
```

`@"Development Tools"` and `build-essential` are direct equivalents and the answer to "prepare this system to compile software".

## The classic autotools sequence

```bash
# 1. Download and verify
cd /usr/local/src
sudo curl -LO https://example.com/foo-1.2.3.tar.gz
sudo curl -LO https://example.com/foo-1.2.3.tar.gz.sha256
sha256sum -c foo-1.2.3.tar.gz.sha256

# 2. ALWAYS list before extracting
tar -tzf foo-1.2.3.tar.gz | head
sudo tar -xzf foo-1.2.3.tar.gz
cd foo-1.2.3

# 3. Read the instructions - they are always there
ls
less README INSTALL

# 4. Configure
./configure --help | less
./configure --prefix=/usr/local

# 5. Build
make -j"$(nproc)"

# 6. Test, if the project provides tests
make check          # or: make test

# 7. Install
sudo make install

# 8. Make the linker aware of any new libraries
sudo ldconfig

# 9. Verify
which foo
foo --version
```

`make -j"$(nproc)"` runs one compile job per CPU and is the difference between a two-minute build and a twenty-minute one.

## `./configure` options worth knowing

| Option | Does |
| --- | --- |
| `--prefix=/usr/local` | installation root (**the default, and the right one**) |
| `--prefix=/opt/foo` | keep it entirely self-contained |
| `--sysconfdir=/etc` | put configuration in `/etc` rather than `/usr/local/etc` |
| `--localstatedir=/var` | variable data under `/var` |
| `--enable-FEATURE`, `--disable-FEATURE` | optional features |
| `--with-PACKAGE`, `--without-PACKAGE` | optional dependencies |
| `--build`, `--host` | cross-compilation |

```bash
./configure --prefix=/usr/local --sysconfdir=/etc --localstatedir=/var \
            --enable-ssl --with-systemd
```

**Never `--prefix=/usr`.** That installs into territory the package manager owns, and the next package update will overwrite or conflict with your files. `/usr/local` exists precisely for locally compiled software, and the FHS reserves it for exactly this.

## When `./configure` fails

It almost always fails on a missing **development** package — the headers, not the library itself.

```
configure: error: OpenSSL development headers not found
```

```bash
# RHEL - the -devel suffix
sudo dnf install -y openssl-devel zlib-devel pcre-devel libxml2-devel

# Debian/Ubuntu - the -dev suffix
sudo apt install -y libssl-dev zlib1g-dev libpcre3-dev libxml2-dev

# Find the right package name
dnf provides '*/openssl/ssl.h'           # RHEL
apt-file search openssl/ssl.h            # Debian

# Let the package manager install the build dependencies for you
sudo dnf builddep nginx                  # RHEL, needs dnf-plugins-core
sudo apt build-dep nginx                 # Debian - needs deb-src in sources
```

`dnf builddep` / `apt build-dep` is the shortcut: if a package exists for roughly the same software, it installs everything needed to compile it.

`config.log` holds the actual error when the message is unhelpful:

```bash
tail -50 config.log
grep -B5 -A5 'error' config.log | tail -40
```

## cmake projects

```bash
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release
make -j"$(nproc)"
sudo make install

# Or with cmake driving the build
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build build -j"$(nproc)"
sudo cmake --install build

# See available options
cmake -LAH ..
ccmake ..                 # a curses interface
```

Building in a separate `build/` directory is standard practice with cmake and keeps the source tree clean.

## Uninstalling — plan for it before you install

This is the real problem with source installs: `make install` scatters files and `make uninstall` is **optional**, so many projects do not provide it.

**Option 1 — `make uninstall`, if it exists:**

```bash
cd /usr/local/src/foo-1.2.3     # the ORIGINAL build directory, still configured
sudo make uninstall
```

This only works from the same directory with the same configuration. Delete the build tree and you have lost the ability to uninstall cleanly. **Keep build directories.**

**Option 2 — `DESTDIR`, to see exactly what gets installed:**

```bash
make install DESTDIR=/tmp/foo-staging
find /tmp/foo-staging -type f | sed 's|/tmp/foo-staging||' | sort

# Keep the list, then install for real
find /tmp/foo-staging -type f | sed 's|/tmp/foo-staging||' | sudo tee /usr/local/src/foo.filelist
sudo make install

# To remove later
sudo xargs rm -f < /usr/local/src/foo.filelist
```

`DESTDIR` prefixes every installation path without changing anything compiled in, which is exactly what packaging systems use internally. Running it against a staging directory first is the safest way to know what a source install will put on your system.

**Option 3 — a self-contained prefix:**

```bash
./configure --prefix=/opt/foo
make && sudo make install
echo 'export PATH="/opt/foo/bin:$PATH"' | sudo tee /etc/profile.d/foo.sh

# Uninstalling is then trivial
sudo rm -rf /opt/foo /etc/profile.d/foo.sh
```

**Option 4 — build a real package.** The next section covers it, and it is the right answer for anything you will deploy more than once.

**Option 5 — `checkinstall`**, which wraps `make install` and produces a `.deb` or `.rpm`:

```bash
sudo apt install -y checkinstall          # Debian/Ubuntu
sudo checkinstall --install=no            # build the package, do not install it
sudo checkinstall -D                      # force .deb
sudo checkinstall -R                      # force .rpm
```

The packages it produces are crude, but they are trackable and removable, which is the whole point.

## Making the system find it

```bash
# Is /usr/local/bin in PATH? It usually is.
echo "$PATH" | tr ':' '\n' | grep local

# New shared libraries under /usr/local/lib
cat /etc/ld.so.conf.d/*.conf
echo '/usr/local/lib' | sudo tee /etc/ld.so.conf.d/local.conf
sudo ldconfig
ldconfig -p | grep foo

# Does the binary find its libraries?
ldd /usr/local/bin/foo
# 'not found' means a missing library or a missing ldconfig run

# Man pages
echo '/usr/local/share/man' | sudo tee -a /etc/man_db.conf   # usually automatic
mandb
```

`ldd` showing `not found` after a source install is nearly always a forgotten `ldconfig`.

## Running it as a service

A source-installed daemon has no unit file. Write one — the Boot & systemd chapter covers this in full:

```bash
sudo tee /etc/systemd/system/foo.service >/dev/null <<'EOF'
[Unit]
Description=Foo daemon
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/foo --config /etc/foo.conf
Restart=on-failure
User=foo

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now foo

# On RHEL, label the binary or SELinux may block it
sudo restorecon -v /usr/local/bin/foo
```

## A complete worked build

```bash
# Prepare
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y pcre-devel zlib-devel openssl-devel

# Fetch and verify
cd /usr/local/src
sudo curl -LO https://nginx.org/download/nginx-1.26.2.tar.gz
tar -tzf nginx-1.26.2.tar.gz | head -3
sudo tar -xzf nginx-1.26.2.tar.gz
cd nginx-1.26.2

# Configure, build, stage
sudo ./configure --prefix=/opt/nginx --with-http_ssl_module --with-http_v2_module
sudo make -j"$(nproc)"
sudo make install DESTDIR=/tmp/nginx-stage
find /tmp/nginx-stage -type f | head -20          # see exactly what lands where

# Install for real
sudo make install
sudo ldconfig

# Verify
/opt/nginx/sbin/nginx -V
/opt/nginx/sbin/nginx -t
```

## Exam traps

1. **`--prefix=/usr`**, colliding with packaged files.
2. **Missing `-devel`/`-dev` packages** — the single most common configure failure.
3. **Deleting the build directory**, so `make uninstall` is gone forever.
4. **No `ldconfig`** after installing shared libraries.
5. **Not extracting into its own directory**, scattering files.
6. **`make install` without `sudo`** — and `sudo make install` picking up a different environment; use `sudo -E` if the build needs your variables.
7. **No unit file**, so the service does not start at boot.
