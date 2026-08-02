# `.z` Anti-Invariants

Status: **Normative prohibitions**

The following structures are not implementation details; they are architectural failures unless this document is intentionally changed through full change control.

## Permanent control plane

`.z` must not acquire a permanent controller daemon, product service manager, API server, database, scheduler, queue, reconciliation loop, metadata service, broker, fleet manager, or hidden background worker.

## Guest integration stack

`.z` must not require a guest agent, custom RPC protocol, custom framing, operation registry, replay queue, stream catalog, file-transfer protocol, command shell protocol, custom PTY protocol, or product package inside the guest.

## False computer semantics

`.z` must not represent a container, namespace, chroot, userspace emulator, remote shell, or transient root filesystem as the baseline persistent KVM computer.

## Weak identity

`.z` must not use TOFU, wildcard acceptance, executable host-key lookup as the baseline, shared host keys, shared machine UUIDs, alias-bound identity, silent key replacement, or a CA policy that permits a different key for the same exact machine identity without explicit rotation.

## Secret leakage

`.z` must not place private keys or owner authorization in VMM argv, environment, logs, repository files, reusable guest images, shared metadata, process titles, or world-readable state.

## Lifecycle ambiguity

`.z` must not call VMM reset an orderly reboot, call SIGKILL a clean stop, infer success from client disconnect, use PID existence without start-time binding, trust stale sockets, or report cached desired state as runtime truth.

## Accidental networking

`.z` must not create a guest NIC, TAP, bridge, forwarding rule, DHCP service, DNS proxy, or host route unless the selected finite network profile explicitly requires it.

## Framework bloat

`.z` must not ship multiple baseline VMMs, multiple baseline firmware choices, a generic provider interface, a generic guest protocol, a generic plugin system, or every Cloud Hypervisor feature in the core release.

## Certification laundering

`.z` must not copy predecessor evidence into native paths and call it a pass, rewrite historical evidence for branding, cite version strings as proof, certify untested variants by similarity, or claim release from documentation alone.

## Irreversible updates

`.z` must not update runtime assets in place, silently migrate disk formats, silently rebase guests, delete the last known-good bundle, or remove a rollback kernel/runtime before independent replacement proof.
