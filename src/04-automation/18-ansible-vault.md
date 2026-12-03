# Ansible Vault

"Manage parallelism" and "use Ansible Vault in playbooks to protect sensitive data" are both RHCE objectives. Vault encrypts files or individual values with AES-256 so secrets can live in version control.

## Encrypting a whole file

```bash
ansible-vault create secrets.yml           # create and edit a new encrypted file
ansible-vault edit secrets.yml             # decrypt, open $EDITOR, re-encrypt
ansible-vault view secrets.yml             # read without editing
ansible-vault encrypt existing.yml         # encrypt a plain file in place
ansible-vault decrypt secrets.yml          # back to plain text - careful
ansible-vault rekey secrets.yml            # change the password

ansible-vault encrypt file1.yml file2.yml  # several at once
```

```bash
head -2 secrets.yml
#   $ANSIBLE_VAULT;1.1;AES256
#   38653464383933653030643862363836623234313830646138...
```

An encrypted file is still valid YAML to Ansible — it decrypts it at run time and uses the contents as variables.

## Running with a vault password

```bash
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass
ansible-playbook site.yml --vault-id prod@~/.vault_prod
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass
```

```ini
# ansible.cfg - so you never type it
[defaults]
vault_password_file = ./.vault_pass
```

```bash
# The password file itself
openssl rand -base64 32 > ~/.vault_pass
chmod 600 ~/.vault_pass
echo ".vault_pass" >> .gitignore           # NEVER commit it
```

**`chmod 600` and `.gitignore` on the password file, every time.** A vault file committed alongside its password is not encrypted in any meaningful sense.

A password file can also be an **executable script** that prints the password — that is how you fetch it from a secret manager:

```bash
#!/usr/bin/env bash
# ~/.vault_pass.sh  (chmod +x)
exec /usr/bin/pass show ansible/vault
```

## Several vaults with `--vault-id`

```bash
ansible-vault create --vault-id prod@prompt prod-secrets.yml
ansible-vault create --vault-id dev@~/.vault_dev dev-secrets.yml

ansible-playbook site.yml \
  --vault-id dev@~/.vault_dev \
  --vault-id prod@~/.vault_prod
```

The label (`prod`, `dev`) is stored in the file header, so Ansible knows which password to try first — useful when a playbook needs secrets from more than one trust boundary.

## Encrypting a single value

Often better than encrypting a whole file: the rest of the variables stay readable and diffable.

```bash
ansible-vault encrypt_string 'SuperSecret123' --name 'db_password'
#   db_password: !vault |
#             $ANSIBLE_VAULT;1.1;AES256
#             61323464653834396264383065373862...

# From stdin, so the secret never reaches your shell history
ansible-vault encrypt_string --stdin-name 'db_password'
#   Reading plaintext input from stdin...  (type it, then Ctrl-D)
```

```yaml
# group_vars/production.yml - mixed plain and encrypted, which is the point
---
db_host: db01.example.com
db_port: 5432
db_user: appuser
db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          61323464653834396264383065373862343063663362393266...
          34393564663937623330616334376262313966376264383033...
api_endpoint: https://api.example.com
```

**`encrypt_string` keeps the file reviewable.** A colleague can see that `db_host` changed without needing the vault password, which a fully encrypted file does not allow.

## Where to put secrets

The convention that scales: a plain file of variable names pointing at encrypted values.

```
group_vars/
└── production/
    ├── main.yml          # plain, readable, in version control
    └── vault.yml         # encrypted
```

```yaml
# group_vars/production/main.yml  - plain
---
db_user: appuser
db_password: "{{ vault_db_password }}"
api_key: "{{ vault_api_key }}"
```

```yaml
# group_vars/production/vault.yml  - encrypted with ansible-vault
---
vault_db_password: SuperSecret123
vault_api_key: abc123xyz
```

**Prefix the encrypted names with `vault_` and reference them from a plain file.** Now `grep db_password` finds the variable, `git diff` shows which secret rotated, and only the values are hidden.

## Using vaulted variables

```yaml
- hosts: dbservers
  become: true
  vars_files:
    - group_vars/production/vault.yml
  tasks:
    - name: Configure the database
      ansible.builtin.template:
        src: db.conf.j2
        dest: /etc/app/db.conf
        mode: '0600'
      no_log: true                     # keep the secret out of the output

    - name: Create the database user
      community.mysql.mysql_user:
        name: "{{ db_user }}"
        password: "{{ vault_db_password }}"
        state: present
      no_log: true
```

**`no_log: true` on any task handling a secret.** Without it, `-v` prints the password in plain text, and so does the error output when the task fails — which is exactly when someone is pasting the log into a ticket.

```yaml
    - name: Temporarily see what is happening despite no_log
      ansible.builtin.debug:
        var: result
      when: debug_secrets | default(false)
```

## Encrypting files other than variables

Vault encrypts anything, not just YAML.

```bash
ansible-vault encrypt roles/app/files/server.key
ansible-vault encrypt files/license.dat
```

```yaml
    - name: Deploy the private key
      ansible.builtin.copy:
        src: server.key                 # Ansible decrypts it transparently
        dest: /etc/pki/tls/private/server.key
        owner: root
        group: root
        mode: '0600'
```

`copy` and `template` decrypt vaulted source files automatically. The file lands on the target **decrypted**, so set `mode: '0600'`.

## Checking what is encrypted

```bash
# Find every vaulted file in the project
grep -rl '$ANSIBLE_VAULT' . 2>/dev/null

# Find secrets that are NOT encrypted - run this before committing
grep -rniE 'password|secret|token|api_key' --include='*.yml' . \
  | grep -v ANSIBLE_VAULT | grep -v 'vault_'
```

```bash
# A pre-commit hook worth having
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash
if git diff --cached --name-only | xargs grep -l 'ANSIBLE_VAULT' 2>/dev/null \
   | xargs grep -L '^\$ANSIBLE_VAULT' 2>/dev/null | grep .; then
    echo "ERROR: a vault file appears to be committed decrypted" >&2
    exit 1
fi
EOF
chmod +x .git/hooks/pre-commit
```

## A complete worked task

"Store a database password in Vault, use it in a playbook, and make sure it never appears in the output."

```bash
# 1. A password file for the vault itself
openssl rand -base64 32 > ~/.vault_pass
chmod 600 ~/.vault_pass

cat >> ansible.cfg <<'EOF'
vault_password_file = ~/.vault_pass
EOF

# 2. Create the encrypted variables
mkdir -p group_vars/dbservers
ansible-vault create group_vars/dbservers/vault.yml
#   (editor opens)
#   ---
#   vault_db_root_password: Sup3rS3cret!
#   vault_db_app_password: App1Pass!

# 3. A plain file that references them
cat > group_vars/dbservers/main.yml <<'EOF'
---
db_root_password: "{{ vault_db_root_password }}"
db_app_user: appuser
db_app_password: "{{ vault_db_app_password }}"
EOF

# 4. Confirm the encryption is real
head -1 group_vars/dbservers/vault.yml
#   $ANSIBLE_VAULT;1.1;AES256
ansible-vault view group_vars/dbservers/vault.yml

# 5. Use it
cat > db.yml <<'EOF'
---
- hosts: dbservers
  become: true
  tasks:
    - name: Write the application credentials
      ansible.builtin.template:
        src: db.cnf.j2
        dest: /etc/app/db.cnf
        owner: root
        group: root
        mode: '0600'
      no_log: true

    - name: Confirm it worked, without revealing anything
      ansible.builtin.stat:
        path: /etc/app/db.cnf
      register: cnf

    - name: Report
      ansible.builtin.debug:
        msg: "credentials file present, mode {{ cnf.stat.mode }}"
EOF

# 6. Run it, and prove nothing leaked
ansible-playbook db.yml
ansible-playbook db.yml -vvv | grep -i 'Sup3rS3cret' && echo "LEAKED" || echo "clean"
```

Step 6 is the verification that matters: grep the verbose output for the actual secret. If `no_log` is working, it is not there.

## Rotating a secret

```bash
# Change the value
ansible-vault edit group_vars/dbservers/vault.yml

# Change the vault PASSWORD itself
ansible-vault rekey group_vars/dbservers/vault.yml
ansible-vault rekey --new-vault-password-file ~/.vault_pass_new \
  group_vars/dbservers/vault.yml

# Rekey everything at once
grep -rl '$ANSIBLE_VAULT' . | xargs ansible-vault rekey
```

## Troubleshooting

| Error | Cause |
| --- | --- |
| `Attempting to decrypt but no vault secrets found` | no `--ask-vault-pass`, no password file, no `vault_password_file` |
| `Decryption failed` | wrong password, or the file was edited while encrypted |
| The secret appears in the output | missing `no_log: true` |
| `vault_db_password is undefined` | the file was never loaded — wrong `group_vars` name or missing `vars_files` |
| A vault file committed in plain text | it was `decrypt`ed and never re-encrypted |
| Editing produces garbage | `$EDITOR` is adding a BOM or wrapping lines |

```bash
ansible-vault view group_vars/dbservers/vault.yml     # does the password work?
head -1 somefile.yml                                  # is it actually encrypted?
ansible-inventory --host db01 | grep -i password      # is the variable resolving?
```

## Exam traps

1. **Forgetting `--ask-vault-pass`** or the password file setting.
2. **No `no_log: true`** on a task that handles a secret.
3. **Committing the vault password file.**
4. **`ansible-vault decrypt`** for a quick look, then forgetting to re-encrypt. Use `view`.
5. **A `group_vars` directory name that does not match the group.**
6. **Encrypting the whole variables file** when `encrypt_string` would keep it reviewable.
7. **A vaulted file deployed with `copy` and left world-readable.** Set `mode: '0600'`.
8. **Not verifying** that the secret is absent from `-vvv` output.
