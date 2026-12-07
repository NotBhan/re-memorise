# `RQ-07` Child Note — Parametric/Latent State Evolution vs. Retrieval

| Dimension | External Retrieval (`RAG / KV Bank / BL-03`) | Segment Token Carry (`RMT`) | Continual Latent State (`RE:Memorise`) |
| :--- | :--- | :--- | :--- |
| **Exact Verbatim Recall** | High (uncompressed raw items stored) | Bounded by $m$ token slots | Low–Moderate (lossy compression unless high capacity) |
| **Cross-Episode Synthesis / Schema Induction** | Weak unless re-read & reasoned in prompt | Medium within attention horizon | Strong target via unified $(z_t, M_t)$ dynamics |
| **Update / Deletion Under Contradiction** | Requires external index mutation/re-ranking | No clean selective eviction | Native revision potential (`E00.3`) |
| **Storage Scaling Over $T$ Sessions** | $O(T)$ linear growth | $O(1)$ per step, fixed $m$ bottleneck | $O(1)$ fixed cap or sub-linear consolidation |

## Honest Scientific Stance
RE:Memorise does **not** assume latent state must strictly dominate verbatim retrieval on exact archival lookup (e.g., memorizing arbitrary random strings). Instead, `RQ-07` investigates **which cognitive functions** (rule abstraction, multi-session state tracking, compositional latent integration) benefit from evolving internal state versus external episodic buffers.
