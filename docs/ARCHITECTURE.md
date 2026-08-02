# `.z` Architecture

Status: **Normative target architecture; not implementation evidence**

## 1. Design rule

Deliver the computer directly. Own only the integration needed to construct, identify, launch, reach, operate, stop, preserve, and update that computer truthfully.

## 2. Runtime shape

When stopped, `.z` owns no running process. When running, each machine has one Cloud Hypervisor process managed by a host systemd transient unit. SSH server processes exist only for guest connections. A descriptor-handoff proxy exits after passing the connected descriptor.

## 3. Sole authorities

| Concern | Authority |
|---|---|
| Durable machine data | Raw disk plus one machine manifest |
| Name resolution | Atomic name-to-UUID record |
| Host lifecycle | Host systemd transient unit |
| Guest readiness | Strict authenticated SSH |
| Guest command lifecycle | Guest systemd transient unit |
| Machine identity | Immutable UUID plus exact SSH host-key pin |
| Data transport | OpenSSH/SFTP over AF_VSOCK |
| Advanced VMM action | Pinned `ch-remote`, invoked on demand |
| Runtime truth | Live systemd, cgroup, PID start time, process, socket, and disk evidence |

## 4. Durable layout

```text
state/
  machines/<uuid>/
    machine.json
    root.raw
    identity/
      host_key
      host_key.pub
    ssh/
      known_hosts
    snapshots/
  names/<validated-name>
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

Private owner identity is installation-scoped and stored outside reusable images and public state.

## 5. Credential chain

```text
host machine identity
  -> host systemd LoadCredential
  -> Cloud Hypervisor fw_cfg file entries
  -> guest systemd system credentials
  -> ImportCredential
  -> stock sshd -i
```

Standard credential names:

```text
z.ssh.host_key
z.ssh.host_key.pub
z.ssh.authorized_keys.root
```

Missing or malformed credentials prevent SSH readiness.

## 6. SSH path

Generated SSH configuration binds an alias to an immutable UUID, exact host-key file, owner key, and `ProxyUseFdpass=yes`. `z proxy` validates the alias, resolves UUID, acquires the lifecycle lock, starts the machine if needed, proves a fresh mux socket, and tail-executes the pinned proxy. It does not remain in the byte path after descriptor handoff.

## 7. Machine lifecycle

- `z new`: allocate identity and disk, publish only after full verification.
- `z start`: lock, reconcile live truth, start one transient VMM unit, verify fresh sockets and SSH identity.
- `z status`: derive state from live evidence; do not trust cached desired state.
- `z stop`: request authenticated clean guest shutdown, observe terminal host state, clean exact owned residue.
- `z stop --force`: explicitly terminate the VMM and report the forced path.
- `z reboot`: authenticated guest `systemctl reboot --no-block`; prove boot-ID change and identity continuity.
- `z reset --hard`: explicit VMM reset only after separate certification.
- `z delete`: exact UUID resolution, stopped-state proof, snapshot/backup policy check, atomic retirement.

## 8. Exact execution

`z run NAME -- PROGRAM ARG...` stages finite binary stdin through SFTP, creates a guest systemd transient service with exact `ExecStart argv[]`, uses `Type=exec`, disables manager environment expansion, separates stdout and stderr into guest files, observes service result, retrieves and hashes both streams, and reports exact exit, signal, timeout, cancellation, or unknown. Owner arguments are never interpreted by a shell.

Interactive work remains native SSH and does not claim exact-argv PTY semantics.

## 9. Storage and snapshots

Cold snapshot is the baseline. The machine is cleanly stopped, disk state synchronized, copied by reflink when available or verified sparse-copy fallback, hashed with its manifest, and atomically published. Fork and import-as-new rotate UUID, host key, CID where persistent, SSH configuration, and guest machine ID when required.

## 10. Updates

Runtime bundles install beside the current generation, verify signatures and digests, preflight against a disposable disk copy, atomically switch `current`, cold-start one canary, and roll back on failure. Guest package updates occur normally inside the persistent machine. Existing disks are not rebased.

## 11. Failure model

Every mutation has preconditions, one machine lock, a temporary object, durable synchronization, atomic publication, and readback. Client loss, process death, host restart, stale PID/socket, disk full, and partial copy are first-class test cases. Missing final evidence yields UNKNOWN or failure, never success.
