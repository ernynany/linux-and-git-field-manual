# The login environment

## Three kinds of shell, and why it matters

Bash reads **different startup files** depending on how it was started. Nearly every "my variable is not set" problem comes from putting it in the wrong file.

| Kind | Started by | Reads |
| --- | --- | --- |
| **Login, interactive** | console login, `ssh host`, `su - alice` | `/etc/profile`, `/etc/profile.d/*.sh`, then the **first** of `~/.bash_profile`, `~/.bash_login`, `~/.profile` |
| **Non-login, interactive** | opening a terminal window, `bash`, `su alice` | `/etc/bashrc` (RHEL) or `/etc/bash.bashrc` (Debian), then `~/.bashrc` |
| **Non-interactive** | a script, `ssh host command`, cron | **neither** — only `$BASH_ENV` if it is set |

The third row is the one that bites: **a cron job reads none of your startup files.** Neither does `ssh host 'command'`. This is why a script that works when you type it fails from cron with "command not found".

```bash
# Which kind of shell am I in?
shopt -q login_shell && echo login || echo non-login
[[ $- == *i* ]] && echo interactive || echo non-interactive
echo $0                     # -bash means a login shell
```

See it for yourself — this is worth doing once:

```bash
echo 'echo "PROFILE ran"'  | sudo tee /etc/profile.d/zz-test.sh
echo 'echo "BASHRC ran"'   >> ~/.bashrc

su - $USER     <<< 'exit'     # login:     both run
su   $USER     <<< 'exit'     # non-login: only BASHRC
bash -c 'true'                # non-interactive: neither

sudo rm /etc/profile.d/zz-test.sh
```

## The convention that makes it work

Because `~/.bash_profile` runs on login and `~/.bashrc` does not, distributions chain them. Nearly every `~/.bash_profile` contains:

```bash
# ~/.bash_profile
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi

PATH="$HOME/.local/bin:$HOME/bin:$PATH"
export PATH
```

This means `~/.bashrc` effectively runs for **both** interactive cases, which gives the practical rule:

- **`~/.bashrc`** — aliases, functions, prompt, shell options. Things that matter interactively and should apply to every shell.
- **`~/.bash_profile`** — environment variables and one-time login actions. Things that should be set once and inherited.

Put `export PATH=...` in `.bashrc` and it is re-applied in every nested shell, growing longer each time. Put an alias in `.bash_profile` and it is missing from terminal windows.

## System-wide settings

```bash
/etc/profile              # login shells; do NOT edit - it reads profile.d
/etc/profile.d/*.sh       # drop-ins for login shells  <- put yours here
/etc/bashrc               # RHEL: non-login interactive shells
/etc/bash.bashrc          # Debian/Ubuntu: the same
/etc/environment          # read by PAM for EVERY session - plain KEY=value only
/etc/skel/                # copied into new home directories
```

The correct way to set something for everyone:

```bash
sudo tee /etc/profile.d/company.sh >/dev/null <<'EOF'
export EDITOR=vim
export HISTSIZE=5000
export HISTTIMEFORMAT='%F %T  '
umask 027
EOF
sudo chmod 644 /etc/profile.d/company.sh
```

**`/etc/environment` is not a shell script.** It is read by PAM, accepts only `KEY=value` lines, and understands no `export`, no `$VAR` expansion and no commands:

```bash
# /etc/environment  - correct
LANG=en_US.UTF-8
EDITOR=/usr/bin/vim

# WRONG - none of these work there
export EDITOR=vim
PATH=$PATH:/opt/bin
echo hello
```

Its advantage is that it applies to **every** PAM session including graphical logins and `ssh host command`, which `/etc/profile.d` does not.

## Variables

```bash
MYVAR=value                 # shell variable: this shell only
export MYVAR=value          # environment variable: inherited by children
export MYVAR                # export an existing variable
unset MYVAR
readonly MYVAR=value        # cannot be changed or unset

env                         # the exported environment
set                         # every variable AND function - very long
printenv PATH
printenv | sort | less
declare -p MYVAR            # how it is declared

# A variable for one command only
MYVAR=value command
LC_ALL=C sort file

# What environment does a running process have?
sudo cat /proc/1234/environ | tr '\0' '\n'
```

The variables worth knowing:

| Variable | Holds |
| --- | --- |
| `PATH` | where commands are searched for, in order |
| `HOME`, `USER`, `LOGNAME`, `SHELL` | identity |
| `PWD`, `OLDPWD` | current and previous directory |
| `LANG`, `LC_*` | locale |
| `TERM` | terminal type |
| `EDITOR`, `VISUAL` | which editor `visudo`, `crontab -e` and `git` open |
| `PS1` | the prompt |
| `HISTSIZE`, `HISTFILE`, `HISTCONTROL` | shell history |
| `UMASK` | default permissions |
| `SUDO_USER` | inside sudo, who invoked it |

## `PATH`

```bash
echo "$PATH"
echo "$PATH" | tr ':' '\n'          # one per line, readable

export PATH="$PATH:/opt/tools/bin"   # append - safer
export PATH="/opt/tools/bin:$PATH"   # prepend - overrides system commands

# Permanently, for one user
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bash_profile

# For everyone
sudo tee /etc/profile.d/custom-path.sh >/dev/null <<'EOF'
export PATH="$PATH:/opt/tools/bin"
EOF
```

**Never put `.` or an empty element in `PATH`.** An empty element — a leading, trailing or doubled colon — means the current directory, so `cd /tmp; ls` could run a malicious `/tmp/ls`.

```bash
# Check for this
echo "$PATH" | grep -E '(^|:)(\.)?(:|$)' && echo 'PATH contains . or an empty element'
```

## History

```bash
history
history 20
history -c                 # clear this session's history
history -d 42              # delete one entry
!!                         # the previous command
!42                        # command 42
!ssh                       # the last command starting with ssh
!$                         # the last argument of the previous command
Ctrl-r                     # search backwards interactively

# Useful settings
export HISTSIZE=10000              # entries kept in memory
export HISTFILESIZE=20000          # entries kept in the file
export HISTTIMEFORMAT='%F %T  '    # timestamps - genuinely useful for audits
export HISTCONTROL=ignoreboth      # ignore duplicates and lines starting with a space
export HISTIGNORE='ls:cd:pwd:exit:history'
shopt -s histappend                # append rather than overwrite on exit
```

`HISTCONTROL=ignorespace` has a practical use: prefix a command with a space and it stays out of the history, which is how you type something containing a secret.

## Diagnosing "my setting is not applied"

```bash
# 1. Which files does this kind of shell read?
shopt -q login_shell && echo login || echo non-login

# 2. Is the variable set at all?
echo "${MYVAR:-NOT SET}"

# 3. Is it exported, or just a shell variable?
declare -p MYVAR

# 4. Which file sets it? Trace the login
bash -lxc 'exit' 2>&1 | grep -i myvar

# 5. Does a later file overwrite it?
grep -rn 'MYVAR' /etc/profile /etc/profile.d/ /etc/bashrc ~/.bash_profile ~/.bashrc 2>/dev/null

# 6. Test what a real login session sees
su - alice -c 'echo "$MYVAR"; echo "$PATH"'
ssh localhost 'echo "$MYVAR"'         # non-interactive: usually unset
ssh localhost -t 'echo "$MYVAR"'      # forces a tty
```

`bash -lxc 'exit'` is the strongest tool here: `-l` makes it a login shell, `-x` traces every line executed, so you see exactly which file sets what and in what order.

## Exam traps

1. **Setting a variable in `~/.bashrc` and testing with `su - alice`.** The login shell reads `.bash_profile` — which usually sources `.bashrc`, but do not assume it.
2. **Testing with `su alice` rather than `su - alice`.** Without the dash it is not a login shell and the result is different.
3. **Cron reads no startup files.** Set `PATH` inside the script.
4. **`/etc/environment` is not a script.** No `export`, no expansion.
5. **Editing `/etc/profile` directly.** Use a drop-in; the next update overwrites the file.
6. **`export` versus assignment.** Without `export`, child processes never see it.
7. **`.sh` extension required** in `/etc/profile.d/` — files without it are not sourced.
