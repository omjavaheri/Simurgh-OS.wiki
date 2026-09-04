# Building and Testing

🌐 **English** · [فارسی](Building-and-Testing-fa) · [Français](Building-and-Testing-fr) · [العربية](Building-and-Testing-ar)

## Prerequisites

- **Pinned nightly Rust**: `nightly-2025-01-15` (`rust-toolchain.toml`
  selects it automatically via rustup). Nightly is mandatory for
  `-Z build-std`.
- Components: `rust-src`, `llvm-tools-preview`, `rustfmt`, `clippy`.
- QEMU (`qemu-system-{x86_64,aarch64,riscv64}`) to run any image.
- OVMF / AAVMF firmware for the x86_64/aarch64 UEFI boot path (package
  names and file layout vary by distro — see the QEMU smoke test section
  below).

## Host builds (architecture-independent crates only)

The workspace's `default-members` is deliberately just the
architecture-independent crates (`hal-manifest`, `hal-core`, `hal-direct`,
plus the layer-2 crates with host-testable pure logic and `ipc-protocol`),
so a plain command at the workspace root does **not** try to cross-compile
and does **not** need `--target`:

```bash
cargo build            # builds the default-members set for the host
cargo test              # runs their unit + integration tests (mock hardware)
cargo test -p hal-core                                    # one crate
cargo test -p hal-core interface_forwards_cpu_calls        # one test
```

`hal-manifest`'s dynamic (`Vec`-based) `HardwareManifest` and its tests only
compile with the `alloc` feature:

```bash
cargo test -p hal-manifest --features alloc
```

The `hal-<arch>` crates also carry host-target `#[cfg(test)]` suites for
their pure logic (e.g. CPUID parsing) — their boot assembly and
architecture entry points are gated on `target_os = "none"`, so
`cargo test -p hal-x86_64` (etc.) works directly on the host.

## Cross-compiled bare-metal builds

The three architecture targets are **custom JSON specs** in `targets/`
(`x86_64-hal.json`, `aarch64-hal.json`, `riscv64gc-hal.json`), not rustup
targets, and every cross-compile needs `-Z build-std=core,alloc` (rustup
ships no prebuilt `core`/`alloc` for a custom target). **Always prefer the
`cargo x*` aliases** defined in `.cargo/config.toml` over typing the raw
`cargo build --target …` incantation by hand:

```bash
# Just the HAL, per architecture
cargo xbuild-x86_64
cargo xbuild-aarch64
cargo xbuild-riscv64

# The pure-HAL boot stand-in (kernel-stub) — full bootable image
cargo xbuild-kernel-x86_64
cargo xbuild-kernel-aarch64
cargo xbuild-kernel-riscv64

# The real microkernel image (Phase 2/3)
cargo xbuild-microkernel-x86_64
cargo xbuild-microkernel-aarch64
cargo xbuild-microkernel-riscv64
cargo xrun-microkernel-riscv64        # build + boot under QEMU directly

# Each subsystem's own separately-built ELF (must be built BEFORE the
# real microkernel, which embeds them via include_bytes!)
cargo xbuild-subsystem-device-manager-x86_64
cargo xbuild-subsystem-fs-native-x86_64
cargo xbuild-subsystem-driver-virtio-blk-x86_64
cargo xbuild-subsystem-driver-virtio-net-x86_64
cargo xbuild-subsystem-netstack-x86_64
cargo xbuild-subsystem-compositor-x86_64
cargo xbuild-subsystem-mm-service-x86_64
# ...same names with -aarch64 / -riscv64 for the other two architectures
```

Every alias carries `-Z build-std=core,alloc -Z build-std-features=compiler-builtins-mem`
so the bare-metal image needs no external libc for `memcpy`/`memset`/etc.

## QEMU smoke test

```bash
scripts/qemu-smoke.sh <x86_64|aarch64|riscv64>
```

Boots the `kernel-stub` image and asserts the serial log contains both
`BootInfo validation: OK` and `Phase 1 complete`. riscv64 boots straight
off SBI + `-kernel`; x86_64/aarch64 build `uefi-bootloader`, stage it into
a throwaway ESP, and boot via OVMF (`OVMF_CODE=` / `OVMF_VARS=` environment
variables override the firmware paths if your distro's `ovmf` package
doesn't match the script's defaults — this has bitten the project before,
since some distros rename `OVMF_CODE.fd` to `OVMF_CODE_4M.fd`).
`kernel-stub` parks in a halt loop and never exits, so the script runs QEMU
under `timeout` and greps the captured serial output — a `timeout` exit
code of 124 is expected, not a failure.

This is a bash script (kept LF-only via `.gitattributes`); run it under Git
Bash or WSL on Windows.

## Fault-isolation test

```bash
scripts/qemu-fault-isolation-test.sh <x86_64|aarch64|riscv64>
```

Boots the real `kernel` image and asserts the full crash → detect → restart
cycle: a deliberately faulting driver process is terminated without
affecting any other process, and `device-manager` restarts it end to end
through real IPC until its restart-window policy trips. This is exactly
what CI runs on every push (with riscv64 currently marked `--allow-fail` —
see [[Known-Issues]]).

## What CI actually runs

`.github/workflows/ci.yml` runs the exact commands above — host build +
test, a per-architecture cross-build matrix (subsystems built before the
real microkernel, since `kernel/kernel/build.rs` panics if a subsystem ELF
it expects to embed isn't already built), and both QEMU scripts for all
three architectures — on every push and pull request. See
[[Contributing-and-CI]] for the full workflow list.
