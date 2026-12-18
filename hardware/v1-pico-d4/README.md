# GutDiver v1 — ESP32-PICO-D4

First built version of the GutDiver watch board (designed in KiCad 5.1.5, 2020).

## Main parts

| Function | Part |
|---|---|
| MCU / radio | ESP32-PICO-D4 (Wi-Fi + Bluetooth SiP) |
| Depth / temperature | TE MS5803-14BA pressure sensor |
| Buttons | 4 × Allegro A1301 analog Hall sensors (magnet in the glove, no case penetrations) |
| Real-time clock | NXP PCF8563T with 32.768 kHz crystal and 12 mm backup cell |
| Charging | TP4054 linear Li-ion charger (USB 5 V) |
| Battery protection | XB5353A |
| 3.3 V regulator | ME6217C33 LDO |
| USB / programming | CP2102N USB-UART with auto-reset/boot transistors |
| Haptics | Vibration motor driven by a transistor |

Board: 4 layers, 1.0 mm thick.

## Files

- `GutDiverBoard.kicad_pro / .sch / .kicad_pcb` — KiCad project (legacy KiCad 5 schematic format).
- `GutDiverBoard-cache.lib`, `GutDiverBoard-rescue.*` — symbol cache/rescue libraries, so the schematic opens
  without the author's private libraries. Footprints are embedded in the board file.
- `fab/GutDiverBoard-gerbers.zip`, `fab/gerbers/` — Gerber and drill files as ordered.
- `fab/assembly/` — BOM and component placement (CPL) files for assembly.
- `fab/3d/GutDiverBoard.step` — 3D model of the assembled board.
