# `RQ-04` Child Note — Latent Inference Mechanisms

Per Charter Part I §4 (`H4` methodological rule), boundary encoders/decoders are permitted, while intermediate reasoning steps must remain internal to $\mathcal{Z} \times \mathcal{M}$:

1. **Iterative Latent Refinement (`u^(0) -> ... -> u^(R)`):**
   - Repeatedly updates a query-conditioned latent working state $u^{(r+1)} = \mathcal{T}_\psi(u^{(r)}, M_t, q_t)$ for $R \ge 1$ passes before final readout.
   - Enables multi-hop relational composition (hop 1 retrieves intermediate entity latent, hop 2 composes target relation) without emitting intermediate tokens.
2. **Associative Energy Settling (`Modern Hopfield`):**
   - Query vector $\xi^{(0)}$ settles iteratively via $\xi^{(r+1)} = \mathbf{X}\text{softmax}(\beta \mathbf{X}^\top \xi^{(r)})$ toward fixed or metastable compositional attractors.
3. **JEPA-Style Latent Prediction (`I-JEPA / EBM`):**
   - Predictor maps $(z_t, q_t) \mapsto \hat{s}_{\text{target}}$ directly in representation space, minimizing latent discrepancy $D(s_{\text{target}}, \hat{s}_{\text{target}})$.
