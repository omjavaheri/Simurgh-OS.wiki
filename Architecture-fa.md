# معماری

🌐 [English](Architecture) · **فارسی** · [Français](Architecture-fr) · [العربية](Architecture-ar)

Simurgh-OS در سه لایه سازمان‌دهی شده که هرکدام وابستگی یک‌طرفه و سخت‌گیرانه‌ای
به لایه(های) پایین‌تر خود دارد. هیچ کریتی در لایه‌ی پایین‌تر به نوع کریت لایه‌ی
بالاتر وابسته نمی‌شود — جایی که یک *مفهوم* لایه‌ی بالاتر (مثل token‌های
Capability) اجتناب‌ناپذیر است، آن نوع به‌جای وابستگی سخت، یک پارامتر جنریک
می‌شود.

```mermaid
graph TD
    subgraph "لایه ۳ — زیرسیستم‌های کرنل"
        DM[device-manager]
        FS[fs-native]
        DRV[driver-virtio-blk / driver-virtio-net]
        NET[netstack]
        COMP[compositor]
        MM[mm-service]
        RT[root-task]
    end
    subgraph "لایه ۲ — میکروکرنل"
        CAP[kernel-cap]
        MEM[kernel-mm]
        IPC[kernel-ipc]
        SCHED[kernel-sched]
        CORE[kernel-core]
        GLUE[kernel-arch-glue]
    end
    subgraph "لایه ۱ — HAL"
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

## لایه ۱ — لایه‌ی انتزاع سخت‌افزار (`hal/`)

تنها کدی در کل سیستم که مستقیماً با رجیسترهای سخت‌افزار، MMIO، یا
دستورات ممتاز (privileged) CPU سر و کار دارد. این لایه CPU، حافظه،
وقفه‌ها، تایمرها، محاسبات ناهمگن (GPU/NPU/TPU/FPGA)، و اطلاعات
توان/حرارت را کشف می‌کند، یک `HardwareManifestRaw` با اندازه‌ی ثابت
می‌سازد، و از طریق یک فراخوانی مستقیم تابع Rust (نه syscall، نه IPC — چون
میکروکرنل در این نقطه هنوز به‌عنوان یک فضای آدرس جدا وجود ندارد) کنترل را
به میکروکرنل تحویل می‌دهد.

کشف سخت‌افزار همیشه **کامل** انجام می‌شود، صرف‌نظر از پروفایل نصب —
تصمیم درباره‌ی «چه کاری با دستگاه کشف‌شده انجام شود» یک دغدغه‌ی سیاستی
لایه‌ی ۴ است، نه چیزی که HAL هرگز آن را دروازه‌بانی کند.

هر معماری (`hal-x86_64`، `hal-arm64`، `hal-riscv64`) همان مجموعه از
قراردادهای trait مستقل از معماری تعریف‌شده در `hal-core` را پیاده‌سازی
می‌کند (یک ماژول برای هر مسئولیت: cpu، memory، timer، interrupt، compute،
power، boot، error)، به‌علاوه‌ی اسمبلی بوت خودش (`core::arch::global_asm!`)
و اسکریپت linker خودش. `hal-direct` یک کریت جدا و capability-gated برای
دسترسی پیشرفته (نگاشت MMIO، شمارنده‌های perf، pin کردن CPU) است که باید در
یک build قفل‌شده (locked-down) قابل عدم‌لینک باقی بماند.

## لایه ۲ — میکروکرنل (`kernel/`)

یک باینری ممتاز (privileged)، عمداً محدود در دامنه: مکانیزم *حافظه*
(`UntypedMemory`/retype، نه سیاست)، یک مدل Capability با یک درخت اشتقاق
Capability (CDT) و ابطال بین‌فضایی، IPC همزمان (Endpoint / Notification /
SharedRegion با یک predicate برای fast-path)، و یک زمان‌بند دو-حالته.
هرچیز دیگر — درایورها، فایل‌سیستم‌ها، شبکه، «پروسه‌ها» به معنای سنتی‌شان —
صریحاً لایه‌ی ۳ است، نه لایه‌ی ۲.

`kernel-arch-glue` پل مستقل از معماری است: یک vtable دستی به‌صورت
`#[repr(C)]` (`hal_core::HalInterface`) مصرف می‌کند که یک‌بار، به‌صورت
جنریک، درون هر کریت `hal-<arch>` ساخته شده، پس هیچ‌وقت لازم نیست
`#[cfg(target_arch)]` یا نام نوعِ مخصوص یک معماری، بالاتر از HAL ظاهر
شود.

## لایه ۳ — زیرسیستم‌های کرنل (`subsystems/`، `ipc-protocol/`)

هر زیرسیستم — `device-manager`، `fs-native`، `driver-virtio-blk`،
`driver-virtio-net`، `netstack`، `compositor`، `mm-service`، `root-task`
— یک باینری ELF واقعی و جداگانه است که توسط کرنل به‌عنوان یک پروسه‌ی
user-space ایزوله spawn می‌شود و فقط از طریق مرز syscall/IPC تعریف‌شده در
`ipc-protocol` با آن صحبت می‌کند. هیچ‌کدام مستقیماً به `kernel-core`/
`kernel-mm` لینک نمی‌شوند.

`device-manager` به‌طور خاص درایورها را نظارت می‌کند: هر درایور در پروسه‌ی
خودش با یک مجموعه Capability محدود به دقیقاً یک دستگاه (ناحیه‌ی MMIO آن +
خط IRQ آن) اجرا می‌شود. وقتی درایوری کرش می‌کند، Device Manager آن را در
یک پروسه‌ی *جدید* بدون مختل کردن بقیه‌ی سیستم راه‌اندازی مجدد می‌کند —
تست پذیرش ایزولاسیون خطای خود پروژه این چرخه‌ی کرش → تشخیص → راه‌اندازی
مجدد را سر تا سر روی بوت‌های واقعی QEMU اجرا می‌کند.

## فرآیند بوت / تحویل

۱. فرم‌ور ← `uefi-bootloader` (x86_64/aarch64) **یا** مستقیماً SBI +
Device Tree (riscv64).
۲. `_start` (در اسمبلی بوت هر کریت `hal-<arch>`): برپاسازی استک، صفر
کردن `.bss`، فراخوانی نقطه‌ی ورود Rust همان معماری.
۳. نقطه‌ی ورودِ معماری، CPU را برپا می‌کند، نقشه‌ی حافظه‌ی فرم‌ور را
تجزیه می‌کند، تایمر و کنترل‌کننده‌ی وقفه را برپا می‌کند، کشف
compute/power را اجرا می‌کند، ساختار سطح‌بالای HAL را می‌سازد، و یک
`BootInfo` با magic چک‌شده می‌سازد.
۴. `HalInterface` مستقل از معماری را می‌سازد و نقطه‌ی ورود میکروکرنل را
با `(HalInterface, BootInfo)` فراخوانی می‌کند.

## Manifest: خام در برابر پویا

`HardwareManifestRaw` (`#[repr(C)]`، آرایه‌های با اندازه‌ی ثابت، بدون heap)
تنها شکلی از manifest سخت‌افزار است که در طول بوت اولیه، پیش از در دسترس
بودن هرگونه heap، وجود دارد. به‌محض این‌که Root Task یک heap داشته باشد،
یک‌بار به یک `HardwareManifest` پویا و مبتنی بر `Vec` تبدیل می‌شود؛ لایه‌های
بالاتر دیگر هرگز شکل خام را لمس نمی‌کنند. محدودیت اندازه‌ی ثابت فقط در
پایین‌ترین نقطه‌ی سیستم اعمال می‌شود، نه در همه‌جا.

برای این‌که هر کریت چه‌کاری می‌کند به [[Crate-Reference-fa]] مراجعه کنید،
و برای نحوه‌ی واقعی build و boot این‌ها به [[Building-and-Testing-fa]].
