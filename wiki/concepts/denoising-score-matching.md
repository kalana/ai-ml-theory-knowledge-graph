---
type: concept
flagged-updated: true
tags: [cs236, score-matching, diffusion, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.4-Denoising-and-Slicing-Score-Matching-notes]]"]
---

# Denoising Score Matching (DSM)

Vincent (2011)'s fix for the $O(d)$ Jacobian-trace bottleneck in [[score-based-models|score-based model]] training. Instead of estimating the score of the clean data $p_{\text{data}}$, estimate the score of a **Gaussian-blurred** version $q_\sigma(\tilde x) = \int \mathcal N(\tilde x; x,\sigma^2 I)\,p_{\text{data}}(x)\,dx$. **Vincent's identity** shows the Fisher divergence against $q_\sigma$ equals, exactly (no approximation),

$$J_{\mathrm{DSM}}(\theta) = \tfrac12\,\mathbb{E}_{x\sim p_{\text{data}},\,\tilde x\sim\mathcal N(x,\sigma^2 I)}\!\left[\big\|s_\theta(\tilde x) - \nabla_{\tilde x}\log q_\sigma(\tilde x\mid x)\big\|^2\right],$$

where the target $\nabla_{\tilde x}\log q_\sigma(\tilde x\mid x) = (x-\tilde x)/\sigma^2 = -\epsilon/\sigma$ is a **closed-form Gaussian score** — no Hessian, no Jacobian trace anywhere.

Plain-language version of the whole trick: *take a clean image, add noise you generated yourself, and train the network to guess exactly which noise you added.* Because you made the corruption, you know the answer — the unknown data score is replaced by a known Gaussian target. This humble denoising exercise turns out to be score estimation in disguise (see Tweedie below).

## Noise-prediction objective

Reparameterising $s_\theta(\tilde x) = -\hat\epsilon_\theta(\tilde x)/\sigma$ turns the loss into

$$J_{\mathrm{DSM}}(\theta) = \tfrac{1}{2\sigma^2}\,\mathbb{E}_{x,\epsilon}\big[\|\hat\epsilon_\theta(x+\sigma\epsilon) - \epsilon\|^2\big]$$

— **plain noise-prediction MSE**. This is exactly the training loss inside every modern diffusion model (DDPM, EDM, Stable Diffusion).

## Bias–variance trade-off

DSM estimates the score of the *smoothed* $q_\sigma$, not $p_{\text{data}}$ — biased, with bias $\to0$ as $\sigma\to0$. But as $\sigma\to0$ the noise-prediction target shrinks and gradient variance blows up. Modern diffusion models resolve this by training a **noise-conditional** $s_\theta(\tilde x,\sigma)$ across a *schedule* of noise levels, then sampling via annealed Langevin dynamics from large to small $\sigma$ — this is the Noise-Conditional Score Network (NCSN, Song & Ermon 2019), later shown equivalent to DDPM (Ho et al. 2020).

## Tweedie's formula — why it works

$$\mathbb{E}[x\mid\tilde x] = \tilde x + \sigma^2\nabla_{\tilde x}\log q_\sigma(\tilde x).$$

In words: the best possible guess at the clean image equals the noisy image *plus a small step along the score* — where would a noisy point most plausibly have come from? Uphill, toward higher data density. So the MSE-optimal denoiser is determined entirely by the score of the noisy distribution — **denoising and score estimation are the same problem**. Any network trained with plain denoising MSE is implicitly a score estimator via $s_\theta(\tilde x) = (\hat x_\theta(\tilde x)-\tilde x)/\sigma^2$. This is the deep reason "generative modelling reduces to denoising."

## vs. Sliced Score Matching

DSM is biased but variance-free and $O(1)$ per step; [[sliced-score-matching|SSM]] is unbiased but noisier from random projections. DSM dominates practice (every 2026-era diffusion model) because the noise-prediction objective composes with multi-scale schedules.

Related: [[score-based-models]], [[score-matching]], [[langevin-dynamics]], [[sliced-score-matching]]. The denoising trick — blur with a known kernel so only known-kernel ratios survive — has a direct discrete analogue in [[concrete-score|denoising score entropy]].
