# `.z` Recovery Model

Status: **Normative target behavior**

## Host recovery

A host change must preserve an independently tested boot rollback, access path, package state, runtime generations, machine disks, manifests, and owner keys. Provider rescue/console procedures remain infrastructure-specific and outside product runtime.

## Runtime recovery

Runtime updates install beside the current generation. Recovery changes only the atomic `current` pointer after verifying the previous bundle. Never reconstruct a prior generation from memory or a floating package source.

## Machine recovery

- Reconcile live state from systemd, cgroup, PID start time, sockets, and disk.
- Reject stale or ambiguous runtime artifacts.
- Preserve the raw disk before invasive repair.
- Do not rotate UUID or host key during same-machine recovery.
- Restore from an independently verified cold snapshot when required.
- Import-as-new or fork always rotates identity.

## Mutation interruption

Every mutation is restart-safe. A partial temporary object is not a valid machine, snapshot, name record, or bundle. Recovery either completes the exact transaction from durable evidence or removes only the exact owned partial object.

## Evidence recovery

Evidence is append-only and digest-addressed. Missing evidence is not recreated from narrative. A replacement checkpoint records what was independently re-observed and what remains unknown.

## Destructive recovery

Force stop, hard reset, manifest repair, and disk repair are explicit operations with separate evidence and warnings. They are never silently chosen because the clean path is inconvenient.
