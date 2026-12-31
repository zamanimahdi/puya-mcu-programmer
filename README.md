# PY32-Programmer

A program for **Windows, macOS and Linux** that flashes **Puya PY32** microcontrollers with an
**ST-LINK**, laid out like STM32CubeProgrammer — which does not support these chips. Read and edit
memory, program and verify, erase, option bytes, core control, an automatic production mode, and a
command line.

Built by **zamanimahdi**. A single binary per platform, no Python and no install — only the
ST-LINK USB driver (Windows: STM32CubeProgrammer or STSW-LINK009; Linux: libusb + udev rules;
macOS: none).

**Dark theme — all pages**

![PY32-Programmer, dark theme](screenshot-dark.png)

**Light theme — all pages**

![PY32-Programmer, light theme](screenshot-light.png)

> [!WARNING]
> **Always check the selected MCU model before you program.** Auto-detect reads the chip's IDCODE, but
> many PY32 parts share the same IDCODE (for example PY32F002A, F003 and F030), so it cannot always tell
> them apart and may pick the wrong one. Set the exact part in the **Device** list yourself — a wrong
> model can mean a wrong flash size, wrong option bytes, or a failed program.

> First time with a new board? Try an unimportant chip first.

## Download

From the [Releases](../../releases) page (or the files in this repo):

| Platform | File |
|---|---|
| Windows | `PY32-Programmer-windows.exe` — Windows 10 or 11, 64-bit; run it (SmartScreen: *More info → Run anyway*) |
| Linux (x86-64) | `PY32-Programmer-linux` — `chmod +x` then run |
| macOS (Apple Silicon) | `PY32-Programmer-macos.zip` — unzip, then right-click the app → *Open* the first time |

## Features

- **116 devices built in:** PY32F0, F4, F5, E4, L0, M/MD and T0 — nothing to add. Device packs come
  from Puya's own download site.
- **Memory & File editing:** read memory (8/16/32-bit), save to `.hex` / `.bin` / `.s19`, edit a cell,
  open a file and compare it with the chip.
- **Erasing & Programming:** program `.hex` / `.bin` / `.elf` / `.axf` / `.s19` with verify and run;
  erase selected sectors or the whole chip; an **automatic mode** that programs each board as it is
  plugged in (and optionally locks it), for production.
- **Option bytes:** every field of the selected part, read-out protection (RDP) lock / unlock.
- **MCU core:** halt, run, step, reset, core registers.
- **Light and dark theme**, following Windows by default (button at the top right).
- **Command line:** `--cli list | info | write | read | unlock | option ...`.

## Supported devices

| Series | Core | Flash | SRAM | Devices |
|---|---|---|---|---|
| PY32F0 | Cortex-M0+ | 8-256 KB | 2-32 KB | 70 |
| PY32F4 | Cortex-M33, Cortex-M4 | 64-512 KB | 8-144 KB | 12 |
| PY32F5 | Cortex-M52 | 960 KB | 640 KB | 5 |
| PY32E4 | Cortex-M4 | 256-512 KB | 144 KB | 3 |
| PY32L0 | Cortex-M0+ | 24-256 KB | 3-32 KB | 3 |
| PY32M / MD | Cortex-M0+ | 24-128 KB | 3-16 KB | 15 |
| PY32T0 | Cortex-M0+ | 16-256 KB | 2-32 KB | 8 |

The full list is at the end of this page.

## License

**Proprietary — all rights reserved.** You may download and **use** the program for free, but you may
**not** redistribute, modify, or reverse-engineer it. See [LICENSE](LICENSE). Bundled open-source
components (Qt / PySide6, pyOCD) keep their own licenses.

## Notice

Not made by, and not affiliated with, STMicroelectronics or Puya. The flash loaders and device data
come from Puya's own CMSIS packs. ST-LINK access uses [pyOCD](https://pyocd.io) (Apache 2.0); the
window uses Qt for Python (LGPL v3).

---

<div dir="rtl">

# PY32-Programmer

برنامه‌ای برای **ویندوز، مک و لینوکس** برای پروگرام کردن میکروکنترلرهای **Puya PY32** با **ST-LINK**،
با چیدمانی شبیه STM32CubeProgrammer که از این تراشه‌ها پشتیبانی نمی‌کند. خواندن و ویرایش حافظه، پروگرام و
verify، پاک کردن، option byteها، کنترل هسته، حالت خودکار تولید، و خط فرمان.

ساختهٔ **zamanimahdi**. هر سکو یک فایل تکی، بدون Python و بدون نصب — فقط درایور USB ِ ST-LINK لازم است
(ویندوز: STM32CubeProgrammer یا STSW-LINK009؛ لینوکس: libusb و udev؛ مک: هیچ‌کدام).

> [!WARNING]
> **قبل از پروگرام کردن، حتماً مدل MCU انتخاب‌شده را بررسی کنید.** تشخیص خودکار از روی IDCODE تراشه است،
> ولی خیلی از قطعه‌های PY32 (مثلاً PY32F002A و F003 و F030) IDCODE یکسان دارند و همیشه نمی‌تواند آن‌ها را
> از هم تشخیص دهد و ممکن است قطعهٔ اشتباه را انتخاب کند. قطعهٔ دقیق را خودتان از فهرست **Device** مشخص
> کنید — مدل اشتباه یعنی احتمال اندازهٔ فلش اشتباه، option byteهای اشتباه یا پروگرام ناموفق.

> بار اول با یک تراشهٔ غیرمهم امتحان کنید.

## دانلود

از بخش [Releases](../../releases) (یا فایل‌های همین ریپو):

| سکو | فایل |
|---|---|
| ویندوز | `PY32-Programmer-windows.exe` — ویندوز ۱۰ یا ۱۱ نسخهٔ ۶۴بیتی؛ اجرا کنید (SmartScreen: *More info → Run anyway*) |
| لینوکس (x86-64) | `PY32-Programmer-linux` — اول `chmod +x` بعد اجرا |
| مک (Apple Silicon) | `PY32-Programmer-macos.zip` — از حالت فشرده خارج کنید، بار اول راست‌کلیک → *Open* |

## امکانات

- **۱۱۶ قطعه داخل برنامه:** PY32F0، F4، F5، E4، L0، M/MD و T0 — چیزی لازم نیست اضافه شود.
- **Memory & File editing:** خواندن حافظه (۸/۱۶/۳۲ بیتی)، ذخیره به `.hex` / `.bin` / `.s19`، تغییر یک خانه، باز کردن فایل و مقایسه با تراشه.
- **Erasing & Programming:** پروگرام `.hex` / `.bin` / `.elf` / `.axf` / `.s19` با verify و اجرا؛ پاک کردن سکتورهای انتخابی یا کل فلش؛ **حالت خودکار** برای تولید.
- **Option bytes:** همهٔ فیلدهای قطعهٔ انتخاب‌شده، قفل و باز کردن read-out protection (RDP).
- **هستهٔ MCU:** halt، run، step، reset، رجیسترهای هسته.
- **تم روشن و تاریک** (دکمهٔ بالا سمت راست).
- **خط فرمان:** `--cli list | info | write | read | unlock | option ...`.

## قطعه‌های پشتیبانی‌شده

| Series | Core | Flash | SRAM | Devices |
|---|---|---|---|---|
| PY32F0 | Cortex-M0+ | 8-256 KB | 2-32 KB | 70 |
| PY32F4 | Cortex-M33, Cortex-M4 | 64-512 KB | 8-144 KB | 12 |
| PY32F5 | Cortex-M52 | 960 KB | 640 KB | 5 |
| PY32E4 | Cortex-M4 | 256-512 KB | 144 KB | 3 |
| PY32L0 | Cortex-M0+ | 24-256 KB | 3-32 KB | 3 |
| PY32M / MD | Cortex-M0+ | 24-128 KB | 3-16 KB | 15 |
| PY32T0 | Cortex-M0+ | 16-256 KB | 2-32 KB | 8 |

فهرست کامل در انتهای همین صفحه است.

## لایسنس

**انحصاری — همهٔ حقوق محفوظ است.** فقط **استفاده** از برنامه رایگان و مجاز است؛ **بازتوزیع، تغییر و
مهندسی معکوس مجاز نیست**. فایل [LICENSE](LICENSE) را ببینید. کتابخانه‌های متن‌بازِ همراه (Qt / PySide6 و
pyOCD) لایسنس خودشان را دارند.

## تذکر

این برنامه ساختهٔ STMicroelectronics یا Puya نیست و به آن‌ها وابسته نیست. لودرهای فلش و مشخصات قطعه‌ها
از CMSIS pack ِ خود Puya است. دسترسی به ST-LINK با [pyOCD](https://pyocd.io) (Apache 2.0) و پنجره با
Qt for Python (LGPL v3) است.

</div>

---

## Full device list — فهرست کامل قطعه‌ها

<details>
<summary>116 devices / ۱۱۶ قطعه</summary>

**PY32F0**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32F001Cx4 | Cortex-M0+ | 16 KB | 2 KB |
| PY32F002Ax5 | Cortex-M0+ | 20 KB | 3 KB |
| PY32F002Bx5 | Cortex-M0+ | 24 KB | 3 KB |
| PY32F002Cx5 | Cortex-M0+ | 24 KB | 3 KB |
| PY32F002Cx6 | Cortex-M0+ | 32 KB | 3 KB |
| PY32F002Xx2 | Cortex-M0+ | 8 KB | 3 KB |
| PY32F002Xx4 | Cortex-M0+ | 16 KB | 3 KB |
| PY32F002Xx5 | Cortex-M0+ | 24 KB | 3 KB |
| PY32F002Zx4 | Cortex-M0+ | 16 KB | 3 KB |
| PY32F003x4 | Cortex-M0+ | 16 KB | 2 KB |
| PY32F003x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F003x7 | Cortex-M0+ | 48 KB | 6 KB |
| PY32F003x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F005x6 | Cortex-M0+ | 32 KB | 3 KB |
| PY32F006x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F006x8_PE | Cortex-M0+ | 64 KB | 8 KB |
| PY32F020Bx6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F021x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F030x4 | Cortex-M0+ | 16 KB | 2 KB |
| PY32F030x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F030x7 | Cortex-M0+ | 48 KB | 6 KB |
| PY32F030x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F030x8_PE | Cortex-M0+ | 64 KB | 8 KB |
| PY32F031x4 | Cortex-M0+ | 16 KB | 2 KB |
| PY32F031x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F031x7 | Cortex-M0+ | 48 KB | 6 KB |
| PY32F031x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F032x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F032x8_PE | Cortex-M0+ | 64 KB | 8 KB |
| PY32F033x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F040Cx6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F040Cx8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F040Cx9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F040CxB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F040EPxB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F040Ex6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F040Ex8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F040Ex9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F040ExB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F040x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F040x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F040x9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F040xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F071Cx6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F071Cx8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F071Cx9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F071CxB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F071Ex6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F071Ex8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F071Ex9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F071ExB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F071x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F071x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F071x9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F071xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F072Cx6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F072Cx8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F072Cx9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F072CxB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F072Ex6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F072Ex8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F072Ex9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F072ExB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F072x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32F072x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32F072x9 | Cortex-M0+ | 96 KB | 12 KB |
| PY32F072xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F090xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32F090xC | Cortex-M0+ | 256 KB | 32 KB |
| PY32F092xC | Cortex-M0+ | 256 KB | 32 KB |

**PY32F4**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32F403xB | Cortex-M4 | 128 KB | 64 KB |
| PY32F403xC | Cortex-M4 | 256 KB | 64 KB |
| PY32F403xD | Cortex-M4 | 384 KB | 64 KB |
| PY32F405xE | Cortex-M4 | 512 KB | 144 KB |
| PY32F410x8 | Cortex-M4 | 64 KB | 8 KB |
| PY32F410xB | Cortex-M4 | 128 KB | 16 KB |
| PY32F415xB | Cortex-M4 | 128 KB | 24 KB |
| PY32F415xC | Cortex-M4 | 256 KB | 48 KB |
| PY32F420xB | Cortex-M4 | 128 KB | 24 KB |
| PY32F420xC | Cortex-M4 | 256 KB | 48 KB |
| PY32F426xC | Cortex-M4 | 256 KB | 48 KB |
| PY32F430xC | Cortex-M33 | 256 KB | 48 KB |

**PY32F5**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32F5310xG | Cortex-M52 | 960 KB | 640 KB |
| PY32F537xxG | Cortex-M52 | 960 KB | 640 KB |
| PY32F539xxG | Cortex-M52 | 960 KB | 640 KB |
| PY32F539xxL | Cortex-M52 | 960 KB | 640 KB |
| PY32F539xxM | Cortex-M52 | 960 KB | 640 KB |

**PY32E4**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32E407xC | Cortex-M4 | 256 KB | 144 KB |
| PY32E407xD | Cortex-M4 | 384 KB | 144 KB |
| PY32E407xE | Cortex-M4 | 512 KB | 144 KB |

**PY32L0**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32L020x5 | Cortex-M0+ | 24 KB | 3 KB |
| PY32L090xB | Cortex-M0+ | 128 KB | 32 KB |
| PY32L090xC | Cortex-M0+ | 256 KB | 32 KB |

**PY32M / MD**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32M010x5 | Cortex-M0+ | 24 KB | 3 KB |
| PY32M020x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32M030x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32M031x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32M070CxB | Cortex-M0+ | 128 KB | 16 KB |
| PY32M070xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32MD310x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD320x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD410x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD420x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD430x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD530x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD540x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD550x8 | Cortex-M0+ | 64 KB | 8 KB |
| PY32MD730xB | Cortex-M0+ | 128 KB | 16 KB |

**PY32T0**

| Device | Core | Flash | SRAM |
|---|---|---|---|
| PY32T020Bx4 | Cortex-M0+ | 16 KB | 2 KB |
| PY32T020Bx5 | Cortex-M0+ | 20 KB | 2 KB |
| PY32T020Bx6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32T020x5 | Cortex-M0+ | 20 KB | 2 KB |
| PY32T020x6 | Cortex-M0+ | 32 KB | 4 KB |
| PY32T090xB | Cortex-M0+ | 128 KB | 16 KB |
| PY32T090xC | Cortex-M0+ | 256 KB | 32 KB |
| PY32T092xC | Cortex-M0+ | 256 KB | 32 KB |
</details>
