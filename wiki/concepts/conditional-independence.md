---
type: concept
flagged-updated: true
tags: [probability, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Conditional Independence

$X$ is conditionally independent of $Y$ given $Z$ (written $X \perp Y \mid Z$) if:

$$p(x, y \mid z) = p(x \mid z) \cdot p(y \mid z) \quad \forall x, y, z$$

Once you know $Z$, learning $Y$ adds no information about $X$ ([[cs236-lecture-01]]).

Contrast with full **independence** ($p(x,y) = p(x)p(y)$): mutual independence of all variables collapses the joint to $\prod_i p(x_i)$ — only $n$ parameters, but far too strong for real data (independent pixels generate noise, not images).

## Why it matters

Conditional independence is **the** structural assumption that tames the [[curse-of-dimensionality]]. Applied to the [[chain-rule-of-probability]], it lets conditionals drop most of their conditioning set:

- **First-order Markov** ($x_{i+1} \perp x_{<i} \mid x_i$): $p(\mathbf{x}) = p(x_1)\prod_i p(x_{i+1} \mid x_i)$ — $2n-1$ parameters instead of $2^n - 1$. Weather analogy: given today, yesterday tells you nothing about tomorrow.
- **[[bayesian-networks]]**: a DAG encodes exactly which conditional independencies are assumed; missing edges = dropped conditioning.
- **[[naive-bayes]]**: all features conditionally independent given the class label.

## Hard vs soft

Classical PGMs impose *hard* conditional independence via sparse graphs with tabular CPDs. Deep generative models instead use a *soft*, learned form: neural conditionals may attend to **all** preceding variables, but through compact shared weights — the network learns which dependencies matter ([[cs236-lecture-01]], [[autoregressive-models]]).
