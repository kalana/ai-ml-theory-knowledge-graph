---
type: concept
flagged-updated: true
tags: [classification, neural-networks, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Logistic Regression

The canonical discriminative classifier: model $p(Y \mid \mathbf{X})$ directly, ignoring $p(\mathbf{X})$ ([[cs236-lecture-01]], [[generative-vs-discriminative]]). For binary $Y$:

$$p(Y = 1 \mid \mathbf{x}) = \sigma\Big(\alpha_0 + \sum_{i=1}^n \alpha_i x_i\Big), \qquad \sigma(z) = \frac{1}{1 + e^{-z}}$$

The **sigmoid** maps any real number to $(0,1)$, so outputs are interpretable as probabilities. Only $n+1$ parameters; decision boundary is the hyperplane $\alpha_0 + \sum_i \alpha_i x_i = 0$ — linear, with smooth probability transition around it.

**Relation to [[naive-bayes]]:** every NB model (binary features) reduces to this form with specific weights; LR leaves weights free, so it's strictly more expressive as a classifier and correctly handles correlated features (weights learned jointly). Trade-off: no generative story — can't generate data, handle missing features, or detect anomalies.

## Role in CS236

Logistic regression is the atomic building block of deep [[autoregressive-models]]: apply it to each conditional $p(x_i = 1 \mid \mathbf{x}_{<i})$ in the [[chain-rule-of-probability]] and you get the **FVSBN** — a *generative* use of a discriminative primitive (each variable acts as the "label" of its predecessors). Replacing the linear function with a hidden layer gives NADE; deeper architectures (RNNs, Transformers) continue the progression. Non-linear boundaries require exactly this move from linear-in-features to neural parameterisations ([[cs236-lecture-01]]).

**The linear limitation, sharply:** the sigmoid of a linear function is monotone in each input — it can ramp up or down but never up-then-down (the *coffee hill*: enjoyment peaks at warm, falls at cold and scalding). One hidden layer with a non-linearity fixes this — see [[neural-networks]] ([[cs236-lecture-01]] §1.1.4).
