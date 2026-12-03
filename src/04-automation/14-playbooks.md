# Playbooks

## Anatomy

A playbook is a YAML **list of plays**. Each play maps a set of **tasks** onto a set of **hosts**.

```yaml
---
- name: Configure web servers                 # the PLAY
  hosts: webservers
  become: true
  gather_facts: true

  vars:
    http_port: 80
    packages:
      - httpd
      - mod_ssl

  tasks:                                      # the TASKS
    - name: Install web packages
      ansible.builtin.dnf:
        name: "{{ packages }}"
        state: present

    - name: Deploy the configuration
      ansible.builtin.template:
        src: httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
        owner: root
        group: root
        mode: '0644'
        validate: 'httpd -t -f %s'
      notify: Restart httpd                   # fires a HANDLER

    - name: Start and enable httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

  handlers:                                   # run ONCE, at the end, if notified
    - name: Restart httpd
      ansible.builtin.service:
        name: httpd
        state: restarted
```

| Key | Meaning |
| --- | --- |
| `name` | a description; **always write one** — it is what the output shows |
| `hosts` | the pattern this play targets |
| `become` | escalate for every task in the play |
| `gather_facts` | collect facts first; `false` is noticeably faster when you need none |
| `vars` / `vars_files` | variables for this play |
| `tasks` | the work, **in order** |
| `handlers` | tasks triggered by `notify` |
| `pre_tasks` / `post_tasks` | run before and after roles |
| `roles` | roles to apply |
| `serial` | how many hosts at a time — for rolling updates |
| `any_errors_fatal` | stop the whole play if any host fails |
| `ignore_errors` | continue past a failing task |

**Every task should have a `name`.** Without one the output shows the raw module call, which is unreadable in a playbook of any size.

## Running playbooks

```bash
ansible-playbook site.yml
ansible-playbook site.yml --syntax-check       # ALWAYS first
ansible-playbook site.yml --list-tasks         # what would run
ansible-playbook site.yml --list-hosts         # against what
ansible-playbook site.yml --check              # dry run
ansible-playbook site.yml --check --diff       # dry run, showing file changes
ansible-playbook site.yml --diff               # real run, showing changes

ansible-playbook site.yml -l web01             # limit to one host
ansible-playbook site.yml -l 'webservers:!web02'
ansible-playbook site.yml --tags "config,deploy"
ansible-playbook site.yml --skip-tags "slow"
ansible-playbook site.yml --start-at-task "Deploy the configuration"
ansible-playbook site.yml --step               # confirm each task interactively

ansible-playbook site.yml -e "version=2.1"     # an extra variable
ansible-playbook site.yml -e "@vars.yml"       # extra vars from a file
ansible-playbook site.yml -K                   # prompt for the sudo password
ansible-playbook site.yml -f 20                # 20 forks
ansible-playbook site.yml -vv                  # more output
```

**The sequence before any real run:** `--syntax-check`, then `--list-tasks`, then `--check --diff`, then run it.

## Reading the output

```
PLAY [Configure web servers] ***************************************

TASK [Gathering Facts] *********************************************
ok: [web01]
ok: [web02]

TASK [Install web packages] ****************************************
changed: [web01]
ok: [web02]

RUNNING HANDLER [Restart httpd] ************************************
changed: [web01]

PLAY RECAP *********************************************************
web01 : ok=4  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
web02 : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

**Run it a second time.** A correct playbook reports `changed=0` on the second run and does not fire any handlers. That is the test the RHCE grader applies.

## Handlers

A handler is a task that runs **only when notified**, **only once** no matter how many tasks notify it, and **at the end of the play**.

```yaml
  tasks:
    - name: Main config
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app/app.conf
      notify:
        - Validate config
        - Restart app

    - name: Extra config
      ansible.builtin.copy:
        src: extra.conf
        dest: /etc/app/extra.conf
      notify: Restart app          # same handler, still runs only once

  handlers:
    - name: Validate config
      ansible.builtin.command: /usr/bin/app --validate

    - name: Restart app
      ansible.builtin.service:
        name: app
        state: restarted
```

| Rule | Detail |
| --- | --- |
| Notified only on `changed` | a task reporting `ok` notifies nothing |
| Runs once per play | ten notifications, one restart |
| Runs at the end | not where it was notified |
| **Order is the handler list's order** | not the order they were notified |
| Skipped if the play fails | unless `--force-handlers` or `force_handlers: true` |
| `meta: flush_handlers` | run pending handlers **now** |

```yaml
    - name: Run handlers before continuing
      ansible.builtin.meta: flush_handlers
```

**Handler names must match the `notify` string exactly.** A typo produces no error and no restart — the handler simply never runs, and the service keeps its old configuration. This is a silent, expensive bug.

In modern Ansible you can notify by `listen` instead, which decouples the names:

```yaml
  tasks:
    - name: Change config
      ansible.builtin.template: { src: a.j2, dest: /etc/a.conf }
      notify: "restart web stack"

  handlers:
    - name: Restart httpd
      listen: "restart web stack"
      ansible.builtin.service: { name: httpd, state: restarted }
    - name: Restart haproxy
      listen: "restart web stack"
      ansible.builtin.service: { name: haproxy, state: restarted }
```

## Several plays in one file

```yaml
---
- name: Common configuration on everything
  hosts: all
  become: true
  tasks:
    - name: Set the timezone
      community.general.timezone:
        name: "{{ timezone }}"

- name: Web tier
  hosts: webservers
  become: true
  roles:
    - common
    - webserver

- name: Database tier
  hosts: dbservers
  become: true
  serial: 1                      # one at a time - a rolling change
  roles:
    - common
    - database
```

Plays run **in order**, top to bottom. `serial: 1` on the database play means one host completes fully before the next starts.

## Error handling

```yaml
    - name: This may fail, and that is fine
      ansible.builtin.command: /usr/bin/optional-thing
      ignore_errors: true

    - name: Decide for ourselves what counts as failure
      ansible.builtin.command: /usr/bin/check
      register: result
      failed_when: result.rc not in [0, 2]
      changed_when: result.rc == 0

    - name: Never report a change
      ansible.builtin.command: /usr/bin/query
      changed_when: false
```

**`changed_when: false` on a read-only `command` is the fix for a playbook that reports changes on every run.** `command` always says `changed`; this tells Ansible the truth.

`block` / `rescue` / `always` is Ansible's try/catch/finally:

```yaml
    - name: Deploy, with a rollback
      block:
        - name: Deploy the new version
          ansible.builtin.unarchive:
            src: "app-{{ version }}.tar.gz"
            dest: /opt/app
        - name: Smoke test
          ansible.builtin.uri:
            url: http://localhost:8080/health
            status_code: 200
      rescue:
        - name: Roll back
          ansible.builtin.command: /opt/app/rollback.sh
        - name: Report
          ansible.builtin.debug:
            msg: "Deployment failed, rolled back"
      always:
        - name: Always clean up
          ansible.builtin.file:
            path: /tmp/deploy.lock
            state: absent
```

## Tags

```yaml
    - name: Install packages
      ansible.builtin.dnf:
        name: httpd
        state: present
      tags: [install, packages]

    - name: Deploy config
      ansible.builtin.template:
        src: httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
      tags: [config]

    - name: Always check this
      ansible.builtin.command: /usr/bin/true
      tags: [always]            # runs even when other tags are selected
```

```bash
ansible-playbook site.yml --tags config
ansible-playbook site.yml --skip-tags install
ansible-playbook site.yml --list-tags
```

`always` and `never` are special tag names: `always` runs unless explicitly skipped, `never` runs only when named.

## A complete worked playbook

"Deploy a web server: install, configure from a template, open the firewall, enforce SELinux, and verify it serves a page."

```yaml
---
- name: Deploy and verify a web server
  hosts: webservers
  become: true

  vars:
    web_package: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    web_service: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
    docroot: /var/www/mysite
    http_port: 80

  tasks:
    - name: Install the web server
      ansible.builtin.package:
        name: "{{ web_package }}"
        state: present

    - name: Create the document root
      ansible.builtin.file:
        path: "{{ docroot }}"
        state: directory
        owner: root
        group: root
        mode: '0755'
        setype: httpd_sys_content_t
      when: ansible_os_family == 'RedHat'

    - name: Create the document root (Debian)
      ansible.builtin.file:
        path: "{{ docroot }}"
        state: directory
        mode: '0755'
      when: ansible_os_family == 'Debian'

    - name: Deploy the index page
      ansible.builtin.template:
        src: index.html.j2
        dest: "{{ docroot }}/index.html"
        mode: '0644'

    - name: Deploy the virtual host
      ansible.builtin.template:
        src: vhost.conf.j2
        dest: "/etc/{{ web_package }}/conf.d/mysite.conf"
        mode: '0644'
        validate: "{{ 'httpd -t -f %s' if ansible_os_family == 'RedHat' else omit }}"
      notify: Restart web server

    - name: Open the firewall (RedHat)
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled
      when: ansible_os_family == 'RedHat'

    - name: Open the firewall (Debian)
      community.general.ufw:
        rule: allow
        port: "{{ http_port }}"
        proto: tcp
      when: ansible_os_family == 'Debian'

    - name: Start and enable the service
      ansible.builtin.service:
        name: "{{ web_service }}"
        state: started
        enabled: true

    - name: Verify it serves a page
      ansible.builtin.uri:
        url: "http://{{ ansible_default_ipv4.address }}:{{ http_port }}/"
        status_code: 200
        return_content: true
      register: page
      retries: 5
      delay: 2
      until: page.status == 200

    - name: Report
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} is serving on port {{ http_port }}"

  handlers:
    - name: Restart web server
      ansible.builtin.service:
        name: "{{ web_service }}"
        state: restarted
```

```bash
ansible-playbook web.yml --syntax-check
ansible-playbook web.yml --list-tasks
ansible-playbook web.yml --check --diff
ansible-playbook web.yml
ansible-playbook web.yml            # AGAIN: must report changed=0
```

The `until`/`retries`/`delay` block on the verification task matters: a service that has just started may need a moment, and without the retry the play fails intermittently.

## Exam traps

1. **A handler name that does not match the `notify` string.** Silent failure.
2. **Expecting a handler to run immediately.** It runs at the end.
3. **Expecting a handler to run when the task reported `ok`.** Only `changed` notifies.
4. **Missing `become: true`.**
5. **Tasks in the wrong order** — they run top to bottom.
6. **`changed_when: false` missing** on a read-only `command`, so the run is never idempotent.
7. **Not running the playbook twice.**
8. **Skipping `--syntax-check`.**
9. **Unquoted `mode: 0644`** — YAML reads it as octal-ish and the result surprises you. Quote it.
