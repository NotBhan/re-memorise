# `RQ-05` Child Note - Stability-Plasticity, Forgetting & Loss of Plasticity

1. **Catastrophic Forgetting (`Yang et al., 2026`):** Driven structurally by **parameter overlap** + **representation drift**, and functionally by unbounded gradient interference across divergent task manifolds.
2. **Loss of Plasticity (`Dohare et al., Nature 2024`):** Driven by progressive unit inactivation ("dead units"), unbounded weight growth, and rank collapse during extended backpropagation, making networks steadily lose adaptability even on simple new tasks.
3. **Why Naive Fixes Fail Each Other:**
   - Pure Fisher/quadratic anchoring (`EWC`, Kirkpatrick et al., 2017) increases rigidity over tasks $\implies$ accelerates plasticity failure on future shifts.
   - Pure random unit reinitialization (`CBP`, Dohare et al., 2024) restores plasticity $\implies$ risks wiping out units encoding rare prior session knowledge if applied without retention awareness.
   - Pure experience replay (`BL-04`) violates `H2` full-history independence and hits buffer-size limits.
4. **Candidate Synthesis Mechanisms to Test in `P03`:**
   - Decoupling **adaptive fast memory** (with `Titans`-style forgetting decay $\alpha_t$ + selective plasticity renewal) from **regularized/consolidated slow invariants**.
   - Orthogonalizing/gating updates onto low-interference subspaces or utility-tracked memory partitions.
