# RHCE EX294 Ansible drill set

**EX294 is an Ansible exam.** You are given a control node and managed nodes, and almost every task reads "write a playbook at `/home/user/x.yml` that does Y". The playbooks are run and the resulting state is graded.

Two rules shape everything:

**Your playbook must be idempotent.** The grader may run it twice; a second run should report `changed=0`. A playbook built from `command` and `shell` reports `changed` every time and often fails this.

**Use the module, not the shell.** There is a module for nearly every task — `user`, `lineinfile`, `parted`, `lvol`, `filesystem`, `mount`, `firewalld`, `seboolean`, `sefcontext`, `cron`. Reaching for `shell:` is the commonest way to lose marks.

## Tasks

1. Install Ansible and configure `/home/user/ansible/ansible.cfg` so the inventory is `/home/user/ansible/inventory`, roles come from `/home/user/ansible/roles`, the remote user is `devops`, and privilege escalation is on by default with `sudo`.
2. Write a static inventory with groups `web` (node1, node2), `db` (node3), `prod` (node4), and a parent group `datacenter` containing `web` and `db`.
3. Set `httpd_port: 8080` for the `web` group and `ansible_user: devops` for everything, using group variable files rather than the inventory file.
4. With a single ad-hoc command, ensure `chrony` is installed on every host in `datacenter`.
5. Write `packages.yml` installing `httpd` and `mod_ssl` on `web`, `mariadb-server` on `db`, and `php` on both, starting and enabling each service.
6. Write `motd.yml` that renders `/etc/motd` from a Jinja2 template containing the host's FQDN, its total memory and its default IPv4 address.
7. Write `users.yml` that creates every user listed in a variable file, puts each in the group named by their entry, sets a hashed password, and installs their SSH key.
8. Write `webserver.yml` that configures `httpd` to listen on `{{ httpd_port }}`, opens that port in the firewall, sets the SELinux port label, and restarts `httpd` only when the config actually changed.
9. Make `webserver.yml` into a role called `webserver` under `roles/`, and write a playbook that applies it to the `web` group.
10. Install the `rhel-system-roles` package and use the `timesync` system role to point every host at `time.lab.example.com`.
11. Use the `selinux` system role to set every host to enforcing with the targeted policy.
12. Create an encrypted variable file `secret.yml` holding a password, use it in a playbook, and run the playbook without typing the vault password interactively.
13. Write a playbook that adds a line to `/etc/hosts` on every host, idempotently, and removes a different line.
14. Write a playbook that partitions `/dev/vdb`, creates a volume group, a 2G logical volume, an XFS filesystem and a persistent mount at `/data` — using modules only.
15. Make that storage playbook fail gracefully with a clear message if the disk does not exist, instead of erroring out.
16. Write a playbook that copies a file only to hosts where `ansible_facts['distribution_major_version']` is `9` or higher.
17. Write a playbook using `block`, `rescue` and `always`: try to start a service, install it and retry on failure, and always report the outcome.
18. Add tags to a playbook so that `--tags packages` runs only the installation tasks and `--skip-tags slow` skips a named task.
19. Write a playbook that gathers the `ansible_facts['default_ipv4']['address']` of every host and writes them all into one file on the control node.
20. Create a custom fact on every managed node so that `ansible_facts['ansible_local']['lab']['role']` returns `web` or `db`, and use it in a conditional.

## Answer key — setup, inventory, variables, ad-hoc

```bash
# 1
sudo dnf install -y ansible-core rhel-system-roles
mkdir -p /home/user/ansible/{roles,group_vars,host_vars}
cat > /home/user/ansible/ansible.cfg <<'EOF'
[defaults]
inventory      = /home/user/ansible/inventory
roles_path     = /home/user/ansible/roles
remote_user    = devops
host_key_checking = False

[privilege_escalation]
become         = True
become_method  = sudo
become_user    = root
become_ask_pass = False
EOF
cd /home/user/ansible && ansible --version      # proof: the cfg path is listed
ansible-config dump --only-changed
#   Ansible finds ansible.cfg in the CURRENT DIRECTORY first, then
#   ~/.ansible.cfg, then /etc/ansible/ansible.cfg. Always run from
#   /home/user/ansible, or the grader's run will use different settings.
#   ANSIBLE_CONFIG=... overrides everything.
```

```ini
# 2 - /home/user/ansible/inventory
[web]
node1.lab.example.com
node2.lab.example.com

[db]
node3.lab.example.com

[prod]
node4.lab.example.com

[datacenter:children]
web
db
```

```bash
ansible-inventory --graph                      # proof
ansible datacenter --list-hosts
#   :children makes a parent group. A host can be in many groups; variables
#   from a child group win over the parent's.
```

```yaml
# 3 - group_vars/web.yml
---
httpd_port: 8080

# 3 - group_vars/all.yml
---
ansible_user: devops
```

```bash
ansible web -m debug -a 'var=httpd_port'       # proof
ansible-inventory --host node1.lab.example.com
#   group_vars/<groupname>.yml and host_vars/<hostname>.yml are picked up
#   automatically from beside the inventory or beside the playbook.
#   Precedence, lowest to highest: group_vars/all, group_vars/<group>,
#   host_vars/<host>, play vars, task vars, -e on the command line.
#   -e ALWAYS wins.

# 4
ansible datacenter -m dnf -a 'name=chrony state=present' -b
#   -b is --become. The run output names each host and says changed or ok.
#   Check reachability first:
ansible all -m ping
ansible all -m setup -a 'filter=ansible_distribution*'
```

## Answer key — playbooks, templates, users

```yaml
# 5 - packages.yml
---
- name: Web tier
  hosts: web
  become: true
  tasks:
    - name: Install web packages
      ansible.builtin.dnf:
        name:
          - httpd
          - mod_ssl
        state: present

    - name: Start and enable httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

- name: Database tier
  hosts: db
  become: true
  tasks:
    - name: Install mariadb
      ansible.builtin.dnf:
        name: mariadb-server
        state: present

    - name: Start and enable mariadb
      ansible.builtin.service:
        name: mariadb
        state: started
        enabled: true

- name: PHP everywhere
  hosts: web:db
  become: true
  tasks:
    - name: Install php
      ansible.builtin.dnf:
        name: php
        state: present
```

```bash
ansible-playbook --syntax-check packages.yml   # ALWAYS, before running
ansible-playbook -C packages.yml               # --check: a dry run
ansible-playbook packages.yml
ansible-playbook packages.yml                  # run it TWICE: changed=0
#   hosts: web:db is the union of both groups. web:&db is the intersection,
#   web:!prod is web excluding prod.
```

```jinja
{# 6 - templates/motd.j2 #}
Welcome to {{ ansible_facts['fqdn'] }}

  Memory:  {{ ansible_facts['memtotal_mb'] }} MB
  Address: {{ ansible_facts['default_ipv4']['address'] }}
  OS:      {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}

Managed by Ansible. Local changes will be overwritten.
```

```yaml
# 6 - motd.yml
---
- name: Deploy the message of the day
  hosts: all
  become: true
  tasks:
    - name: Render /etc/motd
      ansible.builtin.template:
        src: templates/motd.j2
        dest: /etc/motd
        owner: root
        group: root
        mode: '0644'
        setype: etc_t
```

```bash
ansible-playbook motd.yml
ansible all -m command -a 'cat /etc/motd'      # proof
#   template processes Jinja2; copy does not. Using copy with a .j2 file
#   ships the raw template, braces and all, and scores nothing.
#   mode must be QUOTED ('0644'); unquoted 0644 is read as the decimal 644.
```

```yaml
# 7 - vars/users.yml
---
users:
  - name: anna
    group: developers
    key: "ssh-ed25519 AAAA... anna@lab"
  - name: ben
    group: operators
    key: "ssh-ed25519 AAAA... ben@lab"

# 7 - users.yml
---
- name: Create users from a list
  hosts: all
  become: true
  vars_files:
    - vars/users.yml
  vars:
    user_password: "{{ 'Str0ngPass!' | password_hash('sha512') }}"
  tasks:
    - name: Ensure the groups exist
      ansible.builtin.group:
        name: "{{ item.group }}"
        state: present
      loop: "{{ users }}"

    - name: Create the users
      ansible.builtin.user:
        name: "{{ item.name }}"
        group: "{{ item.group }}"
        password: "{{ user_password }}"
        shell: /bin/bash
        create_home: true
        state: present
      loop: "{{ users }}"

    - name: Install their SSH keys
      ansible.posix.authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        state: present
      loop: "{{ users }}"
```

```bash
ansible-playbook users.yml
ansible all -m command -a 'id anna'            # proof
#   The user module needs an ALREADY HASHED password. A plain string is
#   stored literally and no one can log in. password_hash('sha512') is the
#   filter that does it. Note that this makes the task non-idempotent unless
#   you pass a fixed salt:  password_hash('sha512', 'mysalt')
#   loop replaces the old with_items. item is the loop variable.
```

## Answer key — the full service task and handlers

```yaml
# 8 - webserver.yml
---
- name: Configure the web server end to end
  hosts: web
  become: true
  vars:
    httpd_port: "{{ hostvars[inventory_hostname]['httpd_port'] | default(80) }}"
  tasks:
    - name: Install httpd and the SELinux tools
      ansible.builtin.dnf:
        name:
          - httpd
          - policycoreutils-python-utils
        state: present

    - name: Set the listen port
      ansible.builtin.lineinfile:
        path: /etc/httpd/conf/httpd.conf
        regexp: '^Listen '
        line: "Listen {{ httpd_port }}"
        validate: 'httpd -t -f %s'
      notify: Restart httpd

    - name: Label the port for SELinux
      community.general.seport:
        ports: "{{ httpd_port }}"
        proto: tcp
        setype: http_port_t
        state: present

    - name: Open the port in the firewall
      ansible.posix.firewalld:
        port: "{{ httpd_port }}/tcp"
        permanent: true
        immediate: true
        state: enabled

    - name: Start and enable httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

  handlers:
    - name: Restart httpd
      ansible.builtin.service:
        name: httpd
        state: restarted
```

```bash
ansible-playbook webserver.yml
ansible-playbook webserver.yml                 # proof: changed=0
ansible web -m uri -a 'url=http://localhost:8080 return_content=no'
#   A handler runs ONCE, at the END of the play, and only if something
#   notified it. The handler's name and the notify string must match exactly.
#   firewalld needs BOTH permanent: true (survives reboot) and
#   immediate: true (applies now). One alone fails half the check.
#   validate: runs the config test BEFORE the file is put in place, so a
#   broken edit never reaches the server.
```

## Answer key — roles and system roles

```bash
# 9 - turn the playbook into a role
cd /home/user/ansible
ansible-galaxy init roles/webserver
tree roles/webserver
#   roles/webserver/
#     defaults/main.yml    variables a user may override   (LOWEST precedence)
#     vars/main.yml        variables the role relies on    (HIGH precedence)
#     tasks/main.yml       the work
#     handlers/main.yml    the handlers
#     templates/           Jinja2 templates
#     files/               files to copy
#     meta/main.yml        dependencies and metadata
```

```yaml
# roles/webserver/defaults/main.yml
---
httpd_port: 80

# roles/webserver/tasks/main.yml   (the tasks from drill 8, unchanged)
---
- name: Install httpd and the SELinux tools
  ansible.builtin.dnf:
    name:
      - httpd
      - policycoreutils-python-utils
    state: present

- name: Set the listen port
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen '
    line: "Listen {{ httpd_port }}"
    validate: 'httpd -t -f %s'
  notify: Restart httpd

- name: Label the port for SELinux
  community.general.seport:
    ports: "{{ httpd_port }}"
    proto: tcp
    setype: http_port_t
    state: present

- name: Open the port in the firewall
  ansible.posix.firewalld:
    port: "{{ httpd_port }}/tcp"
    permanent: true
    immediate: true
    state: enabled

- name: Start and enable httpd
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: true

# roles/webserver/handlers/main.yml
---
- name: Restart httpd
  ansible.builtin.service:
    name: httpd
    state: restarted

# site.yml
---
- name: Apply the webserver role
  hosts: web
  become: true
  roles:
    - role: webserver
      httpd_port: 8080
```

```bash
ansible-playbook site.yml
#   Inside a role, 'src: motd.j2' finds roles/<name>/templates/motd.j2
#   automatically - no path needed. Same for files/ with the copy module.
#   defaults/ is overridable by anything; vars/ beats inventory variables.
#   Put tunables in defaults/, constants in vars/.
```

```yaml
# 10 - timesync system role
---
- name: Synchronise time everywhere
  hosts: all
  become: true
  vars:
    timesync_ntp_servers:
      - hostname: time.lab.example.com
        iburst: true
  roles:
    - redhat.rhel_system_roles.timesync

# 11 - selinux system role
---
- name: Enforce SELinux
  hosts: all
  become: true
  vars:
    selinux_policy: targeted
    selinux_state: enforcing
  roles:
    - redhat.rhel_system_roles.selinux
```

```bash
sudo dnf install -y rhel-system-roles
ansible-galaxy list                            # what is installed
ls /usr/share/ansible/roles/
ls /usr/share/doc/rhel-system-roles/
cat /usr/share/doc/rhel-system-roles/timesync/README.md
ansible-playbook timesync.yml
ansible all -m command -a 'chronyc sources'    # proof
#   THE DOCUMENTATION IS ON THE MACHINE. Every system role ships a README
#   with a working example playbook in /usr/share/doc/rhel-system-roles/.
#   Copy the example and edit it; do not write one from memory.
#   Role names: on RHEL 9+ they are redhat.rhel_system_roles.<name>;
#   older systems used the bare linux-system-roles.<name>. Check with
#   'ansible-galaxy list' which form this box has.
#   Some roles need a handler run; the selinux role may need
#   'selinux_reboot_required' handled - read the README.
```

## Answer key — vault, idempotent edits, storage

```bash
# 12
cd /home/user/ansible
ansible-vault create secret.yml
#   (it opens $EDITOR; put in:   db_password: Sup3rSecret )
ansible-vault view secret.yml
ansible-vault edit secret.yml
ansible-vault rekey secret.yml                 # change the password
ansible-vault encrypt plain.yml                # encrypt an existing file
ansible-vault decrypt secret.yml               # back to plain text

# Run without typing the password
echo 'myvaultpass' > /home/user/ansible/vault-pass
chmod 600 /home/user/ansible/vault-pass
ansible-playbook --vault-password-file vault-pass use-secret.yml
#   or permanently, in ansible.cfg:
#     [defaults]
#     vault_password_file = /home/user/ansible/vault-pass

# Encrypt a single VALUE rather than a whole file
ansible-vault encrypt_string --vault-password-file vault-pass \
  'Sup3rSecret' --name 'db_password'
#   paste the output straight into a normal vars file
```

```yaml
# 12 - use-secret.yml
---
- name: Use a vaulted variable
  hosts: db
  become: true
  vars_files:
    - secret.yml
  tasks:
    - name: Show that it decrypted
      ansible.builtin.debug:
        msg: "password length is {{ db_password | length }}"
```

```yaml
# 13 - hosts.yml
---
- name: Manage /etc/hosts entries
  hosts: all
  become: true
  tasks:
    - name: Ensure the lab entry is present
      ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: '^172\.25\.250\.10\s'
        line: '172.25.250.10  web.lab.example.com  web'
        state: present

    - name: Ensure the stale entry is gone
      ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: '^10\.0\.0\.99\s'
        state: absent
```

```bash
ansible-playbook hosts.yml && ansible-playbook hosts.yml   # changed=0 twice
#   regexp is what makes lineinfile idempotent: it finds the existing line
#   and replaces it rather than appending a second copy. Without regexp,
#   lineinfile only matches the EXACT line, so changing the hostname part
#   would append a duplicate.
#   For a whole block, use blockinfile, which wraps it in marker comments.
```

```yaml
# 14 and 15 - storage.yml, with a graceful failure
---
- name: Build /data on vdb
  hosts: all
  become: true
  tasks:
    - name: Check that the disk exists
      ansible.builtin.stat:
        path: /dev/vdb
      register: disk

    - name: Report and stop if it does not
      ansible.builtin.fail:
        msg: "/dev/vdb is not present on {{ inventory_hostname }} - skipping"
      when: not disk.stat.exists

    - name: Partition the disk
      community.general.parted:
        device: /dev/vdb
        number: 1
        state: present
        part_end: 3GiB
        flags: [ lvm ]
        label: gpt

    - name: Create the volume group
      community.general.lvg:
        vg: vgdata
        pvs: /dev/vdb1
        state: present

    - name: Create the logical volume
      community.general.lvol:
        vg: vgdata
        lv: lvdata
        size: 2g
        state: present

    - name: Make the filesystem
      community.general.filesystem:
        fstype: xfs
        dev: /dev/vgdata/lvdata

    - name: Mount it persistently
      ansible.posix.mount:
        path: /data
        src: /dev/vgdata/lvdata
        fstype: xfs
        opts: defaults
        state: mounted
```

```bash
ansible-playbook storage.yml
ansible all -m command -a 'df -hT /data'       # proof
ansible all -m command -a 'grep data /etc/fstab'
#   state: mounted on the mount module BOTH mounts it now and writes fstab.
#   state: present writes fstab only; state: absent unmounts and removes it.
#   This is the single most commonly confused option on the exam.
#   fail + when is how you make a missing prerequisite a clear message
#   rather than a traceback. 'ignore_errors: true' hides the problem;
#   'failed_when: false' is usually what people actually want.
```

## Answer key — conditionals, blocks, tags, facts

```yaml
# 16 - conditional on a fact
---
- name: Copy only to RHEL 9 and newer
  hosts: all
  become: true
  tasks:
    - name: Ship the file
      ansible.builtin.copy:
        src: files/app.conf
        dest: /etc/app.conf
        owner: root
        group: root
        mode: '0644'
      when: ansible_facts['distribution_major_version'] | int >= 9

# 17 - block / rescue / always
---
- name: Resilient service start
  hosts: web
  become: true
  tasks:
    - name: Try, recover, report
      block:
        - name: Start the service
          ansible.builtin.service:
            name: httpd
            state: started
      rescue:
        - name: Install it and try again
          ansible.builtin.dnf:
            name: httpd
            state: present

        - name: Start it now
          ansible.builtin.service:
            name: httpd
            state: started
            enabled: true
      always:
        - name: Report the final state
          ansible.builtin.command: systemctl is-active httpd
          register: final
          changed_when: false

        - name: Show it
          ansible.builtin.debug:
            msg: "httpd is {{ final.stdout }}"

# 18 - tags
---
- name: Tagged play
  hosts: web
  become: true
  tasks:
    - name: Install packages
      ansible.builtin.dnf:
        name: [httpd, mod_ssl]
        state: present
      tags: [packages]

    - name: Configure
      ansible.builtin.template:
        src: templates/httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
      tags: [config]

    - name: Run the slow integrity scan
      ansible.builtin.command: /usr/local/bin/scan.sh
      changed_when: false
      tags: [slow, verify]
```

```bash
ansible-playbook tagged.yml --list-tags
ansible-playbook tagged.yml --tags packages
ansible-playbook tagged.yml --skip-tags slow
#   The special tag 'always' runs unless explicitly skipped; 'never' runs
#   only when named. Tags on a block apply to every task inside it.

# 19 - collect facts into one file on the control node
```

```yaml
---
- name: Gather addresses
  hosts: all
  gather_facts: true
  tasks:
    - name: Build the report on the control node
      ansible.builtin.template:
        src: templates/addresses.j2
        dest: /home/user/ansible/addresses.txt
        mode: '0644'
      delegate_to: localhost
      run_once: true
      become: false
```

```jinja
{# templates/addresses.j2 #}
{% for h in groups['all'] %}
{{ h }} {{ hostvars[h]['ansible_facts']['default_ipv4']['address'] | default('unknown') }}
{% endfor %}
```

```bash
ansible-playbook addresses.yml && cat /home/user/ansible/addresses.txt
#   delegate_to: localhost runs the task on the control node; run_once: true
#   runs it for the first host only, so the file is written once rather than
#   once per host. hostvars[h] reaches another host's facts, which only
#   works if that host was in the play and facts were gathered.

# 20 - a custom local fact
```

```yaml
---
- name: Install a custom fact
  hosts: all
  become: true
  tasks:
    - name: Create the facts directory
      ansible.builtin.file:
        path: /etc/ansible/facts.d
        state: directory
        mode: '0755'

    - name: Write the fact file
      ansible.builtin.copy:
        dest: /etc/ansible/facts.d/lab.fact
        mode: '0644'
        content: |
          [general]
          role={{ 'web' if inventory_hostname in groups['web'] else 'db' }}

    - name: Re-gather so the new fact is visible
      ansible.builtin.setup:
        filter: ansible_local

    - name: Use it
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} is a {{ ansible_facts['ansible_local']['lab']['general']['role'] }} host"

    - name: Act on it
      ansible.builtin.dnf:
        name: httpd
        state: present
      when: ansible_facts['ansible_local']['lab']['general']['role'] == 'web'
```

```bash
ansible all -m setup -a 'filter=ansible_local'  # proof
#   The file MUST live in /etc/ansible/facts.d and MUST end in .fact.
#   INI, JSON or an executable that prints JSON all work.
#   Facts are gathered at the START of a play, so a fact you install in that
#   same play is invisible until you re-run 'setup', as above.
```

## The commands to have at your fingertips

```bash
ansible --version                              # and which cfg is in use
ansible-config dump --only-changed
ansible-inventory --graph
ansible-inventory --host <host>
ansible all -m ping
ansible all -m setup | less                    # every fact available
ansible all -m setup -a 'filter=ansible_mem*'
ansible-doc -l | grep -i firewall              # FIND a module
ansible-doc firewalld                          # its options AND examples
ansible-doc -s firewalld                       # a paste-ready snippet
ansible-galaxy init roles/<name>
ansible-galaxy list
ansible-galaxy collection list
ansible-playbook --syntax-check play.yml
ansible-playbook --list-tasks play.yml
ansible-playbook --list-hosts play.yml
ansible-playbook -C play.yml                   # check mode: a dry run
ansible-playbook --step play.yml               # confirm each task
ansible-playbook -vvv play.yml                 # when something is wrong
ansible-vault {create,view,edit,encrypt,decrypt,rekey,encrypt_string}
```

**`ansible-doc <module>` is the exam's best friend.** It prints the full option list and a set of working examples, offline, for every module installed. Learning to read it quickly is worth more than memorising module options.

## Troubleshooting

| Problem | Cause |
| --- | --- |
| `changed` on every run | `command`/`shell` without `creates:`, `removes:` or `changed_when:` |
| Module not found | wrong collection — check `ansible-galaxy collection list` and use the FQCN |
| `Permission denied` on the target | missing `become: true` |
| Variables ignored | wrong `group_vars` path, or `-e` overriding them |
| Handler never runs | the `notify` string does not match the handler `name` exactly |
| Template ships with braces intact | used `copy` instead of `template` |
| Password set but login fails | not hashed — use `password_hash('sha512')` |
| `mode: 0644` gives odd permissions | unquoted; write `'0644'` |
| fstab not written | `state: present` or `state: mounted` confusion |
| Vault prompts in a scripted run | no `vault_password_file` in `ansible.cfg` |
| Fact undefined | facts not gathered, or the host was not in the play |
| YAML error on a line that looks fine | a tab character, or inconsistent indentation |

## Self-marking

| Score | Reading |
| --- | --- |
| 17–20 | Ready. Practise reading `ansible-doc` under time pressure. |
| 13–16 | Around the line. Redo the roles and system-role drills. |
| 8–12 | Re-read the Automation chapter and rebuild every playbook from scratch. |
| under 8 | Start with ad-hoc commands and a three-task playbook, and build up. |

## Exam traps

1. **Non-idempotent playbooks** built from `shell:` and `command:`.
2. **`copy` instead of `template`** for a `.j2` file.
3. **An unhashed password** in the `user` module.
4. **`mode: 0644` unquoted.**
5. **`firewalld` with only `permanent` or only `immediate`.**
6. **A `notify` string that does not match the handler name.**
7. **Not reading `/usr/share/doc/rhel-system-roles/`**, and writing a system-role play from memory.
8. **Forgetting `ansible.cfg` is found in the current directory**, then running from elsewhere.
9. **`state: present` on the `mount` module** when the task said it must be mounted.
10. **Not running `--syntax-check`**, then losing five minutes to an indentation error.
11. **Writing to `/home/user/...` as root**, leaving files the user cannot read.
12. **Not running the playbook twice** to prove it is idempotent.
