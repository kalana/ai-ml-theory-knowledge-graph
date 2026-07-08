---
type: concept
flagged-updated: true
tags: [cs236, variational-inference, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[3.2.4-Reparameterization-and-Amortized-Inference-notes]]"]
---

# Amortised Inference

The fix for [[variational-inference]]'s scalability wall: replace the per-data-point lookup table $m\mapsto\phi^{(m)}$ with a single neural network $f_\lambda:\mathcal X\to\Phi$ (the **encoder**), whose weights $\lambda$ are shared across the entire dataset ([[3.2.4-Reparameterization-and-Amortized-Inference-notes]]).

## The construction

$$q_\phi(z\mid x) = q\big(z;\,f_\phi(x)\big) = \mathcal N\big(z;\,\mu_\phi(x),\,\mathrm{diag}(\sigma_\phi^2(x))\big)$$

(Standard notational overload: $\phi$ now denotes *encoder weights*, not per-point variational parameters.) Inference on any $x$ — training or test — is one forward pass, not an optimisation. "Amortised" in the accounting sense: pay the inference cost once, up front, in the encoder's weights, instead of re-solving an optimisation for every data point forever after.

## The full VAE training algorithm

Combining [[reparameterization-trick|reparameterisation]] with amortisation gives the training loop every VAE tutorial implements: for each $x$ in a mini-batch, forward through the encoder to get $(\mu_\phi,\sigma_\phi)$, draw $\varepsilon\sim\mathcal N(0,I)$, form $z=\mu_\phi+\sigma_\phi\odot\varepsilon$, forward through the decoder, compute the single-sample [[elbo|ELBO]] $\log p(z)+\log p_\theta(x\mid z)-\log q_\phi(z\mid x)$, and take one joint gradient step on $(\theta,\phi)$. No inner loop, no per-point table, no closed-form E-step.

## The amortisation gap

$$\underbrace{\log p_\theta(x)-\mathcal L^\star(x;\theta)}_{\text{approximation gap}} + \underbrace{\mathcal L^\star(x;\theta)-\mathcal L(x;\theta,\phi)}_{\text{amortisation gap}}$$

The approximation gap is what's left even with a perfect per-point optimum (the variational family doesn't contain the true posterior). The amortisation gap is the *extra* cost of using one shared encoder instead of optimising every point separately (Cremer, Li & Duvenaud 2018). Amortised bounds are strictly looser than un-amortised ones — worth it for speed, shared parameters, and the regularising effect of forcing $\theta$ to learn posteriors an encoder *can* approximate.

## What survives after training

Sampling new $x$ needs only the decoder ($z\sim p(z)\to x\sim p_\theta(x\mid z)$) — throw the encoder away. Scoring or reconstructing a given $x$ needs the encoder (or a fresh optimisation at test time, "iterative amortised inference," to close the gap further).

Related: [[reparameterization-trick]], [[variational-inference]], [[elbo]], [[vae-autoencoder-perspective]].
