---
type: concept
flagged-updated: true
tags: [cs236, foundations, optimization, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[2.2.2-Monte-Carlo-Estimation-and-Training-notes]]"]
---

# Monte Carlo Estimation, SGD, and the Bias-Variance Trade-off

How [[kl-divergence-and-mle|maximum likelihood]] actually gets computed and optimised in practice — two nested applications of the same trick ([[2.2.2-Monte-Carlo-Estimation-and-Training-notes]]).

## The Monte Carlo estimator

Polling logic: to know a population's average, you don't survey everyone — a random sample's average is a good stand-in, and more samples make it better. To estimate $\mu=\mathbb E_{x\sim p}[g(x)]$ from $T$ i.i.d. samples: $\hat g_T = \frac1T\sum_t g(x^{(t)})$. Three properties, all provable from first principles: **unbiased** ($\mathbb E[\hat g_T]=\mu$, by linearity of expectation), **variance $\propto 1/T$** ($\mathrm{Var}(\hat g_T)=\sigma_g^2/T$ for independent samples — doubling samples halves variance), **consistent** (converges to $\mu$ as $T\to\infty$, the law of large numbers).

## Layer 1: estimating the expected log-likelihood

$\mathbb E_{p_{\text{data}}}[\log p_\theta(x)]$ can't be computed exactly (unknown $p_{\text{data}}$), so approximate it by the sample mean over the training set $\mathcal D$ — unbiased and consistent by the properties above. This *is* the empirical MLE objective from [[kl-divergence-and-mle]].

## Layer 2: estimating the gradient — SGD

Even the sample-mean loss requires touching all $N$ points before one parameter update — too slow at scale. Rewrite the sum as an expectation over a uniform distribution on the dataset, then Monte Carlo *that*: draw a random mini-batch of size $B\ll N$ and average gradients over just those points. The result is an **unbiased**, noisy estimate of the true gradient with variance $\propto 1/B$ — **stochastic gradient descent**. Full-batch gradients are more precise per step but cost $N/B$ times more; empirically many noisy SGD steps beat few precise full-batch steps, especially early in training, and the noise can even help escape shallow local minima. (SGD is the calculus idea that a derivative is a local linear approximation, turned into an update rule — see [[math-notation-and-foundations]] for that derivation and the calculus↔gradient-descent dictionary.)

## Overfitting and the bias-variance trade-off

MLE maximises *training* log-likelihood, but what matters is *expected* log-likelihood on unseen data — these diverge when a flexible model memorises training idiosyncrasies rather than genuine structure. **Bias** = error from a model family too simple to represent $p_{\text{data}}$ (e.g. [[fvsbn]]'s linear conditionals) — no amount of data fixes it, the model underfits. **Variance** = error from a model too sensitive to which particular training set it saw — small data changes cause large parameter changes, the model overfits. Controls: reduce model complexity (parameter sharing, as in [[nade]]/[[made]]), L2 regularisation, held-out validation sets with early stopping, or (rarely tractable for deep nets) full Bayesian model averaging.

## Where Monte Carlo recurs

Every "take a sample average" step in the course is this same idea: VAE ELBO gradients (sampling the approximate posterior), GAN discriminator losses (mini-batches of real/fake), [[denoising-score-matching|denoising score matching]] (sampling noise to estimate the score).

Related: [[kl-divergence-and-mle]], [[autoregressive-models]], [[nade]], [[made]].
