# Size Optimization vs Nugget-Linux / Mackerel-68k: can our build be "that good"?

Research (Dec 2026) sparked by two references and a request to make the
MCUlinux build as small as Colin Maykish's 68008 Linux:

- https://github.com/ActionRetro/nugget-linux - mainline Linux 7.3.5 on a
  stock Macintosh Plus (68000, no MMU, **4 MB RAM minimum**), minimal
  BusyBox shell + Nano-X desktop, booting from floppies. Built in Docker
  (m68k uClinux + uClibc-ng + elf2flt + crosstool-NG).
- https://hackaday.com/2026/06/19/running-modern-linux-on-a-68008/ -
  Mackerel-68k: mainline Linux 7.1-rc6 on a homebrew 68008 @14MHz,
  **3.5 MB RAM**, NOMMU, minimal BusyBox. Technique summary from the author:
  "Step 1, remove everything from the kernel config you think you can live
  without. Step 2, keep removing stuff... tiny ROMfs baked into the kernel
  image and all code executing in place (not copying into RAM first)...
  boots into BusyBox with a few hundred KB of RAM to spare."

**Note on the numbers.** Neither source actually reports "650 kB used /
1.2 MiB total." Nugget targets a 4 MB Mac Plus; Mackerel-08 a 3.5 MB
68008 board with ~1 MB CPU address space and "a few hundred KB to spare."
The claim "modern Linux in 1.2 MiB total RAM" does not match what the
references measure. The transferable part is the **discipline**, not the
number, and this document separates the two.

## Short answer

**Partly.** We already run that playbook (see below); we cannot reach
"1.2 MiB total" because the hardware floor is different, and because
this build ships features the 68k projects drop. But on kernel 7.3.4
with WiFi + USB + MTD + networking, we measured and applied a real
additional diet, verified to boot in QEMU. One remaining structural
lever (DCE) is worth ~450 KB of flash but is **not** currently bootable
on Xtensa; that work is documented below as an open fix, matching this
repo's own prior finding.

## Why we cannot be "1.2 MiB total" like a 68008

- **Hardware floor.** ESP32-S3 has 512 KB internal SRAM + external
  PSRAM; our smallest target (r8n8) is **8 MB PSRAM** + 8 MB flash. A
  68008 board is 1 MB CPU-addressable total. Our runtime baseline is
  MemTotal ~7.9 MB, not ~1.2 MiB.
- **Architecture.** Xtensa LX7 (windowed ABI here; `KERNEL_ABI_CALL0` /
  `USER_ABI_CALL0_ONLY`, FDPIC userland, NOMMU) vs 68k. Windowed
  register spilling, per-config feature costs and larger codegen differ;
  absolute byte counts are not portable across the two.
- **Feature set.** MCUlinux main ships WiFi (lean Ethernet over
  ESP-hosted IPC shmem, `CONFIG_ESP32_WIFI_SHMEM`, IPv4 + IPv6) and
  experimental USB host (`CONFIG_USB_DWC2`, HID + storage + SCSI) plus
  MTD + erofs/jffs2 roots + a serial shell. Nugget/Mackerel ship a bare
  shell (Nugget adds a small desktop but no WiFi-over-shmem; the 68008
  "no networking" single-floppy build drops networking to fit).
  CI **requires** `CONFIG_NET`, `CONFIG_INET`, `CONFIG_IPV6`,
  `CONFIG_PACKET`, `CONFIG_NETDEVICES`, `CONFIG_ESP32_WIFI_SHMEM`
  (build-kernel.sh `Verifying load-bearing symbols`). The doc's own
  `E6 NET=n` (-1.06 MB flash / +524 KB RAM) experiment is exactly what
  we **cannot** apply on this line without dropping the WiFi feature.

## What this build already does (Nugget/Mackerel techniques, applied)

Kernel XIP (execute in place from flash; `CONFIG_XIP_KERNEL`,
`CONFIG_KERNEL_LOAD_ADDRESS`, `CONFIG_XIP_DATA_ADDR`); `.text` costs no
RAM. `xipImage` + `CONFIG_XTENSA_VECTORS_SEPARATE`. NOMMU. No modules.
`-mtext-section-literals` (literals stay in flash). `KCFLAGS="-Oz
-fmerge-all-constants"`. `CC_OPTIMIZE_FOR_SIZE`. `tinyconfig` base +
hand-written fragment, `olddefconfig`. No debug info; `KALLSYMS=n`.
Strip `.xt.prop`/`.comment` from the vmlinux file. And the repo's own
E0-E9 diet (`docs/MEMORY-OPTIMIZATION-FINDINGS.md`,
`docs/KERNEL-SIZE-OPTIMIZATION.md`, `docs/OPTIMIZATION-EXPERIMENTS.md`)
on top: `SLUB_TINY`, `SYSFS=n`, `BASE_SMALL`, `LOG_BUF_SHIFT=12`,
`KALLSYMS` off, `MTD_OF_PARTS` off, PTYs off, `VM_EVENT_COUNTERS` off,
`DNOTIFY`/`INOTIFY` off, `FW_LOADER` off, `SECCOMP` off, etc. Userland:
NOMMU BusyBox (lean defconfig + patches), **erofs rootfs with lzma9**
(1.1 MB), flash-based root, jffs2 `/etc`, XIP. And (contrary to a
reading of the docs) **`CONFIG_LD_DEAD_CODE_DATA_ELIMINATION` is
required OFF on this line** - see below.

## Measured baseline (this tree, kernel 7.3.4, main fragment, QEMU r8n16, 8 MB)

Kernel `vmlinux`: text=3,274,297 data=131,660 bss=50,410
(kernel static RAM data+bss = 182,070 B); **xipImage = 3,464,440 B**.
`rootfs.erofs` = 1,179,648 B. vmlinux file 6.67 MB (uncompressed, not
flashed; Xtensa prop sections inflate it).

Runtime (QEMU, one snapshot after boot + userland init; kB):
MemTotal=7908, MemFree=1716, MemAvailable=2356, used(free)=4184,
buff/cache=1840, **Slab=1848 (unreclaimable under SLUB_TINY, no
/proc/slabinfo)**, KernelStack=288, Shmem=0, AnonPages=0.
(Note: kernel sizes RAM from the DT memory node = 8 MB; `-m 16M` on
r16n16 is visible to hardware but not to Linux.)

Total flash picture on an 8 MB image: bootloader + xipImage ~3.46 MB +
rootfs ~1.12 MB + etc.jffs2 + partition table + ESP32 network-adapter
firmware; the kernel `linux` partition on main is ~3.9 MB with ~100 KB+
headroom, and 8 MB total flash caps the fast build.

## Applied change (verified; this branch)

Added to `patches/linux-esp32/fragment.config` (all verified to keep
booting in QEMU on 7.3.4; load-bearing CI symbols unaffected;
`scripts/patchcheck.py` passes):

    # CONFIG_STACKTRACE is not set
    # CONFIG_MAGIC_SYSRQ is not set
    # CONFIG_PRINT_USER_CODE_ON_UNHANDLED_EXCEPTION is not set
    # CONFIG_PRINTK_TIME is not set
    # CONFIG_SCSI_PROC_FS is not set
    # CONFIG_NET_VENDOR_WIZNET is not set
    # CONFIG_IPV6_SIT is not set
    # CONFIG_DEBUG_MISC is not set
    # CONFIG_DEVMEM is not set

Measured on 7.3.4 + main fragment + this diet:
vmlinux text=3,243,273 data=131,016 bss=50,330; **xipImage 3,435,160 B**
(-29,280 B, -0.8%). Runtime Slab 1840 KB / KernelStack 296 KB (noise);
boots clean on QEMU r8n16. The remaining fat after E0-E9 + this is
small because the big wins were already taken.

## Tried and rejected: dead-code-data-elimination (DCE) - measured

Nugget/Mackerel discipline suggests `CONFIG_LD_DEAD_CODE_DATA_ELIMINATION`
+ `-ffunction-sections -fdata-sections --gc-sections`. On Xtensa we
**tested it empirically** on this exact 7.3.4 + WiFi + USB tree:

- `CONFIG_HAVE_LD_DEAD_CODE_DATA_ELIMINATION=y` is present; this
  toolchain's `ld` has no `--icf`, no LTO (`CONFIG_LTO_CLANG` is
  Clang-only; xtensa has no `ARCH_SUPPORTS_LTO`; kbuild doesn't do
  GCC `-flto`) - same conclusion as `docs/KERNEL-SIZE-OPTIMIZATION.md`.
- `CONFIG_LD_DEAD_CODE_DATA_ELIMINATION=y` + off-tree build:
  **flash win is real**: vmlinux text 3,243,273 -> 2,851,971 (-391 KB),
  xipImage 3,435,160 -> 2,990,648 (-444 KB, -12.8%), bss -32 KB;
  **4,295 symbols garbage-collected**.
- **But it does not boot.** Kernel prints `Linux version 7.3.4`, gets
  through SLUB/RCU/NR_IRQS/srcu/clocksource/`sched_clock: 32 bits at
  10MHz...`, then hangs before `Calibrating delay loop`; no UART/login
  (`test-qemu.sh` -> `Kernel booted but no UART/login`). This **exactly
  reproduces the repo's documented E2 result** ("dies after sched_clock,
  before Calibrating delay loop... REVERTED") on a newer kernel.
- Root cause (confirmed): `arch/xtensa/kernel/vmlinux.lds.S` has only 3
  `KEEP()`s (`.xt.prop`, `.xt.insn`, `.xt.lit`). With `--gc-sections`,
  individually-sectioned inputs referenced only via linker-script symbols
  or kernel tables are dropped unless `KEEP()`ed. (m68k's nommu LDS also
  has zero `KEEP()`s; the generic `asm-generic/vmlinux.lds.h` macros it
  *uses* carry many, but Xtensa's XIP block + custom tables are not all
  covered.) `readelf -S` shows no whole named section disappears; the
  loss is individual symbols inside sections.
- **Open fix** (not applied; needs careful testing, as the repo already
  noted): add `KEEP()`s to `arch/xtensa/kernel/vmlinux.lds.S` for the
  kernel tables + init-call + OF-table + per-cpu + `.data..init_*` +
  sched_clock/clockevent sections (mirror `asm-generic/vmlinux.lds.h`
  usage on a DCE-capable arch), rebuild, re-test. Expected ~-450 KB
  flash. `build-kernel.sh` currently **enforces DCE off** (`FAIL: DCE
  (sched_clock hang) is not disabled after merge`), and the `.config`
  ships `# CONFIG_LD_DEAD_CODE_DATA_ELIMINATION is not set`, so nothing
  silently enables it; this remains a tracked open lever
  (`docs/MEMORY-OPTIMIZATION-FINDINGS.md`: "DCE linker fix - ~500K
  flash; add missing KEEP()s ... re-test E2").

## Other levers examined

- **No LTO, no `--icf`.** Toolchain/kernel don't support them (see
  KERNEL-SIZE-OPTIMIZATION.md). `-Oz` already implies `-fipa-icf` and
  disables function/loop/jump/label alignment on this GCC; we verified
  `-fmerge-all-constants` is the one non-default extra.
- **SYSFS=n, NET=n** (E5/E6, -1.16 MB / -1.06 MB + RAM): SYSFS already
  off. `NET=n` can't apply on this WiFi line (CI requires NET*; it is
  also the thing being shipped). The WiFi fragment comment notes
  `CONFIG_ESP32_WIFI_SHMEM` costs ~1.1 MB ("the E6 saving, reversed").
- **USB diet.** The USB block (`CONFIG_USB_DWC2` + HID + storage + SCSI
  + `CONFIG_INPUT`/`CONFIG_HID`, ~150-250 KB+ per the in-tree comment)
  is experimental-on-hardware. It is NOT in the load-bearing CI list,
  so a second `fragment-minimal.config` without USB could build a
  smaller WiFi-only kernel - but it is a feature choice, not pure size,
  and main is not it. (Not applied; build-kernel.sh takes a fragment
  path.)
- **kthread/proc diet** (open lever): ~32 processes at idle; audit
  spawns. Not measured here.
- **BLOCK diet** (open lever): `biovec-max` slab ~262 KB; evaluate
  JFFS2-on-MTD vs erofs-on-mtdblock. Not measured here.
- **`LOG_BUF_SHIFT` 12 -> 11** (E-series had 14->12; doc suggests 13):
  saves a few KB ring; not applied - losing boot log is a debugging
  tradeoff, current 12 is verified with full logs.
- **`GPIO_CDEV` force-off**: currently forced `=y` and CI-required; the
  repo's E1 note says something selects it; not touched.
- **`PROC_FS=n` / `DEVMEM=n`**: `/proc/meminfo` + the measurement
  harness + `free` need `/proc`; `/dev/mem` use not proven on this
  board; we **did** turn `CONFIG_DEVMEM=n` above. `PROC_FS` kept.
- **musl vs uClibc-ng**: MCUlinux already uses musl
  (`xtensa-esp32s3-linux-muslfdpic`), matching Nugget's uClibc-ng
  direction on size; `docs/LIBC-COMPARISON.md` has the prior comparison.
- **XIP userland erofs**: root already executes from flash on NOMMU;
  no additional RAM-resident userspace image.
- **Kernel compression**: not applicable to XIP (kernel is in flash,
  not copied to RAM). Rootfs is already erofs+lzma9.

## Verification

- Local: `KERNEL_VERSION=7.3.4 KSRC=<pristine linux-7.3.4>
  ./scripts/build-kernel.sh` (patched series applies; `PATCHCHECK`
  passes; `CONFIG_LD_DEAD_CODE_DATA_ELIMINATION` stays off; all
  load-bearing symbols verified; builds `xipImage`).
- `scripts/build-image.sh r8n16` + `scripts/test-qemu.sh r8n16 90`:
  boots to shell, `free` + `/proc/meminfo` captured, jffs2 `/etc` +
  `/data`, WiFi IPC round trip + DWC2 probe attempted, GPIO-S3, I2C.
- The DCE=y variant was explicitly tested and does NOT pass QEMU boot
  (evidence above); not merged.
- CI: this branch's push re-runs `.github/workflows/build.yml`
  (fast path) + `docker.yml`; `full` (rebuild latest + rebuild busybox
  + boot-test all devices) is `schedule`/`workflow_dispatch`. See PR.

## Caveats / honest limits

- Every byte number above is measured on **QEMU `-M esp32s3`**, not real
  hardware (USB is never validated on silicon; see `docs/USB-WIFI-STATUS.md`).
- Runtime `free` numbers vary run to run; treat +-100 KB as noise. Our
  applied change reduces **flash**, with no RAM regression measured.
- "650 kB used / 1.2 MiB total" is not reproducible here and is not
  what the two referenced projects report; our realistic floor is
  ~4.2 MB used on an 8 MB part with WiFi + USB + full Linux, vs the
  68k projects' ~a-few-hundred-KB-spare on a no-networking 4 MB shell
  (Mackerel) or Nano-X 4 MB desktop (Nugget). Different arch, different
  features, different hardware; the shared lesson is **config diet +
  XIP**, which we already apply and extend.
