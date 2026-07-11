---
type: concept
flagged-updated: true
tags: [cs236, diffusion, sampling, variational-autoencoders]
created: 2026-07-05
updated: 2026-07-11
sources: ["[[9.1.4-Efficient-Sampling-Strategies-notes]]", "[[xcs236-ta-notes-score-diffusion-2026-07-11]]"]
---

# Efficient Diffusion Sampling: DDIM, Distillation, Latent Diffusion

Because generation is "solve the [[diffusion-probability-flow-ode|probability flow ODE]] with the learned score," every speed-up is either a smarter way to solve that ODE or a way to shrink the problem — none require retraining the base score network ([[9.1.4-Efficient-Sampling-Strategies-notes]]).

## Coarser discretisation — DDIM

DDPM is the finest possible discretisation (~1000 steps); the underlying ODE doesn't care how finely you chop time. **DDIM** takes big deterministic steps across ~30–50 timesteps — like replacing a thousand-step random stroll with a few large, well-aimed strides along the known highway — a dial trading quality for speed. Specialised solvers (DPM-Solver) integrate the ODE's linear part in closed form and approximate only the score-driven nonlinear part, squeezing quality from even fewer steps.

### DDPM and DDIM are one dial, not two algorithms

The reverse step can be written with a single **noise-injection knob $\eta$** (eta): each step lands the deterministic ODE prediction, then optionally adds a controlled amount of fresh Gaussian noise scaled by $\sigma_t$, where $\sigma_t$ grows with $\eta$. This exposes DDPM and DDIM as the two ends of *one continuum*:

- $\eta=0$ — $\sigma_t=0$, no injected noise: the update is a **deterministic** function of the starting noise (same seed → same image), and you can take big shortcuts (few steps). This is **DDIM**.
- $\eta=1$ — the injected noise exactly reproduces the true reverse-posterior variance $\tilde\beta_t$: full **stochastic DDPM**.
- $0<\eta<1$ smoothly trades reproducibility and speed for sample diversity.

Plain reading: they aren't rival samplers — they're one formula with the randomness turned down (DDIM) or up (DDPM). There's a fixed "noise budget" per step: the deterministic direction term carries $\sqrt{1-\bar\alpha_{t-1}-\sigma_t^2}$, so as the injected-noise share $\sigma_t^2$ grows the deterministic share must shrink to keep the total consistent. Empirically DDPM's samples only settle after ~1000 steps while DDIM ($\eta=0$) settles after ~10 — roughly 100× fewer — which is the whole speed argument for the deterministic end.

## Higher-order & parallel-in-time solvers

**Heun's method** (predict, then correct with a half-step average) hits the accuracy of many Euler steps with far fewer network calls. **Parallel-in-time** solvers guess the whole trajectory at once and iteratively refine it across many GPUs simultaneously — trading FLOPs/hardware for wall-clock latency, since sequential dependence is otherwise unavoidable.

## Distillation: halving the steps, then jumping to one

**Progressive distillation** (Salimans & Ho 2022): train a student so one student step reproduces two teacher steps; promote student to teacher and repeat — $1000\to500\to250\to\dots$ down to single digits. **Consistency models** (Song et al. 2023) skip the ladder: train a network so *any* point on an ODE trajectory maps directly to its endpoint (all points share one endpoint → a well-defined "consistency" training signal) — near single-step generation, sometimes combined with a GAN loss for extra sharpness in real-time systems.

## Latent diffusion — shrink the problem first

Orthogonal lever (the Stable Diffusion architecture): pre-train an autoencoder $E,D$ for **reconstruction**, run the *entire* diffusion model (forward+reverse) on the small latent $z=E(x)$, decode at the end. In the [[diffusion-as-hierarchical-vae|hierarchical-VAE]] picture this is just "one more encoder/decoder layer at the ends of the stack." Payoffs: far cheaper training/sampling (a ~48× dimensionality reduction is typical), and modality-agnosticism — encode discrete data (text) into a continuous latent where Gaussian-noise maths applies.

**The two-priors subtlety:** the autoencoder's own KL/prior-matching term is weighted *very weakly* — you never sample from its prior. **The diffusion model itself is the prior** over latent space, flexible enough to fit whatever the encoder produces. The autoencoder is frozen after stage-one pre-training; only the diffusion model trains on the fixed latents in stage two.

Related: [[diffusion-probability-flow-ode]], [[diffusion-as-hierarchical-vae]], [[diffusion-guidance]], [[diffusion-inpainting]].
