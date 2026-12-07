# `RPT-010`: P00 Scientific Reconciliation (`Output 04`)

- **Document ID:** `RPT-010`
- **Phase:** `P00 — Scientific Foundation` (`Controlled Literature Reconciliation`)
- **Date:** 2026-12-07
- **Status:** Drafted for Owner Review | **P00 Gate:** **UNACCEPTED** | **Implementation Scope:** **FROZEN (`P01` NOT AUTHORIZED)**

---

## 1. Epistemic Audit of Core RE:Memorise Assumptions

| Assumption / Claim | Status After Reconciliation | Primary Basis | Action / Experimental Implication |
| :--- | :---: | :--- | :--- |
| **Persistent state $\neq$ continual learning** | **Supported** | `Mamba`, `RMT`, `Engram (2601.07372)`, `Universal Transformer` | Retain strict `ADR-003` isolation; include `Engram` (static lookup) and `UT` (depth recurrence) as explicit contrast controls. |
| **Online weight updates $\neq$ genuine memory consolidation** | **Supported** | `TTT-KV Binding (2602.21204)`, `Titans App C` | Require any test-time adaptive model to beat matched linear-attention / `DeltaNet` controls (`BL-02`) across session boundaries. |
| **Persistent systems can lose plasticity over long streams** | **Supported** | `Dohare et al. (Nature 2024)` | Measure plasticity trajectory ($\Delta_{\text{plast}}$) and dead-unit fraction independently of retention in `E00.5`. |
| **Non-generative latent prediction avoids reconstruction waste** | **Supported (Offline)** | `I-JEPA (2023)`, `LeCun (2022)`, `PSRs (2001)` | Remains **unverified in continual multi-session regimes** (`E00.4` tests $\Delta_{\text{suff}} \le \epsilon_{\text{suff}}$). |
| **Multi-timescale memory beats single-timescale controls** | **Partially Supported (LM Only)** | `Nested Learning / Hope (2025)` | Tested only on AR language benchmarks; non-autoregressive synthetic advantage (`H3`) remains **untested** (`E00.6`). |
| **Unified state can support persistence + adaptation + latent inference simultaneously** | **Unresolved (Core CRQ)** | No audited system demonstrates all three non-autoregressively | Core experimental objective of `P01`–`P03` once `P00` Gate is approved. |

---

## 2. Preserved Governance & Mathematical Guardrails

1. **`ADR-007` Preserved Unchanged:** No arbitrary `>90%` recall thresholds or p-value redefinitions of $\epsilon_{\text{suff}}$ are permitted. All bounds derive from pilot baseline variance ($\hat{\sigma}_{\text{null}}$) and Minimum Practically Meaningful Effect (`MPME`) on pilot `seeds 0–4`, then run frozen on confirmatory `seeds 5–14` ([`p00_metric_operationalization.md`](../docs/specifications/p00_metric_operationalization.md)).
2. **Core Questions & Hypotheses Preserved:** `RQ-01`–`RQ-08`, `H1`–`H6`, `GAP-01`–`GAP-05`, `E00.1`–`E00.6`, and `BL-01`–`BL-05` retain their exact original scope and definitions (`ADR-008` defers `RQ-09` expansion).
3. **CPU Feasibility Boundary (`ADR-002`):** Verified hardware (`AMD Ryzen 7 5800H`, 16 threads, `14 GiB` RAM, no GPU) supports small synthetic experiments (`10K–500K` params, `64–4096` float32 state dims). Any billion-parameter MoE (`GLM-4.5/4.6`, `DeepSeek-V4`, `27B Engram`) comparison remains purely architectural/literature-level unless scaled down to toy iso-parameter controls.

---

## 3. P00 Status & Pre-P01 Checklist

`P00` remains **IN PROGRESS / UNACCEPTED**. Before requesting `P01` authorization, remaining work during `Days 001–025` is strictly bounded to:
1. Reconciling `H1`–`H6` individually against the 5-property matrix (`Persistence`, `Plasticity`, `Selective Revision`, `Interference Resistance`, `State Stability`) without altering core definitions.
2. Auditing `E00.1`–`E00.6` baseline parity rules (`BL-01`–`BL-05`, plus `Engram`-style static lookup and `UT`-style depth-only negative controls where relevant).
3. Obtaining explicit project-owner freeze sign-off on [`CHARTER.md`](../docs/CHARTER.md) and [`RPT-008`](RPT-008_P00_Completion_Gate_Assessment.md).
