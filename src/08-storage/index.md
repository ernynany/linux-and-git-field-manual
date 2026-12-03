# Storage


Twenty per cent of the LFCS, two full RHCSA headings, and the area where a mistake costs you data rather than a mark. Everything here is destructive if aimed at the wrong device.

**One habit prevents nearly every disaster in this chapter: run `lsblk -f` and confirm the device name before every command that writes.** `/dev/sdb` and `/dev/sda` differ by one character, and one of them is probably your root disk.

Practise on loop devices or spare virtual disks, never on a machine you need. The Start here chapter shows how to make a loop device that behaves exactly like a real disk.

## In this chapter

- [The storage stack](01-the-storage-stack.md)
- [Inspecting block devices](02-inspecting-block-devices.md)
- [Partitioning](03-partitioning.md)
- [Filesystems](04-filesystems.md)
- [Mounting and `/etc/fstab`](05-mounting-and-etc-fstab.md)
- [LVM](06-lvm.md)
- [LVM: snapshots, thin provisioning and RAID](07-lvm-snapshots-thin-provisioning-and-raid.md)
- [Stratis and VDO](08-stratis-and-vdo.md)
- [Swap](09-swap.md)
- [Software RAID with mdadm](10-software-raid-with-mdadm.md)
- [LUKS encryption](11-luks-encryption.md)
- [Disk quotas](12-disk-quotas.md)
- [NFS](13-nfs.md)
- [SMB/CIFS, SSHFS and autofs](14-smb-cifs-sshfs-and-autofs.md)
- [Storage troubleshooting and chapter self-test](15-storage-troubleshooting-and-chapter-self-test.md)
