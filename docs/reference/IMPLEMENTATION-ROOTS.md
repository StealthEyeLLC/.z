# `.z` Planned Implementation Roots

Status: **Normative path plan; not yet materialized**

`.z` uses paths distinct from predecessor Z roots.

| Name | Planned path | Purpose | Completion state |
|---|---|---|---|
| source | `/var/lib/baby-quirt/workspaces/dot-z-build-v2-minimal` | authoritative `.z` workspace | not materialized |
| durable | `/var/lib/dot-z-implementation/v2-minimal` | durable implementation outputs | not materialized |
| assets | `/var/lib/dot-z-implementation/v2-minimal/assets` | verified VMM, firmware, helpers | not materialized |
| build | `/var/lib/dot-z-implementation/v2-minimal/build` | isolated builders/toolchains | not materialized |
| evidence | `/var/lib/dot-z-implementation/v2-minimal/evidence` | sanitized host evidence | not materialized |
| machines-reserved | `/var/lib/dot-z-implementation/v2-minimal/machines-reserved` | must remain empty before product phase | not materialized |
| cache | `/var/cache/dot-z-implementation/v2-minimal` | verified immutable downloads/indexes | not materialized |
| staging | `/var/tmp/dot-z-implementation/v2-minimal` | exact owned temporary staging | not materialized |
| runtime | `/run/dot-z-implementation/v2-minimal` | transient proof runtime | not materialized |

## Modes

Planned durable/cache roots are `root:root 0750`; staging/runtime are `root:root 0700`; read-only toolchains and assets use the minimum executable/read modes required by their manifests.

## Cleanup

Cleanup is exact-path and manifest-based. It never uses age, broad wildcard discovery, shared-prefix guessing, or filesystem-wide deletion. It refuses symlink traversal, mount-boundary escape, unexpected ownership, extra hard links, and unknown content.

## Capacity

Before materialization, recalculate worst-case build, evidence, snapshot, failure, and rollback requirements. Preserve at least a 20 GiB failure reserve and a separately justified inode floor.

## Copy policy

On the current ext4 host, reflink is unavailable. Use a verified sparse copy to an owned `.partial` path, content/allocation/hole verification, fsync, and atomic rename. Interrupted work must never publish the final name.
