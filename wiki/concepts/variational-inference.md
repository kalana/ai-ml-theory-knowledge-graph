---
type: concept
flagged-updated: true
tags: [cs236, variational-inference, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[3.2.3-Variational-Inference-with-Evidence-Lower-Bound-ELBO-notes]]"]
---

# Variational Inference

Turns "pick a good proposal $q$ for the [[elbo|ELBO]]" into an optimisation problem: restrict $q$ to a **parametric family** $\{q_\phi(z):\phi\in\Phi\}$ (e.g. all Gaussians, indexed by mean/covariance) and optimise $\phi$ to make $q_\phi$ as close as possible to the true posterior in KL ([[3.2.3-Variational-Inference-with-Evidence-Lower-Bound-ELBO-notes]]).

## Variational inference = KL minimisation

By the ELBO's tightness identity ([[elbo]]), with $\theta, x$ fixed:

$$\arg\max_\phi \mathcal L(x;\theta,q_\phi) \;=\; \arg\min_\phi \mathrm{KL}\big(q_\phi(z)\,\|\,p_\theta(z\mid x)\big)$$

— maximising the bound *is* finding the best-in-family approximation to the intractable posterior. ("Variational" is the historical word for optimising over functions/distributions rather than plain numbers.) If the family doesn't contain the true posterior (e.g. unimodal Gaussian approximating a bimodal posterior), the KL floor is strictly positive — irreducible slack.

## Per-data-point variational parameters

The true posterior $p_\theta(z\mid x)$ depends on $x$, so the best $\phi$ does too. The un-amortised training objective therefore gives **every data point its own $\phi^{(m)}$**, with a single shared generative $\theta$:

$$\arg\max_{\theta,\,\phi^{(1)},\dots,\phi^{(M)}} \sum_{m=1}^M \mathcal L(x^{(m)};\theta,\phi^{(m)})$$

A missing-top-half-of-an-image thought experiment makes this concrete: the best completion (posterior) for a "9"-shaped bottom half is totally different from that of a "1"-shaped one, so no single shared $\phi$ can approximate both posteriors well.

## The two-curve picture

Fix $x$; plot $\theta\mapsto\log p_\theta(x)$ (the true curve) alongside $\theta\mapsto\mathcal L(x;\theta,\phi)$ for each fixed $\phi$ (always below, touching where $q_\phi$ equals the posterior). Joint optimisation over $(\theta,\phi)$ climbs the chosen coloured curve while swapping to higher ones — the bound is always a floor ($\log p_\theta(x)\ge\mathcal L$ at every step), but intermediate ELBO improvements are **not** guaranteed to track true log-likelihood improvements (only guaranteed at convergence, empirically).

## Coordinate ascent and the EM connection

**Strict EM** alternates: E-step sets $q=p_\theta(z\mid x)$ exactly (only possible when the posterior is tractable, e.g. [[gaussian-mixture-models|GMM]]); M-step maximises $\theta$ with $q$ fixed — monotonically improves $\log p_\theta(x)$. For deep LVMs the posterior is intractable, so variational inference substitutes gradient ascent on $\phi$ within a family, and in practice does **joint** gradient ascent on $(\theta,\phi)$ per mini-batch rather than alternating to convergence — losing EM's monotonicity guarantee but scaling to deep nets.

## The scalability wall

One $\phi^{(m)}$ per training point is a lookup table of size $\Theta(M\cdot|\phi|)$ — wasteful in memory, and every $\theta$-step invalidates every $\phi^{(m)}$ (moving target), and a new test point needs a *fresh optimisation* to get its own $\phi$. This is the cliffhanger that motivates [[amortized-inference|amortised inference]]: replace the lookup table $m\mapsto\phi^{(m)}$ with a single neural network $f_\lambda:x\mapsto\phi$ shared across the whole dataset.

Related: [[elbo]], [[reparameterization-trick]], [[amortized-inference]], [[variational-autoencoders]].
