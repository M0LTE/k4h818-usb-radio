# Rev C / Rev D RF LPF analytical prediction

This note records the **analytical ABCD transmission-line model** used to size the two onboard 7-element low-pass filters after the Rev C electrical/RF review identified that the original claims were lossless-ideal LC results and ignored layout stubs, finite inductor Q, tolerances and shunt-cap ground inductance.

## Topology and model

- 7-element C-L-C-L-C-L-C Chebyshev low-pass in each branch, 50 Ω system.
- Star-junction 0R selection at the common input/output nodes. The remaining open stub is the 4 mm vertical junction bus plus ≈0.675 mm link-pad stub = **4.675 mm** at each junction (≈2.675 mm in bypass mode); modelled explicitly. The previous 32 mm selection trunks and long bypass stubs were removed.
- Layout feed lines included explicitly: 1.3 mm GCPW, Z0 ≈ 53 Ω, εeff ≈ 2.85, with the actual branch feed lengths (≈16.95 mm before the first shunt C and ≈17.53 mm after the last shunt C for 2 m; ≈15.95 mm / ≈16.53 mm for 70 cm) and 1.5125 mm element-to-element lines.
- Shunt-cap ground return modelled as **0.55 nH** series inductance, representing three parallel 0.70/0.35 mm vias directly beside each shunt-cap ground pad plus the short top copper bar. The old single-via 1.2 mm trace was ≈1.2–1.5 nH and substantially degraded the 70 cm passband.
- Capacitors: ideal C + ESR from Q = 500.
- Inductors: finite-Q series loss using **Coilcraft 0603HP Q typ at 250 MHz** from the datasheet (the 0603HP table does not specify a Q-min):
  - 2 m: 56 nH (`0603HP-56NXGRW`, Q typ 50 @250 MHz), used for L2/L3/L4. **Caveat:** the 56 nH Q curve is lower at 144 MHz (~35–40); using Q=35–40 gives 2 m S21 ≈ −1.09 to −1.24 dB nominal, so expect ~−1.1 dB typical (about −1.05 to −1.2 dB depending on Q(f)). The planned VNA check covers this.
  - 70 cm: 15 nH (`0603HP-15NXGRW`, Q typ 48 @250 MHz) for L5/L7; 12 nH (`0603HP-12NXGRW`, Q typ 37 @250 MHz) for L6. At 420–450 MHz the actual Q is higher than the 250 MHz figure, so this is conservative for 70 cm.
- Tolerances: ±2% inductors and ±1% C0G capacitors (9.1 pF ±0.1 pF, equivalent to ≈1.1%); 500-sample Monte Carlo with all seven elements varied independently. A ±3% inductor / ±1% capacitor run is also recorded below to show margin if only 3% parts are stocked.
- Model includes 0.03 Ω per 0R link. It does **not** include connector loss, the long 117 mm RF-board feed line, copper/dielectric loss, component parasitic capacitance or full-wave discontinuity effects. It is an engineering prediction, **not** measured data or a full-wave EM result; bench VNA verification is required on the first build.

## Component values (Rev C and Rev D RF board)

| Branch | Shunt C1/C7 | Shunt C3/C5 | Series L1/L3 | Centre L2 |
|---|---|---|---|---|
| 2 m | C26/C29 **27 pF** | C27/C28 **56 pF** | L2/L4 **56 nH** | L3 **56 nH** |
| 70 cm | C30/C33 **9.1 pF** | C31/C32 **22 pF** | L5/L7 **15 nH** | L6 **12 nH** |

Selection links: R32/R33 = 2 m (fitted by default); R34/R35 = 70 cm; R36+R37 = bypass/external LPF. Fit only one branch or the bypass pair.

## Results at 0.55 nH shunt-cap ground inductance

| Band / metric | Nominal | Monte Carlo ±2% L / ±1% C (500 samples) | Monte Carlo ±3% L / ±1% C (500 samples) |
|---|---|---|---|
| 2 m 144–148 MHz S21 min (at Qtyp@250 MHz; expect ~−1.1 dB typical at 144 MHz with Q(f)) | −0.89 dB | **−0.95 dB** (one model run; ~−1.05 to −1.2 dB with 144 MHz Q) | −0.98 dB (same caveat) |
| 2 m 144–148 MHz S11 max | ≈ −35 dB (model; exact-stub run −40.2 dB) | **< −21 dB** conservative across runs (exact-stub MC −23.4 dB) | −20.3 dB (no-stub run) |
| 2 m 288–296 MHz rejection (S21 max) | 53.98 dB | **53.13 dB** | 53.03 dB |
| 70 cm 420–450 MHz S21 min | −0.92 dB | **−0.96 dB** | −0.97 dB (no-stub run) |
| 70 cm 420–450 MHz S11 max | −26.4 dB | **−19.2 dB** (exact stub; one run −19.98 dB) | −16.8 dB (exact stub, ±3% L; 2% parts required) |
| 70 cm 840–900 MHz rejection (S21 max, Lg=0.55 nH) | 55.5 dB | **54.6 dB** | 54.6 dB (no-stub run) |

Passband S21 variation across the MC samples is small: 2 m about −0.95 to −0.78 dB at Qtyp@250 MHz (expect ~−1.05 to −1.2 dB at 144 MHz with Q(f)); 70 cm −0.96 to −0.72 dB.

**Stopband sensitivity note:** the 70 cm 840–900 MHz rejection depends strongly on the shunt-cap ground return inductance. The model gives ≈55.5 dB at 0.55 nH, ≈52 dB at 0.4 nH, and only ≈44 dB with zero added via inductance; the three-via/0.8 mm bar design is therefore essential and rejection must be checked on the first built board.

Bypass path (star junction, R36+R37 fitted, 18.55 mm bypass line + 0R links, no filter): 144–148 MHz S21 ≈ −0.006 dB, S11 max −37.3 dB; 420–450 MHz S21 ≈ −0.012 dB, S11 max −28.3 dB at the LC model level. Including the U2/J2 feed and star stubs gives S11 ≈ −35.5 dB @148 MHz and ≈ −26.1 dB @450 MHz; 0R-link/connector parasitics (a few ohms reactance at 430 MHz) are not modelled, so quote the bypass return loss as ~−25 dB class at 70 cm.

## Disposition of prior review findings

- **Open stubs / selection trunks:** removed; 0R links now sit at common star junctions. Remaining open stub is the 4 mm junction bus + ≈0.675 mm link-pad stub (~4.7 mm at each junction; ~2.7 mm in bypass), included in the model. Bypass is a single short trace.
- **Lossless-only claims:** replaced with the finite-Q/tolerance/layout prediction above and labelled as analytical, not measured.
- **70 cm 450 MHz margin:** retuned with higher-Q 0603HP 2% inductors, 1% C0G capacitors and 3-via cap ground returns; worst-case S11 improved from the original ≈−12 dB class to ≈−19 to −20 dB in the ±2% MC with exact stubs (≈−17 dB with ±3% inductors, so 2% parts are specified).
- **Ground return inductance:** each shunt capacitor now has three parallel 0.70/0.35 mm vias immediately beside its ground pad on a short 0.8 mm top copper bar.
- **Impedance claim:** corrected to ≈52 Ω nominal (51.9–52.3 Ω by 2-D field solve on the 1.6 mm FR4 stackup, εr 4.5, 0.035 mm copper); fabrication requires 50 Ω ±10% controlled impedance with the chosen stackup or VNA verification. All RF nets, including internal filter sections, are 1.3 mm wide with 0.25 mm gaps.

## Bench verification plan

1. VNA (or nanoVNA with SOLT calibration) S21/S11 on a bare RF board with 50 Ω terminations and each branch selected.
2. Measure 2 m 144–148 MHz and 70 cm 420–450 MHz passband loss/return loss; measure 288–296 MHz and 840–900 MHz rejection.
3. Compare against the table above; retune only if measured passband edge loss/return loss misses the system link budget.
4. Verify exciter output power at J2 in bypass mode and after the stacked LPFs into a dummy load.
