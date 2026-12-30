# Adversarial design reviews

Rev A was reviewed independently for electrical/RF correctness and for DFM/mechanical/manufacturing. Both reviews returned **not clean / do not order Rev A**. Rev B was redesigned against every finding, regenerated, and re-submitted to both reviewers. This file records the findings, the fixes, and the final verdicts.

## Rev A initial verdicts

- **Electrical/RF:** NOT CLEAN — no true USB-C on the DevKit design, protection/soft-start gaps, and documentation inconsistencies.
- **DFM/mechanical:** NOT CLEAN — Rev A was not accepted for ordering; required a proper USB-C/ESP32-S3-WROOM-1 redesign, protected power, soft-start and mechanical/DFM cleanup.

## Rev B first-round findings and resolutions

### Electrical/RF reviewer — first round: NOT CLEAN (DRC/ERC were 0)

| # | Severity | Finding | Resolution in Rev B |
|---|---|---|---|
| E1 | Blocker | UART RX divider (R4 10k with R15 10k pull-up) prevented a valid logic low at ESP32 GPIO6. | R15 changed to **100 kΩ**; module TXD low now gives ~0.33 V at GPIO6. |
| E2 | Blocker | External input TVS upstream of PTC; reverse polarity could bypass the PTC and burn D2. USB VBUS protection also downstream of F1. | PTC first on both inputs: `J1 VBUS -> F1 -> protected USB_VBUS (D1/U6.5/C9/C10) -> JP1`; `J3 -> F2 -> EXT_FUSED (D2, Q1 drain) -> Q1 -> VSEL_EXT (C11/C12) -> JP1`. Nets/schematic/PCB updated. |
| E3 | Major | No on-board harmonic filter; K4H818 ANT direct to SMA. | External band-specific LPF made **mandatory** on silkscreen (`ANT 50R (EXT LPF)`), schematic notes, README and fab README; multi-band module cannot use one fixed on-board LPF. RF geometry reviewed as sound (3.0 mm ~50 Ω microstrip, continuous B.Cu ground). |
| E4 | Minor | TX audio ladder attenuation/bandwidth marginal; RX anti-alias C5. | TX C1/C2 changed 470 pF -> **220 pF** (simulated ~−0.26 dB at 8 kHz vs 1 kHz). RX C5 changed to **3.3 nF**; the C5 node sees R9 || (R10||R11) = 1.5 k || 5.45 k ≈ 1.18 kΩ, giving a ~41 kHz pole (≈−0.17 dB at 8 kHz). It is a single-pole charge/noise/anti-alias capacitor; final alias rejection also relies on the 25 kHz FM channel limiting baseband below 24 kHz Nyquist. README corrected. |
| E5 | Minor | USB-C CC pins lacked ESD protection. | Added **D3/D4** Nexperia PESD5V0S1BB,115 SOD-523 bidirectional ESD diodes on CC1/CC2. |
| E6 | Minor | TPS61022 MODE pin tied high — confirm intent. | Deliberate **forced PWM** (low ripple/no PFM tone), documented in schematic note and README; symbol pins are EN/MODE. |
| E7 | Minor | Stale Rev A README/fab outputs and inverted PTT/PD polarity text. | All README/fab/BOM/CPL/Gerbers regenerated for Rev B; corrected polarity documented: **GPIO7 high = TX**, **GPIO15 high = power-down**. |
| E8 | Minor | RSSI command not in the module data sheet. | Confirmed in Kits 4 Hams **K4H818 Programming Guide**: RSSI monitor mode is entered with `AT+K4H818RSSI` instead of `AT+K4H818CONNECT`, printing one raw RSSI value per second. Documented as software/UART RSSI; no dedicated pin exists. |

Additional electrical/fab improvements made during fixes: local **C25 1 µF** input capacitor at AP2112K; U1 thermal vias moved outside pad 41; U6 GND via moved outside pad; main VPA rail 0.6 mm and a dedicated 1.0 mm top link from C6 to U2 pin 8.

### DFM/mechanical reviewer — first round: NOT CLEAN (DRC/ERC were 0)

| # | Severity | Finding | Resolution in Rev B |
|---|---|---|---|
| D1 | Blocker | BOM and READMEs stale Rev A, inconsistent with board/Gerbers/CPL. | BOM regenerated and cross-checked against schematic (79 board refs, no missing/extra, values match); all fabrication outputs and both READMEs rewritten for Rev B; obsolete DevKit footprint removed. |
| D2 | Major | 15 unfilled vias-in-SMD-pads (9 U1 thermal vias under pad 41, U6 pin 2, J1 GND pad, J2 ground pads). | Removed all vias under U1 pad 41; added 8 GND vias around pad perimeter outside the pad, pad 41 solid top ground. Moved U6 GND via and J1 stitch via outside pads. Removed J2 vias inside pads; J2 bottom ground pads connect directly to B.Cu ground and top pads connect via tracks/vias outside pads. Verified 0 via centres inside pad bboxes. |
| D3 | Major | Thin 0.25 mm bottom power traces, long meanders, fragmented ground, 0.75 A PTC/U3 thermal. | Added 1.0 mm top VPA link C6 -> U2 pin 8 and removed C6 from the 99 mm bottom 0.25 mm meander; main module VPA rail 0.6 mm; bottom power router widened 0.25 -> 0.30 mm with proper clearance; 18 extra GND stitching vias near power/RF/connectors (66 GND vias total); RF ground continuous. PTCs kept at 0.75 A hold because load is <0.5 A (K4H818 TX 220 mA, default USB-C 500 mA). U3 thermal limit documented (disable WiFi/BT). Remaining bottom power/signal distribution is 0.25–0.30 mm and documented in README/fab README. |
| D4 | Major | Misleading silkscreen around SW1/SW2 and J3; some refs crowded/rotated. | RESET moved above SW1, BOOT below SW2, SW1/SW2 refs moved right; EXT 5V IN moved next to J3, +5V/GND placed at J3 sides; JP1 pin-1 mark and JP2 GND label added; top-right refs repositioned; DRC 0 silkscreen violations. |
| D5 | Minor | J2 SMA bottom-side SMD ground pads have B.Paste but CPL is top-side only. | Documented in README and fabrication/README: hand-solder J2 bottom pads after top reflow or use double-sided reflow. |
| D6 | Minor | Some courtyards nearly touch (Q1–R30, R27–U5, JP2–U5, D4–R23, etc.). | D4 nudged to increase R23 gap; DRC reports no courtyard overlaps. Remaining tight gaps are in dense power/connector areas and are accepted/documented as rework-margin risk rather than respun. |
| D7 | Minor | Mounting holes lacked copper keepout; hole clearance/slots tight. | Added 6.6 mm square F.Cu/B.Cu copper/track/via keepout rule areas at H1–H4 under M3 screw heads; courtyards present. Hole clearance set to 0.19 mm to match the standard GCT USB4105 J1 footprint (0.194 mm NPTH-to-pad); fab slot/clearance confirmation documented. |
| D8 | Minor | RF/antenna zero tolerance margin, no controlled-impedance spec, no taper/via fence. | Pulled F.Cu/B.Cu pour back 1.0 mm from top edge under the ESP32 antenna overhang; added 3.0 -> 2.25 -> 1.6 mm taper into SMA pad; added 6 fence vias along RF keepout edges (plus existing SMA/module ground vias); 50 Ω ±10% controlled-impedance note added to README/fab README. |
| D9 | Minor | Scripts/docs stale; duplicate dict keys; comment GPIO13/14. | Cleaned duplicate `refpos` keys, fixed GPIO19/20 comment, updated script docstrings. Local generation scripts are development-only and not claimed in the published README; README documents the KiCad 9 CLI regeneration commands. |

## Rev B re-review verdicts

### Electrical/RF re-review — **CLEAN**

The electrical/RF reviewer re-ran KiCad 9.0.2 DRC (`--schematic-parity`: 0 violations, 0 unconnected, 0 parity) and ERC (0) and verified all eight prior findings in the actual schematic/PCB/README/BOM/CPL/Gerbers. Verdict: **CLEAN — no blocker or major findings remain.**

Minor notes from the clean re-review and dispositions:

1. **RX C5 pole calculation** — Corrected as above: C5 changed to 3.3 nF (Thevenin 1.18 kΩ, ~41 kHz pole, ≈−0.17 dB at 8 kHz); README analysis corrected.
2. **USB-C VBUS raw/protected routing length/width** — Topology is correct (PTC first); raw/protected paths are 0.30 mm with vias. This is a prototype-robustness/voltage-drop note rather than a functional blocker at 500 mA; the README caveat documents the thin bottom power routing and that voltage drop should be verified on the first build.
3. **Thick VPA link near RF keepout** — VPA horizontal segment moved from y=45.8 to y=45.2 so it stays outside the RF F.Cu keepout (which begins at y=45.8) and farther from U2 pin 12; GND fence vias moved to y=44.0. DRC 0.
4. **Documentation/package** — `docs/reviews.md` added; J2 wording aligned across README/fab README/CPL (top SMD included in CPL, bottom pads hand-solder/double-sided); local development tools are excluded from the published GitHub repo and are not claimed in the published README.

### DFM/mechanical re-review — **CLEAN**

The DFM/mechanical reviewer re-verified DRC/ERC (0 violations, 0 unconnected, 0 parity, with `--severity-all --all-track-errors`), BOM/CPL/Gerber consistency, 0 vias in pads/paste apertures, power/RF geometry, mounting-hole keepouts, and silkscreen. Verdict: **CLEAN — no blocker or major findings remain.**

Minor notes from the clean re-review and dispositions:

1. **U6 ref / `USB-C 5V` label visual merge** — `USB-C 5V` moved to clear space near J1/D3 at (8.0, 8.2); silk re-exported and DRC 0.
2. **Tight courtyards** — D4–R23 gap increased by nudging D4; remaining tight gaps (Q1–R30 0.03 mm, R27–U5 0.03 mm, JP2–U5 0.09 mm, etc.) are in dense power/connector areas with ≥0.6 mm pad-copper gaps, DRC 0, and are accepted/documented as rework-margin risk for a prototype rather than a respin.
3. **Pre-order fab confirmations** — J1 shield slots / 0.19 mm NPTH-to-copper clearance, 50 Ω ±10% controlled impedance, and J2 bottom-land soldering are explicitly listed in README and fabrication/README for the fab/assembly order notes.
4. **Residual 0.25 mm bottom routing** — Main power paths are improved (VPA C6→U2 1.0 mm top link ~24 mΩ, module VPA rail 0.6 mm, bottom power router 0.30 mm); remaining 0.25 mm bottom routing is low-current/bias/audio/short power branch. Documented as prototype limit; verify VSEL_EXT drop at full external load and audio crosstalk on first build.
5. **Script/doc cleanup** — Duplicate C14 `refpos` key removed; make_pcb hole-clearance comment corrected to 0.19 mm; GND-via count corrected to 66. Scripts are development-only and not published.

### Final status

Both adversarial reviewers returned **CLEAN** on Rev B. Electrical/RF and DFM/mechanical reports are recorded above; KiCad 9.0.2 DRC/ERC evidence is in [`drc-rev-b.json`](drc-rev-b.json) and [`erc-rev-b.json`](erc-rev-b.json).
