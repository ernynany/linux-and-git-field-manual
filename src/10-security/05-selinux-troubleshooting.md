# SELinux troubleshooting

## The method

Five steps, in this order. Most problems are solved by step 3.

```bash
# 1. Is SELinux even involved?
sudo ausearch -m avc -ts recent
#   <no matches>  -> it is a DAC problem, stop looking at SELinux

# 2. What exactly was denied?
sudo ausearch -m avc -ts recent -i

# 3. Is it a label or a boolean? Check both.
matchpathcon -V /the/path
sudo semanage boolean -l | grep <service>

# 4. Confirm the diagnosis by making it permissive
sudo setenforce 0
# ... does it work now? If not, SELinux was never the problem ...
sudo setenforce 1

# 5. Fix properly, then verify in enforcing mode
```

**Step 4 is a test, not a fix.** If the problem persists in permissive mode, you have been chasing the wrong thing for the last ten minutes.

## Reading an AVC denial

```bash
sudo ausearch -m avc -ts recent -i
```

```
type=AVC msg=audit(01/12/26 14:23:11.123:456) : avc:  denied  { read } for
  pid=1234 comm="httpd" name="index.html" dev="dm-0" ino=12345
  scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:user_home_t:s0
  tclass=file permissive=0
```

| Field | Means |
| --- | --- |
| `denied { read }` | **the permission that was refused** |
| `comm="httpd"` | the program |
| `name="index.html"` | the object |
| **`scontext=`** | **the SOURCE — the process's context (`httpd_t`)** |
| **`tcontext=`** | **the TARGET — the object's context (`user_home_t`)** |
| `tclass=file` | the class of object |
| `permissive=0` | it was actually blocked; `1` means logged only |

**Read it as a sentence:** *"a process of type `httpd_t` was denied `read` on a file of type `user_home_t`."* That sentence names the fix — the file has the wrong type, because `httpd_t` is allowed to read `httpd_sys_content_t`, not `user_home_t`.

```bash
# Searching the audit log
sudo ausearch -m avc -ts today
sudo ausearch -m avc -ts recent               # the last 10 minutes
sudo ausearch -m avc -ts 14:00 -te 15:00
sudo ausearch -m avc -c httpd                 # by command
sudo ausearch -m avc -su httpd_t              # by source context
sudo ausearch -m avc -f /web/index.html       # by file
sudo ausearch -m avc,user_avc -ts recent -i

# Or straight from the journal
sudo journalctl -t setroubleshoot --since today
sudo journalctl _TRANSPORT=audit --since "10 min ago"
grep -i avc /var/log/audit/audit.log | tail
```

`-i` interprets numeric UIDs, timestamps and syscall numbers into names. Always use it.

## `sealert` — the readable version

```bash
sudo dnf install -y setroubleshoot-server

sudo sealert -a /var/log/audit/audit.log
sudo sealert -l "*"                    # all alerts
sudo sealert -b                        # the browser UI, on a desktop
```

```
SELinux is preventing /usr/sbin/httpd from read access on the file index.html.

*****  Plugin restorecon (99.5 confidence) suggests  **************************

If you want to fix the label.
/web/index.html default label should be httpd_sys_content_t.
Then you can run restorecon. The access attempt may have been stopped due to
insufficient permissions to access a parent directory.
Do
# /sbin/restorecon -v /web/index.html
```

**`sealert` names the fix and gives a confidence score.** A 99% suggestion is almost always right. A 10% suggestion is usually "write a custom policy module", which is `sealert` saying it does not know.

**Treat the suggestion as a hypothesis, not an instruction.** `sealert` frequently offers `audit2allow` as an option when `semanage fcontext` is the correct answer; it ranks by confidence, and the highest-confidence option is the one to try.

## `audit2why` and `audit2allow`

```bash
# Why was it denied?
sudo ausearch -m avc -ts recent | audit2why
#   Was caused by:
#   The boolean httpd_can_network_connect was set incorrectly.
#   Description: Allow httpd to can network connect
#   Allow access by executing:
#   # setsebool -P httpd_can_network_connect 1

# What rule WOULD allow it?
sudo ausearch -m avc -ts recent | audit2allow
#   #============= httpd_t ==============
#   allow httpd_t user_home_t:file read;
```

**`audit2why` is the better first call.** It tells you whether a boolean already exists for what you want, which is the fix you actually want. `audit2allow` writes a new rule, which is the fix of last resort.

```bash
# Generate a loadable policy module - ONLY when nothing else fits
sudo ausearch -m avc -ts recent | audit2allow -M myapp
#   ******************** IMPORTANT ***********************
#   To make this policy package active, execute:
#   semodule -i myapp.pp

cat myapp.te                      # READ THIS BEFORE INSTALLING IT
sudo semodule -i myapp.pp
sudo semodule -l | grep myapp
sudo semodule -r myapp            # remove it
```

**Always read the generated `.te` file before loading it.** `audit2allow` blindly allows whatever was denied. If the denial was an attacker probing, or a misconfiguration, you are about to make the hole permanent. A module containing `allow httpd_t shadow_t:file read;` should alarm you, not be installed.

```bash
# A safer workflow: collect everything, then review
sudo setenforce 0
# ... exercise the application fully ...
sudo ausearch -m avc -ts recent | audit2allow -M myapp
less myapp.te                     # review every rule
sudo setenforce 1
sudo semodule -i myapp.pp
```

Running permissive first matters: in enforcing mode the first denial stops the application, so you fix one thing, hit the next, and iterate. Permissive mode logs them all in one pass.

## Hidden denials

Some denials are not logged by default, which produces the maddening case of a failure with nothing in the audit log.

```bash
# Are denials being suppressed?
sudo semodule -DB                 # disable dontaudit rules, rebuild policy
# ... reproduce the problem ...
sudo ausearch -m avc -ts recent -i
sudo semodule -B                  # re-enable dontaudit rules
```

**`dontaudit` rules silence denials that are known to be harmless noise.** When a problem is clearly SELinux but `ausearch` shows nothing, `semodule -DB` reveals the hidden ones. Remember to run `semodule -B` afterwards, or your logs fill up.

## A complete worked diagnosis

"A PHP application cannot write uploads, and the error log just says `Permission denied`."

```bash
# 1. Is SELinux involved?
sudo ausearch -m avc -ts recent -i | tail -5
#   avc: denied { write } for pid=2341 comm="httpd" name="uploads"
#   scontext=system_u:system_r:httpd_t:s0
#   tcontext=unconfined_u:object_r:httpd_sys_content_t:s0 tclass=dir

# 2. Read the sentence: httpd_t denied WRITE on a dir labelled
#    httpd_sys_content_t.  That type is READ-ONLY by design.

# 3. Confirm what audit2why thinks
sudo ausearch -m avc -ts recent | audit2why
#   Was caused by: Missing type enforcement (TE) allow rule.

# 4. The right type exists - use it
sudo semanage fcontext -a -t httpd_sys_rw_content_t '/web/uploads(/.*)?'
sudo restorecon -Rv /web/uploads
ls -dZ /web/uploads
#   unconfined_u:object_r:httpd_sys_rw_content_t:s0 /web/uploads

# 5. Do not forget DAC
sudo chown apache:apache /web/uploads
sudo chmod 750 /web/uploads

# 6. Verify, in ENFORCING mode
getenforce
#   Enforcing
curl -sS -F 'file=@/tmp/test.txt' http://localhost/upload.php
sudo ausearch -m avc -ts recent
#   <no matches>        <- the proof
```

Step 6 is the one that counts: the fix is only real if there are no new denials **while enforcing**.

## The decision tree

| The denial shows | Try, in this order |
| --- | --- |
| `tcontext` is `default_t` or `unlabeled_t` | `semanage fcontext -a` + `restorecon` |
| `tcontext` is a type from elsewhere (`user_home_t`, `admin_home_t`) | `restorecon` — it was `mv`d |
| `tclass=tcp_socket`, `name_bind` | `semanage port -a` |
| `tclass=tcp_socket`, `name_connect` | a boolean, usually `*_can_network_connect` |
| `tcontext` is right but the action is wrong (`write` on `_content_t`) | a different type (`_rw_content_t`) |
| `audit2why` names a boolean | `setsebool -P` |
| Nothing else fits, and the `.te` looks sane | `audit2allow -M` |

## Logs and files

| Path | Holds |
| --- | --- |
| `/var/log/audit/audit.log` | raw AVC records |
| `/var/log/messages` | `setroubleshoot` summaries |
| `/etc/selinux/config` | mode and policy type |
| `/etc/selinux/targeted/` | the compiled policy |
| `/etc/selinux/targeted/contexts/files/file_contexts` | the shipped label rules |
| `/etc/selinux/targeted/contexts/files/file_contexts.local` | **your `semanage fcontext` additions** |
| `/.autorelabel` | trigger a full relabel at the next boot |

```bash
# Your local additions, as a plain file
sudo cat /etc/selinux/targeted/contexts/files/file_contexts.local
#   /web(/.*)?    system_u:object_r:httpd_sys_content_t:s0
```

## Quick reference

```bash
getenforce                                  # mode
sestatus                                    # full status
sudo ausearch -m avc -ts recent -i          # what was denied
sudo ausearch -m avc -ts recent | audit2why # why, and the likely fix
sudo sealert -a /var/log/audit/audit.log    # human-readable analysis
matchpathcon -V /path                       # is this label correct?
sudo restorecon -Rvn /path                  # what would be relabelled
sudo semanage fcontext -l -C                # my label rules
sudo semanage boolean -l -C                 # my booleans
sudo semanage port -l -C                    # my port labels
sudo semodule -l                            # loaded modules
sudo semanage export -f -                   # ALL my local changes
```

## Exam traps

1. **Not looking at `ausearch` at all** and guessing.
2. **Running `audit2allow` first** instead of checking for a boolean or a label fix.
3. **Installing a generated module without reading the `.te`.**
4. **Leaving the system permissive** after diagnosing.
5. **Fixing SELinux and forgetting DAC ownership.**
6. **Not re-testing in enforcing mode.**
7. **Forgetting `semodule -B`** after `semodule -DB`.
8. **`setroubleshoot-server` not installed**, so `sealert` is unavailable.
