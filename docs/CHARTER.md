# RE:Memorise — Research Charter

> **Project:** RE:Memorise — *Persistent Intelligence Through Continual Latent-State Evolution*  
> **Parent Initiative:** Refined Engine (RE)  
> **Research Classification:** Experimental Machine Learning / Neural Architectures / Continual Learning  
> **Architecture Direction:** Native latent-state architecture (architecture-agnostic during P00)  
> **Primary Objectives:** Continual learning + latent-state inference  
> **Research Posture:** Experimental, hypothesis-driven, falsification-first  
> **Charter Status:** **FROZEN (`v1.0`, `2026-12-07` — Owner Approved per `ADR-009`; changes require explicit ADR justification)**

---

## 1. Project Identity & Core Boundary

RE:Memorise investigates an alternative computational foundation for intelligent systems: one in which **persistent internal representations**, **state evolution**, and **continual learning** are primary computational mechanisms rather than auxiliary features attached to a conventional language model.

> **Foundational Boundary:** RE:Memorise is **not** initially a project to build a better memory module for an LLM. It is an investigation into whether an intelligent computational system can learn, remember, and infer through continuously evolving internal states. We do **not** assume that a Transformer, autoregressive decoder, vector database, RAG pipeline, or natural-language tokens must form the foundation.

---

## 2. Research Problem

Contemporary language models demonstrate strong sequence modeling and generalization capabilities, yet their standard computational paradigm raises several foundational research questions:

1. Knowledge acquired during inference is not necessarily incorporated into persistent model parameters or internal representations.
2. Long-term context frequently requires external storage, retrieval, or repeated context reconstruction across interactions.
3. Continual adaptation introduces risks of catastrophic forgetting, representation drift, and loss of plasticity.
4. Autoregressive generation makes next-token prediction the primary training objective, which does not necessarily optimize persistent understanding or state evolution.
5. A model's working representation is typically reconstructed by re-processing its current input window rather than maintained as an independently evolving cognitive state.

These are research motivations rather than universal claims about every existing architecture. Recurrent models, state-space models (SSMs), test-time learning systems, and memory-augmented architectures already investigate parts of this problem. RE:Memorise investigates whether a unified computational foundation can address these limitations together.

---

## 3. Central Research Question (CRQ)

> **CRQ:** *Can we construct a neural computational system that continuously learns from observations, maintains persistent latent representations, and performs inference through the evolution of those representations, without depending on autoregressive token prediction as its primary computational mechanism?*

Supporting Research Questions `RQ-01` through `RQ-08` are cataloged in [`RESEARCH_QUESTIONS.md`](RESEARCH_QUESTIONS.md) and expanded in [`Research Questions/`](../Research%20Questions/README.md).

---

## 4. Tripartite Scientific Ambition

RE:Memorise strictly distinguishes three computational mechanisms that must be evaluated independently before attempting unification:

| Mechanism | Axis | Core Question |
| :--- | :--- | :--- |
| **State Persistence** | Representation | Does the system maintain an internal representation across separate observations and episodes? |
| **Memory Adaptation** | Learning | Can the system incorporate genuinely new information into its persistent representation without full-history replay or loss of plasticity? |
| **Latent Inference** | Computation | Can the system perform meaningful multi-step computation and arrive at new conclusions through its internal representations? |

Equating a sequence hidden state with continual learning, or equating short-term test-time weight updates with long-term consolidation, is explicitly rejected.

### Three Distinct Forms of Learning (`ADR-006`)
In addition to separating representation, adaptation, and inference, RE:Memorise distinguishes three forms of learning across timescales:
1. **State-Level Adaptation (Fast Timescale):** Updating the current internal representation $z_t$ from incoming observations.
2. **Memory-Level Consolidation (Intermediate Timescale):** Integrating information into persistent representations $M_t$ that survive individual processing episodes.
3. **Structural Learning (Long Timescale):** Modifying the system's underlying representational or computational capabilities ($\theta, \phi, \psi$ or structural capacity).

Updating hidden state does not automatically constitute learning new knowledge, and updating memory parameters does not automatically improve a system's underlying ability to learn. This separation is tracked explicitly in `RQ-09`.

---

## 5. Research Scope

### In Scope
- Continual and online learning (including loss of plasticity and stability-plasticity dynamics)
- Latent representation learning and predictive representation learning (JEPA, PSRs)
- Recurrent neural computation, state-space models, and continuous-time dynamical systems
- Associative and distributed memory (Modern Hopfield networks, fast weights, attractor dynamics)
- Hierarchical and multi-timescale memory and optimization (e.g., Nested Learning / Continuum Memory)
- Latent-state transition models and non-autoregressive inference
- Knowledge retention, consolidation, contradiction detection, and neural plasticity

### Out of Scope Initially
- Building a conversational assistant or user-facing product
- Developing a RAG product or vector database
- Fine-tuning an existing LLM as the primary research contribution
- Optimizing natural-language token generation quality
- Product deployment and UI engineering
- Claiming biological equivalence to human memory or human cognition

*(Exclusions may only be reconsidered when experimental evidence justifies doing so.)*

---

## 6. Success Criteria

RE:Memorise is **not** successful merely because it trains a working neural network. It must demonstrate:

1. Persistent internal state across separate, independent observations/sessions.
2. Measurable incorporation of genuinely new sequential information.
3. Retention of previously learned information (including under contradiction and distribution shift).
4. Inference computed using the accumulated internal state rather than full input replay.
5. Generalization beyond memorized training examples (including incomplete or unseen queries).
6. Reproducible advantages—or clearly characterized, quantified trade-offs—against matched baselines.

> **Scientific Standard:** A negative experimental result is acceptable and valuable. An unsupported architectural claim is not.
