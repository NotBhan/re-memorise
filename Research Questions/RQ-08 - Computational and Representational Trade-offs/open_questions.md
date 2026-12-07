# `RQ-08` Child Note — Open Unresolved Questions

1. Under strict CPU FLOP + memory parity, where does the crossover point lie between compact recurrent/test-time state and small attention over replay buffers?
2. How costly is gradient-based inner test-time updating (`Titans`-style) relative to gradient-free gated / Hebbian outer-product state transitions on CPU?
3. Does iterative latent refinement (`H4`) actually use fewer FLOPs than short discrete CoT on synthetic multi-hop reasoning tasks?
