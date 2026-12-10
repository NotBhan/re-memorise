# Paper Audit — *Test-Time Training with KV Binding Is Secretly Linear Attention* (`arXiv:2602.21204`)

- **Citation:** Junchen Liu, Sven Elflein, Or Litany, Zan Gojcic, Ruilong Li. *Test-Time Training with KV Binding Is Secretly Linear Attention*. **ICML 2026** (`PMLR 306:76116–76135`, `arXiv:2602.21204`, submitted Feb 24, 2026; v4 May 12, 2026; [PMLR](https://proceedings.mlr.press/v306/liu26ae.html)).

## 1. Audited Theorems & Reduction Trajectory (`2602.21204v4` §§4–6, App A–I)
- **Empirical Contradictions to Storage/Retrieval (§4, Table 1):** On `LaCT` (`760M`) and `ViTTT`, replacing inner gradient descent with gradient ascent leaves performance comparable despite rising inner loss, more inner steps can hurt performance (`train-test operator mismatch`), and swapping query $Q \leftrightarrow K$ causes little to no drop.
- **Theorems 5.1–5.3 (Linearization & Momentum Unrolling):** For any KV-binding TTT model with linear bias-free final layer $f(x) = \phi(x; \Theta) W$, sequential updates rewrite identically as learned linear attention (`Theorem 5.2` / `5.3`):
  $$o_t = \hat{q}_t \left(S_0 + \sum_{i=0}^t \hat{k}_i^\top \hat{v}_i\right), \qquad \hat{q}_t = \phi_{t+1}(q_t),\; \hat{k}_i = \phi_i(k_i),\; \hat{v}_i = g_i(k_i)\;\text{or momentum } m_i(k_i)$$
- **6-Step Reduction (`Table 2`) & Non-Reducible Regimes (`App I`):** Dropping dynamic inner layers (`W_0, W_2` static), weight norm, multi-layer MLPs, per-token $\eta_t$, momentum, and gradient orthogonalization (`Variant 6`) reduces `LaCT` to standard linear attention with only `+0.37` LLM PPL change (`16.43 -> 16.80` while accelerating `4.30M -> 124.6M` tok/s). Appendix I identifies exactly two features that break linear reducibility: (1) updating nonlinear kernel weights $\Theta = \{W_0, W_2\}$, and (2) applying weight normalization.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full HTML` + `PMLR 306`):** Derives exact equivalence (`Theorems 5.1–5.3`), verifies anomalies on `760M` FineWeb-Edu (`LaCT-LLM`) and NVS/`ViTTT`, and recovers parallel linear-attention formulations across `Variants 2–6`.
- **Author Claims / Framing:** Many architectures marketed as "online test-time memorization" are functionally reparameterized linear attention mechanisms over the current sequence.
- **RE:Memorise Role & Relevance:**
  - Directly reinforces our `Titans Appendix C` finding (`linear LMM with \eta_t=0 = Gated DeltaNet`).
  - Sets a **higher scientific bar** for RE:Memorise (`RQ-01`, `RQ-02`, `RQ-05`): updating an inner matrix during inference does not prove genuine continual consolidation unless the system demonstrates persistence, selective revision (`E00.3`), and multi-session plasticity (`E00.5`) **beyond equivalent linear attention / recurrent controls (`BL-02`)**.
