# Finding answers without the internet

In every certification exam you have no browser. You have the man pages, `info`, `--help` and `/usr/share/doc` — and they contain every answer the exam can ask for, including complete working examples of `sshd_config`, `fstab`, `chrony.conf`, `sudoers` and `nftables` rules. Candidates fail tasks whose answer was sitting in `/usr/share/doc` because they never developed the habit of looking.

Practise with your browser closed. It is the highest-return hour of preparation you will spend.

## Man page sections

The manual is divided into numbered sections, and **the same name can appear in several of them**. This matters: `passwd` is both a command and a file format.

| Section | Contains | Example |
| --- | --- | --- |
| 1 | User commands | `man 1 passwd` — the command |
| 2 | System calls (kernel) | `man 2 open` |
| 3 | Library functions (C) | `man 3 printf` |
| 4 | Special files, devices | `man 4 tty` |
| 5 | **File formats and configuration** | `man 5 passwd` — the `/etc/passwd` format |
| 6 | Games | `man 6 fortune` |
| 7 | Miscellany, conventions, overviews | `man 7 hier`, `man 7 regex` |
| 8 | **System administration commands** | `man 8 mount`, `man 8 useradd` |

**Sections 5 and 8 are where exam answers live.** Whenever a task names a configuration file, read its section 5 page — it documents every directive and usually ends with an example.

```bash
man passwd              # section 1, the command
man 5 passwd            # section 5, the file format
man -a passwd           # every section, one after another
man -f passwd           # which sections exist (same as whatis)
man 7 hier              # the filesystem hierarchy, in full
```

## Searching when you do not know the command's name

This is the skill that rescues you in an exam.

```bash
apropos quota                 # any man page whose description mentions quota
apropos -s 8 firewall         # restrict to section 8
man -k "time zone"            # same as apropos

# If apropos reports "nothing appropriate", the index is missing:
sudo mandb          # Debian/Ubuntu
sudo makewhatis     # RHEL (or mandb, both ship on current releases)
```

Search **inside** a man page with `less` keystrokes — the pager is the same one `less` uses:

| Key | Does |
| --- | --- |
| `/text` | search forward |
| `?text` | search backward |
| `n` / `N` | next / previous match |
| `g` / `G` | top / bottom of the page |
| `q` | quit |
| `h` | the pager's own help |

A reliable trick: man pages always end with **EXAMPLES**, **FILES** and **SEE ALSO**. Press `G` to jump straight to the bottom, then scroll up. You will often find a complete worked example in ten seconds.

```bash
man nftables            # then press G, scroll up - full rulesets
man 5 sshd_config       # every directive, alphabetically
man 5 crontab           # the field layout and special strings
man 5 fstab             # every field and option
```

## `--help` and built-in help

Faster than `man` when you only need a flag:

```bash
ls --help | less
tar --help | grep -A2 'extract'
systemctl --help

# Shell builtins have no man page of their own
help test               # bash's own help
help                    # list all builtins
man bash                # everything, in one very long page
```

Some large tools have per-subcommand help, which is almost always better than the man page:

```bash
nmcli connection add help
firewall-cmd --help
git commit --help       # opens the man page
dnf help install
ansible-doc -l          # every module
ansible-doc copy        # one module, with examples
```

That `ansible-doc` pair is the single most important offline-help command in the RHCE exam.

## `/usr/share/doc` — the forgotten goldmine

Many packages ship complete, working sample configuration files that you can copy and edit rather than writing from memory:

```bash
ls /usr/share/doc/                      # one directory per package
ls /usr/share/doc/openssh-server/       # or openssh-clients on RHEL
find /usr/share/doc -name '*example*'
find /usr/share/doc -name '*.conf*' | head -50
zless /usr/share/doc/rsyslog/*.gz       # many are gzipped
```

Worth knowing before an exam, because each contains an example you can lift:

| Package | What you will find |
| --- | --- |
| `chrony` | a complete annotated `chrony.conf` |
| `nftables` | several full rulesets |
| `httpd` / `apache2` | virtual host examples |
| `postfix` | a fully commented `main.cf` |
| `rsyslog` | filtering and forwarding examples |
| `kernel-doc` (RHEL) | every `sysctl` tunable, documented |

## `info`

GNU tools — `coreutils`, `tar`, `sed`, `gawk`, `grep` — often have a far more complete `info` manual than their man page. The man page may even say so explicitly.

```bash
info coreutils 'ls invocation'
info sed
info tar
```

Navigation: `n` next node, `p` previous, `u` up, `Enter` to follow a link, `q` to quit. If you dislike the interface, read it as plain text:

```bash
info tar | less
```

## systemd's own documentation

systemd ships an unusually good set of man pages, and `systemctl` will open the right one for you:

```bash
man systemd.unit        # every section and directive of a unit file
man systemd.service     # Type=, ExecStart=, Restart= and the rest
man systemd.timer       # OnCalendar=, Persistent=
man systemd.exec        # User=, environment, sandboxing options
man systemd.time        # calendar expression syntax

systemctl help sshd     # opens the man page for that unit's binary
systemd-analyze calendar 'Mon *-*-* 03:00:00'   # explain and test a schedule
```

## The practical routine

When you are stuck on a task and have no internet:

1. **`apropos <topic>`** — find the command.
2. **`man <command>`**, press `G`, read EXAMPLES from the bottom up.
3. If it names a config file, **`man 5 <file>`**.
4. **`ls /usr/share/doc/<package>/`** for a sample you can copy.
5. **`<command> --help`** for the flag you half-remember.
6. For systemd, **`man systemd.<unit-type>`**.

Two more that cost nothing and occasionally save a task:

```bash
rpm -qd <package>       # list the documentation files a package installed (RHEL)
dpkg -L <package> | grep -E 'doc|example'    # the same on Debian
```
