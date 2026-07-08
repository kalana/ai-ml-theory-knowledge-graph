---
type: concept
flagged-updated: true
tags: [cs236, diffusion, score-matching, sde, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.2.4-Generative-Modeling-via-Stochastic-Differential-Equations-notes]]"]
---

# Score-Based Generative Modelling via SDEs

Song, Sohl-Dickstein, Kingma, Kumar, Ermon & Poole (2021): take [[noise-conditional-score-networks|NCSN]]'s discrete noise schedule to the continuous limit $L\to\infty$, indexed by time $t\in[0,T]$. The forward noising process becomes a **stochastic differential equation**

$$dx = f(x,t)\,dt + g(t)\,dW_t,$$

Plain reading: an SDE describes a particle that continuously *drifts* (the $f\,dt$ term — a steady push) while being *jostled* (the $g\,dW_t$ term — incessant random kicks; $W_t$ is Brownian motion, the mathematical model of a pollen grain jiggling in water). Here it dissolves data into noise like ink diffusing in water: $p_0=p_{\text{data}}$, $p_T\approx\mathcal N(0,\sigma_{\max}^2 I)$. Two canonical choices: **Variance Exploding (VE)** SDE ($f=0$; continuous limit of NCSN) and **Variance Preserving (VP)** SDE (mean-reverting drift; continuous limit of DDPM).

## Anderson's reverse-time SDE

The reverse process is *also* an SDE (Anderson 1982):

$$dx = \big[f(x,t) - g(t)^2\nabla_x\log p_t(x)\big]dt + g(t)\,d\bar W_t,$$

In words: the reverse-time *movie* of a diffusion — ink un-mixing back into a droplet — is itself a diffusion, and writing down its equation requires exactly one unknown ingredient: the time-conditional score $\nabla_x\log p_t(x)$. That's why training a score network is *sufficient* for generation. Plug in a learned $s_\theta(x,t)$, integrate backward from noise to data via Euler-Maruyama, and you've recovered score-based sampling — [[noise-conditional-score-networks|annealed Langevin dynamics]] is exactly this SDE solver at a fixed VE choice.

## The probability flow ODE

A remarkable companion: a **deterministic** ODE with the *same marginals* $p_t$ at every $t$ — at each moment the population of trajectories is distributed identically to the SDE's, but each individual trajectory is a smooth, repeatable path with no randomness (one noise sample ↦ one image, always the same one):

$$\frac{dx}{dt} = f(x,t) - \tfrac12 g(t)^2 \nabla_x\log p_t(x).$$

Half the score-correction of the reverse SDE (the other half is absorbed by dropping the noise term; derivable via the Fokker-Planck equation). Substituting $s_\theta(x,t)$ gives a deterministic noise↔data map.

## Diffusion models as continuous normalising flows

Because ODE trajectories never cross, the probability-flow map $x_T\mapsto x_0$ is **invertible** — a continuous-depth normalising flow (cf. `4.1.1`), with the instantaneous change-of-variables formula (Chen et al. 2018, Neural ODEs) giving **exact log-likelihoods**:

$$\log p_0(x_0) = \log p_T(x_T) + \int_T^0 \nabla_x\cdot\big[f - \tfrac12 g^2 s_\theta\big]\,dt.$$

This is a genuine unification: diffusion (trained via score matching, no MLE) turns out to be a flow (whose likelihood was always the flow's defining feature) — "flows with infinite depth."

## Why it matters practically

- **Unifies NCSN and DDPM** as two SDEs (VE vs VP) of one framework.
- **Deterministic ODE samplers** (DDIM, DPM-Solver, EDM) discretise the probability flow ODE, cutting sampling from ~1000 steps to ~20–50.
- Diffusion sidesteps the architectural constraints of discrete flows (invertibility, tractable Jacobian) entirely — any network works as the score model, since infinitesimal ODE steps are automatically invertible.

## The full unification

DDPM turns out to be the discrete-time version of this same SDE, and is *also* a fixed-encoder [[diffusion-as-hierarchical-vae|hierarchical VAE]] whose ELBO equals denoising score matching. The predictor/corrector framing, exact-likelihood machinery, and SDE-vs-ODE sampling trade-offs are worked out in full in [[diffusion-probability-flow-ode]]; practical fast samplers and conditioning in [[efficient-diffusion-sampling]] and [[diffusion-guidance]].

Related: [[noise-conditional-score-networks]], [[langevin-dynamics]], [[score-based-models]], [[denoising-score-matching]], [[diffusion-as-hierarchical-vae]], [[diffusion-probability-flow-ode]].
