---
type: lecture
status: to-read
tags: [cs236, normalizing-flows, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[4.1.1-Invertible-Transformations-notes]]", "[[4.1.2-Flow-Model-Learning-and-Inference-notes]]", "[[4.1.3-NICE-and-Real-NVP-notes]]", "[[4.1.4-Continuous-Autoregressive-Models-as-Flow-Models-notes]]", "[[4.1.5-Recap-of-Generative-Models-notes]]"]
---

# CS236 Lecture 4 — Normalizing Flow Models

Covers Module 4: the third likelihood-based generative family, which gets both an exact tractable density (like autoregressive models) *and* a usable latent code (like [[variational-autoencoders|VAEs]]) — by requiring the generative map to be deterministic and invertible: every noise vector maps to exactly one image and back, no information lost either way. Closes with a recap that questions the whole likelihood-based project and sets up GANs.

## 4.1.1 — Invertible Transformations

The [[change-of-variables]] formula, from first principles: probability is like dough — a transformation can stretch it thin or squeeze it dense, but the total amount never changes. Push a random variable through an invertible map and the output density is the input density at the pre-image, rescaled by how much the map locally stretched or squeezed volume — and the **Jacobian determinant** is precisely that local volume-stretch factor (in 1D it's just the slope: a steep stretch spreads mass out, lowering density). Built up from 1D, to linear maps in $\mathbb R^n$ (where the determinant literally is the volume of the transformed unit cube), to general nonlinear maps (locally linear ⇒ same formula pointwise). This one calculus identity is what makes a flow's marginal $p_\theta(x)$ exact — no integral, no ELBO: to score an image, run it backward to its noise vector, score that under the simple base distribution, and correct for the volume change along the way.

## 4.1.2 — Flow Model Learning and Inference

Turning the formula into a model: [[normalizing-flows|stack invertible layers]] — composing invertible maps stays invertible, and their log-volume-corrections simply add, so a deep flow is many small dough-kneads whose bookkeeping accumulates. Train by plain maximum likelihood (the exact density means no variational anything), sample by running forward (noise → data), infer latents by running backward (data → noise). The practical bottleneck: a general $n\times n$ Jacobian determinant costs $O(n^3)$ per data point. Solved by wiring layers so the Jacobian is **triangular** — output $i$ depends only on inputs $1..i$ (an autoregressive dependency structure) — because a triangular matrix's determinant is just the product of its diagonal, $O(n)$.

## 4.1.3 — NICE and Real-NVP

The concrete **coupling layer** ([[nice-real-nvp]]): split the variables in half; leave half untouched, and let that half control how the other half is transformed — shift it (NICE: pure translation, volume-preserving, $\det J=1$) or shift *and* scale it (Real-NVP: non-volume-preserving, so densities can concentrate). The cleverness: inversion is trivial *by construction* — the untouched half passes through unchanged, so at inversion time you still have it, recompute the same shift/scale, and subtract/divide. The neural network computing the shift and scale can be arbitrarily complicated because **it never needs to be inverted** — it's only ever evaluated forward. Triangular Jacobian by construction.

## 4.1.4 — Continuous Autoregressive Models as Flow Models

A Gaussian [[autoregressive-models|autoregressive model]] sampled via reparameterisation *is* a flow: writing each $x_i = \mu_i + \sigma_i\varepsilon_i$ (knobs $\mu_i,\sigma_i$ computed from context) is an invertible map from noise vector $\varepsilon$ to data $x$. Depending on whether the knobs read *earlier data* or *earlier noise*, the same construction gives [[maf-iaf|MAF (fast likelihood, slow sampling) or IAF (fast sampling, slow likelihood)]] — exact mirror images: whichever direction is parallel in one is sequential in the other. The asymmetry is exploited in Parallel WaveNet: train a MAF teacher (fast to train), distil it into an IAF student (fast to sample) for real-time speech synthesis — each model doing the job its geometry is good at. Also covers invertible masked convolutions (MintNet) and Gaussianization flows/copulas, and why none of this extends to discrete data (no volume to stretch — see Module 10).

## 4.1.5 — Recap of Generative Models

A structural recap: autoregressive models, VAEs, and flows are all [[likelihood-vs-sample-quality|likelihood-based]], sharing one training principle (maximise $p_\theta(x)$) despite very different machinery. Two worked counterexamples show likelihood and sample quality are genuinely different axes: a "lottery machine" that outputs pure noise 99% of the time can still score near-optimal *average* log-likelihood (the 1% good behaviour dominates the average in high dimensions), while a model that memorises the training set produces perfect-looking samples but catastrophic held-out likelihood (zero probability on anything new). Great likelihood ⇏ great samples, and vice versa. Motivates dropping the likelihood requirement entirely in favour of a sample-based, likelihood-free training objective: GANs.

## Where this leads

Module 4 completes the likelihood-based generative-modelling arc (autoregressive → VAE → flow) and pivots the course toward likelihood-free training (GANs, next module) and, later, diffusion models — which reuse the change-of-variables machinery via the probability-flow ODE and are read as an infinitely-deep flow (see [[diffusion-as-hierarchical-vae]], [[diffusion-probability-flow-ode]]).
