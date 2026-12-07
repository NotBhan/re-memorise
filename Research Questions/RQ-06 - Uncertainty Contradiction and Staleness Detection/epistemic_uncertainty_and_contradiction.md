# `RQ-06` Child Note — Epistemic Uncertainty, Contradiction & Staleness

## Hypothesis on Novelty vs. Contradiction Separation (`RPT-003`)
Let $\varsigma_t = D(s_t, \hat{s}_t)$ be latent predictive discrepancy (or gradient surprise $\|\nabla \ell\|$) and $U_{t-1}(q)$ be prior epistemic uncertainty:

| Prior Uncertainty $U_{t-1}$ | Predictive Surprise $\varsigma_t$ | Interpretation | Desired State Operation |
| :---: | :---: | :--- | :--- |
| Low | Low | Confirmation / Redundant observation | Minimal or zero memory write (`RQ-02`) |
| High | High | **Genuine Novelty** (unseen concept) | Incorporate into memory; lower uncertainty |
| **Low** | **High** | **Contradiction / Staleness** | Targeted belief revision + elevate transient uncertainty; preserve unrelated facts |
| High | Low | Ambiguous / Weakly aligned cue | Maintain high uncertainty (`Calibration`) |

## Representation Requirements
Pure point-vector states struggle to separate "never learned" from "confident belief." Candidate mechanisms include:
- Probabilistic latent states $(\mu_t, \sigma_t^2)$ or diagonal precision weights,
- Latent ensemble variance or Hopfield energy-basin sharpness (`attractor margin`),
- Explicit predictive-discrepancy calibration (`ECE`, `Brier score`).
