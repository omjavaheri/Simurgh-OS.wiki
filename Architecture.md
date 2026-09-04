# Architecture

🌐 **English** · [فارسی](Architecture-fa) · [Français](Architecture-fr) · [العربية](Architecture-ar)

Simurgh-OS is organized into three layers, each with a strict, one-way
dependency on the layer(s) below it. A crate in a lower layer never depends
on a crate type from a higher layer — where a higher-layer *concept* is
unavoidable (capability tokens, for instance), the type is made a generic
parameter instead of a hard dependency.

```mermaid
graph TD
    subgraph "Layer 3 — Kernel Subsystems (subsystems/, ipc-protocol/)"
        DM[device-manager]
        FS[fs-native]
        DRV[driver-virtio-blk / driver-virtio-net]
        NET[netstack]
        COMP[compositor]
        MM[mm-service]
        RT[root-task]
    end
    subgraph "Layer 2 — Microkernel (kernel/)"
        CAP[kernel-cap]
        MEM[kernel-mm]
        IPC[kernel-ipc]
        SCHED[kernel-sched]
        CORE[kernel-core]
        GLUE[kernel-arch-glue]
    end
    subgraph "Layer 1 — HAL (hal/)"
        HCORE[hal-core]
        HMANIFEST[hal-manifest]
        HDIRECT[hal-direct]
        HX86[hal-x86_64]
        HARM[hal-arm64]
        HRISCV[hal-riscv64]
    end

    RT -.IPC/syscall.-> CORE
    DM -.IPC/syscall.-> CORE
    FS -.IPC/syscall.-> CORE
    NET -.IPC/syscall.-> CORE
    COMP -.IPC/syscall.-> CORE
    MM -.IPC/syscall.-> CORE
    CORE --> CAP
    CORE --> MEM
    CORE --> IPC
    CORE --> SCHED
    GLUE --> CORE
    GLUE --> HCORE
    HX86 --> HCORE
    HARM --> HCORE
    HRISCV --> HCORE
    HCORE --> HMANIFEST
```

## Layer 1 — Hardware Abstraction Layer (`hal/`)

The only code in the whole system that touches hardware registers, MMIO, or
privileged CPU instructions. It discovers CPU, memory, interrupts, timers,
heterogeneous compute (GPU/NPU/TPU/FPGA), and power/thermal info, produces a
fixed-size `HardwareManifestRaw`, and hands off to the microkernel via a
direct Rust function call — no syscall, no IPC, because the microkernel
doesn't exist as a separate address space yet at this point.

Discovery is always **complete**, regardless of install profile — deciding
*what to do* with a discovered device is a layer-4 policy concern, not
something the HAL ever gates.

Each architecture (`hal-x86_64`, `hal-arm64`, `hal-riscv64`) implements the
same set of architecture-independent trait contracts defined in `hal-core`
(one module per responsibility: cpu, memory, timer, interrupt, compute,
power, boot, error), plus embeds its own boot assembly
(`core::arch::global_asm!`) and linker script. `hal-direct` is a separate,
capability-gated crate for advanced access (MMIO mapping, perf counters,
CPU pinning) that must stay unlinkable from a locked-down build.

## Layer 2 — Microkernel (`kernel/`)

One privileged binary, deliberately narrow in scope: memory *mechanism*
(`UntypedMemory`/retype, not policy), a capability model with a Capability
Derivation Tree and cross-space revocation, synchronous IPC (Endpoint /
Notification / SharedRegion with a fast-path predicate), and a dual-mode
scheduler. Everything else — drivers, filesystems, networking, "processes"
in the traditional sense — is explicitly layer 3, not layer 2.

`kernel-arch-glue` is the architecture-erased bridge: it consumes a
hand-rolled `#[repr(C)]` vtable (`hal_core::HalInterface`) built once,
generically, inside each `hal-<arch>` crate, so no `#[cfg(target_arch)]` or
arch-specific type name ever needs to appear above the HAL.

## Layer 3 — Kernel Subsystems (`subsystems/`, `ipc-protocol/`)

Every subsystem — `device-manager`, `fs-native`, `driver-virtio-blk`,
`driver-virtio-net`, `netstack`, `compositor`, `mm-service`, `root-task` —
is a real, separately-built ELF binary, spawned by the kernel as an
isolated user-space process and talking to it only through the
syscall/IPC boundary defined in `ipc-protocol`. None of them link against
`kernel-core`/`kernel-mm` directly.

`device-manager` supervises driver processes specifically: each driver runs
in its own process with a capability set scoped to exactly one device (its
MMIO region + its IRQ line). When a driver crashes, Device Manager restarts
it in a *new* process without disturbing the rest of the system — the
project's own fault-isolation acceptance test exercises this crash →
detect → restart cycle end to end on real QEMU boots.

## Boot / handoff flow

1. Firmware → `uefi-bootloader` (x86_64/aarch64) **or** SBI + Device Tree
   directly (riscv64).
2. `_start` (in each `hal-<arch>` crate's boot assembly): set up the stack,
   zero `.bss`, call into that architecture's Rust entry point.
3. The arch entry point brings up the CPU, parses the firmware memory map,
   brings up the timer and interrupt controller, runs compute/power
   discovery, assembles the top-level HAL struct, and builds a
   magic-checked `BootInfo`.
4. It builds the architecture-erased `HalInterface` and calls the
   microkernel's entry point with `(HalInterface, BootInfo)`.

## Manifest: raw vs. dynamic

`HardwareManifestRaw` (`#[repr(C)]`, fixed-size arrays, no heap) is the only
form of the hardware manifest that exists during early boot, before any
heap is available. Once the Root Task has a heap, it converts once into a
dynamic, `Vec`-based `HardwareManifest`; upper layers never touch the raw
form again. The fixed-size constraint applies only at the lowest point of
the system, not throughout.

See [[Crate-Reference]] for what each individual crate does, and
[[Building-and-Testing]] for how to actually build and boot any of this.
