---
type: concept
flagged-updated: true
tags: [cs236, diffusion, variational-autoencoders, score-matching]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[9.1.1-Diffusion-Models-as-Score-Based-Models-and-Hierarchical-VAEs-notes]]"]
---

# Diffusion Models as Hierarchical VAEs (DDPM)

The deep unification: a diffusion model is *literally* a [[variational-autoencoders|VAE]] — a hierarchical one, with a **fixed, learnable-parameter-free encoder**, whose ELBO collapses exactly into [[denoising-score-matching]] ([[9.1.1-Diffusion-Models-as-Score-Based-Models-and-Hierarchical-VAEs-notes]]).

## The fixed encoder (forward process)

$$q(x_t\mid x_{t-1}) = \mathcal N(x_t;\sqrt{1-\beta_t}\,x_{t-1},\ \beta_t I).$$

A Markov chain adding Gaussian noise on a pre-set schedule $\beta_t$ — zero learnable parameters. (A VAE encoder normally *learns* to compress data into a latent; here the "encoder" is just "add noise, step by step" — the latents are progressively noisier copies of the image.) Because Gaussians compose — adding a small Gaussian noise $t$ times equals adding one bigger Gaussian noise once — there's a **closed-form shortcut** to jump straight from clean data to any noise level:

$$q(x_t\mid x_0) = \mathcal N(x_t;\sqrt{\bar\alpha_t}\,x_0,\ (1-\bar\alpha_t)I), \qquad \bar\alpha_t=\textstyle\prod_{s\le t}(1-\beta_s).$$

As $\bar\alpha_T\to 0$ the endpoint forgets $x_0$ entirely: $q(x_T\mid x_0)\to\mathcal N(0,I)$, a known prior — exactly the noised-training-data recipe from [[denoising-score-matching]].

## The learned decoder (reverse process)

The true reverse kernel $q(x_{t-1}\mid x_t)$ is unknown, so — the standard VAE move — approximate it with a learned Gaussian $p_\theta(x_{t-1}\mid x_t)=\mathcal N(x_{t-1};\mu_\theta(x_t,t),\Sigma_t)$. Chained with the prior $\pi(x_T)$, this defines the generative model; ancestral sampling draws $x_T$ then steps down to $x_0$ — a VAE decoder run $T$ times.

## The ELBO collapses to denoising score matching

Parameterising $\mu_\theta$ via a noise-prediction network $\epsilon_\theta(x_t,t)$ (predict the noise added to make $x_t$), the ELBO simplifies to

$$\mathbb E_{t,x_0,\epsilon}\big[\lambda_t\|\epsilon-\epsilon_\theta(\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon,\ t)\|^2\big],$$

**exactly** the DSM loss (score $= -\epsilon/\sqrt{1-\bar\alpha_t}$). So the "VAE decoder" is secretly a [[score-based-models|score model]], and:

- **DDPM view:** fixed-encoder hierarchical VAE, ELBO training, ancestral sampling.
- **Score view:** [[noise-conditional-score-networks|noise-conditional score network]], DSM training, annealed Langevin sampling.

Same loss (up to per-step weights $\lambda_t$), same network, near-identical sampler — DDPM's step is one Langevin step with particular scalings.

## Why the encoder is fixed, and why $\lambda_t=1$ is a lie (a useful one)

Fixing the encoder to Gaussian noising is *what buys the closed-form jump* — a learned encoder would forbid it, making training intractable, and empirically produces blurrier samples (classic VAE failure). Separately, the true ELBO weights each timestep by a specific $\lambda_t$; practice sets **all $\lambda_t=1$** (DDPM's "simple loss"), which is *not* the exact bound — it trades likelihood for sample quality (learning the schedule/weights instead gives better likelihoods but blurrier images).

## Why 1000 tiny steps, not one big jump

Each "remove a little noise" subproblem is easy to learn (a slightly noisy photo strongly hints at the clean one); "map pure static to a clean image in one shot" is brutally hard. The multi-step decomposition gives an effectively very deep decoder (a stack of hundreds of VAEs) at generation time while training stays cheap via the closed-form shortcut.

Related: [[variational-autoencoders]], [[denoising-score-matching]], [[noise-conditional-score-networks]], [[diffusion-probability-flow-ode]].
