# Changes from the Predecessor

Status: **Research summary adopted by the native architecture documents**

The predecessor demonstrated real KVM, persistent disks, unrestricted root, AF_VSOCK OpenSSH, exact execution, strict identity, reboot repair, negative testing, and cleanup. Its final certified Phase 0B checkpoint is `86c7623277be8734b89dc5bdf874620e33744a26`.

`.z` retains those computer and security goals but removes product-owned glue:

- Declarative image construction replaces custom GPT/loop/EFI/GRUB assembly.
- Direct Cloud Hypervisor CLI launch replaces a private create/boot API path for baseline lifecycle.
- systemd credentials plus `fw_cfg` replace custom SMBIOS credential serialization.
- Bundled upstream descriptor handoff replaces a permanent custom native connector where possible.
- Static UUID-bound known-hosts files replace executable baseline host-key lookup.
- Guest-native systemd reboot is the ordinary reboot contract; VMM reset is separate.
- Immutable runtime generations decouple host runtime upgrades from guest disk upgrades.

The result aims to reduce custom integration code and operational state without reducing the capability of the delivered Linux computer.

The predecessor's repaired reboot root cause was disposable guest fixture shutdown semantics, not proof that all future `.z` compositions reboot correctly. `.z` must certify its own image, firmware, credential path, proxy, launcher, and lifecycle code.
