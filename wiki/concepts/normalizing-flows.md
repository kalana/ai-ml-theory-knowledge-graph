---
type: concept
flagged-updated: true
tags: [cs236, normalizing-flows, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[4.1.2-Flow-Model-Learning-and-Inference-notes]]"]
---

# Normalizing Flow Models

A [[latent-variable-models|latent-variable model]] where the link between prior $z$ and data $x$ is a **deterministic, invertible** neural network $f_\theta$, rather than a stochastic decoder ([[4.1.2-Flow-Model-Learning-and-Inference-notes]]):

$$\mathbf x = f_\theta(\mathbf z), \qquad \mathbf z = f_\theta^{-1}(\mathbf x)$$

By [[change-of-variables]], the marginal is exact and closed-form — no ELBO, no encoder, no Jensen gap:

$$\log p_\theta(\mathbf x) = \log p_Z(f_\theta^{-1}(\mathbf x)) + \log\left|\det J_{f_\theta^{-1}}(\mathbf x)\right|$$

Plain reading: to score an image, run it *backward* to the unique noise vector that would have produced it, score that noise under the simple base distribution, then correct for how much the map stretched or squeezed probability mass on the way (the log-determinant term). No integral over hidden causes, because invertibility means each image has exactly one cause. The cost: $\dim(z)=\dim(x)$ exactly, so a flow's "latent" is a change of coordinates, not a compressed code (contrast the [[variational-autoencoders|VAE]], which typically has $d_z\ll d_x$).

## Composition — the source of flexibility

One hand-designed invertible map is too rigid, so flows **stack** $M$ layers, $f_\theta = f^M\circ\cdots\circ f^1$. A composition of invertible maps is invertible (undo each layer in reverse), and by the chain rule + determinant multiplicativity, per-layer log-determinants simply **add**:

$$\log p_\theta(\mathbf x) = \log p_Z(\mathbf z_0) + \sum_{m=1}^M \log\left|\det J_{(f^m)^{-1}}(\mathbf z_m)\right|$$

Understand one layer's determinant and you understand the whole stack's.

## Training, sampling, inference

**Training** is plain maximum likelihood on the closed-form log-density above — the same recipe as autoregressive models, no variational machinery. **Sampling** runs the map forward: $z\sim p_Z \to x=f_\theta(z)$, one shot. **Inference** (recovering the latent for a given $x$) just runs the map backward, $z=f_\theta^{-1}(x)$ — no encoder network needed, unlike a VAE where the decoder is many-to-one. Sampling and inference use the map in *opposite* directions, and a flow's design only lets you cheaply parameterise one — a recurring engineering tension (see [[maf-iaf]]).

## The speed problem — the triangular fix

A general $n\times n$ [[math-jacobian|Jacobian]] determinant costs $O(n^3)$ — hopeless for image-sized $n$. The fix: wire each layer so output $i$ depends only on inputs up to $i$ in some fixed ordering (an **autoregressive dependency structure**). This zeros every entry above the diagonal, making the Jacobian triangular, whose determinant is just the product of the diagonal — $O(n)$. This is the same "depend only on what came before" idea as [[autoregressive-models|autoregressive models]], now reused to make a *determinant* cheap rather than a *likelihood factorisation* — the reason several autoregressive models turn out to be flows in disguise (see [[maf-iaf]]).

Every flow architecture (NICE, RealNVP — see [[nice-real-nvp]] — MAF, IAF, Glow, MintNet) is a different way of engineering an invertible layer with a cheap, triangular-or-diagonal Jacobian.

## Where this leads

**To VAEs:** a flow is the limiting case of a VAE whose decoder has collapsed to a deterministic invertible map (a Dirac $\delta(x-f_\theta(z))$) — the ELBO becomes not just tight but exactly equal, at the cost of losing compression. **To diffusion models:** read as a continuous-time, infinitely-deep flow via the probability-flow ODE, giving exact diffusion likelihoods (Module 8+).

Related: [[change-of-variables]], [[math-jacobian]], [[nice-real-nvp]], [[maf-iaf]], [[variational-autoencoders]], [[autoregressive-models]].
