# Containers and virtualisation self-test

## Containers

1. Run nginx detached on host port 8080, named, with a memory limit. Verify each requirement separately with `podman inspect`.
2. Write a file inside a running container, remove the container, and show the file is gone. Then do it again with a volume and show it survives.
3. Create a named volume, put content in it, and attach it to two different containers in turn.
4. Bind-mount a host directory into a container on RHEL with SELinux enforcing. Make it work, and explain why `:Z` was needed.
5. Show which host UID a file written by a rootless container as UID 1001 actually belongs to, then fix it with `--userns=keep-id`.
6. Write a multi-stage Containerfile that produces an image under 50 MB running as a non-root user. Verify both.
7. Order a Containerfile so that changing one line of source code does not re-install the dependencies.
8. Build an image, confirm with `podman history` that no secret is in any layer.
9. Create a user-defined network, run two containers on it, and show they resolve each other by name.
10. Run a database with no published port and a web container that reaches it. Prove the database is unreachable from the host's network.
11. Create a pod with two containers and show they communicate on `localhost`.
12. Harden a container: non-root, read-only root filesystem, all capabilities dropped. Verify each with `podman inspect` and by trying to write.
13. Store a password with `podman secret` and show it does not appear in `podman inspect`.
14. Write a Quadlet `.container` file, start it as a systemd service, and **prove it survives a reboot** without logging in.
15. Add a volume and a network as Quadlet files and let systemd order them correctly.
16. Enable `podman auto-update` with a health check, and explain what happens when a new image fails that check.
17. Convert a two-service `compose.yaml` into Quadlet units with correct dependency ordering.

## Virtualisation

18. Run `virt-host-validate` and account for every non-PASS line.
19. Build a VM from a cloud image using `virt-customize`, with your SSH key and the guest agent, in under five minutes.
20. Build the same VM from an installer ISO with a kickstart file. Validate the kickstart first.
21. Configure a serial console in a guest and connect with `virsh console`.
22. Install the guest agent and use `virsh domifaddr --source agent` and `virsh domfsinfo`.
23. Add a second disk to a running VM, partition it, and make it persistent in the guest.
24. Grow a VM's disk by 20 GB and extend the guest's filesystem onto it.
25. Take a snapshot with `--quiesce`, break something inside the guest, and revert.
26. Clone a VM, then explain what breaks if you skip `virt-sysprep` — and demonstrate it.
27. Create a storage pool on a non-default path with the right SELinux context, and prove it autostarts.
28. Create an isolated virtual network and prove a guest on it cannot reach the internet.
29. Create a bridge so a VM gets an address on the physical LAN. Do it from the console.
30. Forward host port 2222 to a NAT-network VM's port 22, and SSH through it.
31. Pin a VM's vCPUs to specific host cores and verify with `virsh vcpuinfo`.
32. Back up a VM: its XML definition and its disk image. Restore it on a different host.

## The integration exercise

33. Build two VMs on a bridged network. On one, run a database in a rootless Podman container managed by a Quadlet unit. On the other, run a web application container that connects to it. Both must survive a reboot of their host, with the web tier waiting for the database to be healthy.

**Task 33 is the whole chapter.** If you can do it from memory, you can operate this stack.

## Quick decision table

| Requirement | Reach for |
| --- | --- |
| A stateless application process | a container |
| A different kernel, or hostile tenants | a VM |
| Data that must outlive the container | a named volume |
| A config file from the host | a bind mount with `:Z` |
| Containers talking to each other | a user-defined network |
| Containers sharing `localhost` | a pod |
| A container that starts at boot | **a Quadlet unit**, never `--restart=always` |
| Rootless containers running after logout | `loginctl enable-linger` |
| A VM in thirty seconds | a cloud image plus `virt-customize` |
| A VM built to a standard | kickstart or cloud-init |
| A VM template | `virt-sysprep`, then a backing file |
| A VM on the physical LAN | a bridge |
| Consistent VM snapshots | the guest agent plus `--quiesce` |

## Command index for this chapter

| Job | Command |
| --- | --- |
| Run a container | `podman run -d --name X -p H:C image` |
| What is running | `podman ps`, `podman ps -a` |
| Why did it die | `podman logs X` |
| Get a shell inside | `podman exec -it X sh` |
| Script-friendly detail | `podman inspect X --format '{{...}}'` |
| Disk usage | `podman system df` |
| Build an image | `podman build -t name:tag .` |
| Move an image between registries | `skopeo copy docker://a docker://b` |
| Persistent data | `podman volume create`, `-v vol:/path` |
| SELinux on a bind mount | `:Z` private, `:z` shared |
| Rootless UID mapping | `podman unshare cat /proc/self/uid_map` |
| Container DNS | a user-defined network |
| Run as a service | a `.container` file + `systemctl --user daemon-reload` |
| Validate a Quadlet file | `/usr/libexec/podman/quadlet -dryrun -user` |
| Host can virtualise? | `virt-host-validate` |
| List VMs | `virsh list --all` |
| Create a VM | `virt-install --import --os-variant X` |
| Customise an image offline | `virt-customize -a disk.qcow2 ...` |
| Strip identity before cloning | `virt-sysprep -d name` |
| VM's address | `virsh domifaddr X --source agent` |
| Console | `virsh console X` (Ctrl-\] to exit) |
| Change CPUs or RAM | `virsh setvcpus/setmem X N --live --config` |
| Snapshot | `virsh snapshot-create-as X name --quiesce` |
| Storage pools | `virsh pool-define-as`, `pool-build`, `pool-start`, `pool-autostart` |
| Virtual networks | `virsh net-define`, `net-start`, `net-autostart` |
| Image operations | `qemu-img create/info/resize/convert/check` |

## The ten mistakes that cost the most

1. Data in the container instead of a volume.
2. No `:Z` on a bind mount with SELinux enforcing.
3. `--restart=always` expected to survive a reboot.
4. No `loginctl enable-linger` for a rootless service.
5. `--privileged` instead of the one capability actually needed.
6. An image that runs as root, with no `USER`.
7. `virsh destroy` mistaken for deletion.
8. Cloning a VM without `virt-sysprep`.
9. No `pool-autostart` or `net-autostart`, so nothing starts after a reboot.
10. No guest agent and no serial console, leaving a VM you cannot reach or snapshot cleanly.
