---
type: concept
flagged-updated: true
tags: [cs236, score-matching, probability, divergence]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.1-Score-Matching-notes]]"]
---

# Fisher Divergence

$$D_F(p \| q) = \frac{1}{2}\,\mathbb{E}_{x\sim p}\!\left[\big\|\nabla_x\log p(x) - \nabla_x\log q(x)\big\|^2\right].$$

In words: instead of asking "do the two distributions assign the same probabilities?" (which needs the intractable normaliser), ask "do their uphill arrows point the same way everywhere data lives?" It's the average squared distance between the two distributions' **scores** ([[score-function]]) rather than their densities — compare the terrains by their slopes, not their heights. Zero iff $p=q$ (scores determine a density up to a constant — see Q3 in [[7.1.1-Score-Matching-notes]]), so it's a valid divergence like KL, but built from $\nabla_x\log p$ instead of $\log p$ itself ([[7.1.1-Score-Matching-notes]]).

## Why it matters for EBMs

Setting $p = p_{\text{data}}$, $q = p_\theta$: the model score $\nabla_x\log p_\theta(x) = \nabla_x f_\theta(x)$ is completely $Z$-free (see [[partition-function]]). If Fisher divergence could be evaluated directly, EBM training would sidestep the [[contrastive-divergence|MLE/$Z$ problem]] entirely. The obstacle: the *data* score $\nabla_x \log p_{\text{data}}(x)$ is unknown — that's exactly what [[score-matching]] solves via integration by parts.

## Relation to KL divergence

Related but distinct. Stein's identity connects them: convolve both $p$ and $q$ with Gaussian noise of variance $\sigma^2$ and differentiate the KL of the convolved distributions with respect to $\sigma^2$ — the result at $\sigma=0$ is the Fisher divergence. Loosely: Fisher divergence is "the derivative of KL with respect to noise scale."

Related: [[score-function]], [[score-matching]], [[energy-based-models]].
