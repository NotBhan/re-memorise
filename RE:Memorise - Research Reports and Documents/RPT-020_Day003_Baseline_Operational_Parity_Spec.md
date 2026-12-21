# `RPT-020`: Day 4 Baseline Operational Parity Specification (`BL-01`..`BL-05`, Controls & `Hope-CMS`)

- **Report ID:** `RPT-020`
- **Date:** 2026-12-10 (`Day 003`, Working Session Day 4 Workstream B)
- **Authoring Context:** Closes **Criterion `#8`** (`Baseline operational parity`) in specification form (`Spec Verified; Code Unbuilt Pending P01`) alongside [`RPT-019`](RPT-019_Day003_Secondary_Baseline_Equation_Audits.md) (`Criterion #4`), without lifting `P00` Gate `#12` (`HOLD`), unlocking `P01`, or creating `.py` files inside frozen directories.
- **Authoritative Governing Spec:** [`docs/specifications/p00_baseline_operational_parity_spec.md`](../docs/specifications/p00_baseline_operational_parity_spec.md)
- **Linked Governance & Evidence:** [`RPT-008`](RPT-008_P00_Completion_Gate_Assessment.md), [`RPT-013`](RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md), [`RPT-016`](RPT-016_RPT008_Independent_Evidence_Audit.md), [`RPT-017`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md), [`RPT-018`](RPT-018_P00_Gate12_Owner_Decision_Packet.md), [`RPT-019`](RPT-019_Day003_Secondary_Baseline_Equation_Audits.md)

---

## 1. Purpose & Methodology

[`RPT-016`](RPT-016_RPT008_Independent_Evidence_Audit.md) and [`RPT-017`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md) kept Gate Criterion `#8` marked **Incomplete Evidence** because `BL-01`..`BL-05`, their mechanistic negative controls (`Engram`, `TTT-KV`, `Universal Transformer`, `Edge-Swap`, `Fresh-Init`, `Hope-CMS Rate-Equalized`), and continual-learning comparators (`ER`, `DER++`, `A-GEM`, `EWC`, `SI`, `CBP`) lacked exact integer hidden sizes, `<= +/- 5%` parameter verification, unified mutable-byte packing formulas, and analytical FLOP counts.

During Day 4 (`2026-12-10`), exact closed-form layer sizing and arithmetic FLOP verification (`2 * MACs` + normalization/gating ops) were solved and verified via Python structural checks over `[obs_vec_f32 (64), obs_mask_f32 (64)] => d_in = 128`, common `d_out = 24`, and outer parameter target `P_target = 100,000` (`[95,000, 105,000]`). Zero `.py` files were written to `src/`, `tests/`, or `experiments/`.

---

## 2. Executive Verification Summary

| System Family | Verified Parameter Range | Band Deviation vs. `100,000` | Verified Mutable Byte Footprint (`Byte Parity`) | Forward FLOPs / Step Range | Update FLOPs / Step Range |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **`BL-01` (3H ResMLP)** | `100,069` | `+0.07%` | `0 B` (`0f`) | `200,488` | `0` |
| **`BL-02a` (`GRU` `h=64/96/128`)** | `99,923`..`99,983` | `-0.08%`..`-0.02%` | `256 B`, `384 B`, `512 B` | `200,262`..`200,578` | `0` (state update inside fwd) |
| **`BL-02b` (`Mamba-CPU` `NoConv`)** | `99,940`..`100,039` | `-0.06%`..`+0.04%` | `256 B`..`16,384 B` (`N=1,4,16,64`) | `200,048`..`208,310` | `387`..`24,768` |
| **`BL-02b` (`Mamba-CPU` `Conv4`)** | `99,984`..`100,041` | `-0.02%`..`+0.04%` | `1,024 B`..`16,384 B` (`N=1,13,61`) | `200,044`..`207,802` | `643`..`23,863` |
| **`BL-02c/d` (`DeltaNet`/`TTT-KV`)** | `99,565`..`99,694` | `-0.43%`..`-0.31%` | `256 B`..`16,384 B` (`d_mat=8..64`) | `199,617`..`207,843` | `280`..`16,576` |
| **`BL-03a` (`KV-NoLink` / `DNC`)** | `100,099` | `+0.10%` | `256 B`..`16,384 B` (`N=2..128` / `6..49`) | `200,229`..`207,789` | `104`..`15,974` |
| **`BL-03b` (`Engram` Static LUT)** | `99,947` | `-0.05%` | `0 B` online (`64 KB` frozen LUT in `P`) | `166,846` | `0` |
| **`BL-04` (`ER`/`DER++`/`A-GEM`/`EWC`/`SI`/`CBP`)** | `100,111` | `+0.11%` | `2,848 B` (`CBP`)..`16,224 B` (`ER`/`DER++`/`EWC`/`SI`); Uncapped `1,173.2 KB` / `1,564.2 KB` | `200,198` | `3,672` (`EWC`/`SI`) .. `~2.40M` (full `ER`) |
| **`BL-05` (`JEPA` Context+Pred)** | `100,019` | `+0.02%` | `0 B` online | `200,014` | `0` |
| **`BL-05-UT` (`UT` `K_iter=1..8`)** | `99,320` | `-0.68%` | `0 B` cross-session | `782,488`..`6,023,052` | `0` |
| **`Hope-CMS` (`C=(1,10,50)`)** | `99,952` | `-0.05%` | `93.38 KB/band` (`280.15 KB` total) | `200,426` | `105,468` (amortized; `3.00` single-band updates vs. `1.12` amortized = `2.68x` at `(1,1,1)` = `282,504` FLOPs; unscaled `C=(1,10,50)` rejected on `E00.6` support-step clock per `ADR-013`) |

Every specified configuration lies within **`[-0.68%, +0.11%]`** of `P_target = 100,000`, giving an `8x` tighter margin than the charter `<= +/- 5%` boundary.

---

## 3. Three Structural Validity Findings Resolved by Operationalization

1. **Mamba Causal-Conv Buffer (`+192f = 768 B`) Under Joint Mutable-Byte Parity:** Keeping `d_conv = 4` on `d_inner = 64` retains `3 * 64 = 192` floats of raw short-horizon observations between steps, disqualifying `BL-02b` from `0.25 KB` (`64f`) parity and reducing maximum state rank `d_state` at `{1, 4, 16} KB` from `{4, 16, 64}` to `{1, 13, 61}`. Separating default **vector-step `d_conv = 1` (`NoConv`)** from an explicit `Conv4` short-window control keeps capacity curves clean across `0.25..16 KB`.
2. **`BL-04` Small-Byte Infeasibility Discovery (`0.25 / 1 KB`):** Under honest joint mutable accounting where both test-time adapted weights (`head = 408f`, `adp+head = 712f`) and replay/importance buffers share `C_byte`, **`ER`, `DER++`, `A-GEM`, `EWC`, and `SI` cannot execute inside `0.25 KB (64f)` or `1 KB (256f)`** on this `100K` trunk (`128->249->249->16->16->24`). Furthermore, `EWC (head 4,896 B)` and `SI (head 6,528 B)` only fit at **`16 KB`**, while `CBP` (`2,848 B`) fits at `4 KB`. Documenting these exact cutoffs stops replay/Fisher baselines from gaining covert capacity advantages.
3. **`BL-03b` Static LUT Inside `P` vs. Mutable `M_t`:** Including the frozen `512 x 32` (`16,384` float) lookup table inside outer parameter count `P = 99,947` preserves parameter parity (`-0.05%`) while maintaining strict `0 B` online adaptation (`BL-03b` cannot learn novel post-meta-train facts across `session_boundary`).

---

## 4. Gate `#8` Transition Assessment (`D5 Option A` Closed in Spec Form)

- Under [`RPT-018`](RPT-018_P00_Gate12_Owner_Decision_Packet.md), owner ballot item `D5` offered Option A (`complete concrete <= +/- 5% baseline specs inside P00`) vs. Option B (`defer to P01 G1`).
- **Status After `RPT-020`:** Criterion `#8` advances from **`Incomplete Evidence`** to **`Spec Verified (Code Unbuilt Pending P01)`**. Actual module construction, runtime parity assertions, and CPU timing remain locked inside `src/` and `tests/` until the owner accepts Gate `#12` (unlocking `P01`) and separately lifts `Implementation Scope: FROZEN`.
