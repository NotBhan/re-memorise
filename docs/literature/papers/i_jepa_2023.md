# Paper Audit — *I-JEPA: Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (CVPR 2023)

- **Citation:** Mahmoud Assran, Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat, Yann LeCun, Nicolas Ballas. *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture*. CVPR 2023 (arXiv:2301.08243).
- **Verified URLs:** [Meta Research](https://ai.meta.com/research/publications/self-supervised-learning-from-images-with-a-joint-embedding-predictive-architecture/) · [arXiv:2301.08243](https://arxiv.org/abs/2301.08243)

## 1. Core Contributions & Audited Equations (Section 3 & Appendix A–C)
- Implements Yann LeCun's JEPA paradigm: instead of reconstructing pixels (MAE) or enforcing augmentation invariance (SimCLR/DINO), a narrow transformer predictor $g_\phi$ predicts target block *representations* $\mathbf{s}_y(i) = \{ \mathbf{s}_{y_j} \}_{j \in B_i}$ from a single sparse visible context block $\mathbf{s}_x$ and positional mask tokens $\{\mathbf{m}_j\}_{j \in B_i}$:
  $$\hat{\mathbf{s}}_y(i) = g_\phi\big(\mathbf{s}_x, \{\mathbf{m}_j\}_{j \in B_i}\big), \qquad \mathcal{L}_{\text{JEPA}} = \frac{1}{M}\sum_{i=1}^M D\big(\mathbf{s}_y(i), \hat{\mathbf{s}}_y(i)\big) = \frac{1}{M}\sum_{i=1}^M \frac{1}{|B_i|}\sum_{j \in B_i}\|\hat{\mathbf{s}}_{y_j} - \mathbf{s}_{y_j}\|_2^2$$
- **Multi-Block Masking & Collapse Prevention (`§3`, `App A.1`):** Samples $M = 4$ target blocks (`scale in (0.15, 0.2)`, `aspect in (0.75, 1.5)`), masked at the *output* of the EMA stop-gradient target encoder ($\bar{\theta} \leftarrow \tau \bar{\theta} + (1-\tau)\theta$), and $1$ context block (`scale in (0.85, 1.0)`) with overlapping target regions removed. No `[cls]` token is used (average-pooled patch readout).

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full HTML`):**
  - Scales cleanly with ViT backbones (e.g., ViT-Huge/14 trained on ImageNet on 16 A100s in `<72h`), outperforming `MAE` and `data2vec` on ImageNet-1% and linear probing with `5.3x` fewer epochs (`ViT-H/16_448` reaches `87.1%` fine-tuned vs. `MAE 87.8%` at 1600 epochs).
  - **Key Audited Ablations (`App C`):** Output masking of target encoder beats input masking (`67.3%` vs. `56.1%` ImageNet-1%); bottleneck predictor width `384` beats wider `1024` (`70.7%` vs. `68.4%`), directly motivating our narrow `64 -> 32 -> 64` predictor bottleneck in `BL-05` (`p00_baseline_operational_parity_spec.md`); depth `12` beats `6` (`66.9%` vs. `64.0%`).
- **Author Claims / Framing:**
  - Predicting in abstract latent space avoids wasting capacity on unpredictable pixel-level details and moves SSL toward generalizable world-model representations.
- **RE:Memorise Interpretation & Limitations:**
  - Provides the foundational template for **Predictive Sufficiency (`GAP-05`)** and **Latent-Space Prediction (`H4`, `E00.4`)**: RE:Memorise's internal state $(z_t, M_t)$ should predict *future latent query outcomes*, not reconstruct raw observation histories.
  - Limitation: I-JEPA is an **offline static-dataset encoder**, lacking persistent cross-episode state, online memory updates, or continual forgetting resistance.
