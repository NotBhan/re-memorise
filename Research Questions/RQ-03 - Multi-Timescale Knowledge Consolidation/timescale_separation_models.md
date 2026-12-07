# `RQ-03` Child Note — Timescale Separation Models

| Stratum | Update Period | Primary Function | Candidate Mechanism |
| :--- | :--- | :--- | :--- |
| **Fast Working State ($z_t$)** | Every observation step $t$ | Immediate context binding, transient disambiguation | Recurrent latent state / fast activation dynamics |
| **Medium Episodic Memory ($m^{\text{epi}}_t$)** | Surprise-gated or session-level | Recent novel events & contingent bindings | Test-time fast weights (`Titans`-style) / bounded associative store |
| **Slow Semantic State ($m^{\text{sem}}_t$)** | Every $C_{\text{slow}} \gg 1$ steps or verified cross-session invariants | Cross-episode invariants, schemas, causal structure | Low-rate consolidated weights / Continuum Memory System (`Hope`-style) |

## Consolidation Pathways
1. **Frequency-Scheduled Gradient Nesting (`Hope` CMS):** Blocks updated at periods $C^{(1)} < C^{(2)} < C^{(3)}$.
2. **EMA / Polyak Distillation:** Slow representation tracks validated high-confidence predictions of fast state (`I-JEPA` teacher spirit applied online).
3. **Sleep / Boundary Replay-Free Consolidation:** Synthesizing pseudo-queries from fast attractors into slow state at session boundaries (`RQ-03` vs. `H2` boundary check).
