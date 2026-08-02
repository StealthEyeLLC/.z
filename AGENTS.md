# `.z` Agent Instructions

This file is the normative entry point for any human or automated contributor.

## 1. Identity

- Repository: `StealthEyeLLC/.z`
- Product mark: `.z`
- Spoken name: Z
- CLI: `z`
- Default branch: `main`
- Implementation branch: `build/z-v2-minimal`
- Native-history seed: `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`
- Native-history seed tree: `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`

Never represent `StealthEyeLLC/-z-`, `build/z-v1`, or `build/z-v1-cleanroom` as native `.z` history.

## 2. Mandatory read order

Read, in order:

1. `docs/MANIFEST.md`
2. `docs/SCOPE.md`
3. `docs/INVARIANTS.md`
4. `docs/ANTI-INVARIANTS.md`
5. `docs/ARCHITECTURE.md`
6. `docs/VARIANTS.md`
7. `docs/DECISIONS.md`
8. `docs/CHANGE-CONTROL.md`
9. `docs/BUILD-PLAN.md`
10. `docs/CERTIFICATION.md`
11. `docs/STATUS.md`
12. Relevant `docs/reference/` records

If documents conflict, `docs/MANIFEST.md` defines precedence.

## 3. Non-negotiable baseline

The baseline is one real KVM Linux VM per running machine, Cloud Hypervisor, a persistent raw disk, unrestricted guest root, OpenSSH over AF_VSOCK, host and guest systemd as lifecycle authorities, strict prebound SSH host-key verification, no guest NIC by default, no permanent Z process, and no product-owned database, controller, scheduler, guest agent, or custom guest protocol.

Do not solve a problem by silently introducing an anti-invariant.

## 4. Evidence rules

- A plan is not implementation.
- A passing predecessor checkpoint is not a `.z` pass.
- A version string is not provenance.
- Process absence, cleanup, identity continuity, and failure truth require positive evidence.
- UNKNOWN is a valid terminal result; invented success is not.
- Every durable checkpoint records exact commit, tree, inputs, tests, cleanup, and claim boundary.
- Secrets, public addresses, MAC addresses, tokens, private keys, and recovery credentials do not enter the repository.

## 5. Change rules

Architectural changes require an entry in `docs/DECISIONS.md` and compliance with `docs/CHANGE-CONTROL.md`. Do not force-push, rewrite published evidence, transfer predecessor claims, or broaden the core into a generic provider framework.

## 6. Host boundary

The currently accepted implementation-host candidate is `z-impl-ovh-noble-amd64-k6.8.0-9001-januscape-v1`. It is infrastructure only. It is not a runtime dependency or release identity. Revalidate it before implementation because the live host currently has a `dbus-broker` reboot-required marker not present in the original host record.

## 7. Completion language

Use precise states: documented, planned, materialized, implemented, tested, certified, released. Do not collapse them into “done.”
