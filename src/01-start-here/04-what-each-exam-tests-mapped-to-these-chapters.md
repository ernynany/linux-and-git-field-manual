# What each exam tests, mapped to these chapters

All three exams are **performance-based**: you are given a live system and tasks, not multiple-choice questions. Nothing is marked on how you did it — only on whether the end state is correct after a reboot. That single fact should shape how you practise.

| Exam | Code | Vendor | Length | Pass mark | Distribution |
| --- | --- | --- | --- | --- | --- |
| LFCS | — | Linux Foundation | 2 hours | 67% | your choice of Ubuntu LTS or CentOS Stream / Rocky |
| RHCSA | [EX200](https://www.redhat.com/training/courses/ex200/examobjective) | Red Hat | 3 hours | 210 of 300 (70%) | RHEL 9 or 10 |
| RHCE | [EX294](https://www.redhat.com/en/services/training/ex294-red-hat-certified-engineer-rhce-exam-red-hat-enterprise-linux-9) | Red Hat | 4 hours | 210 of 300 (70%) | RHEL 9, Ansible-centred |

Confirm length and price when you book — both vendors adjust them. RHCE requires a current RHCSA.

## LFCS domains and their weights

| Domain | Weight | Chapters that cover it |
| --- | --- | --- |
| Operations Deployment | 25% | Boot & systemd, Software, Containers & VMs |
| Networking | 25% | Networking |
| Essential Commands | 20% | Essential commands, Text processing |
| Storage | 20% | Storage |
| Users and Groups | 10% | Users & groups |

Half the exam is Operations Deployment plus Networking, so those two chapters deserve half your preparation time. Users and Groups is only 10% but is the cheapest 10% on the paper — the commands are few and the tasks are unambiguous. Bank it.

## RHCSA (EX200) objectives mapped

Red Hat publishes these as ten headings. The mapping below is exact, and the right-hand column is where to read.

| Red Hat heading | What it asks for | Read |
| --- | --- | --- |
| Understand and use essential tools | Shell syntax, redirection, `grep` and regex, SSH, switching users, `tar`/`gzip`/`bzip2`, editing files, file and directory operations, hard and soft links, ugo/rwx permissions, `man`/`info`/`/usr/share/doc` | Essential commands; Text processing |
| Manage software | RPM repository access, install and remove RPMs, Flatpak repository access, install and remove Flatpaks | Software |
| Create simple shell scripts | `if`/`test`/`[]`, loops over files and input, `$1`/`$2`, capturing command output | Automation (first half) |
| Operate running systems | Boot, reboot, shut down; boot to a different target; interrupt boot for access; find and kill CPU- or memory-hungry processes; `nice`; tuning profiles; read logs and journals; make journals persistent; service status; secure file transfer | Boot & systemd; Performance |
| Configure local storage | List, create, delete GPT partitions; create and remove PVs; assign PVs to VGs; create and delete LVs; mount by UUID or label at boot; add partitions, LVs and swap non-destructively | Storage |
| Create and configure file systems | Create, mount, unmount and use VFAT, ext4 and XFS; mount NFS; configure `autofs`; extend logical volumes; diagnose permission problems | Storage |
| Deploy, configure and maintain systems | `at`, `cron`, systemd timers; enable services at boot; set the default target; time-service clients; install and update from CDN, a remote repo or a local file; modify the bootloader | Boot & systemd; Software; Networking (time sync) |
| Manage basic networking | IPv4 and IPv6 addresses; hostname resolution; network services at boot; restrict access with `firewalld`/`firewall-cmd` | Networking |
| Manage users and groups | Create, delete, modify local accounts; passwords and ageing; local groups and memberships; privileged access | Users & groups |
| Manage security | `firewall-cmd`/`firewalld`; default file permissions; SSH key-based authentication; SELinux enforcing and permissive; list file and process contexts; `restorecon`; SELinux port labels; booleans | Security; Networking (SSH) |

Two things worth noticing. **Containers are not on the current RHCSA objective list** — they were on earlier revisions, so older study guides over-weight them; they remain useful at work and appear on LFCS. And **Flatpak is on it**, which surprises people coming from older material.

## RHCE (EX294) objectives mapped

EX294 assumes every RHCSA skill and then tests one thing: can you do all of it with Ansible, repeatably, from a control node.

| Red Hat heading | What it asks for | Read |
| --- | --- | --- |
| General RHCSA skills | All of the above, plus reading simple shell scripts | every chapter |
| Core Ansible components | Inventories, modules, variables, facts, loops, conditionals, plays, playbooks, task-failure handling, configuration files, roles, finding module docs offline | Automation |
| Configuring Ansible | Write and modify `ansible.cfg` and `ansible-navigator.yml`; static inventories with host groups | Automation |
| Configuring managed nodes | Create and distribute SSH keys; configure privilege escalation; deploy files | Automation; Networking (SSH) |
| Running playbooks | `ansible-playbook` and `ansible-navigator`; find and use modules from Content Collections | Automation |
| Source control with Git | Clone a repository, add files | Essential commands (git section) |
| Visual Studio Code | Author playbooks, push to Git, configure `ansible-navigator`, run inside an execution-environment container | Automation |
| Creating plays and playbooks | Common modules, registering command results into variables, conditionals, error handling, idempotent desired-state playbooks | Automation |
| Roles and Content Collections | Create roles, install and use roles and collections | Automation |
| Automating RHCSA tasks | Packages and repos, services, firewall rules, file systems, storage, file content, archiving, scheduling, security, users and groups — all via modules | Automation, cross-referencing each domain chapter |
| Managing content | Jinja2 templates for config files; Ansible Vault for secrets | Automation |

## The rule that decides all three exams

Red Hat states it explicitly and the Linux Foundation applies it in practice: **configurations must persist after a reboot, with no intervention.** Almost every point lost on a practical exam is lost here, not to ignorance:

- A service started but never `enable`d.
- A filesystem mounted but absent from `/etc/fstab` — or present in `/etc/fstab` with a typo that was never tested with `mount -a`.
- A firewall rule added without `--permanent`, or made permanent without `--reload`.
- A `sysctl` value set with `sysctl -w` and never written to `/etc/sysctl.d/`.
- A user created with the right name but the wrong shell, or a password set without the ageing the task asked for.
- An SELinux context fixed with `chcon` instead of `semanage fcontext` + `restorecon`, so the next relabel undoes it.

The discipline that fixes all six: after each task, run its **persistence check** — the verification command given in each chapter — and then, once, near the end of the exam, reboot the machine and re-verify the tasks that touch storage, networking and services. Budget ten minutes for it.

Sources: [Red Hat EX200 objectives](https://www.redhat.com/training/courses/ex200/examobjective), [Red Hat EX294 objectives](https://www.redhat.com/en/services/training/ex294-red-hat-certified-engineer-rhce-exam-red-hat-enterprise-linux-9).
