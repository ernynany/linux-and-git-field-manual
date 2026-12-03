# Module reference for the RHCE objectives

"Use Ansible modules for system administration tasks that work with software packages and repositories, services, firewall rules, file systems, storage devices, file content, and archiving" is one long RHCE objective. This section is that list, module by module, with the arguments that actually come up.

Everything here is `ansible.builtin` unless the name says otherwise. When in doubt, `ansible-doc -s <module>`.

## Packages and repositories

```yaml
- name: Install one package
  ansible.builtin.dnf:
    name: httpd
    state: present                 # present | latest | absent

- name: Install several, in one transaction
  ansible.builtin.dnf:
    name:
      - httpd
      - mod_ssl
      - php
    state: present

- name: Update everything
  ansible.builtin.dnf:
    name: "*"
    state: latest
    exclude: kernel*

- name: Install a group
  ansible.builtin.dnf:
    name: "@Development Tools"
    state: present

- name: Install from a URL or a local file
  ansible.builtin.dnf:
    name: https://example.com/pkg.rpm
    state: present
    disable_gpg_check: true

- name: Distribution-agnostic
  ansible.builtin.package:
    name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    state: present

- name: Debian specifics
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Add a repository (RedHat)
  ansible.builtin.yum_repository:
    name: myrepo
    description: My internal repository
    baseurl: https://repo.example.com/el9/
    gpgcheck: true
    gpgkey: https://repo.example.com/RPM-GPG-KEY
    enabled: true

- name: Import a GPG key
  ansible.builtin.rpm_key:
    key: https://repo.example.com/RPM-GPG-KEY
    state: present

- name: Add a repository (Debian)
  ansible.builtin.apt_repository:
    repo: "deb https://repo.example.com/ stable main"
    state: present
    update_cache: true
```

**`ansible.builtin.package` is the portable choice**, but it cannot express everything `dnf` and `apt` can. Use it for simple installs and the specific module when you need `exclude`, `cache_valid_time` or repository handling.

## Services and systemd

```yaml
- name: Start and enable
  ansible.builtin.service:
    name: httpd
    state: started                 # started | stopped | restarted | reloaded
    enabled: true

- name: systemd specifics
  ansible.builtin.systemd_service:
    name: myapp
    state: restarted
    enabled: true
    daemon_reload: true            # after writing a unit file
    masked: false
    scope: system                  # or user

- name: Deploy a unit file, then reload
  ansible.builtin.template:
    src: myapp.service.j2
    dest: /etc/systemd/system/myapp.service
    mode: '0644'
  notify:
    - Reload systemd
    - Restart myapp
```

**`daemon_reload: true` after writing any unit file.** Without it systemd keeps the old definition and the restart does nothing useful.

## Users, groups and SSH keys

```yaml
- name: Create a user
  ansible.builtin.user:
    name: alice
    comment: Alice Smith
    uid: 1500
    group: developers
    groups: wheel,docker
    append: true                   # WITHOUT this, other groups are REMOVED
    shell: /bin/bash
    home: /home/alice
    create_home: true
    password: "{{ 'secret' | password_hash('sha512', 'fixedsalt') }}"
    update_password: on_create     # do not reset it on every run
    state: present

- name: Remove a user and their home directory
  ansible.builtin.user:
    name: bob
    state: absent
    remove: true

- name: Lock an account
  ansible.builtin.user:
    name: carol
    password_lock: true

- name: Create a group
  ansible.builtin.group:
    name: developers
    gid: 2000
    state: present

- name: Deploy an SSH key
  ansible.posix.authorized_key:
    user: alice
    key: "{{ lookup('file', 'files/alice.pub') }}"
    state: present
    exclusive: false

- name: Password ageing
  community.general.shadow:          # or use the user module's expires
    name: alice
```

**`append: true` and `update_password: on_create` are the two options that make the `user` module behave.** Without `append`, the task strips the user out of every group not listed. Without `update_password: on_create`, the password is rewritten on every run and the task is never idempotent.

## Files, directories and content

```yaml
- name: A directory
  ansible.builtin.file:
    path: /opt/app
    state: directory               # file | directory | link | hard | touch | absent
    owner: app
    group: app
    mode: '0755'
    recurse: true
    setype: httpd_sys_content_t

- name: A symlink
  ansible.builtin.file:
    src: /opt/app/current
    dest: /usr/local/bin/app
    state: link

- name: Remove something
  ansible.builtin.file:
    path: /tmp/old
    state: absent

- name: Copy a file from the control node
  ansible.builtin.copy:
    src: files/app.conf
    dest: /etc/app.conf
    owner: root
    mode: '0644'
    backup: true
    validate: '/usr/bin/app -t %s'

- name: Write inline content
  ansible.builtin.copy:
    content: |
      line one
      line two
    dest: /etc/motd
    mode: '0644'

- name: Render a template
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app.conf
    mode: '0644'
    validate: '/usr/bin/app -t %s'

- name: One line in a file
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
    state: present
    validate: '/usr/sbin/sshd -t -f %s'
    backup: true

- name: A block of lines, managed as a unit
  ansible.builtin.blockinfile:
    path: /etc/hosts
    marker: "# {mark} ANSIBLE MANAGED: cluster"
    block: |
      10.0.0.11 web01
      10.0.0.12 web02

- name: Search and replace
  ansible.builtin.replace:
    path: /etc/app.conf
    regexp: 'old_value'
    replace: 'new_value'

- name: An INI file
  community.general.ini_file:
    path: /etc/app/settings.ini
    section: database
    option: host
    value: db01
    mode: '0644'

- name: Check whether something exists
  ansible.builtin.stat:
    path: /etc/app.conf
  register: cfg

- name: Fetch a file FROM the managed node
  ansible.builtin.fetch:
    src: /var/log/app.log
    dest: /tmp/logs/
    flat: false

- name: Download from a URL
  ansible.builtin.get_url:
    url: https://example.com/app.tar.gz
    dest: /tmp/app.tar.gz
    checksum: sha256:abc123...
    mode: '0644'
```

**`lineinfile` with `regexp` edits in place; without `regexp` it appends.** The regexp is what matches the existing line to replace, so omitting it on a line that is already present (in a different form) produces a duplicate.

**Use `blockinfile` when you manage several lines together** — it wraps them in markers so a later run can replace the whole block cleanly, which `lineinfile` cannot.

## Archives

```yaml
- name: Extract an archive onto the target
  ansible.builtin.unarchive:
    src: files/app.tar.gz          # on the CONTROL node by default
    dest: /opt/
    owner: app
    creates: /opt/app/VERSION      # makes it idempotent

- name: Extract something already on the target
  ansible.builtin.unarchive:
    src: /tmp/app.tar.gz
    dest: /opt/
    remote_src: true               # the source is on the MANAGED node

- name: Extract straight from a URL
  ansible.builtin.unarchive:
    src: https://example.com/app.tar.gz
    dest: /opt/
    remote_src: true

- name: Create an archive
  community.general.archive:
    path: /var/log/app/
    dest: /tmp/logs.tar.gz
    format: gz
    remove: false
```

**`remote_src: true` is the switch people forget.** By default `unarchive` looks for the source on the control node; with `remote_src` it looks on the target.

## Storage

```yaml
- name: Partition a disk
  community.general.parted:
    device: /dev/sdb
    number: 1
    state: present
    part_end: 100%
    flags: [lvm]

- name: Volume group
  community.general.lvg:
    vg: vg_data
    pvs: /dev/sdb1,/dev/sdc1
    state: present

- name: Logical volume
  community.general.lvol:
    vg: vg_data
    lv: lv_app
    size: 10G
    resizefs: true                 # grow the filesystem too
    state: present

- name: Filesystem
  community.general.filesystem:
    fstype: xfs
    dev: /dev/vg_data/lv_app
    resizefs: true

- name: Mount it, persistently
  ansible.posix.mount:
    path: /app
    src: UUID=1234-5678
    fstype: xfs
    opts: defaults,noatime
    state: mounted                 # mounted | present | unmounted | absent

- name: Swap
  ansible.posix.mount:
    path: none
    src: /dev/vg_data/lv_swap
    fstype: swap
    opts: sw,pri=10
    state: present
```

| `mount:` state | Does |
| --- | --- |
| `present` | fstab entry only, **not mounted** |
| **`mounted`** | **fstab entry AND mounted now** |
| `unmounted` | unmounted, fstab entry kept |
| `absent` | unmounted and the fstab entry removed |

**`state: mounted` is almost always what you want.** `present` writes fstab but leaves the filesystem unmounted until the next boot, which fails a grader that checks `df` immediately.

## Firewall and SELinux

```yaml
- name: firewalld service
  ansible.posix.firewalld:
    service: http
    permanent: true
    immediate: true                # BOTH, or it only applies at next reload
    state: enabled

- name: firewalld port
  ansible.posix.firewalld:
    port: 8080/tcp
    permanent: true
    immediate: true
    state: enabled
    zone: public

- name: firewalld rich rule
  ansible.posix.firewalld:
    rich_rule: 'rule family="ipv4" source address="10.0.0.0/24" service name="ssh" accept'
    permanent: true
    immediate: true
    state: enabled

- name: Put an interface in a zone
  ansible.posix.firewalld:
    zone: internal
    interface: eth1
    permanent: true
    immediate: true
    state: enabled

- name: ufw (Debian)
  community.general.ufw:
    rule: allow
    port: '80'
    proto: tcp

- name: SELinux mode
  ansible.posix.selinux:
    policy: targeted
    state: enforcing               # enforcing | permissive | disabled

- name: SELinux boolean
  ansible.posix.seboolean:
    name: httpd_can_network_connect
    state: true
    persistent: true

- name: SELinux file context
  community.general.sefcontext:
    target: '/web(/.*)?'
    setype: httpd_sys_content_t
    state: present
  notify: Restore contexts

- name: SELinux port
  community.general.seport:
    ports: '8080'
    proto: tcp
    setype: http_port_t
    state: present
```

**`permanent: true` AND `immediate: true` together on every firewalld task.** `permanent` alone writes the config but does not apply it; `immediate` alone applies it but loses it at reload. This is the same trap as the `firewall-cmd` command line.

**`sefcontext` does not relabel anything.** It adds the rule to the policy; you still need `command: restorecon -Rv <path>` (with `changed_when`) or the `ansible.builtin.file` module's `setype:`.

## Networking

```yaml
- name: Hostname
  ansible.builtin.hostname:
    name: web01.example.com

- name: A kernel parameter
  ansible.posix.sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    sysctl_set: true
    state: present
    reload: true
    sysctl_file: /etc/sysctl.d/99-ansible.conf

- name: NetworkManager connection
  community.general.nmcli:
    conn_name: enp0s3
    ifname: enp0s3
    type: ethernet
    ip4: 192.168.1.10/24
    gw4: 192.168.1.1
    dns4: [1.1.1.1, 8.8.8.8]
    state: present

- name: Wait for a port to open
  ansible.builtin.wait_for:
    host: db01
    port: 5432
    timeout: 60
    state: started

- name: Check an HTTP endpoint
  ansible.builtin.uri:
    url: https://app.example.com/health
    status_code: 200
    validate_certs: true
    return_content: true
  register: health
```

## Scheduling and system state

```yaml
- name: A cron job
  ansible.builtin.cron:
    name: nightly backup           # the NAME is the identity - keep it stable
    minute: '0'
    hour: '2'
    job: /usr/local/bin/backup.sh
    user: root
    state: present

- name: An environment variable in the crontab
  ansible.builtin.cron:
    name: PATH
    env: true
    value: /usr/local/bin:/usr/bin:/bin

- name: Timezone
  community.general.timezone:
    name: Europe/London

- name: Reboot and wait for it to come back
  ansible.builtin.reboot:
    reboot_timeout: 600
    msg: "Rebooting for a kernel update"

- name: Wait for a host after an out-of-band reboot
  ansible.builtin.wait_for_connection:
    delay: 10
    timeout: 300
```

**The `cron` module identifies a job by its `name`.** Changing the name creates a second job rather than editing the first; changing the schedule under the same name edits in place.

## Control flow and output

```yaml
- name: Print something
  ansible.builtin.debug:
    msg: "value is {{ x }}"
    var: some_variable             # use msg OR var, not both
    verbosity: 1

- name: Stop with an error
  ansible.builtin.fail:
    msg: "unsupported distribution: {{ ansible_distribution }}"
  when: ansible_os_family not in ['RedHat', 'Debian']

- name: Assert a precondition
  ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 2048
      - ansible_distribution_major_version is version('8', '>=')
    fail_msg: "this host does not meet the requirements"
    success_msg: "requirements met"

- name: Ask the operator
  ansible.builtin.pause:
    prompt: "Press enter to continue"
    seconds: 10

- name: Load extra variables at run time
  ansible.builtin.include_vars:
    file: "vars/{{ ansible_os_family }}.yml"
```

**`assert` at the top of a playbook saves time.** Failing immediately with a clear message beats failing twenty tasks later with an obscure one.

## The twelve you will use most

| Module | For |
| --- | --- |
| `dnf` / `apt` / `package` | software |
| `service` / `systemd_service` | services |
| `copy` | static files and inline content |
| `template` | generated config |
| `file` | directories, links, permissions, deletion |
| `lineinfile` | one setting in an existing file |
| `user` / `group` | accounts |
| `ansible.posix.firewalld` | RHEL firewall |
| `ansible.posix.mount` | filesystems and fstab |
| `debug` | seeing what is going on |
| `command` / `shell` | the escape hatch |
| `uri` | verifying a service actually works |

## Exam traps

1. **`firewalld` without both `permanent` and `immediate`.**
2. **`user` without `append: true`**, wiping group membership.
3. **`user` without `update_password: on_create`**, never idempotent.
4. **`mount: state: present`** when the task wants it mounted now.
5. **`unarchive` without `remote_src`** when the archive is on the target.
6. **`systemd` without `daemon_reload`** after writing a unit.
7. **`lineinfile` without `regexp`**, appending a duplicate.
8. **`sefcontext` without a `restorecon`.**
9. **Not using `ansible-doc -s`** and guessing an argument name.
