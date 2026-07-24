---
type: concept
flagged-updated: true
tags: [generative-models, foundations, cs236]
created: 2026-07-05
updated: 2026-07-11
sources: ["[[cs236-lecture-01]]", "[[conditional-generation-chat-2026-07-11]]"]
---

# Generative Models

A **generative model** is a [[math-probability-distributions|probability distribution]] $p_\theta(x)$ over a data space, learned to approximate an unknown true distribution $p_{\text{data}}$ from i.i.d. samples $\mathcal{D} = \{x^{(1)}, \ldots, x^{(N)}\}$ — i.e. it is a scalable [[density-estimation|density estimator]]. "Generative" because you can create new data by sampling $x_{\text{new}} \sim p_\theta$ ([[cs236-lecture-01]]).

Guiding motto (inverted Feynman): *"What I understand, I can create"* — sample quality is a tangible test of understanding.

## The three pillars (CS236 framing)

1. **Representation** — choose the model family $\mathcal{M} = \{p_\theta : \theta \in \Theta\}$: expressive enough for real data, compact enough to learn (not $2^n - 1$ parameters — see [[curse-of-dimensionality]]), computationally tractable.
2. **Learning** — solve $\min_\theta d(p_{\text{data}}, p_\theta)$ for some divergence $d$. [[kl-divergence-and-mle|KL divergence]] → maximum likelihood; Jensen-Shannon (see [[f-divergences]]) → [[generative-adversarial-networks|GANs]]; [[score-matching]] → diffusion models.
3. **Inference** — use the trained model for: **density estimation** ($p_\theta(x)$; anomaly detection), **sampling** (generation), **unsupervised representation learning** (discovering latent structure without labels).

## Family taxonomy and trade-offs

| Family | Density eval | Sampling | Mechanism |
|---|---|---|---|
| [[autoregressive-models]] | exact | slow (sequential) | chain rule + neural conditionals |
| [[normalizing-flows\|Normalising flows]] | exact | fast | invertible transforms, [[change-of-variables]] |
| [[latent-variable-models\|Latent variable]] ([[variational-autoencoders\|VAE]]) | approximate | fast | $p_\theta(x) = \int p_\theta(x \mid z) p(z)\,dz$ |
| Implicit ([[generative-adversarial-networks\|GAN]]) | none | fast | noise through network, no explicit density |
| [[energy-based-models\|Energy-based]] | hard (partition fn) | hard | $p_\theta(x) \propto e^{-E_\theta(x)}$ |
| Score/diffusion (see [[score-based-models]], [[diffusion-as-hierarchical-vae]]) | indirect | moderate | learn $\nabla_x \log p(x)$, reverse noising |

No family supports all inference tasks efficiently — these trade-offs are the course's central narrative ([[cs236-lecture-01]]). For a bird's-eye comparison of all families across sampling / likelihood / quality / stability — organised around the uncomputable normaliser $Z$ — see the synthesis [[generative-model-families-(synth)]].

A model is both a distribution (mathematical object) and a neural network (the machinery that parameterises it). See [[generative-vs-discriminative]] for the contrast with models of $p(Y \mid X)$ only, and [[conditional-generation]] for how a *conditioned* generator $p(x\mid y)$ turns one shared model into a many-category (or text-driven) generator.
