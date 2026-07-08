---
type: concept
flagged-updated: true
tags: [cs236, sampling, mcmc, energy-based-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.3-Training-EBMs-with-Contrastive-Divergence-notes]]", "[[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]"]
---

# Markov Chain Monte Carlo (MCMC)

The way to sample from an [[energy-based-models|EBM]] when [[ancestral-sampling]], inversion, and inverse-CDF are all unavailable. A **Markov chain** $x_0, x_1, \dots$ (each state depends only on the previous) with transition kernel $T(x\to x')$ is designed so that its **stationary distribution** is the target $p_\theta$; run it long enough and $x_T$ is a sample ([[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]). Plain idea: you can't draw from $p_\theta$ directly, so design a *random walk* whose long-run habit is to spend time in each region in exact proportion to its probability — then just record where the walker is after a long stroll.

## Detailed balance — why it works

Stationarity ($\int p(x)T(x\to x')\,dx = p(x')$) is awkward to check directly. **Detailed balance** is a simpler sufficient condition:

$$p(x)\,T(x\to x') = p(x')\,T(x'\to x) \quad \text{for every pair } x, x'.$$

Picture a swarm of walkers already distributed as $p_\theta$: at equilibrium the flow $x\to x'$ exactly matches $x'\to x$ — every doorway carries equal two-way traffic, so no room's population ever changes, i.e. the distribution stays put. DB implies stationarity (plug in and use $\int T(x'\to x)\,dx = 1$); under **ergodicity** the chain also *attracts* arbitrary starts toward $p_\theta$.

## Metropolis-Hastings

At $x_t$, propose $x' = x_t + \epsilon$ (symmetric noise), accept with

$$A = \min\!\Big(1, \frac{p_\theta(x')}{p_\theta(x_t)}\Big) = \min\!\big(1, \exp(f_\theta(x') - f_\theta(x_t))\big).$$

Always move uphill; *occasionally* move downhill (with the right probability) so the chain **samples** rather than hill-climbs to a local mode. Every appearance of $p_\theta$ is a ratio, so **$Z$ cancels** — MCMC never needs the [[partition-function]]. This sampler drives the negative phase of [[contrastive-divergence]].

## The catch: slow mixing

Random-walk Metropolis is *blind* — no sense of direction. In high dimensions most local proposals are rejected and hopping between separated modes is exponentially unlikely; mixing takes $O(d^2)$ steps. Modern deep EBMs need $10^3$–$10^4$ steps per sample. This is the dominant cost of EBMs and the reason the field moved to gradient-guided [[langevin-dynamics]] and, ultimately, sampling-free training via [[score-function|score matching]].

Related: [[langevin-dynamics]], [[contrastive-divergence]], [[energy-based-models]], [[score-function]].
