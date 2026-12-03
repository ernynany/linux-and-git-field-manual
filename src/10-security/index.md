# Security, SELinux & AppArmor


Security is woven through both exams rather than sitting in one domain. RHCSA names **"manage SELinux port labels"**, **"create and use file access control lists"**, **"configure key-based authentication for SSH"** and **"restrict network access using firewall-cmd"**. LFCS covers it under Essential Commands and Operations and Deployment. In the job, it is most of what separates a machine that survives contact with the internet from one that does not.

Two things are worth stating before the detail.

**SELinux is not optional on Red Hat systems, and disabling it is not a fix.** Every RHCSA task that touches a non-default path, a non-standard port or a service reaching the network has an SELinux component, and the grader checks that SELinux is still `enforcing`. A task you "solved" by running `setenforce 0` scores zero. The same instinct causes real outages: a team disables SELinux to make something work, and two years later an exploit that SELinux would have contained runs unimpeded.

**Permissions and SELinux are two independent gates, and a request must pass both.** Standard Unix permissions (DAC — discretionary access control) ask "does this user own it, or have the right group or mode?" SELinux (MAC — mandatory access control) asks "is this *process type* allowed to touch this *file type*?" A file can be mode `0777` and still be unreadable because the labels do not match, which is exactly why `ls -l` looking fine is not evidence of anything. Get into the habit of `ls -lZ`.

## In this chapter

- [The Linux security model](01-the-linux-security-model.md)
- [SELinux concepts](02-selinux-concepts.md)
- [SELinux file contexts](03-selinux-file-contexts.md)
- [SELinux booleans and ports](04-selinux-booleans-and-ports.md)
- [SELinux troubleshooting](05-selinux-troubleshooting.md)
- [AppArmor](06-apparmor.md)
- [sudo and privilege escalation](07-sudo-and-privilege-escalation.md)
- [PAM](08-pam.md)
- [auditd](09-auditd.md)
- [File integrity and permission auditing](10-file-integrity-and-permission-auditing.md)
- [Intrusion prevention](11-intrusion-prevention.md)
- [GPG and encryption at rest](12-gpg-and-encryption-at-rest.md)
- [System hardening](13-system-hardening.md)
- [Logging you can trust](14-logging-you-can-trust.md)
- [Security self-test](15-security-self-test.md)
