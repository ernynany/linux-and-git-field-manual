# Boot, systemd & services


The largest LFCS domain at 25%, and the one that touches everything else: if a service is not running, nothing else in this manual matters.

The chapter follows the machine's own order — firmware, bootloader, kernel, init, services, logs — because that is also the order in which you troubleshoot. When a system will not boot, knowing which stage failed narrows the problem from "everything" to one of six places.

## In this chapter

- [The boot chain](01-the-boot-chain.md)
- [Firmware: BIOS and UEFI](02-firmware-bios-and-uefi.md)
- [GRUB2](03-grub2.md)
- [initramfs and kernel parameters](04-initramfs-and-kernel-parameters.md)
- [systemd concepts](05-systemd-concepts.md)
- [Managing services with systemctl](06-managing-services-with-systemctl.md)
- [Writing unit files](07-writing-unit-files.md)
- [systemd timers](08-systemd-timers.md)
- [cron, at and anacron](09-cron-at-and-anacron.md)
- [journald](10-journald.md)
- [rsyslog and logrotate](11-rsyslog-and-logrotate.md)
- [Rescue, emergency and recovery](12-rescue-emergency-and-recovery.md)
- [Troubleshooting and self-test](13-troubleshooting-and-self-test.md)
