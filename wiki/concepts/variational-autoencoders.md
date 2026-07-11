---
type: concept
flagged-updated: true
tags: [latent-variables, generative-models, vae, cs236]
created: 2026-07-05
updated: 2026-07-11
sources: ["[[cs236-lecture-01]]", "[[3.2.1-VAEs-notes]]", "[[3.2.5-VAE-Autoencoder-Perspective-notes]]", "[[conditional-generation-chat-2026-07-11]]"]
---

# Variational Autoencoders (VAE)

A VAE (Kingma & Welling, 2014) is "a two-node [[bayesian-networks|Bayesian network]] $Z \to X$ with a neural network bolted on" ([[cs236-lecture-01]]) — a [[latent-variable-models|latent variable model]] with:

- **Prior:** $Z \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$ — standard Gaussian, no learnable parameters, but not sacred: any simple-to-sample prior (uniform, mixture, learned autoregressive $p(z)=\prod_i p(z_i\mid z_{<i})$) is valid.
- **Decoder:** $X \mid \mathbf{z} \sim \mathcal{N}\big(\boldsymbol{\mu}_\theta(\mathbf{z}),\, \text{diag}(\boldsymbol{\sigma}_\theta(\mathbf{z})^2)\big)$, where $\boldsymbol{\mu}_\theta, \boldsymbol{\sigma}_\theta$ are [[neural-networks]] mapping the latent to a Gaussian's centre and width (shared weights $\theta$ across every $z$ — no per-component lookup table).

**Generation** = [[ancestral-sampling]]: sample $\mathbf{z} \sim \mathcal{N}(\mathbf{0},\mathbf{I})$ → push through the networks → sample $\mathbf{x}$ from the resulting Gaussian. Sampling is *never* the hard part of a VAE — it's the same two-line recipe as [[gaussian-mixture-models|GMM]] ancestral sampling, just with a forward pass replacing a table lookup.

## The key subtlety — an infinite mixture of Gaussians

However deep the networks, $p_\theta(X \mid \mathbf{z})$ is *still Gaussian* for each fixed $\mathbf{z}$ — the networks choose *which* bell, not its shape. Flexibility comes from **blending**: the marginal

$$p_\theta(\mathbf{x}) = \int p(\mathbf{z})\,p_\theta(\mathbf{x} \mid \mathbf{z})\,d\mathbf{z}$$

is an **infinite mixture of Gaussians** (one per $\mathbf{z}$) — the exact continuous analogue of the [[gaussian-mixture-models|GMM]] marginal $\sum_k \pi_k \mathcal N(x;\mu_k,\Sigma_k)$, with the sum over $k$ replaced by an integral over $z$, the weight $\pi_k$ replaced by the prior density $p(z)$, and the per-component lookup replaced by the neural maps $\mu_\theta,\sigma_\theta$. The trade: you give up placing arbitrary unrelated Gaussians at each component (components must vary *smoothly* with $z$, since neural nets are continuous), in exchange for uncountably many components from one finite-size network and a smooth, traversable latent space.

Typically $d_z \ll d_x$ (a compression budget for the data's factors of variation), but this isn't required — see [[latent-variable-models]] for the diffusion-model counter-example ($d_z=d_x$).

## Why evaluating $p_\theta(x)$ is hard

The marginal integral has no closed form, scales as $\Theta(N^{d_z})$ under naive quadrature, and naive Monte Carlo (`sample z~p(z), average p_θ(x|z)`) is *unbiased but useless*: for any specific $x$, almost every prior-sampled $z$ gives $p_\theta(x\mid z)\approx 0$, so the estimate is dominated by a handful of rare lucky samples. This "no free lunch" — easy for autoregressive models, hard here — is the entire reason the next layer of machinery exists: see [[elbo]] for the variational fix.

## Training and the ELBO

Fitting a VAE by [[kl-divergence-and-mle|maximum likelihood]] runs straight into the intractable marginal above. The fix is the **Evidence Lower Bound** — see [[elbo]] for the derivation, [[variational-inference]] for how the proposal distribution is chosen and why it must be *amortised*, [[reparameterization-trick]] for how gradients flow through a stochastic sample, and [[vae-autoencoder-perspective]] for the resulting reconstruction-plus-regulariser training objective (and its failure modes, e.g. posterior collapse).

**Forward pointer:** [[diffusion-as-hierarchical-vae|diffusion models are a hierarchical VAE]] with this exact prior/decoder structure repeated across many timesteps, but with the encoder frozen to fixed Gaussian noising rather than learned. [[normalizing-flows|Normalizing flows]] are the limiting case where the stochastic decoder collapses to a deterministic invertible map — the ELBO becomes exact, at the cost of losing compression ($\dim(z)=\dim(x)$).

A **conditional VAE** simply concatenates a condition $y$ into the encoder/decoder inputs — the VAE instance of the general [[conditional-generation]] paradigm ($p(x\mid y)$ with $y$ as a selector).
