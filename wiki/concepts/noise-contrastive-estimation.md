---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, contrastive-learning, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.2-Noise-Contrastive-Estimation-notes]]"]
---

# Noise Contrastive Estimation (NCE)

The second sampling-free way to train an [[energy-based-models|EBM]] (alongside [[score-matching]]), borrowed from GAN-style classification rather than gradient-matching. Recall the Bayes-optimal binary classifier between $p_{\text{data}}$ and a noise distribution $p_n$ is the density ratio $D^\star(x) = p_{\text{data}}(x)/(p_{\text{data}}(x)+p_n(x))$. **NCE constrains a classifier to have exactly this functional form with $p_\theta$ in place of $p_{\text{data}}$**, and trains it with ordinary binary cross-entropy — the only way the constrained classifier can win is for $p_\theta$ to become honest.

Plain idea: *learning to tell data from noise forces you to learn the data itself.* A free-form classifier could win by spotting any superficial tell; by hard-wiring the classifier to be built out of the model density, its classification accuracy can only improve if the density it contains approaches the truth. Turn an impossible estimation problem into an ordinary classification problem.

## The trainable-$Z$ trick

Since $p_\theta(x)=\exp(f_\theta(x))/Z(\theta)$ is intractable, NCE promotes $Z$ to a **free scalar parameter**, learned jointly with $\theta$ via gradient ascent on

$$J_{\mathrm{NCE}}(\theta,Z) = \mathbb{E}_{x\sim p_{\text{data}}}\Big[\log\frac{\exp(f_\theta(x))}{\exp(f_\theta(x)) + Z\,p_n(x)}\Big] + \mathbb{E}_{x\sim p_n}\Big[\log\frac{Z\,p_n(x)}{\exp(f_\theta(x)) + Z\,p_n(x)}\Big].$$

In the population limit, the optimal $Z^\star$ converges to the *true* [[partition-function]] $Z(\theta^\star)$ — not because it was constrained to, but because that's the only way the classifier stays Bayes-optimal (matching $p_{\theta,Z}=p_{\text{data}}$ forces the normalisation). No MCMC, no Hessians.

## Choice of noise distribution

Critical: $p_n$ must be cheap to **sample and evaluate**. Too far from $p_{\text{data}}$ (e.g. uniform noise vs. images) → trivial classification, no learning signal — like practising against a hopeless opponent, you win without getting better. Close to $p_{\text{data}}$ → strong signal. A special case — $p_n(x) = x + \sigma\epsilon$ — makes NCE mathematically equivalent to [[denoising-score-matching]].

## Flow Contrastive Estimation (FCE)

Gao et al. (2020): make $p_n$ itself a learned normalising flow, trained adversarially (minimax) to confuse the NCE discriminator — recovers a GAN-style minimax while keeping the discriminator EBM-constrained. Produces two trained models: an EBM and a flow.

## vs. GANs and CD

| | GAN | NCE | [[contrastive-divergence|CD]] |
|---|---|---|---|
| Discriminator | arbitrary net | constrained to EBM-density ratio | n/a |
| Negative samples | learned generator | fixed/learned noise $p_n$ | model samples via MCMC |
| Optimisation | minimax (unstable) | single maximisation (stable) | gradient ascent + MCMC |
| Sampling at inference | fast (one pass) | slow (needs MCMC/Langevin) | slow (needs MCMC/Langevin) |

Related: [[score-matching]], [[energy-based-models]], [[partition-function]], [[contrastive-divergence]]. NCE is also the historical root of "contrastive learning" (word2vec negative sampling, InfoNCE/CPC, SimCLR).
