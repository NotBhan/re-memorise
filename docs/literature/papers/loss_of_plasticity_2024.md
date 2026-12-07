# Paper Audit — *Loss of plasticity in deep continual learning* (Nature, 2024)

- **Citation:** Shibhansh Dohare, J. Fernando Hernandez-Garcia, Qingfeng Lan, Parash Rahman, A. Rupam Mahmood, Richard S. Sutton. *Loss of plasticity in deep continual learning*. *Nature*, Vol. 632, pp. 768–774, August 2024 (DOI: `10.1038/s41586-024-07711-7`; preprint arXiv:2306.13812).
- **Verified URLs:** [Nature](https://www.nature.com/articles/s41586-024-07711-7) · [PMC11338828](https://pmc.ncbi.nlm.nih.gov/articles/PMC11338828/) · [arXiv:2306.13812](https://arxiv.org/abs/2306.13812)

## 1. Core Contributions & Mechanism
- Demonstrates that standard deep networks trained with backpropagation continually lose their capacity to learn new tasks over extended sequences ("loss of plasticity").
- Proposes **Continual Backpropagation (CBP)**: tracks each hidden unit's age $a_l$ and utility $u_l$; among units older than maturity threshold $m$, continually selects a small fraction $\rho$ of lowest-utility units and randomly reinitializes their weights.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - On Continual ImageNet (sequences of binary classification tasks), standard backpropagation drops from ~89% early accuracy down to ~77% by task 2000 (linear-network performance); class-incremental CIFAR-100 shows rising fractions of dead units (<1% active) and late accuracy degradation.
  - Occurs across architectures, activations, optimizers (Adam and Dropout often worsen plasticity loss), whereas $L^2$ regularization, Shrink-and-Perturb, and especially **Continual Backpropagation** sustain plasticity across thousands of tasks (and RL/PPO tasks).
- **Author Claims / Framing:**
  - Concludes that gradient descent alone is fundamentally insufficient for indefinite continual learning; a non-gradient source of diversity/reinitialization is necessary.
- **RE:Memorise Interpretation & Limitations:**
  - Vital guardrail for **H5** and **GAP-04**: persistent parameters or states do *not* automatically remain plastic. If RE:Memorise adapts state via gradient updates (like `Titans` or `Hope`), plasticity decay over long streams must be measured directly (`E00.5`).
  - Conversely, CBP solves *adaptation to new tasks* by sacrificing unused units rather than guaranteeing *retention of old cross-session knowledge*. Unifying CBP-style renewal with stable persistent memory is an open question for `RQ-05`.
