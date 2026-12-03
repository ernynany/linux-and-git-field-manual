# Variables, facts and registered results

## Defining variables

```yaml
# In a play
- hosts: webservers
  vars:
    http_port: 80
    app_name: myapp
    packages: [httpd, mod_ssl, php]
    config:
      host: localhost
      port: 5432

# From files
- hosts: webservers
  vars_files:
    - vars/common.yml
    - "vars/{{ ansible_os_family }}.yml"

# Per task
    - name: Install
      ansible.builtin.dnf:
        name: "{{ pkg }}"
      vars:
        pkg: httpd
```

```bash
# From the command line - the HIGHEST precedence
ansible-playbook site.yml -e "http_port=8080"
ansible-playbook site.yml -e '{"packages": ["httpd","php"]}'
ansible-playbook site.yml -e "@extra_vars.yml"
```

## Precedence

Twenty-two levels exist; these are the ones that decide real arguments. **Later wins.**

|  | Source |
| --- | --- |
| low | role defaults (`roles/x/defaults/main.yml`) |
|  | inventory file vars |
|  | `group_vars/all` |
|  | `group_vars/<group>` |
|  | `host_vars/<host>` |
|  | host facts |
|  | play `vars` |
|  | `vars_files` |
|  | task `vars` |
|  | role vars (`roles/x/vars/main.yml`) |
|  | `include_vars` |
|  | `set_fact` / `register` |
| **high** | **`-e` on the command line — beats everything** |

**The two to remember:** `roles/x/defaults/main.yml` is the **weakest** (so it is where role defaults belong, meant to be overridden), and `roles/x/vars/main.yml` is **strong** (so put things there only when they must not be overridden). `-e` always wins.

```bash
ansible-inventory --host web01            # what web01 resolves to
ansible webservers -m ansible.builtin.debug -a "var=http_port"
```

## Using variables

```yaml
    - name: Simple substitution
      ansible.builtin.debug:
        msg: "Port is {{ http_port }}"

    - name: A whole value - MUST be quoted
      ansible.builtin.dnf:
        name: "{{ package_name }}"

    - name: Nested data
      ansible.builtin.debug:
        msg: "{{ config.host }}:{{ config.port }}"

    - name: List element
      ansible.builtin.debug:
        msg: "{{ packages[0] }}"

    - name: A default if undefined
      ansible.builtin.debug:
        msg: "{{ custom_port | default(8080) }}"

    - name: Fail loudly if undefined
      ansible.builtin.debug:
        msg: "{{ required_value | mandatory }}"

    - name: Omit a parameter entirely when a variable is unset
      ansible.builtin.file:
        path: /opt/app
        state: directory
        owner: "{{ app_owner | default(omit) }}"
```

**`| default(omit)` is the idiomatic way to make a parameter optional.** Without it, an undefined variable becomes an empty string, which is not the same as "do not set this".

**A value starting with `{{` must be quoted**, because YAML reads a leading `{` as the start of a dictionary:

```yaml
name: {{ pkg }}          # YAML ERROR
name: "{{ pkg }}"        # correct
msg: "the port is {{ p }}"   # fine either way, but quote it anyway
```

## Facts

Facts are gathered automatically at the start of each play by the `setup` module.

```bash
ansible web01 -m ansible.builtin.setup                 # all of them
ansible web01 -m ansible.builtin.setup -a "filter=ansible_distribution*"
ansible web01 -m ansible.builtin.setup -a "filter=ansible_mem*"
ansible web01 -m ansible.builtin.setup | less
```

| Fact | Holds |
| --- | --- |
| `ansible_hostname` | short hostname |
| `ansible_fqdn` | fully qualified name |
| **`ansible_distribution`** | `RedHat`, `Ubuntu`, `Debian`, `Fedora` |
| `ansible_distribution_version` | `9.4` |
| `ansible_distribution_major_version` | `9` |
| **`ansible_os_family`** | **`RedHat` or `Debian` — the one to branch on** |
| `ansible_kernel` | kernel release |
| `ansible_architecture` | `x86_64` |
| `ansible_processor_vcpus` | CPU count |
| `ansible_memtotal_mb` | RAM in MB |
| `ansible_default_ipv4.address` | the primary IP |
| `ansible_default_ipv4.gateway` | default gateway |
| `ansible_interfaces` | a list of interface names |
| `ansible_eth0.ipv4.address` | a specific interface |
| `ansible_mounts` | a list of mounted filesystems |
| `ansible_devices` | block devices |
| `ansible_service_mgr` | `systemd` |
| `ansible_pkg_mgr` | `dnf`, `apt` |
| `ansible_selinux.status` | `enabled` / `disabled` |
| `ansible_date_time.date` | the target's date |
| `ansible_user_id` | the connecting user |

```yaml
    - name: Branch on the distribution family
      ansible.builtin.package:
        name: "{{ 'httpd' if ansible_os_family == 'RedHat' else 'apache2' }}"
        state: present

    - name: Show a few facts
      ansible.builtin.debug:
        msg: >-
          {{ ansible_fqdn }} runs {{ ansible_distribution }}
          {{ ansible_distribution_version }} on {{ ansible_architecture }}
          with {{ ansible_processor_vcpus }} CPUs and {{ ansible_memtotal_mb }} MB RAM
```

**Branch on `ansible_os_family`, not `ansible_distribution`.** `RedHat` covers RHEL, CentOS, Rocky and Alma in one test; checking `ansible_distribution` means listing them all.

```yaml
# Turn fact gathering off when you do not need it - it is the slowest part of a play
- hosts: all
  gather_facts: false

# Or gather only what you need
- hosts: all
  gather_facts: true
  gather_subset:
    - '!all'
    - 'network'
```

## Custom facts

Files in `/etc/ansible/facts.d/` on the **managed node** become `ansible_local`.

```ini
# /etc/ansible/facts.d/app.fact  on the managed node
[general]
version = 2.1.0
environment = production
```

```yaml
    - name: Use a local fact
      ansible.builtin.debug:
        msg: "App version {{ ansible_local.app.general.version }}"
```

An executable `.fact` file that prints JSON works too — that is how you expose anything dynamic.

## `set_fact`

```yaml
    - name: Compute something
      ansible.builtin.set_fact:
        full_name: "{{ app_name }}-{{ app_version }}"
        install_dir: "/opt/{{ app_name }}"
        is_rhel: "{{ ansible_os_family == 'RedHat' }}"

    - name: Build a list across tasks
      ansible.builtin.set_fact:
        found: "{{ found | default([]) + [item] }}"
      loop: "{{ candidates }}"

    - name: Set once per play run, cached across plays
      ansible.builtin.set_fact:
        deploy_id: "{{ ansible_date_time.epoch }}"
        cacheable: true
```

`set_fact` variables are **per host** and persist for the rest of the run.

## `register`

```yaml
    - name: Run something and keep the result
      ansible.builtin.command: /usr/bin/getenforce
      register: selinux_state
      changed_when: false

    - name: Use it
      ansible.builtin.debug:
        msg: "SELinux is {{ selinux_state.stdout }}"

    - name: Act on it
      ansible.builtin.debug:
        msg: "Enforcing"
      when: selinux_state.stdout == "Enforcing"
```

| Key | Holds |
| --- | --- |
| `.stdout` | standard output, as one string |
| `.stdout_lines` | the same, as a **list** |
| `.stderr` / `.stderr_lines` | standard error |
| `.rc` | the exit code |
| `.changed` | did it change anything |
| `.failed` | did it fail |
| `.skipped` | was it skipped |
| `.results` | **a list of results, one per loop iteration** |
| `.msg` | the module's message |

```yaml
    - name: Inspect the whole structure when unsure
      ansible.builtin.debug:
        var: selinux_state

    - name: Iterate a registered loop result
      ansible.builtin.debug:
        msg: "{{ item.item }} -> rc={{ item.rc }}"
      loop: "{{ check_result.results }}"
```

**`debug: var=myresult` prints the entire structure.** When you do not know which key holds what you want, this is the answer — run it once, read the JSON, then write the real expression.

```yaml
    - name: Retry until something comes up
      ansible.builtin.uri:
        url: http://localhost:8080/health
        status_code: 200
      register: health
      until: health.status == 200
      retries: 10
      delay: 3
```

## Magic variables

Always available, never gathered.

| Variable | Holds |
| --- | --- |
| **`inventory_hostname`** | **this host's name as the inventory spells it** |
| `inventory_hostname_short` | up to the first dot |
| `ansible_play_hosts` | hosts still active in this play |
| `ansible_play_batch` | hosts in the current `serial` batch |
| `groups` | a dict of every group and its hosts |
| `group_names` | the groups **this** host belongs to |
| `hostvars` | **every host's variables and facts** |
| `ansible_playbook_python` | the control node's Python |
| `playbook_dir`, `role_path` | paths |
| `ansible_check_mode` | true during `--check` |

```yaml
    - name: Reach another host's facts
      ansible.builtin.debug:
        msg: "db01's IP is {{ hostvars['db01'].ansible_default_ipv4.address }}"

    - name: Build a config listing every web server
      ansible.builtin.template:
        src: haproxy.cfg.j2
        dest: /etc/haproxy/haproxy.cfg
      vars:
        backends: "{{ groups['webservers'] }}"

    - name: Is this host a database server?
      ansible.builtin.debug:
        msg: "yes"
      when: "'dbservers' in group_names"
```

**`hostvars` is how one host's play uses another host's facts.** A load balancer's config needs the web servers' IP addresses, and this is how it gets them — provided those hosts were in a play that gathered facts.

## Filters

Jinja2 filters transform values. These are the ones that come up.

```yaml
{{ var | default('fallback') }}
{{ var | default(omit) }}
{{ var | mandatory }}
{{ list | length }}
{{ list | join(',') }}
{{ list | first }} {{ list | last }}
{{ list | unique | sort }}
{{ list | select('match', '^web') | list }}
{{ list | map(attribute='name') | list }}
{{ dict | dict2items }}
{{ string | upper }} {{ string | lower }}
{{ string | replace('a','b') }}
{{ string | regex_replace('^v', '') }}
{{ string | trim }}
{{ path | basename }} {{ path | dirname }}
{{ number | int }} {{ number | float }}
{{ bytes | human_readable }}
{{ data | to_json }} {{ data | to_nice_yaml }}
{{ json_string | from_json }}
{{ password | password_hash('sha512') }}
{{ text | b64encode }} {{ text | b64decode }}
{{ ipaddr('address') }}
```

```yaml
    - name: Create a user with a hashed password
      ansible.builtin.user:
        name: alice
        password: "{{ 'secret123' | password_hash('sha512') }}"
```

**`password_hash('sha512')` is the only correct way to set a password with the `user` module.** Passing a plain string sets the literal text as the hash, and the account cannot be logged into.

Note that `password_hash` generates a new random salt each run, which makes the task report `changed` every time. Pin the salt for idempotency:

```yaml
        password: "{{ 'secret123' | password_hash('sha512', 'mysalt') }}"
```

## Debugging variables

```yaml
    - name: Everything this host knows
      ansible.builtin.debug:
        var: hostvars[inventory_hostname]

    - name: One variable
      ansible.builtin.debug:
        var: http_port

    - name: Only when verbose
      ansible.builtin.debug:
        msg: "detail"
        verbosity: 2          # shows only with -vv
```

```bash
ansible web01 -m ansible.builtin.setup | less
ansible-inventory --host web01
ansible-playbook site.yml -e "http_port=9999" --check
```

## Exam traps

1. **An unquoted `{{ }}` at the start of a value.**
2. **Expecting `group_vars` to beat `-e`.** Nothing beats `-e`.
3. **Putting must-not-be-overridden values in `defaults/`** instead of `vars/`.
4. **Using `ansible_distribution` where `ansible_os_family` is simpler.**
5. **`gather_facts: false`** and then using a fact.
6. **A plain-text password** in the `user` module instead of `password_hash`.
7. **Forgetting `changed_when: false`** on a registered read-only command.
8. **Not inspecting with `debug: var=`** before guessing a key name.
9. **Using `hostvars['other']` for a host that was never in a play**, so it has no facts.
