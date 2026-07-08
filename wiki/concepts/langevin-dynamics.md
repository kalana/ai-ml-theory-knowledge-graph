---
type: concept
flagged-updated: true
tags: [cs236, sampling, mcmc, energy-based-models, diffusion]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]"]
---

# Langevin Dynamics

A gradient-guided [[markov-chain-monte-carlo|MCMC]] sampler for continuous $x$: **follow the [[score-function|score]], add Gaussian noise**. Where random-walk Metropolis is blind, Langevin uses the score $\nabla_x\log p_\theta(x) = \nabla_x f_\theta(x)$ as a compass — a single backward pass, and $Z$-free because $\log Z(\theta)$ doesn't depend on $x$ ([[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]).

## The update

$$x_{t+1} = x_t + \frac{\epsilon^2}{2}\,\nabla_x\log p_\theta(x_t) + \epsilon\, z_t, \qquad z_t \sim \mathcal{N}(0, I).$$

In words: from wherever you stand, step a little *uphill toward higher probability* (the drift term — the score is a compass pointing "more probable this way"), then add a small random jitter (the noise term). The jitter is what makes this a *sampler*: pure hill-climbing would park at the nearest peak, while jitter keeps the walker roaming so it visits each region in proportion to its probability. The **asymmetric scaling** (drift $\propto\epsilon^2$, noise $\propto\epsilon$) makes noise dominate for small $\epsilon$, so the chain *explores* instead of collapsing to the nearest mode. It is the Euler-Maruyama discretisation of the SDE $dX_t = \nabla_x\log p_\theta(X_t)\,dt + \sqrt{2}\,dW_t$, whose unique stationary distribution is $p_\theta$.

## ULA vs MALA

- **Unadjusted Langevin (ULA)** — take every step; biased at finite $\epsilon$ (discretisation error) but fast. Five-line loop, no accept/reject.
- **Metropolis-Adjusted Langevin (MALA)** — add a Metropolis accept/reject with the (now asymmetric) Hastings correction; exact but slower.

Rule of thumb: ULA when speed matters (training, diffusion), MALA when you need exact samples. Mixing scales far better than random walk — roughly $O(d^{1/3})$ vs $O(d^2)$.

## Still too slow for training

Even Langevin needs hundreds–thousands of steps per sample, and [[contrastive-divergence]] needs a fresh sample every training step. This combined cost is why the field pivoted to [[score-function|score matching]] (train without model samples) and diffusion.

## The bridge to diffusion

The exact five-line Langevin loop — with $\nabla_x f_\theta$ replaced by a learned noise-conditional score network and $\epsilon$ replaced by a schedule — is the engine inside every diffusion sampler (DDPM's reverse step, EDM, Karras et al.). Song & Ermon's annealed Langevin over noise-perturbed distributions (NCSN) was shown by Ho et al. (2020) to be equivalent to DDPMs.

Plugging a *trained* score network naively into this update rule breaks in three principled ways — see [[naive-langevin-failure-modes]]. The fix, [[noise-conditional-score-networks|annealed Langevin dynamics]], runs this exact update at a schedule of noise levels; in the continuous-time limit it becomes one specific discretisation of the reverse-time [[score-based-sde|SDE]].

Related: [[markov-chain-monte-carlo]], [[score-function]], [[energy-based-models]], [[contrastive-divergence]], [[naive-langevin-failure-modes]], [[noise-conditional-score-networks]], [[score-based-sde]].
