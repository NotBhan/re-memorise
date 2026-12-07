# `E00.4` Protocol — Retrieval & Inference From Compressed Representations

1. **Research Objective:** Isolate **Latent Inference** (`ADR-003`)—testing whether iterative internal transformations $H_\psi$ over compressed state $(z_t, M_t)$ perform multi-hop compositional inference without intermediate autoregressive token chains (`H4`).
2. **Hypothesis Mapping:** Tests **`H4`** (Non-autoregressive iterative latent inference) and **`H6`** (Incomplete-cue generalization); informs **`RQ-04`**, **`RQ-01`**, **`RQ-07`**.
3. **Synthetic Task Specification:** Multi-hop relational composition across $H_{\text{hops}} \in \{2, 3\}$ hops where individual edges $(e_1 \xrightarrow{r_1} e_2)$ and $(e_2 \xrightarrow{r_2} e_3)$ arrive in **separate** sessions, compressed into $(z_t, M_t)$ under strict capacity constraint $\kappa = \text{bits}(z_t, M_t)/\text{bits}(X_{1:t}) < 0.25$. Queries include full 2/3-hop queries and **incomplete/masked cues**.
4. **Data Generation Procedure:** Seeded relational graph sampler guaranteeing unique multi-hop targets and holding out compositional pairs $(e_1, r_1 \circ r_2)$ never seen together during encoding.
5. **Training & Evaluation Separation:** Trained on compositional rule families (`worlds 0–99`); evaluated on held-out entity graphs and unseen composition pairs (`worlds 100–149`). Intermediate reasoning tokens are strictly prohibited inside $H_\psi$ (boundary encoder/decoder only).
6. **Baselines:** Single-pass latent readout ($K_{\text{iter}}=1$ parameter-matched), `BL-05` (non-continual offline latent predictor), `BL-04 Oracle` (uncompressed history), and a matched-compute **Token-Scratchpad Reference** (to quantify `RQ-08` trade-offs).
7. **Negative Controls:**
   - **Zero-Iteration / Untrained-State Control:** Set $K_{\text{iter}}=0$ or reset $M_t=0$ to verify multi-hop inference uses accumulated state rather than statistical label bias.
   - **Capacity-Matched Single-Pass Control ($K_{\text{iter}}=1$):** Add extra MLP width at $K_{\text{iter}}=1$ matching $K_{\text{iter}}>1$ parameter count to isolate *iterative depth* from raw parameter count.
8. **Random Seeds:** Pilot `seeds 0–4`; confirmatory `seeds 5–14`.
9. **Metrics:** Predictive Sufficiency $\Delta_{\text{suff}}$ vs. $\epsilon_{\text{suff}}$, Multi-Hop Accuracy across $K_{\text{iter}} \in \{1, 2, 4, 8\}$, Incomplete-Cue Accuracy, Inference FLOPs & CPU latency.
10. **Falsification Criteria:** `H4` is falsified if iterative latent refinement ($K_{\text{iter}} > 1$) yields no gain over parameter-matched $K_{\text{iter}}=1$ or cannot solve 2/3-hop queries without intermediate token generation. `H6` is falsified if incomplete-cue accuracy $\le$ `BL-05` / `BL-01`.
11. **Reproducibility Requirements:** Seeded graph manifests, compression ratio $\kappa$ logs, FLOP counters, and raw per-seed JSON outputs.
