# Formal Mathematical Definitions (`P00.3` Working Sheet)

Reference sheet mirroring [`RPT-003`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md):

1. **System Tuple:** $\mathfrak{S} = (\mathcal{X}, \mathcal{Z}, \mathcal{M}, \mathcal{Q}, \mathcal{Y}, F_\theta, G_\phi, H_\psi)$
2. **State Evolution:** $z_t = F_\theta(z_{t-1}, x_t, M_{t-1})$
3. **Memory Evolution:** $M_t = G_\phi(M_{t-1}, z_t, x_t)$ where $M_t = \{m_t^{(1)}, \dots, m_t^{(k)}\}$
4. **Iterative Latent Inference ($H_\psi$):** $u^{(0)} = \text{init}(z_t, q_t),\ u^{(r+1)} = \mathcal{T}_\psi(u^{(r)}, M_t, q_t),\ \hat{y}_t = \text{Readout}(u^{(R)})$
5. **Metrics (`ADR-004`):**
   - Average Accuracy: $A_T = \frac{1}{T}\sum_{i=1}^T a_{T,i}$
   - Forgetting Measure: $F_T = \frac{1}{T-1}\sum_{i=1}^{T-1}\max_{t \in \{i\dots T-1\}}(a_{t,i} - a_{T,i})$
   - Backward Transfer: $\text{BWT}_T = \frac{1}{T-1}\sum_{i=1}^{T-1}(a_{T,i} - a_{i,i})$
   - Forward Transfer: $\text{FWT}_T = \frac{1}{T-1}\sum_{i=2}^T(a_{i-1,i} - \bar{b}_i)$
