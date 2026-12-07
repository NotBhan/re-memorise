# Paper Audit — Modern Hopfield Networks (`Widrich et al., NeurIPS 2020` & `Ramsauer et al., 2020/ICLR 2021`)

> **Bibliographic Clarification:** The P00 reading brief labeled #7 *"Modern Hopfield Networks and Attention for Immune Repertoire Classification (2021)"* while linking the **NeurIPS 2020** paper (`Widrich et al., 2020`). That paper relies directly on **Ramsauer et al. (arXiv:2008.02217 / ICLR 2021, *Hopfield Networks is All You Need*)**. Both are audited here for strict accuracy.

- **Citations:**
  1. Michael Widrich, Bernhard Schäfl, Milena Pavlović, Hubert Ramsauer, Lukas Gruber, Markus Holzleitner, Johannes Brandstetter, Geir Kjetil Sandve, Victor Greiff, Sepp Hochreiter, Günter Klambauer. *Modern Hopfield Networks and Attention for Immune Repertoire Classification*. **NeurIPS 2020** ([Abstract](https://proceedings.neurips.cc/paper/2020/hash/da4902cb0bc38210839714ebdcf0efc3-Abstract.html)).
  2. Hubert Ramsauer, Bernhard Schäfl, Johannes Lehner, Philipp Seidl, Michael Widrich, et al., Sepp Hochreiter. *Hopfield Networks is All You Need*. arXiv:2008.02217 (v1 Jul 2020, v3 Apr 2021, ICLR 2021; [arXiv](https://arxiv.org/abs/2008.02217)).

## 1. Core Contributions & Equations
- Introduces continuous-state Modern Hopfield networks whose energy-minimizing update rule over stored patterns $\mathbf{X}$ and state $\xi$ is:
  $$\xi^{\text{new}} = \mathbf{X}\, \text{softmax}(\beta \mathbf{X}^\top \xi)$$
- Proves **exponential storage capacity** in associative dimension, **one-step pattern retrieval** with exponentially small error, three energy-minimum regimes (global average, metastable subset average, single-pattern fixed point), and **exact mathematical equivalence to Transformer softmax attention**.
- `Widrich et al. (2020)` deploys this as `DeepRC` on massive Multiple Instance Learning (immune repertoire bags of hundreds of thousands of sequences).

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - `Ramsauer et al.` proves exponential capacity and shows Transformer heads empirically exhibit Hopfield global/metastable regimes; improves MIL, UCI small-table benchmarks, and drug design benchmarks.
  - `Widrich et al.` outperforms competing methods (including SVMs) on simulated and real-world CMV immune repertoire datasets and extracts predictive sequence motifs.
- **Author Claims / Framing:**
  - Continuous Hopfield layers generalize associative memory into differentiable deep learning building blocks for pooling, association, and attention.
- **RE:Memorise Interpretation & Limitations:**
  - Highlights the **attractor vs. slot** design choice (`RQ-01`, `RQ-04`): iterative settling over an associative energy landscape is a promising *non-autoregressive inference* mechanism (`H4`).
  - However, explicit pattern matrix $\mathbf{X}$ scales linearly in stored items unless patterns are consolidated, pruned, or merged (`RQ-03`, `RQ-06`).
