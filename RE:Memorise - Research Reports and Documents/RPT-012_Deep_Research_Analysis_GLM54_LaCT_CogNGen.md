# `RPT-012`: Deep Research Analysis - `GLM-5.4`, `LaCT`, `CogNGen` & Cross-Session Gap Synthesis

- **Document ID:** `RPT-012`
- **Date:** 2026-12-07
- **Status:** Verified Deep Research Synthesis (`P00` Gate Remains Unaccepted; `Implementation Scope: FROZEN`)

---

## 1. Critique of Submitted Synthesis Note

The submitted note correctly recognizes that no surveyed system unifies cross-session persistent state, continual adaptation, and non-autoregressive latent inference, and aligns well with `RQ-01`–`RQ-08` and `ADR-007`. Four technical corrections were verified against primary sources:

| Claim in Submitted Note | Verified Fact | Correction |
| :--- | :--- | :--- |
| *"Sinovation's DeepSeek-V3.2/V4"* | DeepSeek is developed by **DeepSeek-AI (High-Flyer)**, not Sinovation Ventures. | Corrected attribution to `DeepSeek-AI`. |
| *"Salvatori et al. 2025"* PC survey | Preprint `arXiv:2308.07870` (2023) published as *"A survey on neuro-mimetic deep learning via predictive coding"* in *Neural Networks* Vol. 195 (`108161`, Epub Oct 2025 / Mar 2026, DOI `10.1016/j.neunet.2025.108161`). | Added exact journal record. |
| *"Continual Training (GEM, DER++, EWC) are outside current charter's online-memory scope"* | `CHARTER.md` §5 explicitly places continual learning, retention, and plasticity in scope, and `E00.5` mandates `EWC`/`A-GEM`/`DER++` inside `BL-04`. | Preserved as mandatory `BL-04` controls. |
| *"Output a latent (vector or symbolic) answer instead of text"* for `RQ-04` | `CHARTER.md` §4 (`H4` methodological rule) explicitly permits boundary output decoders; `H4` tests whether *internal reasoning* iterates in latent space without intermediate token chains. | Clarified boundary-decoder rule. |

---

## 2. Primary Verification of Newly Surfaced Systems (`LIT-28` – `LIT-30`)

### A. `GLM-5.4` (Zhipu AI, Nov 23, 2026) - Loop Transformer Depth Trick (**Provisional - Vendor Release Only**)
- **Provisional Mechanism (Vendor Announcements Only; No Formal Technical Paper):** Vendor releases and cloud model cards (Z.ai, Amazon Bedrock) describe adapting a ~750B `GLM-5` backbone by executing a 28-layer middle block through **two iterative passes** per forward pass (`1M` token context, `128K` output). Treated strictly as **provisional** until an official primary technical paper documents exact equations and gating details.
- **RE:Memorise Classification:** Strictly **intra-prompt iterative depth** (weight-tied compute scaling akin to `Universal Transformer`, Dehghani et al. 2019). Carries **zero cross-session persistent state**, performs **zero inference-time weight updates**, and relies on autoregressive token output.

### B. `LaCT` (*Test-Time Training Done Right*, Zhang et al., MIT & Adobe, `arXiv:2505.23884`, 2025)
- **Verified Mechanism:** Replaces tiny 16–64 token TTT mini-batches (which suffered `<5%` GPU utilization and 1D causal rigidity) with **large-chunk updates (`2K–1M` tokens)**, scaling fast-weight states up to ~40% of model parameters in native PyTorch and supporting `Muon` online updates across 1D LM, video diffusion, and 3D novel-view synthesis.
- **RE:Memorise Classification:** Strong **within-sequence / single-run fast-weight adaptation**, yet fast weights are **discarded between independent tasks/sessions**. Reinforces `TTT-KV (2602.21204)` and `Titans App C`: testing fast-weight persistence *across* session boundaries (`E00.1`) and under contradiction (`E00.3`) remains open.

### C. `CogNGen` (Ororbia & Kelly, `arXiv:2204.00619`) - Embodied Predictive + VSA Cognitive Architecture
- **Verified Mechanism:** Integrates **Neural Generative Coding (NGC)** (predictive processing) with **Hyperdimensional / Vector-Symbolic Architectures (VSAs/HDC)** and MINERVA-inspired episodic/procedural memory modules.
- **Verified Evidence & Relevance:** Demonstrated single-trial episodic recall and continual maze/grid-world adaptation without catastrophic forgetting at small compute scales. Directly validates `ADR-002`: **CPU-scale synthetic environments can isolate multi-store continual memory cleanly** without billion-parameter LLM budgets.

---

## 3. Deep Synthesis for RE:Memorise Goals (`200-Day Tier 1: RQ-01, RQ-02, RQ-04, RQ-05`)

Across all 30 audited works in `P00`, systems cluster into four disjoint islands, none bridging all three mechanisms required by `CRQ`:

```text
  [1. Depth Looping: GLM-5.4, UT]       ──► Deeper per-query compute, ZERO cross-session persistence or adaptation
  [2. Static Lookup: Engram]           ──► Persistent static facts, ZERO online plasticity or revision
  [3. Sequence TTT: Titans, LaCT, TTT] ──► Online within-stream adaptation, resets across sessions / linear-attn bounds
  [4. Embodied VSA/PC: CogNGen]        ──► Small-scale multi-store continual memory, lacks unified non-AR latent reasoning benchmarks
```

### Strategic Implications Before `P01` Unlock
1. **Cross-Session Persistence Test (`RQ-01` / `E00.1`):** Any `Titans`/`LaCT`-inspired fast-weight state $M_t$ carried across hard session boundaries must explicitly beat linear-attention/SSM recurrence (`BL-02`, per `TTT-KV 2602.21204`) and state-scramble controls across $G \ge 20$ distractor sessions.
2. **Hyperdimensional Binding + Latent Settling (`RQ-04` / `E00.4`):** Combining `Modern Hopfield` / `VSA` compositional binding (`CogNGen`) with `JEPA`-style latent predictive sufficiency (`I-JEPA`) provides a concrete CPU-tractable alternative to token-space reasoning (`H4`).
3. **Five-Property Continual Guardrail (`RQ-05` / `E00.3`, `E00.5`):** Measuring `State Persistence`, `Plasticity`, `Selective Revision`, `Interference Resistance`, and `State Stability` separately (`ADR-004`) prevents within-stream fast weights from hiding long-horizon forgetting or Dohare-style plasticity collapse.
