---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, score-matching, diffusion]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.2-Energy-based-Models-EBMs-notes]]", "[[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]", "[[7.1.1-Score-Matching-notes]]"]
---

# Score Function $\nabla_x \log p_\theta(x)$

The gradient of the log-density **with respect to the input** $x$ (not the parameters). Plain reading: at every point of input space, the score is an arrow pointing "which way is more probable, and how steeply." Picture the distribution as a terrain whose height is probability; the score is the field of uphill arrows drawn on it. Crucially, the arrows determine the terrain (up to overall height — which normalisation fixes), so knowing the score everywhere is as good as knowing the distribution. For an [[energy-based-models|EBM]] it has a magic property:

$$\nabla_x \log p_\theta(x) = \nabla_x\big[f_\theta(x) - \log Z(\theta)\big] = \nabla_x f_\theta(x),$$

because the [[partition-function]] $Z(\theta)$ depends on $\theta$ but **not on $x$** — it's the same constant for every input, and a constant has zero slope — so it contributes zero ([[6.1.2-Energy-based-Models-EBMs-notes]]). The score is thus a single backward pass through the network — completely $Z$-free. (Analogy: you can measure the slope of a hillside without knowing your altitude above sea level.)

## The crucial asymmetry

Sampling cares about $\nabla_x$ (free); training by likelihood cares about $\nabla_\theta$ (hard — it equals an expectation under $p_\theta$, see [[contrastive-divergence]]). Exploiting the *easy* gradient is what makes score-based methods attractive.

## Uses

- **[[langevin-dynamics|Langevin sampling]]** uses the score as its drift direction.
- **[[score-matching]]** (Hyvärinen 2005) trains a network $s_\theta(x)\approx \nabla_x\log p_{\text{data}}(x)$ directly on data, needing neither $Z$ nor model samples — removing CD's MCMC bottleneck ([[6.1.4-Sampling-from-EBMs-with-Markov-Monte-Carlo-Methods-notes]]), via the [[fisher-divergence]] and Hyvärinen's integration-by-parts identity.
- **[[score-based-models]]** drop the energy entirely and parameterise the score as an arbitrary vector-valued network — more flexible than any EBM, at the cost of an explicit density.
- **Diffusion:** pure score matching is poor in low-density regions; [[denoising-score-matching]] and [[sliced-score-matching]] fix the $O(d)$ training cost, and Song & Ermon (2019) add noise at many scales (noise-conditional score networks) and sample by annealed Langevin — shown equivalent to DDPMs (Ho et al. 2020).

Related: [[energy-based-models]], [[langevin-dynamics]], [[partition-function]], [[contrastive-divergence]], [[score-matching]], [[fisher-divergence]], [[score-based-models]], [[denoising-score-matching]], [[sliced-score-matching]], [[noise-contrastive-estimation]].
