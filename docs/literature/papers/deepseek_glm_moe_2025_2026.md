# Paper Audit — Frontier Sparse & MoE Transformers (`GLM-4.5/4.6`, `DeepSeek-V3.2`, `DeepSeek-V4`)

- **Primary Sources:**
  1. `DeepSeek-V3.2`: DeepSeek-AI, Aixin Liu, et al. (*DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models*, `arXiv:2512.02556`, submitted Dec 2, 2025).
  2. `DeepSeek-V4`: DeepSeek-AI, Anyi Xu, et al. (*DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence*, `arXiv:2606.19348`, submitted Apr 26, 2026, preview technical report).
  3. `GLM-4.5 / GLM-4.6`: GLM-4.5 Team / Zhipu AI & Tsinghua University (`Aohan Zeng` et al., *GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models*, `arXiv:2508.06471`, submitted Aug 8, 2025; `GLM-4.5` `355B` total / `32B` active at `128K` context, `GLM-4.5-Air` `106B`; `zai-org/GLM-4.6` retaining `355B` MoE / `32B` active [`~357B` safetensors footprint on HF] at `200K` context).
  4. `DeepSeek-R1` *(RL Reasoning Contrast)*: DeepSeek-AI (`Daya Guo`, Wenfeng Liang, et al., *DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning*, `arXiv:2501.12948`, Jan 2025; *Nature* 645(8081):633–638, Sep 17, 2025, `DOI:10.1038/s41586-025-09422-z`).

## 1. Actual Architectural Mechanisms (Kept Strictly Distinct)
- **GLM-4.5 / 4.6 & DeepSeek-R1:** Sparse Mixture-of-Experts (`MoE`) decoder Transformers with RL-trained or hybrid reasoning modes (switching between token-space thinking traces and direct response). **Not** recurrent latent state or test-time adaptation.
- **DeepSeek-V3.2:** MoE Transformer introducing **DeepSeek Sparse Attention (`DSA`)** for lower-cost long-context attention (`arXiv:2512.02556`). **Not** continual memory.
- **DeepSeek-V4 (`Pro` 1.6T/49B active; `Flash` 284B/13B active):** Scales to 1M-token context via hybrid **Compressed Sparse Attention (`CSA`)** + **Heavily Compressed Attention (`HCA`)**, Manifold-Constrained Hyper-Connections (`mHC`), and `Muon` optimization (`arXiv:2606.19348`), cutting 1M-context inference FLOPs to ~27% and KV cache to ~10% vs. `DeepSeek-V3.2`.

## 2. Three-Way Evidence Audit & RE:Memorise Relevance
- **Verified Boundaries:** All five model families remain **autoregressive token decoders** whose deployment state is strictly an ephemeral KV cache cleared after each context window, with frozen post-training weights.
- **RE:Memorise Relevance (`RQ-07`, `RQ-08`):** Establishes the current upper baseline of token-centric context scaling. RE:Memorise should not compete on 1M-token raw prompt ingestion; instead, it tests whether compact persistent latent states support cross-session continual learning and non-autoregressive inference that sparse attention alone cannot provide.
