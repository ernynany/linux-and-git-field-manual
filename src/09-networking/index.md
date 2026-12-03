# Networking


Networking is **25% of LFCS** — tied with Operations and Deployment for the largest single domain — and it runs through RHCSA as "configure IPv4 and IPv6 networking", "configure hostname resolution", "restrict network access using firewall-cmd" and "configure a system to use time services". It is also where most real production incidents live.

This chapter is the one place in the manual where **the two distribution families genuinely diverge in day-to-day work**. RHEL configures networking through NetworkManager and filters with `firewalld`; Ubuntu configures through netplan and filters with `ufw`; Debian uses `systemd-networkd` or `/etc/network/interfaces` and filters with `nftables` directly. Every section below gives both.

One thing to hold onto before you start: **`ip` commands are temporary and `nmcli`/netplan commands are permanent.** An `ip addr add` disappears at the next reboot or NetworkManager reload. Exams and real incidents both punish this confusion, so every section marks which is which.

## In this chapter

- [How a packet leaves a Linux machine](01-how-a-packet-leaves-a-linux-machine.md)
- [IPv4 addressing and subnetting](02-ipv4-addressing-and-subnetting.md)
- [IPv6 essentials](03-ipv6-essentials.md)
- [Interface names and the `ip` command](04-interface-names-and-the-ip-command.md)
- [NetworkManager and `nmcli` (Red Hat family)](05-networkmanager-and-nmcli-red-hat-family.md)
- [netplan (Ubuntu) and systemd-networkd (Debian)](06-netplan-ubuntu-and-systemd-networkd-debian.md)
- [Hostnames and name resolution](07-hostnames-and-name-resolution.md)
- [DNS concepts and lookup tools](08-dns-concepts-and-lookup-tools.md)
- [Routing](09-routing.md)
- [IP forwarding, NAT and masquerading](10-ip-forwarding-nat-and-masquerading.md)
- [Ports, sockets and listening services](11-ports-sockets-and-listening-services.md)
- [Connectivity troubleshooting](12-connectivity-troubleshooting.md)
- [firewalld (Red Hat family)](13-firewalld-red-hat-family.md)
- [nftables and iptables](14-nftables-and-iptables.md)
- [ufw (Ubuntu)](15-ufw-ubuntu.md)
- [OpenSSH](16-openssh.md)
- [Time synchronisation](17-time-synchronisation.md)
- [Bonds, bridges and VLANs](18-bonds-bridges-and-vlans.md)
- [Web services, reverse proxies and TLS](19-web-services-reverse-proxies-and-tls.md)
- [Networking playbook and chapter self-test](20-networking-playbook-and-chapter-self-test.md)
