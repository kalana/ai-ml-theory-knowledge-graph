---
type: concept
flagged-updated: true
tags: [cs236, variational-inference, generative-models, gradient-estimation]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[3.2.4-Reparameterization-and-Amortized-Inference-notes]]"]
---

# Reparameterisation Trick

Solves the gradient problem left over from [[variational-inference]]: $\nabla_\theta\mathcal L$ is easy (θ only lives in the integrand of the [[elbo|ELBO]]), but $\nabla_\phi\mathcal L$ is hard, because $\phi$ lives **both** in the integrand ($\log q_\phi(z)$) and in the sampling measure $q_\phi$ itself — so the standard "gradient of expectation = expectation of gradient" swap fails ([[3.2.4-Reparameterization-and-Amortized-Inference-notes]]). The intuitive obstacle: you can't backprop through a dice roll — the sampling step severs the differentiable path from the knobs $\phi$ to the loss.

## The fix

If $z\sim q_\phi$ can be written as a deterministic transform of noise from a **fixed** distribution, $z = g_\phi(\varepsilon)$, $\varepsilon\sim p(\varepsilon)$, then by change of variables:

$$\mathbb E_{z\sim q_\phi}[r(z)] = \mathbb E_{\varepsilon\sim p(\varepsilon)}[r(g_\phi(\varepsilon))]$$

Now the measure ($p(\varepsilon)$) is fixed and $\phi$-free, so the gradient slips inside:

$$\nabla_\phi\,\mathbb E_{z\sim q_\phi}[r(z)] = \mathbb E_{\varepsilon\sim p(\varepsilon)}[\nabla_\phi\, r(g_\phi(\varepsilon))]$$

The single-sample Monte Carlo estimator of this is unbiased and low-variance — autograd handles the rest via the chain rule. In words: instead of letting the knobs control *the dice*, roll fixed dice first and let the knobs control *what you do with the roll* — randomness becomes a plain input, and the knobs-to-output path is ordinary differentiable arithmetic.

## Gaussian special case

For $q_\phi(z)=\mathcal N(\mu_\phi,\Sigma_\phi)$: $g_\phi(\varepsilon) = \mu_\phi + \sigma_\phi\odot\varepsilon$ (diagonal) or $\mu_\phi + L_\phi\varepsilon$ (full covariance, Cholesky factor), $\varepsilon\sim\mathcal N(0,I)$ — a shift-and-rescale, trivially differentiable in $\phi$.

## Alternative: REINFORCE

The **score-function estimator** $\nabla_\phi\mathbb E_{q_\phi}[f(z)] = \mathbb E_{q_\phi}[f(z)\cdot\nabla_\phi\log q_\phi(z)]$ works for *any* $q_\phi$ but has much higher variance than reparameterisation. Reparameterisation is preferred whenever available.

## Why it fails for discrete latents

A discrete sample as a function of continuous noise requires a step function (e.g. "$z=1$ if $\varepsilon<\phi$ else 0") — discontinuous, zero gradient almost everywhere. Workarounds: REINFORCE (general but high-variance), Gumbel-softmax / Concrete relaxation (continuous proxy, anneal to discrete), or the straight-through estimator (biased but often works in practice). None needed for the vanilla Gaussian-latent [[variational-autoencoders|VAE]]; essential for VQ-VAE and discrete diffusion.

## Where it recurs

The same "pull randomness out of the parameter-dependent measure, push it into a fixed-noise deterministic function" move appears in normalising flows (Module 4, the multi-step version), the forward/reverse processes of diffusion models (Module 10), and dropout-as-Bayesian-inference.

Related: [[elbo]], [[variational-inference]], [[amortized-inference]], [[monte-carlo-estimation]].
