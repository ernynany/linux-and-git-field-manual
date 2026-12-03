# Containers & virtualization


A note on the exams first, because it saves wasted study.

**Containers are not on the RHCSA EX200 objective list.** Red Hat removed them when the exam was revised for RHEL 9; the current published objectives cover Flatpak for desktop applications, not Podman. Containers appear in Red Hat's separate specialist exams, and in LFCS under Operations and Deployment ("manage and configure containers"). **Virtualisation is likewise not an RHCSA objective**, though it is assumed knowledge for most of the work that follows.

So this chapter is here for LFCS and for the job, not for RHCSA. If you are studying for RHCSA with limited time, read it after the others.

**Podman, not Docker, on Red Hat systems.** RHEL 8 removed Docker from the distribution entirely. Podman is command-line compatible — `alias docker=podman` works for almost everything — but it differs in two ways that matter: it is **daemonless** (no background service, each container is a child of the process that started it) and it runs **rootless** by default. Those two properties change how you debug it, how you make containers survive a reboot, and what a container can do if it is compromised.

Ubuntu and Debian ship both; Docker remains the common choice there, and `docker compose` is still the usual way teams describe multi-container applications.

## In this chapter

- [Container concepts](01-container-concepts.md)
- [Podman basics](02-podman-basics.md)
- [Images and building](03-images-and-building.md)
- [Container storage](04-container-storage.md)
- [Container networking](05-container-networking.md)
- [Rootless containers and security](06-rootless-containers-and-security.md)
- [Pods, Quadlet and systemd](07-pods-quadlet-and-systemd.md)
- [Docker and compose](08-docker-and-compose.md)
- [KVM and libvirt](09-kvm-and-libvirt.md)
- [Creating and managing virtual machines](10-creating-and-managing-virtual-machines.md)
- [Virtual storage and networks](11-virtual-storage-and-networks.md)
- [Containers and virtualisation self-test](12-containers-and-virtualisation-self-test.md)
