# netplan (Ubuntu) and systemd-networkd (Debian)

The Debian family has no single answer, which is exactly why LFCS tests it. Three systems coexist, and knowing which one is in charge on a given box is half the battle.

| System | Where you find it | Config |
| --- | --- | --- |
| **netplan** | Ubuntu 18.04+ (server and desktop) | `/etc/netplan/*.yaml` |
| **systemd-networkd** | Debian servers, Ubuntu's netplan backend | `/etc/systemd/network/*.network` |
| **ifupdown** | older Debian, still supported | `/etc/network/interfaces` |
| NetworkManager | Ubuntu Desktop, Debian desktop | nmcli, as above |

```bash
# Which one is actually running?
systemctl is-active NetworkManager systemd-networkd networking
ls /etc/netplan/ 2>/dev/null
ls /etc/systemd/network/ 2>/dev/null
cat /etc/network/interfaces 2>/dev/null
```

## netplan: the concept

**netplan is not a network manager.** It is a YAML front end that *generates* configuration for a **renderer** underneath — either `networkd` (servers) or `NetworkManager` (desktops). You write YAML; netplan writes the real config and tells the renderer to reload.

```bash
sudo netplan get                   # the merged, effective configuration
sudo netplan generate              # write the backend config, do not apply
sudo netplan apply                 # generate + apply
sudo netplan try                   # apply with a 120-second auto-rollback
sudo netplan status --all          # Ubuntu 23.04+: current state
sudo netplan info
```

**`netplan try` is the command that saves remote sessions.** It applies the change, waits 120 seconds for you to press Enter, and reverts if you do not — which is what happens if you have just cut off your own SSH connection.

## netplan: static IPv4 and IPv6

```yaml
# /etc/netplan/01-netcfg.yaml  -- MUST be mode 600 on Ubuntu 23.10+
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.1.10/24
        - "2001:db8:1::10/64"
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.0.0.0/8
          via: 192.168.1.254
          metric: 100
      nameservers:
        search: [example.com, lab.local]
        addresses: [1.1.1.1, 8.8.8.8]
      mtu: 1500
```

```bash
sudo chmod 600 /etc/netplan/01-netcfg.yaml
sudo netplan generate        # catches syntax errors without applying
sudo netplan try             # then Enter to keep
ip -brief addr show enp0s3
```

## netplan: DHCP

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true
      dhcp6: true
      dhcp4-overrides:
        use-dns: false          # keep my own DNS servers
        route-metric: 200
      nameservers:
        addresses: [1.1.1.1]
```

Matching several interfaces at once:

```yaml
network:
  version: 2
  ethernets:
    all-en:
      match:
        name: "en*"
      dhcp4: true
```

## netplan: YAML rules that catch everyone

| Rule | Why |
| --- | --- |
| **Spaces only, never tabs** | YAML rejects tabs outright |
| **Indentation is meaningful** | two spaces per level, consistently |
| **Files load in lexical order** | `01-` before `50-`; later files override |
| **`50-cloud-init.yaml` exists on cloud images** | your file must sort after it, or be edited instead |
| **Mode 600** | Ubuntu 23.10+ warns, future versions refuse |
| **Quote anything with a colon** | IPv6 addresses, `::/0` |

```bash
# Validate before you break the box
sudo netplan generate && echo "YAML OK"
sudo netplan --debug apply        # verbose, shows what it generated
ls /run/systemd/network/          # what netplan actually produced
```

**On a cloud VM, `/etc/netplan/50-cloud-init.yaml` is regenerated on every boot.** Either disable cloud-init's networking or put your config in a file that sorts later:

```bash
echo 'network: {config: disabled}' | \
  sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

## systemd-networkd (Debian, and under netplan)

```bash
sudo systemctl enable --now systemd-networkd
sudo systemctl enable --now systemd-resolved
networkctl status
networkctl list
networkctl status enp0s3
sudo networkctl reload           # re-read config without dropping links
sudo networkctl reconfigure enp0s3
```

```ini
# /etc/systemd/network/10-enp0s3.network
[Match]
Name=enp0s3

[Network]
Address=192.168.1.10/24
Gateway=192.168.1.1
DNS=1.1.1.1
DNS=8.8.8.8
Domains=example.com
IPv6AcceptRA=yes

[Route]
Destination=10.0.0.0/8
Gateway=192.168.1.254
Metric=100
```

For DHCP:

```ini
[Match]
Name=enp0s3

[Network]
DHCP=yes
```

```bash
sudo systemctl restart systemd-networkd
networkctl status enp0s3
```

`networkctl status` output is genuinely good — it shows the state, addresses, gateway, DNS and which config file matched, in one screen.

## ifupdown (older Debian)

```bash
# /etc/network/interfaces
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8
    dns-search example.com

# DHCP instead
# iface enp0s3 inet dhcp
```

```bash
sudo ifup enp0s3
sudo ifdown enp0s3
sudo systemctl restart networking
ifquery --list
```

`auto` means "bring this up at boot". Without it, the interface sits idle. `allow-hotplug` brings it up when the device appears instead.

## The same task, four ways

"Static `192.168.1.10/24`, gateway `192.168.1.1`, DNS `1.1.1.1`, persistent."

| System | Command or file |
| --- | --- |
| **RHEL / nmcli** | `nmcli con mod enp0s3 ipv4.method manual ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1` then `nmcli con up enp0s3` |
| **Ubuntu / netplan** | edit `/etc/netplan/01-netcfg.yaml`, then `netplan apply` |
| **Debian / networkd** | write `/etc/systemd/network/10-enp0s3.network`, then `systemctl restart systemd-networkd` |
| **Debian / ifupdown** | edit `/etc/network/interfaces`, then `ifup enp0s3` |

## Troubleshooting

```bash
# netplan
sudo netplan generate                  # syntax errors appear here
sudo netplan --debug apply 2>&1 | less
sudo journalctl -u systemd-networkd -n 50
ls -l /etc/netplan/                    # check ordering AND permissions

# networkd
networkctl status -a
sudo journalctl -u systemd-networkd -f
systemd-analyze verify /etc/systemd/network/10-enp0s3.network

# Two managers fighting
systemctl is-active NetworkManager systemd-networkd
```

| Symptom | Cause |
| --- | --- |
| `netplan apply` succeeds, nothing changes | another file sorts later and overrides |
| Settings revert at boot | cloud-init regenerating `50-cloud-init.yaml` |
| `Invalid YAML` | a tab character, or inconsistent indentation |
| Address appears then vanishes | both NetworkManager and networkd are running |
| Config ignored entirely | `[Match] Name=` does not match the real interface name |

**Two network managers running at once is a real and confusing failure.** Pick one. On Ubuntu Server that is netplan over networkd; on Ubuntu Desktop it is netplan over NetworkManager.

## Exam traps

1. **Tabs in netplan YAML.**
2. **Forgetting `netplan apply`** after editing the file.
3. **File ordering** — `50-cloud-init.yaml` quietly winning.
4. **Permissions** — netplan files must be `600` on recent Ubuntu.
5. **Unquoted IPv6** addresses in YAML.
6. **Missing `auto`** in `/etc/network/interfaces`, so nothing comes up at boot.
7. **Wrong `[Match] Name=`** in a networkd unit.
8. **Assuming nmcli exists on Ubuntu Server.** It usually does not.
