# `.z` Build Contract

Status: **Normative build policy; no product build exists yet**

## 1. Clean inputs

A build begins from an exact `.z` commit and tree, an exact implementation-host tuple, a machine-readable dependency lock, an empty output root, and no ambient Cargo registry, host Rust toolchain, mutable mirror, shell profile, or unrecorded package input.

## 2. Outputs

The build eventually produces:

- A declarative raw guest image.
- A pinned Cloud Hypervisor binary with recorded features.
- Pinned `ch-remote`.
- Pinned `systemd-ssh-proxy` or exact compatible helper.
- Pinned firmware.
- The `z` binary.
- An immutable runtime manifest, checksums, and signature.
- Complete build logs and dependency provenance.

## 3. Reproducibility

Two independent clean builds from identical inputs must produce either byte-identical outputs or a documented, normalized equivalence with all nondeterminism identified. No release can depend on an unexplained difference.

## 4. Supply chain

Every source archive, repository commit, package index, package file, toolchain component, binary, firmware image, and patch is pinned and digest-verified. Network access during final assembly is denied unless the build phase explicitly records and verifies each fetched object.

## 5. Host isolation

The current predecessor implementation roots are not native `.z` roots. `.z` uses distinct planned roots from `docs/reference/IMPLEMENTATION-ROOTS.md`. Reuse of verified immutable artifacts requires explicit digest binding and provenance, not path coincidence.

## 6. Current status

The dependency record intentionally marks mkosi, systemd helper packaging, and the exact `.z` Cloud Hypervisor build as unresolved. Product build work is blocked until those entries become exact locks.
