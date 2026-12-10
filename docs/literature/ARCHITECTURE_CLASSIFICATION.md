# `02`: Architecture Classification (`P00` Reconciled `21`-System Inventory)

> **Principle (§3.1):** Frontier systems must not be lumped into vague labels such as "looped inference" or "memory LLMs." Each system is classified by functional role and verification depth matching [`COMPARATIVE_MATRIX.md`](COMPARATIVE_MATRIX.md).

---

## 1. Unified `21`-System Functional Classification (`Matches COMPARATIVE_MATRIX.md`)

| System | Role Category & Evidence Tier | Persistent State (Cross-Session) | Static Lookup | Online Adaptation | Recurrent Computation | Latent Processing (Non-AR) | External Retrieval |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Titans` (`LMM` / Hybrids)** | Architecture (`Full Text + Eqns`) | ✅ $\mathcal{M}_t$ (single stream) | ⚠️ Persistent tokens | ✅ Surprise + decay | ✅ Chunked recurrence | ⚠️ Hybrid Attn (`MAC`/`MAG`/`MAL`) | ❌ |
| **`Nested Learning / Hope`** | Architecture (`Full Text + Eqns`) | ✅ Multi-rate CMS blocks | ❌ | ✅ Self-modifying | ✅ Multi-frequency | ⚠️ Evaluated in AR LM | ❌ |
| **`LaCT` (`Zhang et al., 2025`)** | Architecture (`Full Text + Eqns`) | ⚠️ Fast weights (per run) | ❌ | ✅ 2K–1M chunk Muon | ✅ Fast-weight recurrence | ⚠️ Multi-D / sequence | ❌ |
| **`CogNGen` (`Ororbia & Kelly`)** | Cognitive Architecture (`Full Text + Eqns`) | ✅ Episodic VSA + NGC | ❌ | ✅ Local NGC + single-trial | ✅ Hierarchical PC loops | ✅ Latent/VSA control | ⚠️ MINERVA 2 table |
| **`Mamba / S6`** | Sequence Architecture (`Full Text + Eqns`) | ⚠️ Within-sequence $h_t$ | ❌ | ❌ | ✅ Linear SSM | ⚠️ Sequence step | ❌ |
| **`DeltaNet`** | Sequence Recurrence (`Full Text + Eqns`) | ⚠️ Sequence matrix $\mathbf{S}_t$ | ❌ | ⚠️ Within-stream delta | ✅ Matrix recurrence | ⚠️ Matrix query | ❌ |
| **`TTT-KV Binding` (`2602.21204`)** | Sequence Layer (`Full Text + Eqns`) | ⚠️ Equivalent linear state | ❌ | ⚠️ Equivalent linear attn | ✅ Parallelizable attn | ❌ (Sequence layer) | ❌ |
| **`RMT`** | Memory Transformer (`Full Text + Eqns`) | ⚠️ Segment tokens only | ❌ | ❌ | ✅ Segment carry | ❌ (AR tokens) | ❌ |
| **`DNC`** | External-RAM Arch (`Core Eqns`) | ⚠️ Episode RAM matrix | ❌ | ⚠️ Controller writes | ✅ LSTM controller | ❌ | ✅ Content/link RAM |
| **`MoE + Sparse Attn` (`GLM-4.5/4.6`, `DeepSeek-V3.2/V4`)** | Token-Scaling Arch (`Partial Eqns`) | ❌ KV cache only | ❌ | ❌ | ❌ | ❌ (AR / Token CoT) | ❌ |
| **`I-JEPA / JEPA`** | Latent Predictive Control (`Full Text + Eqns`) | ❌ Static weights | ❌ | ❌ | ❌ | ✅ Latent target pred | ❌ |
| **`Modern Hopfield / DeepRC`** | Associative Attractor (`Full Text + Eqns`) | ⚠️ Static stored $\mathbf{X}$ | ❌ | ❌ | ✅ Energy settling | ✅ Attractor settling | ⚠️ Explicit pattern matrix |
| **`Predictive Coding`** | Hierarchical Energy (`Full Text + Eqns`) | ⚠️ Settled activities $r_l$ | ❌ | ⚠️ Local error plasticity | ✅ Iterative settling | ⚠️ Sensory reconstruction | ❌ |
| **`Predictive State Representations`** | Observable Test State (`Core Eqns`) | ⚠️ Test vector $p(t\mid h)$ | ❌ | ⚠️ Trajectory estimation | ✅ State transition | ✅ Observable test pred | ❌ |
| **`Universal Transformer`** | Depth-Loop Control (`Full Text + Eqns`) | ❌ Resets per input | ❌ | ❌ | ✅ Tied depth steps | ⚠️ Token-slot refinement | ❌ |
| **`Standard Transformer`** | Token-Window Control (`Reference`) | ❌ Ephemeral KV cache | ❌ | ❌ | ❌ | ❌ (AR tokens) | ❌ |
| **`DeepSeek Engram`** | Static Lookup Control (`Full Text + Eqns`) | ❌ Table frozen post-train | ✅ $O(1)$ N-gram | ❌ | ❌ | ❌ (AR tokens) | ⚠️ Static hash table |
| **`CBP` (`Dohare et al.`)** | CL Plasticity Method (`Full Text + Eqns`) | ❌ Tracks stream | ❌ | ✅ Unit renewal | ❌ (Method) | ❌ (Method) | ❌ |
| **`EWC`** | CL Stiffness Method (`Full Text + Eqns`) | ✅ Anchored weights | ❌ | ✅ Fisher-penalized SGD | ❌ (Method) | ❌ (Method) | ❌ |
| **`A-GEM`** | CL Projection Method (`Full Text + Eqns`) | ✅ Consolidated weights | ❌ | ✅ Projected SGD | ❌ (Method) | ❌ (Method) | ⚠️ Episodic ref buffer |
| **`CL Replay & Stiffness` (`GEM`, `DER++`, `SI`)** | CL Methods (`Full Text + Eqns`) | ✅ Consolidated / buffered | ❌ | ✅ Distilled / regularized | ❌ (Method) | ❌ (Method) | ⚠️ Raw/logit buffer (`GEM`/`DER++`) |

### Provisional Entry (Excluded From `21`-Row Verified Inventory)

| System | Classification (`Vendor Docs Only`) | Persistent State (Cross-Session) | Static Lookup | Online Adaptation | Recurrent Computation | Latent Processing (Non-AR) | External Retrieval |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`GLM-5.4` (`LIT-28`, Provisional)** | Looped Depth Transformer (`No Technical Paper`) | ❌ Resets per prompt | ❌ | ❌ | ✅ 2-pass 28L loop | ⚠️ Gated per-token pass | ❌ |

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
