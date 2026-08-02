# `.z` Glossary

- **`.z`** — product mark and repository identity.
- **Z** — spoken product name.
- **`z`** — command-line interface.
- **Machine** — one persistent Linux computer with immutable UUID, raw disk, and SSH host identity.
- **Alias** — validated owner-facing name resolving to a UUID; not identity.
- **Runtime generation** — immutable host bundle containing `z`, VMM, helper, firmware, manifest, and digests.
- **Manifest** — inspectable durable metadata not naturally contained in the raw disk.
- **Readiness** — successful strict machine and owner authentication over SSH.
- **Orderly reboot** — guest-native systemd reboot with same identity and disk, changed guest boot ID.
- **Hard reset** — explicit VMM reset; not orderly reboot.
- **Cold start** — launch after the previous VMM has fully stopped.
- **Variant** — finite named configuration with independent compatibility and evidence.
- **Predecessor** — `StealthEyeLLC/-z-`; research and evidence source without claim inheritance.
- **Implementation host** — infrastructure used to build/test `.z`; not a product dependency.
- **UNKNOWN** — terminal state when evidence cannot prove success or a more specific failure.
