# `RPT-019`: Day 4 Primary-Source Equation & Baseline Literature Audits (`Criterion #4`)

- **Document ID:** `RPT-019`
- **Date:** 2026-12-10 (`Day 003`, Working Session Day 4 Workstream A)
- **Scope Audited:** Upgrades `17` secondary architecture and baseline ledger rows in [`VERIFIED_LITERATURE_LEDGER.md`](../docs/literature/VERIFIED_LITERATURE_LEDGER.md) from `Abstract Only` or `Partial` to primary-text equation & control verification, authors `9` missing standalone paper audit files in `docs/literature/papers/`, and fixes a broken PMLR v306 URL (`liu26ai -> liu26ae`) for `TTT-KV Binding`.
- **Governance Posture:** **`P00` Gate `#12` Stays `UNACCEPTED` (`HOLD`)** | **`P01` Stays `LOCKED`** | **`Implementation Scope: FROZEN`** (`0` `.py` files in `src/`, `tests/`, `experiments/`).

---

## 1. Updated Ledger Verification Distribution (`29` Rows / `31` IDs)

Comparing pre-Day-4 [`RPT-017 §3`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md#L40-L53) against post-audit primary verification:

| Verification Depth Tier | Before Day 4 | After Day 4 (`RPT-019`) | Ledger IDs |
| :--- | :---: | :---: | :--- |
| **1. Primary Text `Full` + `Methods & Eqns Reviewed = Yes`** | `5` | **`22`** | `LIT-01`..`LIT-06`, `LIT-07b`, `LIT-08`, `LIT-11`, `LIT-13`, `LIT-17`, `LIT-18`, `LIT-19`, `LIT-20`, `LIT-21`, `LIT-23`, `LIT-24`, `LIT-25`, `LIT-26`, `LIT-27`, `LIT-29`, `LIT-30` |
| **2. PDF Excerpts / SI + Core Equations Verified (`Yes`)** | `1` | **`2`** | `LIT-10` (`PSR` Eqs. 1–3, Thm 1), `LIT-12` (`DNC` write, usage, allocation & linkage Eqs + SI Table) |
| **3. Proceedings / Essay / Survey / Token Scaling (`Partial`)** | `20` | **`4`** | `LIT-07a` (`DeepRC` proceedings paired with `LIT-07b`), `LIT-09` (LeCun essay paired with `LIT-04`), `LIT-14` (`Wang TPAMI Survey`), `LIT-22` (`DeepSeek-V3.2/V4, GLM-4.5/4.6`) |
| **4. Abstract / Metadata Only (`Eqns Not Audited`)** | `2` | **`0`** | *None* (`LaCT` and `CogNGen` both promoted to Full Text + Eqns) |
| **5. Provisional Vendor Documentation Only (`No Primary Paper`)** | `1` | **`1`** | `LIT-28` (`GLM-5.4`; isolated as **Provisional**) |

All active Charter foundation modules (`7/7`) and **every baseline model family (`BL-01`..`BL-05`) + control (`Engram`, `TTT-KV`, `Universal Transformer`, `RMT`, `I-JEPA`, `Modern Hopfield`, `PSR`, `DeltaNet`, `Fast Weights`, `DNC`, `EWC`, `SI`, `A-GEM`, `GEM`, `DER++`, `CBP`, `LaCT`, `CogNGen`, `Predictive Coding`)** now have audited equations and explicit negative-control assumptions documented in `docs/literature/papers/`.

---

## 2. Bibliographic Erratum Corrected (`TTT-KV Binding`, PMLR Volume 306)

- **Error Detected:** Earlier bibliographic metadata linked `https://proceedings.mlr.press/v306/liu26ai.html`, which resolves to *BRIDGE: Predicting Human Task Completion Time From Model Performance* (`pages 76198–76219`), a distinct ICML 2026 paper by Fengyuan Liu et al.
- **Verified Correction:** Direct fetch of PMLR Volume 306 confirms the primary conference record for *Test-Time Training with KV Binding Is Secretly Linear Attention* (`Junchen Liu, Sven Elflein, Or Litany, Zan Gojcic, Ruilong Li`, `pp. 76116–76135`) is **`https://proceedings.mlr.press/v306/liu26ae.html`** (`liu26ae`).
- **Files Repaired:** [`VERIFIED_LITERATURE_LEDGER.md`](../docs/literature/VERIFIED_LITERATURE_LEDGER.md), [`LITERATURE_INDEX.md`](../docs/literature/LITERATURE_INDEX.md), [`ttt_kv_linear_attention_2026.md`](../docs/literature/papers/ttt_kv_linear_attention_2026.md), [`references.bib`](../research/literature_reviews/references.bib), and Obsidian `Liu 2026 - TTT-KV Linear Attention.md`.

---

## 3. Summary of Newly Audited Primary Equations & Parity Implications

| ID | Audited Source | Key Primary Equations & Verified Facts | Parity / Experimental Constraint Surfaced |
| :--- | :--- | :--- | :--- |
| **`LIT-04` (`I-JEPA`)** | `2301.08243v1` Full HTML + App A–D | Context encoder + EMA target encoder $\bar{\theta}$ + predictor $g_\phi(\mathbf{s}_x, \{\mathbf{m}_j\})$; output-masking beats input-masking (`67.3% vs 56.1%`); narrow bottleneck predictor `384` beats wide `1024` (`70.7% vs 68.4%`) | Directly anchors `BL-05`'s narrow bottleneck predictor (`64 -> 32 -> 64`) in [`p00_baseline_operational_parity_spec.md`](../docs/specifications/p00_baseline_operational_parity_spec.md). |
| **`LIT-06` (`RMT`)** | `2207.06881` Full PDF | $[H_\tau^{\text{read}} \circ H_\tau^N \circ H_\tau^{\text{write}}]$ with $H_{\tau+1}^{\text{mem}} := H_\tau^{\text{write}}$; matches `Tr-XL` WikiText-103 (`24.12`) with `memory_size=5` vs. `50`, solving `Copy` to `9` segments / `720` tokens | Contrasts pseudo-token carry (`RQ-07`) with compressed non-token latent state. |
| **`LIT-07b` (`Modern Hopfield`)** | `2008.02217v3` Full PDF | $E = -\mathrm{lse}(\beta, \mathbf{X}^\top\xi) + \frac{1}{2}\xi^\top\xi + \beta^{-1}\ln N + \frac{1}{2}M^2$; fixed point $\xi^{\text{new}} = \mathbf{X}\,\text{softmax}(\beta \mathbf{X}^\top\xi)$; capacity $N \ge \sqrt{p}\hat{c}^{(d-1)/4}$ | Supports multi-step energy convergence (`K_iter > 1`, parameter-invariant) for `E00.4` while requiring explicit write/eviction bounds. |
| **`LIT-10` (`PSR`)** | NeurIPS 2001 PDF Excerpts | $P(t \mid h) = f_t(p(h))$; linear update $p_i(hao) = \frac{p(h)^\top m_{aot_i}}{p(h)^\top m_{ao}}$; Theorem 1 finite POMDP bound | Grounds `E00.4` predictive sufficiency $\Delta_{\text{suff}}$ without raw replay. |
| **`LIT-11` (`Fast Weights`)** | `1610.06258` Full PDF | $A(t) = \lambda A(t-1) + \eta h(t)h(t)^\top$ (`eta=0.5, lambda=0.9/0.95`) + $S$-step `LayerNorm` settling loop | Ancestor of `DeltaNet` and `Titans` showing outer-product interference without delta erasure. |
| **`LIT-12` (`DNC`)** | `Graves 2016` PDF + SI | Erase/write $M_t = M_{t-1}(E - w_t^w e_t^\top) + w_t^w v_t^\top$, usage $u_t$, precedence $p_t$, and $N \times N$ temporal linkage $L_t$ | Forces `BL-03` accounting to distinguish `KV-NoLink` (`128` slots at `16 KB`) from `Full DNC` with $L_t$ (`49` slots max at `16 KB`). |
| **`LIT-13` (`EWC`)** | `1612.00796` Full PDF | $\mathcal{L}_B(\theta) + \sum_i \frac{\lambda}{2}F_i(\theta_i - \theta_{A,i}^*)^2$; paper notes **3 values/synapse**; nullspace perturbation hurts score similarly to inverse-Fisher | Requires separating `Byte-Capped Adapter EWC` (`<= 16 KB`) from `Full-Backbone EWC` (`1.17 MB`). |
| **`LIT-17` (`A-GEM`)** | `1812.00420` Full PDF | $\tilde{g} = g - \frac{g^\top g_{\text{ref}}}{g_{\text{ref}}^\top g_{\text{ref}}}g_{\text{ref}}$ when $g^\top g_{\text{ref}} < 0$; Table 7 shows `2*P + (B+M)*H` memory (`10x` smaller, `100x` faster than `GEM`) | Confirms `g_ref` gradient buffer (`P_adapt`) + `152`f/sample buffer accounting under `BL-04`. |
| **`LIT-18` (`DeltaNet`)** | `2406.06484v2` Full HTML | $\mathbf{S}_t = \mathbf{S}_{t-1}(\mathbf{I} - \beta_t \mathbf{k}_t \mathbf{k}_t^\top) + \beta_t \mathbf{v}_t \mathbf{k}_t^\top$ + Householder WY chunk recurrence (`Eqs. 3–8`), `O(LCd + Ld^2)` | Matches matrix-state sizes (`d_mat in {8, 16, 32, 64}` -> `{256B..16KB}`) cleanly in `BL-02c`. |
| **`LIT-19` & `LIT-27` (`PC`)** | `2107.12979` + `2308.07870` Full PDFs | Free energy `Eqs. 7, 13, 59`; local settling `Eq. 5` / `NGC Eq. 10`; precision matrices as natural-gradient scaling; `BayesPCN` | Separates sensory reconstruction from abstract `JEPA` targets (`GAP-05`) and motivates multi-step `K_iter`. |
| **`LIT-20` (`Engram`)** | `2601.07372v2` Full HTML | Deterministic multi-head N-gram hash `Eq. 1` + RMSNorm gate `Eqs. 3–4` + U-shaped allocation (`26.7B` total, `5.7B` static table) | Verifies static LUT params count toward trainable outer parity (`100K +/- 5%`) while maintaining `0` online update bytes (`BL-03b`). |
| **`LIT-21` (`TTT-KV`)** | `2602.21204v4` Full HTML + PMLR | Theorems `5.1–5.3` linear-attention unrolling; Table 2 reduction (`Variant 6`: `+0.37` PPL, `29x` throughput); App I non-reducibility conditions (`W_0, W_2` updates + weight norm) | Establishes `BL-02d` parity control and clarifies how genuine continual systems differ from within-stream KV-binding. |
| **`LIT-23` (`UT`)** | `1807.03819v3` Full PDF | Weight-tied depth steps + 2D `(pos, step)` embeddings `Eqs. 6–7` + ACT halting `Listing 1–2`; `0/20` failed bAbI, `+0.9` BLEU WMT14 | Proves `BL-05-UT` depth sweeps (`K_iter in {1, 2, 4, 8}`) can vary compute with **zero extra parameters** inside `E00.4`. |
| **`LIT-24` (`GEM`)** | `1706.08840` Full PDF | Formal `ACC`/`BWT`/`FWT` (`Eqs. 2–4`) and dual QP (`Eq. 11`, $t-1$ variables, `gamma=0.5`); `0.654` on CIFAR-100 (`M=5120`) | Anchors metric suite (`ADR-004`) and explains `O(P*T)` scaling limits vs. `A-GEM`. |
| **`LIT-25` (`DER++`)** | `2004.07211v2` Full PDF | Reservoir `Alg. 3` + Eq. 6 (`alpha=0.5, beta=0.5`); lowers Fisher trace `Tr(F)` and calibration error `ECE`, recovering "ghost" classes via dark logits | Fixes exact `176` float32s (`obs+mask+target+logits`) per buffer slot in `BL-04` parity tables. |
| **`LIT-26` (`SI`)** | `1703.04200v3` Full PDF | Online path integral `Eq. 3`, $\Omega_k^\mu$ `Eq. 5`, surrogate `Eq. 4`; recovers diagonal Hessian where empirical Fisher is zero (`Eqs. 6–10`) | Establishes exact **4x** carried per-parameter buffers ($\theta, \tilde{\theta}, \omega, \Omega$) under `BL-04`. |
| **`LIT-29` (`LaCT`)** | `2505.23884v1` Full HTML | Bias-free SwiGLU `Eq. 13` + `Muon` Newton-Schulz + L2 norm (`Eqs. 8–9`); chunk scaling `2K–1M` up to `12d^2` (`40%` weights); App B.2 shifted causal mask | Confirms large nonlinear chunked TTT discards weights across sessions (`E00.1` open). |
| **`LIT-30` (`CogNGen`)** | `2204.00619` Full PDF | `NGC Eq. 18` + `Eqs. 4–6` normalized prediction-error reward + `2x100` working buffers + short/long MINERVA 2 (`98.5%` on `Mem` mazes) | Validates CPU-scale cognitive modularity (`ADR-002`) while confirming external maze encoder and `E00.4`/`E00.3` gaps. |
