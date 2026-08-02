# `.z` Scope

Status: **Normative**

## 1. Product

`.z` delivers a persistent Linux computer as a real KVM virtual machine. The owner receives unrestricted root inside an ordinary Linux installation and reaches it primarily through native OpenSSH over AF_VSOCK.

## 2. Minimal core release

The first core release includes:

- One host architecture: x86-64 Linux with KVM.
- One VMM: Cloud Hypervisor.
- One baseline firmware generation: EDK2/CLOUDHV.fd until an alternative is independently certified.
- One durable disk model: raw persistent disk.
- One default network state: no guest NIC.
- One baseline identity model: immutable UUID plus exact persistent Ed25519 SSH host-key pin.
- One host lifecycle authority: host systemd transient unit.
- One guest readiness authority: strict authenticated SSH.
- One exact execution authority: guest systemd transient units created through authenticated SSH.
- Native SSH, SCP, SFTP, rsync, PTY, forwarding, and IDE compatibility.
- Cold snapshot, restore, fork, export, import, and atomic runtime updates after their gates pass.

## 3. Explicitly outside the first core release

- A permanent Z daemon or service.
- Product database, scheduler, work queue, event bus, or controller.
- Guest agent, metadata daemon, or custom guest protocol.
- Default or implicit guest networking.
- Multi-hypervisor or generic provider frameworks.
- QEMU as a production engine.
- Live migration, live saved-state portability, VFIO, confidential computing, and broad hotplug support.
- Cluster orchestration, fleet management, multi-host scheduling, billing, tenancy, or cloud control-plane behavior.
- Desktop GUI, web console, or hosted account system.
- Exact-argv PTY claims.

## 4. Infrastructure boundary

Baby, GitHub, the implementation VPS, build caches, compilers, package mirrors, and evidence tooling are implementation infrastructure. They are not runtime components or product dependencies.

## 5. Claim boundary

The intended scope does not establish implementation. Every capability remains unavailable until exact `.z` evidence proves it.
