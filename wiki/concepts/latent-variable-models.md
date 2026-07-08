---
type: concept
flagged-updated: true
tags: [latent-variables, generative-models, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]", "[[3.1.1-Mixture-of-Models-notes]]"]
---

# Latent Variable Models

Model observed data $X$ as caused by an unobserved (**latent**) variable $Z$ — a two-node [[bayesian-networks|Bayesian network]] $Z \to X$ ([[cs236-lecture-01]], §1.1.4):

$$p(z, x) = p(z)\,p(x \mid z)$$

Nature first picks a hidden cause $z$, then draws $x$ from a distribution shaped by it. The observed distribution is the **marginal** over the hidden variable:

$$p(x) = \sum_z p(z)\,p(x \mid z) \quad \text{or} \quad \int p(z)\,p(x \mid z)\,dz$$

**Why this is powerful:** a tiny latent variable makes the marginal far more expressive than any single component. A hidden coin flip blending two Gaussians produces a two-humped density no single Gaussian can make ([[gaussian-mixture-models]]). A continuous latent ($Z \sim \text{Uniform}$, $X \mid z \sim \mathcal{N}(z, \sigma^2)$) blends infinitely many bells into a smeared density.

## The ladder of expressiveness

| Latent | Conditional | Model |
|---|---|---|
| Bernoulli/categorical | fixed Gaussians per component | [[gaussian-mixture-models|GMM]] |
| Continuous Gaussian | Gaussian with **neural-network** mean/variance | [[variational-autoencoders|VAE]] |

Generation is [[ancestral-sampling]] down the two-node graph: sample $z$, then $x \mid z$ — identical machinery to discrete BNs, per [[continuous-random-variables]].

## Three sub-tasks, three difficulties

Every LVM carries three questions, of sharply different difficulty ([[3.1.1-Mixture-of-Models-notes]]): **sample** $x$ (easy — the two-step recipe above), **evaluate** $p_\theta(x)$ (hard in general — the marginalisation integral), **infer** $z$ given $x$ (often hard — the posterior $p_\theta(z\mid x)$ needs $p_\theta(x)$ in its Bayes'-rule denominator). The rest of the course is engineering around the second and third.

**The catch:** density evaluation requires marginalising out $z$. For a GMM this is a small sum (closed form); for a deep LVM like the VAE the integral $\int p(z)\,p_\theta(x\mid z)\,dz$ has no closed form, suffers the curse of dimensionality under quadrature, and even naive importance-sampling Monte Carlo has catastrophic variance (almost all sampled $z$'s give $p_\theta(x\mid z)\approx 0$). This is the "no free lunch" that motivates [[elbo|variational inference and the ELBO]].

## Deep vs. shallow LVMs

A **deep LVM** replaces a discrete/tabular latent with a continuous $z\sim\mathcal N(0,I)$ and neural networks $\mu_\theta(z), \Sigma_\theta(z)$ mapping it to a conditional Gaussian — see [[variational-autoencoders]]. Note $d_z \ll d_x$ is a convention, not a definitional requirement: **diffusion models** are LVMs with $d_z = d_x$ (see [[diffusion-as-hierarchical-vae]]), and **normalising flows** replace the stochastic conditional with a deterministic bijection (Module 4).
