# Paper Audit: *Dark Experience for General Continual Learning: a Strong, Simple Baseline* (`DER / DER++`, `Buzzega et al., NeurIPS 2020`)

- **Citation:** Pietro Buzzega, Matteo Boschini, Angelo Porrello, Davide Abati, Simone Calderara. *Dark Experience for General Continual Learning: a Strong, Simple Baseline*. Advances in Neural Information Processing Systems (`NeurIPS 2020`), `arXiv:2004.07211`.
- **Verified URLs:** [arXiv:2004.07211](https://arxiv.org/abs/2004.07211) · [PDF](https://arxiv.org/pdf/2004.07211)

## 1. Core Contributions & Audited Equations (Eqs. 5–6, Algs. 1–3)
- Designed for task-boundary-free **General Continual Learning (GCL)** using **reservoir sampling** (`Alg. 3`), storing each stream sample with probability $|\mathcal{M}| / |S|$ without needing task switches or stream length $|S|$.
- **Dark Experience Replay (`DER`, `Eq. 5`):** Matches trajectory pre-softmax logits $z$ sampled at encounter time:
  $$\mathcal{L}_{tc} + \alpha\,\mathbb{E}_{(x, z) \sim \mathcal{M}}\|z - h_\theta(x)\|_2^2$$
- **`DER++` Objective (`Eq. 6`, `Alg. 2`):** Combines dark trajectory logit distillation with ground-truth label cross-entropy on independently sampled buffer tuples $(x, z, y)$:
  $$\mathcal{L}_{tc} + \alpha\,\mathbb{E}_{(x', y', z') \sim \mathcal{M}}\|z' - h_\theta(x')\|_2^2 + \beta\,\mathbb{E}_{(x'', y'', z'') \sim \mathcal{M}}\ell\big(y'', f_\theta(x'')\big)$$
  reporting stable performance across benchmarks near $\alpha = 0.5, \beta = 0.5$.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Averaged across 10 runs on Split CIFAR-10, Split Tiny ImageNet, Permuted/Rotated MNIST, and task-free MNIST-360 (`buffer 200 / 500 / 5120`), `DER++` outperforms `ER`, `GEM`, `A-GEM`, `FDR`, `oEWC`, and `SI` (e.g., S-CIFAR-10 Class-IL at `500`: `72.70 ± 1.36` vs. `ER 44.79 ± 1.86` at `200`, `64.88 ± 1.17` vs `ER 44.79`). Empirical diagnostics show lower Fisher trace $\text{Tr}(F)$ (flatter minima), lower Expected Calibration Error (`ECE`), and stronger recovery of missing/"ghost" classes via dark soft logits under severe buffer caps.
- **Author Claims / Framing:** Rehearsing optimization-trajectory logits alongside raw labels provides strong boundary-free continual stabilization with minimal code complexity.
- **RE:Memorise Relevance (`BL-04`, `E00.5`, `E00.3`):**
  - Primary strong continual replay control inside `BL-04` for non-stationary `E00.5` streams.
  - **Exact Byte-Parity Cost:** Storing `(obs_64, mask_64, target_24, logits_z_24)` requires **`176` float32 elements (`704` bytes) per buffer entry**, yielding `1` item at `1 KB`, `5` items at `4 KB`, and `23` items at `16 KB`. Serves as the exact upper byte-matched rehearsal reference against replay-free continual state updates (`H2`, `H5`). *(Supersession note, `2026-12-21`: Those pre-joint counts are superseded under unified mutable-byte parity by [`p00_baseline_operational_parity_spec.md §3`](../../specifications/p00_baseline_operational_parity_spec.md) [joint `P_adapt` + supervised `176f` on `E00.5`/`E00.6`: `Infeasible` at `<=1 KB`, `3`/`1` items (`head`/`adp+head`) at `4 KB`, `20`/`19` items at `16 KB`] and [`ADR-013`](../../DECISIONS.md) `S2a-D1` [observation-only `152f` + `4f` reservoir counters on `E00.1`-`E00.3`: `Infeasible` at `<=1 KB`, `4`/`2` items at `4 KB`, `24`/`22` items at `16 KB`].)*
