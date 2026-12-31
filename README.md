# K4H818 USB-C data-radio carrier — Rev C (exciter board)

Rev C is the inboard-ESP32, dual-band-LPF revision of the K4H818 USB-C data-radio carrier.

- **Board:** 150 × 90 mm, 2-layer FR4 1.6 mm, 1 oz copper, ENIG recommended.
- **Host:** bare ESP32-S3-WROOM-1-N16R8, fully inboard (no antenna overhang) with a copper-free antenna keepout on both layers; native USB-C (UAC1 + CDC).
- **Radio:** Kits 4 Hams K4H818 25 kHz wideband module, 200 mW typical, 5 ± 0.25 V.
- **RF:** two pre-populated 7-element 50 Ω LC low-pass filters (2 m and 70 cm) in parallel branches; star-junction 0R links select the 2 m branch by default (R32/R33 fitted), 70 cm branch (R34/R35) or external-LPF bypass (R36+R37). SMA edge-launch at the right board edge.
- **Power:** protected USB-C 5 V or external 5 V on J3 (PTC first, TVS, P-FET reverse protection), JP1 source select, AP2112K 3.3 V, TPS61022 4.98 V boost, TPS22917 soft-start into 1000 µF VPA bulk.
- **Verification:** KiCad 9.0.2 DRC 0 violations / 0 unconnected / 0 schematic parity; ERC 0. Evidence: `docs/drc-rev-c.json`, `docs/erc-rev-c.json`.

## Design files

| Path | Contents |
|---|---|
| `k4h818-usb-radio.kicad_pro/.kicad_sch/.kicad_pcb` | Rev C KiCad project (99 board components including 4 DNP 0R links) |
| `libraries/K4H818.kicad_sym` | K4H818 and TPS61022 symbols |
| `footprints/K4H818.pretty/` | 18-pad K4H818 module footprint |
| `footprints/Radio.pretty/` | ESP32-S3-WROOM-1 footprint (no overhang; board keepout added at PCB level) |
| `fabrication/gerbers/`, `fabrication/drill/` | Gerbers, Excellon drills, job file (Revision C, ENIG) |
| `fabrication/bom.csv` | Rev C BOM (99 board components + 2 hardware shunts + H1–H4) |
| `fabrication/positions-front.csv` | Top-side SMD CPL, DNP 0R links excluded |
| `fabrication/k4h818-usb-radio-{fab,gerbers}.zip` | Flat and foldered fabrication archives |
| `docs/schematic.pdf`, `docs/board-top.pdf`, `docs/board-bottom.pdf` | Plots |
| `docs/board-top.png`, `docs/board-bottom.png`, `docs/board-3d-*.png` | Previews |
| `docs/reviews.md` | Adversarial review record (Rev A/B/C/D findings, fixes and verdicts) |
| `docs/rf-filter-analysis-rev-c.md` | Finite-Q/tolerance analytical LPF prediction and bench-verification plan |
| `docs/costs.md` | Rough GBP cost/NRE planning for Rev C and Rev D (50–100 boards) |

## Rev D stackable variant

`rev-d/` holds the stackable two-board variant: the Rev D exciter (root Rev C design configured for **bypass/external LPF**: R36+R37 fitted, R32–R35 DNP, with its own BOM/CPL/fab package in `rev-d/exciter/`) feeding a same-size 150 × 90 mm passive dual-LPF board (`rev-d/rf-board/`). Both boards mount **top-up, same orientation**, on four aligned M3 holes with **20 mm spacers** (which clears the 16 mm C6 can). The RF board's right-edge J1 **RF IN** sits directly above the exciter's J2; connect them with a short right-angle SMA-SMA RG316 jumper (150 mm, minimum bend radius 10 mm) looped to the right of the stack. The filtered output leaves from the RF board's left-edge J2 **RF OUT**. See `rev-d/README.md` and the stack-up drawing [`rev-d/docs/stack-up.png`](rev-d/docs/stack-up.png).

## ESP32 antenna placement

The ESP32-S3-WROOM-1 is moved fully onto the PCB (body top about 1 mm below the top edge). A 28 × 8 mm copper-free keepout on both F.Cu and B.Cu covers the antenna section and a margin below/around it; there are no tracks, vias, pours or pads in that area. The module is not overhanging the board edge.

## Dual-band onboard LPF

Two pre-populated 7-element Chebyshev 0.1 dB low-pass filters (3 series inductors, 4 shunt C0G capacitors, 0603) sit in parallel branches selected at common star junctions by 0R links:

- **2 m:** C26/C29 **27 pF**, C27/C28 **56 pF**; L2/L3/L4 **56 nH** (Coilcraft 0603HP, 2%, Q typ 50 @250 MHz). C0G caps 1%.
- **70 cm:** C30/C33 **9.1 pF** (±0.1 pF), C31/C32 **22 pF** (1%); L5/L7 **15 nH** (0603HP, 2%, Q typ 48 @250 MHz), L6 **12 nH** (0603HP, 2%, Q typ 37 @250 MHz).
- Every shunt-cap ground pad has **three parallel 0.70/0.35 mm vias** immediately beside it on a short 0.8 mm top copper bar (~0.55 nH return), replacing the original single 1.2 mm trace/via.

The figures below are **analytical ABCD predictions** including the actual 4.675 mm star-junction open stub (4 mm junction bus + 0.675 mm link-pad stub), branch feed lines, finite-Q series loss using Coilcraft 0603HP Q typ at 250 MHz (datasheet does not specify Q-min; the 56 nH Q curve is lower at 144 MHz), 0.55 nH shunt-cap ground inductance, and 500-sample Monte Carlo with ±2% inductors / ±1% capacitors. They are not measured or full-wave EM results; see `docs/rf-filter-analysis-rev-c.md` and bench VNA verify.

| Band | Predicted passband S21 | Predicted S11 max | Predicted rejection |
|---|---|---|---|
| 2 m, 144–148 MHz | > −0.95 dB at Qtyp@250 MHz; expect ~−1.1 dB typical (about −1.05 to −1.2 dB depending on Q(f)) at 144 MHz | < −21 dB over MC (nominal ≈ −35 dB) | > 53 dB at 288–296 MHz |
| 70 cm, 420–450 MHz | > −0.95 dB (nominal −0.92 to −0.74 dB) | ~−19 to −20 dB over MC (worst −19.2 dB with exact stubs; nominal ≈ −26 dB) | > 54 dB at 840–900 MHz (assumes 0.55 nH cap ground return; see sensitivity) |
| Bypass (R36+R37), 144–148 / 420–450 MHz | ≈ −0.01 dB | < −34 dB / < −26 dB (analytical; excludes 0R/connector parasitics) | — |

With ±3% inductors and exact stubs the 70 cm MC S11 degrades to about −17 dB, so the specified 0603HP 2% parts are needed for margin. The 70 cm stopband rejection is sensitive to cap ground return inductance (≈56 dB at 0.55 nH, ≈52 dB at 0.4 nH, only ≈44 dB with no via inductance); keep the three-via bars and check rejection on the first build.

Selection links (0603 0R):

- **2 m default:** fit R32 and R33 (fitted on the standard build); leave R34/R35/R36/R37 DNP.
- **70 cm:** fit R34 and R35; leave R32/R33/R36/R37 DNP.
- **External LPF / multiband:** fit R36 **and** R37; leave R32–R35 DNP. The populated filter branches are disconnected at both ends.
- The links sit directly at the common input/output junctions; the remaining open stub is the 4 mm junction bus plus ≈0.675 mm link-pad stub (~4.7 mm at each junction, ~2.7 mm in bypass mode), not the former 32 mm trunks. Fit only one branch or the bypass pair.

RF routing is 1.3 mm top grounded-coplanar waveguide (GCPW) with 0.25 mm gaps to top pour, continuous bottom ground and dense ground stitching (~52 Ω nominal, 51.9–52.3 Ω by 2-D field solve on the 1.6 mm FR4 stackup with εr 4.5 and 0.035 mm copper). All RF nets including internal filter sections use the same 1.3 mm geometry. Specify 50 Ω ±10% controlled impedance with the chosen stackup or verify with VNA. The J2 launch has solid top/bottom ground pad connections plus stitching vias at the launch. No PIN-diode switch is fitted; 0R links are the default. A discrete PIN switch at 144 MHz needs long λ/4 bias lines; an SPDT RF switch IC or relay is preferable if automatic band switching is added later.

## Signal and control paths

- **USB-C:** GCT USB4105-GF-A, 5.1 kΩ CC1/CC2 pulldowns, USBLC6 data ESD, D3/D4 CC ESD, 22 Ω series to ESP32 GPIO20/19.
- **TX audio:** GPIO4 (I2S PDM TX one-line DAC mode or SDM) → 10 k / 220 pF ×2 → 100 k / 1 k divider → 10 µF → K4H818 `MIC_IN`; about −0.26 dB at 8 kHz vs 1 kHz.
- **RX audio:** `AF_OUT` → 1 µF → 1.5 k → 1.5 V bias (12 k / 10 k) → C5 3.3 nF (≈41 kHz pole) → ESP32 GPIO8 ADC1_CH7.
- **UART:** GPIO5/6 ↔ 10 k series ↔ K4H818 pins 16/17, 9600 8N1; R15 100 k pull-up on UART_RX.
- **Control:** PTT on GPIO7 (Q2 open-drain; GPIO7 **high = TX**, R1/R2 derive ~3.21 V from VPA); PD on GPIO15 (Q3 open-drain; GPIO15 **high = power-down**; internal K4H818 pull-up gives normal when off); RST GPIO16 via 1 k; COS/CSS GPIO9/10 via 10 k; H/L via JP2 to GND (K4H818 pin 7 NC). RSSI is read over UART via K4H818 firmware RSSI monitor mode (`AT+K4H818RSSI`).
- **RF:** K4H818 pin 12 `ANT` → common input node → selected LPF branch (or bypass) → common output → SMA J2. An external band LPF is still required when using bypass/multiband; for monoband use the populated filter and dummy-load test first.

## Power

Protected USB-C VBUS (`J1 -> F1 PTC -> USB_VBUS` with D1/U6/C9/C10) or external 5 V (`J3 -> F2 PTC -> EXT_FUSED` with D2, Q1 P-FET reverse protection -> `VSEL_EXT` with C11/C12) selects through JP1 to VSYS. AP2112K-3.3 (C25 local input, C15/C16 output) powers the ESP32; TPS61022 (L1 1 µH, 4.98 V feedback, EN=MODE forced PWM, pass-through >5 V) and TPS22917 (10 nF CT, QOD via R31) soft-start VPA into C6 1000 µF + C7/C8. F1/F2 are 0.75 A hold / 1.5 A trip; a default 500 mA USB-C port is adequate for K4H818's 220 mA TX. Use external 5 V for bench/PA work.

## Fabrication, BOM and notes

- 150 × 90 mm, 2-layer, FR4 1.6 mm, 1 oz, ENIG; stackup and finish are defined in the KiCad project. 4 × M3 holes with 6.6 mm copper keepouts; min track 0.25 mm, clearance 0.20 mm (hole 0.19 mm), vias 0.60/0.30 mm and 0.70/0.35 mm ground/RF stitching (the 0.70/0.35 mm class covers 67+ vias including 3 per LPF shunt cap).
- SMD reflow board: U1/U2/J1/J2/U3–U6/L1/D1–D4/F1/F2/0603/0805 passives are top-side SMD; C6, J3, JP1/JP2, SW1/SW2 are through-hole/hand-solder. J2 has bottom-side ground pads needing hand-solder after top reflow. J1 shield tabs are plated slots with F.Paste apertures: confirm pin-in-paste reflow or hand-solder them after reflow, and confirm 0.19 mm hole-to-copper clearance with the fab.
- BOM: `fabrication/bom.csv` (99 board components + 2 shunts + H1–H4); K4H818 is $30 from Kits 4 Hams (not Mouser UK; out of stock to mid-Jan 2027). R34/R35/R36/R37 are DNP by default; R32/R33 are fitted for the default 2 m build.
- Not yet fabricated or bench-tested. K4H818 is 200 mW typical after external LPF (below the 2 W target). SA868S is not an equivalent 25 kHz drop-in (12.5 kHz stock, needs PD pull-up, ~1 A at high power). External LPF is mandatory in bypass/multiband mode.
- Review record: see `docs/reviews.md`.
