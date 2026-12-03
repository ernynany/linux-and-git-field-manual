# Users, groups & authentication


Ten per cent of the LFCS and a whole RHCSA heading, and the cheapest marks on either paper: the commands are few, the tasks are unambiguous, and nothing here depends on the network working.

It is also where a careless keystroke does the most damage. `usermod -G` without `-a` removes every other group a user belongs to; a typo in `/etc/sudoers` removes your own administrative access. Both have a safe form, and both are covered below.

## In this chapter

- [Identity concepts](01-identity-concepts.md)
- [User accounts](02-user-accounts.md)
- [Groups](03-groups.md)
- [Passwords, ageing, locking and expiry](04-passwords-ageing-locking-and-expiry.md)
- [sudo and sudoers](05-sudo-and-sudoers.md)
- [The login environment](06-the-login-environment.md)
- [PAM](07-pam.md)
- [Resource limits](08-resource-limits.md)
- [Shared directories and collaboration](09-shared-directories-and-collaboration.md)
- [Centralised identity](10-centralised-identity.md)
- [Auditing and troubleshooting](11-auditing-and-troubleshooting.md)
