# `.z` Implementation-Host Candidate

Status: **Externally verified candidate; must be revalidated before `.z` implementation evidence**

## Identity

| Field | Value |
|---|---|
| Tuple | `z-impl-ovh-noble-amd64-k6.8.0-9001-januscape-v1` |
| Provider role | OVH-hosted KVM VPS |
| Virtual platform | OpenStack Nova 19.3.2 on KVM; SeaBIOS |
| Host label | `vps-c9f04f5e` |
| Distribution | Ubuntu 24.04.4 LTS |
| Architecture | x86-64 |
| CPU | Intel Core Processor, Haswell, no TSX |
| vCPUs | 6 |
| Memory | 11,956,740 kB |
| Swap | none |
| Root disk | 100 GiB virtual disk; ext4 root |
| Running kernel | `6.8.0-9001-generic` |
| Kernel package | `6.8.0-9001.1+zcve2026533591` |
| Rollback kernel | `6.8.0-136-generic` retained |
| Host systemd | 255 |

Private addresses, MAC addresses, credentials, tokens, and recovery material are excluded.

## Kernel security binding

The kernel derives from Ubuntu Noble `linux 6.8.0-136.136` plus upstream CVE-2026-53359 fix commit `81ccda30b4e83d8f5cc4fd50503c44e3a33abfeb`. Patch SHA-256: `84d5f450aaff799e1e7cf9392a137cb9afc9702baa3c6c5dbc9343e6d6c05c6c`.

Installed compressed `kvm.ko` SHA-256: `27c53953087080c7baf9119d62f2e61ef3a81f2faed12eb086359b5cf40580b8`; loaded srcversion: `403F1A311A13D8B84CC56BF`; nested KVM: enabled.

## Verified predecessor primitives

KVM API 12, VM/vCPU creation, AF_VSOCK, `/dev/vhost-vsock`, TUN/TAP, SCM_RIGHTS, OpenSSH fd passing, transient systemd, loop, mount namespaces, Landlock ABI 4, seccomp, package health, Baby, SSH, and Caddy passed on this tuple.

## Current capacity observation

At 2026-08-02 inspection, `/` had 87,165,034,496 bytes available and `/boot` had 680,804,352 bytes available. The ext4 root does not support reflinks.

## Drift requiring resolution

The original host record stated no reboot was required. The current live host has `/var/run/reboot-required.pkgs` containing `dbus-broker`, timestamped 2026-08-01T21:58:37Z. `dbus-broker` is not currently installed, ordinary `dbus.service` is active, systemd is running, failed units are zero, NTP is synchronized, and dpkg audit is clean.

Do not delete the flag or reboot merely to make documentation match. Determine its provenance, decide whether reboot is required, then recapture a new `.z` host checkpoint if material state changes.

## Boundary

This host record is derived from predecessor evidence and a fresh read-only inspection. It does not certify `.z`, and Baby remains implementation infrastructure only.
