# GRUB2

## Never edit `grub.cfg`

The generated file is rewritten by every kernel update. You edit `/etc/default/grub` and the scripts in `/etc/grub.d/`, then regenerate.

|  | RHEL / Rocky / Fedora | Debian / Ubuntu |
| --- | --- | --- |
| Settings | `/etc/default/grub` | `/etc/default/grub` |
| Scripts | `/etc/grub.d/` | `/etc/grub.d/` |
| Generated config (BIOS) | `/boot/grub2/grub.cfg` | `/boot/grub/grub.cfg` |
| Generated config (UEFI) | `/boot/efi/EFI/<id>/grub.cfg`, or `/boot/grub2/grub.cfg` on RHEL 9+ | `/boot/grub/grub.cfg` |
| Regenerate with | `grub2-mkconfig -o <path>` | `update-grub` |
| Per-entry data | `/boot/loader/entries/*.conf` (BLS) | in `grub.cfg` |

**RHEL 8 and later use BootLoader Spec (BLS)**: each kernel gets a small file under `/boot/loader/entries/`, and `grub.cfg` merely reads them. That is why `grubby` exists and why editing `grub.cfg` on RHEL achieves even less than usual.

## `/etc/default/grub`

```bash
sudo vim /etc/default/grub
```

```
GRUB_TIMEOUT=5
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_DISABLE_RECOVERY="true"
GRUB_DISABLE_OS_PROBER=false
GRUB_ENABLE_BLSCFG=true
```

| Setting | Does |
| --- | --- |
| `GRUB_TIMEOUT` | seconds before booting the default; `0` hides the menu, `-1` waits forever |
| `GRUB_DEFAULT` | `0` for the first entry, `saved` to remember the last choice, or a title |
| `GRUB_CMDLINE_LINUX` | kernel parameters for **every** entry, recovery included |
| `GRUB_CMDLINE_LINUX_DEFAULT` | parameters for normal entries only (Debian convention) |
| `GRUB_TERMINAL_OUTPUT` | `console` for a text menu, `gfxterm` for graphics; `serial` for a serial console |
| `GRUB_DISABLE_OS_PROBER` | `false` to detect other operating systems |

After **any** change:

```bash
# RHEL - and get the path right
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
# older RHEL with UEFI
sudo grub2-mkconfig -o /boot/efi/EFI/rocky/grub.cfg

# Debian/Ubuntu - one command, works for both firmware types
sudo update-grub
sudo grub-mkconfig -o /boot/grub/grub.cfg     # the same thing
```

**Forgetting to regenerate is the single most common GRUB mistake.** The file is edited, the change is correct, and nothing happens at the next boot.

## Setting kernel parameters permanently

```bash
# Edit the file
sudo sed -i 's/^GRUB_CMDLINE_LINUX="/GRUB_CMDLINE_LINUX="audit=1 /' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Or, on RHEL, use grubby - no regeneration needed
sudo grubby --update-kernel=ALL --args="audit=1"
sudo grubby --update-kernel=ALL --remove-args="quiet"
sudo grubby --update-kernel=/boot/vmlinuz-$(uname -r) --args="nosmt"
sudo grubby --info=ALL
sudo grubby --default-kernel

# Verify after rebooting
cat /proc/cmdline
```

`grubby` is the RHEL-preferred tool and updates both `/etc/default/grub` and the BLS entries. Debian has no equivalent; edit the file and run `update-grub`.

## Choosing the default kernel or entry

```bash
# List the entries
sudo grep -E '^menuentry|^submenu' /boot/grub2/grub.cfg | cut -d"'" -f2
sudo awk -F\' '/^menuentry/ {print i++ ": " $2}' /boot/grub/grub.cfg

# RHEL
sudo grubby --default-kernel
sudo grubby --set-default /boot/vmlinuz-5.14.0-427.el9.x86_64
sudo grub2-set-default 0
sudo grub2-editenv list

# Debian/Ubuntu
sudo grub-set-default 0
sudo grub-set-default 'Advanced options for Ubuntu>Ubuntu, with Linux 6.8.0-45-generic'
sudo grub-reboot 1          # boot entry 1 ONCE, then revert
```

`grub-reboot` / `grub2-reboot` is the safe way to test a different kernel on a remote machine: if it fails to boot, a power cycle returns you to the working one.

## Editing at the boot menu

This is the skill that rescues a broken system, and it is worth practising before you need it.

1. At the GRUB menu, highlight an entry and press **`e`**.
2. Find the line beginning `linux` (or `linux16`, or `linuxefi`).
3. Move to the end of that line and add parameters.
4. Press **`Ctrl-x`** or **`F10`** to boot.

Changes apply to this boot only — nothing is saved.

The parameters worth knowing by heart:

| Add this | To get |
| --- | --- |
| `rd.break` | a shell in the initramfs, before the real root is mounted (RHEL) |
| `init=/bin/bash` | a root shell instead of systemd — works everywhere |
| `systemd.unit=rescue.target` | single-user mode, root password required |
| `systemd.unit=emergency.target` | the most minimal shell, root filesystem read-only |
| `single` or `1` | traditional single-user mode |
| `rw` | mount the root filesystem writable immediately |
| `nomodeset` | disable kernel graphics drivers — fixes a black screen |
| `selinux=0` | disable SELinux for this boot |
| `enforcing=0` | SELinux permissive for this boot |
| `systemd.mask=<unit>` | skip a unit that is hanging the boot |
| `net.ifnames=0 biosdevname=0` | old-style `eth0` interface names |

If the menu does not appear, hold **Shift** (BIOS) or press **Esc** (UEFI) during boot. If `GRUB_TIMEOUT=0`, set it back to 5 once you are in.

## Password-protecting GRUB

Without this, anyone with console access edits the boot line and gets a root shell in ten seconds. Physical security is a prerequisite for every other control on the machine.

```bash
# RHEL
sudo grub2-setpassword              # prompts; writes /boot/grub2/user.cfg

# Debian/Ubuntu - generate a hash
grub-mkpasswd-pbkdf2
# grub.pbkdf2.sha512.10000.ABC...

sudo tee -a /etc/grub.d/40_custom >/dev/null <<'EOF'
set superusers="admin"
password_pbkdf2 admin grub.pbkdf2.sha512.10000.ABC...
EOF
sudo update-grub
```

By default this requires the password to **edit** entries but not to boot the default one, which is the sensible setting. To require it for booting at all, remove `--unrestricted` from the menu entries.

## Serial console

Essential on headless servers and virtual machines:

```
# /etc/default/grub
GRUB_TERMINAL="console serial"
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS0,115200n8"
```

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo systemctl enable serial-getty@ttyS0.service
```

The **last** `console=` wins for the boot messages, so list the serial port last.

## The GRUB command line

If GRUB cannot find a configuration it drops to a `grub>` prompt. You can boot manually from there:

```
grub> ls
(hd0) (hd0,gpt1) (hd0,gpt2)

grub> ls (hd0,gpt2)/

grub> set root=(hd0,gpt2)
grub> linux /vmlinuz-5.14.0-427.el9.x86_64 root=/dev/mapper/rhel-root ro
grub> initrd /initramfs-5.14.0-427.el9.x86_64.img
grub> boot
```

If `/boot` is a separate partition, the paths have no `/boot` prefix. Once booted, repair properly:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
sudo grub2-install /dev/sda          # BIOS only
```

## Exam traps

1. **Editing `grub.cfg` directly.** It is regenerated and your change disappears.
2. **Forgetting to regenerate** after editing `/etc/default/grub`.
3. **The wrong output path.** `grub2-mkconfig -o` must point at the file the firmware actually reads.
4. **`GRUB_CMDLINE_LINUX` versus `..._DEFAULT`.** The first applies to recovery entries too.
5. **`update-grub` does not exist on RHEL**; `grub2-mkconfig` does not exist on Debian.
6. **Not verifying with `/proc/cmdline`** after rebooting. That file is the truth.
7. **A GRUB password that is not set** makes every other security control on the machine bypassable from the console.
