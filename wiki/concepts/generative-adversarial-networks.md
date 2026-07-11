---
type: concept
flagged-updated: true
tags: [cs236, gans, generative-models]
created: 2026-07-05
updated: 2026-07-11
sources: ["[[5.1.2-Generative-Adversarial-Networks-notes]]", "[[conditional-generation-chat-2026-07-11]]", "[[xcs236-ta-notes-flows-gans-2026-07-11]]"]
---

# Generative Adversarial Networks (GANs)

Closes the loop on [[two-sample-tests]]: instead of leaving the generator frozen while training the discriminator, also adjust the generator to **confuse** the trained discriminator ([[5.1.2-Generative-Adversarial-Networks-notes]]). The first model in the course trained with no likelihood anywhere.

## The generator — an implicit sampler

$$z\sim p(z), \qquad x = G_\theta(z)$$

Same sample-then-transform pattern as a [[normalizing-flows|flow]], but $G_\theta$ need not be invertible and $p_\theta(x)$ is never written down — it exists only *implicitly*, defined by the sampling process. This is why $G_\theta$ can be any differentiable network: no architectural restriction beyond being able to backprop through it.

## The minimax game

$$\min_\theta \max_\phi V(G_\theta, D_\phi) = \mathbb E_{x\sim p_{\text{data}}}[\log D_\phi(x)] + \mathbb E_{z\sim p(z)}[\log(1-D_\phi(G_\theta(z)))]$$

Discriminator climbs $V$ (sharpen the detective); generator descends the *same* $V$ (fool it) — only the second term depends on $\theta$. No separate generator loss is invented; one shared scoreboard, opposite directions — counterfeiter and detective locked in an arms race, each forced to improve because the other does.

## What the generator is really minimising: JSD

Substituting the optimal discriminator $D^*(x)=\frac{p_{\text{data}}}{p_{\text{data}}+p_\theta}$ back into $V$ and rewriting the un-normalised denominator $p_{\text{data}}+p_\theta$ as $2\cdot$ the mixture $M=\frac{p_{\text{data}}+p_\theta}{2}$ collapses the objective into two KL terms against $M$:

$$V(G_\theta, D^*) = 2\,\mathrm{JSD}(p_{\text{data}}, p_\theta) - \log 4$$

The **Jensen–Shannon divergence** is non-negative, zero iff $p_\theta=p_{\text{data}}$ (same global optimum as maximum likelihood), and — unlike KL — symmetric. This result holds only when the discriminator is *exactly* optimal; in practice $D_\phi$ is a finite network, so real training only approximates JSD minimisation.

## Why it's hard to train

**No stopping criterion:** two players moving a shared objective in opposite directions typically oscillate rather than converge; you eyeball samples rather than watch a loss curve. **Mode collapse:** JSD is mode-*seeking* — the generator can score well by nailing one mode convincingly and ignoring the rest, unlike KL/MLE's mode-*covering* behaviour (infinite penalty for assigning zero probability to any real data point). **Vanishing gradients early in training:** $D_\phi(G_\theta(z))\approx 0$ gives $\log(1-D_\phi)$ a nearly flat gradient; the standard fix is the **non-saturating loss** — have the generator maximise $\log D_\phi(G_\theta(z))$ instead of minimising $\log(1-D_\phi(G_\theta(z)))$, same fixed point, healthier gradients.

There are actually **two distinct** vanishing-gradient failures here, and the non-saturating loss fixes only the first. (1) *Loss saturation* — the flat gradient of $\log(1-D_\phi)$ when $D_\phi(G_\theta(z))\approx0$; caused by the *form* of the loss, and cured by switching to $\log D_\phi$. (2) *The JSD-constant problem* — when $p_{\text{data}}$ and $p_\theta$ have **disjoint support** (the norm early in high-dimensional training), JSD is pinned at $\log 2$ regardless of how far apart they are, so its gradient is zero everywhere. This is a property of the *divergence*, not the loss form, and the non-saturating loss does nothing for it — fixing it needs a different geometry entirely (see [[wasserstein-gan]]).

## Payoffs

Architectural freedom (no invertibility, no autoregressive ordering, no tractable ELBO) and single-forward-pass sampling (no autoregressive crawl). The trade-off against likelihood-based models is exactly [[likelihood-vs-sample-quality]]'s theme, now made concrete with a real training algorithm.

## Where this leads

JSD was just *one* choice of divergence — see [[f-divergences]] for the general family and the f-GAN that trains against any of them, and [[wasserstein-gan]] for stepping outside the f-divergence family entirely to fix the vanishing-gradient problem on disjoint supports. [[bigan]] adds the missing $x\to z$ inference direction that GANs lack by construction.

A **conditional GAN** concatenates a condition $y$ into the generator (and discriminator) input, letting one adversarial model cover many categories — the GAN instance of the general [[conditional-generation]] paradigm. The discriminator can use $y$ more principledly than plain concatenation via a [[projection-discriminator]].

Related: [[two-sample-tests]], [[likelihood-vs-sample-quality]], [[f-divergences]], [[wasserstein-gan]], [[bigan]], [[conditional-generation]], [[projection-discriminator]].
