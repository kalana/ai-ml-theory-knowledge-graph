---
type: concept
flagged-updated: true
tags: [foundations, probability, generative-models, cs236]
created: 2026-07-13
updated: 2026-07-13
sources: []
---

# Density Estimation

**Density estimation** is the task of *recovering an unknown probability distribution from a finite set of examples*. You are handed samples — a pile of measured heights, a folder of photos — drawn from some true density $p_{\text{data}}(x)$ you can't see, and you must reconstruct a function $\hat p(x)$ that approximates it. This is the core problem statement of generative modelling: **a generative model is a density estimator** (explicitly or implicitly). It builds directly on [[math-probability-distributions|distributions]] and [[math-probability-density|density]]; the separate question of *scoring* an estimate once you have one is [[density-estimation-evaluation]].

> **Naming note.** "Density estimation" here is the *modelling task* (fit $\hat p$ to data). Don't confuse it with the vault's [[density-estimation-evaluation]] page, which is about *evaluating* an already-trained model via log-likelihood/compression. Estimate first, evaluate second.

## The picture: from samples to a smooth curve

Recall from [[math-probability-density]] that a density is the smooth limit of a normalised histogram. Density estimation walks that idea backwards — start from the dots, end at the curve:

![[density-estimation-hist-kde.svg]]

1. **Samples** — all you actually observe: a scatter of points along the axis (here they clump into two groups).
2. **Histogram** — the crudest estimate: chop the axis into bins, count how many samples land in each, scale so the total area is 1. Simple, but blocky, and its look depends heavily on where you put the bin edges.
3. **Kernel density estimate (KDE)** — replace each hard bin with a smooth bump centred on every sample and add them up. The result is a smooth curve that here recovers the true two-hump (bimodal) density (dashed) it was drawn from.

## Two families of estimator

**Non-parametric** — let the data speak, assume no fixed formula:

- **Histogram**: bin-and-count. One knob, the bin width.
- **Kernel density estimation (KDE)**: place a little kernel $K$ (usually a Gaussian) of width $\sigma$ on each of the $n$ data points and average:

$$\hat p(x)=\frac{1}{n}\sum_{i=1}^{n} K_\sigma(x-x_i).$$

Plain reading: every observed point votes for "density should be high near me," each vote a smooth bump; stack the bumps and you get the estimate. The **bandwidth** $\sigma$ is the crucial dial — too small and the curve is spiky and overfit (a bump per point), too large and it is an oversmoothed blob that washes out real structure. It is tuned by cross-validation. (This bias–variance trade-off in $\sigma$ is the same tension a noise schedule manages in the vault's diffusion pages.)

**Parametric** — assume the density has a known shape with a few tunable numbers:

- Fit a single **Gaussian** by estimating its mean and variance from the data — cheap, but wrong if the data is bimodal (as above, a single bell can't have two humps).
- A **[[gaussian-mixture-models|Gaussian mixture]]** sums several Gaussians and *can* capture multiple humps — the bridge from rigid parametric fits to flexible ones.
- **Deep generative models** are the ultra-flexible extreme: an [[autoregressive-models|autoregressive model]] or [[normalizing-flows|normalizing flow]] is a parametric density $p_\theta(x)$ with millions of parameters, fit by maximum likelihood ([[kl-divergence-and-mle]]).

## Why it gets hard: the curse of dimensionality

KDE and histograms work beautifully on the 1-D toy above and are fine in a handful of dimensions. They **collapse** in high dimensions — for an image with thousands of pixels, the space is so vast that any finite sample is hopelessly sparse, and "put a bump on each point" leaves almost all of space empty (see [[curse-of-dimensionality]]). This is *why* naïve density estimators are only a conceptual tool for images, and why the field turned to structured deep models.

## How generative models solve density estimation

Deep generative models are density estimators that scale, each making a different trade to stay tractable in high dimensions:

- **[[autoregressive-models|Autoregressive]]** — factor the joint into a product of conditionals via the [[chain-rule-of-probability|chain rule]] and estimate each with a network. Exact density, slow sampling.
- **[[normalizing-flows|Flows]]** — estimate an invertible map to a simple base density; exact likelihood via [[change-of-variables|change of variables]] and the [[math-jacobian|Jacobian determinant]].
- **[[latent-variable-models|Latent-variable models]] / [[variational-autoencoders|VAEs]]** — estimate the density as a marginal over a latent, optimised through the [[elbo|ELBO]] because the exact integral is intractable.
- **[[energy-based-models|Energy-based]]** — estimate an unnormalised density, dodging the [[partition-function|partition function]].
- **[[score-based-models|Score-based]] / diffusion** — sidestep estimating $p$ directly and instead estimate its *gradient*, the [[score-function|score]] $\nabla_x\log p$.
- **[[generative-adversarial-networks|GANs]]** — *implicit* density estimation: learn to sample convincingly without ever writing down $\hat p$.

The recurring theme: exact non-parametric density estimation is impossible at scale, so every model chooses a different structural shortcut, and its choice determines whether you can evaluate its density, how you sample from it, and what it is good for.

Related: [[math-probability-density]], [[math-probability-distributions]], [[density-estimation-evaluation]], [[gaussian-mixture-models]], [[curse-of-dimensionality]], [[generative-models]], [[normalizing-flows]], [[kl-divergence-and-mle]].
