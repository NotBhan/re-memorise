# P00.4 Foundation — Neural Memory & Multi-Timescale Learning

> **Work Package:** `P00.4 — Memory and State Evolution`  
> **Primary Links:** [RQ-02](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) · [RQ-03](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/README.md) · [GAP-02](../RESEARCH_GAPS.md) · [GAP-03](../RESEARCH_GAPS.md)

---

## 1. Taxonomy of Neural Memory Mechanisms

Existing neural memory approaches span four main architectural paradigms:

1. **Token-Carried Segment Recurrence (`RMT`, Bulatov et al., NeurIPS 2022):**
   - Appends $m$ special memory tokens $[M]$ to Transformer segment inputs; output representations of $[M]$ are passed as initial memory tokens to the next segment.
   - *Strength:* Zero modification to standard Transformer layers; proven transfer across multi-segment algorithmic tasks.
   - *Limitation:* Strictly token-centric; fixed bottleneck $m$; trained via truncated BPTT rather than autonomous continual adaptation.
2. **Fast Weights & Weight-As-Memory (`Ba et al., 2016`; Linear Attention / DeltaNet):**
   - Stores recent associations directly in fast-changing weight matrices $A_t = \lambda A_{t-1} + \eta h_t h_t^\top$, bridging neural activations (ms) and slow weights (epochs).
   - *Strength:* Constant state size, multiplicative associative capacity.
   - *Limitation:* Linear outer-product capacity saturates under non-orthogonal keys unless paired with erasure/delta rules or deep memory.
3. **Test-Time Surprise-Gated Deep Neural Memory (`Titans`, Behrouz et al., NeurIPS 2025):**
   - Treats a deep neural module $\mathcal{M}_t$ (e.g., MLP) as a long-term memory trained at test time via associative key-value loss gradients:
     $$\mathcal{M}_t = (1 - \alpha_t)\mathcal{M}_{t-1} + S_t, \qquad S_t = \eta_t S_{t-1} - \theta_t \nabla \ell(\mathcal{M}_{t-1}; x_t)$$
   - Combines **momentary surprise** ($\nabla \ell$), **past surprise momentum** ($\eta_t S_{t-1}$), and **adaptive forgetting / weight decay** ($\alpha_t$), plus task-level persistent memory tokens.
   - *Relevance & Gap:* Closest precedent for `GAP-01`/`GAP-02` in `LMM` standalone form, yet primary benchmarks focus on language modeling and needle-in-a-haystack token retrieval, and `MAC`/`MAG`/`MAL` variants remain attention hybrids.
4. **Multi-Timescale Nested Optimization & Continuum Memory (`Nested Learning / Hope`, Behrouz et al., NeurIPS 2025):**
   - Refuses the strict architecture vs. optimizer boundary: models learning systems as nested/parallel optimization problems with distinct context flows and update frequencies.
   - Shows classical optimizers (SGD with momentum, Adam) act as associative memory compressing gradient history.
   - Proposes **Continuum Memory Systems (CMS)** — a spectrum of memory modules updated at distinct frequencies $C^{(1)}, C^{(2)}, \dots, C^{(K)}$, paired with self-modifying sequence updates in **Hope**.
   - *Relevance & Gap:* Directly informs `RQ-03` (`H3`). Open question: how CMS dynamics behave in non-autoregressive, synthetic continual-learning regimes with explicit contradiction (`E00.3`) and distribution shift (`E00.5`) under CPU-scale parameter parity.
5. **Differentiable External RAM (`DNC`, Graves et al., Nature 2016):**
   - Decouples an RNN controller from a differentiable matrix $M_t \in \mathbb{R}^{N \times W}$ with content-based addressing, dynamic allocation, and temporal linkage.
   - *Limitation:* High addressing overhead, brittle end-to-end credit assignment on large horizons, and rigid separation between controller and external memory.

---

## 2. Structural Synthesis for RE:Memorise
RE:Memorise does **not** assume any single memory form above. Instead, `P00` establishes design axes to test experimentally in `P01+`:
- **Memory Locus:** Activation state ($z_t$) vs. Fast/Test-Time Weights ($\mathcal{M}_t$) vs. Structured Slot/Attractor Bank ($M_t$).
- **Update Trigger:** Every step ($t \to t+1$) vs. Surprise/Error-gated vs. Event/Session-boundary consolidation.
- **Timescale Spectrum:** Single-rate vs. Dual-rate (fast working + slow memory) vs. Continuum multi-rate.
