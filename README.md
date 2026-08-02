# `.z`

`.z` is the canonical repository for **Z**, spoken “Z”, CLI `z`.

Z is intended to deliver a persistent, unrestricted-root Linux computer as a real KVM virtual machine while owning as little integration machinery as possible. The baseline uses Cloud Hypervisor, a raw persistent disk, host and guest systemd, OpenSSH over AF_VSOCK, exact prebound SSH identity, and a finite CLI. It does not use a permanent controller, product database, guest agent, custom guest protocol, hidden scheduler, or default guest NIC.

## Repository state

- Native `.z` history begins at seed commit `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`.
- Canonical documentation and future implementation branch: `build/z-v2-minimal`.
- Predecessor research authority: `StealthEyeLLC/-z-` at certified Phase 0B commit `86c7623277be8734b89dc5bdf874620e33744a26`, tree `c479417e841667dc981dfc7eff7b5c42212f3284`.
- Predecessor evidence is reference-only and confers no `.z` certification.
- No `.z` product source, binary, guest disk, machine, service, listener, release, or certification exists at documentation initialization.

## Read order

1. [`AGENTS.md`](AGENTS.md)
2. [`docs/INDEX.md`](docs/INDEX.md)
3. [`docs/MANIFEST.md`](docs/MANIFEST.md)
4. [`docs/SCOPE.md`](docs/SCOPE.md)
5. [`docs/INVARIANTS.md`](docs/INVARIANTS.md)
6. [`docs/ANTI-INVARIANTS.md`](docs/ANTI-INVARIANTS.md)
7. [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
8. [`docs/BUILD-PLAN.md`](docs/BUILD-PLAN.md)
9. [`docs/CERTIFICATION.md`](docs/CERTIFICATION.md)
10. [`docs/STATUS.md`](docs/STATUS.md)

## Claim boundary

Documentation describes the intended system. Only exact, committed evidence may establish an implemented or certified claim. Predecessor evidence remains predecessor evidence.

No license grant is made by the current repository contents. See [`CONTRIBUTING.md`](CONTRIBUTING.md).
