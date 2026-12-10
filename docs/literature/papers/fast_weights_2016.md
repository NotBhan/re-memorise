# Paper Audit: *Using Fast Weights to Attend to the Recent Past* (`Ba et al., NeurIPS 2016`)

- **Citation:** Jimmy Ba, Geoffrey Hinton, Volodymyr Mnih, Joel Z. Leibo, Catalin Ionescu. *Using Fast Weights to Attend to the Recent Past*. Advances in Neural Information Processing Systems (`NIPS 2016`), `arXiv:1610.06258`.
- **Verified URLs:** [arXiv:1610.06258](https://arxiv.org/abs/1610.06258) · [PDF](https://arxiv.org/pdf/1610.06258)

## 1. Core Contributions & Audited Equations
- Introduces a fast associative weight matrix $A(t) \in \mathbb{R}^{d_h \times d_h}$ changing faster than slow gradient weights yet slower than activations (`Eq. 1`):
  $$A(t) = \lambda A(t-1) + \eta h(t) h(t)^\top$$
  with paper defaults $\eta = 0.5$ and decay $\lambda \in \{0.9, 0.95\}$ across experiments.
- **Two-Stage Transition With Inner Settling Loop (`Method 1`):** Compute preliminary vector $h_0(t+1) = f(W h(t) + C x(t))$, hold $[W h(t) + C x(t)]$ as sustained boundary condition, and run $S$ inner attractor settling iterations with **Layer Normalization (`LN`)** to stabilize scalar-product scaling:
  $$h_{s+1}(t+1) = f\!\Big(\mathrm{LN}\big([W h(t) + C x(t)] + A(t) h_s(t+1)\big)\Big), \qquad h(t+1) = h_S(t+1)$$
- Proves $A(t) h_s(t+1)$ is mathematically equivalent to attending over all earlier hidden vectors $h(\tau)$ weighted by their dot-product similarity and exponential decay $\lambda^{t-\tau}$.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Stabilized via LayerNorm, fast weights solve multi-step associative retrieval where standard RNN/LSTM layers fail, and outperform single-timescale baselines without storing explicit external activity lists.
- **Author Claims / Framing:** Fast decaying outer-product weights bridge short-term neural activations and slow structural weights.
- **RE:Memorise Relevance (`RQ-01`, `RQ-02`, `BL-02`, `E00.1`, `E00.2`):**
  - Historical ancestor of linear attention (`Schlag et al., 2021`), `DeltaNet` (`Yang et al., 2024`), and `Titans` (`Behrouz et al., 2025`).
  - Limitation: Additive outer-product accumulation suffers interference saturation without error-correcting delta updates or explicit forgetting gates, and `A(t)` resets between sequences unless carried explicitly across sessions.
