# NetworkManager and `nmcli` (Red Hat family)

On RHEL, CentOS Stream, Rocky, AlmaLinux and Fedora, **NetworkManager owns the network**. It is also installed and running on Ubuntu Desktop, and available on Debian. If you edit a config file by hand on these systems and NetworkManager is running, it will overwrite you.

RHCSA tests this directly: "configure IPv4 and IPv6 networking" means `nmcli`.

## Devices versus connections

This is the concept that makes `nmcli` click.

|  | What it is |
| --- | --- |
| **Device** | the physical or virtual interface — `enp0s3`. You do not create these. |
| **Connection** | a named **profile** of settings that can be applied to a device. |

A device can have many connection profiles (office, home, static-for-maintenance) but only one active at a time. A connection profile can exist with no device present at all.

```bash
nmcli device status
#   DEVICE   TYPE      STATE        CONNECTION
#   enp0s3   ethernet  connected    enp0s3
#   lo       loopback  unmanaged    --

nmcli connection show
#   NAME    UUID                                  TYPE      DEVICE
#   enp0s3  3f2a...                               ethernet  enp0s3
#   office  9b1c...                               ethernet  --
```

The `DEVICE` column on a connection tells you whether that profile is currently applied. `--` means the profile exists but is inactive.

## Where the configuration lives

| RHEL version | Format | Location |
| --- | --- | --- |
| RHEL 8 | ifcfg files | `/etc/sysconfig/network-scripts/ifcfg-*` |
| **RHEL 9, 10** | **keyfile (INI)** | `/etc/NetworkManager/system-connections/*.nmconnection` |
| Fedora (current) | keyfile | same as RHEL 9+ |

**RHEL 9 dropped the `ifcfg` format.** The `network-scripts` package is gone; writing an `ifcfg-enp0s3` file there does nothing. Keyfiles are mode `600` because they can contain Wi-Fi passwords and 802.1X secrets.

```bash
sudo cat /etc/NetworkManager/system-connections/enp0s3.nmconnection
#   [connection]
#   id=enp0s3
#   type=ethernet
#   interface-name=enp0s3
#   [ipv4]
#   address1=192.168.1.10/24,192.168.1.1
#   dns=1.1.1.1;8.8.8.8;
#   method=manual

# After editing a keyfile by hand
sudo nmcli connection reload
sudo nmcli connection up enp0s3
```

**Prefer `nmcli` over editing keyfiles.** `nmcli` validates what you type; a typo in a keyfile fails silently at the next boot.

## The commands you will actually use

```bash
# --- Inspect ---
nmcli                                    # everything, in colour
nmcli device status
nmcli device show enp0s3                 # the full detail of a device
nmcli connection show                    # all profiles
nmcli connection show enp0s3             # every setting of one profile
nmcli connection show --active
nmcli -g IP4.ADDRESS,IP4.GATEWAY device show enp0s3    # script-friendly
nmcli general status
nmcli networking connectivity check

# --- Bring up and down ---
sudo nmcli connection up enp0s3
sudo nmcli connection down enp0s3
sudo nmcli device disconnect enp0s3
sudo nmcli device connect enp0s3
sudo nmcli device reapply enp0s3         # apply changes without dropping the link
sudo nmcli networking off && sudo nmcli networking on
```

## Creating a static connection

The single most likely RHCSA networking task.

```bash
sudo nmcli connection add \
  type ethernet \
  con-name static-lan \
  ifname enp0s3 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.dns-search example.com \
  autoconnect yes

sudo nmcli connection up static-lan
ip -brief addr show enp0s3
ip route
```

Modifying an existing profile instead:

```bash
sudo nmcli connection modify enp0s3 ipv4.method manual
sudo nmcli connection modify enp0s3 ipv4.addresses 192.168.1.10/24
sudo nmcli connection modify enp0s3 ipv4.gateway 192.168.1.1
sudo nmcli connection modify enp0s3 ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection modify enp0s3 connection.autoconnect yes
sudo nmcli connection up enp0s3            # <-- REQUIRED. Nothing happens without it.
```

**`nmcli connection modify` writes the file but does not apply it.** You must follow with `nmcli connection up` (or `device reapply`). Forgetting this is the number one reason an RHCSA networking task scores zero despite correct commands.

## Switching back to DHCP

```bash
sudo nmcli connection modify enp0s3 ipv4.method auto
sudo nmcli connection modify enp0s3 ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
sudo nmcli connection up enp0s3
```

Clearing the static values matters: leaving `ipv4.addresses` set while `method auto` gives you both the DHCP address and the stale static one.

## Adding and removing single settings

The `+` and `-` prefixes modify a list without replacing it.

```bash
sudo nmcli connection modify enp0s3 +ipv4.addresses 192.168.1.11/24   # add a second
sudo nmcli connection modify enp0s3 +ipv4.dns 9.9.9.9                 # append a DNS server
sudo nmcli connection modify enp0s3 -ipv4.dns 8.8.8.8                 # remove one
sudo nmcli connection modify enp0s3 +ipv4.routes "10.0.0.0/8 192.168.1.254"
```

## Settings reference

| Setting | Example |
| --- | --- |
| `ipv4.method` | `manual`, `auto` (DHCP), `link-local`, `shared`, `disabled` |
| `ipv4.addresses` | `192.168.1.10/24` |
| `ipv4.gateway` | `192.168.1.1` |
| `ipv4.dns` | `"1.1.1.1 8.8.8.8"` (space separated, quoted) |
| `ipv4.dns-search` | `example.com` |
| `ipv4.routes` | `"10.0.0.0/8 192.168.1.254"` |
| `ipv4.never-default` | `yes` — do not use this connection's gateway |
| `ipv4.ignore-auto-dns` | `yes` — keep my DNS, ignore DHCP's |
| `ipv6.method` | `auto`, `manual`, `dhcp`, `ignore`, `disabled` |
| `connection.autoconnect` | `yes` / `no` |
| `connection.autoconnect-priority` | higher wins when several could apply |
| `connection.id` | the profile name |
| `802-3-ethernet.mtu` | `9000` |
| `connection.zone` | the **firewalld zone** for this connection |

`connection.zone` is worth noting: it ties a NetworkManager profile to a firewalld zone, which is how you get "this interface is in the `internal` zone" to persist.

## Other nmcli tools

```bash
nmtui                      # a curses menu - perfectly acceptable on the exam
nmtui-edit
nmtui-connect
nmcli connection edit enp0s3     # an interactive editor with tab completion
nmcli device wifi list
sudo nmcli device wifi connect "SSID" password "secret"
nmcli monitor                    # watch events live
nmcli connection delete static-lan
sudo nmcli connection clone enp0s3 enp0s3-backup   # copy a working profile first
```

**`nmtui` is not cheating.** On an exam where you are unsure of a property name, the text UI gets the job done and is fully supported. Verify the result with `nmcli connection show` afterwards.

## Telling NetworkManager to leave an interface alone

```bash
# Mark a device unmanaged
sudo nmcli device set enp0s8 managed no

# Permanently, in /etc/NetworkManager/conf.d/99-unmanaged.conf
[keyfile]
unmanaged-devices=interface-name:enp0s8
```

```bash
sudo systemctl reload NetworkManager
```

This is how you hand an interface to something else — a bridge managed by libvirt, or a container runtime.

## A complete worked task

"Configure `enp0s3` with the static address `192.168.122.50/24`, gateway `192.168.122.1`, DNS `192.168.122.1` and `1.1.1.1`, search domain `lab.local`. It must survive a reboot."

```bash
sudo nmcli connection modify enp0s3 \
  ipv4.method manual \
  ipv4.addresses 192.168.122.50/24 \
  ipv4.gateway 192.168.122.1 \
  ipv4.dns "192.168.122.1 1.1.1.1" \
  ipv4.dns-search lab.local \
  connection.autoconnect yes

sudo nmcli connection up enp0s3

# --- Verify every part of the requirement ---
ip -brief addr show enp0s3
#   enp0s3  UP  192.168.122.50/24
ip route | grep default
#   default via 192.168.122.1 dev enp0s3
cat /etc/resolv.conf
#   search lab.local
#   nameserver 192.168.122.1
#   nameserver 1.1.1.1
nmcli -g connection.autoconnect connection show enp0s3
#   yes
ping -c2 192.168.122.1 && getent hosts google.com
```

The verification block matters as much as the configuration. Check the address, the route, resolution, and autoconnect — those are the four things a grader checks.

## Exam traps

1. **Forgetting `nmcli connection up`** after `modify`. The single biggest point-loser.
2. **Setting `ipv4.addresses` without `ipv4.method manual`**, so DHCP stays in charge.
3. **Not quoting multiple DNS servers**: `ipv4.dns "1.1.1.1 8.8.8.8"`.
4. **Writing `ifcfg-` files on RHEL 9 or 10.** That format is gone.
5. **Leaving `connection.autoconnect no`**, so the config vanishes at reboot.
6. **Editing `/etc/resolv.conf` by hand** — NetworkManager rewrites it. Set `ipv4.dns` instead.
7. **Confusing the connection name with the device name.** They are often the same, which hides the distinction until it bites.
8. **Using `ip addr add` for a task that says "persistent".**
