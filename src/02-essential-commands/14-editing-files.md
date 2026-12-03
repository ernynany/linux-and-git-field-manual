# Editing files

You need exactly one editor you cannot be defeated by. On a minimal server, in a rescue shell, or inside a container, **`vi` is the only editor guaranteed to be present**. Learn the twenty commands below and you will never be stranded.

## Vim's modes — the thing that confuses newcomers

Vim has modes, and almost every "vim is impossible" story is someone typing in the wrong one.

| Mode | Entered by | What typing does |
| --- | --- | --- |
| **Normal** | `Esc` (always) | keys are *commands*, not text |
| **Insert** | `i`, `a`, `o`, `I`, `A`, `O` | keys insert text |
| **Visual** | `v`, `V`, `Ctrl-v` | keys extend a selection |
| **Command-line** | `:` from Normal | you type a command, then Enter |

**`Esc` always returns to Normal mode.** When lost, press `Esc` twice and start again.

## The absolute minimum

```
vim /etc/ssh/sshd_config

i              enter Insert mode, type your changes
Esc            back to Normal mode
:w             write (save)
:q             quit
:wq   or  ZZ   write and quit
:q!            quit, discarding all changes
:w !sudo tee % > /dev/null    save a file you opened without sudo
```

That last line rescues the most common vim situation in system administration: you edited `/etc/hosts` without `sudo` and cannot save.

## Moving

| Key | Moves |
| --- | --- |
| `h` `j` `k` `l` | left, down, up, right (arrows also work) |
| `w` / `b` | forward / back one word |
| `0` / `^` / `$` | start of line / first non-blank / end of line |
| `gg` / `G` | first line / last line |
| `42G` or `:42` | go to line 42 |
| `Ctrl-f` / `Ctrl-b` | page down / up |
| `Ctrl-d` / `Ctrl-u` | half page down / up |
| `%` | jump to the matching bracket |
| `{` / `}` | previous / next blank line |

## Editing

| Key | Does |
| --- | --- |
| `x` | delete the character under the cursor |
| `dd` | delete (cut) the whole line |
| `5dd` | delete 5 lines |
| `dw` | delete to the end of the word |
| `D` | delete to the end of the line |
| `yy` | yank (copy) the line |
| `3yy` | yank 3 lines |
| `p` / `P` | paste after / before the cursor |
| `u` | undo |
| `Ctrl-r` | redo |
| `.` | **repeat the last change** |
| `r<char>` | replace one character |
| `cw` | change word (delete it and enter Insert) |
| `o` / `O` | open a new line below / above, and insert |
| `J` | join this line with the next |
| `>>` / `<<` | indent / outdent the line |

The `.` command is the one that makes vim fast: make a change once, then move and press `.` to repeat it.

## Searching and replacing

```
/pattern       search forward
?pattern       search backward
n / N          next / previous match
*              search for the word under the cursor

:%s/old/new/g        replace every occurrence in the file
:%s/old/new/gc       same, but confirm each one
:s/old/new/g         this line only
:10,20s/old/new/g    lines 10 to 20
:%s/old/new/gi       case insensitive
:%s/\s\+$//          strip trailing whitespace from every line
:g/^#/d              delete every comment line
:v/error/d           delete every line NOT containing 'error'
```

The `:%s///g` form is worth memorising exactly — `%` means "all lines", `g` means "every match on each line". Without `g` only the first match per line changes.

## Visual mode

```
v              character-wise selection
V              line-wise selection
Ctrl-v         BLOCK selection - the column editor

# With a block selected:
d              delete it
y              yank it
>              indent it

# Comment out several lines at once:
Ctrl-v, select the lines, I, type #, Esc
```

That block-comment trick is genuinely useful when editing a config file.

## Settings that help during an exam

```
:set number          show line numbers
:set nonumber
:set paste           stop auto-indent mangling pasted text
:set nopaste
:set hlsearch        highlight search matches
:set ic              ignore case when searching
:syntax on
:set list            show tabs and line endings
```

`:set paste` before pasting a block of config is the fix for "why is my pasted YAML staircased down the screen". Make settings permanent in `~/.vimrc`:

```bash
cat > ~/.vimrc <<'EOF'
set number
set hlsearch
set incsearch
set ignorecase
set smartcase
set tabstop=4
set expandtab
syntax on
EOF
```

## Working with several files

```
:e /etc/hosts        open another file
:bn / :bp            next / previous buffer
:ls                  list buffers
:sp file             horizontal split
:vsp file            vertical split
Ctrl-w then arrow    move between splits
:r /etc/hostname     read a file in at the cursor
:r !date             insert the output of a command
:!ls /etc            run a shell command without leaving vim
```

`:r !command` is a small gem: it drops command output straight into the file you are editing.

## Recovering from a crash

Vim leaves a `.swp` file when it dies. On reopening you get a wall of text and a prompt:

```bash
vim -r /etc/ssh/sshd_config      # recover from the swap file
ls -la /etc/ssh/.sshd_config.swp
rm /etc/ssh/.sshd_config.swp     # discard the recovery data
```

If vim complains that a swap file exists and you know no one else is editing, press `D` to delete it and continue.

## `nano` — when you just need to edit something

No modes, and the shortcuts are printed at the bottom of the screen. `^` means Ctrl.

```bash
nano /etc/hosts
nano -l file         # line numbers
nano -B file         # keep a backup
```

| Key | Action |
| --- | --- |
| `Ctrl-O` | write out (save) — then Enter to confirm the name |
| `Ctrl-X` | exit |
| `Ctrl-W` | search |
| `Ctrl-\` | search and replace |
| `Ctrl-K` | cut the line |
| `Ctrl-U` | paste |
| `Ctrl-G` | help |
| `Alt-U` | undo |
| `Alt-#` | toggle line numbers |

nano is installed by default on Ubuntu and on most RHEL installs, but **not guaranteed** in a minimal container or a rescue environment. That is why vi still matters.

## Non-interactive editing

In a script, in an Ansible playbook, or when a task must be repeatable, do not open an editor at all:

```bash
# Replace in place, keeping a backup
sudo sed -i.bak 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config

# Append a line only if it is not already there (idempotent)
grep -qxF 'PermitRootLogin no' /etc/ssh/sshd_config || \
  echo 'PermitRootLogin no' | sudo tee -a /etc/ssh/sshd_config

# Write a whole file
sudo tee /etc/sysctl.d/99-net.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
EOF

# Comment out a line
sudo sed -i '/^Listen 80$/s/^/#/' /etc/httpd/conf/httpd.conf

# Delete matching lines
sudo sed -i '/^deprecated/d' /etc/app.conf
```

The `grep -qxF ... || echo ... | tee -a` idiom is the shell equivalent of Ansible's `lineinfile`, and it is the right pattern whenever a script may run twice.

## Editors the right way for system files

Some files have a dedicated editor that validates before saving. **Always use them** — a syntax error in `sudoers` or `crontab` can lock you out or silently stop a job.

```bash
sudo visudo                     # /etc/sudoers, with a syntax check
sudo visudo -f /etc/sudoers.d/devs    # a drop-in file, also checked
crontab -e                      # your crontab, installed atomically
sudo crontab -e -u alice        # another user's
vipw                            # /etc/passwd, with locking
vipw -s                         # /etc/shadow
vigr                            # /etc/group
```

Set which editor they use:

```bash
export EDITOR=vim
export VISUAL=vim
sudo EDITOR=vim visudo

# Permanently
echo 'export EDITOR=vim' >> ~/.bashrc
# Debian/Ubuntu system-wide
sudo update-alternatives --config editor
```

## Exam traps

1. **Editing `/etc/sudoers` with vim.** A typo removes your own sudo access and the exam ends badly. Use `visudo`, which refuses to save a broken file.
2. **Pasting into vim without `:set paste`.** Auto-indent turns a clean config into a staircase, and YAML breaks silently.
3. **`:wq` on a read-only file.** Use `:w !sudo tee % > /dev/null`, or quit and reopen with `sudo`.
4. **A stale `.swp` file.** It does not mean the file is corrupt — recover or delete it.
5. **Editing a file a service has open.** Most daemons re-read on reload, not on save. The change is not live until `systemctl reload <service>`.
6. **`sed -i` without a backup.** Use `sed -i.bak` while learning; the task may ask you to show the original.
