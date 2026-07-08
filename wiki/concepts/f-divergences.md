---
type: concept
flagged-updated: true
tags: [cs236, gans, information-theory, generative-models]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[5.2.1-Training-with-f-Divergences-notes]]"]
---

# f-Divergences

Generalises the specific JSD result of [[generative-adversarial-networks]] into a whole family: a single template that becomes KL, reverse-KL, JSD, total variation, and Hellinger as you swap one convex function ([[5.2.1-Training-with-f-Divergences-notes]]).

## The template

$$D_f(p\|q) = \mathbb E_{x\sim q}\left[f\left(\frac{p(x)}{q(x)}\right)\right]$$

with $f$ convex, lower-semicontinuous, and $f(1)=0$. In words: at each point ask "how many times more probable does reality make this than the model does?" (the ratio $p/q$; $1$ = perfect agreement), pass that through a convex penalty $f$ that punishes deviation from $1$, and average under the model. The choice of $f$ is a dial for *which kinds of disagreement* get punished hardest — e.g. under-covering real data vs hallucinating things reality never produces.

## Why it's a valid divergence

By Jensen's inequality (convex $f$): $D_f(p\|q) = \mathbb E_q[f(p/q)] \ge f(\mathbb E_q[p/q]) = f(1) = 0$ — the middle equality because $\mathbb E_q[p/q] = \int p = 1$ (the $q$'s cancel). So every valid $f$ gives a divergence that is non-negative and exactly zero when $p=q$ (every ratio is $1$, every penalty $f(1)=0$).

## The catalogue

- **KL**, $f(u)=u\log u$: the leading $u$ re-weights the $q$-average back into a $p$-average, recovering $\mathrm{KL}(p\|q)$ exactly.
- **Reverse KL**, $f(u)=-\log u$: no re-weighting, giving $\mathrm{KL}(q\|p)$.
- **Jensen–Shannon**: a particular $f$ recovers the divergence the vanilla [[generative-adversarial-networks|GAN]] minimises.
- **Total variation** ($f(u)=\tfrac12|u-1|$), **squared Hellinger** ($f(u)=(\sqrt u - 1)^2$), and the $\alpha$-divergence family.

## The obstruction

$D_f(p_{\text{data}}\|p_\theta)$ requires the density ratio $p_{\text{data}}(x)/p_\theta(x)$ at sampled points — and $p_{\text{data}}(x)$ is never available, only samples from it. The objective is well-defined but not directly computable, the same wall KL/MLE hit at the start of the course. This holds regardless of whether $p_\theta$ is likelihood-based; the unknowable side is always $p_{\text{data}}$.

## Where this leads

The [[f-gan|f-GAN]] closes this gap: the optimal GAN discriminator was secretly *estimating a density ratio*, and a **Fenchel conjugate** rewrite turns $D_f$ into a variational lower bound needing only samples — the same "offload the density-ratio estimate onto a classifier" idea behind noise-contrastive estimation and mutual-information estimators (MINE).

Related: [[generative-adversarial-networks]], [[f-gan]], [[kl-divergence-and-mle]], [[likelihood-vs-sample-quality]].
