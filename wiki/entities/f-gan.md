---
type: entity
flagged-updated: true
tags: [cs236, gans, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[5.2.2-f-GAN-Towards-Variational-Divergence-Minimization-notes]]"]
---

# f-GAN

Breaks through the [[f-divergences]] obstruction (the uncomputable density ratio $p_{\text{data}}/p_\theta$) using the **Fenchel conjugate**, turning "any $f$-divergence" into a trainable GAN ([[5.2.2-f-GAN-Towards-Variational-Divergence-Minimization-notes]]).

## The Fenchel conjugate trick

Every convex $f$ equals the upper envelope of its own tangent lines (its biconjugate $f^{**}=f$) — picture a convex bowl exactly traced out by the family of straight lines touching it from below. Substituting "the curve = a maximisation over lines" into $D_f$ pulls the density ratio *outside* the nonlinear $f$ into a **linear** position — and a linear-in-ratio expectation is harmless: $\mathbb E_q[t(x)\,p/q] = \mathbb E_p[t(x)]$, the unknown densities cancel into a plain average over real samples:

$$D_f(p\|q) = \mathbb E_{x\sim q}\left[\sup_t\left(\frac{p(x)}{q(x)}t - f^*(t)\right)\right]$$

Linearity is what lets the $q$-weight cancel the $1/q$: replacing the per-point optimal slope with a single learned function $T$ (amortising the optimisation, exactly like the VAE encoder amortises per-point posteriors) gives the variational lower bound

$$D_f(p\|q) \ge \sup_T \Big(\mathbb E_{x\sim p}[T(x)] - \mathbb E_{x\sim q}[f^*(T(x))]\Big)$$

both terms now plain sample-estimable expectations — the density ratio has vanished entirely.

## The f-GAN objective

$$\min_\theta \max_\phi \Big(\mathbb E_{x\sim p_{\text{data}}}[T_\phi(x)] - \mathbb E_{x\sim p_\theta}[f^*(T_\phi(x))]\Big)$$

$T_\phi$ (called a **critic** rather than discriminator — it outputs a raw score, not a $[0,1]$ probability) tightens the bound; the generator pushes it down. Choosing the $f$ that yields JSD recovers the original [[generative-adversarial-networks|GAN]] loss up to scale and shift — the f-GAN is the genuine generalisation it claims to be. Different divergences are a one-line change: swap $f^*$ (e.g. $f^*(t)=e^{t-1}$ for KL).

## The honest caveat

Because $T$ ranges over a finite network family (not all functions), the bound is generally *loose* — exact only with an optimal, infinitely flexible critic. So the f-GAN only **approximately** minimises the chosen divergence; minimising a lower bound is not guaranteed to minimise the true quantity.

## What choosing $f$ buys you

Empirically, the KL choice yields better held-out likelihood (approximately minimising the compression objective); other $f$'s trade that for better perceptual sample quality — the [[likelihood-vs-sample-quality]] trade-off, now a tunable knob via $f$.

Related: [[f-divergences]], [[generative-adversarial-networks]], [[elbo]], [[wasserstein-gan]].
