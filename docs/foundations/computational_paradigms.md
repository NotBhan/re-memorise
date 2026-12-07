# P00.1 Foundation — Computational Paradigms: Token-Centric vs. State-Centric Systems

> **Work Package:** `P00.1 — Computational Paradigm Analysis`  
> **Primary Links:** [CRQ](../CHARTER.md#3-central-research-question-crq) · [RQ-01](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) · [RQ-07](../../Research%20Questions/RQ-07%20-%20State%20Evolution%20vs%20Context%20Retrieval/README.md) · [GAP-01](../RESEARCH_GAPS.md)

---

## 1. The Computational Divide

Modern foundation models predominantly organize intelligence around **token-centric autoregressive sequence modeling**: given a discrete token history $w_{1:t}$, compute attention across a context window and predict $P(w_{t+1} \mid w_{1:t})$. Even when augmented with vector retrieval (RAG), external scratchpads, or tool calls, the model's working internal state is typically **reconstructed from scratch on every forward pass** over a serialized token buffer rather than maintained as an autonomously evolving persistent representation.

| Dimension | Token-Centric Paradigm (Conventional LLM / Transformer) | External-Memory Augmented Token Paradigm (RAG / RMT) | Native State-Centric Paradigm (RE:Memorise Investigation) |
| :--- | :--- | :--- | :--- |
| **Primary Substrate** | Discrete token sequences + KV cache | Token sequences + external vector index or memory tokens | Persistent latent state $z_t \in \mathcal{Z}$ and structured state $M_t$ |
| **Knowledge Incorporation** | Offline pretraining / fine-tuning; ephemeral in-context conditioning | Append to external DB or pass segment memory tokens | Online/continual state transitions $F_\theta, G_\phi$ without full replay |
| **Working Context Construction** | Recomputed across window ($O(N^2)$ attention or KV-cache growth) | Retrieved via similarity search & re-injected as tokens | Continuously carried forward across session boundaries |
| **Primary Objective** | Next-token likelihood / sequence reconstruction | Token likelihood + retrieval recall | Predictive sufficiency & latent inference $H_\psi(z_t, M_t, q_t)$ |
| **Reasoning Medium** | Autoregressive token emission (Chain-of-Thought) | Retrieved chunks + token emission | Iterative latent-state transformation (boundary decoder optional per H4) |

---

## 2. The Tripartite Mechanism Separation (ADR-003)

A central error in contemporary literature is treating "memory" as monolithic. RE:Memorise decomposes intelligent persistent computation into **three distinct, independently falsifiable mechanisms**:

```text
  Observations x_t ──► [1. State Persistence] ──► Internal Representation (z_t, M_t)
                              │
                              ▼
                       [2. Memory Adaptation] ──► Continual Plasticity + Retention
                              │
                              ▼
  Query q_t ──────────► [3. Latent Inference] ───► Output / Prediction y_hat_t
```

1. **State Persistence (Representation):** Can information survive after an episode or context window terminates, without replaying raw inputs?
   - *Failure mode if isolated:* A standard RNN hidden state persists across steps within a sequence, yet resets between sessions or collapses under long idle horizons.
2. **Memory Adaptation (Learning):** Can new observations reshape the persistent representation without either destroying prior knowledge (**catastrophic forgetting**) or degrading future adaptability (**loss of plasticity**)?
   - *Failure mode if isolated:* A test-time fast-weight module (`Titans`, `TTT`) updates parameters online across a context, yet may overwrite earlier facts or lack stable multi-timescale consolidation across sessions.
3. **Latent Inference (Computation):** Can the system compute answers to novel, compositional, or incomplete queries *inside* latent space via iterative state transformations ($H_\psi$), without externalizing every reasoning step as discrete tokens?
   - *Methodological Rule (`H4`):* Boundary input encoders and boundary output decoders are permitted; requiring autoregressive token chains as the *internal reasoning engine* falsifies `H4`.

---

## 3. Preliminary Architectural Landscape Classification

| Architecture Family | State Persistence | Continual Updates | Native Latent Inference | Key Caveat for RE:Memorise |
| :--- | :--- | :--- | :--- | :--- |
| **Standard Transformer** | Ephemeral (KV window only) / external | Not inherent during inference | Limited (single-pass depth per token) | Reconstructs representation from tokens; $O(N^2)$ context cost. |
| **RNN / Selective SSM (Mamba)** | Recurrent hidden state $h_t$ | Possible in principle, bounded capacity | Yes, within recurrent transition | Selective compression handles sequence modeling, not continual lifelong consolidation. |
| **Recurrent Memory Transformer (RMT)** | Segment-level memory tokens | Limited / segment-trained | Primarily token-centric | Memory carried via token slots inside Transformer attention. |
| **Titans (LMM / MAC / MAG / MAL)** | Neural long-term memory weights $M_t$ | Yes (test-time surprise + decay) | Primarily sequence/attention hybrid | Attention still serves as short-term memory in MAC/MAG/MAL; LMM standalone is closest precedent. |
| **Nested Learning / Hope** | Multi-timescale continuum memory (CMS) | Yes (nested self-modifying updates) | Requires non-token investigation | Evaluated primarily on autoregressive language modeling and token benchmarks. |
| **JEPA (LeCun / I-JEPA)** | Latent representation predictors | Not inherently continual | Latent-space prediction | Trained offline on static datasets; lacks multi-session memory evolution. |

---

## 4. Key Unresolved Questions for `P00.1` → `P01`
- How much of token-centric reasoning's compositional power comes from discrete symbol bottlenecks versus iterative computation depth?
- Can non-autoregressive latent inference (`H4`) solve multi-hop synthetic tasks under strict parameter parity against token-space CoT or attention baselines?
