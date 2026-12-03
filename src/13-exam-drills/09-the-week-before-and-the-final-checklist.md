# The week before, and the final checklist

## The seven days

One focused session a day on a VM you can revert. **Every day ends with a reboot and a verification pass**, because that is the habit the exam actually tests.

| Day | Focus | The session |
| --- | --- | --- |
| **7** | Storage | Build a VG from two disks, grow an LV with `-r`, add swap, set quotas, mount by UUID. Destroy it. Do it again. |
| **6** | Boot and recovery | Reset the root password four times. Break `/etc/fstab` and recover. Boot to rescue, emergency and multi-user. Rebuild the initramfs. |
| **5** | SELinux and services | The full task 24 pattern five times: config, `semanage port`, `semanage fcontext` + `restorecon`, firewall, prove it. |
| **4** | Users, sudo, ACLs, scheduling | Users with ageing, a sudoers drop-in, a default ACL, a cron job and the equivalent timer. |
| **3** | Networking | Static addressing, hostname, firewall, SSH hardening, and the layer-by-layer diagnosis from a deliberately broken box. |
| **2** | **The full mock, timed** | The LFCS or RHCSA paper in this chapter. Reboot. Mark it. Debrief honestly. |
| **1** | **Only the misses** | Redo every task you lost marks on, nothing else. Then stop. |

**Do not learn anything new on day 1.** Fixing the gaps you know about is worth more than adding a topic you will not retain.

## What to commit to memory

Most of this manual can be looked up with `man`. These cannot, because under pressure you will not think to look.

```
THE RECOVERY SEQUENCE
  GRUB -> e -> append:  rd.break enforcing=0  -> Ctrl-X
  mount -o remount,rw /sysroot
  chroot /sysroot
  passwd root
  exit ; exit
  (booted) restorecon -v /etc/shadow ; setenforce 1

THE FSTAB SEQUENCE
  blkid                       get the UUID
  vi /etc/fstab               UUID=... /mnt fstype defaults,nofail 0 0
  findmnt --verify
  systemctl daemon-reload
  mount -a                    SILENCE means correct

THE SERVICE-ON-A-NEW-PORT SEQUENCE
  1. the service config        Listen 8299
  2. semanage port -a -t http_port_t -p tcp 8299
  3. semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?' ; restorecon -Rv /web
  4. firewall-cmd --permanent --add-port=8299/tcp ; firewall-cmd --reload
  5. systemctl enable --now httpd ; curl http://localhost:8299

THE GROW SEQUENCE
  lvextend -r -L 10G /dev/vg/lv        -r or it does not count
  df -h /mnt                           df is the proof, not lvs

THE FLAGS THAT BITE
  usermod -aG    never plain -G
  lvextend -r    never without it
  setsebool -P   never without it
  firewall-cmd --permanent  AND  --reload
  semanage port -m  when the port is already claimed
  mount module:  state: mounted, not present
  chmod 2775 = setgid,  chmod 1777 = sticky,  chmod 3775 = both
```

**Write that page out from memory once, the day before.** If anything is missing, that is what to practise.

## The three verification reflexes

If you remember nothing else:

1. **After any `fstab` change** → `findmnt --verify`, `systemctl daemon-reload`, `mount -a`.
2. **After mounting a filesystem over a labelled directory** → `restorecon -Rv <dir>`.
3. **Before the end of the exam** → reboot, then `systemctl --failed`, `df -hT`, `swapon --show`, `ip -br a`, `getenforce`, `firewall-cmd --list-all`.

## The day before

- **Confirm the logistics**: the exam time in *your* time zone, what ID is required, and how the proctoring software gets installed. Install and test it the day before, not an hour before.
- **Test the machine you will sit it on.** Webcam, microphone, a wired connection if you have one, a clear desk.
- **Read the official objective list once more**, on the official page, and tick off anything you have not practised.
- **Do not take a mock exam.** A bad score the night before changes nothing except your confidence.
- **Sleep.** A three-hour practical exam is an endurance event.

## The last hour before the exam

- Close every application. The LFCS secure browser requires it.
- Have water. You cannot usually leave the desk.
- Read the recovery sequence above one last time.
- Decide your time budget now, in clock times, not elapsed minutes: *"read until 09:10, sweep 1 until 10:00, reboot at 10:35."* Write those three times on the whiteboard the proctor allows, if one is allowed.

## The first five minutes of the exam

```bash
sudo -i
:> /root/notes
hostnamectl; ip -br a; lsblk; df -hT; getenforce; systemctl --failed
# then READ ALL THE TASKS and bucket them before touching anything
```

## The last fifteen minutes

```bash
# 1. Reboot every host you worked on
sudo reboot

# 2. Then walk the checklist
systemctl --failed            # empty
df -hT                        # every mount present
swapon --show                 # swap present
findmnt --verify              # fstab sane
ip -br a; ip r                # network survived
resolvectl status             # DNS survived
getenforce                    # Enforcing
firewall-cmd --list-all       # rules present
systemctl is-active <each service you configured>
systemctl is-enabled <each service you configured>
id <each user you created>
sudo -l -U <each user with a sudo rule>
crontab -l -u <user>; systemctl list-timers
journalctl -b -p err --no-pager | head

# 3. Re-read the task list, slowly, one more time.
```

**That final re-read is the highest-value ten minutes of the exam.** Every experienced candidate has a story about the second sentence of a task they never noticed.

## After the exam

Results for LFCS usually arrive within 24 hours; Red Hat's typically within three business days. Either way:

- **Write down, immediately, every task you were unsure of.** Memory of an exam decays within hours, and that list is the entire study plan for a retake.
- **If you passed**, the certification is valid for three years. Put the expiry in a calendar now, with a six-month warning.
- **If you did not**, you will have a score report by objective area. The two or three weakest areas are the whole retake plan. Most people who fail pass the second attempt comfortably, and the usual gap is persistence and verification rather than knowledge.

## Beyond the exam

The certification is a floor, not a ceiling. The things that make the difference at work are not on any objective list:

| Habit | Why |
| --- | --- |
| Read the log before guessing | `journalctl -xeu <unit>` answers most questions faster than any theory |
| Test the config before restarting | `sshd -t`, `httpd -t`, `nginx -t`, `visudo -c`, `findmnt --verify` |
| Change one thing at a time | Two changes and a fix tells you nothing about which worked |
| Write down what you did | Six months later, you are the one who has to understand it |
| Make it idempotent | A thing you can run twice safely is a thing you can automate |
| Restore from a backup on purpose | An untested backup is a hope, not a backup |
| Prefer the file over the runtime | The machine will reboot, and it will not be when you planned |

**That last line is the whole manual in one sentence.** Everything in these thirteen chapters — `fstab` over `mount`, `sysctl.d` over `sysctl -w`, `enable --now` over `start`, `--permanent` over a runtime rule, `semanage` over `chcon`, a playbook over a shell session — is the same idea: configure the thing that survives, then prove it did.

Good luck. Go break a VM.
