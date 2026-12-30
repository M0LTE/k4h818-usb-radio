# K4H818 USB-C data-radio carrier — Rev A

Actual KiCad PCB design for the **Kits 4 Hams K4H818** 25 kHz wideband transceiver module, with an **ESP32-S3-DevKitC-1-N32R16V** socketed as the USB-C audio/control bridge.

This replaces the earlier wiring-diagram package with a routed, DRC-clean 2-layer board, schematic, Gerbers, drill files, BOM and pick-and-place file.

Project page and design notes: <https://m0lte.uk/projects/k4h818-usb-radio/>

![Board top](docs/board-top.png)

![3D top](docs/board-3d-top.png)

## What is in this directory

| Path | Contents |
|---|---|
| `k4h818-usb-radio.kicad_pro` | KiCad 9 project |
| `k4h818-usb-radio.kicad_sch` | Schematic |
| `k4h818-usb-radio.kicad_pcb` | Routed 120 × 80 mm 2-layer PCB |
| `libraries/K4H818.kicad_sym` | K4H818 schematic symbol |
| `footprints/K4H818.pretty/K4H818.kicad_mod` | 18-pad K4H818 / SA818-footprint module |
| `footprints/Mechanical.pretty/ESP32-S3-DevKitC-1.kicad_mod` | ESP32 devkit outline / antenna-overhang drawing |
| `fp-lib-table`, `sym-lib-table` | Project-local library tables |
| `fabrication/gerbers/` | Gerbers: F/B Cu, mask, silk, paste, Edge.Cuts, job file |
| `fabrication/drill/` | Excellon PTH/NPTH drill files and drill maps |
| `fabrication/positions-front.csv` | Top-side CPL / position file |
| `fabrication/bom.csv` | Assembly BOM with Mouser UK part numbers |
| `fabrication/k4h818-usb-radio-fab.zip` | Flat Gerbers + drill zip for fab upload |
| `fabrication/k4h818-usb-radio-gerbers.zip` | Foldered Gerbers + drill archive |
| `docs/schematic.pdf` | Schematic PDF |
| `docs/board-top.pdf`, `docs/board-bottom.pdf` | 2D PCB plots |
| `docs/board-top.png`, `docs/board-3d-top.png`, `docs/board-3d-bottom.png` | Board previews |

## Electrical design

### Architecture

- **U1 / J1, J2:** ESP32-S3-DevKitC-1-N32R16V plugs into two 1×22, 2.54 mm female headers. U1 is mechanical-only on the PCB; J1 and J2 are the soldered connectors. Only DevKit header J1 carries signals plus 3V3/5V; J2 pins 1, 21, 22 are grounded for return/mechanical support.
- **Native USB-C** on the ESP32-S3 is the only host connection: composite **UAC1 audio (48 kHz mono)** + **CDC ACM control** to the Pi 4.
- **U2:** K4H818. The custom footprint is the horizontal 18-pad arrangement (pin 1 top-left); pads match the 35.56 × 19.05 mm module and Kits 4 Hams' footprint geometry.
- **J3:** Amphenol 132289 SMA end-launch jack at the right board edge, 50 Ω.
- **J4:** external 5 V terminal block. **JP1:** VPA source selector (1–2 = DevKit 5 V / USB; 2–3 = external 5 V on J4). **JP2:** H/L pin to GND (K4H818 pin 7 is NC; for SA868S a fitted shunt selects low power).
- **C6 (1000 µF), C7 (10 µF), C8 (100 nF):** VPA bulk/decoupling.
- **R12–R14 (0 Ω):** K4H818 COS / CSS / RST option links to ESP32 GPIO9/GPIO10/GPIO16. Fit for K4H818. Leave DNP if substituting an SA868S (pin 1 Audio ON can swing to VBAT).

### Signal paths

- **TX audio:** ESP32 GPIO4 (I2S0 PDM TX in DAC mode) → R5 10 k / C1 470 pF → R6 10 k / C2 470 pF → R7 100 k / R8 1 k → C3 10 µF → U2 pin 18 `MIC_IN`. (Two RC sections fc ≈ 34 kHz, then ÷101, AC-coupled.)
- **RX audio:** U2 pin 3 `AF_OUT` → C4 1 µF → R9 1.5 k → node biased at 1.5 V by R10 12 k / R11 10 k → C5 1 nF → ESP32 GPIO8 (ADC1_CH7, continuous 48 kHz). Attenuation ≈ 0.78.
- **UART:** ESP32 GPIO5/GPIO6 ↔ R3/R4 1 k ↔ U2 pin 16/17. 9600 8N1, 3.3 V TTL.
- **Control:** PTT = GPIO7 (low = TX); PD = GPIO15 (high = normal); H/L = JP2 to GND; COS = GPIO9; CSS = GPIO10; K4H818 reset = GPIO16 via R14.
- **RF:** U2 pin 12 (`ANT`) → 0.9 mm top-layer trace, about 10.6 mm long → J3 signal pad. Bottom ground plane is continuous under this trace. No on-board harmonic filter; use an external band LPF and dummy load/attenuator for testing.

### Power and routing notes

- `VUSB_5V` and `VEXT_5V` are routed on the bottom layer around the top-right power area so they do not cross the VPA trunk.
- VPA is routed on top: JP1 pin 2 → right-side trunk → C6 pin 1 and down the right edge of U2 to pin 8, C7 and C8.
- Top-edge control signals that must cross other top layers (COS, CSS, AF_OUT, RST, PTT) use short bottom-layer jumpers with vias; UART TX/RX also have bottom-layer jumpers. PD is routed on top around the top of U2 to avoid crossings.
- Ground is a filled zone on both layers, with an antenna keepout notch at the lower-left under the ESP32 module's overhanging antenna. Ground stitching vias are distributed around the board.
- **DRC (KiCad 9.0.2):** 0 violations, 0 unconnected items. With `--schematic-parity`, the only notes are the intentionally unconnected J1/J2 pins (`unconnected-(...)`); there are no connected-net mismatches.

## Board stack-up / fabrication

- **Size:** 120 × 80 mm; origin top-left in the design scripts, standard KiCad coordinates in the file.
- **Layers:** 2 copper layers, FR4, 1.6 mm, 1 oz copper.
- **Minimums used:** 0.25 mm signal traces, 0.2 mm clearance, 0.6 mm via / 0.3 mm drill; 0.4–0.5 mm for power, 0.6 mm VPA, 0.9 mm RF.
- **Surface finish:** any standard finish (HASL, ENIG preferred for the SMA pads).
- **Order:** use `fabrication/k4h818-usb-radio-fab.zip`; the job file is included.
- **Assembly:** all SMD passives are 0805; U2, J1/J2, J3, J4, JP1/JP2 and C6 are hand-solderable. U1 is a socketed devkit, not soldered. The ESP32 devkit's two USB-C connectors sit at the top board edge; only the native `USB` port is used.
- **CPL:** `positions-front.csv` contains the top-side placements. U1 is excluded because it is a socketed module.

### BOM notes

The full BOM is `fabrication/bom.csv`. Key points:

- **U2 K4H818** is not stocked by Mouser UK; order from Kits 4 Hams (out of stock to mid-January 2027 as of 30 Dec 2026). It is **200 mW, 25 kHz wideband** — below the original 2 W floor.
- **J3** is Amphenol 132289, Mouser UK `523-132289` (SMA end-launch jack).
- **J4** is Phoenix 1715721, Mouser UK `651-1715721`.
- **U1** is ESP32-S3-DevKitC-1-N32R16V, Mouser UK `356-32S3DKTC1N32R16V`.
- **J1/J2** are Würth 61302211821, Mouser UK `710-61302211821`.
- **JP1/JP2** are Würth `710-61300311121` / `710-61300211121`; shunts `649-63429-202LF`.
- 0805 resistors: Yageo `603-RC0805FR-0710KL` (10k), `-071KL` (1k), `-07100KL` (100 k), `-0712KL` (12 k), `-071K5L` (1.5 k), `-070RL` (0 Ω).
- 0805 capacitors: KEMET `80-C0805C471J5G` (470 pF C0G), `80-C0805C102J5G` (1 nF C0G), `80-C0805C104K5R` (100 nF X7R), `80-C0805C105K3P` (1 µF X5R), `80-C0805C106K3P` (10 µF X5R), plus `667-EEU-FR1A102` (1000 µF 10 V).
- Mounting holes are 3 × M3 (3.2 mm). No M3 hardware is included in the BOM.

### Using an SA868S instead

The PCB mechanically accepts an SA868S-V/U (same 18-pad, 35.56 × 19 mm footprint) but the default build is K4H818. For SA868S:

- Leave **R12/R13/R14 DNP** (pin 1 Audio ON may be at VBAT level; pins 2 and 4 are NC).
- JP2 shunt fitted = low power; remove for high power.
- Stock SA868S is 12.5 kHz only; 25 kHz / 8 kHz wideband operation is not supported by its factory AT command set. Only use the SA868S position if you accept that, or plan to reflash it with OpenRTX `sa8x8-fw` and drive AT1846S registers directly.

## Bring-up

1. Inspect for shorts on VPA, VUSB_5V and +3V3. Start with current-limited 5 V on J4, JP1 2–3.
2. Verify 5.0 V at U2 pin 8, 3.3 V at J1 pins 1/2, and that U1 enumerates from its native USB-C port.
3. Connect a dummy load/attenuator to J3. Start with K4H818 in RX. Check UART handshake/config with K4H818-prog or the eventual ESP32 firmware.
4. Configure frequency, bypass the audio filters (`AT+40,1`, `AT+41,1`, `AT+42,1`) and store settings; reset. PTT is GPIO7 low = TX. RSSI is read with the K4H818 RSSI monitor mode (reset, `AT+K4H818RSSI`).
5. Bench-test RX/TX audio sweeps at constant FM deviation (±5 kHz for 25 kHz channel, or lower if checking 8 kHz occupied bandwidth) with filters bypassed. Remember external LPF before any antenna.
6. Never drive U2 logic pins while VPA is unpowered; keep U1 and VPA powered together.

## Caveats

- K4H818 is 200 mW and is currently out of stock at Kits 4 Hams until mid-January 2027. The board does not add a 2 W PA.
- The ESP32-S3 ADC is adequate for bringing up the link and measuring the module's audio passband, but it is not a precision audio converter. A Rev B could use an I2S codec.
- The 3D preview uses KiCad's standard models; custom module/mechanical footprints have no 3D bodies, and the SMA model may not render.
- Gerbers are 2-layer; verify the fab's impedance/DRC requirements before ordering. No on-board ESD protection or output harmonic filter is included in this minimal Rev A.
