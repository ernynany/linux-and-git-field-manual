# KVM and libvirt

## The stack

| Layer | What it is |
| --- | --- |
| **KVM** | a **kernel module** that turns Linux into a type-1 hypervisor using CPU virtualisation extensions |
| **QEMU** | the userspace process that emulates the hardware a guest sees |
| **libvirt** | the management API and daemon; everything else talks to it |
| **virsh** | the command-line client |
| **virt-manager** | the graphical client |
| **virt-install** | creates new guests |
| **Cockpit** | a web interface, with a virtual machines page |

**Each guest is a `qemu-kvm` process on the host.** `ps` shows it, `kill` stops it, and cgroups limit it — exactly like any other process, which is what makes KVM so easy to reason about.

```bash
ps -ef | grep qemu-kvm | head -1
#   qemu  3412  1  5 14:00 ? 00:12:03 /usr/libexec/qemu-kvm -name guest=web01 ...
```

## Checking the host can do it

```bash
# CPU virtualisation extensions
grep -cE 'vmx|svm' /proc/cpuinfo
#   8          (vmx = Intel VT-x, svm = AMD-V; 0 means it is off or absent)
lscpu | grep -i virtual
#   Virtualization:  VT-x

# Is KVM loaded?
lsmod | grep kvm
#   kvm_intel  380928  0
#   kvm       1138688  1 kvm_intel
ls -l /dev/kvm

# The definitive check
sudo dnf install -y virt-install libvirt-client
virt-host-validate
#   QEMU: Checking for hardware virtualization            : PASS
#   QEMU: Checking if device /dev/kvm exists              : PASS
#   QEMU: Checking if device /dev/kvm is accessible       : PASS
#   QEMU: Checking for cgroup 'cpu' controller support    : PASS
#   QEMU: Checking for secure guest support               : WARN
```

**`virt-host-validate` is the one command to run first.** A `FAIL` on hardware virtualisation usually means it is disabled in the firmware, not absent.

**Nested virtualisation**, if the host is itself a VM:

```bash
cat /sys/module/kvm_intel/parameters/nested
#   Y
echo 'options kvm_intel nested=1' | sudo tee /etc/modprobe.d/kvm-nested.conf
sudo modprobe -r kvm_intel && sudo modprobe kvm_intel
```

## Installing

```bash
# RHEL / Rocky / Alma
sudo dnf install -y qemu-kvm libvirt virt-install virt-viewer \
                    libvirt-daemon-config-network bridge-utils
sudo dnf group install -y "Virtualization Host"

# Debian / Ubuntu
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients \
                    virtinst virt-manager bridge-utils

# Start it
sudo systemctl enable --now libvirtd
sudo systemctl status libvirtd

# Let a normal user manage VMs
sudo usermod -aG libvirt alice            # RHEL
sudo usermod -aG libvirt,kvm alice        # Debian/Ubuntu
newgrp libvirt                            # or log out and back in
```

**Modern libvirt is moving to modular daemons** (`virtqemud`, `virtnetworkd`, `virtstoraged`) instead of one monolithic `libvirtd`. On RHEL 9+ both work; `systemctl status virtqemud` tells you which is in use.

## `virsh` — the two connection URIs

```bash
virsh --connect qemu:///system list --all    # SYSTEM VMs - the normal case
virsh --connect qemu:///session list --all   # this user's own VMs

export LIBVIRT_DEFAULT_URI=qemu:///system
virsh list --all

virsh uri
#   qemu:///system
```

**`qemu:///system` and `qemu:///session` are separate universes**, exactly like rootful and rootless Podman. A VM created as root in `system` is invisible to `virsh list` run as your user, which is the single most common "my VM disappeared" report.

```bash
# Put it in your profile so you stop being caught out
echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
```

```bash
virsh                                     # an interactive shell
#   virsh # list --all
#   virsh # help domain
#   virsh # quit

virsh help
virsh help domain
virsh nodeinfo
virsh version
virsh capabilities | head -40
virsh domcapabilities | grep -A5 '<machine>'
```

## Domain lifecycle

In libvirt a virtual machine is a **domain**.

```bash
virsh list                                # running
virsh list --all                          # including shut off
virsh list --all --title

virsh start web01
virsh shutdown web01                      # ACPI - a graceful request
virsh reboot web01
virsh destroy web01                       # FORCE OFF - like pulling the power
virsh reset web01                         # force reset
virsh suspend web01                       # pause in RAM
virsh resume web01
virsh autostart web01                     # start at host boot
virsh autostart --disable web01

virsh undefine web01                      # remove the definition, keep the disks
virsh undefine web01 --remove-all-storage --nvram    # remove everything
```

**`virsh destroy` does not delete anything.** It forces the domain off, the way `kill -9` stops a process. `virsh undefine` is what removes the definition. The naming catches everyone once.

```bash
# Save and restore the running state to disk
virsh save web01 /var/lib/libvirt/save/web01.state
virsh restore /var/lib/libvirt/save/web01.state
virsh managedsave web01                   # libvirt manages the file
virsh start web01                         # resumes from it automatically
virsh managedsave-remove web01
```

## Inspecting a domain

```bash
virsh dominfo web01
#   Id:             3
#   Name:           web01
#   UUID:           a1b2c3...
#   OS Type:        hvm
#   State:          running
#   CPU(s):         2
#   Max memory:     4194304 KiB
#   Used memory:    4194304 KiB
#   Autostart:      enable

virsh dumpxml web01                       # the full definition
virsh dumpxml web01 > web01-backup.xml    # back it up
virsh domblklist web01                    # disks
virsh domiflist web01                     # network interfaces
virsh domifaddr web01                     # their IP addresses
virsh domstats web01
virsh domtime web01
virsh vcpuinfo web01
virsh dommemstat web01

# Consoles
virsh console web01                       # serial console; Ctrl-] to leave
virsh vncdisplay web01
virt-viewer web01
virsh domdisplay web01
```

**`virsh console` only works if the guest has a serial console configured.** For a RHEL guest, add `console=ttyS0,115200n8` to the kernel command line:

```bash
sudo grubby --update-kernel=ALL --args="console=ttyS0,115200n8"
sudo systemctl enable --now serial-getty@ttyS0.service
```

That one step turns an unreachable VM into a debuggable one, and it is worth doing on every guest you build.

## Editing a domain

```bash
virsh edit web01                          # opens the XML in $EDITOR, validates on save

# Live changes (where supported)
virsh setvcpus web01 4 --live --config
virsh setmem web01 8G --live --config
virsh setmaxmem web01 16G --config        # requires a restart
virsh attach-disk web01 /var/lib/libvirt/images/data.qcow2 vdb \
  --subdriver qcow2 --persistent
virsh detach-disk web01 vdb --persistent
virsh attach-interface web01 bridge br0 --model virtio --persistent
```

| Flag | Applies the change |
| --- | --- |
| `--live` | to the **running** domain only |
| `--config` | to the **persistent definition** only, for the next boot |
| `--persistent` | both |
| neither | `--live` if running, `--config` if not |

**Use `--live --config` together when you want a change now and after the next reboot.** Using only `--live` is how a tuning change quietly disappears at the next restart.

## Reading the domain XML

```xml
<domain type='kvm'>
  <name>web01</name>
  <uuid>a1b2c3d4-...</uuid>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>4194304</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='x86_64' machine='q35'>hvm</type>
    <boot dev='hd'/>
  </os>
  <features><acpi/><apic/></features>
  <cpu mode='host-passthrough' check='none'/>
  <devices>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2' cache='none' io='native' discard='unmap'/>
      <source file='/var/lib/libvirt/images/web01.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <interface type='network'>
      <source network='default'/>
      <model type='virtio'/>
    </interface>
    <console type='pty'><target type='serial' port='0'/></console>
    <channel type='unix'>
      <target type='virtio' name='org.qemu.guest_agent.0'/>
    </channel>
    <graphics type='vnc' port='-1' listen='127.0.0.1'/>
    <rng model='virtio'><backend model='random'>/dev/urandom</backend></rng>
  </devices>
</domain>
```

| Element | Why it matters |
| --- | --- |
| `machine='q35'` | the modern chipset; prefer it over `pc-i440fx` |
| **`bus='virtio'`** | **paravirtualised disk — far faster than emulated SATA** |
| `cache='none'` | bypass the host page cache; safest for data integrity |
| `discard='unmap'` | `fstrim` in the guest frees host space |
| **`model type='virtio'`** | **paravirtualised NIC — same reason** |
| `cpu mode='host-passthrough'` | expose the real CPU features; fastest, but blocks live migration to different hardware |
| `<channel>` guest agent | lets the host query and freeze the guest |
| `<rng>` | entropy, without which the guest's boot can stall |

**Always use `virtio` for disks and network.** Emulated IDE or e1000 devices work without guest drivers but are several times slower. Every modern Linux guest has virtio drivers built in; Windows guests need the virtio-win ISO.

## The guest agent

```bash
# Inside the guest
sudo dnf install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent

# On the host, it unlocks a great deal
virsh domifaddr web01 --source agent      # real IPs, including static ones
virsh guestinfo web01
virsh domfsinfo web01                     # mounted filesystems
virsh domfsfreeze web01                   # QUIESCE before a snapshot
virsh domfsthaw web01
virsh shutdown web01 --mode agent         # a clean shutdown even without ACPI
virsh set-user-password web01 root newpass
```

**Install the guest agent in every VM.** Without it, `virsh domifaddr` only sees DHCP leases, snapshots are crash-consistent rather than filesystem-consistent, and graceful shutdown depends on ACPI being handled correctly.

## Troubleshooting

```bash
virt-host-validate
sudo systemctl status libvirtd virtqemud
sudo journalctl -u libvirtd -n 50
sudo tail -50 /var/log/libvirt/qemu/web01.log
virsh list --all
virsh dominfo web01
virsh domblklist web01
ls -lZ /var/lib/libvirt/images/
sudo ausearch -m avc -ts recent -i | grep svirt
```

| Symptom | Cause |
| --- | --- |
| `Failed to connect socket to libvirt-sock` | `libvirtd` not running, or not in the `libvirt` group |
| VM not listed | wrong URI — `system` versus `session` |
| `Could not access KVM kernel module` | virtualisation disabled in firmware, or `/dev/kvm` permissions |
| `Permission denied` opening a disk image | SELinux (`svirt_image_t`) or ownership by `qemu` |
| `virsh console` hangs | no serial console in the guest |
| Very slow disk or network | emulated devices instead of virtio |
| Guest clock drifts | no `qemu-guest-agent`, or no NTP in the guest |

```bash
# The SELinux fix for a disk image in a non-default location
sudo semanage fcontext -a -t virt_image_t '/srv/vms(/.*)?'
sudo restorecon -Rv /srv/vms
sudo chown qemu:qemu /srv/vms/*.qcow2
```

## Exam traps

1. **Confusing `virsh destroy` with deletion.** It is a forced power-off.
2. **Wrong connection URI**, so VMs appear to be missing.
3. **`--live` without `--config`**, losing the change at reboot.
4. **Not in the `libvirt` group**, or not having re-logged in.
5. **Emulated devices instead of virtio.**
6. **No serial console**, leaving no way in when networking breaks.
7. **No guest agent**, so snapshots are crash-consistent.
8. **Disk images outside `/var/lib/libvirt/images`** without the SELinux context.
