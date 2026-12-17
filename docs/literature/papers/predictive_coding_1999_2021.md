# Paper Audit - Predictive Coding (`Rao & Ballard, 1999` & `Millidge et al., 2021`)

- **Citations:**
  1. Rajesh P. N. Rao, Dana H. Ballard. *Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects*. *Nature Neuroscience*, 2(1):79–87, 1999.
  2. Beren Millidge, Anil Seth, Christopher L. Buckley. *Predictive coding: a theoretical and experimental review*. `arXiv:2107.12979`, 2021.

## 1. Methodological Contribution & Audited Equations (`2107.12979` & `2308.07870` Eqs. 5, 7, 10, 13, 50, 59)
- Hierarchical recurrent energy model minimizing variational free energy ($E_t = \frac{1}{2}\sum (e_{i,t})^2 = \sum_\ell D_{KL}$, `Eqs. 7, 13, 59`) with top-down predictions $u_t^\ell = W^\ell \phi(x_t^{\ell+1})$ and precision-weighted errors $\tilde{\varepsilon}^\ell = \Sigma_\ell^{-1} \varepsilon^\ell$.
- **Iterative Activity Settling (`Eq. 5` / `NGC Eq. 10`):** Holds weights fixed while running $T$ local settling updates over hidden activities $x_t^\ell$:
  $$\Delta x_t^\ell = \gamma\big(-e_t^\ell + \phi'(x_t^\ell) \odot (W^\ell)^\top e_t^{\ell-1}\big), \qquad \text{or NGC decoupled }(W^\ell, E^\ell)$$
- **Slow Synaptic Update & Natural-Gradient Equivalence (`Millidge 2021`):** Under fixed-prediction assumptions, settled prediction errors converge to exact backpropagation gradients, while learnable precision matrices $\Sigma_\ell^{-1}$ act as inverse-variance curvature scaling implementing natural-gradient updates. `Salvatori et al. (2023/2026)` documents implicit weight updates and memory-augmented `BayesPCN` variants.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDFs 2107.12979` & `2308.07870`):**
  - `Rao & Ballard (1999)` reproduces extra-classical receptive-field phenomena (`end-stopping` in V1) from local error minimization.
  - `Millidge et al. (2021)` proves conditions for backprop gradient equivalence, biased competition equivalence (`Eq. 50`), and precision natural-gradient interpretation (`Eq. 59`). `Salvatori et al. (2023 / Neural Networks 2026)` synthesizes local inference vs. parallel weights+activity updates (`Eqs. 5–6`), calibrated graph/CNN classification, and `BayesPCN` sample-level forgetting resistance.
- **Author Claims / Framing:**
  - Presents predictive coding as a unified, biologically plausible inference-and-learning algorithm minimizing variational free energy.
- **RE:Memorise Relevance & Limitations:**
  - **Crucial Distinction (Predictive Inference vs. Reconstruction):** Classical predictive coding minimizes reconstruction error at sensory layers ($r_0 = x$). By contrast, `JEPA` (`LeCun 2022`, `I-JEPA 2023`) predicts *abstract latent representations* rather than raw sensory details, avoiding wasted capacity on unpredictable pixel/token noise (`GAP-05`).
  - **What It Informs:** Provides a clear iterative latent settling mechanism for `H4` (`RQ-04`), while illustrating why predictive error $\varepsilon_t$ can drive surprise/uncertainty (`RQ-06`) and why `State-Level Adaptation` (activity settling) differs from `Structural Learning` (weight updates) (`RQ-09`).
