# `.z` Certification

Status: **Normative certification contract; no `.z` certification exists**

## 1. Certification object

Certification binds one exact tuple:

- `.z` commit and tree.
- Runtime bundle manifest and every artifact digest.
- Guest image digest and declarative build inputs.
- Firmware generation.
- Cloud Hypervisor commit, features, and digest.
- Host requirements and tested implementation-host tuple.
- Machine schema.
- Named variants.
- Complete evidence manifest.

Certification never transfers to another repository, commit, tree, host tuple, runtime generation, firmware, image, or variant by similarity.

## 2. Required campaigns

### Provenance and clean build

- Exact native ancestry.
- Complete predecessor provenance.
- Two independent clean builds.
- Pinned and verified dependency closure.
- Secret and private-data absence.

### Host and runtime

- KVM API and VM/vCPU creation.
- AF_VSOCK, TUN/TAP where selected, SCM_RIGHTS, descriptor handoff, transient systemd, loop, namespaces, seccomp, and Landlock.
- Runtime bundle integrity and atomic rollback.
- Host drift detection.

### Image and identity

- Declarative image build from empty output.
- Offline raw-disk inspection.
- No embedded owner or host credentials.
- Exact UUID and SSH host-key prebinding.
- Cross-binding, wrong-key, missing-key, and changed-key failures.

### Lifecycle

- Concurrent create/start/stop/reboot/rename/delete with one winner.
- Host process death and `z` process death at every mutation boundary.
- Stale PID and socket rejection.
- Host systemd restart.
- Exact cleanup and zero residue.

### Reboot and persistence

Development threshold: 20 consecutive orderly same-machine reboots.

Release threshold: 100 consecutive orderly same-machine reboots with injected client disconnects and repeated SSH, SFTP, forwarding, execution, serial, and vsock reconnection.

Every successful iteration proves changed guest boot ID, unchanged UUID, exact host key, owner authorization, disk sentinel, VMM identity expectations, and fresh runtime sockets.

### Exact execution

- Empty and adversarial arguments.
- Binary stdin/stdout/stderr including NUL bytes.
- Separate streams and verified lengths/hashes.
- Exit codes, signals, timeout, cancellation, missing executable, permission failure, ENOSPC, guest reboot, SSH loss, and orchestrator death.
- No shell interpretation.
- UNKNOWN for missing terminal evidence.

### Storage and updates

- Reflink and verified sparse fallback where applicable.
- Interrupted snapshot publication.
- Restore verification.
- Fork/import identity freshness.
- Runtime preflight, canary, failure, and rollback.
- Previous generation remains recoverable.

### Network and portals

- Positive proof of no NIC in the baseline.
- Explicit network enable/disable with exact cleanup.
- SSH, SCP, SFTP, rsync, PTY, local/remote/dynamic forwarding, IDE, and supported library interoperability.

## 3. Negative gates

Any invariant violation, residue, secret exposure, unexplained nondeterminism, ambiguous identity, cached-state success, unbounded variant, missing rollback, or failed cleanup blocks certification.

## 4. Release language

Only a complete passing evidence checkpoint may use “certified.” A release candidate is not a release. A predecessor pass is not a `.z` pass.
