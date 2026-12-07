# Paper Audit — DeltaNet & Fast Weight Programmers (`Schlag et al., ICML 2021` & `Yang et al., NeurIPS 2024`)

- **Citations:**
  1. Imanol Schlag, Kazuki Irie, Jürgen Schmidhuber. *Linear Transformers Are Secretly Fast Weight Programmers*. ICML 2021 (`arXiv:2102.11174`).
  2. Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, Yoon Kim. *Parallelizing Linear Transformers with the Delta Rule over Sequence Length*. NeurIPS 2024 (`arXiv:2406.06484`).

## 1. Methodological Contribution & Equations
- **Schlag et al. (2021):** Proves linear attention equals an additive fast-weight memory $W_t = W_{t-1} + v_t k_t^\top$, which suffers capacity interference when keys are overwritten. Replaces pure addition with the **delta rule**, subtracting the current predicted value before writing:
  $$\mathbf{S}_{t+1} = \mathbf{S}_t(\mathbf{I} - \theta_t \mathbf{k}_t \mathbf{k}_t^\top) + \theta_t \mathbf{v}_t \mathbf{k}_t^\top$$
- **Yang et al. (2024, DeltaNet):** Solves the sequential training bottleneck of the delta rule via a hardware-efficient chunkwise parallel algorithm using Householder matrix products.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - `Schlag et al. (2021)` shows delta-rule updates outperform additive linear transformers on associative retrieval when keys repeat or update.
  - `Yang et al. (2024)` trains 1.3B DeltaNet on 100B tokens, outperforming Mamba and Gated Linear Attention (GLA) on language modeling perplexity and zero-shot benchmarks reported in the paper.
- **Author Claims / Framing:**
  - Error-correcting delta updates fix linear attention's associative recall bottleneck while retaining linear-time $O(N)$ sequence scaling.
- **RE:Memorise Relevance & Limitations:**
  - **Direct Link to Titans Appendix C:** `Titans` proves linear LMM reduces to Gated DeltaNet when surprise momentum $\eta_t = 0$.
  - **Limits:** Memory $\mathbf{S}_t$ is a fixed-rank linear matrix ($d_k \times d_v$) reset per sequence/episode unless carried forward, and outer-network projection weights remain frozen at deployment (`ADR-003`).
  - **Hypotheses Informed:** `H1`, `H2`, `RQ-01`, `RQ-02`, `RQ-09` (state-level fast-weight adaptation baseline).
