# Installing Ansible and building an inventory

"Install and configure an Ansible control node" and "configure Ansible managed nodes" are the first two RHCE objectives.

## Installing the control node

```bash
# RHEL 9/10 - ansible-core is in AppStream
sudo dnf install -y ansible-core

# RHEL with the full collection bundle (needs EPEL)
sudo dnf install -y epel-release && sudo dnf install -y ansible

# Debian/Ubuntu
sudo apt update && sudo apt install -y ansible

# Any distribution, latest version, in a virtualenv
python3 -m venv ~/.venv/ansible
source ~/.venv/ansible/bin/activate
pip install ansible-core

ansible --version
#   ansible [core 2.16.3]
#     config file = /home/alice/ansible/ansible.cfg
#     configured module search path = [...]
#     python version = 3.11.x
```

**`ansible --version` tells you which config file is in use.** When a setting seems to be ignored, this line is the first thing to check.

The control node needs **Python 3** and cannot be Windows. Managed nodes need **sshd**, **Python 3** and nothing else.

## Preparing managed nodes

```bash
# On the control node: a key, and distribute it
ssh-keygen -t ed25519 -C "ansible-control"
for h in web01 web02 db01; do ssh-copy-id ansible@"$h"; done

# On each managed node: a user who can escalate without a password
sudo useradd -m ansible
sudo passwd ansible
echo 'ansible ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/ansible
sudo chmod 440 /etc/sudoers.d/ansible
sudo visudo -c                              # validate - ALWAYS
```

**`visudo -c` after writing a sudoers file.** A syntax error in `/etc/sudoers.d/` can lock every user out of `sudo` on that machine.

```bash
# Verify the whole chain before writing a single playbook
ansible all -m ping
ansible all -m ping --become
ansible all -a "id" --become
```

## `ansible.cfg`

Ansible reads **the first config file it finds**, in this order, and ignores the rest:

| Order | Location | Use |
| --- | --- | --- |
| 1 | `$ANSIBLE_CONFIG` | an explicit override |
| 2 | **`./ansible.cfg`** | **the project directory — use this** |
| 3 | `~/.ansible.cfg` | per user |
| 4 | `/etc/ansible/ansible.cfg` | system-wide default |

**It is first match wins, not a merge.** A project `ansible.cfg` completely replaces `/etc/ansible/ansible.cfg`; settings you leave out fall back to built-in defaults, not to the system file.

```ini
# ./ansible.cfg - the project-level file RHCE expects
[defaults]
inventory          = ./inventory
remote_user        = ansible
host_key_checking  = False
roles_path         = ./roles
collections_path   = ./collections
forks              = 20
stdout_callback    = yaml
deprecation_warnings = False
interpreter_python = auto_silent
retry_files_enabled = False
vault_password_file = ./.vault_pass

[privilege_escalation]
become        = True
become_method = sudo
become_user   = root
become_ask_pass = False

[ssh_connection]
pipelining = True
ssh_args   = -o ControlMaster=auto -o ControlPersist=60s
```

| Setting | Why |
| --- | --- |
| `inventory` | so you never need `-i` |
| `remote_user` | the account on the managed nodes |
| `host_key_checking = False` | avoids the first-connection prompt in a lab; **leave it on in production** |
| `forks` | parallelism; the default of 5 is low |
| `become = True` | escalate by default |
| **`pipelining = True`** | **roughly 2–4x faster** — fewer SSH round trips per task |
| `stdout_callback = yaml` | readable multi-line output |
| `interpreter_python = auto_silent` | suppresses the Python discovery warning |

`pipelining` requires `requiretty` to be absent from sudoers, which is the default on RHEL 8+ and Debian.

```bash
ansible-config dump                       # every setting, current values
ansible-config dump --only-changed        # just what YOU set   <- useful
ansible-config list                       # all settings and their meanings
ansible-config view                       # the active file
```

**`ansible-config dump --only-changed` is the fastest way to see your effective configuration.**

## Static inventory — INI format

```ini
# ./inventory
web01.example.com
web02.example.com

[webservers]
web01.example.com
web02.example.com

[dbservers]
db01.example.com ansible_host=10.0.0.21

[webservers:vars]
http_port=80
max_clients=200

# A group of groups
[production:children]
webservers
dbservers

[all:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3

# Ranges
[workers]
worker[01:10].example.com
db-[a:f].example.com
```

## Static inventory — YAML format

```yaml
# ./inventory.yml
all:
  vars:
    ansible_user: ansible
  children:
    webservers:
      hosts:
        web01.example.com:
          http_port: 80
        web02.example.com:
          http_port: 8080
      vars:
        max_clients: 200
    dbservers:
      hosts:
        db01.example.com:
          ansible_host: 10.0.0.21
    production:
      children:
        webservers:
        dbservers:
```

Both formats are equivalent. INI is quicker to type; YAML nests more clearly. **RHCE accepts either.**

## Inspecting the inventory

```bash
ansible-inventory --list                  # everything, as JSON
ansible-inventory --list --yaml
ansible-inventory --graph                 # the tree  <- the one to use
#   @all:
#     |--@ungrouped:
#     |--@production:
#     |  |--@webservers:
#     |  |  |--web01.example.com
#     |  |  |--web02.example.com
#     |  |--@dbservers:
#     |  |  |--db01.example.com

ansible-inventory --host web01.example.com    # that host's resolved variables
ansible webservers --list-hosts
ansible all --list-hosts
ansible 'web*' --list-hosts
```

**`ansible-inventory --graph` before running anything.** It proves your groups are what you think they are, and it costs nothing.

## Host patterns

| Pattern | Matches |
| --- | --- |
| `all` or `*` | every host |
| `webservers` | one group |
| `web01` | one host |
| `webservers:dbservers` | the **union** — either group |
| `webservers:&production` | the **intersection** — in both |
| `webservers:!web01` | **exclusion** — the group, minus that host |
| `web*` | a glob |
| `~web\d+` | a regular expression |
| `webservers[0]` | the first host in the group |
| `webservers[0:2]` | a slice |

```bash
ansible 'webservers:&production' -m ping
ansible 'all:!dbservers' -m ping
ansible '~(web|app)\d+' --list-hosts
```

## Connection variables

| Variable | Meaning |
| --- | --- |
| `ansible_host` | the address to connect to, if not the inventory name |
| `ansible_port` | SSH port |
| `ansible_user` | the remote user |
| `ansible_ssh_private_key_file` | which key |
| `ansible_connection` | `ssh` (default), `local`, `podman`, `docker` |
| `ansible_python_interpreter` | path to Python on the target |
| `ansible_become` / `ansible_become_method` / `ansible_become_user` | escalation |
| `ansible_become_password` | **keep this in Vault, never in plain inventory** |

```ini
[legacy]
old01 ansible_python_interpreter=/usr/bin/python3.6 ansible_port=2222

[local]
localhost ansible_connection=local
```

## Where variables belong

**Do not put variables in the inventory file.** Use the `group_vars` and `host_vars` directories beside it — this is what RHCE expects and what scales.

```
project/
├── ansible.cfg
├── inventory
├── group_vars/
│   ├── all.yml              # every host
│   ├── webservers.yml       # the webservers group
│   └── dbservers/           # a directory also works
│       ├── main.yml
│       └── secrets.yml      # vault-encrypted
├── host_vars/
│   └── web01.example.com.yml
├── roles/
└── site.yml
```

```yaml
# group_vars/webservers.yml
http_port: 80
max_clients: 200
packages:
  - httpd
  - mod_ssl
```

**The filename must match the group or host name exactly**, including the domain if the inventory uses an FQDN. `host_vars/web01.yml` is ignored when the inventory says `web01.example.com`.

## Dynamic inventory

An executable script or a plugin that returns JSON, instead of a static file.

```yaml
# inventory_aws.yml - a plugin-based dynamic inventory
plugin: amazon.aws.aws_ec2
regions:
  - eu-west-1
keyed_groups:
  - key: tags.Role
    prefix: role
```

```bash
ansible-inventory -i inventory_aws.yml --graph
ansible-doc -t inventory -l                 # available inventory plugins
```

RHCE uses static inventories. Dynamic inventory matters in real work, not the exam.

## A complete worked setup

```bash
mkdir -p ~/ansible/{group_vars,host_vars,roles}
cd ~/ansible

cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory
remote_user = ansible
host_key_checking = False
roles_path = ./roles
forks = 20
stdout_callback = yaml
interpreter_python = auto_silent

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
EOF

cat > inventory <<'EOF'
[webservers]
web01.lab.local
web02.lab.local

[dbservers]
db01.lab.local

[production:children]
webservers
dbservers
EOF

cat > group_vars/all.yml <<'EOF'
---
timezone: Europe/London
admin_email: ops@lab.local
EOF

# --- Verify, in this order ---
ansible --version | head -2                 # is MY ansible.cfg in use?
ansible-config dump --only-changed
ansible-inventory --graph
ansible all --list-hosts
ansible all -m ping
#   web01.lab.local | SUCCESS => { "ping": "pong" }
ansible all -m command -a "id" --become | head
```

**Those six verification commands, in that order, catch every setup error.** If `ansible --version` names the wrong config file, you are in the wrong directory and nothing else will behave.

## Troubleshooting

```bash
ansible all -m ping -vvvv                   # the full SSH command and transcript
ansible --version
ansible-config dump --only-changed
ansible-inventory --graph
ssh -v ansible@web01                        # test SSH on its own
```

| Error | Cause |
| --- | --- |
| `Failed to connect ... Permission denied` | SSH key not deployed, or wrong `remote_user` |
| `Host key verification failed` | first connection; `ssh-keyscan` or `host_key_checking=False` |
| `Missing sudo password` | no `NOPASSWD` in sudoers, or `become_ask_pass` needed |
| `Could not match supplied host pattern` | the group does not exist — check `--graph` |
| `/usr/bin/python: not found` | set `ansible_python_interpreter` |
| Settings ignored | the wrong `ansible.cfg` — check `ansible --version` |
| `ansible.cfg` ignored entirely | **it is world-writable** — Ansible refuses those for safety |

**A world-writable `ansible.cfg` is silently ignored.** If a config file in a shared directory seems to do nothing, check `chmod` — it must not be writable by others.

## Exam traps

1. **Running from the wrong directory**, so the project `ansible.cfg` is not picked up.
2. **Expecting config files to merge.** First match wins.
3. **Variables in the inventory file** instead of `group_vars`/`host_vars`.
4. **`group_vars` filename not matching the group name.**
5. **No `NOPASSWD` sudoers entry** on the managed nodes.
6. **Forgetting to test `--become`** as well as a plain ping.
7. **World-writable `ansible.cfg`.**
8. **Not running `ansible-inventory --graph`** before trusting your groups.
