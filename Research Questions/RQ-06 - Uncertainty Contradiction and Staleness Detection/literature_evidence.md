# `RQ-06` Child Note — Verified Literature Evidence

- **Titans (`Behrouz et al., 2025`):** `[VERIFIED SOURCE]` Operationalizes "surprise" as gradient magnitude $\|\nabla \ell(\mathcal{M}_{t-1}; x_t)\|$ paired with momentum $S_t$ and weight decay $\alpha_t$. *Limitation:* Does not distinguish high surprise caused by *novelty* from high surprise caused by *contradicting* an entrenched memory, nor evaluate calibration.
- **LeCun (`2022`) & I-JEPA (`Assran et al., 2023`):** `[VERIFIED SOURCE]` Define compatibility energy $F(x, y) = \| s_y - \text{Pred}(s_x, z) \|^2$, naturally quantifying prediction violation in latent space, with latent variable $z$ capturing residual unpredictability.
- **Yang et al. (`2026` SLR) & Jiang et al. (`2025`):** `[VERIFIED SOURCE]` Explicitly flag *uncertainty modeling* in non-stationary continual streams as an underexplored research direction.
