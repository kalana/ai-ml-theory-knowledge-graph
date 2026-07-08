---
type: lecture
status: to-read
tags: [cs236, latent-variable-models, vae, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[3.1.1-Mixture-of-Models-notes]]", "[[3.2.1-VAEs-notes]]", "[[3.2.2-Variational-Inference-and-Learning-notes]]", "[[3.2.3-Variational-Inference-with-Evidence-Lower-Bound-ELBO-notes]]", "[[3.2.4-Reparameterization-and-Amortized-Inference-notes]]", "[[3.2.5-VAE-Autoencoder-Perspective-notes]]"]
---

# CS236 Lecture 3 — Latent Variable Models & the Variational Autoencoder

Covers Module 3, the doorway out of autoregressive land. **3.1** introduces latent variable models and the mixture of Gaussians. **3.2** builds the full VAE pipeline end to end: generative model, the marginal-likelihood problem, the ELBO, variational inference, reparameterisation and amortisation, and finally the autoencoder reading of the training objective.

## 3.1.1 — Mixture of Models

Autoregressive models ([[autoregressive-models]]) are excellent at density evaluation but give no interpretable features — no compact "summary" of an input. [[latent-variable-models|Latent variable models]] posit a hidden cause $z$ behind each data point (which digit, what lighting, whose face) that you never observe but that would explain the data if you did. The simplest instance, [[gaussian-mixture-models|mixture of Gaussians]], makes $z$ a discrete cluster label picking one of $K$ Gaussians — like heights coming from a hidden male/female label, each a simple bell curve, together a two-humped marginal. Fully solvable in closed form (sampling, density, posterior/responsibility — "given this height, probably female"), and the shallow stepping stone to the deep LVM in 3.2.

## 3.2.1 — VAEs

The [[variational-autoencoders|VAE]] generative model: replace MoG's discrete lookup table with a continuous $z\sim\mathcal N(0,I)$ and two neural networks $\mu_\theta(z), \Sigma_\theta(z)$ that read the latent and place a Gaussian around it — "a mixture of infinitely many Gaussians," one per point of latent space. Sampling stays trivial (draw $z$, run the decoder, add noise); but evaluating $p_\theta(x)=\int p(z)p_\theta(x\mid z)\,dz$ now means asking "*averaged over every possible hidden cause*, how likely is this image?" — an integral over all of latent space with a neural net inside, hence intractable. That's the cliffhanger the rest of the module resolves.

## 3.2.2 — Variational Inference and Learning

Maximum likelihood needs the intractable $\log p_\theta(x)$. Naive Monte Carlo (sample random $z$'s from the prior, average) fails in practice: almost no randomly drawn $z$ explains any particular $x$ (most hidden causes produce *some other* image), so the average is dominated by rare lucky draws — astronomical variance. Importance sampling ("sample $z$'s from a smarter distribution $q$ that favours plausible causes, and reweight") helps but leaves a biased log-estimate. The fix: apply **Jensen's inequality** — for a concave function like $\log$, the log of an average is always ≥ the average of the logs, so swapping them yields a guaranteed *underestimate*. That underestimate is the [[elbo|Evidence Lower Bound]]: a tractable quantity provably ≤ the true log-likelihood, so pushing it up pushes the truth up too. Its gap to the truth is exactly $\mathrm{KL}(q\|p_\theta(z\mid x))$ — the bound is tight precisely when your guessing distribution $q$ equals the true posterior "which $z$'s explain this $x$."

## 3.2.3 — Variational Inference with ELBO

Turn "pick a good $q$" into optimisation: restrict $q$ to a parametric family $q_\phi$ (say, a Gaussian with adjustable centre and width) and do [[variational-inference|gradient ascent]] on $\phi$ — nudging the knobs until $q_\phi$ best matches the true posterior, i.e. the ELBO is tightest. "Variational" is the historical word for optimising over functions/distributions rather than numbers. The un-amortised version needs a separate $\phi^{(m)}$ fitted per data point — a bespoke posterior-guess for every training image — correct, but hopeless at dataset scale.

## 3.2.4 — Reparameterisation and Amortised Inference

Two fixes complete the picture. The [[reparameterization-trick|reparameterisation trick]] solves "you can't backprop through a random draw": instead of sampling $z$ directly from $q_\phi$ (a dice roll blocks the gradient), sample fixed noise $\varepsilon\sim\mathcal N(0,I)$ and compute $z = \mu_\phi + \sigma_\phi\varepsilon$ — the randomness now enters as a plain *input*, and the path from $\phi$ to $z$ is ordinary differentiable arithmetic autograd can traverse. [[amortized-inference|Amortised inference]] replaces the per-point $\phi^{(m)}$ table with a single shared **encoder** network $f_\phi(x)$ that *predicts* good posterior parameters for any $x$ in one pass — pay the inference cost once, in the network's weights, instead of re-solving per data point (hence "amortised"). Together they give the 30-line VAE training loop every tutorial implements.

## 3.2.5 — VAE Autoencoder Perspective

An algebraic rewrite splits the ELBO into **reconstruction** ($\mathbb E_{q_\phi}[\log p_\theta(x\mid z)]$ — encode an image, decode it, reward faithful recovery) **minus a KL-to-prior regulariser** (keep the encoder's codes looking like the $\mathcal N(0,I)$ the generator will sample from) — see [[vae-autoencoder-perspective]]. This is why it's called an *autoencoder*; the KL term is what licenses generation (at sampling time you draw $z$ from the prior, so training must keep codes there — without it, codes drift to a private region the prior never visits and samples are garbage); and it's the origin of failure modes like posterior collapse (the KL term wins outright: codes carry no information) and the β-VAE knob (scale the KL term up/down to trade reconstruction quality against latent regularity).

## Where this leads

Module 3 is the complete LVM/VAE story: latent variables → intractable marginal → ELBO → variational inference → reparameterisation/amortisation → autoencoder reading. The next module (Flow Models) takes the opposite approach — a bijective encoder/decoder with exact, tractable likelihoods and no ELBO at all. Diffusion models (Module 8+) are read as a hierarchical VAE with this exact prior/decoder structure repeated across timesteps but with a frozen (non-learned) encoder — see [[diffusion-as-hierarchical-vae]].
