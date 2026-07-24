---
type: entity
flagged-updated: true
tags: [cs236, normalizing-flows, autoregressive, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[4.1.4-Continuous-Autoregressive-Models-as-Flow-Models-notes]]"]
---

# MAF and IAF (Autoregressive Flows)

A continuous [[autoregressive-models|autoregressive model]] with Gaussian conditionals, $p_\theta(x_i\mid x_{<i}) = \mathcal N(x_i;\mu_i(x_{<i}), \exp(\alpha_i(x_{<i}))^2)$, sampled via the [[reparameterization-trick|reparameterisation]] shift-and-scale $x_i = \exp(\alpha_i)z_i + \mu_i$, **is already a [[normalizing-flows|normalizing flow]]** — same computation, new lens ([[4.1.4-Continuous-Autoregressive-Models-as-Flow-Models-notes]]). Its [[math-jacobian|Jacobian]] is automatically lower-triangular (output $i$ depends only on $z_i$ and earlier outputs), giving the usual cheap determinant $\log|\det J| = \sum_i \alpha_i$.

## The one design choice: what do the knobs read?

**Masked Autoregressive Flow (MAF)** — $\mu_i,\alpha_i$ read earlier **data** $x_{<i}$. Sampling is a sequential relay ($O(n)$, need $x_1$ before $x_2$...); likelihood evaluation is parallel (given a full $\mathbf x$, every $x_{<i}$ is already known, compute all conditionals at once, e.g. via a MADE-style masked network). **MAF: fast likelihood, slow sampling.**

**Inverse Autoregressive Flow (IAF)** — $\mu_i,\alpha_i$ read earlier **noise** $z_{<i}$. Sampling is parallel (all noise is drawn up front); likelihood of *external* data is a sequential relay (recovering $z_i$ needs $z_{<i}$, which requires having already recovered it). **IAF: fast sampling, slow likelihood.**

MAF and IAF are literally the same construction with $x\leftrightarrow z$ relabelled — mirror images with opposite cost profiles. There is no free lunch: whichever direction you make parallel, the other becomes sequential.

| | MAF | IAF |
|---|---|---|
| Sampling | sequential, $O(n)$ | parallel |
| Likelihood of external data | parallel | sequential, $O(n)$ |
| Best suited for | density estimation / training | real-time generation |

## The exploit: IAF can score its own samples cheaply

When IAF generates a point it already knows the noise $z$ that produced it (cache it) — so scoring its *own* generations needs only the prior term and the determinant, both immediate, sidestepping the slow recovery path entirely. This is the key to **Parallel WaveNet** (Oord et al. 2018): train a MAF teacher by MLE (fast likelihood), then distill into an IAF student by minimising $\mathrm{KL}(\text{student}\|\text{teacher})$ — every term of which (sample from student, score student's own samples, score under teacher) is cheap. Reported ~1000× sampling speedup, enabling real-time neural TTS. IAF itself originated (Kingma et al. 2016) not as a generative model but as a richer amortised posterior $q_\phi(z\mid x)$ for [[variational-autoencoders|VAEs]] — its fast sampling suits repeated reparameterised draws during training.

## Related constructions

**MintNet** reuses PixelCNN-style masked convolutions to build invertible conv layers (mask so each output pixel depends only on earlier pixels/channels — triangular Jacobian, invertible if diagonal entries are forced positive). **Gaussianization flows** read training the dual way: minimizing $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ is equivalent (KL is invertible-map-invariant) to "data pushed backward through $f_\theta^{-1}$ should look Gaussian" — built from repeating dimension-wise Gaussianization ($\Phi^{-1}\circ F_{\text{data}}$, exact in 1D) plus rotations. The shallow one-shot version is the classical **copula** (Sklar 1959).

## Why not discrete data

Change-of-variables requires derivatives, hence continuity — there is no differentiable invertible map from a continuum onto discrete outcomes, so flows (and MAF/IAF) cannot apply to language models or other discrete data without abandoning the machinery entirely.

Related: [[normalizing-flows]], [[change-of-variables]], [[nice-real-nvp]], [[autoregressive-models]], [[reparameterization-trick]].
