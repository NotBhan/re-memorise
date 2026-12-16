# P00 Baseline Operational Parity Specification (`BL-01`..`BL-05`, Controls & `Hope-CMS`)

> **Work Package:** `P00.6` (Criterion `#8` Operational Closing Specification)  
> **Companion Specifications:** [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md), [`p00_synthetic_task_schemas.md`](p00_synthetic_task_schemas.md), [`p00_metric_operationalization.md`](p00_metric_operationalization.md), [`p00_compute_feasibility.md`](p00_compute_feasibility.md)  
> **Formal Audit Report:** [`RPT-020`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md)  
> **Governance Posture:** Specification document only. Contains **zero executable code**. `Implementation Scope: FROZEN` (`src/`, `tests/`, `experiments/` free of `.py` files until separately authorized).  
> **Epistemic Status:** `Spec Verified (Math Audit Complete; Code Unbuilt Pending P01)`

---

## 1. Shared Tensor Contract & Four-Axis Parity Rules

All mandatory baseline families (`BL-01`..`BL-05`), mechanistic controls (`BL-02c` DeltaNet, `BL-02d` TTT-KV, `BL-03b` Engram, `BL-05-UT` Universal Transformer), continual-learning algorithms (`ER`, `DER++`, `A-GEM`, `EWC`, `SI`, `CBP`), and `E00.6` probe (`Hope-CMS`) operate over the unified float32 synthetic task interface defined in [`p00_synthetic_task_schemas.md`](p00_synthetic_task_schemas.md):

1. **Common Input/Output Dimensions (`d_in = 128`, `d_out = 24`):**
   - Step input concatenates `[obs_vec_f32 (64), obs_mask_f32 (64)]` (`128` float32 channels) for observation/query steps (`obs_mask_f32` is `1.0` on revealed slots and `0.0` on masked/unobserved slots; model-visible inputs never read `split_tag` or `verifier_oracle`).
   - Output readout head maps final trunk representation to `d_out = 24` float32 logits/coordinates covering all `E00.1`..`E00.6` targets (`32d` -> `24d` class/entity heads padded or sliced per task head wrapper without adding extra hidden layers).
2. **Axis 1 -- Outer Parameter Parity (`P_target = 100,000`, Band `[95,000, 105,000]`):**
   - Every evaluated system must keep total outer trainable parameters (including embedding tables, lookup tables used by `BL-03b`, encoder, backbone, LayerNorm/RMSNorm affine terms, and readout head) within `<= +/- 5%` of `P_target = 100,000`.
   - When an architecture increases persistent state width (`d_state`, `d_mat`, `h`), feedforward width (`d_ff` or `h_mid`) is trimmed monotonically so total parameters remain within `[99,320, 100,111]` (`-0.68%` to `+0.11%`).
3. **Axis 2 -- Unified Mutable State Byte Parity (`Charter Part II §7` / `ADR-003`, `0.25 / 1 / 4 / 16 KB`):**
   - Mutable float32 state counted at evaluation time includes:
     $$\text{Bytes}_{\text{mut}} = 4 \times \big(\dim(z_t) + \dim(M_t) + \dim(\Delta\theta_{\text{adapt}}) + \dim(B_{\text{opt/FIFO/linkage}})\big)$$
   - Any ring buffer (`BL-02b` causal `conv1d` state), previous-step read feedback vector (`BL-03a` `r_{t-1}`), fast-weight matrix (`BL-02c`/`BL-02d` `S_t`), Fisher/path-integral accumulator (`BL-04` `EWC`/`SI`), or raw replay item (`ER`/`DER++`/`A-GEM`) that persists across steps must sit inside the same `C_byte in {256, 1024, 4096, 16384}` bytes (`{64, 256, 1024, 4096}` float32 scalars), or else be explicitly labeled **Unconstrained Buffer Control**.
   - At every `session_boundary` flag (`E00.1`, `E00.4`), transient recurrent working buffers that do not belong to persistent consolidated storage (`z_t` / `M_t`) are hard-zeroed as required by `E00.1` and verified by checksum assertions in `P01`.
4. **Axis 3 -- Analytical Per-Step Compute Parity (`FLOPs = 2 * MACs` + Gate/Norm Overhead):**
   - Linear layers `Linear(a, b, bias=True)` contribute `a*b + b` parameters and `2*a*b + b` forward FLOPs; `LayerNorm(d)` contributes `2*d` params and `5*d` FLOPs; `RMSNorm(d)` contributes `d` params and `4*d` FLOPs; `GELU`/`SiLU` elementwise nonlinearities contribute `1` op per hidden unit beyond matmul bias adds (`~6*d` when summed with residual addition + LN).
   - Both `FLOPs_fwd` (inference pass) and `FLOPs_upd` (online test-time state/fast-weight/replay update) are logged separately per step (`Update Efficiency` metric, `ADR-004`).
5. **Axis 4 -- Update Opportunity Parity:**
   - Outer meta-training budgets (meta-epochs, optimizer steps, and world stream exposure across `worlds 0-99`) are held identical per protocol.
   - At evaluation time, non-adapting controls (`BL-01`, `BL-03b` static LUT, `BL-05` frozen predictor, `BL-05-UT` multi-pass loop) run strictly zero test-time parameter/buffer updates; test-time update methods (`BL-02c/d`, `BL-03a`, `BL-04`, `Hope-CMS`) declare exactly which state tensors change per observation step.

---

## 2. Verified Integer Architecture Topologies (`100K +/- 1%`)

All exact parameter counts and FLOP totals below were verified directly via Python structural arithmetic on the exact layer equations of each audited paper (`LIT-01`..`LIT-30` in [`VERIFIED_LITERATURE_LEDGER.md`](../literature/VERIFIED_LITERATURE_LEDGER.md)).

### 2.1 `BL-01`, `BL-02a..d`, `BL-03a..b`, `BL-04`, `BL-05`, `BL-05-UT`, `Hope-CMS` Master Table

| Model ID | Architectural Spec (`d_in=128`, `d_out=24`) | Exact Params `P` | Delta vs `100K` | Persistent State Floats (`Bytes`) | Forward FLOPs/Step | Online Update FLOPs/Step |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **`BL-01`** | 3-Hidden Residual MLP: `128->187->187->187->24` (`LN` + `GELU`) | `100,069` | `+0.07%` | `0f` (`0 B`) | `200,488` | `0` |
| **`BL-02a` (`h=64`)** | `128->64+LN` + `GRU(64, 64)` + ResFFN (`h_mid=503`) + `head` | `99,983` | `-0.02%` | `64f` (`256 B`) | `200,262` | `0` (`h_t` in fwd) |
| **`BL-02a` (`h=96`)** | `128->64+LN` + `GRU(64, 96)` + ResFFN (`h_mid=219`) + `head` | `99,923` | `-0.08%` | `96f` (`384 B`) | `200,302` | `0` (`h_t` in fwd) |
| **`BL-02a` (`h=128`)** | `128->64+LN` + `GRU(64, 128)` + ResFFN (`h_mid=53`) + `head` | `99,981` | `-0.02%` | `128f` (`512 B`) | `200,578` | `0` (`h_t` in fwd) |
| **`BL-02b` (`NoConv`, `N=1`)** | `Mamba-CPU`: `d=64`, `dt_rank=8`, `d_conv=1`, `d_ff=588` | `99,940` | `-0.06%` | `64f` (`256 B`) | `200,048` | `387` |
| **`BL-02b` (`NoConv`, `N=4`)** | `Mamba-CPU`: `d=64`, `dt_rank=8`, `d_conv=1`, `d_ff=584` | `100,000` | `+0.00%` | `256f` (`1,024 B`) | `200,552` | `1,548` |
| **`BL-02b` (`NoConv`, `N=16`)** | `Mamba-CPU`: `d=64`, `dt_rank=8`, `d_conv=1`, `d_ff=566` | `99,982` | `-0.02%` | `1,024f` (`4,096 B`) | `202,052` | `6,192` |
| **`BL-02b` (`NoConv`, `N=64`)** | `Mamba-CPU`: `d=64`, `dt_rank=8`, `d_conv=1`, `d_ff=495` | `100,039` | `+0.04%` | `4,096f` (`16,384 B`) | `208,310` | `24,768` |
| **`BL-02b` (`Conv4`, `N=13`)** | `Mamba-CPU`: `d=64`, `d_conv=4` (`+192f` ring buffer), `d_ff=568` | `99,984` | `-0.02%` | `1,024f` (`4,096 B`) | `201,544` | `5,287` |
| **`BL-02b` (`Conv4`, `N=61`)** | `Mamba-CPU`: `d=64`, `d_conv=4` (`+192f` ring buffer), `d_ff=497` | `100,041` | `+0.04%` | `4,096f` (`16,384 B`) | `207,802` | `23,863` |
| **`BL-02c/d` (`d_mat=8`)** | `DeltaNet`/`TTT-KV`: `d_m=96`, `S_t` `8x8`, `d_ff=420` | `99,613` | `-0.39%` | `64f` (`256 B`) | `199,617` | `280` |
| **`BL-02c/d` (`d_mat=16`)** | `DeltaNet`/`TTT-KV`: `d_m=96`, `S_t` `16x16`, `d_ff=404` | `99,597` | `-0.40%` | `256f` (`1,024 B`) | `199,969` | `1,072` |
| **`BL-02c/d` (`d_mat=32`)** | `DeltaNet`/`TTT-KV`: `d_m=96`, `S_t` `32x32`, `d_ff=372` | `99,565` | `-0.43%` | `1,024f` (`4,096 B`) | `201,441` | `4,192` |
| **`BL-02c/d` (`d_mat=64`)** | `DeltaNet`/`TTT-KV`: `d_m=96`, `S_t` `64x64`, `d_ff=309` | `99,694` | `-0.31%` | `4,096f` (`16,384 B`) | `207,843` | `16,576` |
| **`BL-03a` (`KV-NoLink`)** | Controller `h_c=218`, `32f/slot` (`14k+16v+2meta`), `N in {2,8,32,128}` | `100,099` | `+0.10%` | `64..4,096f` (`0.25..16 KB`) | `200,229..207,789` | `104..4,496` |
| **`BL-03a` (`Full-DNC`)** | Controller `h_c=218`, `N^2 + 32N` (`L_t, p_t, u_t, w^r, w^w`), `N in {6,19,49}` | `100,099` | `+0.10%` | `228 / 969 / 3,969f` (`<= 1/4/16 KB`) | `200,469..203,049` | `408..15,974` |
| **`BL-03b` (`Engram`)** | `512 x 32` (`16,384` frozen LUT) + `d_m=128`, `W_K/W_V`, gate, `d_ff=211` | `99,947` | `-0.05%` | `0f` online (`64 KB` static LUT) | `166,846` | `0` |
| **`BL-04` (`Trunk`)** | Shared CL MLP `128->249->249->16->16->24` (`LN` + `GELU`) | `100,111` | `+0.11%` | See Table 2.2 | `200,198` | See Table 2.2 |
| **`BL-05` (`JEPA`)** | Context enc `128->223->223->64` + pred `64->32->64->24` (EMA meta-train only) | `100,019` | `+0.02%` | `0f` online (`0 B`) | `200,014` | `0` |
| **`BL-05-UT` (`K_iter`)** | 4 tokens x `32d` -> `d_ut=107`, tied MHA + FFN (`K in {1,2,4,8}`) | `99,320` | `-0.68%` | `0f` cross-session (`0 B`) | `782,488` (`K=1`) .. `6,023,052` (`K=8`) | `0` |
| **`Hope-CMS`** | `d_cms=182`, 3 bottleneck bands (`182->64->182+LN`), `C=(1,10,50)` vs `(1,1,1)` | `99,952` | `-0.05%` | `23,906f/band` (`71,718f` = `280.15 KB`) | `200,426` | `105,468` (amort. `C=(1,10,50)`) |

### 2.2 Operational Notes on Specific Controls

1. **`BL-02b` Causal `conv1d` Accounting Catch:** A standard Mamba block (`d_inner = 64`) with `d_conv = 4` holds `(d_conv - 1) * d_inner = 192` floats (`768 B`) in its persistent causal convolution buffer. Counting this buffer strictly under unified mutable-byte parity excludes `0.25 KB (64f)` and trims `d_state` from `(4, 16, 64)` down to `(1, 13, 61)` at `(1, 4, 16) KB`. To test clean capacity matching at `0.25 KB` through `16 KB`, `BL-02b` defaults to **vector-step `d_conv = 1` (`NoConv`)** for single-vector synthetic observations and treats `d_conv = 4` (`N in {1, 13, 61}`) as an explicit short-window ablation.
2. **`BL-02d` `TTT-KV` vs. `BL-02c` `DeltaNet`:** Both share identical projection topology (`d_m = 96`) and `S_t in R^{d_mat x d_mat}`. `BL-02d` switches from fixed delta-rule projection (`S_{t-1} + beta_t (v_t - S_{t-1} k_t) k_t^T`) to inner-loop LayerNorm + L2 test-time gradient mode (`LIT-21` Theorem 3.1/3.2 affine equivalence), testing whether adaptive linear-attention normalization affects retention or calibration without changing parameter count.
3. **`BL-03a` Boundary Read-Vector Rule:** The previous read vector `r_{t-1} in R^{16}` (`64 B`) is zeroed across `session_boundary` (matching stateless working buffer reset); during intra-session sequences it is either zeroed between episodes or billed as `+64 B` (`-2` KV slots) if retained.
4. **`BL-03b` `Engram` Negative Control Scope:** The `512 x 32` (`16,384` float, `64 KB`) hash table is frozen at meta-eval time (`0` online write paths) and counted inside outer `P = 99,947` so capacity improvements cannot sneak in through uncounted external tables. Its hashed lookup indices operate on discretized `obs_vec_f32` quantization buckets derived strictly from `model_input` (never `verifier_oracle`).

---

## 3. `BL-04` Joint Mutable Byte Packing & Update Cost (`Unified Mutable-Byte Parity`)

Under strict **unified mutable-byte** accounting on shared trunk `128 -> 249 -> 249 -> 16 -> 16 -> 24` (`P = 100,111`, forward FLOPs `= 200,198`), plastic weights changed at test time share the `C_byte` budget alongside buffers. Notice that `head-only` has `P_adapt = 408` floats (`Linear(16->24)` = `16*24+24`), `adp+head` has `P_adapt = 712` floats (`Linear(16->16)+LN(16)+head`), and `full-backbone` has `P_adapt = 100,111` floats. Each stored replay tuple `[x_f32(128), y_f32(24)]` takes `152` floats (`ER`/`A-GEM`), and `DER++` adds `logits(24)` for `176` floats/item.

| Method | Plastic Scope | `0.25 KB` (`64f`) | `1 KB` (`256f`) | `4 KB` (`1,024f`) | `16 KB` (`4,096f`) | Online Update FLOPs Formula (`B_r = 4` Replay Batch) |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`ER`** (`LIT-04`/replay) | `head-only` (`408f`) | Infeasible (`<408f`) | Infeasible (`<408f`) | `4` items (`1,016f = 4,064 B`) | `24` items (`4,056f = 16,224 B`) | Head replay update (`B_r=4`): `~4 * 3 * (2*408)` = `~9,792`; trunk bwd control: `~2,402,376` |
| **`ER`** | `adp+head` (`712f`) | Infeasible | Infeasible | `2` items (`1,016f = 4,064 B`) | `22` items (`4,056f = 16,224 B`) | Adp+head forward/backprop (`B_r=4`): `~17,088` (+ frozen trunk forward) |
| **`DER++`** (`LIT-25`) | `head-only` (`408f`) | Infeasible | Infeasible | `3` items (`936f = 3,744 B`) | `20` items (`3,928f = 15,712 B`) | Head CE + MSE logit distillation (`alpha=0.5, beta=0.5`): `~10,560` |
| **`DER++`** | `adp+head` (`712f`) | Infeasible | Infeasible | `1` item (`888f = 3,552 B`) | `19` items (`4,056f = 16,224 B`) | Adp+head CE + distillation (`B_r=4`): `~17,856` |
| **`A-GEM`** (`LIT-17`) | `head-only` (`816f` w/ `g_ref`) | Infeasible | Infeasible | `1` item (`968f = 3,872 B`) | `21` items (`4,008f = 16,032 B`) | `g_ref` head pass + dot/proj `g - (g^T g_ref / g_ref^T g_ref) g_ref`: `~12,240` |
| **`A-GEM`** | `adp+head` (`1,424f` w/ `g_ref`) | Infeasible | Infeasible | Infeasible (`>1,024f`) | `17` items (`4,008f = 16,032 B`) | `g_ref` adp+head pass + projection (`712f`): `~21,360` |
| **`EWC`** (`LIT-13`) | `head-only` (`3 * 408f`) | Infeasible | Infeasible | Infeasible (`4,896 B > 4 KB`) | **`1,224f = 4,896 B`** (Fits `16 KB`) | `~9 * 408 = 3,672` FLOPs (quadratic penalty + diagonal Fisher EMA) |
| **`EWC`** | `adp+head` (`3 * 712f`) | Infeasible | Infeasible | Infeasible (`8,544 B > 4 KB`) | **`2,136f = 8,544 B`** (Fits `16 KB`) | `~9 * 712 = 6,408` FLOPs |
| **`SI`** (`LIT-26`) | `head-only` (`4 * 408f`) | Infeasible | Infeasible | Infeasible (`6,528 B > 4 KB`) | **`1,632f = 6,528 B`** (Fits `16 KB`) | `~9 * 408 = 3,672` FLOPs (running `omega_k` path integral + penalty) |
| **`SI`** | `adp+head` (`4 * 712f`) | Infeasible | Infeasible | Infeasible (`11,392 B > 4 KB`) | **`2,848f = 11,392 B`** (Fits `16 KB`) | `~9 * 712 = 6,408` FLOPs |
| **`CBP`** (`LIT-03`) | `h4` (`16` units -> `head`, `712f`) | Infeasible | Infeasible | **`712f = 2,848 B`** (Fits `4 KB`) | **`712f = 2,848 B`** (Fits `16 KB`) | Utility `u_i` & age `a_i` updates (`32f`) + selective reinit of lowest-utility mature unit |
| **Unconstrained `EWC`/`SI`** | `full-backbone` (`100,111f`) | Uncapped Ctrl | Uncapped Ctrl | Uncapped Ctrl | `300,333f` (`1,173.2 KB`) / `400,444f` (`1,564.2 KB`) | `~900,999` FLOPs/step (flagged explicitly as uncapped Oracle/Full-Weight control) |

**Key Structural Finding for `P01`:** Under honest joint mutable accounting on `P_target = 100K`, `BL-04` methods with a `24d` readout and `128d` input vector (`152f`/sample) **cannot execute inside `0.25 KB` (`64f`) or `1 KB` (`256f`)**, and `EWC`/`SI` (`4.89 KB` / `6.53 KB`) only enter the parity envelope at **`16 KB`**, whereas **`BL-02b`/`BL-02c/d`/`BL-03a`** operate cleanly down to **`0.25 KB` (`256 B`)** and **`CBP`** operates at **`4 KB` (`2,848 B`)**. In `E00.1`..`E00.6`, logging this infeasibility boundary explicitly prevents smaller-state recurrent or consolidation methods from losing artificially to replay methods whose mutable weight storage went uncounted.

---

## 4. `E00.1`..`E00.6` Required Baseline & Control Matrix

| Exp | Mandatory Baselines | Mechanistic & Negative Controls | Matched Byte Points (`C_byte`) |
| :--- | :--- | :--- | :--- |
| **`E00.1`** | `BL-01`, `BL-02a` (`h=64,96,128`), `BL-02b`, `BL-03a` (`KV` & `DNC`), `BL-04` (`ER`), `BL-05` | `BL-03b` (`Engram` static hash negative control) | `256 B`, `1 KB`, `4 KB`, `16 KB` (or mark `BL-04` infeasible at `<=1 KB`) |
| **`E00.2`** | `BL-01`, `BL-02a`, `BL-02b`, `BL-02c` (`DeltaNet`), `BL-02d` (`TTT-KV`), `BL-03a`, `BL-04` (`ER`/`DER++`) | `Edge-Swap` permutation control | `256 B`, `1 KB`, `4 KB`, `16 KB` |
| **`E00.3`** | `BL-02a`, `BL-02b`, `BL-02c/d`, `BL-03a`, `BL-04` (`EWC`, `ER`, `DER++`, `A-GEM`, `CBP`) | Uncontradicted pool `E_B` retention + Unconstrained `ER` oracle | `4 KB`, `16 KB` (+ Unconstrained control) |
| **`E00.4`** | `BL-01`, `BL-02a/b`, `BL-03a`, `BL-05` (`JEPA`, `PSR`) | **`BL-05-UT`** (`K_iter in {1,2,4,8}` depth-only control, `zero` cross-session memory) + `dst_entity_proj=0` at query | `1 KB`, `4 KB`, `16 KB` (`0 B` cross-session for `UT`) |
| **`E00.5`** | `BL-02b`, `BL-02c/d`, `BL-03a`, `BL-04` (`EWC`, `SI`, `A-GEM`, `DER++`, `ER`, **`CBP`**) | **`Fresh-Init Single-Task`** plasticity control + (`BL-01`, `BL-05` for conditional `H6`) | `4 KB`, `16 KB` (+ `Unconstrained Full-Backbone EWC/SI` control) |
| **`E00.6`** | `BL-01`, `BL-02a` (`GRU`), `BL-02b` (`Mamba-CPU`), `BL-03a`, **`Hope-CMS`** (`C=(1,10,50)`) | **`Hope-CMS Rate-Equalized`** (`C=(1,1,1)`) + `56 x 56` `Q_mix` anti-slicing transform | `93.38 KB/band` (`280.15 KB` total across 3 CMS bands) matched against unconstrained `BL-03a`/`BL-02b` capacity curves |

---

## 5. Pre-`P01` Verification Checklist for Criterion `#8`

This document satisfies **Criterion `#8`** (`Spec Verified`, ready for audit) by fixing every parameter count, mutable-byte accounting formula, and per-step FLOP expression prior to coding. Actual PyTorch/NumPy module instantiation (`assert count_params(model) in [95000, 105000]` and `assert mutable_bytes(model) <= C_byte`), unit tests, and runtime CPU microbenchmarks (`AMD Ryzen 7 5800H`) remain locked until `P00 Gate #12` is accepted and `Implementation Scope: FROZEN` is lifted by explicit project-owner authorization.
