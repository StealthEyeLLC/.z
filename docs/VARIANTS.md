# `.z` Variants

Status: **Normative finite-variant registry**

A variant is an explicitly named, bounded configuration with dedicated compatibility and certification evidence. Undeclared combinations are unavailable.

## Core baseline: `core-v1`

- x86-64 Linux host with KVM.
- Cloud Hypervisor only.
- EDK2 `CLOUDHV.fd`.
- Raw persistent disk.
- AF_VSOCK OpenSSH.
- Native descriptor handoff through bundled `systemd-ssh-proxy` or an exact equivalent.
- Static UUID-bound exact host-key pin.
- `Network None`.
- Clean guest-native reboot.
- Cold stop/start, cold snapshots, and immutable runtime bundles.

## Connection variant: `stdio-compat-v1`

A connection-scoped stdio relay for clients that cannot use descriptor passing. It is not the native OpenSSH baseline, exits with the connection, and receives separate interoperability and cleanup tests.

## Network variants

- `net-none-v1`: no virtual NIC; baseline.
- `net-user-v1`: explicit user networking, preferably through pinned `passt`, after dedicated proof.
- `net-tap-v1`: explicit TAP networking with exact host resource ownership and cleanup proof.

No network variant may be activated implicitly.

## Firmware candidate: `rhf-bls-v1`

Rust Hypervisor Firmware plus Boot Loader Specification is an optimization candidate only. It becomes selectable only after kernel-update, fallback, 100-reboot, corruption, serial-recovery, and NVRAM-independence certification. The core does not indefinitely ship parallel user-selectable firmware backends.

## Advanced Cloud Hypervisor variants

CPU resize, memory resize, disk hotplug, VFIO, live snapshots, migration, SEV-SNP, and TDX are individually unavailable until exact host capability, runtime build, machine declaration, compatibility, failure, and cleanup gates pass.

## Non-variants

QEMU production mode, Firecracker, containers, nspawn, Docker, Kubernetes, remote cloud providers, and generic VMM/provider plugins are not `.z` variants.
