---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, score-matching, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.1-Score-Matching-notes]]"]
---

# Score Matching

A sampling-free way to train an [[energy-based-models|EBM]] by Hyvärinen (2005): instead of matching $p_\theta$ to $p_{\text{data}}$ via KL (which needs $\log Z(\theta)$), match their **scores** via the [[fisher-divergence]]. First-principles idea: a distribution is a terrain, its score is the field of uphill arrows drawn on it, and *identical arrow-fields mean identical terrains* (up to the height offset normalisation fixes) — so matching arrows is as good as matching probabilities, and arrows are $Z$-free. One snag: the *data's* arrows are unknown (data is a bag of samples, not a formula) — except that the Fisher divergence needs exactly them.

## Hyvärinen's identity — the escape hatch

An **integration-by-parts trick** (1D: the standard IBP rule; multivariate: the divergence theorem) rewrites the Fisher divergence, expanding it into blue/green/red terms and eliminating the red (data-score) term entirely, assuming densities vanish at infinity. The result:

$$J(\theta) = \mathrm{const} + \mathbb{E}_{x\sim p_{\text{data}}}\!\left[\tfrac12\|\nabla_x\log p_\theta(x)\|^2 + \mathrm{tr}\big(\nabla_x^2\log p_\theta(x)\big)\right].$$

For an EBM, $\nabla_x\log p_\theta = \nabla_x f_\theta$ and $\nabla_x^2\log p_\theta = \nabla_x^2 f_\theta$ — **no $Z(\theta)$, no MCMC, no model samples**, just first/second derivatives of $f_\theta$ at data points.

## Geometric meaning

The two terms say: (1) squared-norm term → data points should be **stationary points** of $\log p_\theta$ (score ≈ 0 — flat ground, like a hilltop); (2) Hessian-trace term → those flat spots should be **maxima**, not minima/saddles (negative trace = curving downward on all sides, i.e. a summit rather than a mountain pass). Together: **shape $p_\theta$ so training data sits exactly on its hills.**

## Worked example

For a 1D Gaussian EBM $f_\theta(x) = -\tfrac12(x-\mu)^2$, score matching's estimate of $\mu$ is provably the sample mean — identical to MLE, with the Hessian-trace term contributing only a $\theta$-independent constant.

## The bottleneck

The Hessian trace asks how the log-density curves along *each* input axis separately — one backward pass per axis, so $O(n)$ passes ($n$ = input dimension) — prohibitive for images ($n\sim10^4$–$10^6$). This motivates two scalable fixes: [[sliced-score-matching]] (Hutchinson trace estimator) and [[denoising-score-matching]] (Hessian disappears entirely).

## Where this leads

Score matching is the conceptual root of the whole score-based/diffusion lineage: this note → [[score-based-models]] (model the score directly, drop the energy) → [[denoising-score-matching]] / [[sliced-score-matching]] (scale it) → noise-conditional score networks → DDPMs. It completes the EBM training story alongside [[contrastive-divergence]] and [[noise-contrastive-estimation]].

Related: [[fisher-divergence]], [[score-function]], [[energy-based-models]], [[partition-function]], [[contrastive-divergence]]. The same $Z$-cancelling ratio trick generalises to discrete lattices as the [[concrete-score]] (CS236 Module 10).
