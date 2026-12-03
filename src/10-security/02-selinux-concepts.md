# SELinux concepts

## Contexts

Every file, process, port and socket carries a **context** — a four-part label.

<figure class="diagram"><svg viewBox="0 0 760 295" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;font-family:ui-sans-serif, system-ui, sans-serif"><text x="20" y="24" font-size="14" font-weight="600" fill="var(--dg-ink)">Reading an SELinux context, and the two gates every request passes</text><text x="20" y="52" font-size="12" font-weight="600" fill="var(--dg-ink)">Four fields, separated by colons, shown by ls -lZ and ps -eZ</text><g><rect x="20" y="64" width="150" height="72" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="32" y="88" font-size="13" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">system_u</text><text x="32" y="106" font-size="11" fill="var(--dg-axis)">the SELinux user</text><text x="32" y="122" font-size="11" fill="var(--dg-axis)">rarely matters</text></g><g><rect x="185" y="64" width="150" height="72" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="197" y="88" font-size="13" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">object_r</text><text x="197" y="106" font-size="11" fill="var(--dg-axis)">the role</text><text x="197" y="122" font-size="11" fill="var(--dg-axis)">object_r for files</text></g><g><rect x="350" y="64" width="230" height="72" rx="6" fill="var(--dg-c1)" fill-opacity="0.14" stroke="var(--dg-c1)" stroke-width="1.5"></rect><text x="362" y="88" font-size="13" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">httpd_sys_content_t</text><text x="362" y="106" font-size="11" font-weight="600" fill="var(--dg-ink)">the TYPE</text><text x="362" y="122" font-size="11" fill="var(--dg-axis)">the only field that usually matters</text></g><g><rect x="595" y="64" width="145" height="72" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="607" y="88" font-size="13" fill="var(--dg-ink)" style="font-family:ui-monospace, Menlo, monospace">s0</text><text x="607" y="106" font-size="11" fill="var(--dg-axis)">sensitivity level</text><text x="607" y="122" font-size="11" fill="var(--dg-axis)">ignore with targeted</text></g><text x="20" y="176" font-size="12" font-weight="600" fill="var(--dg-ink)">A request must pass both gates, in this order</text><g><rect x="20" y="190" width="165" height="56" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="32" y="214" font-size="13" font-weight="600" fill="var(--dg-ink)">Process</text><text x="32" y="230" font-size="11" fill="var(--dg-axis)">runs as httpd_t</text></g><path d="M 191 218 L 205 218" stroke="var(--dg-grid)" stroke-width="1.5"></path><path d="M 205 214 L 212 218 L 205 222 Z" fill="var(--dg-grid)"></path><g><rect x="215" y="190" width="145" height="56" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="227" y="214" font-size="13" font-weight="600" fill="var(--dg-ink)">DAC gate</text><text x="227" y="230" font-size="11" fill="var(--dg-axis)">owner, group, mode</text></g><path d="M 366 218 L 380 218" stroke="var(--dg-grid)" stroke-width="1.5"></path><path d="M 380 214 L 387 218 L 380 222 Z" fill="var(--dg-grid)"></path><g><rect x="390" y="190" width="165" height="56" rx="6" fill="var(--dg-c1)" fill-opacity="0.14" stroke="var(--dg-c1)" stroke-width="1.5"></rect><text x="402" y="214" font-size="13" font-weight="600" fill="var(--dg-ink)">MAC gate</text><text x="402" y="230" font-size="11" fill="var(--dg-axis)">type enforcement</text></g><path d="M 561 218 L 575 218" stroke="var(--dg-grid)" stroke-width="1.5"></path><path d="M 575 214 L 582 218 L 575 222 Z" fill="var(--dg-grid)"></path><g><rect x="585" y="190" width="155" height="56" rx="6" fill="none" stroke="var(--dg-grid)"></rect><text x="597" y="214" font-size="13" font-weight="600" fill="var(--dg-ink)">File</text><text x="597" y="230" font-size="11" fill="var(--dg-axis)">httpd_sys_content_t</text></g><text x="20" y="276" font-size="11.5" fill="var(--dg-axis)">Either gate can refuse, and both report Permission denied. Only ausearch -m avc tells you which one it was.</text></svg></figure>

```bash
ls -lZ /var/www/html/
#   -rw-r--r--. root root unconfined_u:object_r:httpd_sys_content_t:s0 index.html

ps -eZ | grep sshd
#   system_u:system_r:sshd_t:s0           901 ? 00:00:00 sshd

id -Z
#   unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

sudo semanage port -l | grep ^http_port_t
#   http_port_t   tcp   80, 81, 443, 488, 8008, 8009, 8443, 9000
```

**Almost everything you do with SELinux is about the type field** — the one ending in `_t`. User, role and level matter only under MLS policy, which you will not meet on RHCSA.

The `.` at the end of a mode in `ls -l` (`-rw-r--r--.`) means the file has an SELinux context. A `+` means it has a POSIX ACL. Both can appear.

## Type enforcement

The policy is a very large list of rules of the form **"a process of type X may perform action Y on an object of type Z"**.

```
allow httpd_t httpd_sys_content_t : file { read getattr open };
allow httpd_t httpd_sys_rw_content_t : file { read write append };
# there is NO rule allowing httpd_t to read shadow_t
```

Everything not explicitly allowed is **denied**. That default-deny is why a new directory in an unexpected place does not work until it is labelled.

```bash
sudo seinfo -t | head                 # list types (needs setools-console)
sudo sesearch -A -s httpd_t -t httpd_sys_content_t -c file
#   allow httpd_t httpd_sys_content_t:file { getattr ioctl lock open read };
sudo seinfo --portcon=8080
```

```bash
sudo dnf install -y setools-console policycoreutils-python-utils
# Debian/Ubuntu: sudo apt install -y setools policycoreutils-python-utils
```

**`policycoreutils-python-utils` provides `semanage`**, which is not installed by default on a minimal RHEL. Install it before you need it; without it half this chapter is unavailable.

## Modes

| Mode | Behaviour |
| --- | --- |
| **`Enforcing`** | **policy is applied; violations are blocked and logged** |
| `Permissive` | violations are **logged but allowed** — for diagnosis |
| `Disabled` | SELinux is off; **no labels are maintained** |

```bash
getenforce                      # Enforcing
sestatus                        # the full picture
sestatus -v                     # plus process and file contexts

sudo setenforce 0               # Permissive, until reboot
sudo setenforce 1               # Enforcing, until reboot
sudo setenforce Permissive      # the same, by name
```

```bash
# Persistent, in /etc/selinux/config
SELINUX=enforcing               # enforcing | permissive | disabled
SELINUXTYPE=targeted            # targeted | minimum | mls
```

```bash
sudo vi /etc/selinux/config
# RHEL 9+ also supports:
sudo grubby --update-kernel ALL --args selinux=0     # disable at boot - don't
```

**Use `Permissive` to diagnose, never as a destination.** Set permissive, reproduce the problem, collect the denials with `ausearch`, fix the labels or booleans, then set enforcing again and confirm it still works.

```bash
# The diagnostic cycle
sudo setenforce 0
# ... reproduce the failure ...
sudo ausearch -m avc -ts recent
# ... fix properly ...
sudo setenforce 1
# ... confirm it still works ...
```

**Going from `Disabled` to `Enforcing` requires a relabel of the entire filesystem**, because while disabled the kernel does not maintain labels and every new file is unlabelled.

```bash
sudo touch /.autorelabel
sudo reboot
# The boot takes a long time; it relabels every file, then reboots again.

# Or, without a reboot, if you can afford the I/O
sudo restorecon -Rv /
```

This is why going `Enforcing` → `Permissive` → `Enforcing` is cheap, and `Enforcing` → `Disabled` → `Enforcing` is expensive.

## Policy types

| Type | Confines |
| --- | --- |
| **`targeted`** | **network-facing services only; users run unconfined — the default** |
| `minimum` | targeted, with most of it switched off |
| `mls` | multi-level security; everything, with sensitivity labels |

Under `targeted`, your login shell runs as `unconfined_t` and can do anything DAC allows. `httpd`, `sshd`, `named` and the rest run confined. That is the right trade-off for almost every system.

## Context inheritance — the rule that explains most problems

**A new file inherits the context of its parent directory.** A *moved* file keeps the context it already had.

```bash
# Created in place: inherits the right label
touch /var/www/html/new.html
ls -Z /var/www/html/new.html
#   unconfined_u:object_r:httpd_sys_content_t:s0

# COPIED: gets the destination's label - correct
cp ~/page.html /var/www/html/
ls -Z /var/www/html/page.html
#   unconfined_u:object_r:httpd_sys_content_t:s0

# MOVED: keeps the SOURCE label - WRONG, and Apache gets a 403
mv ~/page.html /var/www/html/
ls -Z /var/www/html/page.html
#   unconfined_u:object_r:user_home_t:s0      <- httpd_t cannot read this
```

**`mv` preserves the context; `cp` does not.** This single asymmetry causes more SELinux confusion than anything else. The fix is always the same:

```bash
sudo restorecon -Rv /var/www/html/

# Or copy with the context preserved deliberately
cp --preserve=context ~/page.html /var/www/html/
cp -Z ~/page.html /var/www/html/        # set the DEFAULT context for the target
```

## The four things that go wrong

Almost every SELinux problem is one of these, and each has its own fix.

| Problem | Symptom | Fix |
| --- | --- | --- |
| **Wrong file label** | a service cannot read a file in a non-default path | `semanage fcontext` + `restorecon` |
| **A boolean is off** | a feature of a service is blocked (network, home dirs) | `setsebool -P` |
| **Wrong port label** | the service will not start on a custom port | `semanage port -a` |
| **No rule exists** | something genuinely novel | `audit2allow`, a custom module |

The next three sections take these in order. **Check in that order too** — labels and booleans account for the overwhelming majority, and writing a custom policy module should be a last resort.

## Useful commands at a glance

```bash
getenforce                               # the current mode
sestatus                                 # mode, policy, relabel status
ls -lZ /path                             # file contexts
ps -eZ                                   # process contexts
id -Z                                    # my context
sudo semanage fcontext -l | grep /var/www    # the policy's file-label rules
sudo semanage port -l | grep 8080            # port labels
sudo getsebool -a | grep httpd               # booleans
sudo ausearch -m avc -ts recent              # recent denials
sudo sealert -a /var/log/audit/audit.log     # human-readable analysis
matchpathcon /var/www/html/index.html        # what SHOULD this be labelled?
```

**`matchpathcon` tells you the correct label for a path** according to policy, without changing anything. Compare it with `ls -Z` and the mismatch is immediately obvious.

```bash
matchpathcon /var/www/html/index.html
#   /var/www/html/index.html  system_u:object_r:httpd_sys_content_t:s0
ls -Z /var/www/html/index.html
#   unconfined_u:object_r:user_home_t:s0 ...     <- mismatch, there's the bug
```

## Exam traps

1. **Disabling SELinux** rather than fixing the cause.
2. **Using `setenforce 0` and leaving it** — the grader checks `getenforce`.
3. **Forgetting `restorecon` after `mv`.**
4. **Assuming `cp` and `mv` behave the same.** They do not.
5. **`semanage` not installed** — it is in `policycoreutils-python-utils`.
6. **Going Disabled → Enforcing without a relabel**, producing a system that will not boot cleanly.
7. **Reading `ls -l` instead of `ls -lZ`.**
