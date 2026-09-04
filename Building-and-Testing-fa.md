# ساخت و تست

🌐 [English](Building-and-Testing) · **فارسی** · [Français](Building-and-Testing-fr) · [العربية](Building-and-Testing-ar)

## پیش‌نیازها

- **Rust nightly پین‌شده**: `nightly-2025-01-15` (فایل `rust-toolchain.toml`
  آن را به‌طور خودکار از طریق rustup انتخاب می‌کند). nightly برای
  `-Z build-std` الزامی است.
- کامپوننت‌ها: `rust-src`، `llvm-tools-preview`، `rustfmt`، `clippy`.
- QEMU (`qemu-system-{x86_64,aarch64,riscv64}`) برای اجرای هر image.
- فرم‌ور OVMF / AAVMF برای مسیر بوت UEFI روی x86_64/aarch64 (نام پکیج و
  چیدمان فایل بسته به توزیع فرق می‌کند — به بخش تست QEMU smoke در پایین
  نگاه کنید).

## Build روی هاست (فقط کریت‌های مستقل از معماری)

`default-members` این workspace عمداً فقط شامل کریت‌های مستقل از معماری
است (`hal-manifest`، `hal-core`، `hal-direct`، به‌علاوه‌ی کریت‌های لایه‌ی ۲
با منطق خالص و قابل‌تست روی هاست، و `ipc-protocol`)، پس یک دستور ساده در
ریشه‌ی workspace **تلاش نمی‌کند** cross-compile کند و **نیازی به** `--target`
ندارد:

```bash
cargo build            # کریت‌های default-members را برای هاست می‌سازد
cargo test              # تست‌های واحد + یکپارچگی آن‌ها را اجرا می‌کند (سخت‌افزار mock)
cargo test -p hal-core                                    # یک کریت
cargo test -p hal-core interface_forwards_cpu_calls        # یک تست
```

`HardwareManifest` پویا (مبتنی بر `Vec`) در `hal-manifest` و تست‌های آن
فقط با فیچر `alloc` کامپایل می‌شوند:

```bash
cargo test -p hal-manifest --features alloc
```

کریت‌های `hal-<arch>` هم سوییت‌های `#[cfg(test)]` روی هاست برای منطق
خالص خودشان دارند (مثلاً تجزیه‌ی CPUID) — اسمبلی بوت و نقاط ورود معماری‌شان
با `target_os = "none"` گیت شده‌اند، پس `cargo test -p hal-x86_64` (و
مشابه) مستقیماً روی هاست کار می‌کند.

## Build‌های cross-compile شده برای bare-metal

سه target معماری، **مشخصات JSON سفارشی** در `targets/` هستند
(`x86_64-hal.json`، `aarch64-hal.json`، `riscv64gc-hal.json`)، نه
target‌های rustup، و هر cross-compile به `-Z build-std=core,alloc` نیاز
دارد (rustup برای target سفارشی نسخه‌ی از‌پیش‌ساخته‌شده‌ی `core`/`alloc`
ندارد). **همیشه alias‌های `cargo x*`** تعریف‌شده در `.cargo/config.toml`
را به تایپ دستی `cargo build --target …` ترجیح دهید:

```bash
# فقط HAL، به‌ازای هر معماری
cargo xbuild-x86_64
cargo xbuild-aarch64
cargo xbuild-riscv64

# جایگزین بوت خالص HAL (kernel-stub) — image کامل و قابل‌بوت
cargo xbuild-kernel-x86_64
cargo xbuild-kernel-aarch64
cargo xbuild-kernel-riscv64

# image واقعی میکروکرنل (فاز ۲/۳)
cargo xbuild-microkernel-x86_64
cargo xbuild-microkernel-aarch64
cargo xbuild-microkernel-riscv64
cargo xrun-microkernel-riscv64        # build و مستقیم زیر QEMU بوت می‌کند

# فایل ELF جداگانه‌ی هر زیرسیستم (باید قبل از میکروکرنل واقعی ساخته شود،
# چون آن‌ها را از طریق include_bytes! جاسازی می‌کند)
cargo xbuild-subsystem-device-manager-x86_64
cargo xbuild-subsystem-fs-native-x86_64
cargo xbuild-subsystem-driver-virtio-blk-x86_64
cargo xbuild-subsystem-driver-virtio-net-x86_64
cargo xbuild-subsystem-netstack-x86_64
cargo xbuild-subsystem-compositor-x86_64
cargo xbuild-subsystem-mm-service-x86_64
# ...همین نام‌ها با پسوند -aarch64 / -riscv64 برای دو معماری دیگر
```

هر alias با `-Z build-std=core,alloc -Z build-std-features=compiler-builtins-mem`
همراه است، پس image bare-metal به هیچ libc خارجی برای
`memcpy`/`memset`/… نیاز ندارد.

## تست QEMU smoke

```bash
scripts/qemu-smoke.sh <x86_64|aarch64|riscv64>
```

image `kernel-stub` را بوت می‌کند و تأیید می‌کند که لاگ سریال هم
`BootInfo validation: OK` و هم `Phase 1 complete` را داشته باشد. riscv64
مستقیماً روی SBI + `-kernel` بوت می‌شود؛ x86_64/aarch64 ابتدا
`uefi-bootloader` را می‌سازند، در یک ESP یک‌بار‌مصرف قرار می‌دهند، و از
طریق OVMF بوت می‌کنند (متغیرهای محیطی `OVMF_CODE=` / `OVMF_VARS=` مسیر
فرم‌ور را override می‌کنند اگر پکیج `ovmf` توزیع شما با پیش‌فرض اسکریپت
مطابقت نداشته باشد — این پروژه قبلاً از این موضوع آسیب دیده، چون بعضی
توزیع‌ها `OVMF_CODE.fd` را به `OVMF_CODE_4M.fd` تغییر نام داده‌اند).
`kernel-stub` در یک حلقه‌ی halt گیر می‌کند و هرگز خارج نمی‌شود، پس اسکریپت
QEMU را زیر `timeout` اجرا می‌کند و خروجی سریال گرفته‌شده را grep می‌کند —
کد خروج ۱۲۴ برای `timeout` انتظار می‌رود، نه یک شکست.

این یک اسکریپت bash است (با `.gitattributes` فقط LF نگه داشته می‌شود)؛
آن را زیر Git Bash یا WSL روی ویندوز اجرا کنید.

## تست ایزولاسیون خطا

```bash
scripts/qemu-fault-isolation-test.sh <x86_64|aarch64|riscv64>
```

image واقعی `kernel` را بوت می‌کند و کل چرخه‌ی کرش → تشخیص → راه‌اندازی
مجدد را تأیید می‌کند: یک پروسه‌ی درایور که عمداً خطا می‌دهد، بدون تأثیر
روی هیچ پروسه‌ی دیگری خاتمه می‌یابد، و `device-manager` آن را سر تا سر از
طریق IPC واقعی، تا وقتی سیاست بازه‌ی راه‌اندازی مجددش فعال شود، راه‌اندازی
مجدد می‌کند. این دقیقاً همان چیزی است که CI روی هر push اجرا می‌کند (با
riscv64 که فعلاً `--allow-fail` مستند‌شده دارد — به [[Known-Issues-fa]]
مراجعه کنید).

## دقیقاً CI چه چیزی را اجرا می‌کند

`.github/workflows/ci.yml` دقیقاً همین دستورات بالا را اجرا می‌کند — build
+ test روی هاست، یک ماتریس cross-build به‌ازای هر معماری (زیرسیستم‌ها
قبل از میکروکرنل واقعی ساخته می‌شوند، چون `kernel/kernel/build.rs` اگر
یک ELF زیرسیستم که انتظار جاسازی‌اش را دارد از‌قبل ساخته نشده باشد panic
می‌کند)، و هر دو اسکریپت QEMU برای هر سه معماری — روی هر push و pull
request. برای فهرست کامل workflow‌ها به [[Contributing-and-CI-fa]]
مراجعه کنید.
