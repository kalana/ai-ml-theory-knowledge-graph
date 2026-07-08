---
type: concept
flagged-updated: true
tags: [cs236, vae, generative-models, representation-learning]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[3.2.5-VAE-Autoencoder-Perspective-notes]]"]
---

# VAE as a Regularised Autoencoder

Why the VAE is called an *autoencoder*: an algebraic rewrite of the [[amortized-inference|amortised ELBO]] splits it into a reconstruction term and a regulariser ([[3.2.5-VAE-Autoencoder-Perspective-notes]]):

$$\mathcal L(x;\theta,\phi) = \underbrace{\mathbb E_{z\sim q_\phi(z\mid x)}[\log p_\theta(x\mid z)]}_{\text{reconstruction}} \;-\; \underbrace{\mathrm{KL}\big(q_\phi(z\mid x)\,\|\,p(z)\big)}_{\text{KL-to-prior regulariser}}$$

derived from the ratio-form ELBO by factoring $p_\theta(x,z)=p(z)p_\theta(x\mid z)$ and recognising $\mathbb E_q[\log p(z)/q(z)] = -\mathrm{KL}(q\|p)$.

## Reconstruction term

$\mathbb E_{q_\phi}[\log p_\theta(x\mid z)]$ is the standard autoencoder loss (encode $x\to z$, decode $z\to x$, score the reconstruction) but with a *stochastic* bottleneck. For a fixed-variance Gaussian decoder it reduces exactly to negative MSE; for factorised Bernoulli pixels it's negative binary cross-entropy.

## KL regulariser and why it enables generation

The KL term is closed-form for Gaussian/Gaussian: $\mathrm{KL}(\mathcal N(\mu,\sigma^2)\|\mathcal N(0,1)) = \tfrac12(\sigma^2+\mu^2-1-\log\sigma^2)$ — no Monte Carlo needed, lower training variance than the reconstruction term. Reconstruction alone gives a plain autoencoder (no way to sample new $x$, since no distribution on $z$ was ever specified). The KL term forces every per-point posterior $q_\phi(z\mid x)$ toward the prior $p(z)$, so the *aggregate* encoder output looks roughly prior-shaped — which is exactly what licenses swapping `z = encoder(x)` for `z ~ p(z)` at generation time. Without it, the decoder would never have seen latents from the regions the prior samples from, and generation would produce garbage.

## Two terms in tension

Reconstruction wants $q_\phi(z\mid x)$ **peaked and distinguishable** across different $x$ (a sharp code that uniquely identifies the input). The KL term wants every $q_\phi(z\mid x)$ to **look like the same prior** (blob-like, indistinguishable). The equilibrium is the latent code's signal-to-noise ratio. **β-VAE** (Higgins et al. 2017) makes this explicit by scaling the KL term: $\mathcal L_\beta = \text{recon} - \beta\cdot\mathrm{KL}$; $\beta>1$ favours disentangled/compressed codes at the cost of blurrier reconstruction, $\beta<1$ favours fidelity at the cost of prior-matching (and hence generation quality).

## Posterior collapse

A failure mode where the encoder produces $q_\phi(z\mid x)\approx p(z)$ for every $x$ — KL drops to zero, $z$ is ignored entirely, and the decoder alone has to model $p_{\text{data}}(x)$. This is a *global optimum* whenever the decoder is expressive enough to model the data without conditioning on $z$ (e.g. a fully autoregressive PixelCNN decoder). Mitigations: use a weaker decoder (forces reliance on $z$), KL annealing (ramp $\beta$ from 0), free bits (don't penalise KL below a per-dimension threshold), or an aggregate-posterior objective like InfoVAE.

## The Alice/Bob compression reading

Alice (encoder) compresses an image into a small code $z$; Bob (decoder) reconstructs from it. Reconstruction measures Bob's fidelity; the KL term is the *rate* — the extra bits Alice's codes cost beyond a shared prior codebook. A small KL means Bob can fabricate plausible codes himself by sampling the prior — exactly VAE generation. This recasts the ELBO as a **rate-distortion** trade-off (Alemi et al. 2018), the frame in which blurry-sample and posterior-collapse pathologies are easiest to reason about.

## Comparison to the classical autoencoder

| VAE | Classical Autoencoder |
|---|---|
| Stochastic encoder $q_\phi(z\mid x)$ | Deterministic $\mathrm{enc}(x)$ |
| Reconstruction + KL-to-prior | Reconstruction only |
| Generates new $x$: yes (sample prior) | Generates new $x$: no |

Related: [[amortized-inference]], [[elbo]], [[variational-autoencoders]], [[reparameterization-trick]], [[math-notation-and-foundations]] (the $\theta$-decoder / $\phi$-encoder naming convention used throughout).
