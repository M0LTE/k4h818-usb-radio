# Fabrication package — K4H818 USB radio Rev A

- **PCB:** 2-layer, 120 × 80 mm, FR4 1.6 mm, 1 oz copper, min track 0.25 mm, min clearance 0.20 mm, via 0.60/0.30 mm.
- **Gerbers:** `gerbers/`; use `k4h818-usb-radio-fab.zip` (flat zip with Gerbers + drill files, easiest for fab upload) or `k4h818-usb-radio-gerbers.zip` (foldered archive).
- **Drill:** `drill/k4h818-usb-radio-PTH.drl` and `-NPTH.drl` (Excellon, mm).
- **CPL:** `positions-front.csv` (KiCad CSV, mm, top side only; U1 is a socketed module and is not placed by the assembler).
- **BOM:** `bom.csv` (assembly BOM with Mouser UK numbers where applicable).
- **Order notes:** J1/J2 are 1×22 female headers; U1 (ESP32-S3-DevKitC-1-N32R16V) plugs into them after assembly. U2 (K4H818) is not stocked by Mouser UK. No on-board harmonic filter or ESD protection is included.
- **DRC:** `kicad-cli pcb drc --format json` reports 0 violations and 0 unconnected items.
