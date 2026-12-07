# Paper Audit — Frontier Sparse & MoE Transformers (`GLM-4.5/4.6`, `DeepSeek-V3.2`, `DeepSeek-V4`)

- **Primary Sources:**
  1. `DeepSeek-V3.2`: DeepSeek-AI, Aixin Liu, et al. (`arXiv:2512.02556`, Dec 2025).
  2. `DeepSeek-V4`: DeepSeek-AI (`arXiv:2606.19348`, submitted Apr 26, 2026, preview technical report).
  3. `GLM-4.5 / GLM-4.6`: Zhipu AI (Jul 2025 / Sep 2025 official releases; `355B/32B` at `128K` context and `357B/32B` at `200K` context).

## 1. Actual Architectural Mechanisms (Kept Strictly Distinct)
- **GLM-4.5 / 4.6:** Sparse Mixture-of-Experts (`MoE`) decoder Transformers with a **hybrid reasoning mode** (switching between token-space thinking traces and direct response). **Not** recurrent latent state or test-time adaptation.
- **DeepSeek-V3.2:** MoE Transformer introducing **DeepSeek Sparse Attention (`DSA`)** for lower-cost long-context attention (`arXiv:2512.02556`). **Not** continual memory.
- **DeepSeek-V4 (`Pro` 1.6T/49B active; `Flash` 284B/13B active):** Scales to 1M-token context via hybrid **Compressed Sparse Attention (`CSA`)** + **Heavily Compressed Attention (`HCA`)**, Manifold-Constrained Hyper-Connections (`mHC`), and `Muon` optimization (`arXiv:2606.19348`).

## 2. Three-Way Evidence Audit & RE:Memorise Relevance
- **Verified Boundaries:** All four systems remain **autoregressive token decoders** whose deployment state is strictly an ephemeral KV cache cleared after each context window, with frozen post-training weights.
- **RE:Memorise Relevance (`RQ-07`, `RQ-08`):** Establishes the current upper baseline of token-centric context scaling. RE:Memorise should not compete on 1M-token raw prompt ingestion; instead, it tests whether compact persistent latent states support cross-session continual learning and non-autoregressive inference that sparse attention alone cannot provide.
