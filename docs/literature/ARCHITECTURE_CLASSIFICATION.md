# `02` — Architecture Classification (`P00` Reconciliation)

> **Principle (§3.1):** Frontier systems must not be lumped into vague labels such as "looped inference" or "memory LLMs." Each system is classified strictly by what its mechanism actually performs.

---

## 1. Functional Classification Across Six Mechanisms

| System | Primary Category | Persistent State (Cross-Session) | Static Lookup | Online Adaptation | Recurrent Computation | Latent Processing (Non-AR) | External Retrieval |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`GLM-4.5 / 4.6`** | MoE + Hybrid Reasoning | ❌ KV cache only | ❌ | ❌ | ❌ | ❌ (Token CoT) | ❌ |
| **`DeepSeek-V3.2`** | MoE + Sparse Attention (`DSA`) | ❌ KV cache only | ❌ | ❌ | ❌ | ❌ (AR tokens) | ❌ |
| **`DeepSeek-V4`** | MoE + Hybrid Compressed Attn (`CSA`/`HCA`) | ❌ KV cache only | ❌ | ❌ | ❌ | ❌ (AR tokens) | ❌ |
| **`DeepSeek Engram`** | **Static Conditional Lookup** (*Negative Control*) | ❌ Table frozen post-train | ✅ $O(1)$ N-gram | ❌ | ❌ | ❌ (AR tokens) | ⚠️ Static hash table |
| **`Universal Transformer`** | **Recurrent Depth Refinement** (*Inference Control*) | ❌ Resets per input | ❌ | ❌ | ✅ Tied depth steps | ⚠️ Token-slot refinement | ❌ |
| **`GLM-5.4`** | **Looped Depth Transformer** (*Inference Control*) | ❌ Resets per prompt | ❌ | ❌ | ✅ 2-pass 28L loop | ⚠️ Gated per-token pass | ❌ |
| **`LaCT` (Zhang et al., 2025)** | **Large-Chunk Test-Time Training** | ⚠️ Fast weights (per run) | ❌ | ✅ 2K–1M chunk Muon | ✅ Fast-weight recurrence | ⚠️ Multi-D / sequence | ❌ |
| **`CogNGen` (Ororbia & Kelly)** | **Embodied Predictive + VSA Memory** | ✅ Episodic VSA + NGC | ❌ | ✅ Local NGC + single-trial | ✅ Hierarchical PC loops | ✅ Latent/VSA control | ⚠️ Holographic episodic |
| **`RMT`** | Token-Carried Segment Recurrence | ⚠️ Segment tokens only | ❌ | ❌ | ✅ Segment carry | ❌ (AR tokens) | ❌ |
| **`Mamba / S6`** | Selective State-Space Model | ⚠️ Within-sequence $h_t$ | ❌ | ❌ | ✅ Linear SSM | ⚠️ Sequence step | ❌ |
| **`DeltaNet`** | Delta-Rule Fast-Weight Recurrence | ⚠️ Sequence matrix $\mathbf{S}_t$ | ❌ | ⚠️ Within-stream delta | ✅ Matrix recurrence | ⚠️ Matrix query | ❌ |
| **`TTT-KV Binding`** | Reparameterized Linear Attention (`2602.21204`) | ⚠️ Equivalent linear state | ❌ | ⚠️ Equivalent linear attn | ✅ Parallelizable attn | ❌ (Sequence layer) | ❌ |
| **`Titans` (`LMM` / Hybrids)** | Test-Time Neural Memory | ✅ $\mathcal{M}_t$ (single stream) | ⚠️ Persistent tokens | ✅ Surprise + decay | ✅ Chunked recurrence | ⚠️ Hybrid Attn (`MAC`/`MAG`/`MAL`) | ❌ |
| **`Nested Learning / Hope`** | Multi-Rate Nested Optimization (`CMS`) | ✅ Multi-rate blocks | ❌ | ✅ Self-modifying | ✅ Multi-frequency | ⚠️ Evaluated in AR LM | ❌ |
| **`I-JEPA`** | Latent Predictive Encoder | ❌ Static weights | ❌ | ❌ | ❌ | ✅ Latent target pred | ❌ |
| **`Modern Hopfield / DeepRC`** | Continuous Associative Attractor | ⚠️ Static stored $\mathbf{X}$ | ❌ | ❌ | ✅ Energy settling | ✅ Attractor settling | ⚠️ Explicit pattern matrix |
| **`DNC`** | Differentiable External RAM | ⚠️ Episode RAM matrix | ❌ | ⚠️ Controller writes | ✅ LSTM controller | ❌ | ✅ Content/link RAM |
| **`EWC` / `A-GEM`** | Continual Optimization Regularizer / Projection | ✅ Consolidated weights | ❌ | ✅ Task stream SGD | — (Method) | — (Method) | ⚠️ `A-GEM` replay buffer |
| **`CBP` (Dohare et al.)** | Plasticity-Preserving Optimizer | ❌ Tracks stream | ❌ | ✅ Unit renewal | — (Method) | — (Method) | ❌ |

---

## 2. Five-Property Continual-State Breakdown

Following the P00 reconciliation framework, adaptive memory architectures must be evaluated along **five orthogonal continual-state properties** rather than treating persistence as monolithic:

| Property | Operational Question | Canonical Failure When Missing | Primary Testbed |
| :--- | :--- | :--- | :---: |
| **1. State Persistence** | Does previously acquired information survive session boundaries and distractors? | State wipes or decays to chance (`BL-01`) | `E00.1` |
| **2. Plasticity** | Can the system keep incorporating genuinely new information late in a stream? | Dead units & rank collapse (`Dohare et al., 2024`) | `E00.5` |
| **3. Selective Revision** | Can it modify outdated or contradicted beliefs cleanly? | Refuses updates or treats contradiction as noise | `E00.3` |
| **4. Interference Resistance** | Does new learning or revision spare unrelated prior knowledge? | Catastrophic forgetting (`Yang et al., 2026`) | `E00.3`, `E00.5` |
| **5. State Stability** | Does the internal representation remain well-conditioned rather than drifting or collapsing? | Representation collapse (`JEPA`) or unbounded blow-up | `E00.1`, `E00.4` |
