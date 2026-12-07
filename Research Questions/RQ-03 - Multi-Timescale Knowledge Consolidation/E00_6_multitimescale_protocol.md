# `RQ-03` Child Note — Experiment Design `E00.6` (Multi-Timescale State Evolution)

- **Tests Hypothesis:** `H3` (*Multi-timescale state evolution improves continual learning*)
- **Synthetic Environment Concept:**
  - Multi-horizon data generator mixing:
    1. **Fast transient variables** changing every episode (e.g., current local context key),
    2. **Medium variables** persisting for $10$–$30$ episodes before shifting, and
    3. **Slow invariant rules** spanning $500+$ episodes across the full run.
- **Controls (`BL-02` Single-Rate Parity):**
  - Compare 2-rate / 3-rate latent memory (`CMS` / fast+slow) against a **parameter-matched single-rate** model (`BL-02`) tuned across fast, medium, and slow single learning/decay rates.
- **Falsification Criterion:** `H3` is falsified if the multi-timescale model provides zero statistically significant improvement on joint `(fast adaptation + slow invariant retention)` over the best single-timescale matched baseline.
