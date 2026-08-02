# `.z` Deliberate Sacrifices

Status: **Normative product-boundary record**

Minimal power comes from refusing abstractions, not weakening the computer.

The first core release deliberately sacrifices:

- Always-on remote API convenience.
- Fleet orchestration and multi-host scheduling.
- A product-owned job database and durable per-operation records.
- A custom guest protocol and agent.
- Default internet connectivity.
- User-selectable hypervisors and firmware backends.
- Live migration and broad live saved-state promises.
- Immediate VFIO, confidential-computing, and every hotplug feature.
- Exact-argv interactive PTY claims.
- Automatic template rebasing of existing machines.
- Hidden recovery that guesses success.

It does not sacrifice:

- Real KVM isolation.
- Unrestricted guest root.
- Persistent ordinary Linux semantics.
- Native SSH ecosystem compatibility.
- Stable fail-closed identity.
- Exact non-shell execution.
- Truthful failure and interruption recovery.
- Inspectable storage.
- Atomic runtime rollback.
- Zero product processes when stopped.
