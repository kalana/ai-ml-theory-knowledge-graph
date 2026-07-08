---
type: entity
flagged-updated: true
tags: [cs236, gans, generative-models, optimal-transport]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[5.2.3-Wasserstein-GAN-WGAN-notes]]"]
---

# Wasserstein GAN (WGAN)

Fixes a shared weakness of every [[f-divergences|f-divergence]]-based GAN: on **disjoint support** (the generator's samples occupy a different region than real data — the normal state early in training), f-divergences are blind to *how far apart* the distributions are. KL is $+\infty$ regardless of the gap size; JSD is a flat constant. Zero gradient, no learning signal ([[5.2.3-Wasserstein-GAN-WGAN-notes]]).

## The fix: measure transport cost, not overlap

The **Wasserstein / Earth-Mover distance** is the minimum cost of reshaping one probability "pile" into another, cost = mass moved × distance moved:

$$W(p,q) = \inf_{\gamma\in\Pi(p,q)} \mathbb E_{(x,y)\sim\gamma}[|x-y|]$$

where $\Pi(p,q)$ is the set of joint distributions ("transport plans" — schedules saying which bit of pile $p$ goes to which spot of pile $q$) with marginals $p$ and $q$; the $\inf$ picks the laziest possible schedule. Unlike KL/JSD, $W$ varies *smoothly* with the gap between disjoint distributions — for two spikes at $0$ and $\theta$, $W=|\theta|$, giving gradient $\mathrm{sign}(\theta)$ everywhere, versus KL/JSD's flat zero-gradient plateau.

## The dual: Kantorovich–Rubinstein

The primal needs the true densities (unavailable for $p_{\text{data}}$); the dual rewrites it as a sample-only maximisation over **1-Lipschitz** critics:

$$W(p,q) = \sup_{\|f\|_L\le 1} \Big(\mathbb E_{x\sim p}[f(x)] - \mathbb E_{x\sim q}[f(x)]\Big)$$

Same GAN skeleton as [[f-gan|f-GAN]]'s $(\star)$ — a difference of two expectations — but the leash on the critic is a **Lipschitz constraint** (slope $\le 1$, no cliffs) instead of an $f^*$ penalty. The Lipschitz cap is what keeps the supremum finite: without it, the critic could spike to $+\infty$ at any point of disagreement.

## Enforcing the constraint

You can't literally optimise over all 1-Lipschitz functions, so two practical approximations exist: **weight clipping** (clamp weights into $[-c,c]$ after each update — crude, sensitive to $c$) and **gradient penalty** (WGAN-GP: penalise $(\|\nabla_x f_\phi(x)\|-1)^2$ at interpolated points — the practical default). Unlike the f-GAN, this gives **no guaranteed bound** on the true $W$; the payoff is purely empirical — WGAN trains far more stably and largely avoids vanishing-gradient/mode-collapse pathologies.

## The unifying view

Every adversarial divergence is "a witness function separating real from fake, restricted somehow" — restrict with cross-entropy/sigmoid → JSD ([[generative-adversarial-networks|vanilla GAN]]); restrict with an $f^*$ penalty → any f-divergence ([[f-gan]]); restrict to 1-Lipschitz → Wasserstein distance (WGAN). Same skeleton, different leash, different geometry.

Related: [[f-gan]], [[f-divergences]], [[generative-adversarial-networks]], [[likelihood-vs-sample-quality]].
