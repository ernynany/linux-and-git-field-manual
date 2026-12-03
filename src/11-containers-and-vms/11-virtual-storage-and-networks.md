# Virtual storage and networks

## Storage pools

A **pool** is a source of storage; a **volume** is a disk image inside it. Using pools instead of raw paths gets you SELinux labelling, permissions and lifecycle management for free.

```bash
virsh pool-list --all
#   Name      State    Autostart
#   default   active   yes

virsh pool-info default
virsh pool-dumpxml default
virsh vol-list default --details
```

| Pool type | Backed by |
| --- | --- |
| **`dir`** | **a directory of image files — the default** |
| `fs` | a formatted block device, mounted by libvirt |
| `netfs` | an NFS export |
| **`logical`** | **an LVM volume group — one LV per VM, fastest** |
| `disk` | raw partitions on a disk |
| `iscsi` | an iSCSI target |
| `rbd` | Ceph |
| `gluster` | GlusterFS |
| `zfs` | a ZFS pool |

```bash
# A directory pool
sudo mkdir -p /srv/vms
virsh pool-define-as vmstore dir --target /srv/vms
virsh pool-build vmstore
virsh pool-start vmstore
virsh pool-autostart vmstore
virsh pool-info vmstore

# An LVM pool - no filesystem overhead, best performance
virsh pool-define-as vmlvm logical --source-name vg_vms --target /dev/vg_vms
virsh pool-start vmlvm
virsh pool-autostart vmlvm

# An NFS pool, for shared storage between hosts
virsh pool-define-as shared netfs \
  --source-host 10.0.0.5 --source-path /export/vms \
  --target /var/lib/libvirt/images/shared
virsh pool-build shared && virsh pool-start shared
```

**`pool-build` creates the backing store; `pool-start` activates it; `pool-autostart` makes it come back after a reboot.** Skipping `autostart` means every VM in that pool fails to start at boot, with a confusing error about a missing disk.

```bash
# Volumes
virsh vol-create-as vmstore web01.qcow2 40G --format qcow2
virsh vol-list vmstore --details
virsh vol-info web01.qcow2 --pool vmstore
virsh vol-path web01.qcow2 --pool vmstore
virsh vol-resize web01.qcow2 80G --pool vmstore
virsh vol-clone web01.qcow2 web02.qcow2 --pool vmstore
virsh vol-delete web01.qcow2 --pool vmstore
virsh vol-wipe web01.qcow2 --pool vmstore       # overwrite before deleting

virsh pool-refresh vmstore                      # after adding files by hand
virsh pool-destroy vmstore                      # stop it (data untouched)
virsh pool-undefine vmstore
```

**`virsh pool-refresh` after copying an image into a pool directory manually.** libvirt caches the volume list and will not see the new file until you refresh.

## Disk image formats

```bash
qemu-img create -f qcow2 disk.qcow2 40G
qemu-img create -f raw disk.raw 40G
qemu-img create -f qcow2 -o preallocation=metadata disk.qcow2 40G

qemu-img info disk.qcow2
qemu-img check disk.qcow2
qemu-img resize disk.qcow2 +20G
qemu-img resize disk.qcow2 --shrink 20G         # DANGEROUS: shrink the guest FS first
qemu-img convert -f raw -O qcow2 disk.raw disk.qcow2
qemu-img convert -O qcow2 -c disk.qcow2 compressed.qcow2    # compress
qemu-img snapshot -l disk.qcow2
qemu-img rebase -b newbase.qcow2 disk.qcow2
qemu-img amend -o compat=1.1 disk.qcow2
```

| Format | Characteristics |
| --- | --- |
| **`qcow2`** | **thin provisioning, snapshots, compression, backing files** — the default |
| `raw` | no features, **slightly faster**, easiest to recover with ordinary tools |
| An LVM LV | no file layer at all; fastest, no snapshots at the image level |
| `vmdk`, `vdi`, `vhdx` | for importing from VMware, VirtualBox and Hyper-V |

**Use `qcow2` unless you have measured a reason not to.** The performance gap with `raw` is small on modern kernels, and you give up snapshots and thin provisioning.

**Growing a disk is two steps.** `qemu-img resize` enlarges the container; the guest must then extend its partition and filesystem.

```bash
# On the host
virsh shutdown web01
qemu-img resize /var/lib/libvirt/images/web01.qcow2 +40G
virsh start web01

# Inside the guest
sudo growpart /dev/vda 2
sudo pvresize /dev/vda2
sudo lvextend -r -l +100%FREE /dev/rhel/root
df -h /
```

## Virtual networks

```bash
virsh net-list --all
#   Name      State    Autostart   Persistent
#   default   active   yes         yes

virsh net-info default
virsh net-dumpxml default
virsh net-dhcp-leases default
```

| Mode | Guest gets | Reachable from the LAN? |
| --- | --- | --- |
| **NAT** (`default`) | a private address, NAT to the outside | **no**, without port forwarding |
| **Bridged** | an address **on the physical LAN** | **yes** |
| Routed | a private subnet, routed not NATted | yes, with a route |
| Isolated | private, **no outbound at all** | no |
| `macvtap` | an address on the LAN, via the host NIC | yes, but **not from the host** |

```xml
<!-- The default NAT network -->
<network>
  <name>default</name>
  <forward mode='nat'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
      <host mac='52:54:00:ab:cd:ef' name='web01' ip='192.168.122.50'/>
    </dhcp>
  </ip>
</network>
```

```bash
virsh net-edit default                    # edit, then restart the network
virsh net-destroy default && virsh net-start default

# A static DHCP reservation without a full restart
virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:ab:cd:ef' name='web01' ip='192.168.122.50'/>" \
  --live --config
```

**`net-update ... --live --config` adds a reservation without disconnecting running guests**, which `net-destroy`/`net-start` would.

```bash
# An isolated network, for a test lab with no internet
cat > isolated.xml <<'EOF'
<network>
  <name>isolated</name>
  <bridge name='virbr10' stp='on' delay='0'/>
  <ip address='10.10.10.1' netmask='255.255.255.0'>
    <dhcp><range start='10.10.10.100' end='10.10.10.200'/></dhcp>
  </ip>
</network>
EOF
virsh net-define isolated.xml
virsh net-start isolated
virsh net-autostart isolated
```

Note the absence of a `<forward>` element — that is what makes it isolated.

## Bridged networking — VMs on the real LAN

This is the configuration most people actually want on a server, and the one most likely to disconnect you if done carelessly.

```bash
# RHEL, with nmcli - do this from the CONSOLE, not over SSH
sudo nmcli connection add type bridge con-name br0 ifname br0 \
  bridge.stp no ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1

sudo nmcli connection add type ethernet con-name br0-port ifname enp0s3 \
  master br0

sudo nmcli connection down enp0s3 2>/dev/null
sudo nmcli connection up br0
sudo nmcli connection up br0-port

ip -brief addr show br0
bridge link show
```

```yaml
# Ubuntu netplan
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
      nameservers: {addresses: [1.1.1.1]}
      parameters: {stp: false, forward-delay: 0}
```

```bash
# Attach a VM to it
virsh attach-interface web01 bridge br0 --model virtio --persistent
# Or at creation:
virt-install ... --network bridge=br0,model=virtio

# Or define it as a libvirt network, so virt-manager offers it
cat > br0-net.xml <<'EOF'
<network>
  <name>bridged</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
</network>
EOF
virsh net-define br0-net.xml && virsh net-start bridged && virsh net-autostart bridged
```

**The host's IP address must move from the NIC to the bridge.** Forgetting that step disconnects the host, which is why this belongs on the console with a second session open. See the Networking chapter's bridge section for the full treatment.

## Port forwarding into a NAT network

When bridging is not an option, forward specific ports.

```bash
# RHEL, with firewalld
sudo firewall-cmd --permanent --zone=public \
  --add-forward-port=port=2222:proto=tcp:toport=22:toaddr=192.168.122.50
sudo firewall-cmd --permanent --zone=public --add-masquerade
sudo firewall-cmd --reload

ssh -p 2222 user@hostip      # reaches the VM's port 22

# nftables directly
sudo nft add rule inet nat prerouting tcp dport 2222 \
  dnat to 192.168.122.50:22
```

## A complete worked task

"Create a dedicated storage pool on a separate filesystem and an isolated test network, then build a VM using both."

```bash
# 1. A filesystem for VM images
sudo mkdir -p /srv/vms
sudo semanage fcontext -a -t virt_image_t '/srv/vms(/.*)?'
sudo restorecon -Rv /srv/vms
ls -dZ /srv/vms

# 2. The pool
virsh pool-define-as vmstore dir --target /srv/vms
virsh pool-build vmstore
virsh pool-start vmstore
virsh pool-autostart vmstore
virsh pool-list --all
#   vmstore   active   yes
virsh pool-info vmstore | grep -E 'Capacity|Available'

# 3. The isolated network
cat > /tmp/testnet.xml <<'EOF'
<network>
  <name>testnet</name>
  <bridge name='virbr20' stp='on' delay='0'/>
  <ip address='10.20.20.1' netmask='255.255.255.0'>
    <dhcp><range start='10.20.20.100' end='10.20.20.200'/></dhcp>
  </ip>
</network>
EOF
virsh net-define /tmp/testnet.xml
virsh net-start testnet
virsh net-autostart testnet
virsh net-list --all

# 4. A volume in the pool
virsh vol-create-as vmstore test01.qcow2 20G --format qcow2
virsh vol-path test01.qcow2 --pool vmstore
#   /srv/vms/test01.qcow2
ls -lZ /srv/vms/test01.qcow2
#   system_u:object_r:virt_image_t:s0

# 5. Build the VM on both
sudo virt-install \
  --name test01 --memory 2048 --vcpus 2 \
  --disk vol=vmstore/test01.qcow2,bus=virtio \
  --network network=testnet,model=virtio \
  --os-variant centos-stream9 \
  --cdrom /var/lib/libvirt/iso/CentOS-Stream-9-latest-x86_64-boot.iso \
  --graphics none --console pty,target_type=serial --noautoconsole

# 6. Verify
virsh domblklist test01
#   vda   /srv/vms/test01.qcow2
virsh domiflist test01
#   vnet1  network  testnet  virtio  52:54:00:...
virsh net-dhcp-leases testnet

# 7. Prove the isolation - the actual requirement
virsh console test01
#   inside the guest:
#   ping -c2 10.20.20.1      -> works (the host's bridge address)
#   ping -c2 1.1.1.1         -> 100% packet loss: no route to the internet

# 8. Prove the pool survives a reboot
sudo reboot
virsh pool-list --all | grep vmstore
#   vmstore   active   yes
virsh net-list --all | grep testnet
```

Step 8 is what `pool-autostart` and `net-autostart` buy you. Without them the pool is defined but inactive after a reboot, and every VM in it fails to start.

## Troubleshooting

```bash
virsh pool-list --all
virsh pool-info <pool>
virsh pool-refresh <pool>
virsh vol-list <pool> --details
virsh net-list --all
virsh net-dhcp-leases <net>
ip -brief addr | grep virbr
bridge link show
sudo journalctl -u libvirtd -n 50
sudo tail -30 /var/log/libvirt/qemu/<vm>.log
sudo systemctl status virtnetworkd virtstoraged
```

| Symptom | Cause |
| --- | --- |
| Pool inactive after reboot | no `pool-autostart` |
| VM will not start, disk missing | its pool is not started |
| New image not listed in the pool | needs `pool-refresh` |
| `Permission denied` on a pool directory | SELinux `virt_image_t`, or ownership |
| Guest has no address | the virtual network is not started, or no DHCP range |
| Guest can reach the host but not the internet | NAT network with `ip_forward` off, or an isolated network |
| Host lost its address after bridging | the IP is still on the NIC, not `br0` |
| `virbr0` missing | `default` network not started |
| Two VMs with the same MAC | a clone without `virt-sysprep` |

```bash
# Restore the default network if it has been removed
virsh net-define /usr/share/libvirt/networks/default.xml
virsh net-start default
virsh net-autostart default
```

## Exam traps

1. **No `pool-autostart` or `net-autostart`**, so nothing works after a reboot.
2. **Forgetting `pool-refresh`** after copying an image in by hand.
3. **Images outside the default directory** with no SELinux context.
4. **Expecting a NAT network to be reachable** from elsewhere on the LAN.
5. **Building a bridge over SSH** and disconnecting the host.
6. **Resizing the image but not the guest's filesystem.**
7. **`pool-define` without `pool-build`** for a new directory.
8. **Deleting a pool and expecting the images to go** — `pool-undefine` leaves them.
