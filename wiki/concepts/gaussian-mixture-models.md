---
type: concept
flagged-updated: true
tags: [latent-variables, probability, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]", "[[3.1.1-Mixture-of-Models-notes]]"]
---

# Gaussian Mixture Models

The simplest worked instance of a [[latent-variable-models|latent variable model]]: a hidden coin flip picks which Gaussian generates the data point ([[cs236-lecture-01]], §1.1.4).

- $Z \sim \text{Bernoulli}(p)$ (or Categorical for $k$ components)
- $X \mid (Z = i) \sim \mathcal{N}(\mu_i, \sigma_i^2)$

Marginalising the latent gives a **weighted blend of bells**:

$$p(x) = (1-p)\,\mathcal{N}(x; \mu_0, \sigma_0^2) + p\,\mathcal{N}(x; \mu_1, \sigma_1^2)$$

Anchor picture: a room of adult heights shows *two humps* — two subpopulations nobody recorded. Five numbers $\{p, \mu_0, \sigma_0, \mu_1, \sigma_1\}$ capture a shape no single [[continuous-random-variables|Gaussian]] can represent.

Sampling is [[ancestral-sampling]]: flip the coin, then draw from that component's bell.

## Inference: the responsibility

For $K$ components, the posterior over "which cluster generated $x$" — the **responsibility** — follows from Bayes' rule:

$$p(z=k\mid x) = \frac{\pi_k\,\mathcal N(x;\mu_k,\Sigma_k)}{\sum_{j}\pi_j\,\mathcal N(x;\mu_j,\Sigma_j)}$$

This is tractable because the marginal sum has only $K$ terms — a soft assignment of each point to a cluster, and the whole reason GMM is useful for unsupervised learning (hard clustering = $\arg\max_k$ of the responsibility). Fitting is classically done by **Expectation-Maximisation** (alternate: compute responsibilities, then re-fit $\{\pi_k,\mu_k,\Sigma_k\}$ in closed form) or by direct gradient ascent on the log-likelihood.

**Two equivalent readings.** *Latent-variable lens:* a hidden cluster index causes the data. *Mixture-of-simple-models lens:* a convex combination of Gaussian building blocks — the hidden $z$ is just bookkeeping for which component produced a sample. As $K\to\infty$ a GMM can approximate any continuous density arbitrarily well (universal, in the limit), but $K$ must grow rapidly with dimensionality, and every component is an independent, unshared lookup entry — this is exactly the scaling wall that motivates the VAE.

**Route to the VAE:** replace the discrete latent with a continuous Gaussian and let neural networks compute each component's mean/width — the marginal becomes an *infinite* mixture of Gaussians ([[variational-autoencoders]]), trading lookup-table freedom for parameter sharing and a smooth, traversable latent space. Also a standard example that discrete and continuous variables mix freely in one model.
