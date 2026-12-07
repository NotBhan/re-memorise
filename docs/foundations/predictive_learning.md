# P00.3 Foundation — Predictive Representation Learning (JEPA & PSRs)

> **Work Package:** `P00.3 — Latent Representation Foundations`  
> **Primary Links:** [RQ-01](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) · [RQ-04](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) · [GAP-05](../RESEARCH_GAPS.md)

---

## 1. Why Predictive Sufficiency Replaces Reconstruction

Conventional generative models (including autoregressive token decoders and masked pixel autoencoders) optimize reconstruction of raw observations $x_t$. This forces finite internal state capacity to memorize unpredictable, high-frequency noise or syntactic surface details rather than task-relevant abstract invariants.

Two foundational traditions motivate RE:Memorise's **Predictive Sufficiency** principle:

### A. Joint-Embedding Predictive Architecture (`LeCun, 2022`; `I-JEPA`, Assran et al., CVPR 2023)
- Instead of predicting raw target $y$, JEPA encodes both context $x$ and target $y$ into abstract representation spaces:
  $$s_x = \text{Enc}_x(x), \qquad s_y = \text{Enc}_y(y), \qquad \hat{s}_y = \text{Pred}(s_x, z)$$
- The Energy-Based Model (EBM) discrepancy is computed directly in latent space:
  $$F(x, y) = D(s_y, \hat{s}_y) = \| s_y - \text{Pred}(s_x, z) \|_2^2$$
- **Preventing Representation Collapse:** Without anti-collapse mechanisms, encoders trivially map all inputs to a constant vector ($F = 0$). **I-JEPA** avoids contrastive negative sampling by combining an asymmetric stop-gradient Exponential Moving Average (EMA) target encoder with multi-block large-scale masking; **VICReg** uses explicit variance-invariance-covariance regularization.
- **Implication for RE:Memorise:** Prediction and inference can occur directly in representation space without pixel or token generation (`H4`), while discrepancy $F(x, y)$ naturally defines a latent **surprise / contradiction signal** (`RQ-06`).

### B. Predictive State Representations (`PSRs`, Littman, Sutton, & Singh, NeurIPS 2001)
- Rather than postulating unobservable latent state labels (as in POMDPs), PSRs define the state of a dynamical system directly as a vector of **action-conditional predictions of future observation outcomes** (*tests*).
- **Theoretical Guarantee:** Littman et al. (2001) proved that any finite POMDP has a linear PSR representation requiring no more core predictions than the minimal POMDP state count, grounded purely in observable quantities.
- **Implication for RE:Memorise:** Formalizes the exact meaning of **Predictive Sufficiency** (`Property 5`): an internal latent state $(z_t, M_t)$ only needs to preserve whatever statistics are sufficient to predict future outcomes and answer future queries $\mathcal{Q}_{\ge t}$.

---

## 2. Synthesis Gap (`GAP-05`)
Neither I-JEPA nor classical PSRs solve **continual multi-session memory consolidation** or **belief revision under contradiction**:
- I-JEPA is trained offline over static image datasets with a fixed EMA teacher.
- Linear PSRs struggle with high-dimensional continual non-stationarity unless unified with expressive nonlinear memory (`Titans`/`Hope`) and plasticity maintenance (`Dohare et al., 2024`).
