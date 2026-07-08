---
type: concept
flagged-updated: true
tags: [cs236, score-matching, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.4-Denoising-and-Slicing-Score-Matching-notes]]"]
---

# Sliced Score Matching (SSM)

Song, Garg, Shi & Ermon (2019)'s fix for the $O(d)$ Jacobian-trace bottleneck in [[score-based-models|score-based model]] training — an alternative to [[denoising-score-matching]] that keeps the goal of estimating the **clean**-data score. Instead of comparing full $d$-dimensional vector fields, project both the model score and the data score onto a **random direction** $v$ and compare the resulting scalars:

$$J_{\mathrm{slice}}(\theta) = \tfrac12\,\mathbb{E}_{v\sim p_v}\,\mathbb{E}_{x\sim p_{\text{data}}}\!\left[\big(v^\top s_\theta(x) - v^\top\nabla_x\log p_{\text{data}}(x)\big)^2\right].$$

Intuition: comparing two high-dimensional arrow-fields in full is expensive, but like comparing two 3D wind patterns by repeatedly probing random 1D slices, if the fields match along *every* direction they match outright — so checking one random direction per step is an honest (unbiased) spot-check that averages out to the full comparison. Applying the same integration-by-parts trick from [[score-matching]] gives

$$J_{\mathrm{SSM}}(\theta) = \mathbb{E}_{v,x}\!\left[\tfrac12(v^\top s_\theta(x))^2 + v^\top(\nabla_x s_\theta(x))\,v\right] + \mathrm{const}.$$

## The $O(1)$ payoff

$v^\top(\nabla_x s_\theta)v$ is a **Hessian/Jacobian-vector product**, computable in **one backward pass**: forward pass for $s_\theta(x)$, form scalar $g=v^\top s_\theta(x)$, backward pass for $\nabla_x g$, dot with $v$ again. No $d\times d$ matrix ever materialises.

## Connection to the Hutchinson trace estimator

For random $v$ with $\mathbb{E}[vv^\top]=I$ (Gaussian or Rademacher), $\mathbb{E}_v[v^\top A v] = \mathrm{tr}(A)$. Averaging the SSM loss over $v$ recovers exactly Hyvärinen's identity — **SSM is an unbiased Monte Carlo estimator of vanilla score matching**, with variance traded for the $O(d)\to O(1)$ speedup. Using $K$ random projections trades $K$ extra backward passes for lower variance ($K=d$ with Rademacher vectors recovers the exact trace).

## vs. Denoising Score Matching

SSM is unbiased (estimates the true clean-data score) but has higher variance from the random projection, especially in high dimensions where one direction captures little of a $d\sim10^6$-dimensional vector field. [[denoising-score-matching|DSM]] is biased (smoothed target) but variance-free and dominates modern practice; SSM remains the tool of choice when an unbiased clean-data score estimate is specifically needed (e.g. likelihood-adjacent applications, Stein-method-style work).

Related: [[score-based-models]], [[score-matching]], [[denoising-score-matching]].
