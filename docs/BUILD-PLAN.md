# `.z` — Z Minimal-Power Architecture and Full Build Plan

**Target repository:** `StealthEyeLLC/.z`
**Product mark:** `.z`
**Spoken name:** Z
**CLI:** `z`
**Latest predecessor certified baseline:** `StealthEyeLLC/-z-` `build/z-v1-cleanroom` commit `86c7623277be8734b89dc5bdf874620e33744a26`, tree `c479417e841667dc981dfc7eff7b5c42212f3284`
**Original plan source baseline:** commit `98cef29d6acbde532bfd1387b8c00d034dcc3962`, tree `19ba515e5f5960179c3a96d3b346ce565ec0ffb3`
**Native `.z` seed:** commit `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`
**Document purpose:** Build the smallest coherent successor to the original Z architecture while retaining its real-KVM, unrestricted-root, persistent-computer, SSH-native, fail-closed, and zero-controller guarantees.

> All new branches, code, releases, checkpoints, and product claims in this document belong to `StealthEyeLLC/.z`. The predecessor repository is an immutable research and evidence source only. Its commit must be imported through explicit provenance and must never be represented as native `.z` history.

## 1. Executive decision

The proposed architecture is not more bloated than the original at runtime. It is slightly larger as a packaged runtime bundle, but materially smaller as an implementation and operational system.

The redesign keeps:

- Real KVM Linux virtual machines.
- Cloud Hypervisor.
- Persistent raw disks.
- Unrestricted guest root.
- OpenSSH over AF_VSOCK.
- Host and guest systemd as lifecycle authorities.
- Native SSH, SCP, SFTP, rsync, PTY, forwarding, and IDE compatibility.
- Exact non-shell execution through guest systemd.
- No guest agent or custom guest protocol.
- No product database, permanent controller, or hidden scheduler.
- No guest NIC by default.
- Stable, prebound machine identity with no TOFU.
- Zero Z-owned processes when all machines are stopped.

The redesign removes or replaces most product-owned integration glue:

- Custom raw-image partition and GRUB construction.
- Private Cloud Hypervisor create/boot API orchestration for baseline launch.
- Custom SMBIOS Type 11 credential serialization.
- The custom native vsock connector where an upstream proxy can be bundled.
- Executable `KnownHostsCommand` identity lookup.
- Ordinary reboot semantics implemented through the VMM reset API.
- Monolithic runtime and machine upgrade coupling.

## 2. Comparison with the original architecture

| Dimension | Original Z architecture | Proposed architecture |
| --- | ---: | ---: |
| Runtime processes | Excellent | Same |
| Guest weight | Excellent | Same initially; potentially lower later |
| Custom integration code | High | Approximately 40–50% lower |
| Build friction | High | Much lower |
| SSH ecosystem compatibility | Excellent | Same or better |
| VM capability ceiling | High | Same, with easier advanced exposure |
| Upgradeability | Moderate | Excellent |
| Current evidence maturity | Phase 0B semantic reboot proof certified in predecessor | Unproven for `.z` until recertified |
| Architectural score | 7.5/10 | 9/10 after certification |

The original `build/z-v1` executable proof harness contains 1,387 lines of shell, Python, and C. Approximately 607 lines—44%—belong directly to the image builder, native vsock connector, private VMM API client, and executable host-key lookup that the new composition can eliminate. This measures current proof glue; it is not a promise about final Rust source size.

### 2.1 Runtime bloat

When stopped:

- Original: zero Z-owned processes.
- Proposed: zero Z-owned processes.

When running:

- Original: one Cloud Hypervisor process per machine plus connection-scoped guest `sshd` processes.
- Proposed: the same.

The SSH proxy exits after descriptor handoff. `ch-remote`, `mkosi`, image builders, and update tools never run persistently.

### 2.2 Distribution size

The runtime bundle adds:

- `systemd-ssh-proxy`.
- `ch-remote`.
- Cloud Hypervisor compiled with `fw_cfg` support.

This is expected to be small relative to Cloud Hypervisor, firmware, and the guest disk, but exact static and dynamic sizes must be measured from release artifacts.

### 2.3 Guest size

Release 1 retains the proven EDK2 path, so guest size remains approximately equal. If Rust Hypervisor Firmware and Boot Loader Specification integration later pass certification, GRUB and part of the UEFI path can be removed.

### 2.4 Preventing future bloat

The first release must not ship:

- Both EDK2 and Rust Hypervisor Firmware as selectable user backends.
- Both Cloud Hypervisor and QEMU as product engines.
- Multiple baseline SSH trust models.
- A generic VMM or provider plugin framework.
- Live migration, VFIO, confidential computing, and every network profile in the core release.
- Parallel custom and upstream native SSH connector implementations indefinitely.

Ship one certified minimal core. Add finite advanced capabilities only after the core passes.

## 3. Final architecture

### 3.1 Sole authorities

| Concern | Sole authority |
| --- | --- |
| Durable machine data | Raw disk plus one inspectable machine manifest |
| Host lifecycle | Host systemd transient unit |
| Guest readiness | Strictly verified SSH authentication |
| Guest command lifecycle | Guest systemd transient unit |
| Machine identity | Immutable UUID plus exact persistent SSH host-key pin |
| Data transport | OpenSSH and SFTP over AF_VSOCK |
| Advanced VMM operations | Cloud Hypervisor through upstream `ch-remote` |
| Runtime state | Live systemd, cgroup, process, and socket evidence |

There is no Z daemon, database, controller, scheduler, guest agent, metadata service, or custom guest protocol.

### 3.2 Credential path

The credential path is:

```text
host machine identity
    -> host systemd LoadCredential
    -> Cloud Hypervisor fw_cfg
    -> guest systemd system credentials
    -> ImportCredential
    -> stock sshd -i
```

The standard guest credentials are:

```text
z.ssh.host_key
z.ssh.host_key.pub
z.ssh.authorized_keys.root
```

Cloud Hypervisor exposes them as file-backed `fw_cfg` entries under:

```text
opt/io.systemd.credentials/
```

Credential bytes never appear in Cloud Hypervisor argv, the guest image, or reusable metadata.

### 3.3 SSH identity

Each machine has:

- One immutable UUID.
- One persistent Ed25519 host key generated before first connection.
- One static machine-specific `known_hosts` file.
- One generated SSH configuration stanza.

The client uses:

```sshconfig
Host z-work
    User root
    HostKeyAlias zid-f3204325-1a20-4d8a-944f-08dd9e0d0915
    ProxyCommand /absolute/path/z proxy --fdpass z-work %p
    ProxyUseFdpass yes
    UserKnownHostsFile /absolute/path/machines/f3204325-1a20-4d8a-944f-08dd9e0d0915/ssh/known_hosts
    StrictHostKeyChecking yes
    CheckHostIP no
    IdentityFile /absolute/path/identity/owner_ed25519
    IdentitiesOnly yes
```

Alias rename does not rotate identity. Fork and import-as-new rotate UUID and host key. Changed keys fail closed. A wildcard host CA is not the baseline because it would allow a different CA-signed key for the same UUID principal, weakening the original exact-key binding requirement.

### 3.4 Reboot semantics

- `z reboot NAME` performs authenticated guest-native `systemctl reboot`.
- `z reset NAME --hard` invokes the Cloud Hypervisor VMM reset operation.
- `z stop NAME` requests a clean guest shutdown.
- `z stop NAME --force` explicitly terminates the VMM.

A successful ordinary reboot requires:

- A changed guest boot ID.
- The same machine UUID.
- The same pinned SSH host key.
- Strictly authenticated SSH reconnection.
- Preserved persistent disk evidence.

The VMM hard-reset path is independently certified and is never silently substituted for clean reboot.

### 3.5 Upgrade boundaries

Four layers are independently versioned:

1. Machine manifest schema.
2. Persistent guest operating system.
3. Host runtime bundle.
4. VMM saved execution state.

Existing disks are not rebased onto new templates. Guest packages update normally inside the machine. Runtime bundles switch atomically. Saved execution state remains bound to its exact supported VMM and firmware generation.

# 4. Full build plan

## Phase 0 — Bootstrap `.z` and preserve predecessor authority

Target repository:

```text
StealthEyeLLC/.z
```

The empty repository was bootstrapped with native seed commit `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`. The implementation branch was created from that exact parent:

```text
build/z-v2-minimal
```

Work:

1. Preserve seed commit `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`, as the exact native `.z` parent and record its tree before importing or adapting predecessor material.
2. Verify `build/z-v2-minimal` resolves to that exact seed before adding canonical documents; do not force-push or fabricate predecessor ancestry.
3. Create a machine-readable predecessor provenance record, for example `provenance/predecessor-z-v1-cleanroom.json`, containing:
   - Predecessor repository identity.
   - Source branch `build/z-v1-cleanroom`.
   - Latest certified source commit `86c7623277be8734b89dc5bdf874620e33744a26`.
   - Latest certified source tree `c479417e841667dc981dfc7eff7b5c42212f3284`.
   - Original plan-source parent `98cef29d6acbde532bfd1387b8c00d034dcc3962`, tree `19ba515e5f5960179c3a96d3b346ce565ec0ffb3`.
   - Exact imported-path and digest mapping.
   - Import timestamp and migration method.
   - A declaration that imported evidence does not certify `.z`.
4. Preserve predecessor evidence byte-for-byte under a clearly historical namespace such as `evidence/predecessor/z-v1-cleanroom/`, or retain it externally by immutable commit reference. Never rewrite historical evidence merely to change branding.
5. Import and adapt the governing architecture into the new root documents. New normative documents use:
   - Repository `StealthEyeLLC/.z`.
   - Product mark `.z`.
   - Spoken name Z.
   - CLI `z`.
6. Add a new `.z` `AGENTS.md` establishing the normative read order, non-negotiable baseline, implementation checkpoint rule, and predecessor-evidence boundary.
7. Follow the imported `docs/CHANGE-CONTROL.md` before making architectural changes.
8. Record decisions for direct Cloud Hypervisor CLI launch, `fw_cfg` credentials, static UUID-bound SSH pins, reboot/reset separation, declarative image construction, and versioned runtime bundles.
9. Record that no capability, isolation, persistence, unrestricted-root, or failure-truth guarantee is intentionally sacrificed.
10. Generate new `.z` root checksum manifests for adapted normative files while retaining the predecessor checkpoint's internal checksums unchanged.
11. Freeze the `.z` core release boundary before product coding.

Exit gate:

- Native seed commit `65c9b729d2de06ef49ba980ff89116f8afb3d9c0` and tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3` are recorded.
- The `.z` implementation branch descends from the real `.z` repository state.
- Every imported predecessor file has an exact provenance and digest mapping; reference-only material has an immutable commit/tree binding.
- All new governing documents consistently identify `.z`, Z, and CLI `z`.
- Historical evidence remains byte-identical and explicitly non-inheriting.
- No predecessor product or certification claim is silently transferred to `.z`.
- No `.z` product capability is claimed.

## Phase 1 — Reproduce and certify `.z` reboot semantics

The predecessor repaired its disposable fixture and certified orderly same-machine reboot at commit `86c7623277be8734b89dc5bdf874620e33744a26`. That result guides diagnosis but does not certify `.z`. Build a fresh `.z` disposable matrix covering:


1. Guest-native reboot with current EDK2.
2. Cloud Hypervisor API reset with current EDK2.
3. Cold stop/start with current EDK2.
4. Guest-native reboot with Rust Hypervisor Firmware.
5. Cloud Hypervisor API reset with Rust Hypervisor Firmware.

Capture for every run:

- Machine UUID and CID.
- SSH host-key fingerprint.
- Guest boot ID before and after.
- `/proc/cmdline`.
- Persistent sentinel hash.
- Serial socket inode before and after.
- VMM PID and start time.
- SSH listener and authenticated reconnect outcome.
- Final cleanup state.

Development threshold:

- 20 consecutive same-machine guest-native reboots.

Certification threshold:

- 100 consecutive reboots with injected client disconnections.

Use QEMU only as a diagnostic control if the failure must be localized between Cloud Hypervisor and firmware.

Exit gate:

- Guest-native reboot passes under the same machine identity.
- Cold stop/start passes.
- Hard reset is either independently proven or explicitly unavailable.
- No larger product scaffold begins before this gate passes.

## Phase 2 — Replace the image builder

Add:

```text
image/
  mkosi.conf
  mkosi.default/
  mkosi.repart/
  mkosi.extra/
guest/
  z-sshd.socket
  z-sshd@.service
  sshd_config
  tmpfiles.d/
  kernel-install/
```

Build Release 1 from the existing pinned Debian snapshot with EDK2.

The image contains:

- Minimal Debian userspace.
- Linux kernel.
- systemd.
- OpenSSH and SFTP.
- Static AF_VSOCK socket activation.
- Credential-importing `sshd -i` service.
- Serial recovery console.

The image contains no:

- Host private key.
- Owner private or public key.
- Password.
- Z binary or guest agent.
- Configured guest NIC.

Tests:

1. Build from an empty output directory.
2. Build twice from identical inputs.
3. Verify GPT partitions and filesystems.
4. Confirm the absence of credentials.
5. Boot unrestricted root.
6. Install a guest kernel update.
7. Reboot and prove that kernel ownership remains inside the disk.
8. Mount and inspect the raw disk offline.

Exit gate:

- One declarative build creates the complete raw image.
- Custom loop, GPT, EFI, and GRUB assembly scripts are unnecessary.
- All supply-chain inputs remain pinned and verified.

## Phase 3 — Produce the immutable runtime bundle

Bundle layout:

```text
runtime/<generation>/
  bin/z
  bin/cloud-hypervisor
  bin/ch-remote
  libexec/systemd-ssh-proxy
  firmware/CLOUDHV.fd
  manifest.json
  SHA256SUMS
  signature
current -> runtime/<generation>
```

Build Cloud Hypervisor with:

- Exact pinned source commit.
- KVM.
- `io_uring`.
- `fw_cfg`.
- Every enabled optional feature recorded in the manifest.

The manifest records:

- Z version and compatible machine-schema range.
- Cloud Hypervisor version, commit, build features, and digest.
- Firmware identity and digest.
- SSH proxy identity and digest.
- Minimum guest systemd and OpenSSH versions.
- Host architecture, kernel, and KVM requirements.
- Saved-state compatibility generation.
- Every included artifact digest.

Implement `z doctor` to verify:

- `/dev/kvm` access.
- CPU virtualization.
- Host systemd and cgroups.
- Required kernel features.
- Available capacity.
- Runtime helper integrity.
- Absence of conflicting sockets or units.

Exit gate:

- A clean bundle verifies offline.
- End users require no compiler or image-building environment.
- Switching `current` is atomic and reversible.

## Phase 4 — Prove the `fw_cfg` credential chain

Implement the complete `LoadCredential` to `fw_cfg` to `ImportCredential` path.

Tests:

1. Exact binary credential round trip.
2. Private key bytes absent from Cloud Hypervisor argv.
3. Credential bytes absent from unit metadata and logs.
4. Guest receives only its assigned credentials.
5. Missing credential prevents SSH startup.
6. Malformed host key fails closed.
7. Wrong owner key is refused.
8. Size limits are enforced.
9. Machine A cannot receive Machine B's identity.
10. Restart preserves the same host identity.

After this passes, delete the baseline SMBIOS credential serializer and private create-payload route.

Exit gate:

- No secret-bearing argv.
- No SMBIOS credential encoding.
- No reusable key in the guest image.

## Phase 5 — Build SSH identity and descriptor handoff

Implement the first minimal Rust commands:

```text
z doctor
z ssh install
z ssh remove
z proxy
```

Machine identity layout:

```text
machines/<uuid>/identity/host_key
machines/<uuid>/identity/host_key.pub
machines/<uuid>/ssh/known_hosts
ssh/config.d/<uuid>.conf
```

`z proxy` must:

1. Validate the requested alias.
2. Resolve it to an immutable UUID.
3. Acquire the machine lifecycle lock.
4. Start the machine if stopped.
5. Wait for a fresh vsock mux socket.
6. Tail-execute the bundled `systemd-ssh-proxy`.
7. Exit the byte path after descriptor handoff.

Retain a separate `z proxy --stdio` compatibility path.

Test:

- SSH.
- SCP.
- SFTP.
- rsync.
- PTY.
- Local, remote, and dynamic forwarding.
- libssh2.
- Concurrent connections.
- Stale socket replacement.
- Wrong host key.
- Unknown UUID.
- Alias rename.
- Simultaneous auto-start attempts.

Exit gate:

- Native OpenSSH uses descriptor handoff.
- Compatibility clients work through an explicit connection-scoped relay.
- No executable `KnownHostsCommand` remains.

## Phase 6 — Build the durable machine core

Recommended source layout:

```text
src/
  cli/
  machine/
    manifest.rs
    names.rs
    identity.rs
    storage.rs
    locking.rs
  lifecycle/
    create.rs
    start.rs
    status.rs
    stop.rs
    reboot.rs
    reset.rs
  ssh/
    config.rs
    proxy.rs
    compatibility.rs
  systemd/
    host.rs
    guest.rs
  execution/
  update/
  error.rs
```

Durable state:

```text
state/
  machines/<uuid>/
    machine.json
    root.raw
    identity/
    snapshots/
  names/<validated-name>
```

Do not use a database. Name records contain UUIDs and are updated atomically.

Core commands:

```text
z new NAME
z start NAME
z status NAME
z stop NAME
z stop NAME --force
z reboot NAME
z reset NAME --hard
z rename OLD NEW
z delete NAME
```

Implementation requirements:

- Safe path resolution using `openat2`, `O_NOFOLLOW`, or an equivalent.
- Machine-scoped locks.
- Temporary-file, `fsync`, atomic rename, and directory-`fsync` updates.
- No cached running-state authority.
- Reconciliation from systemd, cgroup, PID start time, and socket truth.
- Unknown outcome never becomes success.
- One winner for concurrent mutations.
- Exact UUID resolution before destructive operations.

Exit gate:

- Z can be killed at every mutation boundary and recover truthfully.
- Duplicate starts create one VMM.
- Stopped machines leave no Z-owned process, socket, mount, loop device, or TAP.

## Phase 7 — Implement exact execution

Commands:

```text
z run NAME -- PROGRAM ARG...
z run NAME --cwd PATH --env KEY=VALUE -- PROGRAM ARG...
z job status ID
z job attach ID
z job cancel ID
```

Execution path:

1. Generate an invocation UUID.
2. Stage finite binary stdin through SFTP.
3. Create a guest systemd transient service over authenticated SSH/D-Bus.
4. Supply exact `ExecStart argv[]`.
5. Use `Type=exec`.
6. Disable service-manager environment expansion.
7. Set cwd and environment as typed properties.
8. Direct stdout and stderr to separate guest files.
9. Observe the systemd service result.
10. Retrieve both streams through SFTP.
11. Verify byte lengths and hashes.
12. Return exact exit, signal, timeout, cancellation, or unknown status.
13. Clean temporary files only after preserving the outcome.

Interactive work remains native SSH. Do not claim exact-argv PTY execution.

Tests:

- Empty arguments.
- Spaces, quotes, dollar signs, and newlines.
- Unsupported non-UTF-8 argument handling.
- Binary NUL-containing stdin, stdout, and stderr.
- Separate output streams.
- Missing executable.
- Permission errors.
- Exit codes 0 through 255.
- Signals.
- Timeout.
- Guest reboot during execution.
- SSH loss before and after unit creation.
- Z process death.
- Output truncation.
- ENOSPC.
- Recovery and cancellation.

Exit gate:

- No owner argument is interpreted by a shell.
- Missing final evidence never produces success.

## Phase 8 — Complete ecosystem access and portals

Default remains `Network None`.

Provide native SSH portals for:

- Host-to-guest port forwarding.
- Guest-to-host reverse forwarding.
- SOCKS proxying.
- IDE and editor sessions.
- File transfer.
- Optional SSHFS only after certification.

Finite optional network profiles:

```text
z net NAME none
z net NAME user
z net NAME tap
```

Use `passt` for the user-network profile where appropriate. Never create a NIC implicitly.

Exit gate:

- `none` proves the complete absence of a guest virtual NIC.
- Enabling and disabling a profile leaves no stale host resource.
- SSH portals work without guest networking.

## Phase 9 — Implement cold snapshots, fork, export, and import

Commands:

```text
z snapshot NAME TAG
z restore NAME TAG
z fork SOURCE NEW
z export NAME
z import ARCHIVE
```

Cold snapshot procedure:

1. Cleanly stop the machine.
2. Synchronize the disk.
3. Use a reflink when supported.
4. Otherwise create a verified sparse copy.
5. Record exact manifest and disk hashes.
6. Atomically publish the snapshot.

Fork and import-as-new rotate:

- UUID.
- CID if persistent.
- SSH host key.
- SSH configuration.
- Guest machine ID when required.

Live saved-state portability is not a core promise.

Exit gate:

- Independent restore verification passes.
- Original and fork never share SSH identity.
- Interrupted publication cannot produce a valid-looking partial snapshot.

## Phase 10 — Implement atomic upgrades

Commands:

```text
z update plan
z update apply
z update rollback
z update status
```

Upgrade procedure:

1. Obtain the signed runtime bundle.
2. Verify its manifest, signature, and every digest.
3. Check machine-schema compatibility.
4. Require machines to stop unless a transition is explicitly certified live.
5. Run an offline boot and SSH preflight against a disposable disk copy.
6. Install the new bundle beside the current generation.
7. Atomically switch `current`.
8. Cold-start one canary machine.
9. Verify UUID, host key, SSH, and persistence.
10. Commit success or return to the previous bundle.

Guest upgrades remain normal package operations inside the machine. Existing disks are never silently rebased onto a new template.

Exit gate:

- Old machine disks boot under a compatible new runtime.
- Failed preflight leaves the current runtime untouched.
- Failed canary activation rolls back.
- Rollback restores the exact previous binary and firmware generation.

## Phase 11 — Evaluate Rust Hypervisor Firmware

This is an optimization campaign, not a blocker for the first core release.

Build and prove:

- Initial BLS boot.
- Kernel and initrd selection.
- Two successive Debian kernel upgrades.
- Fallback to the previous kernel.
- 100 guest-native reboots.
- Cold stop/start.
- Corrupt newest BLS entry behavior.
- Serial recovery.
- No writable NVRAM dependency.

If every gate passes, make Rust Hypervisor Firmware the only firmware in the next runtime generation. Otherwise retain EDK2 and mark RHF unavailable. Do not ship both as user-selectable baseline choices.

## Phase 12 — Expose full Cloud Hypervisor power

Finite advanced commands invoke `ch-remote`:

```text
z cpu resize
z memory resize
z disk attach
z disk detach
z device vfio attach
z device vfio detach
z snapshot live
z restore live
z migrate send
z migrate receive
```

Implementation order:

1. CPU resize.
2. Memory resize.
3. Disk hotplug.
4. User and TAP networking.
5. VFIO.
6. Same-version snapshot and restore.
7. Same-version live migration.
8. SEV-SNP or TDX only on certified hardware.

Every feature requires:

- Exact Cloud Hypervisor build support.
- Host capability probing.
- Explicit machine capability declaration.
- Version compatibility.
- Dedicated lifecycle and failure certification.
- Truthful unavailable results.

Do not introduce a generic provider framework.

## Phase 13 — Final certification and release

Run the inherited suite plus the new architecture campaigns:

- 100 persistent same-machine guest reboots.
- Reboot during SSH, SFTP, forwarding, and execution.
- VMM abrupt death.
- Z process death at every transaction point.
- Stale and reused PIDs.
- Stale vsock and serial sockets.
- Host systemd restart.
- Concurrent create, start, stop, reboot, rename, and snapshot.
- Disk full and inode exhaustion.
- Partial copies and failed synchronization.
- Wrong, missing, and changed SSH keys.
- Credential cross-binding attempts.
- Exact binary execution and connection loss.
- Runtime update failure and rollback.
- Fork and import identity freshness.
- No-NIC proof.
- Complete cleanup and zero residue.
- Two independent clean builds.
- Exact commit, tree, artifact, and dependency identities.

Release sequence:

1. Preserve the predecessor Phase 0B checkpoint as imported blocked evidence; never relabel it as a `.z` pass.
2. Create a new `.z` reboot-repair checkpoint only after the same-machine reboot gate passes on the exact `.z` implementation tuple.
3. Complete the minimal product implementation.
4. Produce the immutable runtime bundle.
5. Publish a release candidate.
6. Perform an independent installation and recovery verification.
7. Record exact `.z` commit, tree, bundle, image, firmware, and dependency digests.
8. Mark the release certified only after every required gate passes.

## 5. Delivery bands

Assuming aggressive agent assistance and reuse of the existing proof work:

| Delivery | Estimated focused effort |
| --- | ---: |
| Simplified boot and SSH proof | 2–5 days |
| Usable core CLI | 1–2 weeks |
| Fully certified minimal core | 3–6 weeks |
| Advanced hotplug, VFIO, snapshots, and migration | Additional 2–5 weeks |

The reboot defect is the largest uncertainty. If guest-native reboot passes and the defect is isolated to the hard-reset path, the critical path shortens substantially.

## 6. Definition of done

The minimal release is complete only when an owner can:

```console
z new work
ssh z-work
scp project.tar z-work:/root/
z run work -- /usr/bin/program 'literal $HOME' 'argument with spaces'
z reboot work
z snapshot work clean
z stop work
z update plan
z update apply
```

And the system proves:

- Real KVM and unrestricted guest root.
- Persistent ordinary guest filesystem.
- Same-machine reboot and authenticated reconnect.
- Exact stable UUID and SSH host-key identity.
- No TOFU.
- Native OpenSSH descriptor handoff.
- Explicit stdio compatibility mode.
- No guest NIC by default.
- Exact non-shell execution.
- Truthful recovery after interruption.
- Raw inspectable disks.
- Atomic runtime rollback.
- No guest agent, custom guest protocol, product database, permanent controller, or hidden scheduler.
- Zero Z-owned processes when stopped.

## 7. Source references

- Target repository: <https://github.com/StealthEyeLLC/.z>
- Predecessor status evidence: <https://github.com/StealthEyeLLC/-z-/blob/build/z-v1-cleanroom/docs/STATUS.md>
- Predecessor invariants: <https://github.com/StealthEyeLLC/-z-/blob/build/z-v1-cleanroom/docs/INVARIANTS.md>
- Predecessor Phase 0B blocker: <https://github.com/StealthEyeLLC/-z-/blob/build/z-v1-cleanroom/evidence/checkpoints/phase-0b-semantic-blocker-20260801/RESULT.md>
- Predecessor Phase 0B reboot repair: <https://github.com/StealthEyeLLC/-z-/blob/build/z-v1-cleanroom/evidence/checkpoints/phase-0b-reboot-repair-20260802/RESULT.md>
- Cloud Hypervisor: <https://github.com/cloud-hypervisor/cloud-hypervisor>
- Cloud Hypervisor `fw_cfg`: <https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/fw_cfg.md>
- systemd credentials: <https://github.com/systemd/systemd/blob/main/man/systemd.exec.xml>
- systemd SSH proxy: <https://github.com/systemd/systemd/blob/main/man/systemd-ssh-proxy.xml>
- mkosi: <https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md>
- Rust Hypervisor Firmware: <https://github.com/cloud-hypervisor/rust-hypervisor-firmware>
- Boot Loader Specification: <https://uapi-group.org/specifications/specs/boot_loader_specification/>
- OpenSSH client configuration: <https://man.openbsd.org/ssh_config>


## 8. Initialization record

This build plan was adopted into native `.z` documentation on 2026-08-02. It is derived from the user-supplied minimal-power plan and updated only to reflect:

- native `.z` seed `65c9b729d2de06ef49ba980ff89116f8afb3d9c0`, tree `cb53ea296bbd349b4f19797a3f4ea7abbbbb1df3`;
- latest predecessor certified checkpoint `86c7623277be8734b89dc5bdf874620e33744a26` / `c479417e841667dc981dfc7eff7b5c42212f3284`;
- the distinction between predecessor reboot proof and required `.z` recertification;
- verified implementation-host candidate `z-impl-ovh-noble-amd64-k6.8.0-9001-januscape-v1`;
- the rule that no imported evidence transfers certification.

The plan remains a plan. No product phase is complete by virtue of this document.
