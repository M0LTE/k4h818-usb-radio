# Rough cost planning — Rev C and Rev D (GBP, ex-VAT)

These are **rough planning numbers**, not quotes. They assume small-batch 2-layer 150 × 90 mm FR4/ENIG boards from a low-cost fab and UK/China small-batch SMT assembly, 50–100 board quantities unless stated, and exclude VAT, shipping, import duty, test fixtures, rework and design labour (the design is open source). K4H818 pricing/availability is volatile: Kits 4 Hams lists $30 and stock may be limited, so the module dominates the BOM and should be re-quoted before ordering.

## One-time / order NRE vs unit cost

| Item | Rev C | Rev D (stack, 2 board types) |
|---|---|---|
| Design files/licence | £0 (open source) | £0 (open source) |
| Bare-board tooling/setup | £0 incremental (standard 2-layer; per-piece price only) | £0 incremental (same outline/stackup; per-piece price only) |
| Stencil(s) | £15–30 per order | £30–60 (exciter + RF board) |
| SMT line setup/programming/feeders | £60–150 per board type/order | £120–300 for two board types/order |
| Optional test/QA jig | £0–100 | £0–100 |
| **One-time NRE per order (typical)** | **£60–180** | **£135–360** (two board types; less if combined in one assembly order) |
| NRE amortised over 50–100 boards | **~£0.6–3.6/board** | **~£1.4–7.2/stack** (~£0.7–3.6 per board type) |
| NRE amortised over 5 prototypes | **~£12–36/board** | **~£27–72/stack** |

## Unit cost at 50–100 boards

| Build | PCB | BOM/parts | Assembly labour + test | NRE share | **Rough total/board** |
|---|---|---|---|---|---|
| **Rev C** (exciter + onboard 2 m/70 cm LPFs, one board) | £3–5 | £50–65 (K4H818 ≈ £24 dominates) | £4–8 | £0.6–3.6 | **~£57–82** (planning ~£60–75) |
| **Rev D exciter** (Rev C board, bypass variant R36+R37 fitted) | £3–5 | £50–65 (same parts, 0R links negligible) | £4–8 | £0.6–3.6 if run with/alongside Rev C; add ~£1–3 if separate variant setup | **~£58–85** (planning ~£60–76) |
| **Rev D RF board** (passive dual LPF, 18 fitted parts + 4 holes) | £3–5 | £7–12 (2 SMA £3–4, 6× 0603HP £3–4.5, 8× C0G £0.7–1.3, 0R links) | £2–4 | £0.6–3.6 | **~£13–25** (planning ~£13–20) |
| **Rev D stack** (exciter + RF board + 4× 20 mm M3 spacers + 150 mm SMA-SMA RG316 jumper) | £6–10 (2 boards) | £57–77 (plus spacers/jumper ~£2–4) | £6–12 (two boards) | £1.4–7.2 | **~£70–110** (planning ~£70–95) |

Notes:
- PCB prototype prices for 5 pieces are typically **£35–60 per board type** (plus stencils/assembly NRE); the batch per-board PCB estimates above assume 50–100.
- Rev D uses **two board designs** (exciter + RF board), so it has two stencils, two assembly programs and two PCB line items. Sharing a single assembly order reduces handling/shipping but not the second program/feeders.
- Optional future **2 W/5 W PA + T/R switch** (not populated in this passive Rev D revision): add roughly £20–45/board for PA devices, switch/relay, bias/control and heatsink/coax, plus a third board type and its NRE. Treat as a separate future revision, not included above.
- The LPF change to Coilcraft 0603HP 2% and KEMET C0G 1% adds only roughly £2–4/board vs generic 5% parts and is already included in the BOM estimates.
- Rev A/Rev B are obsolete and not priced separately; Rev B is preserved in git history/blog. Rev B was similar to the Rev C exciter board without onboard LPFs/antenna keepout, so its BOM cost would be similar (slightly lower parts, same K4H818/ESP32/power chain).
- K4H818 is rated 200 mW typical after an external LPF (below the 2 W ideal target); the PA is the main future cost/yield driver.
