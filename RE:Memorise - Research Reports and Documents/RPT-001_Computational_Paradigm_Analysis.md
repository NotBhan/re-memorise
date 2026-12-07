# `RPT-001`: Computational Paradigm Analysis — Token-Centric vs. State-Centric Computation

- **Document ID:** `RPT-001`
- **Work Package:** `P00.1`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Primary RQs:** `CRQ`, `RQ-01`, `RQ-07`, `RQ-08`

---

## 1. Problem Framing

Most contemporary intelligent systems equate "cognition" with **autoregressive token sequence modeling**: every new interaction re-materializes past context inside a token prompt (optionally augmented by vector retrieval), runs parallel self-attention across that window, and emits discrete tokens one by one. Even multi-step "reasoning" typically relies on externalizing intermediate states as natural-language tokens (chain-of-thought).

RE:Memorise investigates whether an alternative computational substrate—in which **evolving persistent latent state** is primary—can resolve five structural tensions of token-centric pipelines:
1. Ephemeral working inference vs. persistent knowledge incorporation.
2. External retrieval/context-reconstruction overhead vs. native state continuity.
3. Parameter overwriting vs. stability-plasticity preservation.
4. Next-token likelihood optimization vs. predictive latent sufficiency.
5. Prompt-recomputed state vs. autonomously evolving state dynamics.

---

## 2. Structural Comparison of Paradigms

| Analytical Axis | Token-Centric (`Transformer / LLM`) | Token + Retrieval (`RAG / RMT`) | Native Latent-State (`RE:Memorise Target`) |
| :--- | :--- | :--- | :--- |
| **Where knowledge lives at deployment** | Frozen weights $\theta_0$ + transient KV cache | Frozen $\theta_0$ + external index or $m$ memory tokens | Evolving latent state $(z_t, M_t)$ + transition operators |
| **State across session gap** | Reset (unless transcript re-fed) | Re-queried via similarity search / token slot pass | Persists directly inside $(z_t, M_t)$ (`H1`) |
| **Cost per new observation** | $O(N)$–$O(N^2)$ attention context growth | Retrieval $O(\log D)$ + context re-encoding | Bounded update $O(d)$ / local parameter cost (`H2`) |
| **Reasoning substrate** | Discrete token trajectory $w_{1:K}$ | Retrieved text + discrete token trajectory | Iterative latent evolution $z_t^{(0)} \to \dots \to z_t^{(R)}$ (`H4`) |
| **Primary failure risks** | Context overflow, cost, static knowledge | Retrieval miss, stale chunks, decoupled reasoning | Representation collapse, interference, plasticity loss |

---

## 3. The Tripartite Mechanism Model (`ADR-003`)

`[INTERPRETATION]` A critical foundational finding of `P00.1` is that prior literature routinely blurs three separable properties. A Recurrent Neural Network or Mamba block exhibits **State Persistence** across tokens in a sequence, yet lacks online **Memory Adaptation** across sessions unless its weights or memory module adapt safely. Conversely, continual backpropagation maintains **Adaptation Plasticity**, yet is not designed to retain episodic cross-session knowledge or perform iterative **Latent Inference**.

Therefore, RE:Memorise prohibits treating "memory" as a single scalar capability and mandates evaluating:
1. **State Persistence** (Representation survival across independent episodes — tested in `E00.1`)
2. **Memory Adaptation** (Replay-free update without forgetting or plasticity collapse — tested in `E00.2`, `E00.3`, `E00.5`)
3. **Latent Inference** (Iterative latent computation independent of intermediate tokens — tested in `E00.4`)

---

## 4. Boundary Interface Clarification (`H4`)

Evaluating non-autoregressive computation **does not require** banning symbolic or linguistic interfaces at the *system boundary*. Under our methodological rule:
- An encoder $E_{\text{in}}: \mathcal{X} \to \mathbb{R}^d$ may convert structured observations or boundary symbols into latent observations.
- A readout head $D_{\text{out}}$ may project a converged latent state $z_t^{(R)}$ to a target decision, class, scalar, or boundary sequence.
- **What `H4` forbids** is delegating intermediate multi-step reasoning to an autoregressive token loop ($w_1 \to w_2 \to \dots \to w_k$) as the computational engine.
