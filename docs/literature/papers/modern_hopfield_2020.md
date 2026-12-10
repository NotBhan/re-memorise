# Paper Audit — Modern Hopfield Networks (`Widrich et al., NeurIPS 2020` & `Ramsauer et al., 2020/ICLR 2021`)

> **Bibliographic Clarification:** The P00 reading brief labeled #7 *"Modern Hopfield Networks and Attention for Immune Repertoire Classification (2021)"* while linking the **NeurIPS 2020** paper (`Widrich et al., 2020`). That paper relies directly on **Ramsauer et al. (arXiv:2008.02217 / ICLR 2021, *Hopfield Networks is All You Need*)**. Both are audited here for strict accuracy.

- **Citations:**
  1. Michael Widrich, Bernhard Schäfl, Milena Pavlović, Hubert Ramsauer, Lukas Gruber, Markus Holzleitner, Johannes Brandstetter, Geir Kjetil Sandve, Victor Greiff, Sepp Hochreiter, Günter Klambauer. *Modern Hopfield Networks and Attention for Immune Repertoire Classification*. **NeurIPS 2020** ([Abstract](https://proceedings.neurips.cc/paper/2020/hash/da4902cb0bc38210839714ebdcf0efc3-Abstract.html)).
  2. Hubert Ramsauer, Bernhard Schäfl, Johannes Lehner, Philipp Seidl, Michael Widrich, et al., Sepp Hochreiter. *Hopfield Networks is All You Need*. arXiv:2008.02217 (v1 Jul 2020, v3 Apr 2021, ICLR 2021; [arXiv](https://arxiv.org/abs/2008.02217)).

## 1. Core Contributions & Audited Equations (`2008.02217v3` Eqs. 2, 33, 40, 408, 549–553)
- Introduces continuous-state Modern Hopfield networks minimizing convex/concave energy (`Eq. 2 / 33`, bounded in $0 \le E \le 2M^2$ with pattern bound $M = \max_i \|\mathbf{x}_i\|$) over stored pattern matrix $\mathbf{X} = (\mathbf{x}_1, \dots, \mathbf{x}_N)$ and state $\boldsymbol{\xi}$:
  $$E(\boldsymbol{\xi}) = -\mathrm{lse}(\beta, \mathbf{X}^\top \boldsymbol{\xi}) + \frac{1}{2}\boldsymbol{\xi}^\top \boldsymbol{\xi} + \beta^{-1}\ln N + \frac{1}{2}M^2$$
- **Fixed-Point Update & Attention Equivalence (`Eqs. 40, 549–553`):** Applying the Concave-Convex Procedure gives globally convergent updates:
  $$\boldsymbol{\xi}^{\text{new}} = \mathbf{X}\,\text{softmax}(\beta \mathbf{X}^\top \boldsymbol{\xi}), \qquad \mathbf{Q} = \mathbf{\Xi}^\top = \mathbf{R}\mathbf{W}_Q,\; \mathbf{K} = \mathbf{X}^\top = \mathbf{Y}\mathbf{W}_K,\; \mathbf{Z} = \mathbf{\Xi}^{\text{new}}\mathbf{W}_V$$
  with Jacobian $\partial \boldsymbol{\xi}^{\text{new}} / \partial \boldsymbol{\xi} = \beta \mathbf{X}(\mathrm{diag}(\mathbf{p}) - \mathbf{p}\mathbf{p}^\top)\mathbf{X}^\top$ (`Eq. 408`). Applying multiple forward steps updates $\boldsymbol{\xi}$ repeatedly without adding trainable parameters.
- **Theorem A5 (Storage Capacity) & Theorem 4:** Stores $N \ge \sqrt{p}\,\hat{c}^{\frac{d-1}{4}}$ patterns ($\hat{c} > 1$) exponentially in dimension $d$, retrieving patterns $\epsilon$-close to fixed points in **one update** with exponentially small error in pattern separation $\Delta_i$, across three regimes (global average, metastable subset average, single fixed point).
- `Widrich et al. (2020)` deploys this as `DeepRC` on massive Multiple Instance Learning (immune repertoire bags of hundreds of thousands of sequences).

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF 2008.02217v3` + `DeepRC` Proceedings):**
  - `Ramsauer et al.` proves global convergence (`Theorem A2`), Theorem A5 exponential capacity, and shows Transformer heads (`BERT-small` ELECTRA / 75 UCI small datasets `<1000` samples) empirically operate in global and metastable fixed-point regimes.
  - `Widrich et al.` outperforms competing methods (including SVMs) on simulated and real-world CMV immune repertoire datasets (`10x5` nested CV ROC-AUC) and extracts predictive sequence motifs.
- **Author Claims / Framing:**
  - Continuous Hopfield layers generalize associative memory into differentiable deep learning building blocks for pooling, association, and attention.
- **RE:Memorise Interpretation & Limitations:**
  - Highlights the **attractor vs. slot** design choice (`RQ-01`, `RQ-04`): iterative settling over an associative energy landscape is a promising *non-autoregressive inference* mechanism (`H4`).
  - However, explicit pattern matrix $\mathbf{X}$ scales linearly in stored items unless patterns are consolidated, pruned, or merged (`RQ-03`, `RQ-06`).
