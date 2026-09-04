# مرجع کریت‌ها

🌐 [English](Crate-Reference) · **فارسی** · [Français](Crate-Reference-fr) · [العربية](Crate-Reference-ar)

توضیح یک‌خطی برای هر کریت در workspace، دسته‌بندی‌شده بر اساس لایه. برای
این‌که این‌ها چطور کنار هم قرار می‌گیرند به [[Architecture-fa]] مراجعه
کنید؛ برای جزئیات دقیق و به‌روز، کامنت مستند‌ساز `src/lib.rs` خود هر
کریت مرجع است — این صفحه یک نقشه است، نه جایگزینی برای خواندن کد.

## لایه ۱ — HAL (`hal/`)

| کریت | هدف |
|---|---|
| `hal-core` | فقط قراردادهای trait مستقل از معماری (cpu، memory، timer، interrupt، compute، power، boot، error) — بدون کد مخصوص معماری. `PlatformHal<N>` هر شش trait قابلیت را با هم ترکیب می‌کند. |
| `hal-manifest` | تنها تعریف مرجع برای شکل ناحیه‌ی حافظه / دستگاه محاسباتی / دامنه‌ی توان: یک `HardwareManifestRaw` با اندازه‌ی ثابت، `#[repr(C)]`، بدون heap برای بوت اولیه، به‌علاوه‌ی یک `HardwareManifest<Cap>` پویا و اختیاری (با فیچر `alloc`) برای بعد از وجود heap. |
| `hal-direct` | دسترسی پیشرفته و capability-gated (نگاشت MMIO، شمارنده‌های perf، pin کردن CPU، سیاست NUMA). اختیاری — باید در یک build قفل‌شده قابل عدم‌لینک بماند. HAL اینجا فقط token‌ها را *تأیید* می‌کند، هرگز صادر نمی‌کند. |
| `hal-x86_64` | پیاده‌سازی trait‌ها برای x86_64 + اسمبلی بوت embedded، `linker.ld`، و اولین تابع Rust بعد از `_start`. |
| `hal-arm64` | همان، برای ARM64/AArch64. |
| `hal-riscv64` | همان، برای RISC-V (RV64GC)، که به‌جای UEFI از SBI + Device Tree بوت می‌شود. |
| `uefi-bootloader` | اپلیکیشن UEFI (x86_64/aarch64): image کرنل را بارگذاری می‌کند، نقشه‌ی حافظه‌ی فرم‌ور + RSDP از ACPI را می‌گیرد، `ExitBootServices` را صدا می‌زند، و به `_start` همراه بلوک تحویل می‌پرد. |
| `elf-loader` | یک تجزیه‌گر باریک و هدفمند برای دقیقاً همان شکل ELF که این workspace تولید می‌کند (۶۴بیتی، static، `ET_EXEC`) — هم `uefi-bootloader` (برای بارگذاری image کرنل) و هم `kernel-arch-glue` (برای بارگذاری image پروسه‌های زیرسیستم) از آن استفاده می‌کنند. عمداً یک کتابخانه‌ی عمومی ELF نیست. |

## لایه ۲ — میکروکرنل (`kernel/`)

| کریت | هدف |
|---|---|
| `kernel-cap` | مدل Capability: `CapTable`، درخت اشتقاق Capability (CDT)، و `revoke_cross_space` — باطل‌کردن یک Capability و هر Capability مشتق‌شده از آن، حتی اگر به فضای Capability دیگری اعطا شده باشد. |
| `kernel-mm` | `UntypedMemory` / `retype`، و نگاشت فضای آدرس (اعمال W^X). فقط مکانیزم حافظه — بدون سیاست. |
| `kernel-ipc` | rendezvous در Endpoint، Notification، `SmallMessage`، `SharedRegion`، و predicate ای که تصمیم می‌گیرد چه پیامی می‌تواند مسیر dispatch عمومی را دور بزند. |
| `kernel-sched` | زمان‌بند دو-حالته (Interactive/Throughput): فرمول وزن نقطه‌ثابت، حسابداری `ChainGroup`، و حلقه‌ی اصلی انتخاب/dispatch. |
| `kernel-core` | `KernelState`، ساخته‌شده از `BootInfo`؛ ماشین‌حالت dispatch برای `SyscallOp` که هر syscall از آن عبور می‌کند. |
| `kernel-arch-glue` | پل مستقل از معماری بین `HalInterface` در `hal-core` و `kernel-core`. `KernelState` زمان بوت را می‌سازد، حلقه‌ی زمان‌بندی را می‌راند، و مسیر عمومی `spawn_process`/`spawn_process_from_elf` برای راه‌اندازی زیرسیستم‌ها را فراهم می‌کند. |
| `kernel` | `[[bin]]` — image واقعی و قابل‌بوت میکروکرنل فاز ۲/۳. دقیقاً یک کریت `hal-<arch>` را لینک می‌کند، که به‌طور خودکار از طریق وابستگی‌های کلید‌خورده با `target_arch` در `Cargo.toml` انتخاب می‌شود. |

## قرارداد لایه ۲↔۳

| کریت | هدف |
|---|---|
| `ipc-protocol` | مجموعه پیام‌هایی که هر زیرسیستم لایه‌ی ۳ صحبت می‌کند: انواع request/response برای `fs`، `driver`، `display`، `net`، و `mm`، به‌علاوه‌ی `codec` دستی که آن‌ها را به `SmallMessage`های `kernel_ipc` رمزگذاری/رمزگشایی می‌کند. `no_std`، با یک ثابت مشترک `PROTOCOL_VERSION` نسخه‌بندی می‌شود. |

## لایه ۳ — زیرسیستم‌های کرنل (`subsystems/`)

| کریت | هدف |
|---|---|
| `root-task` | اولین پروسه‌ای که کرنل راه می‌اندازد. تصمیم می‌گیرد چه سرویس‌هایی، به چه ترتیبی، با چه اعطای اولیه‌ی Capability شروع شوند — سیاست، نه مکانیزم. |
| `device-manager` | ناظر پروسه‌های درایور: آن‌ها را راه‌اندازی می‌کند، کرش را از طریق IPC تشخیص می‌دهد، و آن‌ها را تحت یک سیاست بودجه‌ی تلاش مجدد محدود/backoff، بدون مختل کردن بقیه‌ی سیستم، راه‌اندازی مجدد می‌کند. |
| `driver-framework` | trait ی `DeviceDriver` که هر درایور واقعی پیاده‌سازی می‌کند، به‌علاوه‌ی حلقه‌ی `serve` که پیام‌های `ipc-protocol` را به فراخوانی‌های trait رمزگشایی می‌کند. درون هر کریت درایور واقعی لینک می‌شود، خودش مستقل اجرا نمی‌شود. |
| `driver-virtio-blk` | یک درایور دستگاه بلوکی virtio — درایور MVP، با یک Capability محدود به دقیقاً یک ناحیه‌ی MMIO و خط IRQ از یک دستگاه. |
| `driver-virtio-net` | یک درایور دستگاه شبکه‌ی virtio، روی virtio-pci «modern» (x86_64/aarch64) یا virtio-mmio (riscv64). |
| `vfs-router` | دروازه‌ی VFS: مسیر `FsRequest` یک کلاینت را در برابر جدول mount با تطبیق طولانی‌ترین پیشوند حل می‌کند و به سرویس فایل‌سیستمی که آن mount را دارد forward می‌کند. |
| `fs-native` | یک backend سرویس فایل‌سیستم (`MemFs` درون‌حافظه‌ای برای MVP) — یکی از احتمالاً چند سرویسی که یک `vfs-router` می‌تواند به آن مسیر بدهد. |
| `netstack` | پروسه‌ی پشته‌ی شبکه — یک کلاینت IPC برای `driver-virtio-net` (نه سرور)، اولین زیرسیستم با این شکل. |
| `compositor` | سرویس نمایش/ترکیب‌بندی — یک سرور IPC، مثل `fs-native`. |
| `mm-service` | تصمیم‌های سیاست حافظه‌ای که لایه‌ی ۳ مجاز به گرفتن آن‌هاست: انتخاب قربانی OOM، کاندیدهای تخلیه‌ی ناحیه‌ی swap (بر پایه‌ی LRU)، و توازن بار pool‌های محاسبات ناهمگن. هرگز خودش I/O انجام نمی‌دهد — از طریق پروسه‌ای که Capabilityهای مربوطه را دارد، از کرنل می‌خواهد اقدام کند. |

## جایگزین بوت

| کریت | هدف |
|---|---|
| `kernel-stub` | یک جایگزین حداقلی برای میکروکرنل که فقط برای smoke-test کردن تحویل خالص HAL استفاده می‌شود (یک banner چاپ می‌کند، `BootInfo` را تأیید می‌کند، halt می‌شود). در `scripts/qemu-smoke.sh` جای باینری واقعی `kernel` را می‌گیرد — به [[Building-and-Testing-fa]] مراجعه کنید. |
