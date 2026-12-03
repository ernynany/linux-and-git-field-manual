# GPG and encryption at rest

## What to use for what

| Need | Use |
| --- | --- |
| A whole disk or partition | **LUKS** (see the Storage chapter) |
| One file, for yourself | `gpg -c` (symmetric) or `openssl enc` |
| One file, for someone else | **`gpg -e -r them`** (asymmetric) |
| Prove a file came from you | **`gpg --sign`** or `--detach-sign` |
| Verify a download | `gpg --verify` plus `sha256sum` |
| Secrets in a git repository | `ansible-vault`, `sops`, `git-crypt` |
| Secrets for a running service | a secret manager, or systemd credentials |
| A home directory | LUKS on the partition, or `fscrypt` |

**Symmetric means a shared passphrase; asymmetric means a key pair.** Symmetric is fine for "encrypt this backup so I can decrypt it later". Asymmetric is what you need when the recipient is someone else, because no secret has to travel.

## GPG keys

```bash
# Generate a key pair
gpg --full-generate-key
#   Choose: (1) RSA and RSA, or (9) ECC - ECC is smaller and faster
#   Size:   4096 for RSA
#   Expiry: 2y   - ALWAYS set one

gpg --quick-generate-key "Alice Smith <alice@example.com>" ed25519 default 2y

# Inspect
gpg --list-keys                      # public keys
gpg --list-secret-keys --keyid-format=long
gpg --fingerprint alice@example.com
#   pub   ed25519 2026-12-01 [SC] [expires: 2028-12-01]
#         ABCD 1234 EF56 7890 ...
#   uid           [ultimate] Alice Smith <alice@example.com>
#   sub   cv25519 2026-12-01 [E] [expires: 2028-12-01]
```

**Always set an expiry.** A key with no expiry cannot be retired if you lose the private key and the revocation certificate. Extending an expiry later is a one-line change; recovering from an unrevocable lost key is not.

```bash
# Generate the revocation certificate NOW, before you need it
gpg --output ~/revoke-alice.asc --gen-revoke alice@example.com
chmod 600 ~/revoke-alice.asc
#   keep this somewhere safe and OFFLINE

# Export and import
gpg --armor --export alice@example.com > alice-public.asc
gpg --armor --export-secret-keys alice@example.com > alice-private.asc   # guard this
gpg --import bob-public.asc
gpg --import-ownertrust trustdb.txt

# Key servers
gpg --keyserver keys.openpgp.org --send-keys ABCD1234EF567890
gpg --keyserver keys.openpgp.org --recv-keys ABCD1234EF567890
gpg --keyserver keys.openpgp.org --search-keys bob@example.com

# Trust and expiry management
gpg --edit-key alice@example.com
#   gpg> trust        set the trust level
#   gpg> expire       change the expiry
#   gpg> addsubkey    add a subkey
#   gpg> save

# Delete
gpg --delete-secret-keys alice@example.com
gpg --delete-keys bob@example.com
```

## Encrypting and decrypting

```bash
# Symmetric - a passphrase, no keys
gpg -c secret.txt                      # produces secret.txt.gpg
gpg --symmetric --cipher-algo AES256 secret.txt
gpg -c --armor secret.txt              # ASCII output, for email
gpg -d secret.txt.gpg                  # decrypt to stdout
gpg -d -o secret.txt secret.txt.gpg

# Asymmetric - for a recipient
gpg -e -r bob@example.com file.txt     # only bob can decrypt
gpg -e -r bob@example.com -r alice@example.com file.txt   # either of them
gpg -e -a -r bob@example.com file.txt  # ASCII armoured
gpg -d file.txt.gpg                    # decrypt with MY private key

# Encrypt AND sign - the usual combination
gpg -e -s -r bob@example.com file.txt
```

**`-e -s` together is what you normally want.** Encryption alone proves nobody else can read it; it does not prove who sent it. Signing proves authorship.

```bash
# Encrypt a directory
tar -czf - /path/to/dir | gpg -c -o archive.tar.gz.gpg
gpg -d archive.tar.gz.gpg | tar -xzf -

# A backup, encrypted to a key with no passphrase prompt needed to WRITE
tar -czf - /data | gpg -e -r backup@example.com -o /backup/data-$(date +%F).tar.gz.gpg
```

That last pattern is worth noting: **encrypting to a public key needs no secret at all**, so an automated backup job can encrypt without holding anything an attacker could use to decrypt.

## Signing and verifying

```bash
# A detached signature - the usual form for releases
gpg --detach-sign --armor release.tar.gz          # produces release.tar.gz.asc
gpg --verify release.tar.gz.asc release.tar.gz
#   gpg: Good signature from "Alice Smith <alice@example.com>" [ultimate]

# A clear-signed text document
gpg --clear-sign message.txt                      # readable, with a signature block
gpg --verify message.txt.asc

# Inline signature
gpg --sign file.txt
gpg --verify file.txt.gpg
```

**"Good signature" and "trusted" are different things.** GPG will report a good signature from a key you have never verified, with a warning:

```
gpg: Good signature from "Someone <x@example.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
```

That warning means the maths checks out but you have no reason to believe the key belongs to who it claims. **Verify the fingerprint out of band** before trusting it.

```bash
# Verifying a downloaded package properly
curl -LO https://example.com/app.tar.gz
curl -LO https://example.com/app.tar.gz.asc
curl -LO https://example.com/RELEASE-KEY.asc

gpg --show-keys RELEASE-KEY.asc           # LOOK at the fingerprint first
# ... compare it against the project's website, a second source, or a known copy ...
gpg --import RELEASE-KEY.asc
gpg --verify app.tar.gz.asc app.tar.gz
```

## Encrypting without GPG

```bash
# OpenSSL - available everywhere, no key management
openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt \
  -in file.txt -out file.enc
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 \
  -in file.enc -out file.txt

# age - a modern, much simpler alternative
age-keygen -o key.txt
age -r age1ql3z... -o file.age file.txt
age -d -i key.txt file.age
```

**`-pbkdf2 -iter 600000` is not optional with `openssl enc`.** The default key derivation is a single MD5 pass, which makes a passphrase trivially brute-forceable. Many guides omit it; they are wrong.

## Disk encryption recap

The full treatment is in the Storage chapter. The essentials:

```bash
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup luksOpen /dev/sdb1 cryptdata
sudo mkfs.xfs /dev/mapper/cryptdata
sudo cryptsetup luksClose cryptdata

sudo cryptsetup luksDump /dev/sdb1              # header, key slots, cipher
sudo cryptsetup luksAddKey /dev/sdb1 /root/keyfile
sudo cryptsetup luksRemoveKey /dev/sdb1
sudo cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file /secure/hdr.img
```

**Back up the LUKS header.** It is a few megabytes, and without it the data is unrecoverable even with the correct passphrase — a corrupted header means the volume is gone.

```
# /etc/crypttab - unlock at boot
cryptdata  UUID=1234-5678  /root/keyfile  luks
```

```bash
sudo chmod 600 /root/keyfile
sudo systemctl daemon-reload
```

**A keyfile on the same unencrypted root defeats the point** against someone who steals the machine. It is useful against someone who steals only the disk, and it is how you avoid typing a passphrase at every boot. For real protection on a server, see Clevis and Tang:

```bash
# Network-bound disk encryption: unlock only on the trusted network
sudo dnf install -y clevis clevis-luks clevis-dracut
sudo clevis luks bind -d /dev/sdb1 tang '{"url":"http://tang.example.com"}'
sudo dracut -fv --regenerate-all
sudo clevis luks list -d /dev/sdb1
```

The disk unlocks automatically **only** when it can reach the Tang server. Removed from the rack, it asks for the passphrase.

## Secrets for services

```bash
# systemd credentials - the modern way
sudo systemd-creds encrypt --name=dbpass plain.txt /etc/credstore.encrypted/dbpass
sudo chmod 600 /etc/credstore.encrypted/dbpass
```

```ini
[Service]
LoadCredentialEncrypted=dbpass
Environment=DB_PASS_FILE=%d/dbpass
```

`%d` expands to the credentials directory, which is a private tmpfs visible only to that service. **This beats an environment variable**, which any process can read from `/proc/<pid>/environ`.

```bash
# What NOT to do
Environment=DB_PASSWORD=secret123        # visible in systemctl show, /proc, and ps
```

## A complete worked task

"Encrypt a nightly backup so only the backup key can read it, sign it, and verify the whole chain."

```bash
# 1. A dedicated key for backups, on the backup server
gpg --quick-generate-key "Backup <backup@example.com>" rsa4096 encr 5y
gpg --armor --export backup@example.com > backup-public.asc

# 2. Import ONLY the public key on each server being backed up
scp backup-public.asc web01:/tmp/
ssh web01 'gpg --import /tmp/backup-public.asc'
ssh web01 'gpg --list-keys backup@example.com'

# 3. Trust it, so gpg does not prompt in a non-interactive job
ssh web01 "echo '$(gpg --fingerprint --with-colons backup@example.com | \
  awk -F: '/^fpr/{print $10; exit}'):6:' | gpg --import-ownertrust"

# 4. The backup script
sudo tee /usr/local/bin/encrypted-backup.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
readonly DEST=/var/backups
readonly STAMP=$(date +%F-%H%M)
readonly OUT="${DEST}/backup-${STAMP}.tar.gz.gpg"

mkdir -p "$DEST"
tar -czf - /etc /var/www 2>/dev/null \
  | gpg --batch --yes --trust-model always \
        -e -r backup@example.com -o "$OUT"

chmod 600 "$OUT"
sha256sum "$OUT" > "${OUT}.sha256"
printf 'wrote %s (%s)\n' "$OUT" "$(du -h "$OUT" | cut -f1)"
EOF
sudo chmod +x /usr/local/bin/encrypted-backup.sh

# 5. Run it, and confirm it really is encrypted
sudo /usr/local/bin/encrypted-backup.sh
file /var/backups/backup-*.tar.gz.gpg
#   PGP RSA encrypted session key - keyid: ... RSA (Encrypt or Sign) 4096b
sudo gpg --list-packets /var/backups/backup-*.tar.gz.gpg | head -3

# 6. Prove this host CANNOT decrypt it - that is the point
sudo gpg -d /var/backups/backup-*.tar.gz.gpg >/dev/null
#   gpg: decryption failed: No secret key

# 7. Prove the backup server CAN
scp /var/backups/backup-*.tar.gz.gpg backupsrv:/tmp/
ssh backupsrv 'gpg -d /tmp/backup-*.tar.gz.gpg | tar -tzf - | head'
```

Step 6 is the one that matters. A compromised web server cannot read its own backups, which is exactly the property you want.

## Troubleshooting

```bash
gpg --list-keys
gpg --list-secret-keys
gpg --list-packets file.gpg | head         # what is in this file?
file file.gpg
gpg -v -d file.gpg                         # verbose decryption
echo "test" | gpg --clear-sign             # does signing work at all?
gpgconf --kill gpg-agent                   # restart the agent
```

| Error | Cause |
| --- | --- |
| `No secret key` | the private key for that recipient is not on this machine |
| `There is no assurance this key belongs to...` | the key is untrusted; set ownertrust or use `--trust-model always` |
| `Inappropriate ioctl for device` | no TTY for the passphrase prompt; `export GPG_TTY=$(tty)` |
| `gpg: signing failed: Timeout` | gpg-agent cannot prompt; same cause |
| Decryption works interactively, fails from cron | no agent, no TTY — use `--batch` and a key with no passphrase |
| `Key has expired` | `gpg --edit-key` → `expire` |
| `Bad session key` | wrong passphrase, or a corrupted file |

```bash
# The two lines that fix most non-interactive gpg problems
export GPG_TTY=$(tty)
gpg --batch --yes --pinentry-mode loopback --passphrase-file /root/.gpgpass -d file.gpg
```

## Exam traps

1. **No expiry on a key**, and no revocation certificate.
2. **Exporting the private key** when you meant `--export` (public).
3. **`openssl enc` without `-pbkdf2 -iter`.**
4. **Treating "Good signature" as "trusted"** without checking the fingerprint.
5. **No LUKS header backup.**
6. **A LUKS keyfile on the unencrypted root**, and thinking the disk is protected.
7. **Secrets in `Environment=`** instead of `LoadCredentialEncrypted=`.
8. **No `GPG_TTY`**, so gpg fails in a script.
9. **Never testing that you can actually decrypt the backup.**
