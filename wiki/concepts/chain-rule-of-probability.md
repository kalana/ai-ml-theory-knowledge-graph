---
type: concept
flagged-updated: true
tags: [probability, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Chain Rule of Probability

Any joint distribution decomposes exactly into a product of conditionals:

$$p(x_1, \ldots, x_n) = \prod_{i=1}^{n} p(x_i \mid x_1, \ldots, x_{i-1})$$

A **universal identity** — no assumptions needed; follows from repeatedly applying the definition of conditional probability ([[cs236-lecture-01]]).

Key properties:

- **Any ordering works.** Every permutation of variables gives a valid decomposition; some orderings yield simpler conditionals (raster order for images, temporal order for text).
- **No free lunch.** By itself it saves nothing: for binary variables the conditionals cost $1 + 2 + 4 + \cdots + 2^{n-1} = 2^n - 1$ parameters — identical to the full table. It reshuffles, it doesn't reduce.
- **Power comes from what you add:** (a) [[conditional-independence]] assumptions that drop conditioning variables (→ [[bayesian-networks]], Markov chains), or (b) neural networks with shared weights replacing tabular conditionals (→ [[autoregressive-models]]).

Applied to a (label, features) pair, the two possible orderings yield the generative and discriminative factorisations — see [[generative-vs-discriminative]].

The chain rule is why any set of conditionals plugged into this factorisation yields a valid probability distribution — the correctness guarantee underlying [[ancestral-sampling]] and all autoregressive generation.

**Full architecture progression:** [[fvsbn]] → [[nade]] → [[made]]/RNNs → [[self-attention|Transformers]]/[[pixelrnn-pixelcnn|PixelCNN]] — see [[autoregressive-models]] and `cs236-lecture-02` for the detailed build-out, and [[kl-divergence-and-mle]] for how these models are actually trained.
