---
type: concept
flagged-updated: true
tags: [cs236, evaluation, information-theory, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[8.1.1-Density-Estimation-and-Compression-notes]]"]
---

# Density Estimation & Compression as Model Evaluation

The first of four evaluation goals for generative models (alongside [[sample-quality-metrics|sample quality]], [[representation-evaluation|representations]], and [[prompting|promptability]]): how well does the model estimate the true density? ([[8.1.1-Density-Estimation-and-Compression-notes]]) (This page is about *scoring* a trained model; for the modelling task of fitting a density to data in the first place — histograms, KDE, parametric fits — see [[density-estimation]], and for the underlying notions [[math-probability-distributions|distribution]] and [[math-probability-density|density]].) The honest metric is **held-out average test log-likelihood** $\widehat{\mathrm{LL}} = \frac1m\sum_i\log p_\theta(x_i)$ — in words, "how probable does the model find *fresh, unseen* data, on average?" (Held-out matters: grading on training data rewards memorisation, like testing students on the exact homework they practised.) It's a Monte Carlo estimate of $\mathbb E_{p_{\text{data}}}[\log p_\theta(x)]$ — exactly the quantity MLE maximises, and equivalent to minimising $\mathrm{KL}(p_{\text{data}}\|p_\theta)$, the gap between reality and the model.

## Likelihood *is* compression

Shannon's source-coding result: the ideal code length for a point with model probability $p_\theta(x)$ is $\ell(x) = -\log_2 p_\theta(x)$ — rare points cost more bits, common points cost fewer (the Morse-code principle). So the average code length under the model equals the **negative** log-likelihood:

$$\mathbb E_{p_{\text{data}}}[-\log_2 p_\theta(x)] = \bar\ell.$$

**Maximising likelihood, minimising KL to the data, and minimising average message length are the same act.** Perplexity ($=\exp(\bar\ell)$ in nats) and bits-per-character/bits-per-dim are just this metric in different units — hence why LM papers report perplexity and image density models report bits/dim. Practically, any model with tractable likelihoods (autoregressive, flows) plugs straight into **arithmetic coding** to become a real compressor — no explicit codebook needed.

## Why this matters beyond a leaderboard number

A model trained to compress well has no choice but to discover real structure in the data (redundancy = compression opportunity) — the thesis behind the Hutter Prize's €500k bounty for compressing Wikipedia, and behind treating next-token-prediction scaling laws as forecasts of perplexity.

## Where likelihood breaks down

- **VAEs**: $p_\theta(x)=\int p(z)p_\theta(x\mid z)dz$ is intractable; naive Monte Carlo over the prior has huge variance (most $z$'s reconstruct $x$ badly). Practically scored by the **ELBO** (a lower bound) or, for a tighter estimate, **Annealed Importance Sampling**.
- **GANs**: no tractable density at all — cannot be compared on likelihood/compression by construction.
- **KDE**: $\hat p(x)=\frac1n\sum_i K_\sigma(x-x_i)$ smooths a histogram into a density from samples alone (bandwidth $\sigma$ tuned by cross-validation), but dies in high dimensions ([[curse-of-dimensionality]]) — a conceptual tool, not a production estimator for images.

## The limitation that motivates the next metrics

Likelihood weighs **every bit equally** — a life-or-death bit costs the same as an imperceptible pixel tweak. A model can win on bits-per-dim and still produce ugly samples, or vice versa (Theis, van den Oord & Bethge 2016). This gap is exactly what motivates [[sample-quality-metrics|sample-quality metrics]].

Related: [[sample-quality-metrics]], [[representation-evaluation]], [[prompting]].
