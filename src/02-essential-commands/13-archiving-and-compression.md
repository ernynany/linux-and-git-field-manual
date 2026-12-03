# Archiving and compression

## Two separate jobs

On Linux, **archiving** (many files into one) and **compression** (making it smaller) are different tools. `tar` archives. `gzip`, `bzip2`, `xz` and `zstd` compress. `tar` can call a compressor for you, which is why `.tar.gz` exists. `zip` is the outlier that does both.

This explains the extensions:

| Extension | What it is |
| --- | --- |
| `.tar` | an uncompressed archive |
| `.tar.gz`, `.tgz` | tar, gzip-compressed |
| `.tar.bz2`, `.tbz2` | tar, bzip2-compressed |
| `.tar.xz`, `.txz` | tar, xz-compressed |
| `.tar.zst` | tar, zstd-compressed |
| `.gz`, `.bz2`, `.xz`, `.zst` | a **single** compressed file, no archive |
| `.zip` | archive and compression together |

## `tar` — the three modes

Everything starts with choosing one of three mutually exclusive operations:

| Flag | Operation |
| --- | --- |
| `-c` | **create** |
| `-x` | **extract** |
| `-t` | **list** (table of contents) |

And then `-f <file>` names the archive. `-f` must come last among clustered flags, because the filename follows it.

```bash
# Create
tar -cf archive.tar dir/
tar -czf archive.tar.gz dir/          # z = gzip
tar -cjf archive.tar.bz2 dir/         # j = bzip2
tar -cJf archive.tar.xz dir/          # J = xz
tar --zstd -cf archive.tar.zst dir/   # zstd
tar -czvf archive.tar.gz dir/         # v = verbose

# List - ALWAYS do this before extracting
tar -tf archive.tar.gz
tar -tvf archive.tar.gz               # long format, with permissions

# Extract
tar -xf archive.tar.gz                # here
tar -xf archive.tar.gz -C /target/    # somewhere else
tar -xvf archive.tar.gz
tar -xf archive.tar.gz path/to/one-file   # just one member
```

**Modern `tar` auto-detects compression on read.** You do not need `-z`, `-j` or `-J` when extracting or listing — `tar -xf` handles any of them. You *do* need them when creating.

**List before you extract.** A badly built archive dumps its files directly into your current directory instead of into a folder:

```bash
tar -tf mystery.tar.gz | head
# If everything starts with a common directory  -> safe to extract here
# If you see bare filenames                     -> extract into a new directory
mkdir unpack && tar -xf mystery.tar.gz -C unpack
```

## `tar` flags worth knowing

| Flag | Effect |
| --- | --- |
| `-v` | verbose — list files as they are processed |
| `-C <dir>` | change to this directory first |
| `-p` | preserve permissions (automatic for root when extracting) |
| `--exclude='PATTERN'` | skip matching paths |
| `--exclude-from=FILE` | read patterns from a file |
| `-h` | follow symlinks, store the target's contents |
| `--acls --xattrs --selinux` | preserve ACLs, xattrs and SELinux contexts |
| `-z`, `-j`, `-J`, `--zstd` | gzip, bzip2, xz, zstd |
| `--strip-components=N` | drop N leading path elements when extracting |
| `-u` | append only files newer than those in the archive |
| `-r` | append files (uncompressed archives only) |
| `--diff`, `-d` | compare the archive against the filesystem |
| `-P` | keep leading `/` — dangerous, see below |

```bash
# A proper system backup
sudo tar --acls --xattrs --selinux -czf /backup/etc-$(date +%F).tar.gz /etc

# Exclusions
tar -czf site.tar.gz /srv/site \
    --exclude='*.log' --exclude='cache/' --exclude='.git'

# Strip a wrapper directory while extracting
tar -xf app-1.2.3.tar.gz --strip-components=1 -C /opt/app

# Verify an archive against the live filesystem
tar -df backup.tar.gz

# Append to an uncompressed archive
tar -rf archive.tar extra-file.txt
```

`--strip-components=1` is the one you will use constantly when building from source, because release tarballs wrap everything in a versioned directory.

## The leading-slash warning

`tar` strips the leading `/` by default and tells you so:

```
tar: Removing leading `/' from member names
```

This is a safety feature: it means extraction is relative to wherever you are, so an archive of `/etc` cannot overwrite the real `/etc` by accident. `tar -P` preserves absolute paths and removes that protection — avoid it.

```bash
# Restore /etc from a backup, deliberately
cd / && sudo tar -xzf /backup/etc-2026-12-01.tar.gz
```

## Single-file compressors

These **replace** the original file by default — a frequent surprise.

```bash
gzip file.txt            # creates file.txt.gz, REMOVES file.txt
gzip -k file.txt         # -k keeps the original
gzip -9 file.txt         # maximum compression (1 = fastest)
gzip -d file.txt.gz      # decompress
gunzip file.txt.gz       # the same
zcat file.txt.gz         # read without decompressing
gzip -l file.txt.gz      # sizes and ratio
gzip -t file.txt.gz      # test integrity

bzip2 file.txt           # -> file.txt.bz2
bunzip2 file.txt.bz2
bzcat file.txt.bz2

xz file.txt              # -> file.txt.xz
unxz file.txt.xz
xzcat file.txt.xz

zstd file.txt            # -> file.txt.zst  (keeps the original by default)
unzstd file.txt.zst
zstdcat file.txt.zst
```

Choosing between them:

| Tool | Speed | Ratio | Use for |
| --- | --- | --- | --- |
| `gzip` | fast | moderate | the universal default; everything can read it |
| `bzip2` | slow | better | legacy archives; being retired |
| `xz` | very slow | best | release tarballs, long-term archival |
| `zstd` | very fast | good | modern default; what `dnf` and `btrfs` use |

`zstd` is the right choice for new work: near-gzip speed with near-xz ratios. `xz` wins when the archive is written once and downloaded many times.

## `zip` and `unzip`

Use these for interoperability with Windows, not for Linux backups — `zip` does not preserve ownership or permissions reliably.

```bash
zip archive.zip file1 file2
zip -r archive.zip directory/
zip -e secret.zip file.txt            # encrypted, prompts for a password
zip -9 -r archive.zip dir/

unzip archive.zip
unzip -l archive.zip                  # list, do not extract
unzip -t archive.zip                  # test
unzip archive.zip -d /target/
unzip -o archive.zip                  # overwrite without asking
unzip -j archive.zip                  # junk paths, flatten
```

## Converting between formats

A classic exam task: take a `.tar.bz2` and produce a `.tar.gz` without leaving stray files behind.

```bash
# Decompress one, compress with the other - straight through a pipe
bzcat archive.tar.bz2 | gzip -9 > archive.tar.gz

# Or in two explicit steps
bunzip2 -k archive.tar.bz2      # -k keeps the .bz2
gzip -9 archive.tar             # -> archive.tar.gz

# xz to gzip
xzcat archive.tar.xz | gzip -9 > archive.tar.gz

# Verify the contents are identical
tar -tf archive.tar.bz2 | sort > /tmp/before
tar -tf archive.tar.gz  | sort > /tmp/after
diff /tmp/before /tmp/after && echo 'identical'
```

That verification step is the half of the task people forget. **Sort both listings before diffing** — member order can differ even when the contents match.

## Archiving over the network and to tape

```bash
# Copy a directory tree over SSH, preserving everything
tar -czf - /srv/app | ssh user@host 'cd /srv && tar -xzf -'

# Pull one the other way
ssh user@host 'tar -czf - /srv/app' | tar -xzf - -C /restore

# Split a huge archive into DVD-sized pieces
tar -czf - /srv | split -b 4G - backup.tar.gz.part-
cat backup.tar.gz.part-* | tar -xzf -
```

The `-f -` convention means "use stdin/stdout instead of a file", and it is what makes `tar` work in pipelines.

## `cpio` and `dd`

You will meet `cpio` in exactly one place — initramfs images:

```bash
# Inspect an initramfs (RHEL has a wrapper that does this for you)
lsinitrd /boot/initramfs-$(uname -r).img          # RHEL
lsinitramfs /boot/initrd.img-$(uname -r)          # Debian/Ubuntu

# The manual way
mkdir /tmp/initrd && cd /tmp/initrd
zcat /boot/initrd.img-$(uname -r) | cpio -idmv
```

`dd` copies blocks, not files — it belongs to the Storage chapter, but appears here because people reach for it:

```bash
dd if=/dev/sda of=/backup/sda.img bs=4M status=progress
dd if=/dev/zero of=swapfile bs=1M count=2048
```

## Exam traps

1. **`-f` must be last** in a clustered flag group. `tar -cfz` is wrong; `tar -czf` is right.
2. **`gzip` deletes the original.** Use `-k` when the task says to keep both.
3. **List before extracting.** An archive without a top-level directory scatters files across your current directory, and the task that follows will fail for unrelated-looking reasons.
4. **Sort before diffing two archive listings.** Order is not guaranteed.
5. **Plain `tar` loses SELinux contexts.** For a system backup on RHEL, add `--selinux --acls --xattrs`.
6. **Extracting as a non-root user** gives you the files, but ownership becomes yours. Restore system archives as root.
7. **`tar -tf` on a `.gz` works without `-z`** on modern tar — but creating still needs the flag.
