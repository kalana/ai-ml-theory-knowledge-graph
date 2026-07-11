---
type: concept
flagged-updated: true
tags: [generative-models, flows, diffusion, modern, beyond-cs236]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# Flow Matching

> **Modern development — beyond the CS236 syllabus.** Introduced by Lipman et al. (2022, "Flow Matching for Generative Modeling"); by 2025–26 it is the training recipe behind Stable Diffusion 3, Flux, and Meta's Movie Gen, and is increasingly the default replacement for the DDPM objective.

Flow matching trains a **continuous normalizing flow** — a [[normalizing-flows|flow]] defined not by stacked invertible layers but by an ODE: a learned, time-dependent **velocity field** $v_\theta(x, t)$ that pushes noise particles to data particles over $t \in [0,1]$.

$$\frac{dx}{dt} = v_\theta(x, t)$$

Plain reading: instead of learning which way is *uphill* on the density (the [[score-function|score]]), learn which way each point should *move right now* so that, integrated over time, a cloud of Gaussian noise flows into the data distribution — a weather map of wind arrows carrying fog into the shape of a cat.

## The trick: regress against straight lines

Training a continuous flow by maximum likelihood is expensive. Flow matching's insight: pick a *known* path between each noise sample $x_0$ and data sample $x_1$ — typically the **straight line** $x_t = (1-t)x_0 + t x_1$ — and regress $v_\theta(x_t, t)$ onto that path's velocity $(x_1 - x_0)$ with plain MSE. In words: "at this point and time, the correct wind is 'head straight for your data point'"; averaging over pairs, the network learns a globally consistent field. No sampling during training, no likelihood computation — the same simplicity that made [[denoising-score-matching]] the engine of diffusion.

## Relation to the vault's families

- **vs [[normalizing-flows|flows]]:** same exact-likelihood machinery via [[change-of-variables]] (in continuous time, the instantaneous version), but the reversibility straitjacket is gone — any architecture can parameterise $v_\theta$.
- **vs [[score-based-sde|diffusion]]:** the [[diffusion-probability-flow-ode|probability flow ODE]] is a special case; diffusion's curved noising paths correspond to one particular (non-straight) choice of path. Straight paths mean fewer, larger ODE steps at sampling time — fewer function calls for the same quality (see [[efficient-diffusion-sampling]] for the sibling speed-up tricks).

One sentence: **flow matching = diffusion's training simplicity + flows' exact-ODE view, with straight paths that make sampling fast.**

Related: [[normalizing-flows]], [[score-based-sde]], [[diffusion-probability-flow-ode]], [[efficient-diffusion-sampling]], [[generative-model-families-(synth)]].
