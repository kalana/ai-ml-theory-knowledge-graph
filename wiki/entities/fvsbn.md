---
type: entity
flagged-updated: true
tags: [cs236, autoregressive, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.1-FVSBN-notes]]"]
---

# Fully Visible Sigmoid Belief Network (FVSBN)

The simplest [[autoregressive-models|autoregressive model]] (Frey, 1998): apply the [[chain-rule-of-probability]] with zero independence assumptions, and fill every conditional with a plain [[logistic-regression]]:

$$\hat x_i = p_\theta(x_i=1\mid x_{<i}) = \sigma\Big(\alpha_0^{(i)} + \sum_{j<i}\alpha_j^{(i)} x_j\Big).$$

Each variable gets its **own, unshared** weight vector $\boldsymbol\alpha^{(i)}$ — no parameter sharing across positions at all.

## Scoring, sampling, cost

Density: multiply the Bernoulli mass of each conditional (equivalently sum per-pixel binary cross-entropy — log-likelihood is literally $n$ stacked classification scores). Sampling: exact [[ancestral-sampling]], one variable at a time, since $\hat x_i$ needs the *already-sampled* $x_{<i}$. Parameter count: $\sum_{i=1}^n i = O(n^2)$ — quadratic, because every conditional is a separate, ever-widening logistic regression (~307k for binarised MNIST).

## The weakness that drives everything after it

Logistic regression is **linear** — a flat hyperplane decision boundary in the space of earlier pixels. Real images need curved, long-range, non-linear structure ("does this pixel continue a stroke that started 40 pixels ago?"), which a straight line can't express. Trained models produce blurry blobs, not crisp objects. This single limitation motivates [[nade]] (add a hidden layer), which in turn motivates [[made]] and beyond.

Related: [[autoregressive-models]], [[chain-rule-of-probability]], [[logistic-regression]], [[nade]].
