---
type: concept
flagged-updated: true
tags: [probability, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Curse of Dimensionality

The space of possible high-dimensional data grows **exponentially** with dimension, while data and compute stay finite. For $n$ binary variables there are $2^n$ configurations; a full joint probability table needs $2^n - 1$ parameters ([[cs236-lecture-01]]).

Concrete scale:

- One RGB pixel: $256^3 - 1 \approx 16.8$M parameters.
- Binarised MNIST ($28 \times 28$, $n = 784$): $2^{784} \approx 10^{236}$ — far beyond the $\approx 10^{80}$ atoms in the observable universe.
- A phone photo: $\sim 10^{800{,}000}$ possible images vs ImageNet's $1.5 \times 10^7$ samples — spectacularly underdetermined.

## The escape: structural assumptions

| Assumption | Parameters (binary) | Cost |
|---|---|---|
| None (full table) | $2^n - 1$ | intractable |
| Full independence | $n$ | generates noise — no correlations |
| [[chain-rule-of-probability]] alone | $2^n - 1$ | identity, no savings |
| First-order Markov | $2n - 1$ | only local correlations |
| [[bayesian-networks]], max $k$ parents | $O(n \cdot 2^k)$ | tunable |

Two complementary remedies ([[cs236-lecture-01]]):

1. **[[conditional-independence]] assumptions** — drop conditioning variables (Bayesian networks, Markov chains).
2. **Parameter sharing via neural networks** — keep full conditioning but replace exponential tables with compact learnable functions ([[autoregressive-models]]).

The saving grace of real data: it is not uniform over the exponential space. Dogs, bedrooms, and English sentences occupy tiny, highly structured sub-regions; the model's job is to discover that structure.
