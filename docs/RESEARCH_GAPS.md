# RE:Memorise — Preliminary Research Gaps

> **Integrity Rule:** `GAP-01` through `GAP-05` are **candidate research gaps** established as a preliminary research agenda in `P00`. They are **not** claims of novelty. Each gap must be rigorously validated against wider continual learning, state-space, predictive representation, and neural memory literature during `P00.5`–`P00.6` before `P01`.

---

## Gap Matrix

| Gap ID | Title | Core Investigation | Closest Precedents in Literature | Why Gap Remains Unresolved (Initial Assessment) | Linked RQs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GAP-01** | **Persistent representation as computational substrate** | Investigate systems in which persistent latent state is the *primary* computational substrate rather than memory bolted onto attention. | RMT (2022), Titans (2025), Mamba (2023) | RMT and Titans retain Transformer/attention sequence cores; Mamba maintains a sequence hidden state without explicit cross-session continual consolidation. | RQ-01, RQ-02, RQ-07, RQ-08 |
| **GAP-02** | **Unified memory and inference** | Investigate whether the same evolving representations can support both accumulated knowledge and ongoing inference, rather than separating storage (RAG/KV) from reasoning. | Modern Hopfield (2020), DNC (2016), Nested Learning / Hope (2025) | DNC separates controller from external RAM; RAG separates frozen weights from external vector retrieval; Hope bridges learning & architecture via nested optimization, but mostly within autoregressive token modeling. | RQ-04, RQ-07, RQ-08 |
| **GAP-03** | **Multi-timescale state evolution** | Investigate how representations should evolve at distinct rates: immediate observations, accumulated experience, and slowly changing abstractions. | Fast Weights (2016), Nested Learning / CMS (2025) | Classical RNNs use a single timescale; Titans primarily uses two (attention short-term + neural memory long-term) plus persistent tokens; Hope proposes Continuum Memory Systems (CMS), leaving open non-autoregressive latent inference behavior and stability under distribution shifts. | RQ-03, RQ-08 |
| **GAP-04** | **State plasticity** | Investigate how a system preserves learned information while remaining capable of acquiring genuinely new representations without losing adaptability. | Continual Backprop (Dohare et al., Nature 2024), EWC (2017), Yang et al. SLR (2026) | Regularization (EWC) protects old weights at the cost of rigidity; Dohare et al. (2024) show gradient-based deep networks lose plasticity over long sequences unless diversity/reinitialization is injected, yet continual backprop targets task adaptation rather than multi-session memory retention. | RQ-02, RQ-05, RQ-06, RQ-08 |
| **GAP-05** | **Information sufficiency** | Investigate how to determine what information must survive in a latent state for future inference without reconstructing every historical observation. | I-JEPA (2023), LeCun EBM/JEPA (2022), PSRs (Littman et al., 2001) | JEPA predicts future/target embeddings without pixel reconstruction, avoiding wasted capacity, yet standard JEPA training assumes static datasets rather than continual multi-session state evolution and contradiction handling. | RQ-01, RQ-04, RQ-06, RQ-08 |

---

## Preliminary Gap Validation Notes (`P00.0` → `P00.6`)

- **Yang et al. (2026, *Neural Networks* 195:108226)** explicitly conclude from surveying 189 continual learning papers (2010–2025) that most approaches mitigate catastrophic forgetting via mechanisms added *around* conventional pipelines (replay buffers, parameter penalties, task prompts) rather than principled structural/functional rethinking of representation drift and overlap. This independently reinforces investigating `GAP-01` and `GAP-04`, while requiring careful benchmarking against modern replay and parameter-isolation baselines.
- **Behrouz et al. (2025, *Nested Learning / Hope*)** directly address aspects of `GAP-03` (Continuum Memory Systems) and test-time self-modification (`GAP-02`), meaning RE:Memorise **must not** claim novelty for "multi-timescale neural memory" in general. Instead, RE:Memorise's specific unresolved focus is the intersection of **non-autoregressive latent inference (`H4`)**, **cross-session continual consolidation (`H1`, `H5`)**, and **plasticity preservation (`GAP-04`)** under controlled, non-token-centric settings.
