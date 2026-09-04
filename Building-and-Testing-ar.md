# البناء والاختبار

🌐 [English](Building-and-Testing) · [فارسی](Building-and-Testing-fa) · [Français](Building-and-Testing-fr) · **العربية**

## المتطلبات الأساسية

- **إصدار Rust nightly مُثبَّت**: `nightly-2025-01-15` (يختاره
  `rust-toolchain.toml` تلقائياً عبر rustup). nightly إلزامي لأمر
  `-Z build-std`.
- المكوّنات: `rust-src`، `llvm-tools-preview`، `rustfmt`، `clippy`.
- QEMU (`qemu-system-{x86_64,aarch64,riscv64}`) لتشغيل أي صورة.
- برنامج ثابت (firmware) من نوع OVMF / AAVMF لمسار إقلاع UEFI على
  x86_64/aarch64 (تختلف أسماء الحزم وتخطيط الملفات حسب التوزيعة — انظر
  قسم اختبار دخان QEMU أدناه).

## البناء على المضيف (crates المستقلة عن المعمارية فقط)

تقتصر `default-members` الخاصة بمساحة العمل عمداً على الـ crates
المستقلة عن المعمارية (`hal-manifest`، `hal-core`، `hal-direct`،
بالإضافة إلى crates الطبقة الثانية ذات المنطق الخالص القابل للاختبار
على المضيف، و`ipc-protocol`)، لذا فإن أمراً بسيطاً في جذر مساحة العمل
**لا يحاول** الترجمة المتقاطعة (cross-compilation) و**لا يحتاج** إلى
`--target`:

```bash
cargo build            # يبني مجموعة default-members للمضيف
cargo test              # يُشغِّل اختباراتها الوحدوية + التكاملية (عتاد وهمي)
cargo test -p hal-core                                    # crate واحد
cargo test -p hal-core interface_forwards_cpu_calls        # اختبار واحد
```

`HardwareManifest` الديناميكي (المبني على `Vec`) في `hal-manifest`
واختباراته تُترجَم فقط بميزة `alloc`:

```bash
cargo test -p hal-manifest --features alloc
```

تحمل crates من نوع `hal-<arch>` أيضاً مجموعات اختبار `#[cfg(test)]`
على المضيف لمنطقها الخالص (مثل تحليل CPUID) — كود تجميع الإقلاع ونقاط
دخول المعمارية الخاصة بها مقيَّدة بـ `target_os = "none"`، لذا يعمل
`cargo test -p hal-x86_64` (وما شابه) مباشرة على المضيف.

## عمليات البناء المُترجَمة تقاطعياً لـ bare-metal

المعماريات الثلاث المستهدَفة هي **مواصفات JSON مخصصة** في `targets/`
(`x86_64-hal.json`، `aarch64-hal.json`، `riscv64gc-hal.json`)، وليست
أهدافاً من rustup، وكل ترجمة متقاطعة تحتاج إلى
`-Z build-std=core,alloc` (لا يوفر rustup نسخة مُترجَمة مسبقاً من
`core`/`alloc` لهدف مخصص). **فضِّل دائماً اختصارات `cargo x*`** المُعرَّفة
في `.cargo/config.toml` على كتابة أمر `cargo build --target …` الخام
يدوياً:

```bash
# فقط HAL، لكل معمارية
cargo xbuild-x86_64
cargo xbuild-aarch64
cargo xbuild-riscv64

# بديل إقلاع HAL الخالص (kernel-stub) — صورة كاملة قابلة للإقلاع
cargo xbuild-kernel-x86_64
cargo xbuild-kernel-aarch64
cargo xbuild-kernel-riscv64

# صورة النواة الصغرى الحقيقية (المرحلة ٢/٣)
cargo xbuild-microkernel-x86_64
cargo xbuild-microkernel-aarch64
cargo xbuild-microkernel-riscv64
cargo xrun-microkernel-riscv64        # يبني ويُقلِع مباشرة تحت QEMU

# صورة ELF المستقلة لكل نظام فرعي (يجب بناؤها قبل النواة الصغرى
# الحقيقية، التي تُضمِّنها عبر include_bytes!)
cargo xbuild-subsystem-device-manager-x86_64
cargo xbuild-subsystem-fs-native-x86_64
cargo xbuild-subsystem-driver-virtio-blk-x86_64
cargo xbuild-subsystem-driver-virtio-net-x86_64
cargo xbuild-subsystem-netstack-x86_64
cargo xbuild-subsystem-compositor-x86_64
cargo xbuild-subsystem-mm-service-x86_64
# ...نفس الأسماء مع اللاحقة -aarch64 / -riscv64 للمعماريتين الأخريين
```

يحمل كل اختصار `-Z build-std=core,alloc -Z build-std-features=compiler-builtins-mem`
حتى لا تحتاج صورة bare-metal إلى أي مكتبة libc خارجية لدوال مثل
`memcpy`/`memset`/إلخ.

## اختبار دخان QEMU

```bash
scripts/qemu-smoke.sh <x86_64|aarch64|riscv64>
```

يُقلِع صورة `kernel-stub` ويتحقق من أن سجل المنفذ التسلسلي (serial)
يحتوي على كل من `BootInfo validation: OK` و`Phase 1 complete`. يُقلِع
riscv64 مباشرة عبر SBI + `-kernel`؛ أما x86_64/aarch64 فيبنيان
`uefi-bootloader`، ويضعانه في ESP مؤقت، ويُقلِعان عبر OVMF (متغيرات
البيئة `OVMF_CODE=` / `OVMF_VARS=` تتجاوز مسارات البرنامج الثابت إذا
كانت حزمة `ovmf` في توزيعتك لا تطابق افتراضيات السكربت — وقد سبق أن
تسبب هذا في مشكلة للمشروع، حيث أعادت بعض التوزيعات تسمية
`OVMF_CODE.fd` إلى `OVMF_CODE_4M.fd`). يستقر `kernel-stub` في حلقة
توقف ولا يخرج أبداً، لذا يُشغِّل السكربت QEMU تحت `timeout` ويبحث
(`grep`) في سجل المنفذ التسلسلي المُلتقَط — رمز خروج `timeout` بقيمة
١٢٤ متوقَّع، وليس فشلاً.

هذا سكربت bash (يُحافَظ عليه بنهايات أسطر LF فقط عبر
`.gitattributes`)؛ شغِّله تحت Git Bash أو WSL على ويندوز.

## اختبار عزل الأعطال

```bash
scripts/qemu-fault-isolation-test.sh <x86_64|aarch64|riscv64>
```

يُقلِع صورة `kernel` الحقيقية ويتحقق من دورة تعطل ← اكتشاف ← إعادة
تشغيل كاملة: يتم إنهاء عملية برنامج تشغيل تتعطل عمداً دون التأثير على
أي عملية أخرى، ويعيد `device-manager` تشغيلها من طرف إلى طرف عبر اتصال
حقيقي بين العمليات حتى تُفعَّل سياسة نافذة إعادة التشغيل الخاصة بها.
هذا بالضبط ما يُشغِّله CI في كل push (مع تعليم riscv64 حالياً بعلامة
`--allow-fail` موثَّقة — انظر [[Known-Issues-ar]]).

## ما الذي يُشغِّله CI فعلياً

يُشغِّل `.github/workflows/ci.yml` بالضبط الأوامر أعلاه — بناء + اختبار
على المضيف، ومصفوفة ترجمة متقاطعة لكل معمارية (تُبنى الأنظمة الفرعية
قبل النواة الصغرى الحقيقية، لأن `kernel/kernel/build.rs` يتعطل إذا لم
يكن ملف ELF لنظام فرعي يتوقع تضمينه مبنياً بالفعل)، وكلا سكربتي QEMU
للمعماريات الثلاث — في كل push وpull request. انظر
[[Contributing-and-CI-ar]] للقائمة الكاملة لسير العمل (workflows).
