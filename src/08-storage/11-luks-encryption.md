# LUKS encryption

## How it works

**LUKS** (Linux Unified Key Setup) encrypts a block device. The actual data key is random and never leaves the device — it is stored in the header, encrypted by your passphrase. That indirection gives you two useful properties: up to eight (LUKS1) or thirty-two (LUKS2) key slots can unlock the same volume, and changing a passphrase re-encrypts only the key, not the data.

**Lose the header and the data is gone forever.** There is no recovery, no backdoor, and no vendor to call. Back up the header.

## Creating an encrypted volume

```bash
# 0. Confirm the device
lsblk -f /dev/sdb1

# 1. Format it as LUKS - this DESTROYS everything on the device
sudo cryptsetup luksFormat /dev/sdb1
# Type YES in capitals, then the passphrase twice

# With explicit, modern parameters
sudo cryptsetup luksFormat --type luks2 \
  --cipher aes-xts-plain64 --key-size 512 --hash sha512 \
  --pbkdf argon2id --iter-time 5000 /dev/sdb1

# 2. Open it - creates /dev/mapper/<name>
sudo cryptsetup luksOpen /dev/sdb1 cryptdata
# or: sudo cryptsetup open /dev/sdb1 cryptdata
ls -l /dev/mapper/cryptdata
lsblk

# 3. Put a filesystem on the MAPPED device, not the raw partition
sudo mkfs.xfs -L secure /dev/mapper/cryptdata
sudo mkdir -p /srv/secure
sudo mount /dev/mapper/cryptdata /srv/secure

# 4. Closing
sudo umount /srv/secure
sudo cryptsetup luksClose cryptdata
```

**Everything above the LUKS layer uses `/dev/mapper/<name>`, never the raw partition.** `mkfs` on `/dev/sdb1` after formatting it as LUKS destroys the header.

## Inspecting

```bash
sudo cryptsetup luksDump /dev/sdb1
sudo cryptsetup status cryptdata
sudo cryptsetup isLuks /dev/sdb1 && echo 'is LUKS'
sudo blkid /dev/sdb1          # TYPE="crypto_LUKS"
lsblk -f
```

```
LUKS header information
Version:        2
UUID:           1a2b3c4d-...
Keyslots:
  0: luks2  Key:  512 bits  PBKDF: argon2id
  1: luks2  Key:  512 bits  PBKDF: argon2id
```

## Managing key slots

```bash
sudo cryptsetup luksAddKey /dev/sdb1                    # add another passphrase
sudo cryptsetup luksAddKey /dev/sdb1 /root/keyfile      # add a key FILE
sudo cryptsetup luksChangeKey /dev/sdb1                 # change one in place
sudo cryptsetup luksRemoveKey /dev/sdb1                 # remove by passphrase
sudo cryptsetup luksKillSlot /dev/sdb1 1                # remove slot 1 by number
sudo cryptsetup luksDump /dev/sdb1 | grep -A2 Keyslots
```

**Add a second passphrase before you need it.** A single key slot and a forgotten passphrase is total data loss.

## Backing up the header

Do this immediately after creating any encrypted volume:

```bash
sudo cryptsetup luksHeaderBackup /dev/sdb1 \
  --header-backup-file /root/luks-sdb1-header.img
sudo chmod 600 /root/luks-sdb1-header.img

# Store it somewhere OTHER than the encrypted volume
sudo cryptsetup luksHeaderRestore /dev/sdb1 \
  --header-backup-file /root/luks-sdb1-header.img
```

The header backup contains the encrypted key slots, so **it is as sensitive as the passphrase**: anyone with the header file and an old passphrase can decrypt the volume even after you change the passphrase on the device. Store it securely, and destroy old copies after a key rotation.

## Unlocking at boot — `/etc/crypttab`

```
# <name>     <device>                                  <keyfile>        <options>
cryptdata    UUID=1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d  none             luks
cryptdata2   UUID=...                                   /root/keyfile    luks,discard
```

`none` prompts for the passphrase at boot. A key file unlocks automatically — which is secure only if the key file itself is on an encrypted filesystem, typically the already-unlocked root.

```bash
# Get the UUID of the LUKS CONTAINER, not the filesystem inside it
sudo cryptsetup luksUUID /dev/sdb1
sudo blkid /dev/sdb1

# The matching fstab line uses the MAPPED device
echo '/dev/mapper/cryptdata  /srv/secure  xfs  defaults,nofail  0 2' | \
  sudo tee -a /etc/fstab

# Rebuild the initramfs so unlocking works at boot
sudo dracut -f                      # RHEL
sudo update-initramfs -u -k all     # Debian/Ubuntu
```

A key file for automatic unlocking:

```bash
sudo dd if=/dev/urandom of=/root/keyfile bs=1024 count=4
sudo chmod 400 /root/keyfile
sudo cryptsetup luksAddKey /dev/sdb1 /root/keyfile
# then reference it in /etc/crypttab
```

**Test before rebooting** — a broken `crypttab` leaves the machine waiting for a passphrase nobody can type:

```bash
sudo cryptsetup luksClose cryptdata
sudo systemctl daemon-reload
sudo cryptdisks_start cryptdata      # Debian
sudo systemctl start systemd-cryptsetup@cryptdata.service   # either
lsblk
sudo mount -a
```

## Unlocking without a passphrase: NBDE

**Network-Bound Disk Encryption** unlocks a volume automatically when the machine can reach a trusted key server on the local network, and prompts for a passphrase when it cannot. Encrypted laptops and remote servers both become practical.

```bash
# On the key server
sudo dnf install -y tang
sudo systemctl enable --now tangd.socket
sudo firewall-cmd --add-port=7500/tcp --permanent && sudo firewall-cmd --reload

# On each client
sudo dnf install -y clevis clevis-luks clevis-dracut
sudo clevis luks bind -d /dev/sdb1 tang '{"url":"http://tang.example.com:7500"}'
sudo clevis luks list -d /dev/sdb1
sudo dracut -fv --regenerate-all
sudo reboot                          # should unlock without a prompt

# Unbind
sudo clevis luks unbind -d /dev/sdb1 -s 1
```

TPM-based unlocking is the single-machine alternative:

```bash
sudo clevis luks bind -d /dev/sdb1 tpm2 '{"pcr_bank":"sha256","pcr_ids":"7"}'
```

## Encrypting an existing filesystem

There is no in-place encryption for LUKS1. For LUKS2, `cryptsetup-reencrypt` can do it, but the honest answer is almost always: back up, format, restore.

```bash
# The safe route
sudo tar -czf /backup/data.tgz -C /srv/secure .
sudo umount /srv/secure
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup luksOpen /dev/sdb1 cryptdata
sudo mkfs.xfs /dev/mapper/cryptdata
sudo mount /dev/mapper/cryptdata /srv/secure
sudo tar -xzf /backup/data.tgz -C /srv/secure

# In-place, LUKS2, with a backup taken first anyway
sudo cryptsetup reencrypt --encrypt --reduce-device-size 32m /dev/sdb1
```

## Full-disk encryption

Both installers offer it, and that is the right time to set it up. The resulting layout is:

```
/dev/sda1   /boot/efi   vfat        unencrypted - firmware must read it
/dev/sda2   /boot       xfs         unencrypted - GRUB must read it
/dev/sda3   LUKS container
  └─ /dev/mapper/luks-xxx  (LVM physical volume)
     ├─ root   xfs
     └─ swap
```

`/boot` is unencrypted by necessity, which is why a GRUB password and Secure Boot matter: an attacker who can modify `/boot` can capture your passphrase.

**Encrypt swap too**, or memory contents — including keys — are written to disk in the clear:

```bash
# A random key per boot; fine for swap, which need not persist
echo 'swapcrypt  /dev/sdb2  /dev/urandom  swap,cipher=aes-xts-plain64,size=512' | \
  sudo tee -a /etc/crypttab
echo '/dev/mapper/swapcrypt  none  swap  defaults  0 0' | sudo tee -a /etc/fstab
```

Note that swap encrypted with a random key makes hibernation impossible — the key is gone when the machine powers off.

## Performance

```bash
cryptsetup benchmark
grep -o 'aes' /proc/cpuinfo | head -1      # hardware AES acceleration present?
lscpu | grep -o 'aes'
```

With AES-NI, LUKS costs a few per cent. Without it — some ARM boards, old hardware — the cost is substantial, and `aes-xts` may be slower than `xchacha20`.

## Exam traps

1. **`mkfs` on the raw partition** after `luksFormat`, destroying the header.
2. **Only one key slot.** Add a second passphrase.
3. **No header backup.**
4. **`crypttab` using the filesystem UUID** instead of the LUKS container's.
5. **`fstab` referencing the raw device** instead of `/dev/mapper/<name>`.
6. **Not rebuilding the initramfs** after changing `crypttab`.
7. **Unencrypted swap** on a machine with an encrypted root.
8. **Not testing before rebooting**, leaving a machine waiting for a passphrase.
