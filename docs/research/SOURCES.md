# `.z` Primary Source Register

Implementation research must prefer primary and authoritative sources:

- Linux KVM documentation and exact stable/source commits.
- Ubuntu source packages, signed metadata, changelogs, and security notices for the implementation host.
- Debian snapshot metadata, signed indexes, source packages, and package files for the guest.
- Cloud Hypervisor source, release notes, API/CLI documentation, `fw_cfg` documentation, and compatibility statements.
- systemd source and manuals for credentials, transient units, fd passing, and `systemd-ssh-proxy`.
- OpenSSH manuals and source for client configuration, host-key verification, proxy behavior, SCP, SFTP, forwarding, and `sshd -i`.
- mkosi source and manual.
- Rust toolchain manifests and component digests.
- Rust Hypervisor Firmware and Boot Loader Specification primary documents.
- `passt` source and documentation for the optional user-network variant.

Third-party summaries may help discovery but do not establish a dependency, security fix, compatibility claim, or release gate.
