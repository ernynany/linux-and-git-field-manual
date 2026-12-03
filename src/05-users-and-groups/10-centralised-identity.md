# Centralised identity

Local accounts do not scale past a handful of machines. Every organisation of any size keeps identity in one place — Active Directory, FreeIPA or plain LDAP — and Linux hosts consult it.

## How name resolution is wired

`/etc/nsswitch.conf` decides where each kind of lookup goes, in order:

```bash
cat /etc/nsswitch.conf
```

```
passwd:     files sss systemd
shadow:     files sss
group:      files sss systemd
hosts:      files dns myhostname
netgroup:   sss
automount:  sss
```

`files` means the local `/etc` files; `sss` means SSSD, which in turn talks to the directory. The order matters: a local account shadows a directory one of the same name.

**This is why `getent` and `grep` differ.** `grep alice /etc/passwd` reads one file; `getent passwd alice` walks this list and finds directory accounts too.

```bash
getent passwd alice           # local or directory
getent passwd                 # everything - may be huge, or empty by design
getent group engineering
id alice@example.com
```

Many directory setups deliberately do not enumerate, so a bare `getent passwd` shows only local accounts while a specific lookup succeeds. That is normal, not a fault.

## SSSD

**SSSD** (System Security Services Daemon) is the standard client on both families. It handles LDAP, Kerberos, Active Directory and FreeIPA, caches credentials so logins work when the network is down, and plugs into both NSS and PAM.

```bash
# RHEL
sudo dnf install -y sssd sssd-tools realmd oddjob oddjob-mkhomedir adcli samba-common-tools
# Debian/Ubuntu
sudo apt install -y sssd sssd-tools realmd adcli packagekit libnss-sss libpam-sss
```

## Joining Active Directory — the short path

`realmd` automates almost all of it:

```bash
# 1. Prerequisites: time must be in sync, DNS must resolve the domain
sudo timedatectl set-ntp true
timedatectl                      # 'System clock synchronized: yes'
dig -t SRV _ldap._tcp.example.com

# 2. Discover the domain
sudo realm discover example.com

# 3. Join
sudo realm join --user=Administrator example.com
sudo realm join -v --user=Administrator --computer-ou='OU=Linux,DC=example,DC=com' example.com

# 4. Verify
realm list
id alice@example.com
getent passwd alice@example.com
sudo systemctl status sssd

# 5. Leave, if needed
sudo realm leave example.com
```

**Kerberos will not work if the clock is more than five minutes out**, and the failure message blames credentials rather than time. Check `timedatectl` first, always. The Networking chapter covers time synchronisation in full.

## Access control after joining

By default, joining a domain lets **every** domain account log in. Almost always you want the opposite:

```bash
sudo realm deny --all                                 # nobody by default
sudo realm permit alice@example.com bob@example.com   # named users
sudo realm permit -g 'Linux Admins'                   # a group
sudo realm permit --all                               # back to everyone

# Or in sssd.conf
# access_provider = simple
# simple_allow_groups = linux-admins, developers
```

And grant sudo to a domain group:

```bash
sudo visudo -f /etc/sudoers.d/domain-admins
```

```
%linux-admins@example.com ALL=(ALL) ALL
```

```bash
sudo chmod 0440 /etc/sudoers.d/domain-admins
sudo visudo -c
```

## Home directories for domain users

Directory accounts have no home directory on the local machine until something creates one:

```bash
# RHEL
sudo authselect enable-feature with-mkhomedir
sudo systemctl enable --now oddjobd

# Debian/Ubuntu
sudo pam-auth-update --enable mkhomedir

# Or directly in the PAM stack
# session optional pam_mkhomedir.so skel=/etc/skel umask=0077
```

Without this, a domain user logs in successfully and lands in `/` with no writable home — a confusing failure that looks like an authentication problem but is not.

## Useful `sssd.conf` settings

```bash
sudo vim /etc/sssd/sssd.conf
```

```
[sssd]
domains = example.com
config_file_version = 2
services = nss, pam

[domain/example.com]
id_provider = ad
access_provider = ad
ad_domain = example.com
krb5_realm = EXAMPLE.COM
realmd_tags = manages-system joined-with-adcli
cache_credentials = True
krb5_store_password_if_offline = True
default_shell = /bin/bash
fallback_homedir = /home/%u@%d
use_fully_qualified_names = False
ldap_id_mapping = True
```

Two settings people always change:

- **`use_fully_qualified_names = False`** lets users log in as `alice` rather than `alice@example.com`. Safe only when there is one domain.
- **`fallback_homedir = /home/%u`** drops the domain suffix from home-directory paths.

**`/etc/sssd/sssd.conf` must be mode `0600` and owned by root**, or SSSD refuses to start and says so only in the journal:

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
sudo systemctl restart sssd
```

After any change:

```bash
sudo systemctl restart sssd
sudo sss_cache -E                    # expire the whole cache
sudo sss_cache -u alice              # just one user
sudo rm -rf /var/lib/sss/db/*        # the nuclear option; stop sssd first
```

The cache is the single most common cause of "I changed it in AD and nothing happened".

## Plain LDAP, without AD

```
[domain/example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_default_bind_dn = cn=readonly,dc=example,dc=com
ldap_default_authtok = secret
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/pki/tls/certs/ca-bundle.crt
cache_credentials = True
```

```bash
# Test the directory directly, before blaming SSSD
ldapsearch -x -H ldaps://ldap.example.com -b 'dc=example,dc=com' '(uid=alice)'
ldapsearch -x -H ldap://ldap.example.com -b 'dc=example,dc=com' -s base
```

## Kerberos

```bash
kinit alice@EXAMPLE.COM          # get a ticket
klist                            # show tickets
klist -e                         # with encryption types
kdestroy                         # discard them
kinit -R                         # renew

cat /etc/krb5.conf
sudo klist -k /etc/krb5.keytab   # the machine's own keytab
```

The realm is conventionally the domain name in **uppercase**, and it is case-sensitive. `kinit alice@example.com` fails where `kinit alice@EXAMPLE.COM` succeeds.

## Troubleshooting, in order

```bash
# 1. Is sssd running?
sudo systemctl status sssd
sudo journalctl -u sssd -n 50

# 2. Does the lookup work at all?
getent passwd alice@example.com
id alice@example.com

# 3. Is it a cache problem?
sudo sss_cache -E && id alice@example.com

# 4. Is time in sync? Kerberos fails hard on skew
timedatectl

# 5. Does DNS resolve the domain's service records?
dig -t SRV _ldap._tcp.example.com
dig -t SRV _kerberos._udp.example.com

# 6. Is the machine still joined?
realm list
sudo adcli testjoin

# 7. Turn on debugging
# in sssd.conf, under [domain/...] and [sssd]:  debug_level = 6
sudo systemctl restart sssd
sudo tail -f /var/log/sssd/sssd_example.com.log

# 8. Is PAM wired up?
grep -r pam_sss /etc/pam.d/
authselect current           # RHEL
```

That ordering is deliberate: steps 3, 4 and 5 — cache, clock and DNS — account for the overwhelming majority of real failures.

## Exam traps

1. **Clock skew above five minutes** breaks Kerberos and the error does not mention time.
2. **No home directory** for domain users unless `mkhomedir` is enabled.
3. **`sssd.conf` not mode `0600`** — SSSD silently refuses to start.
4. **The SSSD cache** serves stale data. `sss_cache -E`.
5. **`realm join` permits everyone** by default. Follow with `realm deny --all` and explicit permits.
6. **`getent passwd` showing nothing** does not mean it is broken — enumeration is often disabled. Look up a specific user.
7. **`grep` on `/etc/passwd`** never sees directory accounts. Use `getent`.
