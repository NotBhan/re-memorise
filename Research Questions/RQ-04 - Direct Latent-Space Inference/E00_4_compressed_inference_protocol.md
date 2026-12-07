# `RQ-04` Child Note — Experiment Design `E00.4` (Compressed Latent Inference)

- **Tests Hypothesis:** `H4` (*Iterative latent inference without AR tokens*) & `H6` (*Generalization to incomplete/unseen cues*)
- **Synthetic Environment Concept:**
  - Facts from disjoint sessions form an implicit multi-hop directed relational graph (e.g., Session 1 gives $A \xrightarrow{r_1} B$; Session 2 gives $B \xrightarrow{r_2} C$, separated by distractors).
  - Compressed state capacity $\text{dim}(z_t, M_t)$ is deliberately constrained strictly below lossless raw-history storage (`Property 5`).
  - Query $q_t = (A, r_1 \circ r_2, ?)$ or **incomplete noisy query** $q_t = (\tilde{A}, \text{partial})$ tests compositional multi-hop inference.
- **Ablation Ladder:**
  - $K_{\text{iter}} = 1$ (single-pass projection) vs. $K_{\text{iter}} \in \{2, 4, 8\}$ (iterative latent refinement) vs. `BL-05` (non-continual latent predictor) vs. Token-scratchpad reference.
- **Falsification Criterion:** `H4` is falsified if iterative latent computation ($K_{\text{iter}} > 1$) yields zero advantage over single-pass readout on multi-hop compositional tasks and requires explicit intermediate token generation to succeed.
