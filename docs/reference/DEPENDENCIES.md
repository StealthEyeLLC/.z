# `.z` Dependency Reference

Status: **Partially locked planning record; unresolved entries block product build**

Machine-readable authority: `assets/dependencies.lock.json`.

## Reusable verified predecessor inputs

These inputs may be reused only after digest verification and explicit `.z` provenance binding:

- Debian snapshot `20260731T120000Z`, trixie amd64 main.
- `mmdebstrap` `1.5.7-1+deb13u1`.
- Rust `1.97.1`, target `x86_64-unknown-linux-gnu`.
- Cloud Hypervisor v53.0 commit `9ed824d6d08df3e96f7d5f50795d9449ac99f431`.
- `CLOUDHV.fd` tag `ch-1e1b96f126`, commit `1e1b96f1264a9c9532cbeb053c8c05885a7d2c78`.

Reuse does not transfer tests or release status.

## Unresolved `.z` locks

Before product build, resolve and record:

- Exact Cloud Hypervisor source/config with `fw_cfg` support and `ch-remote` output.
- Exact systemd source/package providing `systemd-ssh-proxy` and credential behavior.
- Exact mkosi version, source, package closure, and configuration semantics.
- Exact OpenSSH client/server versions and required configuration behavior.
- Exact guest kernel/package closure.
- Exact signing format and verification tooling.
- Exact `passt` version for `net-user-v1`, if enabled.

## Rule

No ambient host executable, floating branch, unversioned URL, latest tag, mutable package index, or third-party PPA is an accepted dependency.
