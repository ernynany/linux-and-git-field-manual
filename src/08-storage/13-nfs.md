# NFS

An explicit RHCSA objective ("mount and unmount network file systems using NFS") and a recurring LFCS task.

## Versions

| Version | Transport | Ports | Notes |
| --- | --- | --- | --- |
| NFSv3 | TCP/UDP | 111 + several dynamic | needs `rpcbind`; painful through a firewall |
| **NFSv4** | **TCP only** | **2049 only** | stateful, Kerberos-capable, **use this** |
| NFSv4.1/4.2 | TCP | 2049 | server-side copy, sparse files |

**Use NFSv4.** One port means one firewall rule, and no `rpcbind` to secure. NFSv3 exists for old clients.

## Server setup

```bash
# RHEL
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
# Debian/Ubuntu
sudo apt install -y nfs-kernel-server
sudo systemctl enable --now nfs-server

# 1. The directory to share
sudo mkdir -p /srv/nfs/share
sudo chown nobody:nobody /srv/nfs/share
sudo chmod 755 /srv/nfs/share

# 2. Declare the export
sudo tee /etc/exports.d/share.exports >/dev/null <<'EOF'
/srv/nfs/share  192.168.1.0/24(rw,sync,no_subtree_check)
EOF

# 3. Apply
sudo exportfs -rav
sudo exportfs -v              # show what is exported
showmount -e localhost

# 4. Firewall
# RHEL
sudo firewall-cmd --add-service=nfs --permanent
sudo firewall-cmd --add-service=mountd --add-service=rpc-bind --permanent  # v3 only
sudo firewall-cmd --reload
# Debian/Ubuntu
sudo ufw allow from 192.168.1.0/24 to any port nfs

# 5. SELinux, on RHEL
sudo setsebool -P nfs_export_all_rw on
sudo semanage fcontext -a -t nfs_t '/srv/nfs(/.*)?'
sudo restorecon -Rv /srv/nfs
```

## Export options

```
/srv/nfs/share  192.168.1.0/24(rw,sync,no_subtree_check,root_squash)
/srv/nfs/ro     *(ro,sync,no_subtree_check)
/srv/nfs/home   192.168.1.10(rw,sync,no_root_squash)
/srv/nfs/data   client1(rw,sync) client2(ro,sync)
```

| Option | Means |
| --- | --- |
| `rw` / `ro` | read-write or read-only |
| `sync` | commit writes before replying — **safe**, and the default |
| `async` | reply before committing — faster, **can lose data on a crash** |
| `root_squash` | map remote root to `nobody` — **the default, keep it** |
| `no_root_squash` | remote root is real root — a serious risk |
| `all_squash` | map every user to `nobody` |
| `anonuid=`, `anongid=` | which identity to squash to |
| `no_subtree_check` | skip a check that causes problems — recommended |
| `secure` | require a source port below 1024 (default) |
| `fsid=0` | mark this as the NFSv4 root of the exported namespace |

**`no_root_squash` hands root on your server to anyone who is root on a client.** Any machine on that network — including a laptop someone brought in — can then write setuid binaries into the share. It exists for specific cases like diskless booting; it is not a fix for a permission problem.

Client specifications: a single host, an IP, a network like `192.168.1.0/24`, a wildcard like `*.example.com`, or `*` for everyone. **Never export `rw` to `*`.**

```bash
# Apply changes
sudo exportfs -rav             # re-export everything
sudo exportfs -ua              # unexport everything
sudo exportfs -v
cat /var/lib/nfs/etab          # what the kernel actually has
```

## Client setup

```bash
# RHEL
sudo dnf install -y nfs-utils
# Debian/Ubuntu
sudo apt install -y nfs-common

# Discover what a server offers (NFSv3 style; may be blocked on v4-only servers)
showmount -e server.example.com

# Mount by hand
sudo mkdir -p /mnt/nfs
sudo mount -t nfs server.example.com:/srv/nfs/share /mnt/nfs
sudo mount -t nfs4 server:/share /mnt/nfs
sudo mount -t nfs -o vers=4.2,rw,hard,timeo=600 server:/srv/nfs/share /mnt/nfs

# Confirm
mount | grep nfs
findmnt -t nfs4
nfsstat -m                     # the options actually negotiated
```

Permanent, in `/etc/fstab`:

```
server:/srv/nfs/share  /mnt/nfs  nfs  defaults,_netdev,nofail,x-systemd.automount  0 0
```

**`_netdev` and `nofail` are not optional.** Without `_netdev`, systemd tries to mount before the network is up; without `nofail`, an unreachable server blocks the boot. Adding `x-systemd.automount` is better still — nothing is mounted until something accesses the path.

```bash
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/nfs
```

## Client mount options that matter

| Option | Effect |
| --- | --- |
| `vers=4.2` | pin the protocol version |
| **`hard`** | retry forever — **the default, and correct for data you care about** |
| `soft` | give up after `retrans` attempts — **can silently corrupt data** |
| `timeo=600` | timeout in deciseconds (60 s) |
| `retrans=2` | retries before an error |
| `intr` | allow signals to interrupt (ignored on modern kernels) |
| `rsize=`, `wsize=` | read/write block size; leave at the negotiated default |
| `noatime` | reduces chatter |
| `ro` | read-only |
| `sec=krb5p` | Kerberos with privacy |

**`soft` is almost always the wrong answer.** It returns an I/O error to the application when the server is slow, and applications handle that badly — often by writing partial data. Use `hard` plus `x-systemd.automount` so a dead server does not hang the boot.

## Identity mapping

NFSv4 maps users by **name**, not UID, through `idmapd`. If users do not exist identically on both ends, files appear owned by `nobody`.

```bash
sudo vim /etc/idmapd.conf
#   [General]
#   Domain = example.com      <- must MATCH on client and server

sudo systemctl restart nfs-idmapd nfs-server
sudo nfsidmap -c                        # clear the key cache
```

The real fix is central identity — LDAP or Active Directory, so UIDs match everywhere. See the Users & groups chapter.

## Kerberos security

Without Kerberos, NFS trusts the client's claim about who the user is. Anyone with root on any machine on the network can impersonate anyone.

```
/srv/nfs/secure  *(rw,sync,sec=krb5p)
```

```bash
sudo mount -t nfs4 -o sec=krb5p server:/srv/nfs/secure /mnt/secure
```

| Mode | Provides |
| --- | --- |
| `sys` | the default — trusts the client entirely |
| `krb5` | authentication |
| `krb5i` | authentication + integrity |
| `krb5p` | authentication + integrity + **encryption** |

## Troubleshooting

```bash
# On the server
sudo exportfs -v
sudo systemctl status nfs-server
sudo ss -tulpn | grep 2049
sudo journalctl -u nfs-server -n 50
cat /var/lib/nfs/etab

# On the client
showmount -e server
rpcinfo -p server                      # NFSv3 only
sudo mount -vvv -t nfs server:/share /mnt/nfs    # verbose: shows the negotiation
nfsstat -c
nfsstat -m

# Network path
ping server
nc -zv server 2049
traceroute server
```

| Symptom | Cause |
| --- | --- |
| `access denied by server` | the client is not in the export list, or `exportfs -r` was not run |
| `mount.nfs: No such file or directory` | the export path is wrong, or `showmount` lies on v4 |
| Files owned by `nobody` | idmap domain mismatch, or UIDs differ |
| `Permission denied` as root | `root_squash` — working as designed |
| Hangs forever | server down with a `hard` mount; `umount -f` or `umount -l` |
| `Connection timed out` | firewall blocking 2049 |
| `Stale file handle` | the export was recreated; remount the client |

For a hung mount:

```bash
sudo umount -f /mnt/nfs       # force
sudo umount -l /mnt/nfs       # lazy - detach now, clean up when free
sudo fuser -km /mnt/nfs       # kill processes using it, as a last resort
```

## A complete worked task

"Export `/srv/data` read-write to `192.168.1.0/24`. Mount it on the client at `/mnt/data`, permanently."

```bash
# --- Server ---
sudo dnf install -y nfs-utils
sudo mkdir -p /srv/data && sudo chown nobody:nobody /srv/data && sudo chmod 755 /srv/data
echo '/srv/data 192.168.1.0/24(rw,sync,no_subtree_check)' | \
  sudo tee /etc/exports.d/data.exports
sudo exportfs -rav
sudo systemctl enable --now nfs-server
sudo firewall-cmd --add-service=nfs --permanent && sudo firewall-cmd --reload
sudo restorecon -Rv /srv/data
sudo exportfs -v

# --- Client ---
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/data
sudo mount -t nfs 192.168.1.10:/srv/data /mnt/data      # test first
df -hT /mnt/data
sudo umount /mnt/data

echo '192.168.1.10:/srv/data  /mnt/data  nfs  defaults,_netdev,nofail  0 0' | \
  sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/data

# Prove it works end to end
sudo touch /mnt/data/testfile && ls -l /mnt/data/
```

## Exam traps

1. **No `exportfs -rav`** after editing `/etc/exports`.
2. **Missing `_netdev`**, so the mount races the network at boot.
3. **Missing `nofail`**, so an unreachable server blocks the boot.
4. **Firewall not opened** for 2049 on the server.
5. **SELinux** blocking the export on RHEL.
6. **`no_root_squash`** used to fix a permission problem.
7. **Mismatched UIDs**, so everything is owned by `nobody`.
8. **`soft` mounts** on data that matters.
9. **Testing by hand but never adding the `fstab` line.**
