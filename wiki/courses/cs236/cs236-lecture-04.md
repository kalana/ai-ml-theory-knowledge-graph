---
type: lecture
status: to-read
tags: [cs236, normalizing-flows, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[4.1.1-Invertible-Transformations-notes]]", "[[4.1.2-Flow-Model-Learning-and-Inference-notes]]", "[[4.1.3-NICE-and-Real-NVP-notes]]", "[[4.1.4-Continuous-Autoregressive-Models-as-Flow-Models-notes]]", "[[4.1.5-Recap-of-Generative-Models-notes]]"]
---

# CS236 Lecture 4 — Normalizing Flow Models

Covers Module 4: the third likelihood-based generative family, which gets both an exact tractable density (like autoregressive models) *and* a usable latent code (like [[variational-autoencoders|VAEs]]) — by requiring the generative map to be deterministic and invertible. Closes with a recap that questions the whole likelihood-based project and sets up GANs.

## 4.1.1 — Invertible Transformations

The [[change-of-variables]] formula: push a random variable through an invertible map and the output density is the input density at the pre-image, rescaled by the absolute Jacobian determinant (the local volume-stretch factor). Built up from 1D, to linear maps in $\mathbb R^n$, to general nonlinear maps. This one calculus identity is what makes a flow's marginal $p_\theta(x)$ exact — no integral, no ELBO.

## 4.1.2 — Flow Model Learning and Inference

Turning the formula into a model: [[normalizing-flows|stack invertible layers]] (composition keeps invertibility, log-determinants add), train by plain maximum likelihood (no variational anything), sample by running forward, infer latents by running backward. The practical bottleneck — a general Jacobian determinant costs $O(n^3)$ — is solved by wiring layers so the Jacobian is **triangular** (an autoregressive dependency structure), dropping the cost to $O(n)$.

## 4.1.3 — NICE and Real-NVP

The concrete **coupling layer** ([[nice-real-nvp]]): freeze half the variables, use them to shift (NICE, volume-preserving, $\det J=1$) or shift-and-scale (Real-NVP, non-volume-preserving) the other half. Invertible by construction, cheap to invert (never invert the neural network itself), and triangular Jacobian by construction.

## 4.1.4 — Continuous Autoregressive Models as Flow Models

A Gaussian [[autoregressive-models|autoregressive model]] sampled via reparameterisation *is* a flow. Depending on whether the conditioning knobs read earlier data or earlier noise, the same construction gives [[maf-iaf|MAF (fast likelihood, slow sampling) or IAF (fast sampling, slow likelihood)]] — mirror images of each other. The asymmetry is exploited in Parallel WaveNet, distilling a MAF teacher into an IAF student for real-time speech synthesis. Also covers invertible masked convolutions (MintNet) and Gaussianization flows/copulas, and why none of this extends to discrete data.

## 4.1.5 — Recap of Generative Models

A structural recap: autoregressive models, VAEs, and flows are all [[likelihood-vs-sample-quality|likelihood-based]], sharing one training principle (maximise $p_\theta(x)$) despite very different machinery. Two worked counterexamples — a 99%-noise "lottery machine" with near-optimal likelihood, and a memorising model with perfect samples but catastrophic likelihood — show likelihood and sample quality are genuinely different axes. Motivates dropping the likelihood requirement entirely in favour of a sample-based, likelihood-free training objective: GANs.

## Where this leads

Module 4 completes the likelihood-based generative-modelling arc (autoregressive → VAE → flow) and pivots the course toward likelihood-free training (GANs, next module) and, later, diffusion models — which reuse the change-of-variables machinery via the probability-flow ODE and are read as an infinitely-deep flow (see [[diffusion-as-hierarchical-vae]], [[diffusion-probability-flow-ode]]).
