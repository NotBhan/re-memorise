# Paper Audit — Predictive Coding (`Rao & Ballard, 1999` & `Millidge et al., 2021`)

- **Citations:**
  1. Rajesh P. N. Rao, Dana H. Ballard. *Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects*. *Nature Neuroscience*, 2(1):79–87, 1999.
  2. Beren Millidge, Anil Seth, Christopher L. Buckley. *Predictive coding: a theoretical and experimental review*. `arXiv:2107.12979`, 2021.

## 1. Methodological Contribution & Equations
- Hierarchical recurrent network where top-down feedback carries **predictions** of lower-level activity and feedforward pathways pass **prediction residuals** ($\varepsilon_l = r_l - g(r_{l+1})$).
- Inference proceeds by **iterative local energy minimization** over latent neural activities $r_l$ to settle prediction errors, while synaptic weights update slowly to minimize expected free energy / squared error.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - `Rao & Ballard (1999)` reproduces extra-classical receptive-field phenomena (e.g., end-stopping in V1) from local error minimization.
  - `Millidge et al. (2021)` proves mathematical conditions under which predictive coding's local iterative settling approximates backpropagation gradients.
- **Author Claims / Framing:**
  - Presents predictive coding as a unified, biologically plausible inference-and-learning algorithm minimizing variational free energy.
- **RE:Memorise Relevance & Limitations:**
  - **Crucial Distinction (Predictive Inference vs. Reconstruction):** Classical predictive coding minimizes reconstruction error at sensory layers ($r_0 = x$). By contrast, `JEPA` (`LeCun 2022`, `I-JEPA 2023`) predicts *abstract latent representations* rather than raw sensory details—avoiding wasted capacity on unpredictable pixel/token noise (`GAP-05`).
  - **What It Informs:** Provides a clear iterative latent settling mechanism for `H4` (`RQ-04`), while illustrating why predictive error $\varepsilon_t$ can drive surprise/uncertainty (`RQ-06`) and why `State-Level Adaptation` (activity settling) differs from `Structural Learning` (weight updates) (`RQ-09`).
