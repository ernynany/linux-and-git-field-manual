# Ansible concepts

**RHCE (EX294) is an Ansible exam.** Red Hat's own objective list is almost entirely "understand core components of Ansible", "use roles and Ansible Content Collections", "install and configure an Ansible control node", "run playbooks", "use Ansible modules for system administration tasks". If you know Ansible, you pass.

## How it works

<figure class="diagram"><svg viewBox="0 0 760 340" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;font-family:ui-sans-serif, system-ui, sans-serif"><text x="20" y="24" font-size="14" font-weight="600" fill="var(--dg-ink)">Ansible pushes a module over SSH, runs it, and throws it away</text><g><rect x="20" y="50" width="220" height="104" rx="6" fill="none" stroke="var(--dg-c1)" stroke-width="1.5"></rect><text x="32" y="74" font-size="13" font-weight="600" fill="var(--dg-ink)">Control node</text><text x="32" y="92" font-size="11.5" fill="var(--dg-axis)">ansible, ansible-playbook</text><text x="32" y="108" font-size="11.5" fill="var(--dg-axis)">inventory of hosts</text><text x="32" y="124" font-size="11.5" fill="var(--dg-axis)">playbooks, roles, templates</text><text x="32" y="140" font-size="11.5" fill="var(--dg-axis)">ansible.cfg</text></g><text x="270" y="88" font-size="10.5" text-anchor="middle" fill="var(--dg-axis)">SSH</text><path d="M 246 98 L 288 98" stroke="var(--dg-grid)" stroke-width="1.5"></path><path d="M 288 94 L 296 98 L 288 102 Z" fill="var(--dg-grid)"></path><g><rect x="300" y="50" width="180" height="88" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="312" y="74" font-size="13" font-weight="600" fill="var(--dg-ink)">The module</text><text x="312" y="92" font-size="11.5" fill="var(--dg-axis)">a Python file, copied</text><text x="312" y="108" font-size="11.5" fill="var(--dg-axis)">runs, returns JSON</text><text x="312" y="124" font-size="11.5" fill="var(--dg-axis)">then is deleted</text></g><text x="510" y="88" font-size="10.5" text-anchor="middle" fill="var(--dg-axis)">runs on</text><path d="M 486 98 L 528 98" stroke="var(--dg-grid)" stroke-width="1.5"></path><path d="M 528 94 L 536 98 L 528 102 Z" fill="var(--dg-grid)"></path><g><rect x="540" y="50" width="200" height="88" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="552" y="74" font-size="13" font-weight="600" fill="var(--dg-ink)">Managed node</text><text x="552" y="92" font-size="11.5" fill="var(--dg-axis)">needs sshd and python3</text><text x="552" y="108" font-size="11.5" fill="var(--dg-axis)">no agent, no Ansible</text><text x="552" y="124" font-size="11.5" fill="var(--dg-axis)">a user who can sudo</text></g><text x="20" y="194" font-size="12" font-weight="600" fill="var(--dg-ink)">Every task reports one of four results</text><g><rect x="20" y="201" width="82" height="22" rx="11" fill="none" stroke="var(--dg-grid)"></rect><text x="61" y="216" font-size="11.5" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">ok</text><text x="118" y="216" font-size="11.5" fill="var(--dg-axis)">already in the desired state, so the module did nothing</text></g><g><rect x="20" y="229" width="82" height="22" rx="11" fill="var(--dg-c1)" fill-opacity="0.18" stroke="var(--dg-c1)"></rect><text x="61" y="244" font-size="11.5" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">changed</text><text x="118" y="244" font-size="11.5" fill="var(--dg-axis)">the module altered something on the target, and handlers may fire</text></g><g><rect x="20" y="257" width="82" height="22" rx="11" fill="var(--dg-warn)" fill-opacity="0.15" stroke="var(--dg-warn)"></rect><text x="61" y="272" font-size="11.5" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">failed</text><text x="118" y="272" font-size="11.5" fill="var(--dg-axis)">the task errored, and that host drops out of the rest of the play</text></g><g><rect x="20" y="285" width="82" height="22" rx="11" fill="none" stroke="var(--dg-grid)"></rect><text x="61" y="300" font-size="11.5" text-anchor="middle" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">skipped</text><text x="118" y="300" font-size="11.5" fill="var(--dg-axis)">a when condition was false, so the task never ran</text></g><text x="20" y="330" font-size="11.5" fill="var(--dg-axis)">Run a correct playbook twice and the second run is all ok. That is idempotency, and the RHCE grader tests it.</text></svg></figure>

Ansible is **agentless and push-based**. There is no daemon on the managed hosts. When you run a playbook, the control node:

1. Reads the inventory to work out which hosts the play targets.
2. Opens an SSH connection to each one (in parallel, up to `forks`).
3. Gathers **facts** about the host, unless told not to.
4. For each task, copies a small Python **module** to the target, runs it, and reads back JSON.
5. Deletes the module and moves on.

The only requirements on a managed node are **sshd**, **Python 3** and an account you can escalate from. That is why Ansible can manage a machine you have just built, a network switch, or a container.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **Control node** | where Ansible is installed and runs from — never Windows |
| **Managed node** | a host Ansible configures; needs no Ansible installed |
| **Inventory** | the list of managed hosts, and their groups and variables |
| **Module** | a unit of work: `dnf`, `copy`, `service`, `user` |
| **Collection** | a packaged bundle of modules, roles and plugins |
| **Task** | one invocation of one module |
| **Play** | a set of tasks mapped onto a set of hosts |
| **Playbook** | a YAML file containing one or more plays |
| **Role** | a reusable, structured directory of tasks, files and variables |
| **Handler** | a task that runs only when notified, at the end of the play |
| **Fact** | a piece of information gathered from the target |
| **Idempotency** | running twice leaves the same result as running once |
| **Check mode** | a dry run — report what would change, change nothing |
| **Vault** | encrypted variables and files |
| **Fork** | one of the parallel connections Ansible opens |

## Idempotency — the whole point

```yaml
# NOT idempotent: appends a line every single run
- name: Add a host entry
  ansible.builtin.shell: echo "10.0.0.5 db01" >> /etc/hosts

# Idempotent: the line ends up present exactly once, however often you run it
- name: Add a host entry
  ansible.builtin.lineinfile:
    path: /etc/hosts
    line: "10.0.0.5 db01"
    state: present
```

**A module checks the current state before acting.** `dnf: state=present` installs nothing if the package is already there, and reports `ok` rather than `changed`.

```
PLAY RECAP
web01 : ok=8  changed=5  unreachable=0  failed=0  skipped=1

# run it again:
web01 : ok=8  changed=0  unreachable=0  failed=0  skipped=1
                 ^^^^^^^^^ this is what correctness looks like
```

**`command` and `shell` are not idempotent**, because Ansible cannot know what an arbitrary command does. Every run reports `changed`. Use a real module where one exists; where one does not, add `creates:`, `removes:` or `changed_when:` to tell Ansible how to judge.

```yaml
- name: Initialise the database, once
  ansible.builtin.command: /usr/bin/initdb /var/lib/pgsql/data
  args:
    creates: /var/lib/pgsql/data/PG_VERSION      # skip if this exists

- name: Check a value without ever reporting a change
  ansible.builtin.command: /usr/bin/getenforce
  register: enforce
  changed_when: false
```

## Why YAML, and the three rules that bite

Playbooks are YAML, and almost every beginner error is a YAML error rather than an Ansible one.

```yaml
---                           # optional document start
- name: A play
  hosts: webservers
  become: true
  tasks:
    - name: A task
      ansible.builtin.dnf:
        name: httpd
        state: present
```

1. **Spaces only — never tabs.** YAML rejects a tab character outright.
2. **Indentation is structure.** Two spaces per level, consistently. A list item's `-` counts as part of the indentation.
3. **Some strings need quoting:** anything starting with `{{`, anything containing ` :  ` , and the bare words `yes`, `no`, `on`, `off`, `true`, `false` when you mean them literally.

```yaml
# Quoting cases that catch people
msg: "{{ ansible_hostname }}"          # MUST be quoted - starts with {
port: "8080"                           # a string
port: 8080                             # an integer
version: "1.10"                        # 1.10 unquoted is the float 1.1
enabled: true                          # boolean
answer: "no"                           # the STRING no, not false
title: "Error: something failed"        # contains ': ', must be quoted
```

```bash
# Validate YAML before you run anything
ansible-playbook --syntax-check site.yml
yamllint site.yml
python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' site.yml
```

## Ansible versus a shell script

|  | Shell script | Ansible |
| --- | --- | --- |
| Model | imperative: do these steps | declarative: be in this state |
| Running twice | does it twice | changes nothing the second time |
| Target | one machine | hundreds, in parallel |
| Error handling | you write it | built in, per host |
| Dry run | you build it | `--check` |
| Reporting | you write it | a recap per host |
| Prerequisites | a shell | SSH + Python on the target |
| Right for | glue, one-offs, cron jobs | configuration, deployment, fleets |

## Ansible, AWX and Automation Platform

| Name | What it is |
| --- | --- |
| **`ansible-core`** | the engine and the `ansible.builtin` modules — **what RHCE tests** |
| **`ansible` (the package)** | `ansible-core` plus a large bundle of collections |
| **AWX** | the upstream web UI, API and scheduler |
| **Ansible Automation Platform** | Red Hat's supported product built on AWX |
| **Ansible Galaxy** | the public repository of roles and collections |

RHCE is tested on the command line against `ansible-core`. You do not need AWX.

## What you will actually be asked to do

The EX294 objectives, translated into the tasks they imply:

| Objective | In practice |
| --- | --- |
| Install and configure a control node | `dnf install ansible-core`, write `ansible.cfg`, build a static inventory |
| Configure managed nodes | SSH keys, a sudo user, `ansible_python_interpreter` where needed |
| Run ad-hoc commands | `ansible all -m ping`, `-m dnf -a "name=x state=latest"` |
| Write playbooks | plays, tasks, handlers, variables, loops, conditionals |
| Use variables and facts | `vars`, `vars_files`, `group_vars`, `host_vars`, `setup`, `register` |
| Use templates | Jinja2 `template:` with conditionals and loops |
| Work with roles | `ansible-galaxy init`, `roles:`, `include_role` |
| Use collections | `ansible-galaxy collection install`, FQCNs |
| Manage secrets | `ansible-vault` for files and strings |
| System administration modules | users, storage, networking, services, scheduling, SELinux, firewall |

## Exam traps

1. **Tabs in YAML.**
2. **Unquoted `{{ }}`** at the start of a value.
3. **Using `shell` or `command`** where a module exists — it fails the idempotency check.
4. **Forgetting `become: true`** for a task that needs root.
5. **Not running the playbook twice** to confirm the second run reports `changed=0`.
6. **Confusing `ansible-core` with the `ansible` bundle** and expecting non-builtin modules to exist.
7. **Skipping `--syntax-check`.**
