# Creating and managing virtual machines

## `virt-install`

```bash
virt-install \
  --name web01 \
  --memory 4096 \
  --vcpus 2 \
  --cpu host-passthrough \
  --disk path=/var/lib/libvirt/images/web01.qcow2,size=40,format=qcow2,bus=virtio \
  --network network=default,model=virtio \
  --os-variant rhel9.4 \
  --location /var/lib/libvirt/iso/rhel-9.4.iso \
  --graphics none \
  --console pty,target_type=serial \
  --extra-args 'console=ttyS0,115200n8 inst.ks=http://10.0.0.5/ks.cfg'
```

| Option | Does |
| --- | --- |
| `--name` | the domain name |
| `--memory` | RAM in MiB |
| `--vcpus` | virtual CPUs |
| `--disk` | storage; `size=` is in GiB |
| `--network` | `network=NAME`, `bridge=br0`, or `none` |
| **`--os-variant`** | **sets sensible device defaults — do not omit it** |
| `--location` | an installation tree or ISO to boot the installer from |
| `--cdrom` | boot from an ISO, interactively |
| `--import` | **use an existing disk image, no installation** |
| `--graphics none` | text install over the serial console |
| `--extra-args` | kernel arguments for the installer |
| `--noautoconsole` | do not attach a console immediately |

**`--os-variant` is the flag people skip and should not.** It selects the right chipset, the right disk and network device models, and clock settings for the guest OS. Without it, libvirt falls back to slow emulated hardware.

```bash
osinfo-query os | grep -i rhel9
osinfo-query os | grep -i ubuntu24
virt-install --osinfo list | head
```

## From a cloud image — the fast way

Building a VM from an installer ISO takes twenty minutes. Starting from a prebuilt cloud image takes thirty seconds.

```bash
# 1. Fetch the image once
cd /var/lib/libvirt/images
sudo curl -LO https://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2

# 2. Copy it for this VM, and resize
sudo cp CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2 web01.qcow2
sudo qemu-img resize web01.qcow2 40G

# 3. Set a password and SSH key without booting it
sudo dnf install -y libguestfs-tools-c
sudo virt-customize -a web01.qcow2 \
  --root-password password:changeme \
  --ssh-inject root:file:/root/.ssh/id_ed25519.pub \
  --hostname web01.lab.local \
  --timezone Europe/London \
  --install qemu-guest-agent \
  --run-command 'systemctl enable qemu-guest-agent' \
  --run-command 'grubby --update-kernel=ALL --args="console=ttyS0,115200n8"' \
  --selinux-relabel

# 4. Define and start it
sudo virt-install \
  --name web01 --memory 4096 --vcpus 2 \
  --disk path=/var/lib/libvirt/images/web01.qcow2,bus=virtio \
  --network network=default,model=virtio \
  --os-variant centos-stream9 \
  --import --graphics none --noautoconsole

# 5. Find it and log in
sleep 20
sudo virsh domifaddr web01
#   vnet0   52:54:00:ab:cd:ef   ipv4   192.168.122.45/24
ssh root@192.168.122.45
```

**`virt-customize` edits a disk image offline.** It is far quicker and more reliable than booting a VM to configure it, and `--selinux-relabel` at the end is essential or the guest will not boot into enforcing mode.

```bash
# The libguestfs toolkit, more broadly
virt-ls -a web01.qcow2 /etc
virt-cat -a web01.qcow2 /etc/hostname
virt-edit -a web01.qcow2 /etc/hosts
virt-df -a web01.qcow2 -h
virt-inspector -a web01.qcow2 | head -30
guestmount -a web01.qcow2 -i --ro /mnt/guest      # mount it read-only
guestunmount /mnt/guest
virt-sysprep -a template.qcow2                    # strip IDs for cloning
```

**`virt-sysprep` before turning a VM into a template.** It removes the machine ID, SSH host keys, logs, and the network interface's persistent name — without it, every clone has the same SSH fingerprint and the same DHCP identity.

## cloud-init

```bash
mkdir -p /tmp/ci && cd /tmp/ci

cat > user-data <<'EOF'
#cloud-config
hostname: web01
fqdn: web01.lab.local
users:
  - name: admin
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3Nza... admin@laptop
packages:
  - qemu-guest-agent
  - vim
package_update: true
runcmd:
  - systemctl enable --now qemu-guest-agent
  - grubby --update-kernel=ALL --args="console=ttyS0,115200n8"
ssh_pwauth: false
EOF

cat > meta-data <<'EOF'
instance-id: web01
local-hostname: web01
EOF

# Build the seed ISO
sudo dnf install -y cloud-utils-growpart genisoimage
genisoimage -output seed.iso -volid cidata -joliet -rock user-data meta-data
sudo mv seed.iso /var/lib/libvirt/images/web01-seed.iso

sudo virt-install \
  --name web01 --memory 4096 --vcpus 2 \
  --disk path=/var/lib/libvirt/images/web01.qcow2,bus=virtio \
  --disk path=/var/lib/libvirt/images/web01-seed.iso,device=cdrom \
  --network network=default,model=virtio \
  --os-variant centos-stream9 --import --graphics none --noautoconsole
```

**cloud-init is how every cloud provider configures a VM on first boot**, and it works identically on a local KVM host with a seed ISO. It is the right answer when you build VMs repeatedly.

## Kickstart — unattended RHEL installation

```
# /var/www/html/ks.cfg
text
lang en_GB.UTF-8
keyboard uk
timezone Europe/London --utc
rootpw --iscrypted $6$...
authselect --useshadow --passalgo=sha512
selinux --enforcing
firewall --enabled --service=ssh
network --bootproto=dhcp --device=link --activate
bootloader --location=mbr --append="console=ttyS0,115200n8"

ignoredisk --only-use=vda
clearpart --all --initlabel
autopart --type=lvm --nohome

%packages
@^minimal-environment
qemu-guest-agent
vim
-iwl*firmware
%end

%post --log=/root/ks-post.log
systemctl enable qemu-guest-agent
mkdir -m0700 /root/.ssh
cat > /root/.ssh/authorized_keys <<'KEY'
ssh-ed25519 AAAAC3Nza... admin@laptop
KEY
chmod 0600 /root/.ssh/authorized_keys
restorecon -R /root/.ssh
%end

reboot
```

```bash
ksvalidator /var/www/html/ks.cfg          # VALIDATE IT FIRST

virt-install --name web01 --memory 4096 --vcpus 2 \
  --disk size=40,bus=virtio \
  --network network=default,model=virtio \
  --os-variant rhel9.4 \
  --location /var/lib/libvirt/iso/rhel-9.4.iso \
  --graphics none \
  --extra-args 'console=ttyS0,115200n8 inst.ks=http://10.0.0.5/ks.cfg'
```

**`ksvalidator` before every install.** A typo in a kickstart file produces an installer that stops at a prompt twenty minutes in, with no console attached.

An existing RHEL system writes its own kickstart at `/root/anaconda-ks.cfg`, which is the easiest starting point.

## Cloning

```bash
virsh shutdown web01
virt-clone --original web01 --name web02 \
  --file /var/lib/libvirt/images/web02.qcow2

# Then STRIP THE IDENTITY, or the clone is a duplicate
sudo virt-sysprep -d web02
sudo virt-customize -d web02 --hostname web02.lab.local
virsh start web02
```

**`virt-clone` alone gives you two machines with the same machine-id, SSH host keys and often the same DHCP lease.** `virt-sysprep` is not optional.

```bash
# A space-efficient template: a backing file
sudo qemu-img create -f qcow2 -F qcow2 \
  -b /var/lib/libvirt/images/template.qcow2 \
  /var/lib/libvirt/images/web03.qcow2 40G
sudo qemu-img info /var/lib/libvirt/images/web03.qcow2
#   backing file: /var/lib/libvirt/images/template.qcow2
```

The new image stores only its differences from the template. Ten VMs from one 2 GB template cost 2 GB plus the deltas — but **the template must never be modified or deleted**, or every child breaks.

## Snapshots

```bash
# Internal snapshots (qcow2 only, simple, slower)
virsh snapshot-create-as web01 before-upgrade "before the 9.5 upgrade"
virsh snapshot-list web01
virsh snapshot-info web01 before-upgrade
virsh snapshot-revert web01 before-upgrade
virsh snapshot-delete web01 before-upgrade

# With the guest filesystem quiesced - MUCH safer
virsh snapshot-create-as web01 safe-snap --quiesce --atomic

# External snapshots - better for production
virsh snapshot-create-as web01 snap1 \
  --disk-only --atomic --quiesce \
  --diskspec vda,file=/var/lib/libvirt/images/web01-snap1.qcow2

# Merge an external snapshot back down
virsh blockcommit web01 vda --active --pivot --verbose
```

**`--quiesce` requires the guest agent and is what makes a snapshot filesystem-consistent.** Without it the snapshot is "crash-consistent" — equivalent to pulling the power — and a database inside may need recovery on restore.

**Snapshots are not backups.** They live on the same storage as the VM and grow until merged. A host disk failure takes the VM and every snapshot with it.

## Resource management

```bash
virsh setvcpus web01 4 --live --config
virsh setmem web01 8G --live --config
virsh setmaxmem web01 16G --config

# CPU pinning, for latency-sensitive workloads
virsh vcpupin web01 0 2
virsh vcpupin web01 1 3
virsh emulatorpin web01 0-1
virsh vcpuinfo web01

# I/O and CPU limits
virsh blkdeviotune web01 vda --total-iops-sec 1000 --live --config
virsh schedinfo web01 --set cpu_shares=512 --live --config
virsh memtune web01 --hard-limit 8388608 --live --config

# Ballooning - reclaim memory from a guest
virsh setmem web01 2G --live
virsh dommemstat web01
```

## Migration

```bash
# Live migration, shared storage
virsh migrate --live --verbose web01 qemu+ssh://host2/system

# Live migration, copying the storage too
virsh migrate --live --copy-storage-all --verbose web01 qemu+ssh://host2/system

# Make it permanent on the destination
virsh migrate --live --persistent --undefinesource web01 qemu+ssh://host2/system

# Offline
virsh shutdown web01
virsh dumpxml web01 > web01.xml
scp web01.xml /var/lib/libvirt/images/web01.qcow2 host2:/tmp/
ssh host2 'virsh define /tmp/web01.xml && virsh start web01'
```

**Live migration needs matching CPU features on both hosts.** `cpu mode='host-passthrough'` gives the best performance and prevents migration to different hardware; `host-model` is the compromise.

## A complete worked task

"Build a RHEL-family VM from a cloud image, with 2 vCPUs, 4 GB RAM, a 40 GB disk, the guest agent installed, a serial console, and SSH key access. Verify every part."

```bash
# 1. Host readiness
virt-host-validate | grep -v PASS
sudo systemctl is-active libvirtd

# 2. Base image
cd /var/lib/libvirt/images
[[ -f CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2 ]] || sudo curl -LO \
  https://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2

sudo cp CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2 web01.qcow2
sudo qemu-img resize web01.qcow2 40G
sudo qemu-img info web01.qcow2

# 3. Customise offline
sudo virt-customize -a web01.qcow2 \
  --hostname web01.lab.local \
  --timezone Europe/London \
  --ssh-inject root:file:"$HOME/.ssh/id_ed25519.pub" \
  --install qemu-guest-agent \
  --run-command 'systemctl enable qemu-guest-agent' \
  --run-command 'grubby --update-kernel=ALL --args="console=ttyS0,115200n8"' \
  --run-command 'systemctl enable serial-getty@ttyS0.service' \
  --selinux-relabel

# 4. SELinux context on the image
sudo chown qemu:qemu web01.qcow2
ls -lZ web01.qcow2

# 5. Define and start
sudo virt-install \
  --name web01 \
  --memory 4096 --vcpus 2 --cpu host-model \
  --disk path=/var/lib/libvirt/images/web01.qcow2,bus=virtio,cache=none,discard=unmap \
  --network network=default,model=virtio \
  --os-variant centos-stream9 \
  --import --graphics none --noautoconsole

sudo virsh autostart web01

# 6. VERIFY each requirement
sudo virsh dominfo web01 | grep -E 'State|CPU\(s\)|Used memory|Autostart'
#   State:          running
#   CPU(s):         2
#   Used memory:    4194304 KiB
#   Autostart:      enable

sudo virsh domblklist web01
sudo qemu-img info /var/lib/libvirt/images/web01.qcow2 | grep 'virtual size'
#   virtual size: 40 GiB

sudo virsh dumpxml web01 | grep -E "bus='virtio'|model type='virtio'"

# Guest agent reachable?
sleep 30
sudo virsh domifaddr web01 --source agent
#   vnet0  52:54:00:...  ipv4  192.168.122.45/24

# Serial console works?
sudo virsh console web01       # press Enter; you should get a login prompt
#   (Ctrl-] to exit)

# SSH key works?
IP=$(sudo virsh domifaddr web01 --source agent | awk '/ipv4/{print $4}' | cut -d/ -f1)
ssh -o StrictHostKeyChecking=no root@"$IP" 'hostnamectl; systemctl is-active qemu-guest-agent'
#   Static hostname: web01.lab.local
#   active

# 7. Back up the definition
sudo virsh dumpxml web01 | sudo tee /var/lib/libvirt/web01.xml >/dev/null
```

Step 6 checks each stated requirement separately. The guest agent and the serial console are the two most often missing, and both are invisible until the day you need them.

## Troubleshooting

```bash
sudo virsh dominfo web01
sudo tail -50 /var/log/libvirt/qemu/web01.log
sudo journalctl -u libvirtd --since "10 min ago"
sudo virsh domblklist web01 && ls -lZ /var/lib/libvirt/images/
sudo qemu-img check /var/lib/libvirt/images/web01.qcow2
sudo virsh console web01
sudo ausearch -m avc -ts recent -i | grep svirt
```

| Symptom | Cause |
| --- | --- |
| `Permission denied` on the disk image | SELinux `virt_image_t`, or not owned by `qemu` |
| VM boots but no network | wrong model, or the virtual network is not started |
| `virsh domifaddr` empty | no guest agent, and a static address |
| Console shows nothing | no serial console in the guest |
| Very slow I/O | not using virtio, or `cache=writethrough` |
| Disk full on the host | snapshots accumulating, or a thin image grown |
| Clone has the same SSH key as the original | `virt-sysprep` was not run |
| `qemu-img check` reports errors | corruption — restore from backup |

## Exam traps

1. **Omitting `--os-variant`**, getting slow emulated hardware.
2. **No serial console**, leaving no way in when the network fails.
3. **No guest agent**, so snapshots are crash-consistent and IPs are invisible.
4. **Cloning without `virt-sysprep`.**
5. **Snapshots treated as backups.**
6. **`--live` without `--config`** on a resource change.
7. **Disk images outside `/var/lib/libvirt/images`** without an SELinux context.
8. **Deleting a backing file** and breaking every VM derived from it.
9. **Not validating a kickstart with `ksvalidator`.**
