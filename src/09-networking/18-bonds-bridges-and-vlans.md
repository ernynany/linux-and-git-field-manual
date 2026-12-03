# Bonds, bridges and VLANs

Three different jobs that all involve combining or dividing interfaces. LFCS lists "configure bridge and bonding devices" explicitly.

| Device | What it does | Why |
| --- | --- | --- |
| **Bond** | combines several NICs into **one logical interface** | redundancy, more bandwidth |
| **Bridge** | a software switch joining interfaces at **layer 2** | VMs and containers reaching the LAN |
| **VLAN** | tags frames so one wire carries several **logical networks** | segmentation without more cables |

## Bonding

A bond presents one interface (`bond0`) backed by two or more **slaves** (now usually called *ports*). The **mode** decides how traffic is distributed and what happens on failure.

| Mode | Name | Needs switch config? | Use |
| --- | --- | --- | --- |
| 0 | `balance-rr` | yes | round-robin; can reorder packets |
| **1** | **`active-backup`** | **no** | **failover only — the safe default** |
| 2 | `balance-xor` | yes | hash-based distribution |
| 3 | `broadcast` | yes | send everything on every port |
| **4** | **`802.3ad` (LACP)** | **yes** | **the standard for real aggregation** |
| 5 | `balance-tlb` | no | adaptive transmit load balancing |
| 6 | `balance-alb` | no | adaptive load balancing, both directions |

**Use `active-backup` when you do not control the switch, and `802.3ad` when you do.** Mode 4 requires a matching LACP port-channel on the switch; without it the link simply will not come up, which is the single most common bonding failure.

```bash
# --- RHEL / nmcli ---
sudo nmcli connection add type bond con-name bond0 ifname bond0 \
  bond.options "mode=active-backup,miimon=100,primary=enp0s3"

sudo nmcli connection add type ethernet con-name bond0-p1 ifname enp0s3 master bond0
sudo nmcli connection add type ethernet con-name bond0-p2 ifname enp0s8 master bond0

sudo nmcli connection modify bond0 ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1

sudo nmcli connection up bond0
sudo nmcli connection up bond0-p1
sudo nmcli connection up bond0-p2

# LACP instead
#   bond.options "mode=802.3ad,miimon=100,lacp_rate=fast,xmit_hash_policy=layer3+4"
```

```yaml
# --- Ubuntu netplan ---
network:
  version: 2
  ethernets:
    enp0s3: {dhcp4: false}
    enp0s8: {dhcp4: false}
  bonds:
    bond0:
      interfaces: [enp0s3, enp0s8]
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1]
      parameters:
        mode: active-backup
        primary: enp0s3
        mii-monitor-interval: 100
```

```bash
# Verify - this file is the authoritative view
cat /proc/net/bonding/bond0
#   Bonding Mode: fault-tolerance (active-backup)
#   Currently Active Slave: enp0s3
#   MII Status: up
#   Slave Interface: enp0s3
#       MII Status: up
#   Slave Interface: enp0s8
#       MII Status: up

ip -brief link show bond0
ip -d link show bond0
nmcli device status

# Test failover for real
sudo ip link set enp0s3 down
cat /proc/net/bonding/bond0 | grep "Currently Active"
#   Currently Active Slave: enp0s8       <- it worked
ping -c3 192.168.1.1
sudo ip link set enp0s3 up
```

**`miimon=100` is not optional.** Without link monitoring the bond never notices a failed port, and failover does not happen. 100 ms is the usual value.

**Teaming** (`teamd`, `nmcli type team`) was Red Hat's alternative. It is **deprecated from RHEL 9** and removed going forward — use bonding.

## Bridges

A bridge is a software ethernet switch inside the kernel. Virtual machines and containers attach to it and appear directly on the physical LAN.

```bash
# --- RHEL / nmcli ---
sudo nmcli connection add type bridge con-name br0 ifname br0 \
  bridge.stp no

sudo nmcli connection add type ethernet con-name br0-port1 ifname enp0s3 master br0

sudo nmcli connection modify br0 ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1

sudo nmcli connection up br0
sudo nmcli connection up br0-port1
```

```yaml
# --- Ubuntu netplan ---
network:
  version: 2
  ethernets:
    enp0s3: {dhcp4: false}
  bridges:
    br0:
      interfaces: [enp0s3]
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
      parameters:
        stp: false
        forward-delay: 0
```

```bash
# --- Temporary, with ip ---
sudo ip link add br0 type bridge
sudo ip link set br0 up
sudo ip link set enp0s3 master br0
sudo ip addr add 192.168.1.10/24 dev br0
sudo ip link set enp0s3 nomaster      # detach

# Inspect
bridge link show
bridge fdb show                       # the MAC forwarding table
ip -d link show br0
ls /sys/class/net/br0/brif/           # which interfaces are members
```

**Moving the IP address from the NIC to the bridge is the critical step.** Once `enp0s3` is a bridge port it must have no address of its own; the address lives on `br0`. Forgetting this disconnects the machine, so do it in one `nmcli` batch or with a console available.

**`stp no` with `forward-delay 0`** avoids the 30-second delay before a port starts forwarding. Only disable STP when you are certain there is no loop — on a single-uplink host bridge, that is safe.

## VLANs

A VLAN tag (802.1Q) is a 12-bit number in the ethernet header that lets one physical link carry several separate networks. The switch port must be configured as a **trunk** carrying those VLAN IDs.

```bash
# --- RHEL / nmcli ---
sudo nmcli connection add type vlan con-name vlan10 ifname enp0s3.10 \
  dev enp0s3 id 10 \
  ipv4.method manual ipv4.addresses 10.10.10.5/24

sudo nmcli connection up vlan10
```

```yaml
# --- Ubuntu netplan ---
network:
  version: 2
  ethernets:
    enp0s3: {dhcp4: false}
  vlans:
    vlan10:
      id: 10
      link: enp0s3
      addresses: [10.10.10.5/24]
    vlan20:
      id: 20
      link: enp0s3
      addresses: [10.10.20.5/24]
```

```bash
# --- Temporary, with ip ---
sudo ip link add link enp0s3 name enp0s3.10 type vlan id 10
sudo ip addr add 10.10.10.5/24 dev enp0s3.10
sudo ip link set enp0s3.10 up
sudo ip link delete enp0s3.10

# Inspect
ip -d link show enp0s3.10 | grep vlan
#   vlan protocol 802.1Q id 10 <REORDER_HDR>
cat /proc/net/vlan/config
sudo tcpdump -ni enp0s3 vlan 10
```

The convention `enp0s3.10` (interface dot VLAN id) is not required but is universal — use it.

## Stacking them

Real deployments combine all three: two NICs bonded, VLANs on the bond, a bridge on each VLAN for VMs.

```
enp0s3 ──┐
         ├── bond0 ──┬── bond0.10 ── br-vlan10 ── VM guests
enp0s8 ──┘           └── bond0.20 ── br-vlan20 ── other guests
```

```bash
# bond0 already exists from above
sudo nmcli connection add type vlan con-name bond0.10 ifname bond0.10 \
  dev bond0 id 10 ipv4.method disabled ipv6.method disabled
sudo nmcli connection add type bridge con-name br-vlan10 ifname br-vlan10 \
  ipv4.method manual ipv4.addresses 10.10.10.5/24 bridge.stp no
sudo nmcli connection modify bond0.10 master br-vlan10 slave-type bridge
sudo nmcli connection up bond0.10
sudo nmcli connection up br-vlan10
```

Note `ipv4.method disabled` on the VLAN: it is a bridge port, so it carries no address.

## A complete worked task

"Create `bond0` from `enp0s8` and `enp0s9` in active-backup mode with address `192.168.100.10/24`. Prove failover works. RHEL."

```bash
# 1. The bond
sudo nmcli connection add type bond con-name bond0 ifname bond0 \
  bond.options "mode=active-backup,miimon=100"

# 2. The ports
sudo nmcli connection add type ethernet con-name bond0-p1 ifname enp0s8 master bond0
sudo nmcli connection add type ethernet con-name bond0-p2 ifname enp0s9 master bond0

# 3. Addressing
sudo nmcli connection modify bond0 ipv4.method manual \
  ipv4.addresses 192.168.100.10/24

# 4. Up
sudo nmcli connection up bond0
sudo nmcli connection up bond0-p1
sudo nmcli connection up bond0-p2

# 5. Verify the structure
ip -brief addr show bond0
#   bond0  UP  192.168.100.10/24
cat /proc/net/bonding/bond0
#   Bonding Mode: fault-tolerance (active-backup)
#   Currently Active Slave: enp0s8

# 6. Prove failover - do not skip this
ping -c2 192.168.100.1
sudo ip link set enp0s8 down
sleep 2
grep "Currently Active" /proc/net/bonding/bond0
#   Currently Active Slave: enp0s9
ping -c2 192.168.100.1          # still works
sudo ip link set enp0s8 up
```

## Troubleshooting

```bash
cat /proc/net/bonding/bond0           # bonds: THE source of truth
bridge link show                      # bridges
ip -d link show <dev>                 # any of the three, with type detail
nmcli device status
nmcli connection show --active
sudo journalctl -u NetworkManager -n 50
dmesg | grep -iE 'bond|bridge|vlan'
sudo tcpdump -ni enp0s3 -e vlan       # are tags actually arriving?
```

| Symptom | Cause |
| --- | --- |
| Bond up but no traffic | mode 4 configured, switch has no LACP |
| Failover does not happen | `miimon` not set |
| Bond shows one port only | the other port's profile was never brought up |
| Lost connectivity creating a bridge | the address is still on the NIC, not `br0` |
| Bridge works, 30 s delay on each connect | STP forward delay |
| VLAN interface up, no traffic | the switch port is not a trunk, or the VLAN is not allowed on it |
| VMs on the bridge cannot reach the LAN | the physical NIC is not a bridge port |

**For a VLAN that does not work, `tcpdump -e -ni <parent> vlan` settles it.** If tagged frames are not arriving, the problem is the switch, not Linux.

## Exam traps

1. **Creating a bond but never bringing the port profiles up.**
2. **Omitting `miimon`**, so failover silently does not work.
3. **Using mode 4 without LACP on the switch.**
4. **Leaving the IP address on the NIC** when creating a bridge.
5. **Giving a bridge port or a bond port its own IP address.**
6. **Forgetting the `dev` and `id` arguments** on `nmcli ... type vlan`.
7. **Reaching for teaming on RHEL 9+**, where it is deprecated.
8. **Not testing failover.** The task usually asks you to prove it.
