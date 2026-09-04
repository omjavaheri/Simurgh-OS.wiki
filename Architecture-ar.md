# المعمارية

🌐 [English](Architecture) · [فارسی](Architecture-fa) · [Français](Architecture-fr) · **العربية**

يُنظَّم Simurgh-OS في ثلاث طبقات، لكل منها اعتماد صارم وباتجاه واحد على
الطبقة (أو الطبقات) الأدنى منها. لا يعتمد أي crate في طبقة أدنى على نوع
crate من طبقة أعلى — وحيث يكون *مفهوم* من طبقة أعلى أمراً لا مفر منه
(رموز الصلاحيات (capability tokens) مثلاً)، يُجعل النوع معامِلاً عاماً
(generic) بدلاً من اعتماد صريح.

```mermaid
graph TD
    subgraph "الطبقة ٣ — الأنظمة الفرعية للنواة"
        DM[device-manager]
        FS[fs-native]
        DRV[driver-virtio-blk / driver-virtio-net]
        NET[netstack]
        COMP[compositor]
        MM[mm-service]
        RT[root-task]
    end
    subgraph "الطبقة ٢ — النواة الصغرى"
        CAP[kernel-cap]
        MEM[kernel-mm]
        IPC[kernel-ipc]
        SCHED[kernel-sched]
        CORE[kernel-core]
        GLUE[kernel-arch-glue]
    end
    subgraph "الطبقة ١ — HAL"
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

## الطبقة ١ — طبقة تجريد العتاد (`hal/`)

الكود الوحيد في النظام بأكمله الذي يلمس مسجلات العتاد (registers)، أو
MMIO، أو تعليمات المعالج ذات الامتياز (privileged). تكتشف هذه الطبقة
المعالج، والذاكرة، والمقاطعات (interrupts)، والمؤقتات (timers)، والحوسبة
غير المتجانسة (GPU/NPU/TPU/FPGA)، ومعلومات الطاقة/الحرارة، وتُنتج
`HardwareManifestRaw` بحجم ثابت، وتُسلِّم التحكم إلى النواة الصغرى عبر
استدعاء دالة Rust مباشر — لا استدعاء نظام، ولا اتصال بين العمليات، لأن
النواة الصغرى لا توجد بعد كفضاء عناوين منفصل في هذه المرحلة.

الاكتشاف دائماً **كامل**، بصرف النظر عن ملف التثبيت — قرار «ماذا نفعل»
بجهاز مكتشَف هو شأن سياسة من الطبقة الرابعة، وليس شيئاً تتحكم به HAL
أبداً.

تُنفِّذ كل معمارية (`hal-x86_64`، `hal-arm64`، `hal-riscv64`) نفس
مجموعة عقود السمات (traits) المستقلة عن المعمارية المُعرَّفة في
`hal-core` (وحدة واحدة لكل مسؤولية: cpu، memory، timer، interrupt،
compute، power، boot، error)، بالإضافة إلى كود تجميع الإقلاع الخاص بها
(`core::arch::global_asm!`) وسكربت الرابط (linker) الخاص بها.
`hal-direct` هو crate منفصل محمي بالصلاحيات للوصول المتقدم (تخطيط MMIO،
عدادات الأداء، تثبيت المعالج) ويجب أن يبقى قابلاً لعدم الربط في بناء
مقيَّد (locked-down).

## الطبقة ٢ — النواة الصغرى (`kernel/`)

ملف تنفيذي واحد ذو امتياز، ضيق النطاق عمداً: آلية *ذاكرة* فقط
(`UntypedMemory`/retype، وليست سياسة)، ونموذج صلاحيات مع شجرة اشتقاق
صلاحيات (CDT) وإبطال عبر الفضاءات، واتصال متزامن بين العمليات (Endpoint
/ Notification / SharedRegion مع مُسنِد للمسار السريع)، ومُجدوِل ثنائي
النمط. كل شيء آخر — برامج التشغيل، أنظمة الملفات، الشبكات، «العمليات»
بالمعنى التقليدي — هو صراحةً من الطبقة الثالثة، وليس الطبقة الثانية.

`kernel-arch-glue` هو الجسر المستقل عن المعمارية: يستهلك جدول دوال
افتراضي (vtable) مكتوباً يدوياً بصيغة `#[repr(C)]`
(`hal_core::HalInterface`)، مبنياً مرة واحدة، بشكل عام، داخل كل crate من
`hal-<arch>`، بحيث لا يحتاج أي `#[cfg(target_arch)]` أو اسم نوع خاص
بمعمارية معينة إلى الظهور أبداً فوق HAL.

## الطبقة ٣ — الأنظمة الفرعية للنواة (`subsystems/`، `ipc-protocol/`)

كل نظام فرعي — `device-manager`، `fs-native`، `driver-virtio-blk`،
`driver-virtio-net`، `netstack`، `compositor`، `mm-service`، `root-task`
— هو ملف ELF حقيقي ومبني بشكل منفصل، يتم إطلاقه من قبل النواة كعملية
معزولة في فضاء المستخدم، ولا يتحدث إلى النواة إلا عبر حدود
استدعاء النظام/الاتصال بين العمليات المُعرَّفة في `ipc-protocol`. لا
يرتبط أي منها مباشرة بـ `kernel-core`/`kernel-mm`.

يشرف `device-manager` تحديداً على عمليات برامج التشغيل: يعمل كل برنامج
تشغيل في عمليته الخاصة بمجموعة صلاحيات مقصورة على جهاز واحد بالضبط
(منطقة MMIO الخاصة به + خط IRQ الخاص به). عندما يتعطل برنامج تشغيل، يعيد
Device Manager تشغيله في عملية *جديدة* دون تعطيل بقية النظام — يُشغِّل
اختبار قبول عزل الأعطال الخاص بالمشروع نفسه هذه الدورة (تعطل ← اكتشاف ←
إعادة تشغيل) من طرف إلى طرف على عمليات إقلاع QEMU حقيقية.

## تدفق الإقلاع / التسليم

١. البرنامج الثابت (firmware) ← `uefi-bootloader` (x86_64/aarch64)
**أو** مباشرة عبر SBI + شجرة الجهاز (riscv64).
٢. `_start` (في كود تجميع الإقلاع لكل crate من `hal-<arch>`): إعداد
المكدس (stack)، تصفير `.bss`، استدعاء نقطة دخول Rust لتلك المعمارية.
٣. نقطة دخول المعمارية تُهيئ المعالج، وتُحلِّل خريطة ذاكرة البرنامج
الثابت، وتُهيئ المؤقت ووحدة تحكم المقاطعات، وتُشغِّل اكتشاف
الحوسبة/الطاقة، وتُجمِّع بنية HAL العليا، وتبني `BootInfo` بعلامة سحرية
(magic) مُتحقَّق منها.
٤. تبني `HalInterface` المستقل عن المعمارية وتستدعي نقطة دخول النواة
الصغرى مع `(HalInterface, BootInfo)`.

## البيان (Manifest): الخام مقابل الديناميكي

`HardwareManifestRaw` (`#[repr(C)]`، مصفوفات بحجم ثابت، بلا كومة heap)
هو الشكل الوحيد لبيان العتاد الموجود أثناء الإقلاع المبكر، قبل توفر أي
كومة. بمجرد أن تمتلك Root Task كومة، تُحوِّله مرة واحدة إلى
`HardwareManifest` ديناميكي مبني على `Vec`؛ لا تلمس الطبقات الأعلى الشكل
الخام أبداً بعد ذلك. ينطبق قيد الحجم الثابت فقط عند أدنى نقطة في
النظام، وليس في كل مكان.

انظر [[Crate-Reference-ar]] لمعرفة ما يفعله كل crate على حدة، و
[[Building-and-Testing-ar]] لمعرفة كيفية بناء وإقلاع كل هذا فعلياً.
