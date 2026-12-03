# Conditionals, loops and templates

## `when`

```yaml
    - name: RedHat only
      ansible.builtin.dnf:
        name: httpd
        state: present
      when: ansible_os_family == "RedHat"

    - name: Several conditions, ALL must hold
      ansible.builtin.debug:
        msg: "big RHEL 9 box"
      when:
        - ansible_os_family == "RedHat"
        - ansible_distribution_major_version == "9"
        - ansible_memtotal_mb > 4096

    - name: OR, written inline
      ansible.builtin.debug:
        msg: "RedHat or Debian"
      when: ansible_os_family == "RedHat" or ansible_os_family == "Debian"

    - name: Based on a registered result
      ansible.builtin.service:
        name: httpd
        state: restarted
      when: config_changed.changed

    - name: Only if a variable is defined
      ansible.builtin.debug:
        msg: "{{ custom }}"
      when: custom is defined

    - name: Only in a group
      ansible.builtin.debug:
        msg: "a database host"
      when: "'dbservers' in group_names"

    - name: Only when a file exists
      ansible.builtin.command: /opt/app/migrate.sh
      when: migrate_script.stat.exists
```

**A `when:` list is an AND.** For OR you must write it on one line with `or`.

**No `{{ }}` inside `when:`.** The whole value is already a Jinja expression; writing `when: "{{ x == 1 }}"` works but produces a deprecation warning and surprising behaviour with booleans. Write `when: x == 1`.

| Test | Meaning |
| --- | --- |
| `is defined` / `is undefined` | the variable exists |
| `is none` | it is `None` |
| `is truthy` / `is falsy` | general truthiness |
| `is match('^web')` | regex from the start |
| `is search('web')` | regex anywhere |
| `in` / `not in` | membership |
| `is file` / `is directory` | path tests (on the **control node**) |

```yaml
    - name: Skip in check mode
      ansible.builtin.command: /usr/bin/destructive
      when: not ansible_check_mode
```

## Loops

```yaml
    - name: A simple list
      ansible.builtin.dnf:
        name: "{{ item }}"
        state: present
      loop:
        - httpd
        - php
        - mariadb-server

    - name: Better - most package modules take a list directly
      ansible.builtin.dnf:
        name:
          - httpd
          - php
          - mariadb-server
        state: present
```

**Pass a list to the module rather than looping where the module accepts one.** `dnf` with a list runs one transaction; a loop runs one transaction per package and is many times slower.

```yaml
    - name: A list of dictionaries
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        state: present
      loop:
        - { name: alice, groups: wheel }
        - { name: bob,   groups: developers }

    - name: Loop over a variable
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
      loop: "{{ app_directories }}"

    - name: Loop over a dictionary
      ansible.builtin.debug:
        msg: "{{ item.key }} = {{ item.value }}"
      loop: "{{ config | dict2items }}"

    - name: Loop over a group
      ansible.builtin.debug:
        msg: "{{ hostvars[item].ansible_default_ipv4.address }}"
      loop: "{{ groups['webservers'] }}"

    - name: Loop over command output
      ansible.builtin.file:
        path: "/var/log/{{ item }}"
        state: absent
      loop: "{{ old_logs.stdout_lines }}"

    - name: Nested loops
      ansible.builtin.debug:
        msg: "{{ item.0 }} - {{ item.1 }}"
      loop: "{{ ['a','b'] | product(['1','2']) | list }}"

    - name: Loop over files on the control node
      ansible.builtin.copy:
        src: "{{ item }}"
        dest: /etc/app/
      with_fileglob: "files/conf.d/*.conf"
```

```yaml
    - name: Control the loop
      ansible.builtin.debug:
        msg: "{{ item.name }}"
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"      # show only this in the output, not the whole dict
        index_var: idx
        pause: 1
```

**`loop_control: label:` makes the output readable.** Without it, a loop over dictionaries prints the entire structure on every iteration.

`loop` replaces the older `with_items`, `with_dict`, `with_nested` and friends. **Use `loop`**; `with_*` still works but is legacy. The exception is `with_fileglob`, `with_first_found` and other genuinely different lookups, which have no `loop` equivalent beyond `loop: "{{ query('fileglob', ...) }}"`.

```yaml
    - name: Retry until successful
      ansible.builtin.uri:
        url: http://localhost:8080/
      register: r
      until: r.status == 200
      retries: 10
      delay: 5
```

## Jinja2 templates

The `template` module renders a `.j2` file on the control node and copies the result to the target.

```yaml
    - name: Deploy the configuration
      ansible.builtin.template:
        src: app.conf.j2            # relative to templates/ in a role
        dest: /etc/app/app.conf
        owner: root
        group: root
        mode: '0644'
        backup: true                # keep the previous version
        validate: '/usr/sbin/app -t -c %s'
      notify: Restart app
```

**`validate:` is the single most valuable option on `template` and `copy`.** Ansible renders to a temporary file, runs your validation command on it, and only installs it if the command succeeds. A bad config can never reach `/etc`.

| Validate for | Command |
| --- | --- |
| nginx | `nginx -t -c %s` |
| Apache | `httpd -t -f %s` |
| sshd | `/usr/sbin/sshd -t -f %s` |
| sudoers | `/usr/sbin/visudo -cf %s` |
| nftables | `nft -c -f %s` |
| systemd unit | `systemd-analyze verify %s` |

## Template syntax

```jinja
{# A comment - does not appear in the output #}

# {{ ansible_managed }}
# Generated for {{ inventory_hostname }} on {{ ansible_date_time.date }}
# DO NOT EDIT BY HAND

Listen {{ http_port }}
ServerName {{ ansible_fqdn }}
ServerAdmin {{ admin_email | default('root@localhost') }}

{% if ssl_enabled %}
SSLEngine on
SSLCertificateFile {{ ssl_cert_path }}
{% else %}
# TLS is disabled on this host
{% endif %}

{% for backend in groups['appservers'] %}
BalancerMember http://{{ hostvars[backend].ansible_default_ipv4.address }}:8080
{% endfor %}

{% for name, value in settings.items() %}
{{ name }} = {{ value }}
{% endfor %}

Workers {{ (ansible_processor_vcpus * 2) | int }}
MaxMemory {{ (ansible_memtotal_mb * 0.8) | int }}M
```

| Delimiter | Purpose |
| --- | --- |
| `{{ ... }}` | **output** an expression |
| `{% ... %}` | a **statement**: `if`, `for`, `set` |
| `{# ... #}` | a comment |
| `{%- ... -%}` | strip surrounding whitespace |

**`{{ ansible_managed }}` at the top of every template.** It renders a line saying the file is managed by Ansible, which stops someone editing it by hand and losing their work at the next run.

```jinja
{# Whitespace control: without the minus signs, each {% %} leaves a blank line #}
{% for host in groups['web'] -%}
server {{ host }};
{% endfor -%}

{# Loop variables #}
{% for item in items %}
{{ loop.index }}. {{ item }}{% if not loop.last %},{% endif %}
{% endfor %}

{# Set a variable inside the template #}
{% set total = (cpus * 2) + 1 %}
workers = {{ total }}

{# Filters work the same as in playbooks #}
{{ packages | join(' ') }}
{{ hostname | upper }}
{{ data | to_nice_json }}
```

| Loop variable | Holds |
| --- | --- |
| `loop.index` | 1-based counter |
| `loop.index0` | 0-based |
| `loop.first` / `loop.last` | boolean |
| `loop.length` | total iterations |
| `loop.revindex` | countdown |

## A complete worked template

```jinja
{# templates/nginx-lb.conf.j2 #}
# {{ ansible_managed }}
# Load balancer configuration for {{ inventory_hostname }}

upstream backend {
    {{ lb_method | default('least_conn') }};
{% for host in groups['webservers'] %}
{%   set addr = hostvars[host].ansible_default_ipv4.address | default(host) %}
    server {{ addr }}:{{ backend_port | default(8080) }} max_fails=3 fail_timeout=30s;
{% endfor %}
{% if enable_backup_pool | default(false) %}
{%   for host in groups['backup_web'] | default([]) %}
    server {{ hostvars[host].ansible_default_ipv4.address }}:8080 backup;
{%   endfor %}
{% endif %}
}

server {
    listen {{ listen_port | default(80) }};
    server_name {{ server_names | join(' ') }};

{% if ssl_enabled | default(false) %}
    listen 443 ssl;
    ssl_certificate     {{ ssl_cert }};
    ssl_certificate_key {{ ssl_key }};
    ssl_protocols       TLSv1.2 TLSv1.3;
{% endif %}

    location / {
        proxy_pass http://backend;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

{% for path, root in static_locations | default({}) | dictsort %}
    location {{ path }} {
        alias {{ root }};
        expires 7d;
    }
{% endfor %}
}
```

```yaml
    - name: Deploy the load balancer config
      ansible.builtin.template:
        src: nginx-lb.conf.j2
        dest: /etc/nginx/conf.d/lb.conf
        mode: '0644'
        validate: 'nginx -t -c %s'
      notify: Reload nginx
```

**Note `$host` and `$remote_addr` pass through untouched.** Jinja only interprets `{{ }}` and `{% %}`, so nginx's own `$variables` are safe. Where a template genuinely needs literal braces, wrap them:

```jinja
{% raw %}
{{ this stays literal }}
{% endraw %}
```

## Testing templates

```bash
ansible-playbook site.yml --check --diff
#   shows the rendered difference without writing anything

# Render one template and look at it
ansible web01 -m ansible.builtin.template \
  -a "src=app.conf.j2 dest=/tmp/rendered.conf" --check --diff

# Or in a throwaway playbook, to stdout
- hosts: web01
  tasks:
    - ansible.builtin.debug:
        msg: "{{ lookup('template', 'app.conf.j2') }}"
```

`lookup('template', ...)` renders on the control node and returns the text — the fastest way to see what a template produces without touching a managed host.

## Exam traps

1. **`{{ }}` inside `when:`.** Leave it out.
2. **Expecting a `when:` list to be an OR.** It is an AND.
3. **Looping a package module** instead of passing it a list.
4. **No `validate:`** on a config file that can break a service.
5. **Missing `{% endif %}` or `{% endfor %}`** — Jinja's error message points at the end of the file, not the mistake.
6. **Forgetting that templates live in `templates/`** and `copy` sources in `files/`.
7. **`loop` and `when` together** — `when` is evaluated per iteration, which is usually what you want but surprises people.
8. **No `loop_control: label:`**, producing unreadable output.
9. **Using `template` for a file with no variables.** `copy` is correct there.
