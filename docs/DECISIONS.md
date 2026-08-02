# `.z` Architectural Decisions

Status: **Normative accepted decisions**

## D-001 — Native successor repository

`.z` uses `StealthEyeLLC/.z` native history beginning at `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`. `StealthEyeLLC/-z-` is immutable predecessor research and evidence only.

## D-002 — Deliver the computer directly

The product abstraction is a persistent KVM Linux computer, not durable product operations. Ordinary Linux behavior remains ordinary Linux behavior.

## D-003 — Zero permanent control plane

No controller daemon, product database, scheduler, broker, metadata service, or guest agent is part of the baseline.

## D-004 — Direct Cloud Hypervisor launch

Baseline start uses the pinned Cloud Hypervisor CLI under a host systemd transient unit. `ch-remote` is reserved for finite advanced operations and is never persistent.

## D-005 — Raw persistent disk and one manifest

The raw disk is the durable computer. One inspectable machine manifest carries only identity and launch metadata not naturally stored in the disk.

## D-006 — AF_VSOCK OpenSSH

OpenSSH is the universal interactive and file-transfer plane. The guest has no NIC by default.

## D-007 — Exact prebound host identity

Each machine has an immutable UUID and persistent Ed25519 host key created before first connection. Static machine-specific `known_hosts` replaces TOFU and executable baseline lookup.

## D-008 — Descriptor handoff

Native OpenSSH uses `ProxyUseFdpass=yes` with a pinned upstream proxy where possible. A stdio relay is an explicit compatibility variant only.

## D-009 — `fw_cfg` systemd credential chain

Host systemd credentials are supplied to Cloud Hypervisor file-backed `fw_cfg`, imported by guest systemd, and consumed by stock socket-activated `sshd -i`. Secrets do not enter argv or reusable images.

## D-010 — Reboot/reset separation

`z reboot` is authenticated guest-native reboot. `z reset --hard` is an explicit VMM reset with independent certification. Clean stop/start is neither operation.

## D-011 — Guest systemd exact execution

Exact non-shell commands are guest systemd transient units created through authenticated SSH/D-Bus, with binary data moved through SFTP.

## D-012 — Declarative image construction

The core image is built declaratively, initially from a pinned Debian snapshot with EDK2. Custom GPT/loop/EFI/GRUB assembly is not the target baseline.

## D-013 — Immutable runtime generations

Host runtime assets are packaged as immutable, digest-addressed generations selected by an atomic `current` pointer and protected by preflight, canary, and rollback.

## D-014 — Finite variants

Network, firmware, compatibility relay, and advanced Cloud Hypervisor features are finite named variants with independent evidence. There is no generic provider framework.

## D-015 — Verified implementation-host candidate

The retained OVH/OpenStack KVM VPS tuple `z-impl-ovh-noble-amd64-k6.8.0-9001-januscape-v1` is accepted as an implementation-host candidate, not a runtime or release dependency. Drift requires revalidation and a new tuple when material.

## D-016 — Predecessor reboot proof is guidance, not inheritance

The predecessor certified repaired Phase 0B at `86c7623277be8734b89dc5bdf874620e33744a26`. `.z` must reproduce and certify its own reboot path on its own image, runtime, and source.
