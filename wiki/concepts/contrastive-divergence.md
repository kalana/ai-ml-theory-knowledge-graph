---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, training, mcmc]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]"]
---

# Contrastive Divergence (CD)

The algorithm that trains [[energy-based-models|EBMs]] by maximum likelihood *without ever computing the [[partition-function]]* ([[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]). It trained RBMs and Deep Boltzmann Machines and is the conceptual ancestor of modern "contrastive" learning (and the discriminator-in-disguise under GANs).

## The gradient identity

The log-likelihood is $\log p_\theta(x) = f_\theta(x) - \log Z(\theta)$. The key trick: the awkward second term's gradient is an expectation under the model itself,

$$\nabla_\theta \log Z(\theta) = \mathbb{E}_{x\sim p_\theta}\!\big[\nabla_\theta f_\theta(x)\big],$$

In words: the gradient of the impossible sum over *all* inputs equals a plain **average over the model's own samples** — and averages can be approximated by drawing a handful of samples, no exhaustive sum needed. That single identity converts "intractable" into "Monte-Carlo-able".

derived by $\tfrac{d}{d\theta}\log Z = \tfrac1Z\nabla_\theta Z$, swapping gradient and integral, chain rule on $\exp$, then recognising $\exp(f_\theta)/Z = p_\theta$. Hence

$$\nabla_\theta \log p_\theta(x_{\text{data}}) = \underbrace{\nabla_\theta f_\theta(x_{\text{data}})}_{\text{positive phase}} - \underbrace{\mathbb{E}_{x\sim p_\theta}[\nabla_\theta f_\theta(x)]}_{\text{negative phase}}. \quad(\text{ML-Grad})$$

**Intuition:** the landscape is a rubber sheet — lift it where data sits (positive phase), press it down where the model *thinks* data sits (negative phase) ([[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]). If the model is already right, the two tugs land in the same places and cancel — training stops at equilibrium: the model's typical samples match the data (moment matching, cf. [[exponential-family]]).

## The CD estimator

Replace the intractable expectation with a *single* model sample (Monte Carlo at $K=1$):

$$\widehat{\nabla_\theta \log p_\theta(x_{\text{data}})} = \nabla_\theta f_\theta(x_{\text{data}}) - \nabla_\theta f_\theta(x_{\text{sample}}), \quad x_{\text{sample}}\sim p_\theta. \quad(\text{CD-Grad})$$

Unbiased if $x_{\text{sample}}$ is a true draw from $p_\theta$; noisy. Two forward/backward passes — one on data (push up), one on a model sample (push down): "make this real example more probable, this fake one less." The name: *contrasting* a positive (data) sample against a negative (model) sample.

## Getting the sample

$x_{\text{sample}}\sim p_\theta$ comes from [[markov-chain-monte-carlo|MCMC]] (Metropolis-Hastings, or [[langevin-dynamics]] for continuous $x$), which needs only $Z$-free probability ratios. The self-bootstrapping loop — better model → better samples → sharper contrast — works even with bad early samples.

## Caveats

Finite-length chains give the biased "CD-$k$"; Persistent CD (Tieleman 2008) keeps chains warm across steps. It is a **self-training** loop with no separate discriminator (unlike GANs). Training never needs $Z$, but post-hoc likelihood evaluation still does.

## Where it leads

CD's bottleneck is $K$ MCMC steps per batch. [[score-function|Score matching]] removes MCMC entirely by training on $\nabla_x\log p_\theta$; the lineage CD → score matching → NCSN → DDPM is one continuous thread to diffusion models.

Related: [[energy-based-models]], [[markov-chain-monte-carlo]], [[langevin-dynamics]], [[score-function]], [[restricted-boltzmann-machines]].
