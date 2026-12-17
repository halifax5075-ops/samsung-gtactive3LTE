# SM-T577U Bell LTE bring-up: revision 5 evidence

Status (2026-12-17): **hardware identification and stock device-tree comparison only. No SM-T577U Linux boot, DTB validation on-device, restore test, or flash test has been performed.** This document records the Bell SM-T577U evidence gathered so far. It is not a boot or flashing guide.

## Device identity and evidence boundary

- Target: Samsung Galaxy Tab Active3 LTE, **SM-T577U (Bell / USA OPEN)**.
- The owner's device inspection reported SoC model `MT6789`? **Do not use this value as the tablet SoC.** The stock firmware DTB and overlay identify the board as **Exynos 9810**. Confirm the live device properties independently before using any build target.
- The selected stock DTBO entry is revision 5 (`dtbo-hw_rev = <0x05>`, `dtbo-hw_rev_end = <0x05>`).
- The revision-5 overlay identifies the board with compatible string `samsung,GTACTIVE3 USA OPEN 04` and `samsung,EXYNOS9810`.
- The stock AP package inspected was `AP_T577UVLSFEYI1_QB101915557_REV03_user_low_ship_meta_OS13.tar.md5`. Firmware binaries, extracted DTBs/DTBOs, and device dumps are intentionally not committed to this public repository.

Evidence came from the owner's local extraction and decompilation of the Bell AP package, the stock DTBO table, revision-5 overlay, and merged stock base-plus-overlay DTS. It is not a substitute for a fresh live-device inventory.

## Revision-5 hardware observed in the Bell stock tree

| Subsystem | Stock-tree evidence | Bring-up implication |
| --- | --- | --- |
| SoC / board | Exynos9810 compatible; Bell/USA OPEN board string | Use an Exynos9810 kernel baseline, but keep the T577U board identity distinct from T570 and T575. |
| Touchscreen | Himax `HX83102E` node on SPI | Do not assume inherited T570/T575 pinctrl, IRQ, reset, firmware path, or SPI timing is correct without comparing the full T577U node. |
| Audio codec | Realtek `RT5665` | Codec presence does not establish working audio routing or power sequencing. |
| Speaker amplifier | Richtek `RT5510` at I2C address `0x34` in the merged revision-5 tree | This is materially different from the T575 revision-5 TAS2562 configuration. Do not copy the T575 TAS2562 node or its audio prototype. Keep sound disabled until the T577U DAI, supplies, GPIOs, and machine routing are verified. |
| Grip / sensors | A96T3X6 primary sensor and Wi-Fi grip-sensor compatible `a96t3x6_wifi`; firmware names include `a96t365_main_gtactive3.bin` and `a96t365_wifi_gtactive3.bin` | Treat sensor wiring, firmware availability, and calibration as unverified. Do not add vendor firmware blobs to Git. |
| Cellular modem | Samsung `exynos,modem_if` node | Presence in Android DT does not prove a Linux modem driver or modem boot sequence is usable. Defer cellular bring-up. |
| Modem memory | `0xf0000000` region of size `0x09200000` | Preserve as a reserved carveout in any diagnostic DT until ownership and live memory map are independently reconciled. |
| CP logging memory | `0xf9200000` region of size `0x02000000` | Preserve; do not allocate Linux memory over this region. |
| Bootloader framebuffer | Stock merged tree contains `bootloader_fb`; the project comparison identified framebuffer base `0xca000000` | Keep framebuffer handover conservative; reservation size and actual scanout ownership need a complete stock-node review. |

## Critical distinction from SM-T575

The existing `port/sm-t575-bringup` branch describes **SM-T575**, not this Bell SM-T577U. In particular, its revision-5 audio evidence is TI TAS2562 at I2C `0x4c`, with RT5510 disabled. The Bell SM-T577U revision-5 merged stock tree instead contains RT5510 at `0x34`. These board variants must not share an assumed amplifier topology.

The T575 DTS is useful as a source of build workflow and safety-audit patterns only. Its board DTS, audio nodes, GPIO assignments, regulator assumptions, wireless configuration, and memory reservations must not be copied into a T577U DT without direct T577U evidence.

## Current development boundary

1. Keep the T577U work on its own branch and use a distinct board DTS identity, for example `samsung,gtactive3-t577u`; do not relabel the T575 DTS.
2. First produce a read-only, model-specific inventory and reconcile the complete merged Bell stock tree with the proposed Linux DTS. Record the source and confidence for every fixed memory reservation and peripheral.
3. Keep uncertain peripherals disabled. In particular, do not enable RT5510 audio, touchscreen, grip sensors, modem, Wi-Fi/BT, display takeover, or camera based only on compatible strings.
4. Do not infer DRAM availability, S-Boot load addresses, kernel/initramfs placement, boot-image format, signing requirements, partition layout, or a safe restore procedure from the T575 project.
5. Do not run the inherited SM-T570 installer, do not reuse T570/T575 images, and do not flash or wipe any partition as part of this bring-up.
6. Keep stock firmware, DTBs/DTBOs, partition dumps, device identifiers, calibration data, and proprietary firmware outside this public repository.

**RESTORE / BOOT / FLASH GATE: BLOCKED.** This branch currently contains research documentation, not a validated T577U device tree or a bootable image.
