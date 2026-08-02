# Canonical Documentation Manifest

Status: **Normative documentation authority**

## 1. Precedence

When repository documents conflict, apply this order:

1. Exact certified evidence for the exact commit and tuple, limited to its stated claim.
2. `docs/INVARIANTS.md` and `docs/ANTI-INVARIANTS.md`.
3. `docs/SCOPE.md`.
4. Accepted decisions in `docs/DECISIONS.md`.
5. `docs/ARCHITECTURE.md` and `docs/VARIANTS.md`.
6. `docs/CERTIFICATION.md`, `docs/SECURITY.md`, `docs/RECOVERY.md`, and `docs/RELEASE.md`.
7. `docs/BUILD-PLAN.md` and `docs/BUILD.md`.
8. Reference records.
9. Research documents.
10. Historical predecessor material.

A later date does not automatically outrank a higher-authority document. A predecessor file never outranks native `.z` norms.

## 2. Document classes

- **Normative:** defines what `.z` is or must do.
- **Operational reference:** binds an exact host, dependency, root, or compatibility tuple.
- **Plan:** authorizes ordered future work but proves none of it.
- **Evidence:** records observed results for exact inputs.
- **Research:** informs decisions but is not product authority.
- **Historical:** retained for provenance only.

## 3. Required consistency

All native documents must identify:

- Repository `StealthEyeLLC/.z`.
- Product mark `.z`.
- Spoken name Z.
- CLI `z`.
- Predecessor as `StealthEyeLLC/-z-` reference-only authority.
- No certification inheritance.
- The zero-controller and no-guest-agent baseline.

## 4. Checksums

`SHA256SUMS` is the normalized digest manifest for committed text and machine-readable records. It excludes itself. Regenerate it deterministically after canonical content changes.
