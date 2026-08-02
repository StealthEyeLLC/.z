# `.z` Release Policy

Status: **Normative; no release exists**

## Release object

A release is an immutable runtime bundle, declarative guest image input/output record, compatibility manifest, signatures, checksums, installation procedure, rollback procedure, and complete certification evidence for exact variants.

## Publication stages

1. Documentation checkpoint.
2. Implementation checkpoint.
3. Reboot-repair checkpoint.
4. Feature-complete internal candidate.
5. Release candidate.
6. Independent clean installation and recovery verification.
7. Certified release.

No earlier stage may use a later label.

## Required identities

Record exact `.z` commit/tree, source-date epoch, compiler/toolchain, dependency closure, Cloud Hypervisor commit/features/digest, firmware digest, helper digests, image digest, schema range, host requirements, and evidence manifest.

## Installation

Installation verifies signatures and every digest offline before activating anything. It creates no permanent service except owner-selected machine units while machines run. The installation must be removable without deleting machine disks unless explicitly requested.

## Rollback

The previous runtime generation remains intact through canary verification. Rollback restores the exact prior bundle and firmware. Guest disk state is not silently rolled back with the host runtime.

## Revocation

A security or integrity failure may revoke a release claim, but historical evidence remains immutable and the revocation cites the exact affected tuple.
