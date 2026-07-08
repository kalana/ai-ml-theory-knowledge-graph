---
type: concept
flagged-updated: true
tags: [cs236, score-matching, generative-models, diffusion]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[7.1.3-Training-Score-Based-Models-notes]]"]
---

# Score-Based Models

The natural next step after [[score-matching]]: since score matching only ever uses the *score* $\nabla_x f_\theta$ and never the energy or [[partition-function]], why model the energy at all? A score-based model replaces the scalar energy net $f_\theta:\mathbb{R}^d\to\mathbb{R}$ with a **vector-valued** network $s_\theta:\mathbb{R}^d\to\mathbb{R}^d$ that *is* the score estimate directly — no underlying potential required.

## Strictly more flexible than an EBM

An EBM's score $\nabla_x f_\theta$ is automatically a **conservative** vector field (a gradient of a scalar — arrows that come from *some* terrain's slopes). Intuition for the constraint: slope-arrows can never form a vortex, because walking a closed loop on a terrain must return you to the same height; a freely parameterised $s_\theta$ has no such rule and may circle. Test: conservative iff the Jacobian $\nabla_x s_\theta$ is symmetric. Score-based models drop this constraint, gaining full architectural freedom — at the cost of losing any explicit density: a non-conservative $s_\theta$ doesn't correspond to any $p_\theta$ at all. You know which way is "uphill" everywhere without ever being told the altitude — enough to wander toward likely regions ([[langevin-dynamics]]), but no likelihood to evaluate.

## Training

Same [[fisher-divergence]] objective, transformed by Hyvärinen's identity ([[score-matching]]):

$$J(\theta) = \mathrm{const} + \mathbb{E}_{x\sim p_{\text{data}}}\!\left[\tfrac12\|s_\theta(x)\|^2 + \mathrm{tr}(\nabla_x s_\theta(x))\right].$$

The trace term is now the **Jacobian trace = divergence** of $s_\theta$ (not necessarily a Hessian, since $s_\theta$ needn't be conservative). Still $O(d)$ backward passes to compute naively — the same bottleneck as vanilla score matching, fixed by [[sliced-score-matching]] and [[denoising-score-matching]].

## Model-family hierarchy

Autoregressive models and flows are EBMs with $Z=1$ by construction; EBMs are score-based models whose score happens to be conservative. **Score-based models are the most flexible family** in the course, at the price of having no accessible likelihood — the trade every state-of-the-art continuous-data generator (DDPM, EDM, Stable Diffusion) has made.

## From a trained score to samples

Naively plugging $s_\theta$ into Langevin dynamics fails for three structural reasons — see [[naive-langevin-failure-modes]] — fixed by training across a noise schedule ([[noise-conditional-score-networks]]) and, in the continuous limit, by the [[score-based-sde|SDE/probability-flow-ODE]] framework, which also reveals score-based models as continuous normalising flows with recoverable likelihoods.

Related: [[score-matching]], [[fisher-divergence]], [[energy-based-models]], [[langevin-dynamics]], [[naive-langevin-failure-modes]], [[noise-conditional-score-networks]], [[score-based-sde]].
