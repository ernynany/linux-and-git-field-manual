# SELinux file contexts

The single most common SELinux task, and an explicit RHCSA skill.

## Two places a label lives

|  | Where | Survives a relabel? |
| --- | --- | --- |
| **`chcon`** | changes the label **on the file**, now | **no** — lost at the next `restorecon` or `/.autorelabel` |
| **`semanage fcontext`** | adds a rule to the **policy database** | **yes** — this is the permanent record |
| **`restorecon`** | applies the policy's rule to the file | n/a — it is the applicator |

**The correct sequence is always `semanage fcontext -a` then `restorecon`.** `semanage` records what the label *should* be; `restorecon` makes the file match. `chcon` alone looks like it worked and silently reverts later — often months later, during an unrelated relabel, which makes the resulting outage very hard to explain.

```bash
# WRONG - works today, breaks eventually
sudo chcon -t httpd_sys_content_t /web/index.html

# RIGHT - permanent
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
sudo restorecon -Rv /web
```

## Inspecting

```bash
ls -Z /var/www/html/
ls -lZ /var/www/html/index.html
ls -dZ /var/www/html                     # the directory itself

matchpathcon /web/index.html             # what SHOULD it be?
matchpathcon -V /web/index.html          # verify, and say if it differs
#   /web/index.html has context unconfined_u:object_r:default_t:s0,
#   should be system_u:object_r:httpd_sys_content_t:s0

sudo semanage fcontext -l                        # every rule
sudo semanage fcontext -l | grep '/var/www'
sudo semanage fcontext -l -C                     # ONLY your local additions

sudo restorecon -Rvn /web                        # -n = DRY RUN, show only
```

**`matchpathcon -V` and `restorecon -n` both tell you what is wrong without changing anything.** Use them before every fix.

## `semanage fcontext`

```bash
# Add a rule
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'

# Add a rule for files only, or directories only
sudo semanage fcontext -a -t httpd_sys_content_t -f f '/web/.*\.html'
sudo semanage fcontext -a -t httpd_sys_content_t -f d '/web(/.*)?'

# Modify an existing rule
sudo semanage fcontext -m -t httpd_sys_rw_content_t '/web/uploads(/.*)?'

# Delete a rule
sudo semanage fcontext -d '/web(/.*)?'

# Make one path equivalent to another - the whole subtree inherits its rules
sudo semanage fcontext -a -e /var/www /web
sudo restorecon -Rv /web

# Then ALWAYS apply it
sudo restorecon -Rv /web
```

| `-f` value | Applies to |
| --- | --- |
| `a` | all (the default) |
| `f` | regular files |
| `d` | directories |
| `l` | symbolic links |
| `s` | sockets |
| `b` / `c` | block / character devices |

**The `-e` (equivalence) form is the shortcut worth knowing.** If you have moved a web root to `/web`, `semanage fcontext -a -e /var/www /web` makes every rule that applies under `/var/www` apply under `/web` too, including the ones you would otherwise have to copy one by one.

## The regex, which catches everyone

`semanage fcontext` paths are **regular expressions anchored at both ends**, not globs.

| Pattern | Matches |
| --- | --- |
| `/web` | **only the directory itself**, nothing inside |
| `/web(/.*)?` | **the directory AND everything under it** — the idiom to memorise |
| `/web/.*` | everything under it, but **not** the directory |
| `/web/.*\.html` | only `.html` files directly or deeper |
| `/web/*` | wrong — `*` means "zero or more of the previous character" |

**`'(/.*)?'` is the suffix you want 95% of the time.** Quote it, or the shell expands the parentheses and brackets.

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"    # quoted ✓
sudo semanage fcontext -a -t httpd_sys_content_t /web(/.*)?      # shell error ✗
```

## `restorecon`

```bash
sudo restorecon /path/to/file            # one file
sudo restorecon -R /path                 # recursive
sudo restorecon -Rv /path                # recursive, verbose - show what changed
sudo restorecon -Rvn /path               # dry run
sudo restorecon -RvF /path               # FORCE, including user and role fields
sudo restorecon -R /                     # relabel everything (slow)

# Relabel the whole filesystem at the next boot
sudo touch /.autorelabel && sudo reboot

# Find everything mislabelled, without fixing it
sudo restorecon -Rvn / 2>/dev/null | head -50
```

**`restorecon -Rv` prints every file it changes.** Silence means everything already matched policy, which is itself useful information.

## `chcon` — and when it is actually right

```bash
sudo chcon -t httpd_sys_content_t /tmp/test.html
sudo chcon -R -t httpd_sys_content_t /tmp/testdir
sudo chcon --reference=/var/www/html/index.html /tmp/test.html
sudo chcon -u system_u -r object_r -t httpd_sys_content_t /tmp/x
```

`chcon` is right for **temporary testing** — label something, see whether the denial goes away, then do it properly with `semanage`. It is wrong for anything you want to keep.

## Types worth knowing

| Type | For |
| --- | --- |
| `httpd_sys_content_t` | web content, **read-only** to Apache/nginx |
| `httpd_sys_rw_content_t` | web content the server may **write** |
| `httpd_sys_script_exec_t` | CGI scripts |
| `httpd_log_t` | web server logs |
| `httpd_config_t` | web server configuration |
| `samba_share_t` | Samba shares |
| `public_content_t` | read-only to several services (FTP, web, Samba) |
| `public_content_rw_t` | writable by several services |
| `nfs_t` | NFS exports |
| `mysqld_db_t` | MariaDB/MySQL data |
| `postgresql_db_t` | PostgreSQL data |
| `ssh_home_t` | `~/.ssh` |
| `user_home_t` | files in a home directory |
| `var_log_t` | logs under `/var/log` |
| `tmp_t` | `/tmp` |
| `bin_t` | executables in `/usr/bin` |
| `default_t` | **"no rule matched"** — usually the sign of the problem |
| `unlabeled_t` | **no label at all** — created while SELinux was disabled |

**`default_t` on a file a service needs is the classic symptom.** It means policy has no rule for that path, which is exactly what `semanage fcontext -a` fixes.

## Non-default locations — the task you will be set

"Serve content from `/web` instead of `/var/www/html`."

```bash
# 1. Create it and put something in it
sudo mkdir -p /web
echo '<h1>it works</h1>' | sudo tee /web/index.html
sudo chown -R root:root /web
sudo chmod -R 755 /web

# 2. Point Apache at it
sudo sed -i 's#^DocumentRoot.*#DocumentRoot "/web"#' /etc/httpd/conf/httpd.conf
sudo tee -a /etc/httpd/conf.d/web.conf >/dev/null <<'EOF'
<Directory "/web">
    Require all granted
</Directory>
EOF

# 3. Look at the labels BEFORE restarting - this is the step people skip
ls -dZ /web
#   unconfined_u:object_r:default_t:s0 /web      <- httpd_t cannot read default_t
matchpathcon /web
#   /web  system_u:object_r:default_t:s0         <- no policy rule exists

# 4. Add the rule, then apply it
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
sudo restorecon -Rv /web
#   Relabeled /web from unconfined_u:object_r:default_t:s0
#                   to  unconfined_u:object_r:httpd_sys_content_t:s0

# 5. Confirm
ls -dZ /web /web/index.html
matchpathcon -V /web/index.html
#   /web/index.html verified.

# 6. Restart and test
sudo systemctl restart httpd
curl -sS http://localhost/
#   <h1>it works</h1>

# 7. Prove it survives a relabel - the real test
sudo restorecon -Rv /web        # no output = correct
```

Step 7 is the difference between a `chcon` fix and a real one. With `chcon`, step 7 would relabel the files back to `default_t` and break the site.

## Writable content

A directory the web server must **write** to needs a different type.

```bash
sudo mkdir -p /web/uploads
sudo semanage fcontext -a -t httpd_sys_rw_content_t '/web/uploads(/.*)?'
sudo restorecon -Rv /web/uploads
sudo chown apache:apache /web/uploads
sudo chmod 750 /web/uploads
```

**Both gates again:** `httpd_sys_rw_content_t` satisfies SELinux, `chown apache` satisfies DAC. Setting one without the other still fails.

## Copying and moving, correctly

```bash
cp file /web/                     # inherits the destination label  ✓
cp -Z file /web/                  # sets the default context explicitly ✓
cp --preserve=context file /web/  # keeps the SOURCE label  — usually wrong here
mv file /web/                     # keeps the SOURCE label  ✗
mv file /web/ && sudo restorecon -v /web/file    # the fix ✓

rsync -a --xattrs --acls src/ /web/      # preserve labels across a copy
rsync -aAX src/ /web/                    # the same, short form
tar --selinux --acls --xattrs -czf backup.tgz /web    # keep labels in an archive
```

**`rsync -aAX` and `tar --selinux --xattrs` are what you need when labels must survive a transfer.** A plain `tar` loses them, and the restored files come back as `default_t`.

## Troubleshooting

```bash
# Did SELinux deny something?
sudo ausearch -m avc -ts recent
sudo ausearch -m avc -ts recent -i            # -i = interpret numeric IDs

# What does the policy say the label should be?
matchpathcon -V /path/to/file
sudo restorecon -Rvn /path

# Are there unlabelled files? (left over from SELinux being disabled)
sudo find / -context '*unlabeled_t*' 2>/dev/null | head

# What local rules have I added?
sudo semanage fcontext -l -C
```

| Symptom | Cause |
| --- | --- |
| `403 Forbidden` from a new docroot | `default_t` — no fcontext rule |
| It worked, then broke after an update | a `chcon` label lost to a relabel |
| `Permission denied` writing an upload directory | `httpd_sys_content_t` instead of `_rw_content_t` |
| Files copied from a home directory fail | `user_home_t` carried over by `mv` |
| `unlabeled_t` everywhere | SELinux was disabled; needs `/.autorelabel` |
| `semanage: command not found` | install `policycoreutils-python-utils` |
| Rule added but nothing changed | **`restorecon` not run** |

## Exam traps

1. **`chcon` instead of `semanage fcontext` + `restorecon`.**
2. **Forgetting `restorecon`** after adding the rule.
3. **Writing `/web` instead of `/web(/.*)?`**, labelling only the directory.
4. **Not quoting the regex**, so the shell mangles it.
5. **Using `_content_t` where `_rw_content_t` is needed.**
6. **Fixing SELinux and forgetting DAC ownership**, or the reverse.
7. **`mv` without `restorecon`.**
8. **Not verifying with `restorecon -Rv` a second time** — silence proves it is permanent.
