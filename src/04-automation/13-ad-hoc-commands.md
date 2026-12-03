# Ad-hoc commands

An ad-hoc command runs **one module against a set of hosts** without writing a playbook. They are for things you do once: checking something, a quick fix, an emergency.

## The shape

```bash
ansible <pattern> -m <module> -a "<arguments>" [options]
```

```bash
ansible all -m ping
ansible webservers -m ansible.builtin.dnf -a "name=httpd state=present" --become
ansible db01 -m ansible.builtin.service -a "name=postgresql state=restarted" -b
```

| Option | Meaning |
| --- | --- |
| `-m MODULE` | which module; defaults to `command` |
| `-a "ARGS"` | the module's arguments, `key=value` |
| **`-b` / `--become`** | **escalate to root** |
| `--become-user=NAME` | escalate to someone else |
| `-K` / `--ask-become-pass` | prompt for the sudo password |
| `-i FILE` | inventory, if not in `ansible.cfg` |
| `-u USER` | the remote user |
| `-l SUBSET` | limit further |
| `-f N` | forks (parallelism) |
| **`-C` / `--check`** | **dry run** |
| `-D` / `--diff` | show what would change in files |
| `-o` | one line per host — good for greppable output |
| `-v`, `-vvv`, `-vvvv` | verbosity |

**`-m command` is the default**, so `ansible all -a "uptime"` works. It is also the one module you should mostly avoid.

## The checks you will run constantly

```bash
ansible all -m ping                              # SSH + Python work?
ansible all -m ansible.builtin.setup             # ALL facts (long)
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"
ansible all -a "uptime" -o
ansible all -a "df -h /" -o
ansible all -m ansible.builtin.command -a "hostnamectl" --become
```

**`ping` is not ICMP.** The Ansible `ping` module connects over SSH, runs a tiny Python module and gets `pong` back — it tests the entire chain including Python, which is exactly what you want to verify first.

## `command` versus `shell` versus `raw`

| Module | Runs via a shell? | Use when |
| --- | --- | --- |
| **`command`** | **no** | **the default and the safer choice** |
| `shell` | yes | you need `\|`, `>`, `&&`, `*`, `$VAR` |
| `raw` | no module, straight SSH | the target has **no Python** yet |
| `script` | copies and runs a local script | a local script on a remote host |

```bash
ansible all -m ansible.builtin.command -a "ls /etc"
ansible all -m ansible.builtin.shell -a "ls /etc | wc -l"       # pipe NEEDS shell
ansible all -m ansible.builtin.raw -a "dnf install -y python3"  # bootstrap
ansible all -m ansible.builtin.script -a "/local/path/check.sh"
```

**`command` does not understand shell syntax.** `ansible all -a "echo $HOME > /tmp/x"` writes the literal characters `>` and `/tmp/x` as arguments to `echo`. Use `shell` when you need a shell, and a real module when you can.

## Common modules as ad-hoc commands

```bash
# --- Packages ---
ansible all -m ansible.builtin.dnf -a "name=vim state=present" -b
ansible all -m ansible.builtin.dnf -a "name=* state=latest" -b        # update all
ansible all -m ansible.builtin.apt -a "name=vim state=present update_cache=yes" -b
ansible all -m ansible.builtin.package -a "name=vim state=present" -b  # distro-agnostic

# --- Services ---
ansible web -m ansible.builtin.service -a "name=httpd state=started enabled=yes" -b
ansible web -m ansible.builtin.systemd -a "name=httpd state=reloaded daemon_reload=yes" -b

# --- Users and groups ---
ansible all -m ansible.builtin.user -a "name=alice state=present groups=wheel append=yes" -b
ansible all -m ansible.builtin.group -a "name=developers state=present" -b
ansible all -m ansible.builtin.user -a "name=bob state=absent remove=yes" -b

# --- Files ---
ansible all -m ansible.builtin.copy -a "src=/local/motd dest=/etc/motd mode=0644" -b
ansible all -m ansible.builtin.file -a "path=/opt/app state=directory owner=app mode=0755" -b
ansible all -m ansible.builtin.file -a "path=/tmp/old state=absent" -b
ansible all -m ansible.builtin.fetch -a "src=/var/log/messages dest=/tmp/logs/"
ansible all -m ansible.builtin.lineinfile \
  -a "path=/etc/hosts line='10.0.0.5 db01' state=present" -b

# --- Firewall and SELinux (RHEL) ---
ansible web -m ansible.posix.firewalld -a "service=http permanent=yes state=enabled immediate=yes" -b
ansible all -m ansible.posix.seboolean -a "name=httpd_can_network_connect state=yes persistent=yes" -b

# --- System ---
ansible all -m ansible.builtin.reboot -a "reboot_timeout=300" -b
ansible all -m ansible.builtin.hostname -a "name=web01" -b
ansible all -m ansible.posix.sysctl -a "name=net.ipv4.ip_forward value=1 sysctl_set=yes reload=yes" -b
ansible all -m ansible.builtin.cron -a "name='backup' hour=2 minute=0 job='/usr/local/bin/backup.sh'" -b
ansible all -m ansible.builtin.git -a "repo=https://github.com/x/y dest=/opt/y version=main"
```

**`-b` on every task that needs root.** Forgetting it is the most common ad-hoc error, and the message (`Permission denied`) does not say "you forgot become".

## Dry runs and diffs

```bash
ansible all -m ansible.builtin.copy -a "src=motd dest=/etc/motd" -b --check --diff
#   --- before: /etc/motd
#   +++ after: /etc/motd
#   @@ -1 +1 @@
#   -old message
#   +new message
#   changed: [web01]
```

**`--check --diff` together is the safest habit you can build.** It shows exactly what would change, on every host, without changing anything. Not every module supports check mode — `command` and `shell` simply skip.

## Reading the output

```bash
ansible all -m ansible.builtin.command -a "uptime"
#   web01 | CHANGED | rc=0 >>
#    14:23:11 up 12 days,  3:41,  1 user,  load average: 0.08, 0.12, 0.09
#   db01 | UNREACHABLE! => {
#       "msg": "Failed to connect to the host via ssh: ..."
#   }
```

| Result | Means |
| --- | --- |
| `SUCCESS` | ran, nothing changed |
| `CHANGED` | ran, something changed (always, for `command`) |
| `FAILED!` | the module returned an error |
| `UNREACHABLE!` | **could not connect at all** — SSH, not Ansible |
| `SKIPPED` | a condition excluded it |

**`UNREACHABLE` is an SSH problem, not an Ansible problem.** Debug it with `ssh -v`, not `-vvvv`.

```bash
ansible all -a "uptime" -o                       # one line per host
ansible all -a "rpm -q httpd" -o | grep -v "not installed"
ansible all -m setup -a "filter=ansible_memtotal_mb" -o
```

## Finding modules and their arguments

```bash
ansible-doc -l                                   # every available module
ansible-doc -l | grep -i firewall
ansible-doc ansible.builtin.user                 # full documentation
ansible-doc -s ansible.builtin.user              # a copy-paste YAML snippet
ansible-doc -t module ansible.posix.firewalld
ansible-doc -t lookup -l                         # lookup plugins
ansible-galaxy collection list                   # installed collections
```

**`ansible-doc -s <module>` is the one to memorise for the exam.** It prints a ready-made YAML task with every option commented, which is faster and more reliable than remembering parameter names.

```bash
ansible-doc -s ansible.builtin.user
# - name: Manage user accounts
#   user:
#       append:                # If yes, add the user to the groups specified...
#       comment:               # Optionally sets the description...
#       groups:                # A list of supplementary groups...
#       name:                  # Name of the user to create...
#       state:                 # Whether the account should exist or not
```

**The documentation is installed locally.** There is no internet in the exam, and `ansible-doc` is all you need.

## Fully qualified collection names

Since Ansible 2.10, modules live in collections and have a three-part name.

```bash
ansible.builtin.dnf        # built into ansible-core
ansible.posix.firewalld    # the ansible.posix collection
community.general.ufw      # the community.general collection
containers.podman.podman_container
```

Short names (`dnf`, `copy`, `service`) still work for `ansible.builtin` modules, but **write the FQCN**: it is unambiguous, it is what the documentation uses, and a short name can collide once you install collections.

```bash
ansible-galaxy collection list
ansible-galaxy collection install ansible.posix
ansible-doc ansible.posix.firewalld
```

## When to stop using ad-hoc commands

| Use ad-hoc for | Use a playbook for |
| --- | --- |
| checking something | anything repeatable |
| a one-off emergency fix | anything you will do again |
| exploring facts | anything with more than one step |
| bootstrapping a host | anything that needs handlers or order |

**If you type the same ad-hoc command twice, write a playbook.**

## A complete worked sequence

"Across all web servers: install nginx, start and enable it, open the firewall, and confirm."

```bash
# 1. Can we reach them at all?
ansible webservers -m ansible.builtin.ping

# 2. What are we dealing with?
ansible webservers -m ansible.builtin.setup \
  -a "filter=ansible_distribution*" -o

# 3. Dry run first
ansible webservers -m ansible.builtin.dnf \
  -a "name=nginx state=present" -b --check

# 4. Do it
ansible webservers -m ansible.builtin.dnf -a "name=nginx state=present" -b
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=started enabled=yes" -b
ansible webservers -m ansible.posix.firewalld \
  -a "service=http permanent=yes immediate=yes state=enabled" -b

# 5. Verify - from Ansible's point of view and the network's
ansible webservers -m ansible.builtin.systemd -a "name=nginx" -b \
  | grep -E 'ActiveState|UnitFileState'
ansible webservers -m ansible.builtin.uri -a "url=http://localhost/ status_code=200"

# 6. Run step 4 again - everything should report SUCCESS, not CHANGED
ansible webservers -m ansible.builtin.dnf -a "name=nginx state=present" -b
#   web01 | SUCCESS => { "changed": false, "msg": "Nothing to do" }
```

Step 6 is the habit to build: **re-run and confirm nothing changes.** That is the same check the RHCE grader performs on your playbooks.

## Exam traps

1. **Forgetting `-b`** for anything needing root.
2. **Using `command` where a shell feature is needed**, or `shell` where a module exists.
3. **Wrong argument syntax** — it is `key=value`, space separated, inside one `-a "..."`.
4. **Expecting `ping` to be ICMP.**
5. **Not using `ansible-doc -s`** and guessing parameter names.
6. **Treating `UNREACHABLE` as an Ansible bug** rather than an SSH problem.
7. **Omitting the collection name** for a non-builtin module.
8. **Skipping `--check --diff`** on anything destructive.
