# Known Issues

🌐 **English** · [فارسی](Known-Issues-fa) · [Français](Known-Issues-fr) · [العربية](Known-Issues-ar)

Live status always belongs on the
[Issues tab](https://github.com/omjavaheri/Simurgh-OS/issues) — this page
is a snapshot of the open issue(s) that affect whether the system boots or
runs correctly, kept for context, not as a substitute for the tracker.

## riscv64: `compositor` process faults shortly after its first resume

**Status:** open, investigated across several sessions, not yet fixed.

The `compositor` subsystem process faults on riscv64 only — an instruction
page fault, not an illegal instruction — shortly after it is first resumed.
x86_64 and aarch64 are completely unaffected; the same process image and
the same spawn path work correctly there.

What's been ruled out through live debugging (QEMU's GDB stub +
`gdb-multiarch`, real hardware register reads, not just serial-log prints):

- The saved `UserContext` the process is resumed with is **correct** — its
  `sepc`/`satp` match the process's real ELF entry point, confirmed both in
  the saved TCB data and read back directly from the CPU's own CSR right
  after it's written.
- Not corrupted resume data, not a stack-sizing issue, not heap
  exhaustion (tested by raising the process's own heap 8×, identical
  fault).
- Reproduces identically on two independent QEMU builds/versions, ruling
  out a single build's own quirk.

Current leads: the saved trap frame's `ra` register points into
`AtomicUsize::load`, and one other register holds a bit pattern that looks
like uninitialized-memory poison rather than a plausible value or pointer
— narrowing the search to somewhere in the `satp`-switch → `sret` sequence
or the first few cycles of execution immediately after it, and to what the
process's first real request-handling code path (which does perform an
atomic load) is doing at that point.

`scripts/qemu-fault-isolation-test.sh riscv64` runs in CI with a documented
`--allow-fail` so this stays visible on every push without blocking the
pipeline for everyone else.

---

Historical/lower-priority issues that don't block the current MVP (a
Windows Hypervisor Platform crash under one specific acceleration path, for
instance) are tracked as ordinary GitHub issues, not repeated here.
