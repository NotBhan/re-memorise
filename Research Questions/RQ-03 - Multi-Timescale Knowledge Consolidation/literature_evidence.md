# `RQ-03` Child Note — Verified Literature Evidence

- **Nested Learning / Hope (`Behrouz et al., NeurIPS 2025`):** `[VERIFIED SOURCE]` Directly introduces Continuum Memory Systems (CMS) with multi-frequency updates replacing the binary short/long-term view, improving 760M/1.3B language modeling and zero-shot scores over single-memory baselines (`Titans LMM` avg 51.56 vs. `HOPE` 52.26 at 760M).
- **Fast Weights (`Ba et al., 2016`):** `[VERIFIED SOURCE]` Positioned fast-decaying associative weights explicitly between fast neural activations and slow gradient-trained weights.
- **Titans (`Behrouz et al., 2025`):** `[VERIFIED SOURCE]` Uses three effective timescales: sliding-window attention (immediate), test-time neural memory (medium/long), and data-independent persistent memory (task-level slow).
- **RE:Memorise Caveat:** Because `Hope` already demonstrates multi-timescale benefits in autoregressive LM benchmarks, `RQ-03` (`E00.6`) tests specifically whether multi-timescale latent dynamics yield measurable continual-learning gains in **non-autoregressive synthetic worlds** under **matched parameter counts** against single-timescale controls (`H3`).
