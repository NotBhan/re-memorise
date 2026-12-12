# `E00.6` Protocol — Multi-Timescale State Evolution

1. **Research Objective:** Test whether stratifying internal state updates across multiple timescales (`CMS` / fast+medium+slow) provides measurable continual learning gains over parameter-matched single-timescale controls.
2. **Hypothesis Mapping:** Tests **`H3`** (Multi-timescale state evolution improves continual learning); informs **`RQ-03`**, **`RQ-08`** (`RQ-09` three-form separation is deferred/subsumed into `RQ-02`, `RQ-03`, and `RQ-05` per **`ADR-008`**).
3. **Synthetic Task Specification:** Hierarchical 3-timescale synthetic environment ($T=600$ episodes):
   - **Fast Band ($\tau=1$):** Session-local ephemeral bindings changing every episode.
   - **Medium Band ($\tau=20$):** Contingent context rules persisting for 20 episodes before shifting.
   - **Slow Band ($\tau=600$):** Global invariant generative rules fixed across the entire run.
   Queries at each episode require combining Fast + Medium + Slow constraints simultaneously.
4. **Data Generation Procedure (`Ratified ADR-011 D3-6`):** Seeded hierarchical generator producing orthogonal Fast/Medium/Slow latent factors with known ground-truth optimal Bayes risk (`p00_synthetic_task_schemas.md §3.6` mixes `[fast (20d); med (20d); slow (16d)]` via a per-world fixed `56 x 56` Haar-orthogonal matrix $Q_{\text{mix}}$ to block coordinate-slicing shortcuts).
5. **Training & Evaluation Separation (`Ratified ADR-011 D3-1`):** Outer weights pre-fit on `world_ids 0–99`; calibrated on pilot runs (`world_ids 100–124`, `seeds 0–4`); confirmatory evaluation on held-out splits (`world_ids 125–149`, `seeds 5–14`) under `ADR-007`, `ADR-010`, `ADR-011`, and [`p00_synthetic_task_schemas.md §1.1`](../../docs/specifications/p00_synthetic_task_schemas.md).
6. **Baselines:** Parameter-matched single-rate `BL-02` tuned across three single rates (fast-only, medium-only, slow-only), `BL-04` (Bounded Replay), and `Hope`-style Continuum Memory System (`CMS`) prototype (`RPT-011` / `GAP-03`).
7. **Negative Controls:**
   - **Rate-Equalized Control:** Take the exact multi-timescale architecture and set all update frequencies/learning rates equal ($C^{(1)} = C^{(2)} = C^{(3)}$) to isolate *timescale separation* from architectural parameter layout.
8. **Random Seeds:** Pilot `seeds 0–4`; confirmatory `seeds 5–14`.
9. **Metrics:** Joint Accuracy, Fast-Band Adaptation Speed, Medium-Band Retention/Switch Error, Slow-Band Retention $R_T$, State Efficiency, Update Efficiency $\eta_{\text{upd}}$.
10. **Falsification Criteria:** `H3` is falsified if the multi-timescale model provides no statistically significant joint advantage over the Rate-Equalized Control or best parameter-matched single-rate `BL-02`.
11. **Reproducibility Requirements:** Exact update-frequency schedules, parameter parity verification, seed manifests, and raw JSON outputs.
