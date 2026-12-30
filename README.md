# K4H818 USB-C data-radio carrier — Rev B

A real, manufacturable KiCad 9 design for turning a **Kits 4 Hams K4H818** 25 kHz wideband transceiver module into a USB-C data radio for OFDM-FM: flat 0.2–8 kHz audio, raw PCM, PTT, RSSI and fast T/R, with no speech codec and no external analog interface.

Rev B replaces the Rev A socketed ESP32-S3-DevKitC-1 with a **bare ESP32-S3-WROOM-1-N16R8**, a native **USB-C** receptacle, a **protected single 5 V domain**, a **soft-started VPA rail**, proper RF geometry and a reworked mechanical/DFM layout. It addresses the blockers and majors from the independent electrical/RF and DFM/mechanical reviews of Rev A; Rev B itself has been re-reviewed (see [docs/reviews.md](docs/reviews.md)).

![Top of the Rev B board](docs/board-top.png)

![Schematic](docs/schematic.png)

## What is in this repository

| Path | Contents |
|---|---|
| `k4h818-usb-radio.kicad_pro` | KiCad 9 project |
| `k4h818-usb-radio.kicad_sch` | Rev B schematic (79 components) |
| `k4h818-usb-radio.kicad_pcb` | Routed 120 × 80 mm, 2-layer PCB |
| `libraries/K4H818.kicad_sym` | K4H818 and TPS61022 symbols |
| `footprints/K4H818.pretty/` | 18-pad K4H818 / SA818-compatible module footprint |
| `footprints/Radio.pretty/` | ESP32-S3-WROOM-1 footprint with antenna overhang and RF keepout |
| `fp-lib-table`, `sym-lib-table` | Project-local library tables |
| `fabrication/gerbers/` | Gerbers, drill, job file (Revision B, ENIG) |
| `fabrication/drill/` | Excellon PTH/NPTH drills and maps |
| `fabrication/bom.csv` | Full Rev B BOM (79 board components + jumpers + 4 mounting holes) |
| `fabrication/positions-front.csv` | Top-side SMD CPL / position file |
| `fabrication/k4h818-usb-radio-fab.zip` | Flat Gerbers + drill zip for fab upload |
| `fabrication/k4h818-usb-radio-gerbers.zip` | Foldered Gerbers + drill archive |
| `docs/schematic.pdf` | Schematic PDF |
| `docs/board-top.pdf`, `docs/board-bottom.pdf` | 2D PCB plots |
| `docs/board-top.png`, `docs/board-bottom.png` | 2D board previews |
| `docs/board-3d-top.png`, `docs/board-3d-bottom.png` | 3D board previews |
| `docs/drc-rev-b.json`, `docs/erc-rev-b.json` | KiCad DRC/ERC evidence |
| `docs/reviews.md` | Adversarial review record and fixes |

The KiCad project files, footprints and fabrication package are the source of truth. The local development generation scripts are not part of the published release; regeneration uses KiCad 9 directly (see [Regenerating](#regenerating)).

## Architecture

### Radio and host

- **U2 — K4H818:** 25 kHz wideband (5 kHz deviation), 144–148 / 222–225 / 420–450 MHz, 200 mW typical (120–300 mW) *after an external low-pass filter*, 5 ± 0.25 V, 40 mA RX / 220 mA TX, 3.3 V UART/control. Pin 7 is NC on K4H818. The module is unconditionally stable into any load.
- **U1 — ESP32-S3-WROOM-1-N16R8:** bare module (16 MB flash, 8 MB PSRAM) with native USB on GPIO19/20. It runs UAC1 audio (48 kHz mono) + CDC ACM control to a host. WiFi/BT are not used; disable them in firmware to limit 3.3 V current and LDO heating. Antenna overhangs the top board edge.
- **J1 — GCT USB4105-GF-A:** true USB-C 16-pin receptacle, USB 2.0 device only. **CC1/CC2** have 5.1 kΩ Rd pulldowns (R22/R23), so a host supplies default 5 V VBUS (no PD negotiation). **D3/D4** provide low-capacitance ESD protection on CC1/CC2; **U6 (USBLC6-2SC6)** protects D+/D− and VBUS; **R24/R25** are 22 Ω series resistors to ESP32 GPIO20/19.
- **J2 — Amphenol 132289:** 50 Ω SMA edge-launch jack at the right board edge. **J3 — Phoenix 1715721:** 5.08 mm two-way terminal for external 5 V. **JP1:** 3-pin VPA/source selector (1–2 = USB-C, 2–3 = external). **JP2:** H/L to GND (SA868S substitution only).
- **SW1/SW2:** 6 mm THT tactile RESET (EN) and BOOT (GPIO0) buttons.

### Power architecture — one protected 5 V domain

```
J1 USB-C VBUS (USB_VBUS_RAW)
   -> F1 PTC 0.75 A -> USB_VBUS (protected; D1 TVS, U6 VBUS, C9/C10) -> JP1 pin 1

J3 EXT 5V IN (EXT_IN)
   -> F2 PTC 0.75 A -> EXT_FUSED (D2 TVS, Q1 drain)
   -> Q1 AO3401A P-channel reverse protection -> VSEL_EXT (C11/C12) -> JP1 pin 3

JP1 pin 2 = VSYS
   -> U3 AP2112K-3.3 (C25 local input, C15 10 uF / C16 100 nF output) -> +3V3 (ESP32)
   -> U4 TPS61022 boost (L1 1 uH, C13/C14 input, C19/C20/C21 output) -> VBOOST 4.98 V
   -> U5 TPS22917 load switch (R28/R29 ON divider, C22 10 nF CT->VIN, R31 100R QOD) -> VPA
   -> C6 1000 uF bulk + C7 10 uF + C8 100 nF at K4H818 pin 8
```

- **PTC first, TVS second.** On both inputs the resettable fuse is the first component after the connector: USB `J1 VBUS -> F1 -> USB_VBUS (D1/U6.5/C9/C10)`, external `J3 -> F2 -> EXT_FUSED (D2/Q1 drain)`. A shorted TVS or capacitor is therefore current-limited by the PTC. `C11/C12` sit on the protected `VSEL_EXT` output *after* Q1. Q1's source is on the load side and drain on the fused input, so its body diode blocks reverse polarity.
- **Fuses:** F1/F2 are Bourns MF-MSMF075-2, 0.75 A hold / 1.5 A trip, 13.2 V. K4H818 plus ESP32 draws well under 0.5 A; this suits a default 500 mA USB-C port and K4H818's 220 mA TX current. External 5 V is preferred for bench work. Do not rely on USB-C for >500 mA.
- **Soft start:** U5's CT capacitor C22 (10 nF from CT to VIN) gives roughly 30–40 ms turn-on into the 1000 µF VPA bulk (~125 mA inrush). U5's QOD pin discharges VPA through R31 (100 Ω) plus the internal discharge resistance when disabled.
- **Boost:** U4 regulates 4.98 V via R26 100 k / R27 13.7 k (VREF 0.6 V) with C24 820 pF feed-forward. `EN = MODE = VSYS` deliberately selects **forced PWM** for low output ripple/no PFM audible tone. TPS61022 passes through when VSYS > VOUT. Its high-current input/output capacitors and inductor are local to U4; the main module VPA rail is 0.6 mm and C6 has a dedicated 1.0 mm top-layer link to U2 pin 8, so the distant bulk cap is not dependent on the thin bottom distribution routes.
- **3.3 V LDO:** U3 AP2112K-3.3 (600 mA SOT-23-5) with 10 µF + 100 nF output and 1 µF local input. Average ESP32 current is modest; at peak WiFi current U3 would dissipate up to ~0.6 W, so firmware must keep WiFi/BT disabled or duty-cycled.

### Signal and control paths

- **TX audio:** ESP32 GPIO4 (I2S PDM TX one-line DAC mode, or SDM) → R5 10 k / C1 220 pF → R6 10 k / C2 220 pF → R7 100 k / R8 1 k divider → C3 10 µF → U2 pin 18 `MIC_IN`. Two 10 k / 220 pF sections keep the audio response within about −0.26 dB at 8 kHz relative to 1 kHz. Midband division is about 1/121 into a high-impedance load (~25 mVpp into 10 kΩ for 3.3 Vpp PDM); firmware trims TX level/gain during bring-up. K4H818 MIC sensitivity is not characterised in its data sheet.
- **RX audio:** U2 pin 3 `AF_OUT` → C4 1 µF → R9 1.5 k → node biased at 1.5 V by R10 12 k / R11 10 k → C5 3.3 nF → ESP32 GPIO8 (ADC1_CH7, continuous 48 kHz DMA). Midband attenuation is about 0.78. The C5 node sees the parallel combination of R9 and R10||R11, 1.5 k || 5.45 k ≈ 1.18 kΩ, giving an RC pole of about 41 kHz (−0.17 dB at 8 kHz); it is a single-pole charge/noise/anti-alias capacitor, and final alias rejection also relies on the 25 kHz FM channel limiting baseband energy below the 24 kHz Nyquist limit. The ESP32 ADC is adequate for proving the link and measuring the module's passband, not a precision audio converter.
- **UART:** ESP32 GPIO5/GPIO6 ↔ R3/R4 10 k ↔ U2 pins 16/17 (9600 8N1, 3.3 V TTL; the module has 1 k internal series resistors). R15 is **100 kΩ** to +3V3 on `UART_RX` so a module TXD low still reaches a valid ESP32 logic low (~0.33 V).
- **PTT (active-high at ESP32):** GPIO7 high → Q2 BSS138 on → U2 pin 5 `PTT` pulled low = **TX**. R1 10 k from VPA / R2 18 k to GND derive a ~3.21 V pull-up, so PTT stays high whenever the module is powered even if ESP32 +3V3 is off. R18 100 k gate pulldown keeps Q2 off at reset; R21 1 k is the gate series resistor.
- **PD / power-down (active-high at ESP32):** GPIO15 high → Q3 BSS138 on → U2 pin 6 `PD` pulled low = **module power-down**. Q3 off leaves PD to the K4H818's internal 10 kΩ pull-up to VBAT = normal operation. R19 100 k gate pulldown, R20 1 k gate series.
- **RST:** ESP32 GPIO16 → R14 1 k → U2 pin 4 `RST` (module has an internal 10 kΩ pull-up to 3.3 V; pulse low then high-high to reset).
- **COS / CSS:** U2 pins 1/2 (3.3 V push-pull outputs) → R12/R13 10 k → ESP32 GPIO9/GPIO10. High = squelched / no CSS; low = signal / CSS detected.
- **H/L:** JP2 connects U2 pin 7 to GND. K4H818 pin 7 is NC; only fit a shunt for SA868S low-power selection.
- **RSSI:** There is no dedicated RSSI pin on K4H818. RSSI is read by firmware over UART using the documented K4H818 firmware RSSI monitor mode (`AT+K4H818RSSI` instead of `AT+K4H818CONNECT`; prints one raw RSSI value per second; see the Kits 4 Hams *K4H818 Programming Guide*). This is software RSSI as required, not an analog RSSI output.

### RF

U2 pin 12 `ANT` drives a **3.0 mm wide top-layer microstrip** (~50 Ω on 1.6 mm FR4, 1 oz) about 11 mm to the SMA centre pad, with a short taper into the 1.5 mm SMA pad. The bottom ground plane is continuous under the line; top-layer copper pour is kept out of a 104.2–119.8 × 45.8–53.6 mm keepout around the line; GND vias fence both sides of the keepout and bond the SMA ground pads/module ground. Top and bottom copper are pulled back from the top board edge under the ESP32 antenna overhang.

**An external band-specific low-pass filter on J2 is mandatory.** The K4H818 is a multi-band 144–148 / 222–225 / 420–450 MHz module; no single on-board LPF covers all three bands, and the module's 200 mW figure is specified after an external LPF. Transmit into a dummy load/attenuator and external LPF only. For fabrication, specify 50 Ω ±10% controlled impedance for the antenna trace on the chosen stackup (or accept that this is a prototype and verify with a VNA).

## Board and fabrication

- **Size:** 120 × 80 mm; 2 copper layers, FR4 1.6 mm, 1 oz copper.
- **Minimums:** 0.25 mm signal traces, 0.30 mm bottom power routing in the maze-routed regions, 0.5–1.0 mm local power links and VPA rail, 0.20 mm clearance, 0.60/0.30 mm vias; 3.0 mm RF trace.
- **Finish:** ENIG recommended (especially SMA pads). Job file records Revision B / ENIG.
- **Mounting:** 4 × M3 3.2 mm NPTH at (4,4), (116,4), (4,76), (116,76), each with a 6.6 mm square copper/track/via keepout under the screw head. Hardware not included.
- **Hole/slot note:** J1 uses the standard GCT USB4105 footprint, including plated through-hole shield slots and 0.65 mm NPTH locating pegs with ~0.194 mm NPTH-to-pad copper clearance. Confirm the fab supports routed/plated slots and this clearance (most prototype fabs do; if not, adjust the J1 footprint or ask the fab).
- **Assembly:** This is an SMD reflow board, not purely hand-solderable: U1 ESP32-S3-WROOM-1 (castellated SMD), U2 K4H818 (castellated SMD), J1 USB-C, J2 SMA edge-launch (top SMD), U4 VQFN-7 2×2 mm, U3/U5/U6 SOT-23, L1, D1–D4, F1/F2 and all 0805 passives are top-side SMD. C6 (radial 1000 µF), J3, JP1, JP2 and SW1/SW2 are through-hole/mechanical and hand-solder. J2 is included in the CPL for its top SMD pads but also has **bottom** SMD ground pads with B.Paste; hand-solder the bottom lands after top reflow (or use double-sided reflow). The CPL (`fabrication/positions-front.csv`) is top-side SMD only and does not include the hand-solder through-hole parts.
- **Fabrication package:** use `fabrication/k4h818-usb-radio-fab.zip` (flat Gerbers + Excellon drills), or `fabrication/k4h818-usb-radio-gerbers.zip` for the foldered archive.

### DRC / ERC

KiCad 9.0.2 (`kicad-cli pcb drc --schematic-parity`, `kicad-cli sch erc`):

- **DRC:** 0 violations, 0 unconnected items, 0 schematic-parity issues.
- **ERC:** 0 violations.
- Evidence: [`docs/drc-rev-b.json`](docs/drc-rev-b.json), [`docs/erc-rev-b.json`](docs/erc-rev-b.json).

## BOM notes

The full BOM is [`fabrication/bom.csv`](fabrication/bom.csv) (79 board components, 2 jumper shunts, 4 mounting holes).

| Ref(s) | Part | Mouser UK / source |
|---|---|---|
| U1 | ESP32-S3-WROOM-1-N16R8 | `356-ESP32S3WRM1N16R8` |
| U2 | K4H818 | Not stocked by Mouser UK; order from kits4hams.com |
| U3 | AP2112K-3.3TRG1 | `621-AP2112K-3.3TRG1` |
| U4 | TPS61022RWUR | `595-TPS61022RWUR` |
| U5 | TPS22917DBVR | `595-TPS22917DBVR` |
| U6 | USBLC6-2SC6 | `511-USBLC6-2SC6` |
| J1 | GCT USB4105-GF-A USB-C | `640-USB4105-GF-A` |
| J2 | Amphenol 132289 SMA | `523-132289` |
| J3 | Phoenix 1715721 terminal | `651-1715721` |
| JP1/JP2 | Würth 3-pin / 2-pin 2.54 mm headers | `710-61300311121` / `710-61300211121` |
| Shunts | Amphenol FCI 63429-202LF ×2 | `649-63429-202LF` |
| L1 | Coilcraft XAL4020-102MEC 1 µH | `994-XAL4020-102MEC` |
| Q1 | AO3401A P-MOSFET | `863-AO3401A` |
| Q2/Q3 | BSS138 N-MOSFET ×2 | `512-BSS138` |
| D1/D2 | Littelfuse SMF5.0A TVS ×2 | `576-SMF5.0A` |
| D3/D4 | Nexperia PESD5V0S1BB,115 CC ESD ×2 | `771-PESD5V0S1BB115` |
| F1/F2 | Bourns MF-MSMF075-2 PTC ×2 | `652-MF-MSMF075-2` |
| C6 | Panasonic EEU-FR1A102 1000 µF 10 V | `667-EEU-FR1A102` |
| SW1/SW2 | Omron B3F-1000 6 mm tactile ×2 | `653-B3F-1000` |

- **U2 K4H818** is **200 mW typical**, 25 kHz wideband, 5 ± 0.25 V; out of stock at Kits 4 Hams until mid-January 2027 as of 30 Dec 2026. It is accepted as the 25 kHz wideband test-board module despite being below the 2 W target; there is no on-board PA.
- 0805 resistors are Yageo RC0805FR-07 series 1%; 0805 capacitors are KEMET C-series C0G/X5R/X7R; C19/C20 are 22 µF 25 V X5R 1206 (KYOCERA AVX KGM31HR51E226MU). Full manufacturer/Mouser details are in the BOM.

### SA868S substitution caveat (not a drop-in equivalent)

The PCB footprint mechanically accepts an SA868S, but **stock SA868S is 12.5 kHz only and is not a 25 kHz wideband substitute**. If you experiment with one anyway:

- SA868S pin 6 `PD` has no internal pull-up and floating = power-down/sleep. Q3 is open-drain, so **add a pull-up on PD** (e.g. 10 kΩ to +3V3) or the module will not wake; alternatively rework the PD driver.
- SA868S pin 1 is `Audio ON` (an output, possibly swinging to VBAT) rather than K4H818 COS; R12 10 kΩ limits clamp current into ESP32 GPIO9, but do not configure GPIO9 as an output.
- SA868S high power draws ~0.9–1.0 A at 5 V, which exceeds the 0.75 A-hold F1/F2 PTCs and a default USB-C port; use external 5 V and low power (or change the PTC for the SA868S build). Low power TX is ~450–550 mA.
- 25 kHz wideband operation requires reflashing with OpenRTX `sa8x8-fw` or equivalent direct AT1846S register control; stock firmware/AT command set does not support it.

## Bring-up

1. Inspect for shorts on `USB_VBUS`, `USB_VBUS_RAW`, `EXT_FUSED`, `VSEL_EXT`, `VSYS`, `VBOOST`, `VPA` and `+3V3`. Start with a current-limited 5.0 V supply on J3 and JP1 2–3 (external). Do not exceed 5.25 V on J3.
2. Verify `VSYS` ≈ 5 V, `+3V3` ≈ 3.3 V, `VBOOST` ≈ 4.98 V, and `VPA` ramping to ≈ 4.98 V over tens of ms (soft-start). Check U1/U2/U3/U4/U5 temperatures.
3. Connect J1 to a host; confirm U1 enumerates as a native USB device (UAC1 audio + CDC). D3/D4 and U6 should be fitted.
4. Connect a dummy load/attenuator **and mandatory external band LPF** to J2. Start in RX. Check UART handshake/config with K4H818-prog or firmware (9600 8N1).
5. Configure frequency, bypass the AT1846S audio filters, store and reset. Remember Rev B GPIO polarity: **GPIO7 high = PTT/TX**, **GPIO15 high = module power-down** (drive low or leave high-Z for normal operation). RSSI monitor mode is `AT+K4H818RSSI` over UART.
6. Bench-test RX/TX audio sweeps at constant FM deviation (≤±5 kHz for 25 kHz channel; lower deviation if checking 8 kHz occupied bandwidth) with filters bypassed. Verify TX level and RX flatness to 8 kHz; remember external LPF and dummy load before any antenna.
7. Never drive U2 logic pins while VPA is unpowered; the 10 k/1 k series resistors limit clamp current, but keep U1 and VPA powered together. Disable ESP32 WiFi/BT in firmware.

## Regenerating

The KiCad project is the source of truth. The published files were generated with **KiCad 9.0.2** CLI:

```bash
# schematic and board plots
kicad-cli sch export pdf -o docs/schematic.pdf k4h818-usb-radio.kicad_sch
kicad-cli pcb export pdf --layers "F.Cu,F.Silkscreen,Edge.Cuts" -o docs/board-top.pdf k4h818-usb-radio.kicad_pcb
kicad-cli pcb export pdf --layers "B.Cu,B.Silkscreen,Edge.Cuts" --mirror -o docs/board-bottom.pdf k4h818-usb-radio.kicad_pcb

# fabrication
kicad-cli pcb export gerbers --layers "F.Cu,B.Cu,F.Mask,B.Mask,F.Silkscreen,B.Silkscreen,F.Paste,B.Paste,Edge.Cuts" -o fabrication/gerbers k4h818-usb-radio.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-units mm --excellon-separate-th --generate-map --map-format pdf -o fabrication/drill k4h818-usb-radio.kicad_pcb
kicad-cli pcb export pos --side front --format csv --units mm --smd-only --exclude-dnp -o fabrication/positions-front.csv k4h818-usb-radio.kicad_pcb

# verification
kicad-cli pcb drc --schematic-parity --format json -o docs/drc-rev-b.json k4h818-usb-radio.kicad_pcb
kicad-cli sch erc --format json -o docs/erc-rev-b.json k4h818-usb-radio.kicad_sch
```

After export, the Gerber job file's metadata records Revision B and ENIG finish; zip the Gerbers/drills into the two archives described above. PNG previews are rendered from the PDFs (and `kicad-cli pcb render` for the 3D previews, which show pads/board only in this environment because the 3D model library is not installed).

## Caveats

- K4H818 is **200 mW typical** and out of stock until mid-January 2027; Rev B does not add a 2 W PA.
- **External band LPF is mandatory** on J2 for legal/clean spectral output; none is fitted on the board because the module covers three bands.
- The 0.2–8 kHz audio flatness, K4H818 TX deviation/mic sensitivity, and 8 kHz occupied bandwidth are not yet bench-proven; the RX/TX chains are designed for it and bring-up steps above measure it. The ESP32-S3 ADC is not a precision converter; a later revision could use an I2S codec.
- Two-layer routing keeps the RF ground continuous and the high-current VPA rails wide, but some bottom-layer power distribution, the raw/protected USB VBUS path, and signal jumpers are 0.25–0.30 mm with vias; verify voltage drop/thermal rise on your build. F1/F2 are sized for a default 500 mA USB-C port and K4H818's 220 mA TX.
- The board is designed and DRC/ERC clean, not yet fabricated or measured. Validate footprint land patterns, controlled impedance, J1 shield slots, J2 bottom pads and antenna keepout with your fab/assembler.
