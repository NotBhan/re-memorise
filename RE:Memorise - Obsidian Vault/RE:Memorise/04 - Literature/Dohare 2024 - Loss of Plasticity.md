---
title: Dohare 2024 - Loss of Plasticity
authors: Shibhansh Dohare, J. Fernando Hernandez-Garcia, Qingfeng Lan, Parash Rahman, A. Rupam Mahmood, Richard S. Sutton
venue: Nature
year: 2024
identifier: 10.1038/s41586-024-07711-7
priority: read-first
area: Continual Learning & Plasticity
persistent_state: Stream weights
continual_updates: Continual Backpropagation (CBP)
latent_inference: Standard FFN/RL
tags:
  - literature
  - continual-learning
  - priority
status: audited-p00
linked_rqs:
  - "[[RQ-05 Stability-Plasticity Balance]]"
  - "[[RQ-02 Experience Incorporation]]"
---

# Loss of plasticity in deep continual learning (Nature, 2024)

- **Links:** [Nature](https://www.nature.com/articles/s41586-024-07711-7) · [PMC11338828](https://pmc.ncbi.nlm.nih.gov/articles/PMC11338828/)
- **Verified Results:** Standard backpropagation degrades Continual ImageNet accuracy from ~89% to ~77% by task 2000 (linear-model level) with widespread dead units; Adam & Dropout can worsen plasticity loss; **Continual Backpropagation (CBP)** selectively reinitializes low-utility units and maintains plasticity indefinitely.
- **RE:Memorise Relevance:** Proves persistent weights/states alone do not stay adaptable ([[GAP-04 State Plasticity]], [[Loss of Plasticity vs Catastrophic Forgetting]]). Key test target in [[E00.5 Distribution Shift Continual Learning]].
