# Rev D — stackable exciter + dual-band LPF board

Rev D is a two-board stack with the **same 150 × 90 mm outline and the same four M3 hole positions** on both boards:

- **Exciter board (`rev-d/exciter/`):** the root Rev C design configured for **bypass/external LPF**: **R36 and R37 fitted, R32–R35 DNP**. This package contains its own project copy, BOM and CPL with the DNP attributes/flags updated, plus its own Gerbers/drill and KiCad DRC/ERC evidence. Use this package for the stack, not the default Rev C 2 m assembly.
- **RF board (`rev-d/rf-board/`):** passive stacked board with two pre-populated 7-element LPFs (2 m and 70 cm), star-junction 0R selection, and 4 mounting holes. **Right-edge J1 = RF IN** (aligned directly above exciter J2); **left-edge J2 = RF OUT**. All RF nets are 1.3 mm GCPW with 0.25 mm gaps; each shunt-cap ground pad has three parallel 0.70/0.35 mm vias.

## Stack mechanical configuration

- Both boards mount **top-up, same orientation** (no rotation or mirroring), with H1–H4 aligned at `(4,4)`, `(146,4)`, `(4,86)`, `(146,86)`.
- Use four M3 **20 mm spacers** (minimum 18 mm). This clears the 16 mm-tall C6 radial bulk capacitor on the exciter (≈4 mm clearance under the RF board). Overall stack height is ≈2 × 1.6 mm + 20 mm = **23.2 mm between outer PCB faces** (20 mm board-to-board gap), plus the SMA edge-launch bodies overhanging the right/left board edges by ≈10.9 mm.
- **Coax interconnect:** the exciter's J2 is at the right edge `(146.96, 50.5)` pointing right. The RF board's **J1 RF IN** is at the same right-edge coordinate `(146.96, 50.5)` directly above it. Connect them with a short **SMA male right-angle to SMA male right-angle RG316 jumper, 150 mm, minimum bend radius 10 mm**, looped to the right of the stack (or an equivalent validated short right-angle semi-rigid/U jumper). Do not run a cable around the 150 mm board edge. The filtered output exits from RF board left-edge **J2 RF OUT** at `(3.04, 50.5)`.
- No board-to-board header is required for this passive filter board. If a future PA/control board is added, use keyed 2×10 2.54 mm headers and keep RF on coax.

![Rev D stack-up: RF board top-up above exciter on 20 mm M3 spacers; right-edge J1 RF IN directly above exciter J2 with a short right-angle SMA-SMA jumper looped right; left-edge J2 RF OUT](docs/stack-up.png)

## RF board filters and selection

Same component values, layout and analytical prediction as Rev C (`../docs/rf-filter-analysis-rev-c.md`, copied to `rf-board/docs/rf-filter-analysis-rev-d.md`):

- **2 m:** C26/C29 27 pF, C27/C28 56 pF; L2/L3/L4 56 nH. Predicted 144–148 MHz S21 > −0.95 dB at Qtyp@250 MHz (about −1.1 dB typical at 144 MHz with Q(f)), S11 < −21 dB over MC (nominal ≈ −35 dB); 288–296 MHz rejection > 53 dB.
- **70 cm:** C30/C33 9.1 pF (±0.1 pF), C31/C32 22 pF; L5/L7 15 nH, L6 12 nH. Predicted 420–450 MHz S21 > −0.95 dB, S11 ~−19 to −20 dB over MC (worst −19.2 dB with exact stubs; nominal ≈ −26 dB); 840–900 MHz rejection > 54 dB assuming the 0.55 nH 3-via cap return (sensitivity: ≈52 dB at 0.4 nH, ≈44 dB at 0 nH; verify on VNA). Bypass S11 < −34 dB at 144–148 MHz / < −26 dB at 420–450 MHz excluding 0R/connector parasitics.
- Parts: Coilcraft 0603HP 2% high-Q inductors (Q typ @250 MHz 37–50), KEMET C0G 1% capacitors (±0.1 pF for 9.1 pF), three parallel ground vias per shunt capacitor (~0.55 nH return).
- **0R selection:** R32/R33 = 2 m default; R34/R35 = 70 cm; R36+R37 = bypass/external LPF. Leave unselected links DNP; fit only one branch or the bypass pair. Links sit at the common star junctions; the remaining open stub is the 4 mm junction bus + ≈0.675 mm link-pad stub (~4.7 mm; ~2.7 mm in bypass), included in the analysis.
- Predictions are analytical (layout lines + Coilcraft Q typ @250 MHz + 0.55 nH ground inductance + ±2% L / 1% C Monte Carlo), not full-wave EM or measured; bench VNA verification is required. Controlled impedance: 50 Ω ±10% with the chosen fab stackup or VNA verify (~52 Ω nominal, 51.9–52.3 Ω by 2-D field solve).
- SMA J1/J2 ground pads are solid zone connections with launch stitching vias; bottom-side SMA ground pads still require hand-solder or double-sided reflow.

## Files

- `rf-board/rf-board.kicad_pro/.kicad_sch/.kicad_pcb` — RF board project (22 components including 4 DNP links + 4 holes)
- `rf-board/fabrication/rf-board-bom.csv`, `rf-board/fabrication/rf-board-positions-front.csv` — Board/DNP-aware BOM (22 board components + holes) and 18-placement CPL
- `rf-board/fabrication/gerbers/`, `drill/`, `rf-board-{fab,gerbers}.zip` — Gerbers, drill, KiCad-generated job/metadata (Rev D, ENIG), archives
- `rf-board/fabrication/README.md` — RF-board fab/assembly notes
- `rf-board/docs/` — DRC/ERC reports, schematic/board PDFs/PNGs, LPF analysis
- `exciter/` — Rev D bypass-configured exciter project, BOM/CPL, Gerbers/drill, docs and DRC/ERC evidence
- `README.md` — this stack/configuration guide
- `../docs/costs.md` — rough GBP NRE/unit-cost planning for Rev C and Rev D

## Status

- RF board: KiCad 9.0.2 DRC 0 violations / 0 unconnected / 0 schematic parity; ERC 0.
- Exciter variant: copied from Rev C with R36+R37 fitted and R32–R35 DNP; DRC/ERC 0 (see `exciter/docs/`).
- Not yet fabricated or bench-tested. The optional 2 W/5 W PA + T/R switch is **not populated** in this passive stack revision; it remains future RF front-end work (PA/T-R board, bias/control headers, and coax routing to be added later).
