# `RQ-06` Child Note — Experiment Design `E00.3` (Contradiction & Retention)

- **Tests Hypothesis:** `H5` (*Retention-adaptation balance*) & Calibration (`RQ-06`)
- **Synthetic Environment Concept:**
  - Phase 1: Establish facts $A = v_1$ (reinforced multiple times -> low uncertainty) and independent facts $B = w_1$.
  - Phase 2: Introduce contradictory update $A = v_2$ ($v_2 \neq v_1$).
  - Phase 3: Probe (i) updated accuracy on $A \to v_2$, (ii) collateral forgetting on unrelated $B \to w_1$, and (iii) **uncertainty/surprise spike** emitted upon receiving $A = v_2$ relative to benign confirmation $B = w_1$.
- **Calibration Metric:** Expected Calibration Error (`ECE`) & AUROC of contradiction detection via internal latent surprise/uncertainty signals.
- **Falsification Criterion:** System either refuses to revise $A \to v_2$ (over-stability), destroys unrelated $B$ (catastrophic interference), or fails to calibrate uncertainty above random chance.
