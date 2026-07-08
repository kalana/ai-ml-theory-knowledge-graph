---
type: concept
flagged-updated: true
tags: [cs236, variational-inference, generative-models, foundations]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[3.2.2-Variational-Inference-and-Learning-notes]]", "[[3.2.3-Variational-Inference-with-Evidence-Lower-Bound-ELBO-notes]]"]
---

# Evidence Lower Bound (ELBO)

The tractable surrogate that makes maximum likelihood possible for a [[latent-variable-models|latent variable model]] when the marginal $\log p_\theta(x) = \log\int p(z)\,p_\theta(x\mid z)\,dz$ is intractable ([[3.2.2-Variational-Inference-and-Learning-notes]]).

## Derivation 1 — importance sampling + Jensen

Rewrite the marginal via a change of measure to any proposal $q(z)$ (with $q(z)>0$ wherever $p_\theta(x,z)>0$):

$$p_\theta(x) = \mathbb E_{z\sim q}\!\left[\frac{p_\theta(x,z)}{q(z)}\right]$$

— exact and unbiased for any $q$. Applying $\log$ and Jensen's inequality (concave $\log$, so $\log\mathbb E[Y]\ge\mathbb E[\log Y]$) gives:

$$\boxed{\mathcal L(x;\theta,q) := \mathbb E_{z\sim q}\!\left[\log\frac{p_\theta(x,z)}{q(z)}\right] \le \log p_\theta(x)}$$

Jensen in words: for a concave function like $\log$, the log of an average is always ≥ the average of the logs — so swapping them (which makes everything computable) yields a guaranteed *underestimate* of the true log-likelihood. Underestimates are safe to maximise: pushing the floor up pushes the true value up with it. The bound holds for **any** $q$ ("any way of guessing which hidden causes explain $x$"); a bad $q$ gives a loose bound, a good one a tight one. Crucially it's tractable: sample $z\sim q$, evaluate $\log p_\theta(x,z) = \log p(z)+\log p_\theta(x\mid z)$ (closed form) and $\log q(z)$ (we chose $q$), subtract, backpropagate — no integral.

## Derivation 2 — the entropy form

Splitting the log-ratio: $\mathcal L(x;\theta,q) = \mathbb E_q[\log p_\theta(x,z)] + H(q)$, where $H(q)=-\mathbb E_q[\log q(z)]$ is the entropy of the proposal ([[monte-carlo-estimation|entropy recap]]). The first term rewards $q$ for placing mass on $z$'s that explain $x$ well; the second rewards $q$ for staying spread out rather than collapsing to a point.

## The tightness result — the gap is a KL divergence

Adding and subtracting $\log p_\theta(x)$ and using Bayes' rule $p_\theta(z\mid x)=p_\theta(x,z)/p_\theta(x)$:

$$\log p_\theta(x) - \mathcal L(x;\theta,q) = \mathrm{KL}\big(q(z)\,\|\,p_\theta(z\mid x)\big)$$

Since [[kl-divergence-and-mle|KL]] $\ge 0$ with equality iff the arguments match, **the bound is exact iff $q$ is the model's true posterior** $p_\theta(z\mid x)$ — "the best way to guess the latents is the posterior." This also shows maximising the ELBO over $q$ (fixed $\theta$) is equivalent to minimising $\mathrm{KL}(q\|p_\theta(z\mid x))$ — see [[variational-inference]] for turning this into a training algorithm.

## Why no easy upper bound

A lower bound is easy: every sampled $z$ is *evidence found* — proof there's at least this much probability mass. An upper bound needs to certify that no unseen $z$ contributes more — like proving a lake contains no fish by catching a few; sampling can never rule out what it hasn't visited. Upper bounds exist (CUBO, $\chi^2$-divergence bounds) but are high-variance and rarely used; the asymmetry is why the entire toolkit is lower-bound-based.

## Connection to EM

**Expectation-Maximisation** is exactly this framework when the true posterior is tractable: E-step sets $q=p_\theta(z\mid x)$ exactly (closing the gap), M-step maximises the now-tight ELBO in $\theta$. Works for [[gaussian-mixture-models|GMM]] (closed-form posterior/responsibility); fails for deep LVMs like the [[variational-autoencoders|VAE]], whose posterior is itself intractable — motivating [[variational-inference]].

## Where this recurs

The ELBO predates the VAE by decades (statistical-physics free energy, 1990s variational-inference literature). It underlies diffusion model training objectives (a reparameterised ELBO over a hierarchical latent), normalising-flow posterior approximations, and reinforcement-learning-as-inference.

Related: [[kl-divergence-and-mle]], [[monte-carlo-estimation]], [[latent-variable-models]], [[variational-inference]], [[variational-autoencoders]]. The discrete-diffusion training loss (denoising score entropy) is, after reweighting, exactly this ELBO with a CTMC encoder/decoder pair — see [[discrete-diffusion-likelihood-bound]].
