# Pre-Registered Experiment Proposals (`E00.1` – `E00.6`)

> **Status:** Draft Specifications (`P00.6`). Implementation forbidden until `P00` Completion Gate (`RPT-008`) passes.

| ID | Title | Primary RQs | Hypotheses | Baselines Required | Target Horizon |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`E00.1`** | Cross-Session Persistence Under Distractor Gaps | `RQ-01`, `RQ-07` | `H1`, `H6` | `BL-01`, `BL-02`, `BL-03` | `P02` (Days 066–090) |
| **`E00.2`** | Replay-Free Sequential Observation Incorporation | `RQ-02`, `RQ-07` | `H2` | `BL-02`, `BL-04` (Oracle & Byte-Capped) | `P02` (Days 085–110) |
| **`E00.3`** | Belief Revision After Contradictory Information | `RQ-06`, `RQ-05` | `H5` (`ADR-010` Option B) | `BL-02`, `BL-03`, `BL-04` | `P04` Stretch (Days 161–185) |
| **`E00.4`** | Multi-Hop & Incomplete-Cue Latent Inference | `RQ-04`, `RQ-01` | `H4`, `H6` | Single-pass ($K=1$), `BL-05`, Token CoT ref | `P03` (Days 111–138) |
| **`E00.5`** | Long-Horizon Distribution Shift & Plasticity Loss | `RQ-05`, `RQ-08` | `H5` (`H6` Conditional per `ADR-010`) | `BL-02`, `EWC`, `CBP`, `BL-04` | `P03` (Days 135–160) |
| **`E00.6`** | Multi-Timescale Hierarchy vs. Matched Single-Rate | `RQ-03`, `RQ-08` | `H3` | Parameter-matched single-rate `BL-02` | `P04` Stretch (Days 161–185) |

Full metric rules and parity rules are defined in [`docs/specifications/p00_baseline_and_evaluation_spec.md`](../../docs/specifications/p00_baseline_and_evaluation_spec.md).
