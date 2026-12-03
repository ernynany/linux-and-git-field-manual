# OpenSSH

RHCSA requires "configure key-based authentication for SSH" and "configure additional options described in documentation". LFCS covers it under both Networking and Essential Commands. Beyond exams, SSH is how you reach every machine you will ever administer.

## Concepts

| Term | Meaning |
| --- | --- |
| **Key pair** | a private key you keep and a public key you distribute |
| **Public key auth** | the server challenges you to prove you hold the private key |
| **`authorized_keys`** | the list of public keys allowed to log in as a given user |
| **Host key** | the *server's* identity, so clients can detect impersonation |
| **`known_hosts`** | host keys your client has accepted before |
| **Passphrase** | encrypts the private key **on disk**; not sent anywhere |
| **ssh-agent** | holds decrypted keys in memory so you type the passphrase once |
| **Agent forwarding** | lets a remote host use your local agent — convenient, risky |

**A passphrase protects the key file, not the connection.** If someone steals an unencrypted private key, they are you. Always set a passphrase on a key that lives on a laptop.

## Generating keys

```bash
ssh-keygen -t ed25519 -C "alice@laptop"           # the modern default
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_work -C "work"
ssh-keygen -t rsa -b 4096 -C "alice@laptop"       # if ed25519 is unsupported

# Key management
ssh-keygen -l -f ~/.ssh/id_ed25519.pub            # fingerprint
ssh-keygen -y -f ~/.ssh/id_ed25519                # recover the public key
ssh-keygen -p -f ~/.ssh/id_ed25519                # change the passphrase
ssh-keygen -R old-server                          # remove a host from known_hosts
```

| Type | Verdict |
| --- | --- |
| **ed25519** | **the default choice** — small, fast, strong |
| rsa 4096 | fine; use where ed25519 is not supported |
| ecdsa | works, but less trusted than ed25519 |
| dsa | **removed from OpenSSH; never use** |

## Deploying a public key

```bash
# The easy way
ssh-copy-id alice@server
ssh-copy-id -i ~/.ssh/id_ed25519_work.pub alice@server

# By hand, when ssh-copy-id is unavailable
cat ~/.ssh/id_ed25519.pub | ssh alice@server \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'

# Verify
ssh -o PasswordAuthentication=no alice@server 'echo key auth works'
```

**Permissions are the number one reason key authentication silently fails.**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_ed25519 ~/.ssh/config
chmod 644 ~/.ssh/id_ed25519.pub ~/.ssh/known_hosts
chmod 755 ~                        # the HOME directory must not be group-writable
ls -ld ~ ~/.ssh ~/.ssh/authorized_keys
```

sshd refuses to use `authorized_keys` if the home directory, `~/.ssh`, or the file itself is writable by group or other, and says nothing useful to the client. On RHEL, add the SELinux context:

```bash
restorecon -Rv ~/.ssh
```

## Server configuration

`/etc/ssh/sshd_config`, plus drop-ins in `/etc/ssh/sshd_config.d/`.

```bash
# Hardening a public-facing server
PermitRootLogin no                    # or prohibit-password
PasswordAuthentication no             # only after keys are proven to work
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers alice bob
# AllowGroups sshusers
# DenyUsers guest
Port 22
ListenAddress 0.0.0.0
Protocol 2
LogLevel VERBOSE
```

```bash
# ALWAYS validate before restarting
sudo sshd -t                          # syntax check
sudo sshd -T | grep -iE 'permitroot|password|pubkey|port'   # the EFFECTIVE config
sudo systemctl reload sshd            # reload keeps existing sessions
sudo systemctl restart sshd
```

**`sshd -T` prints the configuration as the daemon actually computes it**, including drop-in files and defaults. It is the only reliable way to know what is in force — reading `sshd_config` alone misses drop-ins, and on RHEL 9+ the crypto policy overrides some settings.

Modern distributions ship drop-ins that override the main file:

```bash
ls /etc/ssh/sshd_config.d/
#   50-redhat.conf    (RHEL)
#   50-cloud-init.conf (Ubuntu cloud images - often sets PasswordAuthentication!)
head -5 /etc/ssh/sshd_config
#   Include /etc/ssh/sshd_config.d/*.conf     <- read FIRST, and first match wins
```

**In `sshd_config`, the first occurrence of a keyword wins**, not the last. Since `Include` is at the top, a drop-in beats your edit to the main file. Put your changes in a drop-in that sorts earlier, e.g. `/etc/ssh/sshd_config.d/10-hardening.conf`.

## Changing the port

```bash
sudo tee /etc/ssh/sshd_config.d/10-port.conf >/dev/null <<'EOF'
Port 2222
EOF

# RHEL: SELinux AND firewalld both need telling
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload

# Ubuntu
sudo ufw allow 2222/tcp

sudo sshd -t && sudo systemctl restart sshd
ss -tulpn | grep sshd
```

**On RHEL, `semanage port` is mandatory.** Without it SELinux blocks sshd from binding to the new port and the service fails to start, which looks like a config error.

## Client configuration

`~/.ssh/config` is the most under-used productivity tool in Linux.

```
Host web01
    HostName 192.168.1.10
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

Host bastion
    HostName bastion.example.com
    User admin

Host internal-*
    ProxyJump bastion
    User deploy

Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
    HashKnownHosts yes
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

```bash
chmod 600 ~/.ssh/config
ssh web01                       # now just works
ssh internal-db                 # transparently via the bastion
ssh -v web01                    # see which config and key it chose
```

`ControlMaster` reuses one TCP connection for subsequent sessions to the same host — the second `ssh` or `scp` connects instantly. `IdentitiesOnly yes` stops the client offering every key in the agent, which matters when a server has `MaxAuthTries 3` and you have five keys.

## ssh-agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l                      # loaded keys
ssh-add -D                      # forget all
ssh-add -t 3600 ~/.ssh/id_ed25519     # expire after an hour

# Agent forwarding - use with care
ssh -A bastion                  # the remote host can use YOUR keys
```

**Agent forwarding lets root on the remote machine use your keys** for as long as you are connected. Prefer `ProxyJump` (`ssh -J bastion target`), which keeps the keys on your own machine.

## Tunnels and port forwarding

```bash
# Local forward: my port 8080 -> remote's view of internal:80
ssh -L 8080:internal-web:80 user@bastion
#   then browse http://localhost:8080

# Bind to all interfaces instead of just loopback
ssh -L 0.0.0.0:8080:internal-web:80 user@bastion

# Remote forward: expose MY port 3000 on the server's port 9000
ssh -R 9000:localhost:3000 user@server

# Dynamic: a SOCKS5 proxy through the server
ssh -D 1080 user@bastion
#   then configure the browser to use SOCKS5 localhost:1080

# No shell, just the tunnel, in the background
ssh -fN -L 8080:internal-web:80 user@bastion

# Jump through a bastion in one step - PREFERRED
ssh -J user@bastion user@internal-host
scp -J user@bastion file user@internal-host:/tmp/
```

| Flag | Direction |
| --- | --- |
| `-L` | **local** port → remote destination (pull something to me) |
| `-R` | **remote** port → local destination (push something to them) |
| `-D` | SOCKS proxy (everything through them) |
| `-J` | jump host, no forwarding needed |
| `-f` | background |
| `-N` | no remote command |

## Copying files

```bash
scp file.txt user@server:/tmp/
scp user@server:/tmp/file.txt .
scp -r directory/ user@server:/tmp/
scp -P 2222 file.txt user@server:/tmp/      # NOTE: capital -P for scp

# rsync is better for anything repeated
rsync -avz file.txt user@server:/tmp/
rsync -avz --progress --delete src/ user@server:/dest/
rsync -avz -e 'ssh -p 2222' src/ user@server:/dest/

# sftp for interactive browsing
sftp user@server
#   sftp> put file.txt
#   sftp> get remote.txt
```

**`-P` for `scp`, `-p` for `ssh`.** The inconsistency catches everyone.

## Host keys and `known_hosts`

```bash
ssh-keyscan server >> ~/.ssh/known_hosts
ssh-keygen -R server                        # after a rebuild
ssh-keygen -F server                        # find an entry
ssh-keygen -l -f /etc/ssh/ssh_host_ed25519_key.pub   # the server's fingerprint
```

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

**Take that warning seriously once, then act.** It means either the server was rebuilt (common) or something is intercepting the connection (rare but serious). Verify out of band, then `ssh-keygen -R host`.

## A complete worked task

"Configure key-based authentication for `alice` on `server`, disable password login and root login, and verify."

```bash
# --- On the client ---
ssh-keygen -t ed25519 -C "alice@laptop"
ssh-copy-id alice@server

# PROVE keys work before disabling passwords
ssh -o PasswordAuthentication=no alice@server 'echo KEY AUTH OK'

# --- On the server ---
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
EOF

sudo sshd -t                                   # syntax
sudo sshd -T | grep -iE 'permitrootlogin|passwordauthentication|pubkeyauth'
#   permitrootlogin no
#   passwordauthentication no
#   pubkeyauthentication yes

# Keep the current session open; reload rather than restart
sudo systemctl reload sshd

# --- Verify from the client, in a NEW session ---
ssh alice@server 'hostname'                    # should work
ssh root@server                                # should be refused
ssh -o PubkeyAuthentication=no alice@server    # should be refused
```

**Never disable password authentication until key authentication is proven working in a separate session.** Keep the original session open as your escape hatch.

## Troubleshooting

```bash
# Client side - escalating verbosity
ssh -v user@server
ssh -vvv user@server 2>&1 | grep -iE 'identity|offer|auth|key'

# Server side
sudo journalctl -u sshd -f
sudo tail -f /var/log/secure          # RHEL
sudo tail -f /var/log/auth.log        # Debian/Ubuntu
sudo sshd -T
sudo sshd -d -p 2223                  # debug daemon on a test port
```

| Symptom | Cause |
| --- | --- |
| `Permission denied (publickey)` | key not in `authorized_keys`, or **permissions** |
| Falls back to a password prompt | the key was not offered — check `ssh -v` |
| `Connection refused` | sshd not running, or wrong port |
| `Connection timed out` | firewall, or the host is unreachable |
| Works for one user, not another | per-user `~/.ssh` permissions |
| Works, then stops after a reboot | SELinux context on `~/.ssh` lost |
| `Too many authentication failures` | the agent offered too many keys; use `IdentitiesOnly yes` |
| Hangs at `pledge: network` | DNS reverse lookup on the server; set `UseDNS no` |

**The permission checklist, in order:** `ls -ld ~`, `ls -ld ~/.ssh`, `ls -l ~/.ssh/authorized_keys`, then `ls -Z` on RHEL. Nine times in ten the answer is there.

## Exam traps

1. **Wrong permissions** on `~`, `~/.ssh` or `authorized_keys`.
2. **Disabling password auth before testing keys**, locking yourself out.
3. **Editing `sshd_config` when a drop-in overrides it.**
4. **Forgetting `semanage port`** on RHEL after changing the port.
5. **Forgetting the firewall** for a non-standard port.
6. **Using `restart` instead of `reload`** and dropping your own session.
7. **Missing `restorecon -Rv ~/.ssh`** on RHEL after creating the directory manually.
8. **Confusing `-p` and `-P`** between `ssh` and `scp`.
9. **Not running `sshd -t`** before restarting, so a typo takes the service down.
