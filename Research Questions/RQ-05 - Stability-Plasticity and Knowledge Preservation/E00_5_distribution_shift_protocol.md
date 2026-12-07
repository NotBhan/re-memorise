# `RQ-05` Child Note — Experiment Design `E00.5` (Continual Learning Under Distribution Shift)

- **Tests Hypothesis:** `H5` (*Retention-adaptation balance*) & `H6` (*Generalization*)
- **Synthetic Environment Concept:**
  - Long non-stationary horizon ($T_{\text{tasks}} \in \{500, 1000, 2000\}$ tasks/episodes) combining:
    1. **Core invariant tasks** periodically probed for retention/forgetting (`Forgetting Measure`, `BWT`), AND
    2. **Shifting distribution tasks** (abrupt + gradual shifts inspired by Dohare et al.'s slowly-changing bit-flip regression and shifting relational maps) probing **late-stream Plasticity**.
- **Required Control Baselines:**
  - Plain online SGD / Adam (`BL-02`), `EWC` (`Kirkpatrick 2017`), `Continual Backprop` (`Dohare 2024`), Bounded Experience Replay (`BL-04`).
- **Falsification Criterion:** `H5` is falsified if every candidate mechanism shows a strict zero-sum trade-off where improving retention destroys late-stream plasticity, or preserving plasticity collapses prior retention (`ADR-004` unbundled plots expose both axes simultaneously!).
