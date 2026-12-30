# Fabrication package — K4H818 USB-C data radio, Rev B

- **PCB:** 120 × 80 mm, 2-layer FR4, 1.6 mm, 1 oz copper, ENIG recommended.
- **Minimums:** 0.25 mm signal traces, 0.30 mm bottom power routing, 0.5–1.0 mm local power/VPA links, 0.20 mm clearance, 0.60/0.30 mm vias, 3.0 mm RF microstrip.
- **RF:** 3.0 mm top microstrip (~50 Ω nominal on 1.6 mm FR4 / 1 oz), continuous B.Cu ground, F.Cu pour keepout, GND via fence, taper into the SMA pad. Specify **50 Ω ±10% controlled impedance** or verify the chosen stackup with a VNA. An **external band-specific low-pass filter is mandatory** between J2 and any antenna.
- **Gerbers:** `gerbers/`; use `k4h818-usb-radio-fab.zip` (flat zip with Gerbers + drill files, easiest for fab upload) or `k4h818-usb-radio-gerbers.zip` (foldered archive including drill maps).
- **Job file:** `gerbers/k4h818-usb-radio-job.gbrjob` (Revision B, ENIG, 2 layers, 1.6 mm).
- **Drill:** `drill/k4h818-usb-radio-PTH.drl` and `-NPTH.drl` (Excellon, mm), with drill maps.
- **CPL:** `positions-front.csv` (top-side SMD only, mm, KiCad CSV). Excludes hand-solder through-hole/mechanical parts (C6, J3, JP1, JP2, SW1, SW2) and mounting holes. Includes U1, U2, J1, J2, U3–U6, L1, D1–D4, F1/F2 and 0805 passives.
- **BOM:** `bom.csv` — 79 board components, 2 jumper shunts, 4 mounting holes; Mouser UK numbers where applicable. U2 K4H818 is not stocked by Mouser UK (order from Kits 4 Hams; out of stock to mid-Jan 2027). Shunts are not PCB footprints (one for JP1, one spare/JP2).
- **DRC/ERC:** KiCad 9.0.2 `pcb drc --schematic-parity` = 0 violations / 0 unconnected / 0 parity; `sch erc` = 0 violations. Reports in `docs/drc-rev-b.json` and `docs/erc-rev-b.json`.

## Assembly notes

- **Reflow SMD:** U1 ESP32-S3-WROOM-1-N16R8 (castellated), U2 K4H818 (castellated), J1 USB-C, U4 TPS61022 VQFN-7 2×2 mm 0.5 mm pitch, U3/U5/U6 SOT-23/SOT-23-5/SOT-23-6, U6, L1, D1–D4, F1/F2 and all 0805 passives. Stencil paste for U4 and U1 thermal pad is already in the paste layers; keep apertures clean.
- **Hand-solder / mechanical:** C6 1000 µF radial, J3 terminal block, JP1/JP2 headers and SW1/SW2 tactile switches. **J2 SMA** is an edge-launch top-SMD part included in the CPL for its top pads, but it also has **bottom SMD ground pads with B.Paste**; hand-solder the bottom lands after top reflow, or use double-sided reflow.
- **J1 USB-C:** standard GCT USB4105 footprint with plated through-hole shield slots and 0.65 mm NPTH locating pegs (~0.194 mm NPTH-to-pad copper clearance). Confirm the fab supports routed/plated slots and this clearance; adjust the footprint or ask the fab if not.
- **Mounting holes:** H1–H4 are 3.2 mm NPTH for M3 screws, with 6.6 mm square copper/track/via keepouts under the screw heads. Hardware not supplied.
- **Antenna:** U1 antenna overhangs the top board edge; top/bottom copper is pulled back 1.0 mm from that edge over the antenna width. Keep the overhang clear of metal/enclosures.
- **Thermal/current:** U3 AP2112K is a 600 mA SOT-23-5 LDO; disable ESP32 WiFi/BT in firmware to limit dissipation. F1/F2 are 0.75 A-hold PTCs (1.5 A trip); K4H818 TX is 220 mA, so a default 500 mA USB-C port is adequate. Use external 5 V on J3 for bench work or higher loads. U4 EN=MODE=VSYS selects forced PWM at ~5 V (pass-through above 5 V).
- **No speech codec or analog interface:** native USB-C on U1 carries UAC1 audio + CDC; software PTT/RSSI as documented in the main README.

## Known limitations / checks before ordering

- 25 kHz wideband operation, 8 kHz audio flatness and K4H818 MIC sensitivity are not yet bench-verified.
- K4H818 is 200 mW typical (after external LPF) and out of stock to mid-Jan 2027; no 2 W PA on board.
- Stock SA868S is 12.5 kHz only and is **not** a drop-in equivalent: it needs a PD pull-up (open-drain Q3 leaves PD floating = sleep), its Audio ON pin differs from K4H818 COS, and high power (~1 A) exceeds the 0.75 A PTC; see main README.
- Confirm controlled-impedance stackup, J1 plated slots, J2 bottom pads and antenna copper pullback with your fab/assembler.
