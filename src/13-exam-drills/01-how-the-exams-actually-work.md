# How the exams actually work

The logistics are part of the exam. Candidates lose marks to the environment — a closed tab, a missing persistence step, a nested SSH session — far more often than to a command they did not know.

## The three exams side by side

|  | **LFCS** | **RHCSA (EX200)** | **RHCE (EX294)** |
| --- | --- | --- | --- |
| Awarded by | The Linux Foundation | Red Hat | Red Hat |
| Format | performance-based, CLI | performance-based, CLI | performance-based, CLI |
| Duration | **about 2 hours** | **about 3 hours** | **about 4 hours** |
| Tasks | **17–20** | typically 15–20 | typically 15–20 |
| Pass mark | **67%** | **210 of 300 (70%)** | **210 of 300 (70%)** |
| Platform | RHEL-family or Ubuntu, **your choice** | RHEL only (**RHEL 10** at present) | RHEL only |
| Subject | general Linux administration | RHEL administration | **Ansible automation** |
| Internet | **no** | **no** | **no** |
| Own notes | **no** | **no** | **no** |
| Installed man pages and `/usr/share/doc` | **yes** | **yes** | **yes** |
| Validity | 3 years | 3 years | 3 years |
| Retake | included on some bundles | purchased separately | purchased separately |

**Always confirm the duration, pass mark and product version on the official page when you book.** Red Hat revises exams with each major RHEL release, and the Linux Foundation updates its domain weightings periodically. The two pages to trust are `training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/` and `redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam`.

## The one rule that decides most results

**Every configuration must survive a reboot, unattended.**

The grader does not watch you work. It reboots the machine and inspects the result. So:

```bash
# This scores ZERO                         # This scores
mount /dev/vg/data /data                   echo 'UUID=... /data xfs defaults 0 0' >> /etc/fstab
sysctl -w vm.swappiness=10                 echo 'vm.swappiness=10' > /etc/sysctl.d/99-x.conf
systemctl start httpd                      systemctl enable --now httpd
setenforce 1                               # edit /etc/selinux/config: SELINUX=enforcing
ip addr add 10.0.0.5/24 dev eth0           nmcli con mod eth0 ipv4.addresses 10.0.0.5/24
swapon /dev/vg/swap                        echo '/dev/vg/swap swap swap defaults 0 0' >> /etc/fstab
export EDITOR=vim                          # put it in /etc/profile.d/ or ~/.bashrc
chcon -t httpd_sys_content_t /web          semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
```

**The right-hand column is the exam.** Build the habit now: configure the file, then activate, then verify, then reboot and verify again. That sequence appears in every drill in this chapter.

## The LFCS environment

The exam runs in the **PSI Secure Browser**, a locked-down Chrome. Practical consequences:

- **No other application or browser window may be open.** Close everything before you start.
- **`Ctrl-W` closes the browser tab.** In a terminal `Ctrl-W` normally deletes the previous word, so this is a real hazard. The exam provides **`Ctrl-Alt-W`** for the terminal's word-delete instead. Train yourself off `Ctrl-W` before exam day, or use `Ctrl-Backspace` / `Esc Backspace`.
- **Copy and paste are `Ctrl-Shift-C` and `Ctrl-Shift-V`**, not `Ctrl-C` / `Ctrl-V`. `Ctrl-C` in a terminal sends `SIGINT`, as always.
- **Do not kill the `certerminal` process.** Doing so ends the session. A careless `pkill -f term` or `killall` can do it.
- **`sudo -i` gives you root** on any exam host. You do not need a root password.
- **Do not reboot the base system** — the machine the browser runs on. You may reboot the task hosts you SSH into, and you should.
- **Nested SSH is not supported.** Work on one host, then `exit` back to base before connecting to the next. Hopping host A → host B directly will bite you.
- **Do not block ports 8080/tcp, 4505/tcp or 4506/tcp.** The grading infrastructure uses them. A blanket `firewall-cmd --set-default-zone=drop` or an `iptables -P INPUT DROP` can end your exam quietly. Any firewall task should be done with explicit rules, not a default-deny sweep.
- **You choose your distribution** when the exam starts — a RHEL-family system or Ubuntu. Choose the one you have practised on, and know that the choice fixes the toolset for the whole exam: `dnf` and `firewalld`, or `apt` and `ufw`.

## The Red Hat environment

- **No internet, no notes, no books**, hard copy or electronic. The documentation shipped with the product is normally available; confirm when you book.
- You are given one or more RHEL systems, usually as virtual machines you have console access to, **and you may reboot them.** You should, at least once, before you finish.
- **You may be asked to set the root password yourself** as the first task, or given it. Either way, the password-reset procedure from the Performance chapter can be needed if you lock yourself out — which candidates do.
- Tasks are mostly **independent**, but not entirely: a storage task may depend on a disk you created earlier, and a web-server task may depend on a firewall task. Read the whole list before starting so you see the dependencies.
- **Partial credit within a task is rare.** A task worth 15 marks that works except for the firewall rule often scores nothing.

## What "performance-based" changes about studying

| Multiple-choice habit | Performance-based reality |
| --- | --- |
| Recognise the right answer | Produce the right end state |
| Knowing *that* `nmcli` sets an IP | Typing the full `nmcli con mod` line from memory |
| Reading about LVM | Having grown a filesystem and rebooted to check |
| Memorising option lists | Finding an option in `man` in 20 seconds |
| Studying alone at a desk | Breaking a VM and fixing it |

**The single best preparation is a scratch VM and the drills in this chapter.** Not videos, not flashcards, not reading this manual again.

```bash
# A practice lab in five commands (on any Linux host with KVM)
sudo dnf install -y libvirt virt-install virt-manager   # RHEL family
sudo apt install -y libvirt-daemon-system virtinst      # Debian family
sudo systemctl enable --now libvirtd

# Build a RHEL-family VM with two spare disks for storage practice
sudo virt-install --name lab1 --memory 2048 --vcpus 2 \
  --disk size=20 --disk size=5 --disk size=5 \
  --location /path/to/rocky.iso --os-variant rhel9.0 \
  --graphics none --console pty,target_type=serial \
  --extra-args 'console=ttyS0'

# Snapshot it BEFORE each drill, so you can break it freely
sudo virsh snapshot-create-as lab1 clean "pristine install"
sudo virsh snapshot-revert lab1 clean      # reset in seconds
```

**The two spare disks matter.** Half the storage objectives need unpartitioned block devices to work on, and `losetup`-backed loop files are not a faithful substitute for partitioning, LVM and `fstab` practice.

```bash
# If you cannot run VMs, loop devices get you most of the storage practice
sudo truncate -s 2G /var/tmp/disk1.img
sudo losetup -fP --show /var/tmp/disk1.img
#   /dev/loop0
# Now /dev/loop0 behaves like a disk for fdisk, pvcreate, mkfs...
sudo losetup -d /dev/loop0                 # release it
```

## Troubleshooting the exam environment

| Problem | What to do |
| --- | --- |
| The terminal tab vanished | You pressed `Ctrl-W`. Reopen from the exam interface; your hosts are untouched. |
| Paste does nothing | Use `Ctrl-Shift-V`, not `Ctrl-V`. |
| "Permission denied" everywhere | You are not root. `sudo -i`. |
| SSH to the next host refuses | You are still on a task host. `exit` first; nested SSH is unsupported. |
| The exam interface stops responding | You may have blocked 8080/4505/4506 or killed `certerminal`. Flag it with the proctor immediately. |
| A task mentions a package you do not have | Install it from the distribution's own repositories; that is allowed. |
| You cannot remember an option | `man <cmd>`, then `/` to search inside it. This is allowed and expected. |
| You locked out root | Use `rd.break`. See the Performance chapter. |

## Exam traps

1. **Configuring at runtime and never persisting it.** The single most common cause of a failed practical exam.
2. **Never rebooting during the exam**, so you never find out that task 4 does not survive one.
3. **`Ctrl-W` in the LFCS terminal**, closing the tab.
4. **A default-deny firewall change** that blocks the grading ports.
5. **Nested SSH** on LFCS, leaving you confused about which host you are on.
6. **Rebooting the LFCS base system** rather than a task host.
7. **Choosing a distribution on LFCS you have not practised on**, then reaching for `apt` on a RHEL box.
8. **Assuming partial credit.** Finish tasks completely; a half-done task is usually worth zero.
9. **Not reading all the tasks first**, and so missing that task 12 depends on task 3.
10. **Bringing notes.** Both exams forbid them, and attempting it risks the certification itself.

**Sources:**

- [LFCS and LFCE exam instructions — Linux Foundation](https://docs.linuxfoundation.org/tc-docs/certification/instructions-lfcs-and-lfce)
- [LFCS certification page — Linux Foundation Training](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/)
- [EX200 Red Hat Certified System Administrator exam — Red Hat](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [RHCSA exam objectives — Red Hat](https://www.redhat.com/training/courses/ex200/examobjective)
