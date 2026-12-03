# System hardening

## Crypto policies (RHEL 8+)

A single switch that sets the acceptable algorithms for **OpenSSL, GnuTLS, NSS, OpenSSH, Java and libkrb5 at once**. It is the easiest large security win on a Red Hat system.

```bash
sudo update-crypto-policies --show
#   DEFAULT

sudo update-crypto-policies --set DEFAULT
sudo update-crypto-policies --set FUTURE        # stricter; may break old clients
sudo update-crypto-policies --set FIPS          # requires fips-mode-setup
sudo update-crypto-policies --set LEGACY        # for talking to ancient systems
sudo update-crypto-policies --set DEFAULT:SHA1  # DEFAULT plus a sub-policy
sudo update-crypto-policies --set DEFAULT:NO-SHA1
```

| Policy | Allows |
| --- | --- |
| `LEGACY` | TLS 1.0+, SHA-1, RSA 1024 — for interoperability only |
| **`DEFAULT`** | **TLS 1.2+, RSA 2048, no SHA-1 signatures — the sane baseline** |
| `FUTURE` | TLS 1.2+, RSA 3072, much stricter — expect breakage |
| `FIPS` | only FIPS 140 validated algorithms |

**Changing the policy affects every TLS-using service at once.** Setting `FUTURE` and finding that an old monitoring agent can no longer connect is normal; test it before rolling it out.

```bash
# A custom sub-policy
sudo tee /etc/crypto-policies/policies/modules/NO-WEAKSSH.pmod >/dev/null <<'EOF'
ssh_cipher = -3DES-CBC
ssh_group = -FFDHE-2048
EOF
sudo update-crypto-policies --set DEFAULT:NO-WEAKSSH
sudo systemctl reload sshd

# FIPS mode - a reboot is required
sudo fips-mode-setup --check
sudo fips-mode-setup --enable && sudo reboot
```

Debian has no equivalent single switch; you configure each service's ciphers individually.

## OpenSCAP and compliance scanning

SCAP is a standard for machine-readable security baselines. `oscap` scans against one and tells you exactly what fails and how to fix it.

```bash
sudo dnf install -y openscap-scanner scap-security-guide        # RHEL
sudo apt install -y libopenscap8 ssg-debderived                 # Debian/Ubuntu

# What profiles are available?
oscap info /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
#   Profiles:
#     xccdf_org.ssgproject.content_profile_cis
#     xccdf_org.ssgproject.content_profile_cis_server_l1
#     xccdf_org.ssgproject.content_profile_stig
#     xccdf_org.ssgproject.content_profile_pci-dss
#     xccdf_org.ssgproject.content_profile_standard

# Scan
sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  --results /tmp/scan-results.xml \
  --report /tmp/scan-report.html \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml

# Read the report
firefox /tmp/scan-report.html
sudo oscap xccdf generate report /tmp/scan-results.xml > /tmp/report.html
```

```
Title   Ensure sudo is installed
Rule    xccdf_org.ssgproject.content_rule_package_sudo_installed
Result  pass

Title   Disable SSH root login
Rule    xccdf_org.ssgproject.content_rule_sshd_disable_root_login
Result  fail
```

**`oscap` can also generate the fix for you**, as a shell script or an Ansible playbook.

```bash
# A remediation script
sudo oscap xccdf generate fix \
  --fix-type bash \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml > remediate.sh

# An Ansible playbook - better, because it is idempotent and reviewable
sudo oscap xccdf generate fix \
  --fix-type ansible \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml > remediate.yml

less remediate.yml                    # READ IT BEFORE RUNNING IT
ansible-playbook -i localhost, -c local --check remediate.yml
```

**Never run generated remediation blind.** A CIS Level 2 profile will disable services you need, lock accounts, and set `disk_full_action = HALT` on auditd. Read it, pick what applies, and apply it deliberately.

```bash
# Scan from Ansible across a fleet
ansible all -m ansible.builtin.command \
  -a "oscap xccdf eval --profile cis_server_l1 --results /tmp/r.xml \
      /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml" -b
ansible all -m ansible.builtin.fetch -a "src=/tmp/r.xml dest=/tmp/scans/"
```

## The practical hardening checklist

Work through this on any new server. Each item has a verification command.

**Accounts**

```bash
# Exactly one UID 0
awk -F: '$3==0{print $1}' /etc/passwd

# No empty passwords
sudo awk -F: '$2==""{print $1}' /etc/shadow

# System accounts cannot log in
awk -F: '$3<1000 && $7 !~ /nologin|false|sync|shutdown|halt/{print $1, $7}' /etc/passwd

# Lock unused accounts
sudo usermod -L -e 1 olduser

# Password ageing applied
sudo chage -l alice
grep -E '^PASS_(MAX|MIN|WARN)_' /etc/login.defs

# Root password locked (where sudo is used exclusively)
sudo passwd -S root
```

**Authentication**

```bash
sudo sshd -T | grep -iE 'permitrootlogin|passwordauthentication|permitemptypasswords'
sudo authselect current
sudo faillock
grep -E '^(minlen|minclass)' /etc/security/pwquality.conf
```

**Network**

```bash
sudo ss -tulpn                                    # what is listening, and why?
sudo firewall-cmd --list-all || sudo ufw status verbose
sysctl net.ipv4.ip_forward                        # 0 unless this is a router
sudo sysctl -a 2>/dev/null | grep -E 'accept_redirects|accept_source_route|rp_filter'
```

**Filesystem**

```bash
# Separate partitions with restrictive options
findmnt -t xfs,ext4 -o TARGET,OPTIONS
#   /tmp      rw,nosuid,nodev,noexec
#   /var/tmp  rw,nosuid,nodev,noexec
#   /home     rw,nosuid,nodev

# Add them if missing
sudo sed -i 's#\(/tmp.*defaults\)#\1,nosuid,nodev,noexec#' /etc/fstab
sudo mount -o remount /tmp

# No world-writable files, no unowned files
sudo find / -xdev -type f -perm -0002 2>/dev/null | wc -l
sudo find / -xdev \( -nouser -o -nogroup \) 2>/dev/null | wc -l
```

| Mount option | Stops |
| --- | --- |
| `noexec` | running binaries from that filesystem |
| `nosuid` | setuid bits being honoured |
| `nodev` | device nodes being interpreted |

**`/tmp` with `noexec,nosuid,nodev` blocks a large class of exploit.** An attacker who gets a file written to `/tmp` cannot execute it there.

**Services**

```bash
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled
sudo systemctl disable --now <anything you do not need>

# Harden a unit you do keep
systemd-analyze security sshd.service
#   Overall exposure level for sshd.service: 9.6 UNSAFE
systemd-analyze security
```

**`systemd-analyze security` scores every service** and lists exactly which sandboxing option would improve it. It is the fastest way to find the unit that is running with far more privilege than it needs.

```ini
# A hardened unit
[Service]
User=myapp
Group=myapp
NoNewPrivileges=true
PrivateTmp=true
PrivateDevices=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
ReadWritePaths=/var/lib/myapp /var/log/myapp
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
RestrictNamespaces=true
RestrictSUIDSGID=true
LockPersonality=true
MemoryDenyWriteExecute=true
SystemCallArchitectures=native
SystemCallFilter=@system-service
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart myapp
systemd-analyze security myapp.service
#   Overall exposure level for myapp.service: 1.8 OK
```

**Updates**

```bash
sudo dnf -q check-update
sudo dnf updateinfo list security
sudo dnf install -y dnf-automatic
sudo sed -i 's/^apply_updates.*/apply_updates = yes/;s/^upgrade_type.*/upgrade_type = security/' \
  /etc/dnf/automatic.conf
sudo systemctl enable --now dnf-automatic-install.timer

# Debian
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
cat /etc/apt/apt.conf.d/50unattended-upgrades

# Reboot needed?
sudo needs-restarting -r                 # RHEL
[[ -f /var/run/reboot-required ]] && cat /var/run/reboot-required   # Debian
sudo dnf needs-restarting -s             # which services need restarting
```

**Automatic security updates are the highest-value, lowest-effort control on this list.** Most compromises exploit something patched months earlier.

**Logging and monitoring**

```bash
systemctl is-active auditd rsyslog systemd-journald
sudo auditctl -l | wc -l
journalctl --disk-usage
grep -E '^(Storage|SystemMaxUse)' /etc/systemd/journald.conf
```

**Boot**

```bash
# GRUB password, so nobody edits the kernel line to get a root shell
sudo grub2-setpassword
sudo grub2-mkconfig -o /boot/grub2/grub.cfg          # RHEL BIOS
sudo grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg # RHEL UEFI
# Debian: edit /etc/grub.d/40_custom, then update-grub

# Single-user mode should ask for the root password
grep -i sulogin /usr/lib/systemd/system/rescue.service

# Secure Boot
sudo mokutil --sb-state
#   SecureBoot enabled
```

**Without a GRUB password, physical access is root access.** Anyone at the console can edit the kernel command line, add `init=/bin/bash`, and skip every control in this chapter.

## A complete hardening run

```bash
#!/usr/bin/env bash
# harden-check.sh - report, do not change. Run before and after hardening.
set -uo pipefail

fail=0
ck() {  # ck "description" "command" "expected-substring"
    local out; out=$(eval "$2" 2>/dev/null || true)
    if [[ "$out" == *"$3"* ]]; then
        printf '  PASS  %s\n' "$1"
    else
        printf '  FAIL  %s (got: %s)\n' "$1" "${out:0:40}"; fail=1
    fi
}

echo "=== Mandatory access control ==="
ck "SELinux enforcing"        "getenforce"                              "Enforcing"

echo "=== SSH ==="
ck "root login disabled"      "sshd -T | awk '/^permitrootlogin/{print \$2}'"        "no"
ck "password auth disabled"   "sshd -T | awk '/^passwordauthentication/{print \$2}'" "no"
ck "MaxAuthTries <= 4"        "sshd -T | awk '/^maxauthtries/{print \$2}'"           "3"

echo "=== Accounts ==="
ck "one UID 0"                "awk -F: '\$3==0{print \$1}' /etc/passwd | wc -l"      "1"
ck "no empty passwords"       "awk -F: '\$2==\"\"{print}' /etc/shadow | wc -l"       "0"

echo "=== Services ==="
ck "firewall running"         "systemctl is-active firewalld"           "active"
ck "auditd running"           "systemctl is-active auditd"              "active"
ck "forwarding off"           "sysctl -n net.ipv4.ip_forward"           "0"

echo "=== Filesystem ==="
ck "/tmp noexec"              "findmnt -no OPTIONS /tmp"                "noexec"
ck "no world-writable files"  "find / -xdev -type f -perm -0002 2>/dev/null | wc -l" "0"

echo
(( fail )) && { echo "FAILURES present"; exit 1; } || echo "all checks passed"
```

```bash
sudo ./harden-check.sh
#   === Mandatory access control ===
#     PASS  SELinux enforcing
#   === SSH ===
#     PASS  root login disabled
#     PASS  password auth disabled
#     FAIL  MaxAuthTries <= 4 (got: 6)
#   ...
```

## Hardening with Ansible

```yaml
- name: Baseline hardening
  hosts: all
  become: true
  tasks:
    - name: SELinux enforcing
      ansible.posix.selinux:
        policy: targeted
        state: enforcing

    - name: Kernel hardening
      ansible.posix.sysctl:
        name: "{{ item.name }}"
        value: "{{ item.value }}"
        sysctl_set: true
        sysctl_file: /etc/sysctl.d/99-hardening.conf
        reload: true
      loop:
        - { name: net.ipv4.conf.all.rp_filter,        value: '1' }
        - { name: net.ipv4.conf.all.accept_redirects, value: '0' }
        - { name: net.ipv4.tcp_syncookies,            value: '1' }
        - { name: kernel.randomize_va_space,          value: '2' }
        - { name: kernel.dmesg_restrict,              value: '1' }
        - { name: fs.suid_dumpable,                   value: '0' }

    - name: SSH hardening
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/10-hardening.conf
        mode: '0600'
        validate: '/usr/sbin/sshd -t -f %s'
        content: |
          PermitRootLogin no
          PasswordAuthentication no
          MaxAuthTries 3
          ClientAliveInterval 300
          ClientAliveCountMax 2
      notify: Reload sshd

    - name: Crypto policy
      ansible.builtin.command: update-crypto-policies --set DEFAULT
      register: cp
      changed_when: "'already' not in cp.stdout"

  handlers:
    - name: Reload sshd
      ansible.builtin.service:
        name: sshd
        state: reloaded
```

Red Hat also ships supported system roles for this:

```bash
sudo dnf install -y rhel-system-roles
ls /usr/share/doc/rhel-system-roles/ | grep -E 'selinux|firewall|ssh|timesync'
```

## Exam traps

1. **Running generated remediation blind** and disabling something you needed.
2. **Setting `FUTURE` crypto policy** without testing client compatibility.
3. **No GRUB password**, leaving console access equal to root.
4. **`noexec` on `/tmp` breaking a package installer** that stages there — test it.
5. **Hardening a unit so far it cannot write its own data** — `ReadWritePaths` is required.
6. **Not re-running the check after hardening.**
7. **Forgetting `needs-restarting`** after an update, so the patched library is not actually in use.
