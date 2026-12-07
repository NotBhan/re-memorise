# `RQ-01` Child Note — Experiment Design `E00.1` (Persistence Across Sessions)

- **Tests Hypothesis:** `H1` (*Cross-session retention*) & `H6` (*Incomplete query generalization*)
- **Synthetic Environment Concept:**
  - Session $\mathcal{S}_1$: Present sparse relational bindings / entity attributes $(e_i, a_j, v_k)$ sequentially.
  - **Hard Session Boundary:** Clear all transient activation caches, input buffers, and attention windows; preserve **only** persistent latent state $(z_t, M_t)$.
  - Gap Sessions $\mathcal{S}_2 \dots \mathcal{S}_{G}$: Inject $G \in \{0, 5, 20, 50\}$ uninformative or orthogonal distractor observations.
  - Probe Session $\mathcal{S}_{G+1}$: Query $\mathcal{S}_1$ facts + incomplete partial cues without re-presenting $\mathcal{S}_1$ inputs.
- **Baselines (`BL-01`, `BL-02`, `BL-03`):**
  - `BL-01`: Stateless control (must remain at random chance after boundary).
  - `BL-02`: GRU / Selective-SSM recurrent state carried across sessions (parameter & byte matched).
  - `BL-03`: External key-value episodic buffer matched on persistent state byte footprint.
- **Falsification Criterion:** If latent state accuracy on $\mathcal{S}_1$ probes decays to `BL-01` baseline levels under moderate distractor gaps $G$, `H1` is falsified for that state architecture.
