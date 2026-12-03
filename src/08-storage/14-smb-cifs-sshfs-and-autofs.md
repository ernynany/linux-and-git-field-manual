# SMB/CIFS, SSHFS and autofs

NFS is the Unix-to-Unix network filesystem. SMB is how you reach a Windows or NAS share, SSHFS is the zero-setup option, and autofs mounts on demand instead of at boot.

## SMB/CIFS concepts

**SMB** (Server Message Block) is the Windows file-sharing protocol. **CIFS** is an old name for an old dialect of it; the Linux kernel module is still called `cifs`, which is why you mount with `-t cifs` even when speaking SMB 3.

Unlike NFS, SMB authenticates **per user with a username and password**, and it carries its own permission model (ACLs) on top of the server's. A mounted SMB share shows local UID/GID ownership you choose at mount time, because the remote identities usually have no local equivalent.

| Dialect | Use |
| --- | --- |
| SMB1 / NT1 | **disabled everywhere, insecure** |
| SMB2.1 | old Windows 7 era |
| **SMB3.0+** | encryption, the default today |

## Mounting an SMB share (client)

```bash
# RHEL
sudo dnf install -y cifs-utils
# Debian/Ubuntu
sudo apt install -y cifs-utils

# Browse what a server offers
smbclient -L //server -U alice
smbclient //server/share -U alice        # an interactive ftp-like shell

# Mount by hand
sudo mkdir -p /mnt/smb
sudo mount -t cifs //server/share /mnt/smb \
  -o username=alice,password=secret,vers=3.0,uid=1000,gid=1000
```

**Never put a password in `/etc/fstab`** — it is world-readable. Use a credentials file:

```bash
sudo tee /root/.smbcreds >/dev/null <<'EOF'
username=alice
password=secret
domain=EXAMPLE
EOF
sudo chmod 600 /root/.smbcreds
```

```
//server/share  /mnt/smb  cifs  credentials=/root/.smbcreds,uid=1000,gid=1000,vers=3.0,_netdev,nofail  0 0
```

```bash
sudo mount -a
findmnt /mnt/smb
```

| Mount option | Effect |
| --- | --- |
| `credentials=FILE` | read user/password/domain from a 0600 file |
| `guest` | no credentials at all |
| `uid=`, `gid=` | **local** owner of every file in the mount |
| `file_mode=0644`, `dir_mode=0755` | the permissions files appear to have |
| `vers=3.1.1` | pin the dialect |
| `seal` | force SMB3 encryption |
| `ro` | read-only |
| `iocharset=utf8` | correct non-ASCII filenames |
| `noserverino` | use local inode numbers (fixes some rsync oddities) |
| `multiuser,sec=krb5` | each local user authenticates as themselves |

`uid=`/`gid=` do not change anything on the server — they only decide which local user appears to own the files, so that your editor can write to them.

## Serving SMB from Linux with Samba

```bash
# RHEL
sudo dnf install -y samba samba-client
# Debian/Ubuntu
sudo apt install -y samba smbclient

sudo mkdir -p /srv/samba/share
sudo chgrp sambashare /srv/samba/share 2>/dev/null || true
sudo chmod 2775 /srv/samba/share

sudo tee -a /etc/samba/smb.conf >/dev/null <<'EOF'
[share]
   path = /srv/samba/share
   browseable = yes
   writable = yes
   valid users = @sambashare
   create mask = 0664
   directory mask = 2775
EOF

testparm                                   # validate the config

# Samba keeps its OWN password database
sudo smbpasswd -a alice                    # add a Samba password for an existing Unix user
sudo pdbedit -L -v                         # list Samba accounts

# RHEL: service names differ
sudo systemctl enable --now smb nmb         # RHEL
sudo systemctl enable --now smbd nmbd       # Debian/Ubuntu

# Firewall
sudo firewall-cmd --add-service=samba --permanent && sudo firewall-cmd --reload   # RHEL
sudo ufw allow samba                                                             # Debian/Ubuntu

# SELinux, on RHEL
sudo semanage fcontext -a -t samba_share_t '/srv/samba(/.*)?'
sudo restorecon -Rv /srv/samba
sudo setsebool -P samba_enable_home_dirs on     # only if sharing home dirs
```

| Distro difference | RHEL | Debian/Ubuntu |
| --- | --- | --- |
| Package | `samba` | `samba` |
| Services | `smb`, `nmb` | `smbd`, `nmbd` |
| Firewall | `firewall-cmd --add-service=samba` | `ufw allow samba` |
| SELinux | required: `samba_share_t` | n/a (AppArmor profile instead) |

**A Samba password is separate from the Unix password.** A user who can log in via SSH still cannot reach the share until `smbpasswd -a` has run. This is the single most common Samba surprise.

## SSHFS

SSHFS mounts a remote directory over an existing SSH connection. No server-side setup at all — if you can SSH in, you can mount. It is a FUSE filesystem, so it runs in userspace and is noticeably slower than NFS for many small files.

```bash
# RHEL (needs EPEL)
sudo dnf install -y epel-release && sudo dnf install -y fuse-sshfs
# Debian/Ubuntu
sudo apt install -y sshfs

mkdir -p ~/remote
sshfs alice@server:/home/alice ~/remote
sshfs alice@server:/data ~/remote -o reconnect,ServerAliveInterval=15,follow_symlinks

fusermount -u ~/remote            # unmount (no root needed)
```

In `/etc/fstab`, with key-based authentication:

```
alice@server:/data  /mnt/data  fuse.sshfs  _netdev,nofail,users,idmap=user,IdentityFile=/home/alice/.ssh/id_ed25519,reconnect  0 0
```

**Use SSHFS for interactive convenience** — editing files on a remote box, a one-off copy. Do not use it for a database, a build directory, or anything latency-sensitive.

## autofs — mounting on demand

Mounting network shares at boot is fragile: a server that is down delays or breaks the boot, and mounts sit there consuming connections nobody uses. **autofs** mounts a path the moment something touches it and unmounts it after an idle timeout.

```bash
# RHEL
sudo dnf install -y autofs
# Debian/Ubuntu
sudo apt install -y autofs

sudo systemctl enable --now autofs
```

The configuration is two levels. The **master map** says which directory autofs manages and which map file describes it:

```
# /etc/auto.master.d/nfs.autofs
/net/data   /etc/auto.data   --timeout=60
```

The **map file** describes each key under that directory:

```
# /etc/auto.data
projects  -rw,sync,vers=4.2   server:/srv/projects
backup    -ro,sync            server:/srv/backup
share     -fstype=cifs,credentials=/root/.smbcreds,uid=1000  ://winsrv/share
```

```bash
sudo systemctl reload autofs      # or restart
ls /net/data/projects            # <- this ls triggers the mount
findmnt /net/data/projects
```

**Do not create the subdirectories yourself.** `/net/data` must exist (autofs creates it if the parent does), but `/net/data/projects` is created and removed by autofs. A real directory sitting there will block the mount.

**Wildcard maps** — the classic home-directory case:

```
# /etc/auto.master.d/home.autofs
/home/guests  /etc/auto.guests
```

```
# /etc/auto.guests
*   -rw,vers=4.2   server:/export/home/&
```

`*` matches any key, and `&` is replaced by whatever matched. So `cd /home/guests/alice` mounts `server:/export/home/alice`. This is an RHCSA-style task.

**Direct maps** mount at a fixed absolute path instead of under a managed directory:

```
# /etc/auto.master.d/direct.autofs
/-   /etc/auto.direct
```

```
# /etc/auto.direct
/mnt/shared  -rw,vers=4.2  server:/srv/shared
```

The `/-` key is what makes it a direct map.

```bash
# Debugging
sudo systemctl status autofs
sudo automount -f -v                 # run in the foreground, verbose
sudo journalctl -u autofs -f
automount -m                         # dump the active maps
```

| Symptom | Cause |
| --- | --- |
| `ls` shows nothing | expected — autofs directories look empty until touched |
| Mount never happens | a real directory exists at the mount point |
| Works by hand, not via autofs | wrong option syntax in the map; no `-t` prefix, options start with `-` |
| Map edits ignored | `systemctl reload autofs` not run |

## A complete worked task

"Using autofs, make `server:/export/home/<user>` appear at `/home/guests/<user>` on demand."

```bash
sudo dnf install -y autofs nfs-utils

echo '/home/guests  /etc/auto.guests  --timeout=120' | \
  sudo tee /etc/auto.master.d/guests.autofs

echo '*  -rw,vers=4.2  server:/export/home/&' | \
  sudo tee /etc/auto.guests

sudo systemctl enable --now autofs
sudo systemctl reload autofs

# Prove it
ls /home/guests/           # empty - correct
ls /home/guests/alice      # triggers the mount
findmnt /home/guests/alice
#   TARGET             SOURCE                       FSTYPE OPTIONS
#   /home/guests/alice server:/export/home/alice    nfs4   rw,...
```

## Choosing between them

| Need | Use |
| --- | --- |
| Unix to Unix, performance, central home dirs | **NFSv4** |
| Windows server, NAS appliance, mixed shop | **SMB3** |
| Quick interactive access, no server admin rights | **SSHFS** |
| Many shares, flaky servers, per-user homes | **autofs** over NFS or SMB |

## Exam traps

1. **A password in `/etc/fstab`** instead of a 0600 credentials file.
2. **Forgetting `smbpasswd -a`** — the Unix password is not the Samba password.
3. **Wrong Samba service name** — `smb`/`nmb` on RHEL, `smbd`/`nmbd` on Debian.
4. **SELinux** — Samba needs `samba_share_t` on the shared path.
5. **Creating the autofs subdirectory by hand**, which blocks the mount.
6. **Forgetting `systemctl reload autofs`** after editing a map.
7. **Missing `&`** in a wildcard map, so every user gets the same directory.
8. **Missing `/-`** on a direct map.
9. **Testing `ls` on the autofs parent** and concluding it is broken because it looks empty.
