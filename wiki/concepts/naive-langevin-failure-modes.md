---
type: concept
flagged-updated: true
tags: [cs236, score-matching, diffusion, sampling]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.2.1-Langevin-Dynamic-Sampling-notes]]"]
---

# Naive Langevin Sampling — Three Failure Modes

Plugging a trained [[score-based-models|score network]] $s_\theta(x)$ into [[langevin-dynamics|Langevin dynamics]] is the obvious sampler for a score-based model, and it fails on every interesting dataset (MNIST, CIFAR-10) for three *principled*, non-tuneable reasons ([[7.2.1-Langevin-Dynamic-Sampling-notes]]).

## 1. The manifold problem

Real data concentrates on a razor-thin sliver of the full input space — almost every possible pixel arrangement is static, and images occupy a low-dimensional manifold inside it (MNIST: ~585 of 784 dims; CIFAR-10: ~2165 of 3072 dims capture 99% of variance via PCA). Off the sliver the density is zero; *on* an infinitely thin sliver the density spikes to infinity (finite probability squeezed into zero volume). So $\nabla_x\log p_{\text{data}}(x)$ is undefined off the manifold and blows up near it — a network trying to fit this target faces ill-conditioned, chaotically non-converging training.

## 2. The low-density-region problem

The [[score-matching]] loss is an expectation *under* $p_{\text{data}}$, so Monte Carlo training only ever "sees" high-density points. Anywhere in the empty void — including exactly where a random Gaussian initialisation $x_0\sim\mathcal N(0,I)$ lands (concentration of measure puts it far from any real image) — the network's output is unconstrained. Like having detailed survey maps of the two towns but none of the desert between them, then being parachuted into the desert: Langevin's first thousand steps are guided by an arbitrary, untrained compass.

## 3. The mode-weight problem

The cleanest failure — an exact computation. For a mixture $p(x) = \pi_1 p_1(x) + \pi_2 p_2(x)$ with disjoint supports, on $p_1$'s support $\log p(x) = \log\pi_1 + \log p_1(x)$, and $\nabla_x\log\pi_1 = 0$ since $\log\pi_1$ is constant in $x$. So the score on each mode is **exactly the local score of that mode, independent of the mixing weights** $\pi_1,\pi_2$ — scaling a mode's weight shifts its log-height by a constant, and constants have zero gradient. Concretely: if 90% of the data is cats and 10% dogs, the arrow-fields around each cluster are *identical* to the 50/50 case, so even a perfectly trained score cannot recover mode proportions via Langevin — mixture weights are structurally invisible to $\nabla_x\log p$.

## The fix

All three point to the same structural cure: **train and sample across a sequence of noise-perturbed distributions**, not just clean data. Large noise smears data off the manifold (fixes 1), spreads training signal throughout input space (fixes 2), and merges disjoint modes into one connected, weight-dependent distribution (fixes 3). This is exactly [[noise-conditional-score-networks|NCSN + annealed Langevin dynamics]].

Related: [[langevin-dynamics]], [[score-based-models]], [[score-matching]], [[noise-conditional-score-networks]].
