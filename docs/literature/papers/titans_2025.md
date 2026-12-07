# Paper Audit — *Titans: Learning to Memorize at Test Time* (NeurIPS 2025)

- **Citation:** Ali Behrouz, Peilin Zhong, Vahab Mirrokni. *Titans: Learning to Memorize at Test Time*. NeurIPS 2025 (arXiv:2501.00663, submitted Dec 31, 2024).
- **Verified URLs:** [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4ca07aa108036f80cbb5b82285fd4b1-Abstract-Conference.html) · [arXiv:2501.00663](https://arxiv.org/abs/2501.00663)

## 1. Core Mechanism & Equations
- Introduces a neural long-term memory module ($\mathcal{M}_t$, e.g., deep MLP) trained at test time via an associative memory loss gradient (**surprise**), **momentum** over recent surprise, and **adaptive forgetting (weight decay)**:
  $$\mathcal{M}_t = (1 - \alpha_t)\mathcal{M}_{t-1} + S_t, \qquad S_t = \eta_t S_{t-1} - \theta_t \nabla \ell(\mathcal{M}_{t-1}; x_t)$$
  where $\alpha_t \in (0, 1)$ is data-dependent decay/forgetting, $\eta_t$ decays past surprise, and $\theta_t$ scales momentary surprise.
- **Architectural Variants:**
  - `MAC` (Memory as a Context): retrieves from neural memory and concatenates with persistent memory + current window for attention.
  - `MAG` (Memory as a Gate): combines sliding-window attention and neural memory via gating.
  - `MAL` (Memory as a Layer): stacks neural memory sequentially with sliding-window attention.
  - `LMM`: standalone Long-term Memory Module without attention.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - Outperforms Transformers and linear recurrent baselines (e.g., Mamba2, DeltaNet, TTT) on language modeling, common-sense reasoning, genomics, and time series benchmarks reported in the paper; scales effectively past 2M-token needle-in-a-haystack (`BABILong`) benchmarks.
  - Ablation study (Table 4) confirms removing weight decay (forgetting), momentum, deep non-linear memory (vs. linear), 1D convolution, or persistent memory degrades perplexity/accuracy, with weight decay and momentum showing major impact.
- **Author Claims / Framing:**
  - Frames attention as short-term memory and the test-time updated MLP as human-inspired long-term memory driven by surprise.
- **RE:Memorise Interpretation & Limitations:**
  - **Appendix C Equivalence (`LMM = Generalized Gated DeltaNet`):** In Appendix C, Behrouz et al. prove that for a linear matrix memory $\mathcal{M}_t = W_t$ under associative loss $\ell(\mathcal{M}; x_t) = \frac{1}{2}\|\mathcal{M}_t \mathbf{k}_t - \mathbf{v}_t\|_2^2$, setting surprise momentum $\eta_t = 0$ makes `LMM` mathematically equivalent to **Gated DeltaNet** (`Yang et al., 2024`). `LMM` generalizes Gated DeltaNet via (1) momentum ($\eta_t > 0$), (2) deep MLP memory, and (3) inter-chunk non-linear recurrence.
  - `MAC`, `MAG`, and `MAL` remain **attention-hybrid sequence architectures**, not pure non-token-centric latent inference machines.
  - `LMM` standalone is the closest precedent for `GAP-01`, yet its inner loss is still pairwise key-value regression along a single long context rather than evaluated across **disjoint continual sessions with explicit contradiction (`E00.3`), distribution shifts (`E00.5`), or non-autoregressive reasoning (`H4`)**.
  - Confirms **weight decay / forgetting ($\alpha_t$)** + **surprise momentum** are empirically vital for online memory management (`RQ-02`, `RQ-05`).
