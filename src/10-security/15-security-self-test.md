# Security self-test

Do these on a throwaway VM. Several can lock you out if you get them wrong, which is exactly why you practise them somewhere you can rebuild.

## SELinux

1. Confirm SELinux is enforcing with the targeted policy, and say what `getenforce` and `sestatus` each tell you that the other does not.
2. Serve a web page from `/web` instead of `/var/www/html`, with SELinux enforcing. Prove the fix survives `restorecon -Rv /web`.
3. Create `/web/uploads` that Apache can **write** to. Get both the SELinux type and the DAC ownership right.
4. Move a file from your home directory into `/web` with `mv`, observe the 403, and fix it.
5. Run SSH on port 2222. Do all three parts: the config, `semanage port`, and the firewall.
6. Make nginx proxy to `127.0.0.1:3000`, hit the 503, find the AVC, and fix it with the right boolean.
7. Cause a denial deliberately, capture it with `ausearch -m avc -i`, and read the `scontext`/`tcontext` pair aloud as a sentence.
8. Run `audit2why` on that denial. Then `audit2allow -M`, read the generated `.te`, and decide whether you would install it.
9. Confine a user to `guest_u` and show they cannot run a script from their own home directory.
10. Export every local change with `semanage export` and re-apply it on a second machine with `semanage import`.

## AppArmor

11. On Ubuntu, put one profile into complain mode without touching the others.
12. Make nginx serve `/web` on Ubuntu, fixing it in `/etc/apparmor.d/local/` rather than the shipped profile.
13. Run `aa-unconfined` and account for every result.

## sudo

14. Give a group permission to restart exactly one service with no password, and nothing else.
15. Test it as that user. Then test a **forbidden** command and confirm it is refused.
16. Explain why `%juniors ALL=(ALL) ALL, !/bin/su` does not do what it appears to.
17. Break `/etc/sudoers` deliberately in a VM, then recover from the console.
18. Give a service account the ability to bind port 80 without being root, two different ways.

## PAM

19. Require 12-character passwords with three character classes, and prove it with `pwscore`.
20. Lock an account after 5 failures for 15 minutes. Test it on a throwaway account, with a root session open.
21. Unlock that account with `faillock`.
22. Raise `nofile` to 65536 for a systemd service, and explain why `limits.conf` alone would not do it.
23. On RHEL, make a PAM change through `authselect` rather than by editing `system-auth`.

## auditd

24. Add a persistent watch on `/etc/sudoers` and prove a change is recorded.
25. Add a rule that records file deletions by real users, then find out who deleted a test file.
26. Follow one `--session` id from login through to every command run.
27. Make the rule set immutable with `-e 2`, then try to add a rule.
28. Produce a failed-authentication summary for the last 24 hours with `aureport`.

## Integrity

29. Build an AIDE baseline, add a setuid binary, and show the check detects it.
30. Run `rpm -Va` (or `debsums -c`) and explain every line it prints.
31. Find every setuid binary, save the list as a baseline, and `diff` against it later.
32. Make a log file append-only and show that `truncate` fails on it.

## Intrusion prevention

33. Turn off password authentication for SSH, after proving keys work in a separate session.
34. Rate-limit SSH at the firewall, on both a RHEL and an Ubuntu host.
35. Configure fail2ban for sshd, trigger a ban from another address, and unban it.
36. Run `fail2ban-regex` against a custom filter and get it matching real lines.
37. Explain, in one sentence each, what fail2ban stops that faillock does not, and the reverse.

## Encryption

38. Create a GPG key with an expiry and a revocation certificate.
39. Encrypt a file to someone else's public key and confirm **you** cannot decrypt it.
40. Sign a file, verify it, and explain the "not certified with a trusted signature" warning.
41. Encrypt a partition with LUKS, add a keyfile, back up the header, and unlock it at boot via `/etc/crypttab`.
42. Give a systemd service a secret with `LoadCredentialEncrypted=` and show it is not visible in `/proc/<pid>/environ`.

## Hardening and logging

43. Make the journal persistent, cap it at 2 GB, reboot, and prove with `--list-boots` that it survived.
44. Forward logs to a second host over TCP with a disk queue. Stop the collector, generate messages, restart it, and confirm nothing was lost.
45. Run an OpenSCAP scan against a CIS profile and read the HTML report.
46. Generate the Ansible remediation for that profile, read it, and apply three rules you agree with.
47. Score a service with `systemd-analyze security`, harden the unit, and score it again.
48. Set a GRUB password and confirm that editing the kernel line now prompts for it.
49. Mount `/tmp` with `noexec,nosuid,nodev` and demonstrate that a binary there will not run.
50. Write and run the `harden-check.sh` script from the hardening section on a fresh VM, fix every failure, and get a clean pass.

**Tasks 2, 5, 6, 14, 19, 24, 33 and 43 are the ones most likely to appear in some form on RHCSA.** Tasks 45–50 are what the job actually looks like.

## Which gate is it? — a drill

For each symptom, name the layer before you touch anything.

| Symptom | Layer |
| --- | --- |
| `Permission denied` reading a file, `ls -l` looks fine | **MAC** — check `ls -lZ` and `ausearch` |
| `Permission denied` and `ausearch` is empty | **DAC** — check mode, owner, and the parent directories |
| Service will not bind to a port | **SELinux port label** |
| Connection times out from another host | **firewall** |
| Connection refused from another host | **nothing is listening**, or bound to loopback |
| `user is not in the sudoers file` | **authorisation** |
| Login refused with the correct password | **PAM** — faillock, `AllowGroups`, expired account |
| 503 from a reverse proxy, "Permission denied" in the log | **SELinux boolean** |
| Worked yesterday, broken after an update | a `chcon` label lost to a relabel, or a generated file overwritten |

## Command index for this chapter

| Job | Command |
| --- | --- |
| SELinux mode | `getenforce`, `sestatus` |
| File context | `ls -lZ`, `matchpathcon -V` |
| Fix a label permanently | `semanage fcontext -a -t TYPE 'PATH(/.*)?'` then `restorecon -Rv` |
| Booleans | `getsebool -a`, `setsebool -P` |
| Port labels | `semanage port -a -t TYPE -p tcp PORT` |
| Denials | `ausearch -m avc -ts recent -i` |
| Why denied | `audit2why`, `sealert -a /var/log/audit/audit.log` |
| Export SELinux changes | `semanage export -f -` |
| AppArmor status | `aa-status`, `aa-unconfined` |
| AppArmor reload | `apparmor_parser -r /etc/apparmor.d/PROFILE` |
| Check sudo rights | `sudo -l`, `sudo -l -U user` |
| Edit sudoers | `visudo`, `visudo -c` |
| Effective SSH config | `sshd -T` |
| PAM profile (RHEL) | `authselect current`, `authselect apply-changes` |
| Locked accounts | `faillock`, `faillock --user X --reset` |
| Audit rules | `auditctl -l`, `augenrules --load` |
| Audit search | `ausearch -k KEY -ts today -i` |
| Audit summary | `aureport -au --failed --summary -i` |
| Package integrity | `rpm -Va`, `debsums -c` |
| File integrity | `aide --check` |
| setuid audit | `find / -xdev -perm -4000 -type f` |
| Capabilities | `getcap -r /`, `setcap` |
| Persistent journal | `mkdir /var/log/journal` + restart journald |
| Journal proof | `journalctl --list-boots` |
| Compliance scan | `oscap xccdf eval --profile ... --report r.html` |
| Service exposure | `systemd-analyze security UNIT` |
| Crypto policy | `update-crypto-policies --show` |

## The ten mistakes that cost the most

1. `setenforce 0` as a "fix".
2. `chcon` instead of `semanage fcontext` + `restorecon`.
3. `setsebool` without `-P`.
4. Opening the firewall but not labelling the port, or the reverse.
5. Editing sudoers without `visudo`.
6. Disabling SSH password authentication before proving keys work.
7. Hand-editing a generated file (`system-auth` on RHEL, a shipped AppArmor profile).
8. Audit rules added with `auditctl` and never written to `rules.d/`.
9. A journal that is still volatile when the task said to preserve it.
10. Testing only that the allowed thing works, never that the forbidden thing fails.
