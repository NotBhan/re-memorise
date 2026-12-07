# `CRQ` Child Note — Tripartite Decomposition of Persistent Intelligence

Per `ADR-003`, `CRQ` explicitly separates three properties that existing models frequently satisfy only individually:

1. **State Persistence (Representation):** Keeping information alive across disconnected sessions $\mathcal{S}_1, \mathcal{S}_2, \dots$ without raw prompt reconstruction.
2. **Memory Adaptation (Learning):** Incorporating updates into $(z_t, M_t)$ while avoiding both catastrophic forgetting (`Yang et al., 2026`) and plasticity loss (`Dohare et al., 2024`).
3. **Latent Inference (Computation):** Transforming internal representations iteratively via $H_\psi(z_t, M_t, q_t)$ to resolve multi-hop or incomplete queries without emitting token-by-token reasoning chains.

## Mapping to Supporting Questions
- Persistence core → [`RQ-01`](../RQ-01%20-%20Persistent%20Latent%20State/README.md)
- Adaptation core → [`RQ-02`](../RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md), [`RQ-03`](../RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/README.md), [`RQ-05`](../RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/README.md), [`RQ-06`](../RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/README.md)
- Latent inference core → [`RQ-04`](../RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md)
- Paradigm & cost evaluation → [`RQ-07`](../RQ-07%20-%20State%20Evolution%20vs%20Context%20Retrieval/README.md), [`RQ-08`](../RQ-08%20-%20Computational%20and%20Representational%20Trade-offs/README.md)
