# Crate Reference

🌐 **English** · [فارسی](Crate-Reference-fa) · [Français](Crate-Reference-fr) · [العربية](Crate-Reference-ar)

One-line purpose for every crate in the workspace, grouped by layer. See
[[Architecture]] for how they fit together, and each crate's own
`src/lib.rs` doc comment for the authoritative, up-to-date detail — this
page is a map, not a replacement for reading the code.

## Layer 1 — HAL (`hal/`)

| Crate | Purpose |
|---|---|
| `hal-core` | Architecture-independent trait contracts only (cpu, memory, timer, interrupt, compute, power, boot, error) — no arch code. `PlatformHal<N>` aggregates all six capability traits. |
| `hal-manifest` | The single authoritative definition of memory-region / compute-device / power-domain shapes: a fixed-size, `#[repr(C)]`, no-heap `HardwareManifestRaw` for early boot, plus an optional `alloc`-gated dynamic `HardwareManifest<Cap>` for after the heap exists. |
| `hal-direct` | Capability-gated advanced access (MMIO map, perf counters, CPU pinning, NUMA policy). Optional — must stay unlinkable from a locked-down build. HAL only *verifies* capability tokens here, never issues them. |
| `hal-x86_64` | x86_64 trait implementations + embedded boot assembly, `linker.ld`, and the first Rust entry point after `_start`. |
| `hal-arm64` | The same, for ARM64/AArch64. |
| `hal-riscv64` | The same, for RISC-V (RV64GC), booting off SBI + Device Tree instead of UEFI. |
| `uefi-bootloader` | UEFI application (x86_64/aarch64): loads the kernel image, gets the firmware memory map + ACPI RSDP, calls `ExitBootServices`, jumps to `_start` with the handoff block. |
| `elf-loader` | A narrow, purpose-built parser for exactly the ELF shape this workspace ever produces (64-bit, static, `ET_EXEC`) — used by both `uefi-bootloader` (loading the kernel image) and `kernel-arch-glue` (loading subsystem process images). Not a general-purpose ELF library by design. |

## Layer 2 — Microkernel (`kernel/`)

| Crate | Purpose |
|---|---|
| `kernel-cap` | The Capability model: `CapTable`, the Capability Derivation Tree, and `revoke_cross_space` — invalidating a capability and every capability derived from it, including ones granted into a different capability space. |
| `kernel-mm` | `UntypedMemory` / `retype`, and address-space mapping (W^X enforcement). Memory *mechanism* only — no policy. |
| `kernel-ipc` | Endpoint rendezvous, Notification, `SmallMessage`, `SharedRegion`, and the fast-path predicate that decides when a message can skip the general dispatch path. |
| `kernel-sched` | The dual-mode (Interactive/Throughput) scheduler: fixed-point weight formula, `ChainGroup` accounting, and the core pick/dispatch loop. |
| `kernel-core` | `KernelState`, built from `BootInfo`; the `SyscallOp` dispatch state machine every syscall goes through. |
| `kernel-arch-glue` | The architecture-erased bridge between `hal-core`'s `HalInterface` and `kernel-core`. Builds the boot-time `KernelState`, drives the scheduling loop, and provides the generic `spawn_process`/`spawn_process_from_elf` subsystem-launch path. |
| `kernel` | The `[[bin]]` — the real, bootable Phase-2/3 microkernel image. Links exactly one `hal-<arch>` crate, selected automatically via `target_arch`-keyed `Cargo.toml` dependencies. |

## Layer 2↔3 contract

| Crate | Purpose |
|---|---|
| `ipc-protocol` | The message set every layer-3 subsystem speaks: `fs`, `driver`, `display`, `net`, and `mm` request/response types, plus the hand-written `codec` that encodes/decodes them into `kernel_ipc::SmallMessage`s. `no_std`, versioned via a shared `PROTOCOL_VERSION` constant. |

## Layer 3 — Kernel Subsystems (`subsystems/`)

| Crate | Purpose |
|---|---|
| `root-task` | The first process the kernel starts. Decides the boot plan (which services start, in what order, with which initial capability grants) — policy, not mechanism. |
| `device-manager` | Supervises driver processes: starts them, detects crashes via IPC, and restarts them under a bounded retry-budget/back-off policy, without disturbing the rest of the system. |
| `driver-framework` | The `DeviceDriver` trait every concrete driver implements, plus the `serve` loop that decodes `ipc-protocol` messages into trait calls. Linked into each concrete driver crate, not run on its own. |
| `driver-virtio-blk` | A virtio block-device driver — the MVP driver process, isolated with a capability scoped to exactly one device's MMIO region and IRQ line. |
| `driver-virtio-net` | A virtio network-device driver, over virtio-pci "modern" (x86_64/aarch64) or virtio-mmio (riscv64). |
| `vfs-router` | The VFS front door: resolves a client's `FsRequest` path against a mount table via longest-prefix matching and forwards it to the filesystem service that owns that mount. |
| `fs-native` | A filesystem service backend (in-memory `MemFs` for the MVP) — one of potentially several services a `vfs-router` can route to. |
| `netstack` | The network stack process — an IPC *client* of `driver-virtio-net` rather than a server, the first subsystem with that shape. |
| `compositor` | The display/compositing service — an IPC *server*, like `fs-native`. |
| `mm-service` | Memory-policy decisions layer 3 is allowed to make: OOM victim selection, swap-region eviction candidates (LRU-based), and heterogeneous-compute pool load-balancing. It never performs I/O itself — it asks the kernel, through a process holding the relevant capabilities, to act. |

## Boot stand-in

| Crate | Purpose |
|---|---|
| `kernel-stub` | A minimal microkernel stand-in used only to smoke-test the pure HAL handoff (prints a banner, validates `BootInfo`, halts). Stands in for the real `kernel` binary in `scripts/qemu-smoke.sh` — see [[Building-and-Testing]]. |
