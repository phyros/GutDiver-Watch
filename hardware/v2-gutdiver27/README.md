# GutDiver v2 — "GutDiver27" (work in progress)

Second-generation board, redesigned around an always-on AMOLED dive screen and a sealed case
(Qi charging, magnetic Hall buttons, no connectors through the case).

**Status:** schematic complete and ERC-clean apart from known pin-type warnings; footprints assigned;
components placed on a Ø38 mm round 4-layer 1.0 mm board. **Not routed yet — do not order.**

## Architecture

| Block | Parts |
|---|---|
| MCU / radio | ESP32-PICO-V3-02 (8 MB flash, 2 MB PSRAM, crystal and RF match inside) + chip antenna |
| Display | AUO 1.2" round AMOLED, 390×390, SPI, Hirose BM28 board-to-board connector; TPS22917 load switch, TLV75518 1.8 V LDO, TXB0108 level shifter |
| Charging / power | BQ51050B Qi receiver/charger → 1S Li-ion → TPS63020 buck-boost → 3V3_SYS |
| Depth / temperature | TE MS5837-30BA on a flex tail in the Qi coil opening (flex connector on this board) |
| Buttons | 4 × TI DRV5032FA Hall switches (TO-92, mounted upright at the rim, sensing face outward) |
| Motion | LSM6DS3TR-C IMU (taps, wrist-raise), QMC5883P magnetometer |
| Time | Epson RX8111CE RTC with backup cell |
| Battery gauge | MAX17048 (optional) |
| Haptics | DRV2605L motor driver |

Schematic sheets: `02_Qi_Battery_Power`, `03_MCU_SiP`, `04_Sensors_UI`, `05_Display`
(root: `GutDiver27.kicad_sch`). Notes on each sheet list the design decisions and open items.

## Open items before fabrication

- Verify the preliminary Hirose BM28 footprint and the display pinout against the panel sample.
- Check the ESP32-PICO-V3-02 footprint (QFN-48 7×7, exposed pad size) against the Espressif package drawing.
- Choose the battery, NTC network (R4/R5) and RTC backup cell (R31).
- Tune the Qi resonant capacitors and the antenna matching (C43/L2/C44) in the real case.
- Confirm the TO-92 (LPG) pin order vs. the branded face for the Hall sensors.
- Route the board and run DRC.

## Libraries

`lib/GutDiver.kicad_sym` and `lib/GutDiver.pretty` hold the project-specific symbols and footprints;
`lib/GS-KiCadLibrary.kicad_sym` contains two symbols copied from the author's private library.
Both are registered in the project `sym-lib-table` / `fp-lib-table` with `${KIPRJMOD}` paths.
