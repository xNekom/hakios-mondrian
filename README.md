# mondrian: Redmi K60 / POCO F5 Pro

| | |
| --- | --- |
| Device | Xiaomi 23013PC75G, Redmi K60 / POCO F5 Pro |
| SoC | Qualcomm Snapdragon 8+ Gen 1 (SM8475, cape); `soc.dtsi` |
| Route | HakiOS: OpenDuet + `loader.efi` (`xnu-uefi`, branch `feat/mondrian`), kernel (`hackios-xnu-kernel`, branch `opencore`), this device package. Replaces the frozen `UniXNU-mondrian-ios27` line. |
| State | 2026-12-21: boots from a written `boot_a` cold boot (OpenDuet + loader) to iOS 27.2 (24B119) SpringBoard, from RAM or persistently from `darwin`; Metal on the Adreno 730 draws the lock screen and Liquid Glass (glitches under investigation); Android restored on slot `b`. |

The package itself carries no `storage { }` (the unit's GPT entry is added locally, as the redwood
package README says) and no image in this repository writes to the phone's storage. The UEFI image
runs from a `boot_<slot>` write (after a backup) and a cold boot; flashing the backup back restores
Android. Since 2026-12-19 this unit's `darwin` partition (64 GiB) holds the iOS 27 system image and
its data volume.

**Bootloader note (2026-12-19):** this ABL ignores `fastboot boot`: it returns `OKAY`, then resets
into the active slot about ten seconds later (`ro.boot.bootreason = bootloader`, `pstore` empty;
ios-mondrian's `docs/ANDROID_CAPTURE.md` and `docs/DEVICE_MAP.md` measured the same). The working
route is a temporary write to `boot_a` with slot `b` left as Android. The loader's ADB `fastboot`
command puts its own port into fastboot protocol; `fastboot reboot-bootloader` from there writes
the PMK8350 SDAM restart reason (PPID `0x71`, register `0x48`, bits 7:1 = 2 for bootloader) and
the older IMEM word, then resets through PSCI, and ABL's normal fastboot enumerates with its serial
(device-verified 2026-12-19, about five seconds after the reset). Power + Volume Down remains the
fallback when no OS is available to issue that reset.

## Persistent boot on `darwin`

Device-verified 2026-12-19. The unit's `darwin` GPT entry (entry 38 of LUN 0, LBA 44954619..61731834,
type 0FC63DAF-8483-4772-8E79-3D69D8477DE4, unique 20B43D99-1FCE-4987-9DBF-77982B0ABA07) is kept outside
the repository in `firmware/mondrian/darwin.json`; the same values go into a local `storage { }` block
of `board.dts` for the loader and kernel builds. `darwin-write.py write` wrote the 6.94 GB
(1,694,403 blocks) `system27-metal.apfs` at darwin blocks 0..1694402 and verified the sha256 readback;
blocks from 2042368 on were left untouched.

- The data volume is darwin's blocks 3145728..16777215 (13,631,488 blocks, 52 GiB): made by
  `var_apfs=format` on the first boot from the `/etc/var-apfs.tmpl` of `root26-darwin.apfs` (built with
  `MKAPFS=` from apfsprogs, `BOARD=mondrian`, `VAR_BLOCKS=13631488`), then mounted unchanged with
  `var_apfs=1` on later boots, including after a full PSCI reboot (`the data volume: on the flash
  (APFS), as the last boot left it`).
- On this K60 every UFS unit answers CHECK CONDITION / sense 2/04/02 (PowerDown) until woken. OpenDuet
  now does that before probing: NOP OUT, QUERY READ ATTRIBUTE bCurrentPowerMode (IDN 0x02), START STOP
  UNIT with the active power condition (0x10) on WLUN 0xd0, then TEST UNIT READY; 135 GPT partitions
  and 6 units are published. The local OpenDuet patch (UFS wake, static UFS buffers, SDAM restart
  reason, larger console text) is `~/k60-ios27/build/openduet-mondrian-fixes.patch`; the loader in the
  UEFI image is built with `LOADER_CFLAGS="-DPAYLOAD_BASE=0xB0000000ULL"`.
- `ufs_native=1` needs the kernel to map four pages around UEFI's transfer list
  (`hc_uefi_map_size = 4 * PAGE_SIZE`): OpenDuet's command descriptor may be in the 4 KB page just
  after the list, past this kernel's 16 KB page. With it the kernel's own UFS list runs (TEST UNIT
  READY proof in slot 0; 78,366 reads / 1.64 GB, 0 errors, 0 loader writes); without it the same boot
  goes through the loader page (443,029 writes / 5.3 GB and still not at SpringBoard after 8 min).
- Boot: push `flashboot.apfs` (4 MB; resident md0) and a payload carrying `root26-darwin.apfs` as
  ramdisk (md1) to the loader ADB `/ram/`, then `adb shell start` with
  `root_apfs=ufs_darwin var_apfs=1 ufs=2 ufs_write=1 ufs_native=1` plus the usual
  `cpufreq=1 ddr=2 touchscreen=1 buttons=1 backlight=2 thermal=2 adsp=1 gprsound=1 battery=1`.
  SpringBoard opens about 25-40 s after the start from flash, with `MiniIOSurface: opened by
  SpringBoard` and 60 fps (software drawing, `gpu=0 metal=0`).
- The UEFI console text is now twice the old em (`splash_short(&screen) / 18`, 40 px to 80 px on
  1440x3200).
- Android recovery at the end of every test: `adb shell stop`, `adb shell fastboot`,
  `fastboot -s xnuloader reboot-bootloader`, then ABL's fastboot flashes the `boot_a` backup,
  `--set-active=b` and reboots; Android 17 returns on slot `b` (ADB `7e63c267`).

## State

| What | Feature / boot argument | State |
| --- | --- | --- |
| Boot to the loader | none | device-verified: cold boot from `boot_a`; screen and USB ADB (`adb shell info`, `log`) |
| Boot to the kernel log | none | device-verified: kernel log to the loader over ADB |
| Boot to the home screen | `phone_first`, `phone_look` | device-verified 2026-12-19: iOS 27.2 SpringBoard at 60 fps software drawing; `phone_look` starts all 7 cores left to the kernel (the loader keeps one) |
| Persistent boot | `darwin` / `root_apfs=ufs_darwin var_apfs=1 ufs=2 ufs_write=1 ufs_native=1` | device-verified 2026-12-19: root APFS on flash (image id `360D9875-3A76-4E73-BA67-180DD0C8AF19`), 52 GiB data volume on flash (formatted once, mounted unchanged across reboots), native UFS read/write, SpringBoard at 60 fps; restored to Android slot `b` afterwards |
| Display scan | `display-scan` / `fb_scan=1` (default) | feature listed 2026-12-19; the display interface `intf1` at `0xae36000` has live readout counters (frame count `0x1198` at the run's end); tearing was not judged visually. 2026-12-21: the panel timing is switched to 120 Hz on DSI0 (measured 120.9 Hz) and a frame is scanned out through two SSPP pipes (304/304 frames per scanout, 0 underruns); `fb_scanout=1` QSEED scaling flickers and awaits the QSEED3LITE LUTs |
| Touch | `touch-goodix` / `touchscreen=1`, `touch_fw=1` | device-verified 2026-12-20: Goodix GT9916S (`BERLIN` / `9916R` fw 05.80.02.63) reports 14400 x 32000; `ldoc2` at `0x42c00` voted through RPMh, AVDD GPIO71, SE4 clock 19.2 MHz, GENI FIFO disabled so bit-banged SPI on GPIO16-19 (MISO 16, MOSI 17, CLK 18, CS 19); boot option echo ok (8 x 0xAA at `0x10000`), coordinate mode enabled (`0x90/0`, `0x91/0x81`), and a physical drag on the glass produced Goodix finger reports that reached `/dev/darwin-touch` as down/move/up samples (`touch_lat=1`, fresh identity). `touch_fw=1` loads the 223744-byte firmware package (6 sections) and 1488-byte sensor configuration group from `fw/`, ending at patch `9916R` and config id `7d df 0f 64`; a synthetic `rwtouch` run had already exercised the HID injector and edge gestures. 2026-12-21: `touch_rate=480` is accepted by the Goodix driver; confirmation of 480 Hz with a real finger is pending |
| Buttons | `buttons-pmic` / `buttons=1` | `phone_look` 2026-12-19: SPMI arbiter v7 (768 channels) finds the PMK8350 power-on block (channel 407) and PM8350 GPIO6 (channel 434), polls every 16 ms, 0 failed; a physical press is still to be seen |
| CPU frequency | `cpufreq-epss` / `cpufreq=1` | `phone_look` + `cpufreq=1`: groups raise to 1804 / 2496 / 2995 MHz, load governor active |
| DDR votes | `ddr-rpmh` / `ddr=1` | `ddr=1` reads the BCMs (MC0, SH0, ACV, ...) and the RPMh active slots; `ddr=2` with `cpufreq=1` votes 16383 on MC0 (`0x50000`) and SH0 (`0x50004`), device-verified 2026-12-19 |
| Brightness | `backlight { }` / `backlight=` | `backlight=2` device-verified 2026-12-19: DSI controller `0xae94000` version 2.6 on in command mode; DCS brightness 8 to 4095, 2 bytes MSB first; CoreBrightness hooks active. `backlight=1` only looks and reports the display block off with no clock |
| Temperature | `thermal { }` / `thermal=2` | device-verified 2026-12-19: TSENS `0x0c263000`/`0x0c265000` read, floors `<806 960 1000>` MHz; `thermal=2` with `cpufreq=1` started at 46.3 C, climbed to 74.8 C and held the three EPSS groups back row by row (up to 6 of 17, rows 7/10/13), cooled to 55–60 C, and gave rows back as it cooled; `thermal=1` only looks |
| Torch | `torch-pm8350c` / `torch=1`, `torch=2`, `torch=3` | device-verified 2026-12-20: `torch=2 torch_secs=3` found the PM8350C flash LED module on channel 450 (type `0x18`, subtype `0x7`, revision `0x1`, four channels) and its temperature alarm on channel 438 (stage 0), set ITARGET 9 at 12.5 mA steps (125 mA), enabled the module (`0x46 = 0x80`) and channel 0 (`0x4e`), saw interrupt status `0x30` (ramped up) 50 ms later, then turned both off after 3 s and read them back clear; the light's physical visibility is the user's to confirm |
| Audio DSP | `adsp` / `adsp=1` | device-verified 2026-12-19: relocatable firmware at `0x9fd00000` (span `0x3100000`, flag bit 27), TrustZone authenticates and lets it out of reset, DSP UP in about 48 ms; GLINK/IPCRTR/QRTR node 5 answers with services 769, 66, 43, 15, 51 and 24; the DSP stays up; IPCC doorbells arrive (two GLINK, four SMP2P during bring-up) after the pending AOP mailbox mark is cleared |
| Battery | `adsp=1` (PMIC_RTR_ADSP_APPS) | device-verified 2026-12-19: the DSP's battery manager answers capacity 10000 (100.00 %), 4401 mV, 37.1 C, charge 4746000 uAh, learnt full 4746000 uAh, design 5160000 uAh, 23 cycles and USB online (5 V, 1.2 A); `DarwinBattery` is the power source Darwin reads. The DSP reports charge counter (property 15) in mAh: `charge-counter-multiplier = <1000>` |
| GPU | `gpu-a730` / `gpu=1` | device-verified 2026-12-19: steps 1-21 complete on the Adreno 730v3 (`chip 0x07030002`): Cape GPUCC CX/GX on, RPMh rails voted, GMU firmware `a730_gmu.bin` loaded (`FW_INIT_RESULT 0x100`, HFI status `0x1`, power/bw/core/vote/hold tables answered), GX on; CP SMMU bank 0 (SIDs `0/0x400/1/0x401`, ASID 2), `a730_sqe.fw` loaded, CP hardware init and ME_INIT drained, TrustZone PAS13 authenticated the `a730` ZAP shader, canary and fence and indirect buffer ran on the CP (`rptr 25 of 25`, no fault); the kept GPU publishes `DarwinGPU` and the userclient test (`a730_gpu_test`) reads CHIP_ID `0x07030002`, GMEM 2 MiB and MAX_FREQ 900 MHz, submits two checked command buffers then 2500 consecutive submissions across the 128 KiB ring wrap (fences 3..2502, every target word read back), unmap'ed the buffers cleanly while SpringBoard stayed at 60 fps. 2026-12-21: Metal on the Adreno 730 (Arcturus Engine, A7xx path) draws the iOS 27.2 lock screen and Liquid Glass; glitches in the glass clock and icons are under investigation (A730 is `a7xx_gen1`, early-preamble and IR3 shader path), and 120 fps under gestures is still to be verified |
| Speakers | `speaker-aw88261` / `speaker_probe=2` | device-verified 2026-12-19: two Awinic AW88261 at I2C `0x34` and `0x35` answer chip ID `0x2113` on GPIO 56 (data) and 57 (clock); reset/enable GPIO 1 and 3, speaker switch GPIO 52; tertiary TDM on GPIO 121/123/122/124, function `mi2s2` (TLMM function 1). The pair is prepared from the phone's `aw882xx_acf.bin` (Music profile 57 registers each), locks to the DSP's 128-BCK TDM4S frame (`SYSST` `0x0011`, then `0x0311`), follows Darwin's volume and powers down when idle; the bit-banged I2C runs at ~25 kHz with preemption disabled and read/write retries |
| Sound (GPR/AudioReach) | `adsp=1 gprsound=1` (`gprtone=N` test) | device-verified 2026-12-19: the AP opens GLINK channel `adsp_apps` as initiator (16 intents of 512 bytes) and speaks GPR on port `0x2001`; APM reports the SPF ready, opens the TDM sink device graph (`AR_SG_SPEAKER`, instance `0x6051`, four 32-bit slots, mask 3, SD1) and the playback stream graph (`AR_SG_PLAY`, shmem -> PCM decoder -> converter), all status 0; the 8-period 48 kHz 32-bit stereo ring at IOVA `0x10000000` is mapped through apps-SMMU SID `0x1801` (context bank 74, `SCTLR 0x27`) and every `WRITE_DONE` carries status 0 (4800+ periods, ~9.4–10.3 ms apart). `/dev/darwin-audio` writes into a 16-period kernel stage; each period is copied whole into an idle DMA slot just before `ar_write` (at most two in flight), so the DSP never reads a slot the HAL is rewriting (the previous direct overwrite gave robotic/slow audio). Silent HAL writes (peak 0) do not wake the amplifiers, non-zero frames do (peak 5754 seen); the 15 s tone test and a HAL playback write were active on the amplifiers with live sense registers; the physical ear check is still the user's |
| Microphone | `mic-wcd938x` / `mic=3` with `adsp=1` (`mic=4`: `/dev/darwin-mic` for Darwin) | device-verified 2026-12-20: WCD938x TX slave (`0x000d01170223`) enumerated on the VA macro's SoundWire master (`0x33b0000`), codec reset GPIO43, LPI pins 0/1/2/14; codec init, MIC BIAS1, ADC1 normal mode (9.6 MHz) and ADC1 Volume 8, TX macro decimator 1 from `SWR_MIC0`; AudioReach capture graph `CODEC_DMA_SOURCE` (TX_CDC_DMA_TX_3, lpaif type 1, index 4, channel mask 2) -> `PCM_CNV` -> `RD_SHARED_MEM_EP`, SMMU SID `0x1801`, 48 kHz 16-bit mono (50 periods/s, 1920 bytes each). With `gprtone=6` the 1 kHz speaker tone was captured at peak 2078 (room floor peak 76); `mic_adc=0` and `mic_input=0` give exact silence. SoundWire DP1 and master port 1 use sample interval 1, offsets 0/0, lane 1 on a 50 x 16 frame at 9.6 MHz; a mismatched interval (codec 3, master 7) produced a clipped fixed tone. `mic=4` uses the same capture path for Darwin's audio server |
| Bluetooth | `bluetooth-wcn-uart` / `bt=1` (identify), `bt=2` (firmware and Darwin) | device-verified 2026-12-20: QCA6490 over QUPv3_2 SE20 (`0x894000`, wrapper `0x8c0000`, GPIO 76-79 function `qup20`, RTS pulled down, TX pulled up), powered through TLMM GPIO 81 (`BT_EN`), 204 (XO buffer) and GPIO 82 (`SW_CTRL`); GCC votes `0x62010` bits 3/0/2/1/9, root `0x2e618` at 14.7456 MHz and divider 8 (115200 8N1); HCI_Reset answers `04 0e 04 01 03 0c 00`, EDL_PATCH_GETVER reports product `0x13`, patch `0x38e6`, ROM `0x201`, SoC `0x400c1211`. `bt=2` sends the phone's `hpbtfw21.tlv` (602 segments) and `hpnv21.bin` made fit (tag 17 `15 11 -> 15 00`, tag 27 deep sleep off, tag 161 bit 17 clear, tag 2 set to the loader's address), turns logging off, resets; the controller runs the patch (Read Local Version: LMP `0x0c`, Qualcomm `0x001d`, patch `0x5e81`, BD_ADDR from the loader's identity), answers in-band-sleep `0xfd` with `0xfc`, the Darwin service and kernel control open, `BlueTool` sees `kern.darwin.bt_state=2`, `bluetoothd` connects and its `0xfe37`/`0xfe29` become HCI `0x2041`/`0x2042`. No rail votes: voting the six RPMh rails resets the unit |
| Wi-Fi | `wifi=1 wifi_bundle=1 wifi_scan=1` | device-verified 2026-12-20: PCIe0 W1 link Gen2 x1 (`17cb:1103`, subsystem `17cb:0108`, revision `01`) is handed to the prebuilt iOS 16 ath11k bundle; both PCIe streams (SIDs `0x1c00`/`0x1c01`) run through one apps-SMMU context, a 128 MiB arena is mapped at IOVA `0xa1000000`, BAR0 is mapped and bus mastering is enabled; MHI/BHIe downloads `amss20.bin`, QMI reports `chip_id 0x12`, `board_id 0xff`, `soc_id 0x400c1211`, firmware `WLAN.HSP.2.0.c2-00057-...`; `bdwlang.elf` is sent through the API1 `board.bin` fallback, `regdb.bin` and `m3.bin` load, a native control session scans and returns BSS on 2.4 and 5 GHz. `en0` is attached as the wireless link, the station is offered through `darwin_sta_attach()` with 25 channels, and wifid's Apple80211 scan request runs through the bundle and reads the heard BSS. Joining runs through the native control channel with the WPA2 arithmetic of `board/wifi_wpa.c` and `wifi_join=1` asks for the network in `fw/network`; device-verified 2026-12-20: open authentication, association, EAPOL messages 1 and 2, `connect_done` result 0 on 5 GHz, configd's Wi-Fi service configuring `en0`, DHCP IPv4/IPv6, DNS resolution, reachability and an HTTPS status 200; a wrong passphrase is deauthenticated with no keys installed; the bundle archive and vendor firmware are not in the repository |
| Sensors | `slpi=1 sensors=1` | device-verified 2026-12-20: the SLPI image (`slpi.mdt`, 22 segments, 9,012,668 bytes) is loaded by TrustZone (PAS 12) into its 25 MiB reservation at `0x88000000`; its SMP2P/GLINK/QRTR edge comes up with node 9 and eight services, the SSC hub is service 400 at port 12, and the FastRPC stream `0x541` through apps-SMMU context 6 attaches the sensors domain and serves the phone's registry and configurations read-only from `/fw/sensors`. The LSM6DSO accelerometer streams at 52 Hz (samples around 9.8 m/s2) and the STK3BCX light sensor reports 9.8 lux; both reach Darwin's motion state. Magnetometer, proximity, pedometer and pickup were not enumerated in the captured run |
| Haptic | `haptic=1`, `haptic=2`, `haptic=3`, `haptic=5` (`haptic-pm8350b`) | device-verified 2026-12-20: the PM8350B high-voltage haptics block is reached on SPMI channels 0x3f0 (CFG, channel 465), 0x3f1 (PATTERN, 466), 0x3f2 (HBOOST, 400, owned by system 3 and only read) and the PMK8350 `hap_cfg` SDAM 0x09d (428, ours); revisions CFG `0x2`, PTN `0x2`, HBST `0x1`, clamp-at-5V 0. `haptic=3 haptic_ms=300` writes VMAX 3600 mV (`0x48 = 0x48`), sine drive waveform, close-loop brake, auto RC clock and open-loop LRA period 6023 us (`0x5c/0x5d = 0x04b4`), starts DIRECT_PLAY (`0x4c = 0x89`) with force-VREG-ready (`0x68 = 0x1`) and HBST `VREG_EN = 0x80` while no fault is reported, then stops back at `0x4c = 0`; `haptic=5` creates `/dev/darwin-haptic`, calls `DarwinHapticsReady` and maps Darwin's actuator samples to taps and vibrations. Physical feel is the user's to confirm |
| Camera, modem | | not started in this kernel; see the notes below for the live-tree pieces and the first blockers |

`tools/boards.py status mondrian` lists every feature and what it still needs.

## Where the values come from

- Board and SoC addresses: the phone's live device tree, read with root from Android 17
  (`/sys/firmware/fdt`), build `24B119`; the panel is `qcom,mdss_dsi_m11a_42_02_0a_dsc_cmd`,
  1440x3200, and ABL leaves its framebuffer at `0xb8000000`.
- Clock offsets in `soc.dtsi`: Linux's `gcc-sm8450.c` (`gcc_disp_ahb_clk`, `0x37004`) and
  `dispcc-sm8450.c` (`mdss_gdsc` at `0x9000`, `disp_cc_mdss_ahb_clk` at `0x80a4`).
- CPU frequency: `qcom,cpufreq-epss` at `0x17d91000`, three groups of 4/3/1 cores at `0x1000` apart.
- Interrupts: GICv3 distributor `0x17100000`; redistributors at `0x17180000 + 0x40000*k` over 2 MB
  (8 frames, affinity `0x000..0x700`, `LAST` on the last): `soc.dtsi` sets `gic-redist-size = <0x200000>`
  and `gic-redist-stride = <0x40000>` so the loader writes both into the kernel's `/arm-io/gic`.
  Without the stride the kernel assumes `0x20000` and aborts on the second frame.
- USB: the eUSB2 PHY's reference clock is RPMH CXO (`xo_board` 76.8 MHz / 4 = 19.2 MHz on this
  SoC, not `xo_board/2`), enabled through `GCC_EUSB3_0_CLKREF_EN` (`GCC + 0x9c00c`). On a cold
  boot ABL leaves the PHY and the NXP PTN3222 repeater unconfigured: OpenDuet votes RPMh
  (`ldob2` 3072 mV, `smpb10` 1800 mV, `ldob5` 880 mV, `ldoc10` 1200 mV), releases the repeater
  through PM8350C GPIO7 and writes its four overrides on I2C SE5 (`0x4f`), then runs the 56-step
  PHY/clock sequence. `OcUsbLib.py` emits those steps, including the 19.2 MHz PLL values and the
  GCC reference-clock branch.
- `platform { io-base = <0x00400000>; io-size = <0x3FC00000>; }`: the 7-series window the other
  Qualcomm ports use; it covers this SoC's peripherals.

## What a boot needs besides this package

The loader is Darwin OpenCore's OpenDuet route (`xnu-uefi`, branch `feat/mondrian`), not a
Mu-Silicium port: OpenDuet and the loader are packed into one `fastboot boot` image, with the
payload at `0xB0000000` (`0xF0000000` is not free RAM on this phone). The kernel is
`hackios-xnu-kernel`'s (branch `opencore`), built with this package in `arch/arm64/boot/dts/`.
Firmware (GPU, Wi-Fi, sound, touch) is read from the phone and is never committed.

The earlier UniXNU iOS 27 line (`UniXNU-mondrian-ios27`, branch `feat/ios27`) is frozen and
deprecated; its research record is kept there, and its hardware findings carry over here.

## Notes

- Android lives on slot `b`; slot `a` carries the iOS 16 shim. A boot that fails enough times falls
  back to `boot_b`.
- Build results 2026-12-19 (host recipe in `docs/build-host.md`): kernel linked with theos' `ld64`
  (LLVM's `ld64.lld` links but is not laid out for booting), iOS 27.2 (24B119) unpacked
  with the iPhone 12,1 identity, `root26-darwin.apfs` 42 MB, `system27-ram.apfs` 4.26 GB, `system27-metal.apfs` 6.94 GB (1,694,403 blocks, flash), phone
  firmware selected from the dump (`goodix_firmware_m11a.bin`, `adsp.*`, Wi-Fi, audio) into
  `~/darwin_kernel/kernel/firmware/mondrian/`.
- To boot without `fastboot boot` the only route is writing a boot slot after backing it up:
  `boot_a` is slot `a` (the iOS 16 shim) and `boot_b` is Android's kernel; tests temporarily write the
  UEFI image to `boot_a` and restore the backup afterwards. `darwin` is written with
  `darwin-write.py` (system part only; the running kernel owns the data volume).
- The first SpringBoard boot used a loader built before the GICR properties were added, with a local
  fallback in the kernel's `gic_v3_irq.c` (stride `0x40000`, 2 MB when the loader DT has no
  `redistributor-stride`). Rebuild the UEFI image from this package to carry the properties; the
  fallback can then be dropped.
- The PMIC arbiter is v7 and reports 768 channels: the kernel's `bsd/dev/board/spmi.h` needs the v7
  limit of 1024 channels (`ARB_MAX_CHANNELS_V7`, core layout `0x3000`), not the 512 of older parts.
- `0xF0000000` is outside this phone's RAM (the free windows start at `0x80000000`, `0xf4600000`
  and `0x840000000`), so both OpenDuet's `PayloadBase` and the loader's `PAYLOAD_BASE` are
  `0xB0000000`.
- The touch controller is a Goodix GT9916S on QUP4 (serial engine 4, `spi@990000`), GPIO 16 to 19,
  interrupt 21, reset 20, AVDD switched by GPIO 71, I/O supply `ldoc2` (0x42c00 in RPMh). The GENI
  FIFO is disabled, so the driver falls back to bit-banged SPI (data in on GPIO16). Its cape-gcc
  clocks are the wrapper's `m_ahb`/`s_ahb` (CBCR 0x27004 / 0x27008) and SE4 (0x274dc), voted in
  0x62008 with bits 9/8/6/7/14; SE4's rate generator starts at `se-rcg = <0x274e4>`, eight bytes
  after its CBCR, and uses the 19.2 MHz preset. `touchscreen=-1` only reads the state; `touchscreen=1`
  powers it. The driver sends the 0xAA boot-option echo (eight bytes at `0x10000`), enables coordinate
  mode (`0x90/0`, `0x91/0x81`), and on a cold boot or with `touch_fw=1` loads the phone's Goodix
  firmware and configuration from `fw/` before re-probing; it then reads the report block on the
  interrupt line and feeds `/dev/darwin-touch`. The unit has no vendor strap pins (single Goodix),
  so `vendor-pins` is omitted.
- The audio DSP's reserved memory is `0x9fd00000` for `0x3100000` bytes (49 MiB). Its own `adsp.mdt` is
  an ELF32 relocatable image (`QCOM_MDT_RELOCATABLE`, flag bit 27): the kernel loads its segments
  (paddrs `0x86300000..0x89400000`) at the reserved base and lets TrustZone authenticate that range.
  The firmware is in the small image's `fw/adsp.*` (`/darwin/fw/adsp.*` in Darwin). `PMIC_RTR_ADSP_APPS` serves
  the battery manager; the older `apr_audio_svc` channel is not opened on this SoC, whose audio path
  uses GPR (`adsp_apps`). The always-on processor's mailbox doorbell (client 0 signal 0) can be
  left pending in IPCC; clearing it lets the audio DSP's GLINK and SMP2P doorbells surface. The
  link still polls its queues because IPCC keeps one mark per doorbell, not a count.
- The GPR audio path is `drivers/board/sound_gpr.c` with the wire codec in
  `drivers/board/sound_gpr_proto.h` (`gprsound=1`; `gprtone=N` injects a gated 1 kHz tone for N
  seconds): channel `adsp_apps` (ours 5, opened by the AP), APM port 1, PRM port 2 unused (the graph
  clocks the TDM line itself), TDM endpoint four 32-bit slots with the AW88261 pair on SD1 (lane
  mask 2, gpio124), SHMEM instance `0x6001`. GPR replies need intents up to 4096 bytes: the DSP
  advertises 64 x 128-byte intents before the larger ones, so the kernel's GLINK intent table keeps
  128 entries and replaces the smallest idle entry when full. The audio ring is 8 x 480 frames of
  32-bit stereo at IOVA `0x10000000` through apps-SMMU SID `0x1801` (bank 74, ASID `0x1801`); a warm
  reload from the loader finds that bank already enabled with the ASID and reprograms it. Sample
  lanes: `/dev/darwin-audio` hands 16-bit stereo to `sound_gpr.c`, which stores `sample << 16` in a
  kernel stage ring; a period is copied into a free DMA slot only when it is sent (two periods in
  flight, each slot rewritten only after its `WRITE_DONE`), pacing at the measured ~10 ms period.
  The AW88261 I2C is bit-banged at ~25 kHz (`i2c_gpio.h`, half-bit 20 us) inside
  `disable_preemption()` with write/read retries, because the previous faster timing returned
  `0xffff` under SpringBoard's boot load.
- Microphone: the codec is the WCD938x TX slave on the VA macro's SoundWire master (`0x33b0000`,
  clock from TX macro `0x3220000`; VA macro `0x33f0000`, LPI `0x3440000`, slew `0x34da000`;
  reset GPIO43, pins 0/1/2/14). `mic.c` votes LPASS clocks through PRM, brings up the TX/VA macros
  and the SWR v1.7 master (50 rows x 16 columns at 9.6 MHz), enumerates the codec, sets up MIC
  BIAS1 and ADC1 in normal mode, feeds TX decimator 1 from `SWR_MIC0`, and opens a GPR AudioReach
  capture graph (`CODEC_DMA_SOURCE` TX_CDC_DMA_TX_3 with lpaif type 1, index 4, active channel
  mask 2 -> `PCM_CNV` -> `RD_SHARED_MEM_EP`). The data port of codec and master must use the same
  sample interval: 1 with offsets 0/0 and lane 1. With codec si 3 and master si 7 the decimator
  returns a loud fixed clipped tone unrelated to the microphone; `mic=3` with the matched values
  captures a speaker 1 kHz test tone (peak ~2078 at `ADC1 Volume` 8) and exact silence with
  `mic_adc=0` or `mic_input=0`.
- Thermal: `thermal { floor-mhz = <806 960 1000>; }` in `board.dts` enables `board/thermal.c` on the
  two TSENS controllers from `soc.dtsi`; boot with `thermal=2` (with `cpufreq=1`) to actually hold
  the three EPSS groups back above 70.0 C and give rows back below 62.0 C (default `thermal=1` only
  logs). `th_trip=` / `th_clear=` tune it at boot, `sysctl hw.thermal.*` at run time.
- `display-scan` is listed: its `intf1` block at `0xae36000` has live readout counters after a run
  (frame `+0xac`, line `+0xb0`), read with the loader's `peek` once the system is stopped. Do not
  `peek` GCC at `0x10037004` after `stop`: it reset the loader once (it recovered on its own).
- The GPU is an Adreno 730 (GPUCC `0x03d90000`, GMU `0x03d68000`, SMMU `0x03da0000`), described by
  the `gpu-a730` feature and `gpu { }`/`adreno { }` (13 OPPs, chip `0x07030002`, firmware `fw`).
  Device-verified 2026-12-19 with `gpu=1`: steps 1-21 complete, including the Cape GPUCC CX/GX
  sequence, GMU SMMU context (SIDs 5 and 0x405, bank 1, TCR `0x80802020`), GMU firmware load
  (`a730_gmu.bin`, `FW_INIT_RESULT 0x100`, HFI status `0x1`), HFI power tables, GX power-on,
  CP SMMU bank 0 (SIDs `0/0x400/1/0x401`, ASID 2), `a730_sqe.fw`, CP hardware init, ZAP through
  TrustZone PAS 13, the canary/fence write and an indirect buffer on the CP. With `gpu=1` the CP
  stays on and `DarwinGPU` serves the msm DRM user client: `a730_gpu_test` reads CHIP_ID
  `0x07030002`, GMEM 2 MiB and MAX_FREQ 900 MHz, submits two checked GEM command buffers and
  then 2500 consecutive submissions across the 128 KiB ring wrap (fences 3..2502, every target
  word read back), and closes and unmaps the buffers without an SMMU fault. Metal cannot use
  this GPU yet: the Metal plugin (Arcturus Engine) has only the A6xx register and PM4 tables
  (`chip 0x06030500`) and refuses chip `0x07030002` in `chipKnown()`, so SpringBoard continues
  with the software renderer until an A7xx backend exists. IFPC is broken on this unit (`wake
  failed ack 0`), so do not copy the A6xx IFPC sequence. The A730 code is in the kernel
  repository's `drivers/board/adreno7.h` and `drivers/board/a730_cp.h`.
- Peripherals not yet brought up in this kernel, from the live tree and the first probes:
  - Bluetooth: the QCA6490's BT half is the QUP UART at `qcom,qup_uart@894000` (QUPV3_2 SE20,
    wrapper `0x8c0000`, GPIO 76-79 as function 1 `qup20`), not the SLIMbus node (`slim@3340000` is
    the other half of the combo). `bt_qca6490` names BT_EN GPIO81, sw-ctrl GPIO82, WL reset GPIO80
    and XO clock GPIO204; `bt=1` powers and identifies the ROM (feature `bluetooth-wcn-uart`,
    `drivers/board/bt_uart.c`). Do not vote the six RPMh rails on this unit: that resets the phone.
    `bt=2` uses the phone's own `hpbtfw21.tlv` and `hpnv21.bin`, copied into
    `firmware/mondrian/fw/` (never committed) and then into the small image's `/fw`; the patch
    speaks Qualcomm in-band sleep regardless of the NVM, so `bt_uart.c` answers `0xfd` with `0xfc`.
  - Haptic: the phone's motor is the PM8350B high-voltage haptics block (`qcom,hv-haptics`),
    not the I2C AW86927; its CFG/PTN/HBOOST pages are SPMI peripherals `0x3f0`/`0x3f1`/`0x3f2`
    on slave 3 and its boost is commanded through two PMK8350 SDAM bytes (`0x42`, `0xe5`) at
    `0x9d00`, as Android's `hap_cfg_sdam` does. `drivers/board/haptic_hv.c` configures it with
    the phone's values (VMAX 3600 mV, LRA 5882 us scaled for the auto RC clock, sine drive,
    close-loop brake), drives DIRECT_PLAY with LRA auto-resonance for taps and vibrations through
    `/dev/darwin-haptic`, and stops play and the boost at the run's end. `haptic=3 haptic_ms=300`
    starts at register `0x4c = 0x89`, sees HBST `VREG_EN = 0x80` and no fault, and stops at
    `0x4c = 0`; `haptic=5` serves Darwin's Actuator. Physical feel is the user's to confirm.
  - Wi-Fi: QCA6490 on PCIe0. `wifi=1` runs the W1 milestone in `drivers/board/wifi.c`:
    TLMM pins 80/94/95/96/204, RPMh rails (smpe2, smpb11, smpb10, smpc1, smpb12, ldoe7,
    ldoc10, ldob5) plus mx/cx/xo/SN7, GCC GDSC/refgen/PIPE, the live-DT 82-entry PHY table,
    link Gen2 x1, endpoint `17cb:1103` subsystem `17cb:0108` revision `01` (verified
    2026-12-20). With `wifi_bundle=1` the link goes to the prebuilt iOS 16 ath11k bundle
    (`libwifi.a`, outside the repository): the two PCIe streams use apps-SMMU context 6
    (SIDs `0x1c00`/`0x1c01`), a 128 MiB arena is mapped at IOVA `0xa1000000`, BAR0 is mapped
    and bus mastering is enabled; MHI/BHIe downloads `amss20.bin`, QMI reports chip `0x12`,
    board `0xff` and SoC `0x400c1211`, the phone's `bdwlang.elf` is sent through the API1
    `board.bin` fallback, `regdb.bin` and `m3.bin` load, and `wifi_scan=1` drives a native
    control session that returns BSS on 2.4 and 5 GHz. `en0` is attached as the wireless link
    and the station is offered through `darwin_sta_attach()`; wifid's Apple80211 scan request
    runs through the bundle (25 channels, heard BSS returned). Joining is wired through the
    native control channel with the WPA2 arithmetic of `board/wifi_wpa.c` and `wifi_join=1`
    asks for the network in `fw/network`; device-verified 2026-12-20: authentication,
    association, EAPOL messages 1 and 2, `connect_done` result 0 on 5 GHz, configd's Wi-Fi
    service configuring `en0`, DHCP IPv4/IPv6, DNS, reachability and an HTTPS 200 (TLS
    included); a wrong passphrase is deauthenticated with no keys installed.
  - Sensors: the sensors DSP is the SLPI (`slpi=1` in `drivers/board/slpi.c`): its firmware
    `slpi.mdt` and parts (22 segments, 9,012,668 bytes) go into the reserved memory at
    `0x88000000` (25 MiB), TrustZone authenticates it with PAS 12, and it comes up on its own
    SMP2P/GLINK/QRTR edge (IPCC client 4, remote pid 3; node 9, eight services). The SSC hub is
    QMI service 400 at node 9 port 12; its registry and chip configurations, read from the
    phone's `/mnt/vendor/persist/sensors`, `/vendor/etc/sensors` and `/sys/devices/soc0`, are
    served read-only from `/fw/sensors` through the FastRPC listener on apps-SMMU stream `0x541`
    (context 6). Device-verified 2026-12-20 with `slpi=1 sensors=1`: the LSM6DSO accelerometer
    streams at 52 Hz (samples around 9.8 m/s2), the STK3BCX light sensor reports 9.8 lux, and
    both reach Darwin's motion state.
