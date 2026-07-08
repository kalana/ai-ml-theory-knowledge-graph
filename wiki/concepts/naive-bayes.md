---
type: concept
flagged-updated: true
tags: [classification, graphical-models, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Naive Bayes

The simplest generative classifier: model $p(Y)\,p(\mathbf{X} \mid Y)$ under the "naive" assumption that features are **conditionally independent given the class** ([[conditional-independence]], [[cs236-lecture-01]]):

$$p(y, x_1, \ldots, x_n) = p(y) \prod_{i=1}^{n} p(x_i \mid y)$$

As a [[bayesian-networks|Bayesian network]]: $Y$ is the sole parent of every $X_i$, no edges between features. Binary case: $2n + 1$ parameters vs $2^{n+1} - 1$ unrestricted.

**Classification** via Bayes' rule, in log-space for numerical stability:

$$\hat{y} = \arg\max_y \Big[\log p(y) + \sum_i \log p(x_i \mid y)\Big]$$

**Why "naive":** the independence assumption is almost always false — correlated features (e.g. *bank* and *account* in spam) get double-counted, making probabilities overconfident. Rankings often survive, so classification still works surprisingly well.

**Strengths** ([[generative-vs-discriminative]]): parameters estimable by counting (sample-efficient, one pass; beats [[logistic-regression]] on small data per Ng & Jordan 2002); missing features handled by dropping their factors; can generate data via [[ancestral-sampling]].

**Connection:** NB with binary features implies exactly the logistic-regression posterior form — but as a strict subset of it.
