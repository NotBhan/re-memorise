# `RQ-01` Child Note — Open Unresolved Questions

1. What is the empirical capacity scaling law (bits retained per float32 parameter) of vector state vs. fast-weight MLP vs. Hopfield slot matrix under equal CPU memory budgets?
2. What anti-collapse constraint (variance-covariance regularization vs. spectral normalization vs. EMA target projection) best preserves latent state separability across 50+ distractor sessions without static offline batches?
3. Should persistent state be deterministic, probabilistic (mean + diagonal variance), or hybrid? (Connects directly to `RQ-06`.)
