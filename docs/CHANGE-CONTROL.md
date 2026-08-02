# `.z` Change Control

Status: **Normative**

## 1. Change classes

- **Class A — editorial:** no semantic, authority, schema, security, lifecycle, or claim change.
- **Class B — implementation:** preserves all normative architecture and variants.
- **Class C — compatibility:** changes a dependency, host requirement, schema, bundle generation, or supported variant.
- **Class D — architectural:** changes an invariant, anti-invariant, authority, trust model, durable format, lifecycle semantic, or core boundary.

## 2. Required treatment

Class C requires compatibility analysis, migration/rollback design, and targeted recertification. Class D requires an explicit decision record, alternatives, sacrifices, threat analysis, full affected-document update, and fresh certification. No implementation commit may silently make a Class D change.

## 3. Protected facts

The following require Class D treatment:

- Real KVM baseline.
- Unrestricted guest root.
- Persistent inspectable raw disk.
- No permanent controller/database/guest agent/custom protocol.
- No NIC by default.
- Exact prebound host key and no TOFU.
- Guest-native reboot distinct from hard reset.
- Host and guest systemd authority.
- Zero Z-owned processes when stopped.
- Fail-closed unknown outcomes.

## 4. Evidence immutability

Published evidence is append-only. Corrections create a new checkpoint that cites and supersedes the old one; they do not rewrite old results. Branch publication must be fast-forward unless a separately documented repository recovery is authorized.

## 5. Dependency changes

A dependency update requires exact old/new identities, reason, feature/config delta, compatibility impact, supply-chain proof, test delta, rollback, and a new bundle generation. “Latest” is never an acceptable lock.
