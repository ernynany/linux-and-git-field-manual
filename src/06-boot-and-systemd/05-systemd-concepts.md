# systemd concepts

## What systemd is

systemd is PID 1: the first userspace process, started by the kernel, and the parent of everything else. It replaced SysV init on every mainstream distribution between 2014 and 2016, and its model is genuinely different.

|  | SysV init | systemd |
| --- | --- | --- |
| Starts services | sequentially, by script | in parallel, by dependency |
| Configuration | shell scripts in `/etc/init.d/` | declarative **unit files** |
| Grouping | runlevels (0–6) | **targets** |
| Service discovery | PID files, guesswork | cgroups — systemd knows every child process |
| Logging | whatever the script did | the **journal**, structured and indexed |
| On-demand start | no | socket, path, device and timer activation |

The cgroup point is the practically important one: systemd tracks every process a service forks, so `systemctl stop` genuinely stops all of it, and `systemctl status` shows the whole process tree.

## Unit types

A **unit** is anything systemd manages. The suffix is the type.

| Suffix | Manages |
| --- | --- |
| `.service` | a daemon or a one-shot command |
| `.target` | a group of units — the runlevel replacement |
| `.socket` | a listening socket; starts its service on first connection |
| `.timer` | scheduled activation — the cron replacement |
| `.mount` | a filesystem mount point |
| `.automount` | on-demand mounting |
| `.swap` | a swap device or file |
| `.path` | watches a file or directory and starts a service on change |
| `.device` | a kernel device, created automatically by udev |
| `.slice` | a cgroup for resource control |
| `.scope` | externally created processes, grouped |

```bash
systemctl list-units --type=service
systemctl list-units --type=target
systemctl list-units --all --type=socket
systemctl list-unit-files                 # every unit file, and its enablement
systemctl list-units --failed
```

## Where unit files live, and which wins

The same unit name can exist in several directories. **Higher in this list wins**:

| Path | Purpose |
| --- | --- |
| `/etc/systemd/system/` | **your** units and overrides — edit here |
| `/run/systemd/system/` | runtime, generated, lost on reboot |
| `/usr/lib/systemd/system/` | **vendor** units from packages — do not edit |
| `/lib/systemd/system/` | the same, on Debian/Ubuntu |

```bash
systemctl cat nginx.service              # the effective file, plus any drop-ins
systemctl show nginx.service             # every property, resolved
systemctl show nginx -p ExecStart -p Restart
systemctl status nginx                   # state, PID, cgroup, recent log lines
```

**`systemctl cat` is the right way to read a unit.** It shows the vendor file and every drop-in in the order they apply, which is information no single file contains.

To change a packaged unit, never edit it in `/usr/lib`:

```bash
sudo systemctl edit nginx.service        # creates a drop-in, keeps the vendor file
sudo systemctl edit --full nginx.service # copies the whole file to /etc, then edits
sudo systemctl revert nginx.service      # discard all local changes
```

## Targets — the runlevel replacement

| systemd target | Old runlevel | Means |
| --- | --- | --- |
| `poweroff.target` | 0 | shut down |
| `rescue.target` | 1, `s`, `single` | single user, root password required |
| `emergency.target` | — | minimal shell, root read-only, almost nothing started |
| `multi-user.target` | 2, 3, 4 | full system, no graphical login |
| `graphical.target` | 5 | multi-user plus a display manager |
| `reboot.target` | 6 | restart |

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl set-default graphical.target

sudo systemctl isolate multi-user.target      # switch NOW, stopping what is not wanted
sudo systemctl isolate rescue.target

systemctl list-units --type=target
systemctl list-dependencies multi-user.target
systemctl list-dependencies graphical.target --all
```

`set-default` is simply a symlink, which makes it easy to verify:

```bash
ls -l /etc/systemd/system/default.target
# -> /usr/lib/systemd/system/multi-user.target
```

**`isolate` is not the same as `set-default`.** The first changes the running system immediately; the second changes what happens at the next boot. A task asking for a permanent change needs `set-default`, and only that will survive the reboot check.

## Dependencies

Two independent ideas, and conflating them causes most unit-file bugs:

**Requirement** — what must also be started:

| Directive | Means |
| --- | --- |
| `Wants=` | start that too; **carry on if it fails** |
| `Requires=` | start that too; **fail if it fails** |
| `Requisite=` | fail immediately unless it is already running |
| `BindsTo=` | like `Requires=`, and stop if it stops later |
| `PartOf=` | stopping or restarting that also stops or restarts this |
| `Conflicts=` | starting this stops that |

**Ordering** — in what sequence:

| Directive | Means |
| --- | --- |
| `After=` | start only after that has started |
| `Before=` | start before that |

**`Requires=` does not imply ordering.** Without `After=`, both start simultaneously and your service may well start before the database it requires is listening. The correct pair is almost always:

```
Requires=postgresql.service
After=postgresql.service
```

In practice `Wants=` plus `After=` is the safer combination for most services, because a hard `Requires=` propagates failures in ways that surprise people.

```bash
systemctl list-dependencies nginx.service
systemctl list-dependencies nginx.service --reverse    # what depends on nginx
systemctl list-dependencies nginx.service --all
systemctl show nginx -p Wants -p Requires -p After -p Before
```

## How `enable` works

The `[Install]` section of a unit says where a symlink should be created when it is enabled:

```
[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable nginx
# Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service
#              -> /usr/lib/systemd/system/nginx.service

ls -l /etc/systemd/system/multi-user.target.wants/
```

That is all `enable` does: create a symlink. It explains two things — why a unit with no `[Install]` section cannot be enabled, and why `enable` does not start anything.

```bash
systemctl is-enabled nginx
```

| State | Means |
| --- | --- |
| `enabled` | symlinked, will start at boot |
| `disabled` | not symlinked |
| `static` | no `[Install]` section — cannot be enabled; pulled in by something else |
| `masked` | symlinked to `/dev/null`; **cannot be started at all** |
| `indirect` | enabled via an alias |
| `generated` | created at runtime by a generator, e.g. from `/etc/fstab` |

## Masking

```bash
sudo systemctl mask firewalld
ls -l /etc/systemd/system/firewalld.service
# -> /dev/null

sudo systemctl start firewalld
# Failed to start firewalld.service: Unit firewalld.service is masked.

sudo systemctl unmask firewalld
```

Masking is stronger than disabling: a masked unit cannot be started manually, nor by another unit's dependency. It is the right tool when a service keeps being pulled back in by something else — and a classic cause of "this service will not start and I cannot see why", so check `is-enabled` before anything else.

## The cgroup view

```bash
systemd-cgls                     # the full control group tree
systemd-cgls /system.slice/nginx.service
systemd-cgtop                    # like top, per unit
systemctl status nginx           # the CGroup section lists every process
```

This is how systemd can stop a service completely, including children that double-forked away from their parent — something SysV init could never do reliably.

## Exam traps

1. **`enable` does not start; `start` does not persist.** Use `enable --now` for both.
2. **`isolate` is temporary; `set-default` is permanent.**
3. **`Requires=` without `After=`** gives you a race, not an ordering.
4. **Editing a unit in `/usr/lib/systemd/system/`.** The next package update reverts it. Use `systemctl edit`.
5. **Forgetting `daemon-reload`** after editing a unit file by hand.
6. **A masked unit** reports a confusing failure. Check `systemctl is-enabled`.
7. **A unit with no `[Install]` section is `static`** and cannot be enabled — that is by design, not a fault.
