---
type: concept
flagged-updated: true
tags: [cs236, energy-based-models, generative-models, probability]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.1-Parameterizing-Probability-Distributions-notes]]", "[[6.1.2-Energy-based-Models-EBMs-notes]]"]
---

# Energy-Based Models (EBMs)

An **energy-based model** takes *any* neural network $f_\theta : \mathcal{X} \to \mathbb{R}$ and defines a probability distribution by exponentiating and normalising:

$$p_\theta(x) = \frac{1}{Z(\theta)} \exp(f_\theta(x)), \qquad Z(\theta) = \int \exp(f_\theta(x))\, dx.$$

The quantity $-f_\theta(x)$ is the **energy** of configuration $x$ (physics convention: low energy ↔ high probability). $Z(\theta)$ is the [[partition-function]] ([[6.1.2-Energy-based-Models-EBMs-notes]]).

Plain reading: the network assigns every input one real-valued score $f_\theta(x)$ — "how data-like is this?" — and probability is proportional to $e^{\text{score}}$. Picture $f_\theta$ as a learned **landscape** over input space: valleys of the energy (high $f_\theta$) are likely inputs (realistic faces), hills are garbage. Because probabilities span enormous ranges ($10^{-2}$ vs $10^{-200}$), the score works on the log scale: a difference of 10 in $f_\theta$ means $e^{10}\approx22{,}000\times$ more likely.

## Why EBMs exist

Every earlier family paid a price to guarantee normalisation "for free" ([[6.1.1-Parameterizing-Probability-Distributions-notes]]): [[autoregressive-models]] must factor into 1-D conditionals, normalising flows must be invertible with a tractable Jacobian, [[variational-autoencoders|VAEs]] give only a lower bound. A valid distribution needs two things — non-negativity and normalisation. Non-negativity is trivially bought by wrapping any network in $\exp(\cdot)$, squaring, or abs. **Normalisation is the hard constraint** because $Z(\theta) = \int g_\theta(x)\,dx$ is a $\theta$-dependent, analytically intractable, high-dimensional integral. EBMs simply refuse to enforce $Z=1$ by construction; they keep $Z(\theta)$ around and learn to live with it. The reward is total architectural freedom for $f_\theta$ (drop in a ResNet, Transformer, GNN — anything). See the "cake of fixed size" intuition in [[partition-function]].

## Why $\exp$ specifically

Three converging reasons ([[6.1.2-Energy-based-Models-EBMs-notes]]): (a) it matches the **log-probability scale** — real distributions span huge dynamic ranges, and $\exp$ lets small changes in $f_\theta$ produce big probability changes; (b) it **generalises the exponential family** $p(x) = h(x)\exp(\theta\cdot T(x) - A(\theta))$, with $\log Z(\theta) = A(\theta)$; (c) it is the **Boltzmann / maximum-entropy** form from statistical physics, $p(x) \propto \exp(-E(x)/T)$.

## What you gain and pay

**Gain:** extreme flexibility — no architectural constraints on $f_\theta$.

**Pay:** everything hard traces to *not knowing $Z(\theta)$* —
- evaluating $p_\theta(x)$ needs $Z$ (intractable);
- sampling needs [[markov-chain-monte-carlo|MCMC]] — no [[ancestral-sampling]], no inverse transform;
- maximum-likelihood training touches $\nabla_\theta \log Z(\theta)$ — rescued by [[contrastive-divergence]];
- no built-in latent variables (vanilla version).

## Tasks that don't need $Z$

Anything depending on **ratios** or **gradients in $x$** sidesteps $Z$, since $Z$ cancels:

$$\frac{p_\theta(x)}{p_\theta(x')} = \exp(f_\theta(x) - f_\theta(x')), \qquad \nabla_x \log p_\theta(x) = \nabla_x f_\theta(x).$$

Why the cancellation: $Z$ is the *same constant for every input*, so it drops out of any comparison between two inputs (ratios) and has zero slope in $x$ (gradients). You can always answer "which of these two is more likely?" without ever knowing how likely either one is. That covers anomaly detection, denoising/restoration ($\arg\max_y$ is $Z$-free), classification/structured prediction, and gradient-based sampling ([[langevin-dynamics]]). The last identity is the [[score-function|score]], the engine of score-based and diffusion models.

## Everything is secretly an EBM

- **Softmax classification** is an EBM over the finite label space $y$: $p(y\mid x) = \exp(f_\theta(x,y)) / \sum_{y'}\exp(f_\theta(x,y'))$. Tractable only because $Z$ sums over $K$ classes, not an image space.
- **[[autoregressive-models|Autoregressive models]]** are EBMs with $Z(\theta)\equiv 1$ by construction (chain-rule factorisation).

The interesting question is always: *can you compute or avoid computing the partition function?*

## Classic constructions

- **Ising model / Markov random field** for image denoising — a handcrafted energy with data + smoothness terms.
- **[[product-of-experts|Product of Experts]]** — multiply normalised experts and renormalise; behaves like a soft AND.
- **[[restricted-boltzmann-machines|Restricted Boltzmann Machines]]** — the first deep generative models that worked.

Related: [[partition-function]], [[contrastive-divergence]], [[markov-chain-monte-carlo]], [[langevin-dynamics]], [[score-function]], [[exponential-family]], [[curse-of-dimensionality]].
