---
type: concept
flagged-updated: true
tags: [probability, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Continuous Random Variables

For real-valued data (pixel intensities, heights, audio), probability tables are not just impractical but *impossible* — uncountably many outcomes. Instead: a **probability density function (PDF)** $p_X: \mathbb{R} \to [0,\infty)$ with $\int p_X(x)\,dx = 1$ ([[cs236-lecture-01]], §1.1.4). This is the continuous half of the general notion of a [[math-probability-distributions|probability distribution]].

**Density ≠ probability.** $p_X(x)$ can exceed 1 (a narrow tall Gaussian); only *area* is probability: $P(a \le X \le b) = \int_a^b p_X(x)\,dx$. See [[math-probability-density]] for the full first-principles treatment of this subtlety (with visualisations).

## Named distributions

**Gaussian** $X \sim \mathcal{N}(\mu, \sigma^2)$:

$$p_X(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\Big({-\frac{(x-\mu)^2}{2\sigma^2}}\Big)$$

Ubiquitous for two reasons: closed forms for many operations, and the central limit theorem (sums of many small independent effects → bell). Multivariate version: mean vector $\boldsymbol{\mu}$, covariance $\boldsymbol{\Sigma}$.

**Uniform** $X \sim \text{Uniform}(a,b)$: flat density $\frac{1}{b-a}$ on $[a,b]$, zero outside.

## The key fact

Every structural tool from the discrete world — [[chain-rule-of-probability]], Bayes' rule, [[conditional-independence]], [[bayesian-networks]], [[ancestral-sampling]] — carries over **unchanged**: swap sums for integrals, PMFs for PDFs. Discrete and continuous variables mix freely in one model (e.g. discrete latent + continuous observation in a [[gaussian-mixture-models|GMM]]). Only the conditional's parameterisation changes — for neural models, the network outputs a mean and variance instead of a sigmoid probability ([[neural-networks]], [[latent-variable-models]]).

Related: [[math-probability-distributions]], [[math-probability-density]], [[density-estimation]], [[chain-rule-of-probability]], [[gaussian-mixture-models]].
