# Dual-OS AMP on ESP32-S3: Linux + second OS on one core, talk via telnet/ssh?

Requested: run NuttX on one Xtensa LX7 core and MCUlinux on the other, and
let them talk to each other (telnet, ssh, loopback, tunnel, "something like
that"). Research + what is implemented here, on the always-latest kernel
(7.3.7 today; see "latest kernel always" below).

## Short answer

- **Dual-OS AMP on ESP32-S3: possible in principle, and partly real here.**
  ESP32-S3 has TWO Xtensa LX7 cores + a ULP-RISC-V coprocessor; the chip has
  a hardware IPC block; address mapping is symmetric; no cache-coherent SMP
  is assumed. **MCUlinux already runs a dual-OS split** (see below). A
  *NuttX-on-one-core + Linux-on-the-other* variant is NOT a config flag in
  this repo, NOT a shipped/supported combination, and can NOT be built or
  verified in this session; it is a multi-week custom port.
- **It is NOT "one core runs NuttX + Linux and both telnet/ssh into each
  other" out of the box.** Telnet/SSH are just TCP apps; you first need a
  **working core-to-core network link**. Here the core-to-core transport is
  a **shared-memory protocol**, not loopback or a tunnel.
- **What is implemented + verified here:** `CONFIG_TUN=y` on the MCUlinux
  kernel (a `tun0` tunnel interface can be created), on top of the existing
  core-to-core link; and the existing dual-OS split + `esp32-ipc`. Telnet
  (and `telnetd`) are already in busybox; **SSH is not on the Linux side.**

## Hardware reality (ESP32-S3)

- Two cores: **PRO_CPU (core 0)** + **APP_CPU (core 1)**, Xtensa LX7, up to
  240 MHz each; "the two CPUs are interchangeable" (NuttX docs); symmetric
  memory map; shared on-chip SRAM + external PSRAM; **hardware IPC** block;
  no hardware cache coherency between cores (software synchronization).
  Plus **ULP-RISC-V** (RV32IMC, low-power, no full OS, tiny 8 KiB, RTC
  peripherals only) - see `docs/ESP32S3-CORES-RESEARCH.md`.
- Two "full OSes on two cores" = **AMP** (each core its own OS + memory
  partition; shared regions reserved; cooperative driver ownership), not
  SMP. (The repo's own `docs/ESP32S3-CORES-RESEARCH.md` reaches the same
  conclusion for Linux.)

## What this repo already has (dual-OS, core-to-core, NOT NuttX)

From `docs/ESP32S3-CORES-RESEARCH.md`, `patches/linux-esp32/0003-esp32-ipc.patch`,
`patches/linux-esp32/0009-esp32-wifi-shmem.patch`, `scripts/build-bootloader.sh`,
`patches/esp-hosted/*`, `mculinux/build/esp-hosted/esp_hosted_ng`:

```
Core 0 (Xtensa LX7)   ESP-IDF network_adapter    <- NOT NuttX
                      FreeRTOS (ESP-IDF v6.0); WiFi radio; WPA; IP
                      build-bootloader.sh -> espressif/idf -> network_adapter.bin
                      (esp-hosted esp_hosted_ng + patches/esp-hosted/)
Core 1 (Xtensa LX7)   Linux (MCUlinux)
                      eth0 (esp32-wifi-shmem), userspace; TCP/IP here
```

**So dual-OS already exists here - just the second OS is ESP-IDF + FreeRTOS,
not NuttX.** `CONFIG_SMP` is not set; Linux uses one core. The core-to-core
transport is **not** loopback or a tunnel:

- `esp32-ipc` (`0003`): two shared-memory ring queues (read/write) +
  a memory-mapped IRQ register (`ESP32_IPC_IRQ_FROM_FW_REG` /
  `_TO_FW_REG`, e.g. `writel(1, regs + ...)`), spinlocked producer/consumer,
  4 client slots. Registered rx callbacks + `rx_batch_done`.
- `esp32-wifi-shmem` (`0009`): an Ethernet netdev (`eth0`) on IPC slot 1
  carrying ESP-hosted payload frames between cores; Core 0 owns the radio.
- Flash-rendezvous interop: `patches/esp-hosted/idf-v6.0-flash-skip.patch`
  restores `g_spi_flash_skip_ipc`, because ESP-IDF spi_flash otherwise spins
  waiting on the OTHER CPU, which is running Linux instead of FreeRTOS.
  The clearest sign of how deeply "core0 runs FreeRTOS" is baked in.

**WiFi IPC round trip is exercised in QEMU** (`test-qemu.sh` runs
`wificfg mac`, which does Linux -> shmem IPC -> core0 firmware -> response;
answer checked, MAC all-zero in QEMU). But QEMU `-M esp32s3` models **no
WiFi radio**, no `esp32-wifi`, no USB peripheral; `eth0` link/WiFi itself
is not verifiable in QEMU. Core-to-core TCP between two shells therefore
needs **real hardware** to confirm.

## Could NuttX replace ESP-IDF on the second core? (research; not implemented)

NuttX (Apache) **does** support ESP32-S3 (Xtensa LX7; `PRO_CPU`/`APP_CPU`;
`esp32s3-devkit`, etc.; bare-metal `xtensa-esp32s3-elf` toolchain - which
is NOT this repo's `xtensa-esp32s3-linux-muslfdpic` Linux toolchain;
esptool flashing). NuttX is "very Unix-like" (`nsh` shell, `/bin`, mount,
`ifconfig`, etc.). NuttX **SMP** can put both cores in NuttX; but putting
NuttX on **one** core + Linux on the other (AMP) needs core partitioning
and a matching IPC, which this repo does not provide for NuttX.

**SSH/telnet in NuttX - yes, NuttX-side.** NuttX ships:
- **dropbear SSH server** `CONFIG_NETUTILS_DROPBEAR=y`, TCP port 22,
  ECDSA host key + `/data/passwd`, `nsh> useradd`, `ifconfig`, SSH login;
- **telnetd** `CONFIG_NETUTILS_TELNETD=y` + `CONFIG_NSH_TELNETD_PORT=23`
  (+ `CONFIG_NSH_TELNET`, `CONFIG_NETDEV_TELNET`), `nsh> telnetd &`;
- a **telnet client** (`telnetc`/`telnet`); **`CONFIG_NET_TUN=y`** (TUN);
  `CONFIG_NET_LOOPBACK`; **`CONFIG_NET_SLIP`**; and **RPMsg/OpenAMP**.

**Core-to-core comms in NuttX - RPMsg/RPTUN/OpenAMP.** NuttX has **RPMsg**
(`Remote Processor Messaging`) for AMP ("enables cores running different
OSes (Linux, RTOS) to exchange data"; virtio shared memory; VirtIO vrings),
**RPTUN** (RPMsg/RemoteProc bridge; `rptun_initialize`, `remoteproc_ops`,
`image_store_ops`), a **rpmsg serial driver to reach `nsh` on a remote
core**, and **`usrsock_rpmsg`** (proxy userspace socket calls over RPMsg).
**BUT** interop requires both sides to speak the SAME RPMsg protocol; this
repo's Linux core speaks its **own custom `esp32-ipc` + esp-hosted shmem
protocol**, not Linux `rpmsg`/`remoteproc`, and not NuttX RPTUN. And Linux
`rpmsg` would itself need a `remoteproc` driver on this Xtensa tree.

**Can NuttX-core0 + Linux-core1 telnet/ssh each other?** Conceptually yes,
IF: (1) NuttX runs on core0 with a reserved memory partition + no shared
drivers; (2) a core-to-core **IP link** exists between them - either NuttX
porting the SAME `esp32-ipc` + esp-hosted protocol this repo's Linux uses,
or a new core-to-core Ethernet/serial driver + IP-over-it on both sides
(SLIP/TUN/RPMsg); (3) both sides run a TCP stack + **telnetd/sshd** +
client; (4) WiFi on core0 is either dropped or reproduced under NuttX.
**No shipped integration; not verifiable in QEMU; not implemented here.**

### Realistic implementable ordering (research, not done in-session)

1. **Prove NuttX standalone on ESP32-S3** first (build `esp32s3-devkit` with
   `nsh`; run in Espressif QEMU if supported; `telnetd`/dropbear need a
   network interface + persistent FS + clock; SSH needs reachable TCP +
   writable hostkey/passwd). Single OS per whole chip, not AMP.
2. **Then** AMP partition + IPC. Fastest honest path on THIS hardware+repo:
   keep core1 = Linux, put NuttX on core0, **port the existing
   `esp32-ipc` + esp-hosted shmem protocol to NuttX core0** so Linux
   `eth0` still works unchanged (replacing the ESP-IDF network_adapter),
   reserving shared memory; re-derive `idf-v6.0-flash-skip`-style flash
   coordination; or add a separate core-to-core link.
3. **Then** core-to-core TCP/IP + `telnetd`/dropbear on both + `tun0`;
   validate **on real hardware** (QEMU can't model WiFi/USB here).

## What IS implemented + verified in THIS change

- **`CONFIG_TUN=y`** added to `mculinux/patches/linux-esp32/fragment.config`
  (unconditional, not "not set"). Kernel `tun: Universal TUN/TAP device
  driver, 1.6` loads; `/dev/net/tun` (`c 10 200`); **`tunctl -t tun0` ->
  `Set 'tun0' persistent and owned by uid 0`; `tun0` appears in
  `/proc/net/dev`.** Verified in QEMU `-M esp32s3` on **latest stable
  kernel 7.3.7** with the full ESP32-S3 patch set. (`ip link show tun0`
  can't list it because `CONFIG_SYSFS=n`; use `/proc/net/dev`. busybox
  `ip tuntap` isn't wired, `CONFIG_IPTUNNEL` is; **`tunctl` applet
  (`CONFIG_TUNCTL=y`) works**.)
- **Latest kernel always.** `scripts/build-kernel.sh` defaults
  `KERNEL_VERSION=latest` -> `scripts/latest-stable.sh` -> kernel.org
  (currently **7.3.7**); never pin a known-good version; CI `full` +
  release always rebuild latest + latest busybox + strict patches.
  (kernel.org itself moved 7.3.1 -> 7.3.4 -> 7.3.7 during this session;
  my change does not pin any version.)
- **telnet/telnetd already in busybox** (`CONFIG_TELNET=y`,
  `CONFIG_TELNETD=y`); **SSH is not** on the MCUlinux Linux side (would
  need dropbear/sshd, or SSH on NuttX core0). 

## Honest scope / caveats

- This verifies **kernel `CONFIG_TUN` + `tun0` creation**, NOT end-to-end
  core-to-core telnet/ssh. Nothing here is verified on real silicon; QEMU
  cannot model ESP32-S3 WiFi/USB, and core0 is only exercised by the
  existing IPC test. The NuttX AMP + SSH design is **research, not a
  working build** in this repo; "NuttX + SSH" facts are from NuttX docs,
  not tested here. No claim that loopback alone gives core-to-core comms
  (loopback is per-core!); core-to-core needs a shared link.
- No token is used or stored; CI token is repo-local.
