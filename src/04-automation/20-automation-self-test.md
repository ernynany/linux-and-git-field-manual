# Automation self-test

## Shell scripting

Write each from scratch, then run ShellCheck on it.

1. A script that takes a directory as `$1`, exits 2 with a usage message if it is missing, and prints the ten largest files inside it.
2. The same script with `-n COUNT` and `-v` options parsed by `getopts`.
3. A script that reads `/etc/passwd` line by line and prints only accounts with a UID of 1000 or more, as an aligned table.
4. A script that creates a temporary directory, works in it, and removes it on exit **even if interrupted with Ctrl-C**.
5. A script that takes a list of hostnames and reports, for each, whether port 22 is open — in parallel, with a timeout.
6. A function that retries a command up to N times with exponential backoff.
7. A script that counts occurrences of each HTTP status code in an access log using an associative array, and exits non-zero if more than 5% are 5xx.
8. Replace every call to `basename`, `dirname`, `cut` and `sed` in one of your own scripts with parameter expansion.
9. A script that holds a `flock` so two copies cannot run at once, and exits cleanly when it cannot get the lock.
10. Make one of your scripts emit JSON and pipe it through `jq`.

**Check each one against:** `set -euo pipefail` present, every variable quoted, a `trap` for cleanup, results on stdout and messages on stderr, meaningful exit codes, and ShellCheck clean.

## Scheduling

11. Schedule a script to run at 03:15 on weekdays as a specific user, with output going to the journal. Prove it is scheduled.
12. Write a `/etc/cron.d` drop-in for the same job and explain why it needs a sixth field.
13. Convert that cron job into a systemd timer with `Persistent=true` and `RandomizedDelaySec=600`.
14. Verify the timer's schedule with `systemd-analyze calendar` before enabling it.
15. Add an `OnFailure=` handler that emails when the job fails, and test it by making the job exit 1.
16. Use `at` to schedule a firewall rollback five minutes in the future, then cancel it.
17. Diagnose a job that works by hand but fails from cron. (Reproduce it: use a command that is only on your `PATH` via `.bashrc`.)

## Ansible setup

18. Build a project directory with `ansible.cfg`, a static inventory of three hosts in two groups, `group_vars/`, and `host_vars/`. Verify with `ansible-inventory --graph`.
19. Configure SSH keys and passwordless sudo on the managed nodes. Verify with `ansible all -m ping` and `ansible all -a id --become`.
20. Make `ansible-config dump --only-changed` show exactly the settings you intended, and no others.

## Ad-hoc

21. Install a package, start and enable a service, and open the firewall for it — as three ad-hoc commands. Re-run them and confirm `SUCCESS`, not `CHANGED`.
22. Gather only the memory facts from every host, one line per host.
23. Use `ansible-doc -s` to write a correct `user` module invocation without looking anything else up.

## Playbooks

24. Write a playbook that installs, configures from a template, starts and verifies a web server. It must report `changed=0` on the second run.
25. Add a handler that restarts the service only when the template changes. Prove it does not fire on an unchanged run.
26. Make the playbook work on both RHEL and Ubuntu using `ansible_os_family`.
27. Add a `block`/`rescue`/`always` that rolls back if a smoke test fails.
28. Add tags so you can run only the configuration tasks.
29. Add an `assert` at the top that fails clearly on an unsupported distribution.
30. Register the output of a command, use `changed_when: false`, and branch on the result.

## Variables and templates

31. Set the same variable in `group_vars/all`, `group_vars/<group>`, `host_vars/<host>` and on the command line. Predict which wins, then prove it.
32. Write a template that generates a load-balancer config from `groups['webservers']` and each host's `ansible_default_ipv4.address`.
33. Add `validate:` to every template task in your playbooks.
34. Create a user with a hashed password that does not report `changed` on every run.
35. Use `| default(omit)` to make a module parameter genuinely optional.

## Roles and collections

36. Convert task 24's playbook into a role with `ansible-galaxy init`. Everything configurable must be in `defaults/`, prefixed with the role name.
37. Use that role from a playbook, overriding one default.
38. Write a `requirements.yml` and install `ansible.posix` and `community.general` from it.
39. Find and read the README for a `rhel-system-roles` role, then use it.
40. Convert an `import_role` to an `include_role` inside a loop.

## Vault

41. Encrypt a variables file, reference it from a playbook, and run without typing the password interactively.
42. Re-do it with `encrypt_string` so the surrounding file stays readable.
43. Add `no_log: true` and prove with `grep` that the secret does not appear in `-vvv` output.
44. Rekey every vaulted file in the project in one command.

## The RHCE rehearsal

Do all of these in one sitting, on fresh VMs, in under three hours. That is roughly the exam's shape.

45. Install and configure a control node and three managed nodes from scratch.
46. Write a role that configures a web server, including SELinux context and firewall.
47. Write a role that creates users from a vaulted variable file, with hashed passwords and SSH keys.
48. Write a playbook that partitions a second disk, creates an LVM volume, makes an XFS filesystem and mounts it persistently.
49. Write a playbook that configures `chronyd` from a template and verifies synchronisation.
50. Write a `site.yml` that applies the right roles to the right groups, and run it twice. The second run must report `changed=0` on every host.

**Task 50 is the exam.** Everything else is practice for it.

## The verification habit

For every playbook, every time:

```bash
ansible-playbook site.yml --syntax-check       # 1. does it parse?
ansible-playbook site.yml --list-tasks         # 2. what will run?
ansible-playbook site.yml --check --diff       # 3. what would change?
ansible-playbook site.yml                      # 4. do it
ansible-playbook site.yml                      # 5. changed=0?
```

For every script, every time:

```bash
bash -n script.sh                              # 1. does it parse?
shellcheck script.sh                           # 2. is it sane?
bash -x script.sh args                         # 3. what does it actually do?
env -i bash script.sh args                     # 4. does it work without my shell?
```

## The ten mistakes that cost the most marks

1. A playbook that is not idempotent — `changed` on the second run.
2. `command`/`shell` where a module exists.
3. A handler name that does not match its `notify`.
4. Missing `become: true`.
5. `firewalld` without both `permanent` and `immediate`.
6. `user` without `append: true`.
7. Role variables in `vars/` instead of `defaults/`, or unprefixed.
8. A collection used but never installed.
9. A secret visible in the output because `no_log` was omitted.
10. Never running `--syntax-check`, `--check`, or the playbook a second time.

## Command index for this chapter

| Job | Command |
| --- | --- |
| Check script syntax | `bash -n script.sh` |
| Lint a script | `shellcheck script.sh` |
| Trace a script | `bash -x script.sh`, with a good `PS4` |
| Test a cron-like environment | `env -i bash script.sh` |
| Edit a crontab | `crontab -e`, back up with `crontab -l > f` first |
| Check a timer schedule | `systemd-analyze calendar "EXPR"` |
| List timers | `systemctl list-timers` |
| Test a timer's job now | `systemctl start <unit>.service` |
| Ansible config in use | `ansible --version`, `ansible-config dump --only-changed` |
| Inventory tree | `ansible-inventory --graph` |
| Module documentation | `ansible-doc -s <module>` |
| Quick check | `ansible all -m ping` |
| Syntax check a playbook | `ansible-playbook x.yml --syntax-check` |
| Dry run | `ansible-playbook x.yml --check --diff` |
| Create a role | `ansible-galaxy init roles/name` |
| Install collections | `ansible-galaxy collection install -r requirements.yml` |
| Encrypt a value | `ansible-vault encrypt_string --stdin-name NAME` |
| View a vaulted file | `ansible-vault view file.yml` |
