# `.z` Current Status

Status: **Canonical documentation initialized; product implementation not started**

## Repository

- Repository: `StealthEyeLLC/.z`
- Native seed: `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`
- Native seed tree: `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`
- Default branch: `main`
- Canonical implementation branch: `build/z-v2-minimal`

## Documentation

The canonical architecture, scope, invariants, anti-invariants, variants, decisions, change control, build contract, full build plan, certification, security, recovery, release, reference, research, provenance, and machine-readable lock records are established.

## Predecessor

Latest predecessor certified Phase 0B checkpoint:

- Repository: `StealthEyeLLC/-z-`
- Branch: `build/z-v1-cleanroom`
- Commit: `86c7623277be8734b89dc5bdf874620e33744a26`
- Tree: `c479417e841667dc981dfc7eff7b5c42212f3284`
- Parent plan baseline: `98cef29d6acbde532bfd1387b8c00d034dcc3962` / `19ba515e5f5960179c3a96d3b346ce565ec0ffb3`

The predecessor proved its own disposable reboot semantics after repairing guest fixture shutdown behavior. No pass is inherited.

## Implementation host candidate

The verified retained VPS tuple is `z-impl-ovh-noble-amd64-k6.8.0-9001-januscape-v1`: OVH-hosted OpenStack Nova/KVM, Ubuntu 24.04.4 LTS, x86-64, six vCPUs, approximately 12 GB RAM, 100 GiB disk, running patched kernel `6.8.0-9001-generic` with rollback `6.8.0-136-generic` retained. Required KVM/vsock/TUN/systemd/descriptor primitives passed predecessor host verification.

Current drift note: `/var/run/reboot-required.pkgs` names `dbus-broker`, although that package is not currently installed and the host remains healthy. This must be reconciled before a new `.z` implementation-host checkpoint.

## Product absence

There is no `.z` source implementation, `z` executable, guest image, product disk, machine, runtime bundle, product service, listener, release candidate, certification, or release.

## Next permitted work

Phase 0 implementation bootstrap from `docs/BUILD-PLAN.md`: revalidate repository and host identities, resolve exact unresolved dependencies, establish distinct `.z` implementation roots, and create a documentation/evidence checkpoint before product coding.
