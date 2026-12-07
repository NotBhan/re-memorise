# P00.3 Foundation — Latent Representations & Mathematical Framework

> **Work Package:** `P00.3 — Latent Representation Foundations`  
> **Primary Links:** [Charter §3](../CHARTER.md) · [RQ-01](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) · [RQ-04](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) · [Formal Math Models](../../research/mathematical_models/formal_definitions.md)

---

## 1. Architecture-Agnostic State-Evolution Vocabulary

Without committing to MLPs, RNNs, SSMs, attention, or gradient updates, let a system receive a stream of observations across discrete or continuous episodes:
$$X_{1:t} = (x_1, x_2, \ldots, x_t), \qquad x_i \in \mathcal{X}$$

At step $t$, the system maintains:
- An **active/working latent state**: $z_t \in \mathcal{Z}$
- An optional **collection of persistent memory states**: $M_t = \{m_t^{(1)}, m_t^{(2)}, \ldots, m_t^{(k)}\} \in \mathcal{M}$

Governed by three abstract operators:
1. **State Evolution:**
   $$z_t = F_\theta(z_{t-1}, x_t, M_{t-1})$$
2. **Memory Evolution:**
   $$M_t = G_\phi(M_{t-1}, z_t, x_t)$$
3. **Latent Inference:**
   $$\hat{y}_t = H_\psi(z_t, M_t, q_t)$$
   where $q_t \in \mathcal{Q}$ denotes an inference objective, probe, or query, and $H_\psi$ may perform iterative internal transformations $z_t^{(0)} \to z_t^{(1)} \to \dots \to z_t^{(R)}$ before producing $\hat{y}_t$.

*(Note: $\theta, \phi, \psi$ may denote fixed transition parameters, slow meta-parameters, or adaptable state depending on the candidate mechanism.)*

---

## 2. Five Formal Properties Required of $(z_t, M_t)$

1. **Persistence:** Across a session boundary where $x_{\text{gap}}$ carries no direct task reminder (or time elapses between episodes $E_a$ and $E_b$), mutual utility $\mathcal{U}(H_\psi(z_{E_b}, M_{E_b}, q_{E_a}))$ remains strictly above stateless controls $H_\psi(z_{\text{reset}}, M_{\text{init}}, q_{E_a})$.
2. **Plasticity:** Given a genuinely novel distribution or fact $(x_t, y_t)$ orthogonal to prior observations, update operators $(F_\theta, G_\phi)$ achieve bounded adaptation error $\epsilon_{\text{new}}(t)$ without requiring full historical replay $X_{1:t-1}$, and without secular degradation as $t$ grows.
3. **Stability:** Under subsequent updates from unrelated observations $X_{t+1:t+\Delta}$, loss on previously encoded query family $\mathcal{Q}_{\text{old}}$ satisfies bounded drift: $\mathcal{L}(H_\psi(z_{t+\Delta}, M_{t+\Delta}, q_{\text{old}})) - \mathcal{L}(H_\psi(z_t, M_t, q_{\text{old}})) \le \delta_{\text{tol}}$.
4. **Compositionality:** Given independent knowledge items encoded from disjoint sessions $E_1$ and $E_2$, $H_\psi(z_t, M_t, q_{1 \land 2})$ synthesizes valid relational or multi-hop inferences that never co-occurred in a single observation window.
5. **Predictive Sufficiency:** $(z_t, M_t)$ need **not** invertibly reconstruct $X_{1:t}$. It is sufficient iff for the future query family $\mathcal{Q}_{\ge t}$, the conditional risk under $(z_t, M_t)$ matches an oracle with full history access within tolerance $\epsilon_{\text{suff}}$, while achieving strict compression ($I(X_{1:t}; z_t, M_t) \ll H(X_{1:t})$).

---

## 3. Six Mandatory Conceptual Distinctions (Part V Requirement)

| Concept | Definition in RE:Memorise | What It Is *Not* |
| :--- | :--- | :--- |
| **1. Persistent State** | Internal representation $(z_t, M_t)$ surviving across session boundaries. | Does *not* imply continual learning or stability on its own (e.g., a carried hidden state can silently overwrite past knowledge). |
| **2. Continual Parameter Adaptation** | Online modification of model weights $\theta$ or fast weights during deployment/test time. | Not automatically safe long-term consolidation; naive SGD at test time triggers forgetting and plasticity loss. |
| **3. Episodic Memory** | Specific, context-bound event/observation traces indexed by time, context, or key-value binding. | Not abstract generalizable structure; storing raw episodes scales poorly without compression or consolidation. |
| **4. Semantic Memory** | Slowly evolving, compressed, cross-episode structural abstractions and invariants. | Not an immutable pretrained weights snapshot; must remain revisable under contradiction (`RQ-06`). |
| **5. Latent-State Inference** | Computing conclusions via iterative dynamics $H_\psi$ directly inside $\mathcal{Z} \times \mathcal{M}$. | Not autoregressive token generation step-by-step (CoT). |
| **6. Predictive State Representation (PSR)** | Representing state via predictions of future observation-action outcomes (*Littman et al., 2001*) or target embeddings (*JEPA*). | Not generative pixel/token reconstruction of past inputs. |
