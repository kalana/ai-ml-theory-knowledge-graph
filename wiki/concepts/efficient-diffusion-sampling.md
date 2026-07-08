---
type: concept
flagged-updated: true
tags: [cs236, diffusion, sampling, variational-autoencoders]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[9.1.4-Efficient-Sampling-Strategies-notes]]"]
---

# Efficient Diffusion Sampling: DDIM, Distillation, Latent Diffusion

Because generation is "solve the [[diffusion-probability-flow-ode|probability flow ODE]] with the learned score," every speed-up is either a smarter way to solve that ODE or a way to shrink the problem — none require retraining the base score network ([[9.1.4-Efficient-Sampling-Strategies-notes]]).

## Coarser discretisation — DDIM

DDPM is the finest possible discretisation (~1000 steps); the underlying ODE doesn't care how finely you chop time. **DDIM** takes big deterministic steps across ~30–50 timesteps — like replacing a thousand-step random stroll with a few large, well-aimed strides along the known highway — a dial trading quality for speed. Specialised solvers (DPM-Solver) integrate the ODE's linear part in closed form and approximate only the score-driven nonlinear part, squeezing quality from even fewer steps.

## Higher-order & parallel-in-time solvers

**Heun's method** (predict, then correct with a half-step average) hits the accuracy of many Euler steps with far fewer network calls. **Parallel-in-time** solvers guess the whole trajectory at once and iteratively refine it across many GPUs simultaneously — trading FLOPs/hardware for wall-clock latency, since sequential dependence is otherwise unavoidable.

## Distillation: halving the steps, then jumping to one

**Progressive distillation** (Salimans & Ho 2022): train a student so one student step reproduces two teacher steps; promote student to teacher and repeat — $1000\to500\to250\to\dots$ down to single digits. **Consistency models** (Song et al. 2023) skip the ladder: train a network so *any* point on an ODE trajectory maps directly to its endpoint (all points share one endpoint → a well-defined "consistency" training signal) — near single-step generation, sometimes combined with a GAN loss for extra sharpness in real-time systems.

## Latent diffusion — shrink the problem first

Orthogonal lever (the Stable Diffusion architecture): pre-train an autoencoder $E,D$ for **reconstruction**, run the *entire* diffusion model (forward+reverse) on the small latent $z=E(x)$, decode at the end. In the [[diffusion-as-hierarchical-vae|hierarchical-VAE]] picture this is just "one more encoder/decoder layer at the ends of the stack." Payoffs: far cheaper training/sampling (a ~48× dimensionality reduction is typical), and modality-agnosticism — encode discrete data (text) into a continuous latent where Gaussian-noise maths applies.

**The two-priors subtlety:** the autoencoder's own KL/prior-matching term is weighted *very weakly* — you never sample from its prior. **The diffusion model itself is the prior** over latent space, flexible enough to fit whatever the encoder produces. The autoencoder is frozen after stage-one pre-training; only the diffusion model trains on the fixed latents in stage two.

Related: [[diffusion-probability-flow-ode]], [[diffusion-as-hierarchical-vae]], [[diffusion-guidance]].
