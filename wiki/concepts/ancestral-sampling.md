---
type: concept
flagged-updated: false
tags:
  - sampling
  - inference
  - cs236
created: 2026-07-05
updated: 2026-07-05
sources:
  - "[[cs236-lecture-01]]"
---

# Ancestral Sampling

The standard procedure for drawing exact samples from any distribution expressed as a chain-rule or [[bayesian-networks|Bayesian-network]] factorisation ([[cs236-lecture-01]]):

```
1. Order variables topologically (parents before children)
2. For each variable in order:
     sample x_i ~ p(x_i | sampled values of its parents)
3. Return (x_1, ..., x_n)
```

Each step samples from a small conditional (e.g. a categorical) — trivially easy — and the result is a valid sample from the full joint. Correctness follows directly from the [[chain-rule-of-probability]].

For [[autoregressive-models]] the "parents" of $x_i$ are all preceding variables $x_{<i}$: sample $x_1 \sim p(x_1)$, then $x_i \sim p(x_i \mid x_{<i})$ for $i = 2, \ldots, n$.

**Strength:** exact sampling, no approximation. **Weakness:** inherently sequential — one variable at a time, so generation is slow for large $n$ (e.g. pixel-by-pixel images, token-by-token text). This is the sampling bottleneck of autoregressive models versus one-shot samplers like GANs ([[generative-models]]).
