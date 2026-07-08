---
type: concept
flagged-updated: true
tags: [cs236, generative-models, evaluation, foundations]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[4.1.5-Recap-of-Generative-Models-notes]]"]
---

# Likelihood vs. Sample Quality

All of [[autoregressive-models]], [[variational-autoencoders]], and [[normalizing-flows]] share one training principle — maximise $p_\theta(x)$, equivalently minimise $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ ([[kl-divergence-and-mle]]) — engineered at real cost (chain rule, ELBO, invertible Jacobians) purely to make that likelihood computable. This page names the uncomfortable question that motivates GANs: **is likelihood actually what we want?** ([[4.1.5-Recap-of-Generative-Models-notes]])

## Two failure modes, two "report card" grades

Think of a model's quality as two separate grades: **Compression** (held-out likelihood — how well it predicts data) and **Looks-Real** (do samples pass for genuine data). The two only have to agree for a *perfect* model ($p_\theta=p_{\text{data}}$); for any real, imperfect model they can decouple completely.

**Great likelihood, terrible samples — the "lottery machine."** $p_\theta = 0.01\,p_{\text{data}} + 0.99\,p_{\text{noise}}$: 99% of samples are garbage, but for any real $x$, $\log p_\theta(x) \ge \log p_{\text{data}}(x) - \log 100$ (drop the non-negative noise term, split the log). The penalty is a **fixed constant**, while the achievable log-likelihood scales *linearly* with data dimension $n$ (chain-rule sum of $n$ per-dimension entropy terms). So in high dimensions (images, audio) the fixed penalty becomes a vanishing fraction of the total — the 99%-noise model is essentially tied with the best possible model on a likelihood leaderboard.

**Great samples, terrible likelihood — memorisation.** $p_\theta$ places all mass uniformly on the training set. Samples are literally real training images — perfect Looks-Real. But held-out likelihood is catastrophic: any new point gets probability $\approx 0$. Exact mirror image of the lottery machine.

## The conclusion

Likelihood and sample quality are not the same axis. Maximum likelihood retains real virtues — asymptotic statistical efficiency, and a compression interpretation (good compression requires genuinely modelling the data's structure) — but for an imperfect model it is not a guarantee of good samples, nor does poor likelihood imply poor samples.

## Where this leads

If likelihood isn't the right yardstick for sample quality, train against a **likelihood-free** similarity measure instead — one that compares model and data purely through samples, not densities. That is the GAN idea: a [[two-sample-tests|two-sample test]] implemented via a discriminator classifier, which under ideal conditions minimises the Jensen–Shannon divergence rather than KL — see [[generative-adversarial-networks]] for the full minimax game and [[f-divergences]] for the general family of divergences a discriminator can be trained against. Dropping the likelihood requirement also frees the generator architecture entirely (no invertibility, no tractable density needed) — the price [[normalizing-flows|flows]] pay for exact likelihoods disappears. A practical bonus: sample-based objectives can ingest explicit **negative data** (e.g. jigsaw-scrambled images) in a way likelihood-based training has no natural slot for.

Related: [[kl-divergence-and-mle]], [[autoregressive-models]], [[variational-autoencoders]], [[normalizing-flows]], [[generative-adversarial-networks]].
