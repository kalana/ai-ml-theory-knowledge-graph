---
type: concept
flagged-updated: true
tags: [cs236, gans, generative-models, evaluation]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[5.1.1-Two-Sample-Tests-via-a-Discriminator-notes]]"]
---

# Two-Sample Tests via a Discriminator

The likelihood-free replacement for evaluating $p_\theta(x)$: measure "how close are my model's samples to the data" using only two bags of samples, never a density ([[5.1.1-Two-Sample-Tests-via-a-Discriminator-notes]]). Directly answers the cliffhanger of [[likelihood-vs-sample-quality]] — if likelihood isn't the right yardstick, compare samples instead.

## Why hand-designed statistics fail

A **two-sample test** decides whether two sample sets came from the same distribution using a test statistic $T(S_1,S_2)$, no densities required. The naive choice — difference of sample means — is foolable: a model can match the mean (even mean+variance) while being garbage in every other respect. In high dimensions there are endless ways two distributions can differ, and any fixed hand-picked checklist misses almost all of them.

## The fix: learn the statistic

Train a binary classifier — the **discriminator** $D_\phi(x)\in[0,1]$ — to label real data as 1, model samples as 0, by maximising

$$V(p_\theta, D_\phi) = \mathbb E_{x\sim p_{\text{data}}}[\log D_\phi(x)] + \mathbb E_{x\sim p_\theta}[\log(1-D_\phi(x))]$$

High $V$ (discriminator separates the bags easily) means the distributions are far apart; low $V$ (discriminator confused, stuck at chance) means they're close — if even a trained expert can't beat coin-flipping at spotting the fakes, the fakes are good. The discriminator automatically hunts for *whatever* feature separates the bags — no hand-picked statistic needed.

**Why this lifts the architecture restriction:** the discriminator only ever models $p(y\mid x)$ for a *binary label* $y$, not the high-dimensional $p(x)$. That needs nothing but a sigmoid output — no autoregressive ordering, no invertibility, no tractable ELBO. The model being tested (the generator) can therefore be *any* differentiable sampler.

## The optimal discriminator

Fixing the model and maximising $V$ pointwise over $d=D_\phi(x)$ at each $x$ gives, via $\partial_d[a\log d + b\log(1-d)]=0$:

$$D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_\theta(x)}$$

— plainly, "of all the things that look like $x$, what fraction are real?"; Bayes' rule for $P(\text{real}\mid x)$ under a uniform real/fake prior. When the model has matched the data exactly, $D^*(x)=\tfrac12$ everywhere: maximal, unbeatable confusion. $D^*$ is never computed directly (it needs the true densities) — it's the analytic ideal the trained classifier approximates, and the substitution target that reveals which divergence a GAN is secretly minimising (see [[generative-adversarial-networks]]).

## Where this leads

Training the model to *further* confuse this discriminator — minimising the very $V$ the discriminator maximises — is the GAN minimax game. The same "replace an intractable distance with a learned classifier's score" trick reappears in noise-contrastive estimation, energy-based model training, and [[f-divergences|f-GANs]] (a general $f$-divergence lower-bounded via a discriminator).

Related: [[generative-adversarial-networks]], [[likelihood-vs-sample-quality]], [[f-divergences]].
