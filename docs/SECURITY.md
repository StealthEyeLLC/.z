# `.z` Security Model

Status: **Normative target model; not a security certification**

## 1. Trust boundaries

- The owner controls the host installation and owner SSH identity.
- The host kernel/KVM boundary isolates guests from the host and one another.
- Cloud Hypervisor and firmware are pinned runtime components.
- The guest is owner-controlled and may run arbitrary root code.
- OpenSSH authenticates both machine and owner.
- Repository and release signatures authenticate software artifacts, not guest behavior.

## 2. Threats addressed

- Wrong-machine connection.
- TOFU substitution and silent host-key replacement.
- Cross-binding credentials between machines.
- Secret exposure in process arguments, logs, images, or shared metadata.
- Symlink/path traversal during state mutation.
- Stale PID/socket reuse.
- Partial durable publication.
- Concurrent lifecycle races.
- Implicit network exposure.
- Supply-chain substitution.
- False success after disconnect or process death.

## 3. Core controls

- Exact UUID and host-key pin.
- `StrictHostKeyChecking=yes`, `IdentitiesOnly=yes`, and machine-specific known-hosts files.
- Credential delivery through systemd credentials and file-backed `fw_cfg`.
- Safe path resolution with `openat2`, `O_NOFOLLOW`, or equivalent.
- Machine locks and PID start-time binding.
- Temporary files, fsync, atomic rename, and directory fsync.
- No guest NIC by default.
- Immutable runtime generations and digest verification.
- Minimal transient processes and positive cleanup proof.
- UNKNOWN outcomes instead of inferred success.

## 4. Non-goals

The baseline does not protect the owner from software they intentionally run as guest root. It does not provide hostile multi-tenant scheduling, anonymous public VM hosting, or a cloud-provider control plane.

## 5. Host maintenance

The current implementation host runs a locally built fixed Noble kernel and retains a tested rollback kernel. It must not be silently upgraded, removed, or treated as permanently trusted. The current `dbus-broker` reboot-required marker must be reconciled before implementation certification.

## 6. Disclosure and public evidence

Public evidence excludes secrets, private addresses, MAC addresses, private machine IDs where unnecessary, tokens, credentials, and recovery payloads. Sanitization must not remove the facts needed to verify a claim.
