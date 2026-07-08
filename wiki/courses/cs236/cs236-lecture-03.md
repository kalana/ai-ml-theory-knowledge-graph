---
type: lecture
status: to-read
tags: [cs236, latent-variable-models, vae, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[3.1.1-Mixture-of-Models-notes]]", "[[3.2.1-VAEs-notes]]", "[[3.2.2-Variational-Inference-and-Learning-notes]]", "[[3.2.3-Variational-Inference-with-Evidence-Lower-Bound-ELBO-notes]]", "[[3.2.4-Reparameterization-and-Amortized-Inference-notes]]", "[[3.2.5-VAE-Autoencoder-Perspective-notes]]"]
---

# CS236 Lecture 3 — Latent Variable Models & the Variational Autoencoder

Covers Module 3, the doorway out of autoregressive land. **3.1** introduces latent variable models and the mixture of Gaussians. **3.2** builds the full VAE pipeline end to end: generative model, the marginal-likelihood problem, the ELBO, variational inference, reparameterisation and amortisation, and finally the autoencoder reading of the training objective.

## 3.1.1 — Mixture of Models

Autoregressive models ([[autoregressive-models]]) are excellent at density evaluation but give no interpretable features. [[latent-variable-models|Latent variable models]] posit a hidden cause $z$ behind the data; the simplest instance, [[gaussian-mixture-models|mixture of Gaussians]], is a discrete cluster label picking one of $K$ Gaussians — fully solvable in closed form (sampling, density, posterior/responsibility), and the shallow stepping stone to the deep LVM in 3.2.

## 3.2.1 — VAEs

The [[variational-autoencoders|VAE]] generative model: replace MoG's discrete lookup table with a continuous $z\sim\mathcal N(0,I)$ and two neural networks $\mu_\theta(z), \Sigma_\theta(z)$ — "a mixture of an infinite number of Gaussians." Sampling stays trivial; evaluating $p_\theta(x)=\int p(z)p_\theta(x\mid z)\,dz$ becomes intractable, the cliffhanger the rest of the module resolves.

## 3.2.2 — Variational Inference and Learning

Maximum likelihood on a latent-variable model needs $\log p_\theta(x)$, which is an intractable integral. Naive Monte Carlo and importance sampling both stumble (bias or variance); applying Jensen's inequality to the importance-sampling identity yields the [[elbo|Evidence Lower Bound]] — a tractable lower bound whose gap to the true log-likelihood is exactly $\mathrm{KL}(q\|p_\theta(z\mid x))$, zero only when $q$ is the true posterior.

## 3.2.3 — Variational Inference with ELBO

Turn "pick a good $q$" into optimisation: restrict $q$ to a parametric family $q_\phi$ and do [[variational-inference|gradient ascent]] on $\phi$ to minimise $\mathrm{KL}(q_\phi\|p_\theta(z\mid x))$. The un-amortised version needs one $\phi^{(m)}$ per data point — correct, but does not scale to real datasets.

## 3.2.4 — Reparameterisation and Amortised Inference

Two fixes complete the picture. The [[reparameterization-trick|reparameterisation trick]] rewrites $z=g_\phi(\varepsilon)$ so $\nabla_\phi$ can pass through autograd. [[amortized-inference|Amortised inference]] replaces the per-point $\phi^{(m)}$ table with a single shared encoder network $f_\phi(x)$. Together they give the 30-line VAE training loop every tutorial implements.

## 3.2.5 — VAE Autoencoder Perspective

An algebraic rewrite splits the ELBO into reconstruction ($\mathbb E_{q_\phi}[\log p_\theta(x\mid z)]$) minus a KL-to-prior regulariser — see [[vae-autoencoder-perspective]]. This is why it's called an *autoencoder*, why the KL term is what licenses generation from the prior, and the origin of failure modes like posterior collapse and the β-VAE knob.

## Where this leads

Module 3 is the complete LVM/VAE story: latent variables → intractable marginal → ELBO → variational inference → reparameterisation/amortisation → autoencoder reading. The next module (Flow Models) takes the opposite approach — a bijective encoder/decoder with exact, tractable likelihoods and no ELBO at all. Diffusion models (Module 8+) are read as a hierarchical VAE with this exact prior/decoder structure repeated across timesteps but with a frozen (non-learned) encoder — see [[diffusion-as-hierarchical-vae]].
