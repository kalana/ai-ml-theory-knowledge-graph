---
type: concept
flagged-updated: true
tags: [cs236, diffusion, sde, normalizing-flows, score-matching]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[9.1.2-Diffusion-Models-as-Flow-Models-Part-I-notes]]", "[[9.1.3-Diffusion-Models-as-Flow-Models-Part-II-notes]]"]
---

# Diffusion Models as Flow Models: the Probability Flow ODE

Taking [[diffusion-as-hierarchical-vae|DDPM]]'s $T$ discrete steps to $T\to\infty$ recovers the continuous-time [[score-based-sde|forward/reverse SDE]] picture ([[9.1.2-Diffusion-Models-as-Flow-Models-Part-I-notes]], [[9.1.3-Diffusion-Models-as-Flow-Models-Part-II-notes]]). This page covers the *flow* payoff of that limit: exact likelihoods and a unification of every diffusion sampler.

## One score, three samplers (predictor/corrector)

The reverse SDE $dx=[f-g^2\nabla_x\log p_t(x)]dt+g\,d\bar w_t$ needs only the score. Discretising it with Euler-Maruyama **is DDPM** (a "predictor"); running extra [[langevin-dynamics|Langevin]] steps at fixed $t$ is a "corrector" that fixes discretisation error; alternating the two gives a better solver. **DDPM vs. score-based Langevin was always a false dichotomy — same SDE, different solvers.**

## The probability flow ODE

$$\frac{dx}{dt} = f(x,t) - \tfrac12 g(t)^2\nabla_x\log p_t(x).$$

Half the score-correction of the reverse SDE, **no noise term** — a purely deterministic trajectory with the *same marginal distribution* $p_t$ at every $t$ as the noisy SDE (derivable via the Fokker-Planck equation; effectively the reparameterisation trick applied to a whole trajectory, pushing all randomness into the initial $x_T$).

## Why it's a normalising flow — and gives exact likelihoods

ODE solutions are unique (Picard–Lindelöf) so trajectories never cross — each starting noise maps to exactly one image and back: the map $x_T\leftrightarrow x_0$ is a **bijection**, i.e. a continuous normalising flow. Why change-of-variables then appears: an invertible map stretches and squeezes probability mass like dough, and the density at the output requires tracking how much local volume changed along the way. Evaluating $\log p_\theta(x_0)$: solve the ODE *forward* from $x_0$ to find its latent $x_T$, evaluate the known prior $\log\pi(x_T)$, and add the accumulated volume change:

$$\log p_\theta(x_0) = \log\pi(x_T) + \int_0^T \nabla_x\cdot v(x_t,t)\,dt,$$

where $v=f-\tfrac12g^2 s_\theta$ and $\nabla_x\cdot v=\mathrm{Tr}(\partial v/\partial x)$ is the divergence (the trace of the drift's [[math-jacobian|Jacobian]]) — the continuous analogue of $\log|\det \partial z/\partial x|$, using a cheap *trace* (Hutchinson-estimable) instead of a full determinant. **This is the one thing a plain ELBO could never give: exact likelihood**, computed post-hoc from the same trained score, no retraining.

## Trained by score matching, yet state-of-the-art likelihoods — why that's not a miracle

Score matching has an ELBO interpretation ([[diffusion-as-hierarchical-vae]]), so it indirectly pushes up a likelihood bound. Crucially, a *finite*-step DDPM forces each reverse step Gaussian even though the true reverse step isn't — a non-tight ELBO. **Only in the continuous-time limit does the true reverse process become Gaussian**, closing the gap — the continuous view is where the model becomes, in principle, exact.

## SDE vs. ODE: the honest trade-off

Same marginals only holds with the *exact* score. With a learned, imperfect $s_\theta$: the deterministic ODE follows one rigid trajectory, so every small compass error compounds — it drifts onto inputs the network never trained on. The SDE re-injects fresh noise every step, which re-explores and pulls samples back toward training-like inputs — random kicks make it **self-correcting**. **ODE = faster, deterministic, invertible, exact likelihoods. SDE = often better sample fidelity.**

Related: [[score-based-sde]], [[diffusion-as-hierarchical-vae]], [[noise-conditional-score-networks]], [[efficient-diffusion-sampling]].
