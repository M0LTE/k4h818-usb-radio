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

---

# Rev C and Rev D adversarial reviews

Rev C (inboard ESP32 + onboard dual-band LPFs) and Rev D (stackable same-size passive LPF board with bypass-configured exciter) were each submitted to independent electrical/RF and DFM/mechanical reviewers. First rounds returned **NOT CLEAN**; every finding was fixed and both revisions were re-submitted. This section records the findings, resolutions and final verdicts.

## Rev C first-round findings and resolutions

### Electrical/RF — first round: NOT CLEAN (DRC/ERC were 0)

| # | Severity | Finding | Resolution in Rev C |
|---|---|---|---|
| C-E1 | Major | 0R selectors sat at ends of 32 mm vertical buses, leaving 10–17 mm open stubs on `/ANT` and `/ANT_OUT`; 70 cm/bypass return loss failed claims. | Re-laid out as **star junctions** at the common input/output nodes; 0R links sit at the junction (remaining open stub ≈4 mm bus + 0.675 mm pad ≈4.7 mm), 32 mm buses and long bypass stubs removed. Bypass uses two links R36+R37 on the 18.55 mm centre trace. Re-simulated with layout lines. |
| C-E2 | Major | Filter S-parameters were lossless-ideal LC only; real Q/tolerances/layout missed claimed passband loss, return loss and rejection. | Retuned both branches for finite Q and layout: 2 m 27 pF/56 pF/56 nH, 70 cm 9.1 pF/22 pF/15 nH/12 nH; switched to Coilcraft **0603HP 2%** high-Q inductors (Q typ @250 MHz 37–50) and KEMET **C0G 1%** caps (±0.1 pF for 9.1 pF); **3 parallel 0.70/0.35 mm vias** on each shunt-cap ground pad (~0.55 nH). Analytical ABCD prediction incl. layout, Q typ @250 MHz, ground L and ±2% L/1% C MC: 2 m S21 > −0.95 dB at Qtyp@250 MHz (~−1.1 to −1.2 dB expected at 144 MHz Q roll-off), S11 < −21 dB conservative, rejection > 53 dB; 70 cm S21 > −0.95 dB, S11 < −20 dB, rejection > 54 dB. Claims labelled analytical, not measured; see `rf-filter-analysis-rev-c.md`. |
| C-E3 | Minor | GCPW was not maintained at J2 SMA launch; top pour absent, top ground pads had thermal/none connection and long ground tracks. | J2 GND pads set to **solid zone connection** on top and bottom; added stitching vias + short 0.8 mm GND bars at both launch ground pads; DRC 0. Documented controlled-impedance requirement and nominal ≈52 Ω caveat. |
| C-E4 | Minor | Schematic notes still said Rev B/3.0 mm microstrip/no onboard LPF; `docs/reviews.md` stale. | Schematic notes rewritten for Rev C (inboard antenna, 1.3 mm GCPW, dual LPFs, new values, star selection, analytical results); title block Rev C/date 2026-12-31; this review record updated. |

### DFM/mechanical — first round: NOT CLEAN (geometry clean; documentation/metadata findings)

| # | Severity | Finding | Resolution in Rev C |
|---|---|---|---|
| C-D1 | Major | Schematic title block still Rev B/old date; PCB lacked title metadata; Gerber/job metadata inconsistent or post-patched; stackup/finish not project-defined. | Schematic and PCB title blocks set to Rev C, 2026-12-31, M0LTE; project rules set (0.20 clearance, 0.25 min track, 0.60 via etc); FR4 1.6 mm stackup with 0.035/1.51/0.035 copper, εr 4.5 and **ENIG** defined in `.kicad_pcb`; exports regenerated; KiCad itself emits Revision C/ENIG job file (computed 150.05 × 90.05 mm from 0.05 mm outline stroke; nominal 150 × 90 mm). No job post-patch. |
| C-D2 | Major | BOM U1 note still claimed antenna overhangs board edge. | U1 note updated: fully inboard with 28 × 8 mm copper-free antenna keepout. |
| C-D3 | Minor | BOM `JP_SHUNT` row had no hardware refs; H1–H4 row Value was references; no DNP column. | JP_SHUNT row uses `-` refs with explicit hardware note; H1–H4 Value set `M3 mounting hole`; **DNP column** added (R34/R35/R36/R37 = Yes); BOM regenerated with Item/Qty consistent. |
| C-D4 | Minor | Docs omitted 0.70/0.35 mm via class and J1 shield-tab soldering note; review record stale. | README/fab README document both via classes and the full 0.70/0.35 mm usage (including 3 vias per LPF shunt cap); J1 shield-tab pin-in-paste/hand-solder note added; reviews.md Rev C/D record added. |
| C-D5 | Minor | Project min_clearance/min_track_width were 0.0. | Project/board rules set to 0.20 mm min clearance, 0.25 mm min track, 0.60 mm min via, 0.15 mm annular, 0.19 mm hole clearance, 0.50 mm edge clearance; DRC rerun clean. |

## Rev D first-round findings and resolutions

### Electrical/RF — first round: NOT CLEAN (DRC/ERC were 0)

| # | Severity | Finding | Resolution in Rev D |
|---|---|---|---|
| D-E1 | Blocker | RF-board selection trunks/bypass stubs invalidated filter S-parameters. | RF board re-laid out with the same star-junction 0R selection and short bypass trace as Rev C; R37 added so bypass = R36+R37; filters retuned with 0603HP 2% / C0G 1% and 3 parallel ground vias per shunt cap; analytical prediction documented. |
| D-E2 | Blocker | Delivered "Rev D exciter" was not embodied in root fabrication outputs (root still Rev C 2 m default). | Added explicit `rev-d/exciter/` package: self-contained project copy with R36+R37 fitted, R32–R35 DNP; its own Board/DNP BOM, CPL (includes R36/R37, excludes R32–R35), Gerbers/drill/zips with distinct `k4h818-revd-exciter-*` filenames, KiCad job metadata Rev D/ENIG, DRC/ERC 0; README warns not to use default Rev C BOM/CPL. |
| D-E3 | Major | Same-outline stack orientation left J1 143.9 mm from exciter J2 (or 11 mm offset if rotated); no defined jumper. | RF-board connector roles swapped without changing the symmetric RF path: **right-edge J1 RF IN** at `(146.96,50.5)` sits directly above exciter J2 in the **same top-up orientation**; left-edge J2 is filtered RF OUT. Documented right-angle SMA-SMA RG316 jumper 150 mm, min bend radius 10 mm, looped to the right; 20 mm spacers. |
| D-E4 | Major | RF-board internal filter tracks were 1.0 mm (≈59–61 Ω) vs 1.3 mm feed; controlled-impedance stackup absent. | All RF nets including internal filter sections and bypass now 1.3 mm GCPW with 0.25 mm gaps; project stackup (FR4 1.6 mm, 0.035/1.51/0.035, εr 4.5) and ENIG defined; fab notes require 50 Ω ±10% controlled impedance or VNA verify; nominal ≈52 Ω documented. |
| D-E5 | Minor | Passband/rejection claims were lossless-ideal only; shunt-cap ground inductance significant. | Replaced with finite-Q/tolerance/layout analytical predictions (same table/method as Rev C); 3 parallel ground vias per shunt cap modelled at 0.55 nH; labelled analytical, VNA plan added. |
| D-E6 | Minor | Sparse ground stitching along 117 mm feed for 70 cm. | Dense GCPW fence added along long feed at 8 mm pitch both sides, plus filter-bank and launch stitching vias. |
| D-E7 | Minor | Docs/package inconsistencies: reviews.md stale; J1/J2 values differed BOM vs CPL; bottom-SMA-ground note missing; DNP paste apertures. | Rev C/D review record added; RF-board connector values aligned to `SMA 50R` with silk labels RF IN/RF OUT; fab README documents bottom SMA ground hand-solder; DNP link pads remain pasted intentionally for optional population (CPL excludes them), documented in fab README. |

### DFM/mechanical — first round: NOT CLEAN

| # | Severity | Finding | Resolution in Rev D |
|---|---|---|---|
| D-D1 | Blocker | Coax geometry did not support "short SMA-SMA jumper". | Connector roles swapped: right-edge J1 RF IN aligned above exciter J2; left-edge J2 RF OUT; same top-up orientation; jumper length/type/bend radius and stack diagram documented. |
| D-D2 | Major | 10–12 mm spacers collided with 16 mm C6 on exciter. | Specified four M3 **20 mm** spacers (minimum 18 mm, ≈4 mm clearance over C6); overall stack height ≈23.2 mm documented. |
| D-D3 | Major | Rev D exciter bypass configuration not in root fab outputs. | Dedicated `rev-d/exciter/` package with variant BOM/CPL/Gerbers/drill/README and DRC/ERC 0; distinct filenames; stack docs reference it exclusively. |
| D-D4 | Minor | GCPW impedance optimistic; 1.0 mm filter tracks; sparse stitching. | 1.3 mm everywhere; nominal ≈52 Ω with 50 Ω ±10% fab requirement; dense 8 mm fence and launch/filter stitching; controlled-impedance note in RF-board fab README. |
| D-D5 | Minor | RF-board SMA ground pads inherited thermal relief. | All SMA GND pads set to solid zone connection (`ZONE_CONNECTION_FULL`) on top/bottom; added launch stitching vias/ground bars. |
| D-D6 | Minor | BOM/CPL/fab housekeeping: generic filenames, no DNP/Board columns, connector values mismatch, missing RF-board fab README, stale reviews.md. | Renamed RF-board BOM/CPL to `rf-board-bom.csv` / `rf-board-positions-front.csv` with **Board** and **DNP** columns; connector values aligned to `SMA 50R`; added `rf-board/fabrication/README.md`; review record updated. |

## Rev C / Rev D re-review verdicts

Re-review of the corrected Rev C, Rev D RF board and Rev D exciter packages was performed by the same electrical/RF and DFM/mechanical reviewers.

### Rev C electrical/RF re-review — **CLEAN**

The reviewer re-ran KiCad DRC `--schematic-parity` (0 violations / 0 unconnected / 0 parity) and ERC (0), independently re-simulated the star-junction LPFs with actual PCB geometry and 0.55 nH cap ground return, checked component ratings and verified BOM/CPL/Gerber consistency and the J2 launch. Verdict: **CLEAN — no blocker or major findings remain.**

Minor notes and dispositions:
1. **Datasheet Q is typical, not minimum.** Coilcraft 0603HP lists Q typ at 250 MHz (56 nH 50, 15 nH 48, 12 nH 37), not a guaranteed Q-min; 56 nH Q is lower at 144 MHz (~35–40), so the 2 m loss is modestly optimistic. Docs/README/BOM/schematic relabelled to **Q typ @250 MHz**; the analysis now states expected 2 m loss ~−1.1 dB typical (about −1.05 to −1.2 dB depending on Q(f)) and VNA verification.
2. **2 m MC S11 is statistical.** Claim softened from < −23 dB to a conservative **< −21 dB** over 500-sample ±2% MC (nominal ≈ −35 dB); schematic/README/analysis aligned.
3. **Bypass S11 and GCPW wording.** Bypass S11 quoted as **~−25 dB class at 70 cm** (< −34 dB at 144–148 MHz / < −26 dB at 420–450 MHz) excluding 0R/connector parasitics; GCPW nominal corrected to **≈52 Ω (51.9–52.3 Ω)** on the defined stackup, within the 50 Ω ±10% requirement.

### Rev C DFM/mechanical re-review — **CLEAN**

The reviewer re-ran DRC with `--severity-all --all-track-errors --schematic-parity` (0/0/0) and ERC (0), compared Gerbers/drill/zips to fresh exports and verified zones, title/stackup/job metadata, BOM/CPL/DNP, 3-via shunt-cap geometry, J2 launch, antenna keepout, mounting-hole keepouts and docs. Verdict: **CLEAN — no blocker, major or minor defects remain.**

Non-blocking notes and dispositions:
1. **DNP paste apertures.** R34–R37 remain in F.Paste intentionally for optional hand-population; explicit note added to `fabrication/README.md`.
2. **R37 reference text** grazes an adjacent pad bbox by ~0.005 mm but KiCad silk DRC is 0 and visually clear; no action.
3. **Review record** updated with final verdicts.

### Rev D electrical/RF re-review — **CLEAN**

The reviewer re-ran DRC/ERC on the RF board, exciter variant and root (all 0), verified star-junction topology/continuity, connector role swap (symmetric filters), exciter DNP/BOM/CPL, 1.3 mm RF geometry, 3-via cap returns, 74 RF-board vias, mechanical stack orientation and reproduced the analytical LPF results. Verdict: **CLEAN — no blocker or major findings remain.**

Minor notes and dispositions:
1. **Q typ vs Q-min** — relabelled across BOM/docs; 2 m expected loss restated ~−1.1 dB typical.
2. **Stub length wording / 70 cm S11 margin** — analysis now models the exact **4.675 mm** open stub (4 mm junction bus + 0.675 mm link-pad stub; ~2.7 mm in bypass) and quotes 70 cm MC S11 conservatively as **~−19.2 dB worst case** (~−19 to −20 dB class, nominal ≈ −26 dB), not a hard <-20 dB guarantee. The "1.35 mm" wording was corrected.
3. **Stopband sensitivity to cap ground inductance** — sensitivity note added to `docs/rf-filter-analysis-rev-c.md` and READMEs: ≈55.5 dB at 0.55 nH, ≈52 dB at 0.4 nH, only ≈44 dB with zero added via inductance; three-via bars retained and VNA rejection check required.
4. **Cosmetic/pending docs** — stack-up drawing redrawn with non-overlapping labels, stack height clarified as **23.2 mm between outer PCB faces** (20 mm board-to-board gap), and final verdicts appended here.

### Rev D DFM/mechanical re-review — **CLEAN**

The reviewer re-ran DRC/ERC on the RF board and exciter variant (all 0), verified 26 footprints (22 RF components + 4 holes) / 103 exciter footprints, BOM/CPL/PCB/DNP consistency, 0 vias-in-pads, 74 RF-board vias all 0.70/0.35 mm, launch/filter geometry, mechanical stack, distinct filenames, KiCad-generated job metadata and zip hashes. Verdict: **CLEAN — no blocker or major findings remain.**

Minor housekeeping notes and dispositions:
1. **RF-board `.kicad_pro` rules were zero** — set to min clearance 0.20 mm, min track 0.25 mm, via 0.60/0.15 mm, hole 0.19 mm, hole-to-hole 0.25 mm, edge 0.50 mm; DRC still 0.
2. **Exciter copy metadata** — `.kicad_pro` meta filename updated to `k4h818-revd-exciter.kicad_pro`; stray root-named `.kicad_prl` removed. Variant plots are byte-identical to root because the bare PCB geometry is the same; the variant is defined by DNP flags/BOM/CPL and documented as such.
3. **RF-board footprint library** — `Radio.pretty` copied into `rev-d/rf-board/footprints/` and `fp-lib-table` updated for self-contained distribution.
4. **Reviews record** updated with final verdicts.

### Final status

All four re-reviews returned **CLEAN**: Rev C electrical/RF, Rev C DFM/mechanical, Rev D electrical/RF, Rev D DFM/mechanical. KiCad 9.0.2 evidence: Rev C [`drc-rev-c.json`](drc-rev-c.json) / [`erc-rev-c.json`](erc-rev-c.json), Rev D RF board [`drc-rev-d-rf.json`](../rev-d/rf-board/docs/drc-rev-d-rf.json) / [`erc-rev-d-rf.json`](../rev-d/rf-board/docs/erc-rev-d-rf.json), Rev D exciter variant [`drc-rev-d-exciter.json`](../rev-d/exciter/docs/drc-rev-d-exciter.json) / [`erc-rev-d-exciter.json`](../rev-d/exciter/docs/erc-rev-d-exciter.json). These are design/DFM reviews only; hardware is not yet fabricated or bench-tested.
