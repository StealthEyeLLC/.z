# `.z` Invariants

Status: **Normative and non-negotiable**

A conforming `.z` implementation preserves every invariant below.

## Identity and provenance

1. Native `.z` history descends from the real `StealthEyeLLC/.z` repository seed.
2. Predecessor files and evidence retain exact repository, commit, tree, path, and digest provenance.
3. No predecessor test, certification, release, or product claim is inherited by `.z`.
4. Every machine has one immutable UUID and one persistent exact SSH host-key pin.
5. Alias changes do not rotate machine identity; fork and import-as-new do.

## Computer semantics

6. A running machine is a real KVM Linux VM, not a container or process sandbox represented as a VM.
7. The guest root account is unrestricted by product policy.
8. The ordinary guest filesystem persists on an inspectable raw disk.
9. Guest package installation, users, services, files, compilers, containers, and kernel updates behave like an ordinary Linux computer.
10. No guest NIC exists unless the owner explicitly selects a finite network variant.

## Authority

11. The raw disk plus one inspectable manifest are the only durable machine authorities.
12. Host systemd is the sole running-machine lifecycle authority.
13. Strict authenticated SSH is the readiness authority.
14. Guest systemd is the exact non-shell command lifecycle authority.
15. Live systemd, cgroup, process, socket, disk, and identity evidence outrank cached state.

## SSH and credentials

16. Baseline access is native OpenSSH over AF_VSOCK.
17. First contact is prebound; TOFU is prohibited.
18. Changed, missing, cross-bound, or malformed host keys fail closed.
19. Credential bytes do not appear in the guest image, reusable metadata, VMM argv, logs, or repository.
20. The baseline credential path is host systemd credentials to Cloud Hypervisor `fw_cfg` to guest systemd credentials to stock `sshd -i`.
21. The descriptor-handoff proxy exits after handoff; compatibility relay processes are connection-scoped.

## Lifecycle and failure truth

22. Ordinary reboot is authenticated guest-native reboot, not VMM reset.
23. Successful ordinary reboot proves a changed guest boot ID with unchanged UUID, host key, authorization, and persistent disk evidence.
24. Hard reset is an explicit, separately certified operation and is never silently substituted.
25. Clean stop is attempted before force termination; force is explicit.
26. Unknown outcome never becomes success.
27. Concurrent mutation has one deterministic winner.
28. Every durable mutation uses confinement, locking, temporary files, fsync, atomic publication, and readback appropriate to the object.
29. Killing `z` at any mutation boundary cannot produce a valid-looking partial object.

## Minimality and cleanup

30. There is no permanent Z controller, daemon, database, scheduler, guest agent, or custom guest protocol.
31. When all machines are stopped, no Z-owned process remains.
32. Stopped-machine cleanup leaves no owned runtime socket, mount, loop device, TAP, transient unit, or stale lock.
33. Builders, image tools, update tools, and `ch-remote` are never persistent background services.
34. The core exposes finite capabilities, not a generic provider/plugin framework.

## Release and security

35. Runtime bundles are immutable, digest-addressed, independently versioned, atomically switched, and reversibly activated.
36. Existing disks are never silently rebased onto new templates.
37. Saved execution state is bound to an exact certified VMM/firmware generation.
38. Secrets and private infrastructure identifiers are excluded from public evidence.
39. Release claims bind exact commit, tree, host requirements, runtime bundle, guest image, firmware, dependency, and evidence identities.
40. Any violated invariant blocks release.
