# Paper Audit — DeltaNet & Fast Weight Programmers (`Schlag et al., ICML 2021` & `Yang et al., NeurIPS 2024`)

- **Citations:**
  1. Imanol Schlag, Kazuki Irie, Jürgen Schmidhuber. *Linear Transformers Are Secretly Fast Weight Programmers*. ICML 2021 (`arXiv:2102.11174`).
  2. Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, Yoon Kim. *Parallelizing Linear Transformers with the Delta Rule over Sequence Length*. NeurIPS 2024 (`arXiv:2406.06484`).

## 1. Methodological Contribution & Audited Equations (`2406.06484v2` Eqs. 1–8)
- **Schlag et al. (2021):** Proves linear attention equals additive fast-weight memory $W_t = W_{t-1} + v_t k_t^\top$, which suffers interference when keys repeat. Replaces addition with the **delta rule** ($\beta_t = \sigma(\mathbf{W}_\beta \mathbf{x}_t) \in (0, 1)$, readout $\mathbf{o}_t = \mathbf{S}_t \mathbf{q}_t$):
  $$\mathbf{S}_t = \mathbf{S}_{t-1}(\mathbf{I} - \beta_t \mathbf{k}_t \mathbf{k}_t^\top) + \beta_t \mathbf{v}_t \mathbf{k}_t^\top$$
- **Yang et al. (2024, `DeltaNet`, Eqs. 3–8):** Reparameterizes $\mathbf{I} - \beta_t \mathbf{k}_t \mathbf{k}_t^\top$ as generalized Householder matrices using memory-efficient WY representation ($\mathbf{w}_{[t]}^r, \mathbf{u}_{[t]}^r$), enabling chunkwise parallel recurrence over length-$C$ chunks:
  $$\mathbf{S}_{[t+1]} = \mathbf{S}_{[t]} + \big(\mathbf{U}_{[t+1]} - \mathbf{W}_{[t+1]}\mathbf{S}_{[t]}^\top\big)^\top \mathbf{K}_{[t+1]}, \qquad \mathbf{O}_{[t+1]} = \mathbf{Q}_{[t+1]}\mathbf{S}_{[t]}^\top + (\mathbf{Q}_{[t+1]}\mathbf{K}_{[t+1]}^\top \odot \mathbf{M})\big(\mathbf{U}_{[t+1]} - \mathbf{W}_{[t+1]}\mathbf{S}_{[t]}^\top\big)$$
  cutting total sequential depth from $L$ to $L/C$ with $O(LCd + Ld^2)$ total work.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full HTML`):**
  - `Schlag et al. (2021)` shows delta-rule updates outperform additive linear transformers on associative retrieval when keys repeat or update.
  - `Yang et al. (2024)` achieves `100%` on synthetic `In-Context Recall`, `Noisy Recall`, and `Selective Copy` (`71.8` avg vs. `Mamba 69.3` and `GLA 60.0`), and trains `340M` (15B tokens) and `1.3B` (100B tokens) models on SlimPajama outperforming `Mamba` and `GLA` on perplexity and recall-intensive benchmarks (`SWDE`, `SQuAD`, `FDA`).
- **Author Claims / Framing:**
  - Error-correcting delta updates fix linear attention's associative recall bottleneck while retaining linear-time $O(N)$ sequence scaling.
- **RE:Memorise Relevance & Limitations:**
  - **Direct Link to Titans Appendix C:** `Titans` proves linear LMM reduces to Gated DeltaNet when surprise momentum $\eta_t = 0$.
  - **Limits:** Memory $\mathbf{S}_t$ is a fixed-rank linear matrix ($d_k \times d_v$) reset per sequence/episode unless carried forward, and outer-network projection weights remain frozen at deployment (`ADR-003`).
  - **Hypotheses Informed:** `H1`, `H2`, `RQ-01`, `RQ-02`, `RQ-09` (state-level fast-weight adaptation baseline).
