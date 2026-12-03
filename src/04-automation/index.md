# Automation: shell scripting & Ansible


Automation is where LFCS's "Operations Deployment" domain and the whole of **RHCE (EX294)** live. The two halves of this chapter serve different exams and different days at work:

- **Shell scripting and scheduling** — LFCS, RHCSA ("schedule tasks using at and cron", "create simple shell scripts"), and every day you administer a machine.
- **Ansible** — the entirety of RHCE. EX294 is an Ansible exam with a Red Hat label on it; there is almost nothing else in it.

A note on when to use which. **A shell script tells a machine what steps to run; Ansible tells it what state to be in.** Running a script twice does it twice. Running a well-written playbook twice changes nothing the second time, because each module checks the current state first. That property — **idempotency** — is the whole reason configuration management exists, and it is what the RHCE grader is testing when it runs your playbook a second time.

Neither replaces the other. A script is right for a one-off task on one machine, for glue between tools, and for anything you will run from `cron`. Ansible is right for anything you will do to more than one machine, or more than once.

## In this chapter

- [Shell scripting fundamentals](01-shell-scripting-fundamentals.md)
- [Conditionals](02-conditionals.md)
- [Loops](03-loops.md)
- [Functions, arguments and script structure](04-functions-arguments-and-script-structure.md)
- [Arrays and parameter expansion](05-arrays-and-parameter-expansion.md)
- [Input and output in scripts](06-input-and-output-in-scripts.md)
- [Error handling and debugging](07-error-handling-and-debugging.md)
- [Worked administration scripts](08-worked-administration-scripts.md)
- [cron, crontab, anacron and at](09-cron-crontab-anacron-and-at.md)
- [systemd timers](10-systemd-timers.md)
- [Ansible concepts](11-ansible-concepts.md)
- [Installing Ansible and building an inventory](12-installing-ansible-and-building-an-inventory.md)
- [Ad-hoc commands](13-ad-hoc-commands.md)
- [Playbooks](14-playbooks.md)
- [Variables, facts and registered results](15-variables-facts-and-registered-results.md)
- [Conditionals, loops and templates](16-conditionals-loops-and-templates.md)
- [Roles, collections and Galaxy](17-roles-collections-and-galaxy.md)
- [Ansible Vault](18-ansible-vault.md)
- [Module reference for the RHCE objectives](19-module-reference-for-the-rhce-objectives.md)
- [Automation self-test](20-automation-self-test.md)
