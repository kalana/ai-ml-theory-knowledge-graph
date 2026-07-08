---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, ensembling]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[6.1.2-Energy-based-Models-EBMs-notes]]"]
---

# Product of Experts (PoE)

A way to ensemble several already-normalised generative models (a PixelCNN, a flow, a Transformer) by **multiplying** their densities and renormalising ([[6.1.2-Energy-based-Models-EBMs-notes]]):

$$p_\theta(x) = \frac{1}{Z(\theta)}\, q_{\theta_1}(x)\, r_{\theta_2}(x)\, t_{\theta_3}(x).$$

Because a product of normalised densities is not itself normalised, PoE is exactly an [[energy-based-models|EBM]] with energy $f_\theta(x) = \sum_i \log p_i(x)$ — and inherits the [[partition-function]] bill.

## AND vs OR

- **Mixture** (soft OR): $p = \sum_i \alpha_i p_i$, normalised by construction — if *any* expert likes $x$, the ensemble does. Inherits bad samples.
- **Product of Experts** (soft AND): every expert must assign nonzero probability, or the ensemble vetoes $x$. Sharpens distributions and composes concepts — "young people" × "people wearing glasses" ⇒ a sharp "young people wearing glasses."

Introduced by Hinton (1999, 2002), alongside [[contrastive-divergence]].

Related: [[energy-based-models]], [[restricted-boltzmann-machines]], [[gaussian-mixture-models]].
