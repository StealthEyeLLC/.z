# `.z` Compatibility Reference

Status: **Planned compatibility contract**

## Host baseline

- Linux x86-64.
- KVM API 12 or later only after explicit proof.
- Working VM/vCPU creation.
- AF_VSOCK and `/dev/vhost-vsock`.
- Unix descriptor passing.
- OpenSSH descriptor handoff support.
- systemd transient units and cgroup v2.
- Loop devices, mount namespaces, seccomp, and Landlock.
- Sufficient ext4 or other certified storage with tested snapshot-copy behavior.

## Guest baseline

- Debian-derived minimal Linux for release 1.
- systemd new enough for system credentials and required transient-unit properties.
- OpenSSH with socket-activated `sshd -i` and SFTP.
- Kernel with virtio block, serial, vsock, and required filesystem support.

## Client baseline

Native OpenSSH is primary. SCP, SFTP, rsync, PTY, forwarding, IDE/editor integrations, and selected SSH libraries require exact tests. Clients without fd passing use the explicit stdio compatibility variant.

## Version boundaries

- Machine manifest schema declares compatible runtime ranges.
- Runtime manifest declares supported machine schemas and guest minimums.
- Saved execution state is exact-generation bound.
- Existing raw disks remain owner data and are not template-rebased.

## Unavailable by default

Non-x86 hosts, non-Linux hosts, QEMU/Firecracker backends, non-systemd guests, public cloud providers, and implicit networking are unsupported until a named decision and certification exist.
