# SELinux booleans and ports

## Booleans

A boolean is a **switch built into the policy** that turns a whole block of rules on or off. Red Hat ships hundreds of them, so that common variations do not require writing custom policy.

```bash
getsebool -a                              # every boolean and its state
getsebool -a | grep httpd
getsebool httpd_can_network_connect
#   httpd_can_network_connect --> off

sudo semanage boolean -l                  # with descriptions AND the default
sudo semanage boolean -l | grep httpd_can_network
#   httpd_can_network_connect  (off, off)  Allow httpd to can network connect
#                               ^^^  ^^^   current, default
sudo semanage boolean -l -C               # only the ones YOU have changed
```

```bash
sudo setsebool httpd_can_network_connect on       # until reboot
sudo setsebool -P httpd_can_network_connect on    # PERMANENT
sudo setsebool -P httpd_can_network_connect=1 httpd_enable_homedirs=1
```

**`-P` or it is gone at the next reboot.** This is the single most-forgotten flag in the whole of SELinux, and the failure is delayed — everything works until the machine restarts.

`setsebool -P` takes a few seconds because it rebuilds the policy. That pause is normal.

## The booleans that come up

| Boolean | Allows |
| --- | --- |
| **`httpd_can_network_connect`** | **Apache/nginx to open outbound connections — needed by every reverse proxy** |
| `httpd_can_network_connect_db` | the web server to reach a database over the network |
| `httpd_enable_homedirs` | serving content from `/home/*/public_html` |
| `httpd_use_nfs` / `httpd_use_cifs` | serving content from a network filesystem |
| `httpd_execmem` | some PHP and Java workloads |
| `httpd_unified` | relax the split between content types |
| `ftpd_full_access` | FTP write access outside the usual places |
| `ftpd_anon_write` | anonymous FTP uploads |
| `samba_enable_home_dirs` | Samba sharing home directories |
| `samba_export_all_rw` | Samba writing anywhere |
| `nfs_export_all_rw` | NFS exporting read-write |
| `use_nfs_home_dirs` | home directories mounted over NFS |
| `ssh_sysadm_login` | SSH login to a confined admin role |
| `selinuxuser_execmod` | some legacy binaries |
| `domain_can_mmap_files` | certain container and JIT workloads |
| `virt_use_nfs` | libvirt storing images on NFS |
| `container_manage_cgroup` | Podman managing cgroups |

**`httpd_can_network_connect` is the one to memorise.** Any reverse proxy, any web app that calls an API, any PHP talking to a remote service fails with a `503` and `Permission denied` in the error log until it is on — with nothing mentioning SELinux anywhere in the message.

```bash
# Find the right boolean when you do not know its name
sudo semanage boolean -l | grep -i nfs
sudo semanage boolean -l | grep -i 'network connect'
sudo sesearch -A -s httpd_t -c tcp_socket | head
```

## A worked example

"nginx proxies to an application on another host. It returns 503."

```bash
# 1. The error log says 'Permission denied' but not why
sudo tail -3 /var/log/nginx/error.log
#   connect() to 10.0.0.5:3000 failed (13: Permission denied) while connecting

# 2. Ask the audit log
sudo ausearch -m avc -ts recent -i | tail -5
#   type=AVC msg=audit(...): avc:  denied  { name_connect } for  pid=1234
#   comm="nginx" dest=3000 scontext=system_u:system_r:httpd_t:s0
#   tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket

# 3. Find the boolean
sudo semanage boolean -l | grep httpd_can_network
#   httpd_can_network_connect  (off, off)  Allow httpd to can network connect

# 4. Turn it on, permanently
sudo setsebool -P httpd_can_network_connect on

# 5. Verify
getsebool httpd_can_network_connect
#   httpd_can_network_connect --> on
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost/
#   200

# 6. Confirm it is recorded as a local change
sudo semanage boolean -l -C
#   httpd_can_network_connect  (on , off)  Allow httpd to can network connect
```

Step 6 matters: `(on , off)` means current is on, default is off — a deliberate local change that will survive a reboot.

## Port labels

**"Manage SELinux port labels" is a named RHCSA objective.** A confined service may only bind to ports labelled for it.

```bash
sudo semanage port -l                            # every port label
sudo semanage port -l | grep ^http_port_t
#   http_port_t  tcp  80, 81, 443, 488, 8008, 8009, 8443, 9000
sudo semanage port -l | grep 8080
sudo semanage port -l -C                         # only your local additions

# What label does a port have?
sudo seinfo --portcon=8080
```

```bash
# Add a port to an existing label
sudo semanage port -a -t http_port_t -p tcp 8080

# Modify (when the port is already labelled something else)
sudo semanage port -m -t http_port_t -p tcp 8080

# Delete a local addition
sudo semanage port -d -t http_port_t -p tcp 8080

# A range
sudo semanage port -a -t http_port_t -p tcp 9000-9010
```

**`-a` fails if the port already has a label; use `-m` to change it.**

```bash
sudo semanage port -a -t http_port_t -p tcp 8080
#   ValueError: Port tcp/8080 already defined
sudo semanage port -m -t http_port_t -p tcp 8080     # this works
```

| Label | Default ports |
| --- | --- |
| `http_port_t` | 80, 81, 443, 488, 8008, 8009, 8443, 9000 |
| `ssh_port_t` | 22 |
| `mysqld_port_t` | 1186, 3306, 63132-63164 |
| `postgresql_port_t` | 5432 |
| `dns_port_t` | 53 |
| `smtp_port_t` | 25, 465, 587 |
| `transproxy_port_t` | 8081 |
| `unreserved_port_t` | everything above 1024 with no specific label |

## A worked example: SSH on a custom port

This is the canonical RHCSA port task, and it has three parts that must all be done.

```bash
# 1. Tell sshd
sudo tee /etc/ssh/sshd_config.d/10-port.conf >/dev/null <<'EOF'
Port 2222
EOF

# 2. Try to restart - and watch it fail
sudo systemctl restart sshd
#   Job for sshd.service failed.
sudo journalctl -u sshd -n 5 --no-pager
#   error: Bind to port 2222 on 0.0.0.0 failed: Permission denied.

sudo ausearch -m avc -ts recent -i | tail -3
#   avc: denied { name_bind } for pid=... comm="sshd" src=2222
#   scontext=system_u:system_r:sshd_t:s0 tcontext=...:unreserved_port_t:s0

# 3. SELinux - the step that is always forgotten
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo semanage port -l | grep ssh_port_t
#   ssh_port_t  tcp  2222, 22

# 4. Firewall - the OTHER step that is always forgotten
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload

# 5. Now it starts
sudo sshd -t && sudo systemctl restart sshd
sudo ss -tulpn | grep sshd
#   tcp LISTEN 0.0.0.0:2222 ... users:(("sshd",pid=2051,fd=3))

# 6. Test from ANOTHER machine before closing your session
ssh -p 2222 user@server
```

**`Permission denied` when binding a port is SELinux, not the firewall.** The firewall controls whether packets arrive; SELinux controls whether the process may bind at all. The messages are easy to confuse, and the fix is different.

## Other `semanage` objects

```bash
sudo semanage -h                        # everything semanage can manage
sudo semanage login -l                  # Linux user to SELinux user mapping
sudo semanage user -l                   # SELinux users and their roles
sudo semanage interface -l              # network interface labels
sudo semanage node -l                   # network node labels
sudo semanage module -l | head          # loaded policy modules

# Confine a Linux user to a restricted SELinux user
sudo semanage login -a -s user_u alice
sudo semanage login -m -s staff_u bob
sudo restorecon -R /home/alice
```

| SELinux user | Can they `su`/`sudo`? | Run executables in `$HOME`? | X11? |
| --- | --- | --- | --- |
| `unconfined_u` | yes | yes | yes |
| `staff_u` | **sudo only** | yes | yes |
| `user_u` | **no** | yes | yes |
| `guest_u` | **no** | **no** | no |
| `xguest_u` | no | no | yes, web only |

**Mapping a user to `guest_u` is a genuinely strong restriction** — they cannot run anything from their home directory and cannot escalate, regardless of DAC.

## Backing up and restoring local changes

```bash
# Everything you have changed locally, as commands you can replay
sudo semanage export -f /tmp/selinux-local.txt
cat /tmp/selinux-local.txt
#   boolean -m -1 httpd_can_network_connect
#   port -a -t http_port_t -p tcp 8080
#   fcontext -a -f a -t httpd_sys_content_t '/web(/.*)?'

# Replay them on another machine
sudo semanage import -f /tmp/selinux-local.txt
```

**`semanage export` is how you document and reproduce a machine's SELinux customisations.** It outputs only your local changes, not the whole policy, so it is short and reviewable.

## With Ansible

```yaml
- name: Set a boolean
  ansible.posix.seboolean:
    name: httpd_can_network_connect
    state: true
    persistent: true            # equivalent to -P

- name: Label a port
  community.general.seport:
    ports: '8080'
    proto: tcp
    setype: http_port_t
    state: present

- name: Add a file context rule
  community.general.sefcontext:
    target: '/web(/.*)?'
    setype: httpd_sys_content_t
    state: present
  notify: Restore contexts

- name: Enforce SELinux
  ansible.posix.selinux:
    policy: targeted
    state: enforcing
```

```yaml
  handlers:
    - name: Restore contexts
      ansible.builtin.command: restorecon -Rv /web
      register: rc
      changed_when: rc.stdout | length > 0
```

**`sefcontext` adds the rule but does not relabel.** The handler running `restorecon` is required, exactly as on the command line.

## Troubleshooting

```bash
getsebool -a | grep <service>
sudo semanage boolean -l -C               # what have I changed?
sudo semanage port -l | grep <port>
sudo semanage port -l -C
sudo ausearch -m avc -ts recent -i
sudo sealert -a /var/log/audit/audit.log | head -40
```

| Symptom | Cause |
| --- | --- |
| Boolean reverts after reboot | `setsebool` without `-P` |
| `ValueError: Port already defined` | use `-m`, not `-a` |
| Service will not bind to a port | missing port label |
| Reverse proxy returns 503 | `httpd_can_network_connect` off |
| Home directories not served | `httpd_enable_homedirs` off |
| `setsebool` is slow | normal — it rebuilds the policy |

## Exam traps

1. **`setsebool` without `-P`.**
2. **`semanage port -a` on an already-labelled port**, when `-m` is needed.
3. **Opening the firewall but not labelling the port**, or the reverse.
4. **Not knowing `httpd_can_network_connect`** when a proxy task appears.
5. **Using `sefcontext` in Ansible without a `restorecon` handler.**
6. **Not checking `semanage boolean -l -C`** to confirm the change is recorded.
