# ESP32-C3 Wearable Pulse & SpO2 Sensor Board

A compact 2-layer wearable board designed in KiCad. An ESP32-C3 (BLE + Wi-Fi) reads a MAX30102 pulse-oximetry sensor over I2C, runs from a single-cell LiPo with on-board charging and USB/battery load sharing, and is programmed and debugged over USB-C.

> **Status:** Rev A schematic and 2-layer PCB layout complete. ERC: 0 errors / 0 warnings, DRC: 0 errors, 0 unconnected. Not yet fabricated.

| 3D top | 3D bottom (sensor side) |
|---|---|
| ![3D top](docs/3d-top.png) | ![3D bottom](docs/3d-bottom.png) |

| Layout top | Layout bottom |
|---|---|
| ![PCB top](docs/pcb-top.png) | ![PCB bottom](docs/pcb-bottom.png) |

## Specifications

| | |
|---|---|
| MCU | ESP32-C3-MINI-1 (RISC-V, BLE 5 + Wi-Fi, native USB Serial/JTAG) |
| Sensor | MAX30102 heart-rate / SpO2 sensor on the bottom side, I2C (0x57) + interrupt |
| Power | USB-C 5 V (sink) or 1-cell LiPo 3.0–4.2 V, automatic load sharing |
| Charger | MCP73831, about 210 mA, charge-status LED |
| Rails | 3.3 V (AP2112K-3.3) and 1.8 V sensor core (AP2112K-1.8) |
| Interfaces | USB-C (flash + debug), UART header, Qwiic I2C connector, RESET and BOOT buttons, 6 test pads |
| PCB | 2 layers, 1.6 mm FR-4, 46 × 32 mm, 50 components, ground planes on both layers |

## Block diagram

![Block diagram](docs/block-diagram.png)

Full schematic: [docs/schematic.pdf](docs/schematic.pdf)

## Design decisions

- **Load sharing (Q1 + D1):** with USB connected, the system runs from VBUS through a Schottky diode and the P-MOSFET disconnects the battery, so the charger sees only the battery. Without USB, R6 pulls the gate low, the MOSFET turns on and the battery feeds the system with no reset.
- **Two LDOs:** the MAX30102 core needs 1.7–2.0 V while its LEDs and the ESP32-C3 need 3.3 V, so a dedicated 1.8 V LDO supplies only the sensor core.
- **USB-C sink:** 5.1 kΩ pull-downs on CC1 and CC2 so USB-C chargers supply 5 V; USBLC6-2SC6 ESD protection on D+/D- and VBUS.
- **Native USB:** the ESP32-C3's built-in USB Serial/JTAG replaces a USB-UART bridge chip.
- **Strapping pins:** GPIO2 and GPIO8 pulled high, GPIO9 on a BOOT button, EN with a 10 kΩ / 1 µF power-on delay and a RESET button.

## PCB layout

- Module antenna at the board edge with a copper keep-out (rule area) on both layers.
- MAX30102 and its decoupling on the **bottom layer** so the sensor faces the skin.
- Power section next to USB-C; regulators' EN-to-VIN ties routed between the pad rows so each GND pin escapes straight to a via.
- USB-C fan-out: the duplicated D+ pins (A6/B6) are joined on top, the D- pins (A7/B7) through two vias on the bottom.
- Track widths by net class: power 0.4 mm, signals and USB 0.2 mm; 0.2 mm clearance.
- Solid ground pours on both layers, joined by stitching vias; signals kept mostly on top so the bottom stays a near-continuous ground plane.

## Verification

- **ERC (KiCad 10): 0 errors, 0 warnings.** Two library-version notices are excluded with a written reason (Q1 uses the SOT-23 G-S-D PMOS symbol embedded in the schematic; J1 keeps the USB-C symbol whose shield pin matches the footprint's S1 pads). Screenshot: [docs/erc-kicad10.png](docs/erc-kicad10.png)
- **DRC (KiCad 10): 0 errors, 0 unconnected items, 0 schematic-parity issues.** Remaining items are silkscreen warnings only. Screenshot: [docs/drc-kicad10.png](docs/drc-kicad10.png), report: [docs/drc-report.txt](docs/drc-report.txt)
- Schematic netlist checked net-by-net against the design intent (25 nets).
- Footprints for USB-C, ESP32-C3-MINI-1 (Espressif official library) and MAX30102 taken from manufacturer / KiCad libraries.

### Power budget (assumptions to be replaced with measurements)

Sleep: ESP32-C3 deep sleep about 5 µA + two LDO quiescent currents about 55 µA each + battery divider 21 µA ≈ 0.14 mA. Active: about 60 mA for 30 s every 10 min. Average ≈ 3.1 mA → about 4 days on a 400 mAh cell after derating.

### Bring-up plan (Rev A)

1. Check for shorts, then power from a current-limited 5 V supply; measure VSYS, 3V3 and 1V8 at the test pads.
2. Enumerate over USB-C and flash a blink test on GPIO10.
3. I2C scan (MAX30102 at 0x57), read the part ID, then the FIFO.
4. BLE advertising check with nRF Connect.
5. Charge and USB-to-battery switchover tests.

## Known limits and Rev B ideas

- The AP2112 LDO drops out below about 3.5 V battery under Wi-Fi peaks; a buck-boost regulator would use the full battery range.
- The battery-sense divider draws about 21 µA continuously; switch it with a MOSFET.
- Add a fuel gauge and an accelerometer for activity tracking.

## Repository structure

```
hardware/      KiCad project (schematic, PCB, project libraries for ESP32-C3-MINI-1)
fabrication/   Gerbers + drill (gerbers.zip), BOM (bom.csv), pick-and-place (positions.csv)
docs/          Schematic PDF, 3D renders, PCB images, block diagram, ERC/DRC results
```

Open `hardware/esp32c3-wearable-ppg.kicad_pro` in KiCad 7 or newer (newer versions upgrade the files automatically).

## Author

Vishnupriya Subramanian · B.Tech Production Engineering, NIT Trichy · BS Electronic Systems, IIT Madras
GitHub: [8cvishnupriya-hash](https://github.com/8cvishnupriya-hash)
