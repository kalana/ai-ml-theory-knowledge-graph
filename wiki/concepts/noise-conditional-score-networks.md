---
type: concept
flagged-updated: true
tags: [cs236, diffusion, score-matching, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.2.2-Annealed-Langevin-Dynamics-notes]]", "[[7.2.3-Training-Annealed-Langevin-Dynamics-notes]]"]
---

# Noise-Conditional Score Networks (NCSN) & Annealed Langevin Dynamics

Song & Ermon (2019)'s fix for the three [[naive-langevin-failure-modes|failure modes of naive Langevin sampling]] — the paper where diffusion models are born. A **single** score-conditional network $s_\theta(x,\sigma):\mathbb{R}^d\times\mathbb{R}_+\to\mathbb{R}^d$ is trained via [[denoising-score-matching]] to estimate $\nabla_x\log q_\sigma(x)$ across a whole **schedule** of noise levels $\sigma_1 > \sigma_2 > \cdots > \sigma_L$, rather than at one fixed $\sigma$ (a single level forces an unresolvable trade-off between "score easy to estimate" and "score close to truth").

The one-sentence idea: **noise is scaffolding.** Heavy noise fattens the thin data manifold into a cloud, floods the empty regions with training signal, and lets mode weights leak into the arrows — but destroys detail. So use *many* levels, coarse to fine, like a sculptor switching to progressively finer chisels.

## Training loss

$$\mathcal L(\theta) = \frac1L\sum_{i=1}^L \lambda(\sigma_i)\,J_{\mathrm{DSM}}(\theta;\sigma_i), \qquad \lambda(\sigma)=\sigma^2.$$

The $\lambda=\sigma^2$ weighting rewrites each per-level loss as $\|\sigma\, s_\theta(\tilde x,\sigma) + \epsilon\|^2$ — a numerically-balanced **epsilon-prediction MSE**, identical in form to DDPM's loss. One forward + one backward pass per training point, same cost as ordinary supervised learning.

## Schedule design heuristics (Song & Ermon's "Techniques 1–3")

- **$\sigma_1$ (max):** ≈ the maximum pairwise distance among training points, so the coarsest noisy distribution mixes across the *entire* input space (fixes mode-weight blindness at the top of the schedule).
- **$\sigma_L$ (min):** small enough to be perceptually imperceptible (~0.01 for normalised images) — final samples look clean.
- **Interpolation:** **geometric progression**, $\sigma_i=\sigma_1 r^{-(i-1)}$. A constant ratio $r=\sigma_i/\sigma_{i+1}$ keeps the "shell" of typical $q_{\sigma_i}$ samples overlapping the next shell — required for the annealed sampler's warm-start to work. Linear spacing breaks down at small $\sigma$ (huge relative jumps).

## Annealed Langevin Dynamics (ALD) — sampling

Start $x_0\sim\mathcal N(0,\sigma_1^2 I)$. For each level $i=1,\dots,L$ (largest to smallest), run ~100 [[langevin-dynamics|Langevin]] steps using $s_\theta(x,\sigma_i)$ with step size $\alpha_i \propto (\sigma_i/\sigma_L)^2$, then warm-start the next level from the current state — i.e. sample the blurry distribution first (where the compass is reliable everywhere), and use where you landed as the starting point for the next-sharper one. Total cost: $L\times T$ network evaluations (~1000 for $L=10,T=100$).

## Why it fixes all three failures

Large $\sigma$: full-dimensional smooth $q_\sigma$ (no manifold singularity), training data spread throughout input space (score well-trained everywhere), and disjoint modes smeared into one weight-dependent blob. Each is fixed early in the schedule; by the time $\sigma$ shrinks, the chain is already in the well-trained, correctly-weighted region.

## Legacy

NCSN+ALD was the first score-based model competitive with GANs on real images. Ho et al. (2020) showed **DDPM is the same algorithm** under the epsilon-prediction parameterisation — unifying the two research lines into what's now called "diffusion models." See [[score-based-sde]] for the continuous-time ($L\to\infty$) generalisation.

Related: [[naive-langevin-failure-modes]], [[denoising-score-matching]], [[score-based-models]], [[langevin-dynamics]], [[score-based-sde]].
