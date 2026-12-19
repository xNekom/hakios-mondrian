# mondrian: Redmi K60 / POCO F5 Pro

| | |
| --- | --- |
| Device | Xiaomi 23013PC75G, Redmi K60 / POCO F5 Pro |
| SoC | Qualcomm Snapdragon 8+ Gen 1 (SM8475, cape); `soc.dtsi` |
| State | 2026-12-19: package, kernel, images and UEFI image built and validated offline; `fastboot boot` on this ABL resets to the active slot (Android), so the RAM route does not start. |

Nothing here writes to the phone's storage. The image is started with `fastboot boot`, runs from
RAM, and a reboot brings Android back. It needs an unlocked bootloader.

**Blocked on the bootloader (2026-12-19):** `fastboot boot` returns `OKAY`, then the phone resets
into the active slot (`b`, Android) about ten seconds later; `ro.boot.bootreason` is `bootloader`
and `pstore` is empty. This matches ios-mondrian's measured note (`docs/ANDROID_CAPTURE.md`,
`docs/DEVICE_MAP.md`): this ABL ignores `fastboot boot`. Running the image needs a `boot_<slot>`
write after a backup, which is not done without explicit approval.

## State

| What | Feature / boot argument | State |
| --- | --- | --- |
| Boot to the loader | none | image built and validated; `fastboot boot` resets to Android on this ABL |
| Boot to the kernel log | none | kernel built with cctools `ld64`; not started on the phone |
| Boot to the home screen | none | not yet |
| Touch | `touch-goodix` / `touchscreen=1` | off: the GENI FIFO is disabled on this unit, so the driver needs the bit-banged path |
| Buttons | `buttons-pmic` / `buttons=1` | off until the first boot |
| CPU frequency | `cpufreq-epss` / `cpufreq=1` | off until the first boot |
| Brightness | `backlight { }` / `backlight=` | off until the first boot |
| Temperature | `thermal { }` / `thermal=` | off until the first boot |
| GPU | Adreno 730; `adreno { }` | not described yet (the kernel's `gpu-a660` is the A6xx line) |
| Sound, camera, Wi-Fi, haptics | | not described yet |

`tools/boards.py status mondrian` lists every feature and what it still needs.

## Where the values come from

- Board and SoC addresses: the phone's live device tree, read with root from Android 17
  (`/sys/firmware/fdt`), build `24B119`; the panel is `qcom,mdss_dsi_m11a_42_02_0a_dsc_cmd`,
  1440x3200, and ABL leaves its framebuffer at `0xb8000000`.
- Clock offsets in `soc.dtsi`: Linux's `gcc-sm8450.c` (`gcc_disp_ahb_clk`, `0x37004`) and
  `dispcc-sm8450.c` (`mdss_gdsc` at `0x9000`, `disp_cc_mdss_ahb_clk` at `0x80a4`).
- CPU frequency: `qcom,cpufreq-epss` at `0x17d91000`, three groups of 4/3/1 cores at `0x1000` apart.
- Interrupts: GICv3 distributor `0x17100000`, redistributors `0x17180000`.
- `platform { io-base = <0x00400000>; io-size = <0x3FC00000>; }`: the 7-series window the other
  Qualcomm ports use; it covers this SoC's peripherals.

## What a boot needs besides this package

The loader is Darwin OpenCore's OpenDuet route (`xnu-uefi`), not a Mu-Silicium port: OpenDuet and
the loader are packed into one `fastboot boot` image, with the payload at `0xB0000000`
(`0xF0000000` is not free RAM on this phone). The kernel is `hackios-xnu-kernel`'s, built with this
package in `arch/arm64/boot/dts/`. Firmware (GPU, Wi-Fi, sound, touch) is read from the phone and is
never committed.

## Notes

- Android lives on slot `b`; slot `a` carries the iOS 16 shim. A boot that fails enough times falls
  back to `boot_b`.
- Build results 2026-12-19 (host recipe in `docs/build-host.md`): kernel 19,268,824 bytes linked with
  theos' `ld64` (LLVM's `ld64.lld` links but is not laid out for booting), iOS 27.2 (24B119) unpacked
  with the iPhone 12,1 identity, `root26-darwin.apfs` 42 MB, `system27-ram.apfs` 4.26 GB, phone
  firmware selected from the dump (`goodix_firmware_m11a.bin`, `adsp.*`, Wi-Fi, audio) into
  `~/darwin_kernel/kernel/firmware/mondrian/`.
- To boot without `fastboot boot` the only route is writing a boot slot after backing it up:
  `boot_a` is slot `a` (the iOS 16 shim) and `boot_b` is Android's kernel; nothing has been flashed.
- `0xF0000000` is outside this phone's RAM (the free windows start at `0x80000000`, `0xf4600000`
  and `0x840000000`), so both OpenDuet's `PayloadBase` and the loader's `PAYLOAD_BASE` are
  `0xB0000000`.
- The touch controller is a Goodix on QUP4 (serial engine 4), GPIO 16 to 19, interrupt 21, reset 20.
  `msm_geni_serial.con_enabled=0` in Android's command line and the disabled FIFO mean the GENI DMA
  path is not usable; the driver will need the bit-banged path.
- The GPU is an Adreno 730 (GPUCC `0x03d90000`, GMU `0x03d68000`, SMMU `0x03da0000`), not the
  Adreno 660 the `gpu-a660` feature was written for; IFPC is broken on this unit (`wake failed
  ack 0`), so do not copy the A6xx IFPC sequence.
