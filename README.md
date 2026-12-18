# GutDiver — open-hardware freediving watch

GutDiver is a wrist-worn freediving computer: it shows depth and dive time, logs dives locally and works
without a phone. This repository contains the electronics (KiCad) for each hardware version.

> **Safety notice:** GutDiver is an experimental project. It is **not** a certified dive instrument and
> must not be relied on as your only source of depth, time or decompression information. Always dive with
> a validated dive computer and within your training. Use these files at your own risk.

## Hardware versions

| Version | Folder | Status | MCU | Highlights |
|---|---|---|---|---|
| v1 | [`hardware/v1-pico-d4`](hardware/v1-pico-d4) | Ordered and built (2020) | ESP32-PICO-D4 | MS5803-14BA depth sensor, 4 analog Hall "buttons", PCF8563 RTC, TP4054 charger, CP2102N USB |
| v2 | [`hardware/v2-gutdiver27`](hardware/v2-gutdiver27) | In design (schematic done, placement in progress, **not routed**) | ESP32-PICO-V3-02 | 1.2" 390×390 AMOLED, Qi wireless charging, MS5837-30BA on a flex tail, 4 Hall switches, IMU + compass, RTC with backup cell, haptics |

Each version folder has its own README with details, open issues and how to open it.

## Repository layout

```
hardware/
  v1-pico-d4/       KiCad 5.1 project + fabrication files (gerbers, BOM, CPL, STEP)
  v2-gutdiver27/    KiCad project (hierarchical) + project libraries in lib/
docs/               Notes and documentation
```

## Tools

- v1: KiCad 5.1 (opens in newer KiCad versions, which will offer to upgrade it).
- v2: KiCad 9/10. All custom symbols and footprints are inside `lib/`; everything else comes from the
  standard KiCad libraries.

## Licence

Hardware design files are released under the **CERN Open Hardware Licence Version 2 – Permissive**
(CERN-OHL-P-2.0). See [LICENSE](LICENSE).
