# `RQ-02` Child Note — Verified Literature Evidence

- **Titans (`Behrouz et al., 2025`):** `[VERIFIED SOURCE]` Formulates online incorporation as gradient descent with **past + momentary surprise momentum** and **adaptive weight decay** ($\alpha_t$). Ablation Table 4 shows removing momentum (`28.98` vs `26.67`–`25.70` PPL; `87.12` vs `97.95` NIAH) or removing weight decay (`29.04` PPL; `85.60` NIAH) significantly harms long-horizon memory.
- **Fast Weights (`Ba et al., 2016`):** `[VERIFIED SOURCE]` Uses outer products of recent neural activations to temporarily modify fast connection weights, implementing associative memory of the recent past without storing raw vector copies.
- **Nested Learning (`Behrouz et al., 2025`):** `[VERIFIED SOURCE]` Shows momentum/Adam optimizers themselves are associative memory compressors of gradients, motivating expressive delta-rule / matrix updates like $W_{t+1} = W_t(I - x_t x_t^\top) - \eta_{t+1} \nabla_{W_t} \mathcal{L}$.
- **Mamba (`Gu & Dao, 2023`):** `[VERIFIED SOURCE]` Table 7 shows input-dependent step size $\Delta$ is the strongest single contributor to selective sequence incorporation.
