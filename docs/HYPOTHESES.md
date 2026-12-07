# RE:Memorise — Research Hypotheses & Falsification Protocol

> **Rule:** Hypotheses (`H1`–`H6`) are empirical claims to be tested and potentially falsified, **not** established findings. Changes to any accepted hypothesis or its falsification condition require a documented justification in [`DECISIONS.md`](DECISIONS.md).

---

## Hypotheses Summary Table

| ID | Hypothesis | Primary Falsification Condition | Linked RQs | Linked Experiments | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **H1** | Persistent latent representations can retain useful information across independent interaction sessions. | Performance degrades to the same level as a matched system without persistent state across session boundaries. | RQ-01, RQ-07 | E00.1 | Pre-registered (P00) |
| **H2** | State transitions can incorporate new observations without replaying the complete historical sequence. | Successful updates consistently require full-history reconstruction or full-sequence replay to match accuracy. | RQ-02, RQ-07 | E00.2 | Pre-registered (P00) |
| **H3** | Multi-timescale state evolution can improve continual learning. | Multi-timescale state updates provide no measurable benefit over an appropriately matched single-timescale baseline. | RQ-03 | E00.6 | Pre-registered (P00) |
| **H4** | Inference can be performed through iterative latent-state transformations without requiring autoregressive generation at every reasoning step. | The system cannot perform target multi-step inference without relying on token-based intermediate reasoning. | RQ-04, RQ-07 | E00.4 | Pre-registered (P00) |
| **H5** | A native latent-state system can balance retention and adaptation. | Retention improvements consistently destroy adaptation (plasticity collapse), or adaptation improvements consistently destroy retention (catastrophic forgetting). | RQ-05, RQ-06 | E00.3, E00.5 | Pre-registered (P00) |
| **H6** | Persistent state can support useful generalization to incomplete or previously unseen observations. | Generalization performance does not exceed relevant nonpersistent-state controls matched for parameters and training budget. | RQ-01, RQ-04, RQ-06 | E00.1, E00.4, E00.5 | Pre-registered (P00) |

---

## Detailed Operationalization & Controls

### Methodological Rule on H4 (Boundary Interfaces)
> **Critical Rule:** **H4 does not prohibit a language or structured decoder at the system boundary.** It tests whether the *internal inference mechanism itself* ($H_\psi$ operating iteratively over $z_t$ and $M_t$) can perform reasoning and answer queries independently of step-by-step autoregressive token generation. Reading an initial input or projecting a final latent readout to a boundary output does not violate H4; requiring intermediate token generation as computational scratchpad does.

### Fairness & Baseline Controls (Required for All Hypotheses)
For any test of `H1`–`H6` to count as valid evidence, experiments must control wherever possible for:
1. **Parameter Count** (strict parameter parity between candidate latent-state models and matched baselines),
2. **Training Data Exposure** (identical observation streams, seeds, and session boundaries),
3. **Compute Budget** (tracked forward/update FLOPs and wall-clock/pass budgets),
4. **Information Access** (controls must not receive privileged oracle history hidden from the test model, except when measuring an explicit upper-bound oracle),
5. **Evaluation Protocol** (unbundled metric suite: accuracy, forgetting, backward/forward transfer, plasticity, state efficiency, update cost, and calibration).
