# Roles, collections and Galaxy

"Use roles and Ansible Content Collections" is an RHCE objective in its own right, and roles appear in almost every exam task.

## Why roles

A role is a **directory structure with fixed names**. Ansible knows where to look for tasks, files, templates, variables and handlers, so you stop writing paths and the role becomes portable.

```
roles/webserver/
├── tasks/main.yml          # the tasks - the only REQUIRED part
├── handlers/main.yml       # handlers
├── templates/              # .j2 files; template: src= looks here
│   └── httpd.conf.j2
├── files/                  # static files; copy: src= looks here
│   └── index.html
├── vars/main.yml           # HIGH precedence variables
├── defaults/main.yml       # LOWEST precedence - meant to be overridden
├── meta/main.yml           # dependencies, metadata
├── library/                # custom modules
└── README.md
```

**`defaults/` versus `vars/` is the distinction that matters.** `defaults/main.yml` has the lowest precedence of anything, so a user of your role can override it from `group_vars` or `-e`. `vars/main.yml` is high precedence and is for values that should not be changed. Put almost everything in `defaults/`.

**Paths become implicit inside a role.** `template: src: httpd.conf.j2` finds `roles/webserver/templates/httpd.conf.j2` with no path. `copy: src: index.html` finds `roles/webserver/files/index.html`.

## Creating a role

```bash
ansible-galaxy init roles/webserver
#   - Role roles/webserver was created successfully

tree roles/webserver
ansible-galaxy role init --offline roles/myapp     # no Galaxy contact
```

`ansible-galaxy init` creates the whole skeleton including empty `main.yml` files. **On the exam, use it** — it is faster and more reliable than typing directories by hand.

```yaml
# roles/webserver/defaults/main.yml
---
webserver_package: httpd
webserver_service: httpd
webserver_port: 80
webserver_docroot: /var/www/html
webserver_server_name: "{{ ansible_fqdn }}"
webserver_enable_ssl: false
```

```yaml
# roles/webserver/tasks/main.yml
---
- name: Install the web server
  ansible.builtin.package:
    name: "{{ webserver_package }}"
    state: present

- name: Create the document root
  ansible.builtin.file:
    path: "{{ webserver_docroot }}"
    state: directory
    owner: root
    group: root
    mode: '0755'
    setype: httpd_sys_content_t
  when: ansible_os_family == 'RedHat'

- name: Deploy the configuration
  ansible.builtin.template:
    src: httpd.conf.j2                  # roles/webserver/templates/
    dest: "/etc/{{ webserver_package }}/conf.d/site.conf"
    mode: '0644'
    validate: 'httpd -t -f %s'
  notify: Restart web server

- name: Deploy the index page
  ansible.builtin.copy:
    src: index.html                     # roles/webserver/files/
    dest: "{{ webserver_docroot }}/index.html"
    mode: '0644'

- name: Open the firewall
  ansible.posix.firewalld:
    port: "{{ webserver_port }}/tcp"
    permanent: true
    immediate: true
    state: enabled
  when: ansible_os_family == 'RedHat'

- name: Start and enable the service
  ansible.builtin.service:
    name: "{{ webserver_service }}"
    state: started
    enabled: true
```

```yaml
# roles/webserver/handlers/main.yml
---
- name: Restart web server
  ansible.builtin.service:
    name: "{{ webserver_service }}"
    state: restarted
```

```yaml
# roles/webserver/meta/main.yml
---
galaxy_info:
  author: ops team
  description: Install and configure a web server
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions: ["8", "9"]
dependencies:
  - role: common
```

**Prefix every role variable with the role name** (`webserver_port`, not `port`). Variables are global across a play, so two roles both using `port` will collide.

## Using roles

```yaml
# Classic, at the play level - roles run BEFORE tasks
- hosts: webservers
  become: true
  roles:
    - common
    - webserver

# With variables
- hosts: webservers
  become: true
  roles:
    - role: webserver
      vars:
        webserver_port: 8080
        webserver_enable_ssl: true
    - role: monitoring
      when: enable_monitoring | default(true)
      tags: [monitoring]

# pre_tasks and post_tasks run around the roles
- hosts: webservers
  become: true
  pre_tasks:
    - name: Update the package cache
      ansible.builtin.dnf: { update_cache: true }
  roles:
    - webserver
  post_tasks:
    - name: Verify
      ansible.builtin.uri:
        url: "http://{{ ansible_default_ipv4.address }}/"
        status_code: 200
```

**Order within a play:** `pre_tasks` → handlers notified by them → `roles` → `tasks` → `post_tasks` → handlers. A role listed under `roles:` therefore always runs before anything in `tasks:`, which catches people out.

```yaml
# In the tasks section instead, for ordering control
  tasks:
    - name: Do something first
      ansible.builtin.debug: { msg: "before" }

    - name: Then the role
      ansible.builtin.include_role:
        name: webserver
      vars:
        webserver_port: 8080

    - name: A role imported statically
      ansible.builtin.import_role:
        name: common
```

|  | `import_role` / `import_tasks` | `include_role` / `include_tasks` |
| --- | --- | --- |
| When resolved | **parse time**, statically | **run time**, dynamically |
| Loops | **cannot** be looped | **can** be looped |
| `when` | applies to every task inside | applies to the include itself |
| Tags | inherited by inner tasks | **not** inherited |
| `--list-tasks` | shows the inner tasks | shows only the include |
| Variables | must be defined at parse time | can be computed |

**Use `import_` by default; use `include_` when you need a loop or a runtime decision.**

## Role search path

```
1. roles/ beside the playbook
2. roles_path in ansible.cfg
3. ~/.ansible/roles
4. /usr/share/ansible/roles
5. /etc/ansible/roles
```

```ini
# ansible.cfg
[defaults]
roles_path = ./roles:/usr/share/ansible/roles
```

## Collections

A collection packages modules, roles, plugins and playbooks under a namespace.

```bash
ansible-galaxy collection list
ansible-galaxy collection install ansible.posix
ansible-galaxy collection install community.general:>=7.0.0
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection install ansible.posix -p ./collections
ansible-galaxy collection install /path/to/bundle.tar.gz     # offline
```

```yaml
# requirements.yml
---
collections:
  - name: ansible.posix
    version: ">=1.5.0"
  - name: community.general
  - name: containers.podman
    source: https://galaxy.ansible.com

roles:
  - name: geerlingguy.nginx
    version: "3.1.4"
  - src: https://github.com/example/ansible-role-app
    name: app
    version: main
```

```bash
ansible-galaxy install -r requirements.yml          # roles only
ansible-galaxy collection install -r requirements.yml
ansible-galaxy role install -r requirements.yml
```

| Collection | Contains |
| --- | --- |
| `ansible.builtin` | the core modules — always present |
| **`ansible.posix`** | **`firewalld`, `selinux`, `seboolean`, `mount`, `sysctl`, `authorized_key`** |
| `community.general` | a very large grab bag: `ufw`, `timezone`, `lvg`, `lvol`, `parted`, `filesystem` |
| `community.crypto` | certificates and keys |
| `containers.podman` | Podman containers and pods |
| `redhat.rhel_system_roles` | Red Hat's supported system roles |

**`ansible-core` ships only `ansible.builtin`.** On a minimal RHEL control node, `firewalld` and `selinux` are **not available** until you install `ansible.posix`. That is an exam-day surprise worth avoiding.

```bash
sudo dnf install -y ansible-collection-ansible-posix     # RHEL packages some
ansible-galaxy collection install ansible.posix          # or from Galaxy
ansible-doc ansible.posix.firewalld                      # confirm it is there
```

```yaml
# Declare collections per play, so short names resolve
- hosts: all
  collections:
    - ansible.posix
    - community.general
  tasks:
    - name: Short name now works
      firewalld:
        service: http
        state: enabled
        permanent: true
```

**Writing the FQCN is better than the `collections:` key.** It is unambiguous and it is what the RHCE documentation uses.

## RHEL system roles

Red Hat ships a supported set of roles covering the common administration tasks — worth knowing because they can appear in RHCE work.

```bash
sudo dnf install -y rhel-system-roles
ls /usr/share/ansible/roles/
#   rhel-system-roles.network  rhel-system-roles.selinux  rhel-system-roles.timesync
#   rhel-system-roles.storage  rhel-system-roles.firewall  rhel-system-roles.kdump ...

ls /usr/share/doc/rhel-system-roles/          # each role has example playbooks
```

```yaml
- hosts: all
  become: true
  roles:
    - rhel-system-roles.timesync
  vars:
    timesync_ntp_servers:
      - hostname: 0.pool.ntp.org
        iburst: true
```

**Read `/usr/share/doc/rhel-system-roles/<role>/README.md`** — every role ships a full example, and on an exam with no internet that documentation is the fastest path to a correct answer.

## A complete worked role

```bash
# 1. Create the skeleton
cd ~/ansible
ansible-galaxy init roles/apache

# 2. Fill in the parts
cat > roles/apache/defaults/main.yml <<'EOF'
---
apache_package: httpd
apache_service: httpd
apache_port: 80
apache_docroot: /var/www/html
apache_admin: root@localhost
EOF

cat > roles/apache/tasks/main.yml <<'EOF'
---
- name: Install Apache
  ansible.builtin.package:
    name: "{{ apache_package }}"
    state: present

- name: Deploy the site configuration
  ansible.builtin.template:
    src: site.conf.j2
    dest: "/etc/{{ apache_package }}/conf.d/site.conf"
    owner: root
    group: root
    mode: '0644'
    validate: 'httpd -t -f %s'
  notify: Restart apache

- name: Open the firewall
  ansible.posix.firewalld:
    port: "{{ apache_port }}/tcp"
    permanent: true
    immediate: true
    state: enabled

- name: Start and enable Apache
  ansible.builtin.service:
    name: "{{ apache_service }}"
    state: started
    enabled: true
EOF

cat > roles/apache/handlers/main.yml <<'EOF'
---
- name: Restart apache
  ansible.builtin.service:
    name: "{{ apache_service }}"
    state: restarted
EOF

cat > roles/apache/templates/site.conf.j2 <<'EOF'
# {{ ansible_managed }}
Listen {{ apache_port }}
<VirtualHost *:{{ apache_port }}>
    ServerName {{ ansible_fqdn }}
    ServerAdmin {{ apache_admin }}
    DocumentRoot {{ apache_docroot }}
</VirtualHost>
EOF

# 3. Use it
cat > site.yml <<'EOF'
---
- hosts: webservers
  become: true
  roles:
    - role: apache
      vars:
        apache_port: 8080
EOF

# 4. Verify, in order
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook site.yml           # changed=0 on the second run
```

## Troubleshooting

```bash
ansible-playbook site.yml --list-tasks       # are the role's tasks included?
ansible-config dump | grep -i roles_path
ansible-galaxy collection list
ansible-galaxy role list
ansible-doc ansible.posix.firewalld          # is the module actually available?
ansible-playbook site.yml -vvv | grep -i 'role\|search'
```

| Error | Cause |
| --- | --- |
| `the role 'x' was not found` | wrong `roles_path`, or wrong directory name |
| `couldn't resolve module/action 'firewalld'` | the collection is not installed |
| Template not found | it is not in `roles/x/templates/` |
| Role variable ignored | it is in `vars/` and something higher is overriding, or vice versa |
| Two roles interfering | unprefixed variable names colliding |
| Role runs too early | `roles:` runs before `tasks:` — use `pre_tasks` or `include_role` |

## Exam traps

1. **Putting overridable values in `vars/`** instead of `defaults/`.
2. **Unprefixed role variables** colliding between roles.
3. **Templates in the wrong directory** — `templates/` for `.j2`, `files/` for `copy`.
4. **Expecting `roles:` to run after `tasks:`.** It runs before.
5. **Using `ansible.posix.firewalld` without installing the collection.**
6. **Looping `import_role`**, which is impossible — use `include_role`.
7. **Not reading `/usr/share/doc/rhel-system-roles/`** when a system role is the answer.
8. **Building the directory tree by hand** instead of `ansible-galaxy init`.
