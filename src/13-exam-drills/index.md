# Exam drills & command index


This last chapter is where the rest of the manual gets tested. Everything before it explains; this one asks.

The exams that matter here are practical. **There are no multiple-choice questions on LFCS, RHCSA or RHCE** — you are given machines and a list of tasks, and a script checks the end state of those machines. Nobody reads your commands. Nobody awards partial credit for the right idea. A task either works after a reboot or it scores zero. That single fact should reshape how you prepare: reading about `nmcli` is not practice, and watching someone else partition a disk is not practice. Typing the commands on a machine you can break, then rebooting it and checking that your work survived, is practice.

The drills below are written to be done, not read. Each one names a goal in the way the real exams name goals — the outcome, not the method — and the answer key gives a complete solution with the verification step included. **Cover the answer before you start.** A drill you read the solution to is a drill you have not done.

Three things are worth knowing before you begin. **The exams are open-book in the only sense that matters**: the installed documentation is available, so `man`, `--help`, `/usr/share/doc` and `pinfo` are all there, and knowing how to find an option quickly is itself an exam skill. **Every task is checked on a rebooted machine**, so anything you configure at runtime and forget to persist is lost. And **the tasks are mostly independent**, so one you cannot do costs you that task and nothing else — which means the right response to being stuck is to leave it and come back, not to burn forty minutes on it.

## In this chapter

- [How the exams actually work](01-how-the-exams-actually-work.md)
- [The exam-day method](02-the-exam-day-method.md)
- [LFCS drill set](03-lfcs-drill-set.md)
- [RHCSA EX200 drill set](04-rhcsa-ex200-drill-set.md)
- [RHCE EX294 Ansible drill set](05-rhce-ex294-ansible-drill-set.md)
- [Full LFCS mock exam](06-full-lfcs-mock-exam.md)
- [Full RHCSA mock exam](07-full-rhcsa-mock-exam.md)
- [The master command index](08-the-master-command-index.md)
- [The week before, and the final checklist](09-the-week-before-and-the-final-checklist.md)
