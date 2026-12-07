# Paper Audit — *I-JEPA: Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (CVPR 2023)

- **Citation:** Mahmoud Assran, Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat, Yann LeCun, Nicolas Ballas. *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture*. CVPR 2023 (arXiv:2301.08243).
- **Verified URLs:** [Meta Research](https://ai.meta.com/research/publications/self-supervised-learning-from-images-with-a-joint-embedding-predictive-architecture/) · [arXiv:2301.08243](https://arxiv.org/abs/2301.08243)

## 1. Core Contributions & Equations
- Implements Yann LeCun's JEPA paradigm: instead of reconstructing pixels (MAE) or enforcing augmentation invariance (SimCLR/DINO), a predictor predicts target block *representations* from a spatially distributed context block:
  $$\mathcal{L}_{\text{JEPA}} = \| \text{EMA-TargetEnc}(y) - \text{Pred}(\text{ContextEnc}(x), \text{mask}) \|_2^2$$
- Prevents trivial representation collapse via asymmetric stop-gradient EMA target encoder + multi-block large-scale masking.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - Scales cleanly with ViT backbones (e.g., ViT-Huge/14 trained on ImageNet on 16 A100s in <72 hours), learning semantic representations strong on linear probing, object counting, and depth prediction without hand-crafted color/blur augmentations.
- **Author Claims / Framing:**
  - Predicting in abstract latent space avoids wasting capacity on unpredictable pixel-level details and moves SSL toward generalizable world-model representations.
- **RE:Memorise Interpretation & Limitations:**
  - Provides the foundational template for **Predictive Sufficiency (`GAP-05`)** and **Latent-Space Prediction (`H4`, `E00.4`)**: RE:Memorise's internal state $(z_t, M_t)$ should predict *future latent query outcomes*, not reconstruct raw observation histories.
  - Limitation: I-JEPA is an **offline static-dataset encoder**, lacking persistent cross-episode state, online memory updates, or continual forgetting resistance.
