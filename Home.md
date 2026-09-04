# Simurgh-OS Wiki

🌐 **English** · [فارسی](Home-fa) · [Français](Home-fr) · [العربية](Home-ar)

Simurgh-OS is a capability-based operating system built from the bottom up
for **x86_64**, **ARM64/AArch64**, and **RISC-V (RV64GC)**, written in Rust
(`no_std`), with minimal architecture-specific assembly confined to the
earliest bootstrap.

This repository holds **layers 1–3** of the system: the Hardware Abstraction
Layer, the microkernel, and the kernel subsystems that run as isolated
user-space processes on top of it. Layers 4–5 (system services, POSIX/Linux
compatibility, applications) live in separate repositories — see
[Repository Scope](#repository-scope) below.

## Start here

| Page | What's on it |
|---|---|
| [[Architecture]] | The three layers, crate dependency direction, boot/handoff flow |
| [[Crate-Reference]] | One-line purpose + status for every crate in the workspace |
| [[Building-and-Testing]] | Toolchain setup, every `cargo x*` alias, QEMU smoke/fault-isolation tests |
| [[Contributing-and-CI]] | Issue → branch → PR → CI → release flow, what each GitHub Actions workflow does |
| [[Known-Issues]] | Open bugs and their current investigation state |

## Current status

The layer-2 MVP (all six acceptance criteria: memory mechanism, IPC,
capability derivation + cross-space revocation, a hardware-backed `Map`
syscall, U-mode/Ring-3/EL0 isolation, a preemptive scheduler) and the
layer-3 fault-isolation criterion are both met on all three architectures.
CI builds and boot-tests all three on every push — see the badge on the
repository's main page.

Seven real subsystem processes run as separately-built ELF images, spawned
by the kernel and exercised end to end on real QEMU boots:
`device-manager`, `fs-native`, `driver-virtio-blk`, `driver-virtio-net`,
`netstack`, `compositor`, and `mm-service`.

One issue remains open — see [[Known-Issues]] for detail.

## Repository scope

**In scope here:** `hal/`, `kernel/`, `ipc-protocol/`, `subsystems/`,
`uefi-bootloader/`. Every crate in this repository depends only on other
crates in this repository — dependencies flow strictly bottom-up (HAL →
microkernel → subsystems), never the reverse.

**Out of scope (separate repositories):** system services, POSIX
compatibility, the package manager, the security broker, profile policy,
the native SDK, the Linux compatibility runtime, and applications. If
you're looking for one of those, this isn't the repository.

## License

MPL-2.0 — see [`LICENSE`](https://github.com/omjavaheri/Simurgh-OS/blob/main/LICENSE)
in the main repository.
