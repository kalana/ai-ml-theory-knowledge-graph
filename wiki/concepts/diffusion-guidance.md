---
type: concept
flagged-updated: true
tags: [cs236, diffusion, conditional-generation, energy-based-models]
created: 2026-07-05
updated: 2026-07-11
sources: ["[[9.1.5-Conditional-Generation-notes]]", "[[conditional-generation-chat-2026-07-11]]"]
---

# Conditional Generation: Classifier & Classifier-Free Guidance

How to steer a diffusion model toward $p(x\mid y)$ (image given caption/class/sketch) rather than the unconditional $p(x)$ ([[9.1.5-Conditional-Generation-notes]]). This is the diffusion-specific mechanics of the broader [[conditional-generation]] paradigm (why learn $p(x\mid y)$ at all, and how $y$ enters the network). Two routes: **train conditionally from scratch** (feed $y$ into the denoiser, learn $s_\theta(x_t,t,y)\approx\nabla_x\log p_t(x\mid y)$ directly, e.g. via cross-attention on a caption embedding) — or **guidance**: combine an already-trained *unconditional* model with a classifier at sampling time, no regenerator retraining.

## The Bayes'-rule trick

$$p(x\mid y) = \frac{p(x)\,p(y\mid x)}{p(y)}.$$

In words: "images of a corgi" = "images in general" reweighted by "how strongly a classifier believes this image shows a corgi." The normaliser $p(y)=\int p(x)p(y\mid x)dx$ is intractable — the same disease as the EBM [[partition-function]]. But the sampler only ever needs the **score**, and $\log p(y)$ is constant in $x$, so $\nabla_x\log p(y)=0$ — it evaporates:

$$\nabla_x\log p(x\mid y) = \underbrace{\nabla_x\log p(x)}_{\text{generator's score}} + \underbrace{\nabla_x\log p(y\mid x)}_{\text{classifier gradient}}.$$

**Add the classifier's input-gradient to the frozen generator's score at every sampling step** — "nudge the image in whichever direction makes 'corgi' more probable, while still following the generator's compass." This is exact, and requires nothing from the classifier but ordinary backprop-to-input (it must, however, be trained to score *noisy* $x_t$, not just clean images).

## Classifier guidance

Plug $s_\theta(x_t,t) + \nabla_{x_t}\log p_\phi(y\mid x_t)$ into the usual SDE/ODE/Langevin sampler. Generalises far beyond class labels — $y$ can be a caption likelihood, a sketch's forward model, or an MRI scanner's known physics, making guidance a principled way to solve inverse problems with a generic prior.

## Classifier-free guidance

Training a noise-aware classifier is annoying, so rearrange: the classifier gradient is exactly the *gap* between conditional and unconditional scores,

$$\nabla_x\log p(y\mid x) = \nabla_x\log p(x\mid y) - \nabla_x\log p(x).$$

Train one model that sometimes sees $y$ and sometimes a null token (i.e. both a conditional and unconditional score from one network), then sample along

$$\tilde s = \nabla_x\log p(x) + (1+w)\big[\nabla_x\log p(x\mid y)-\nabla_x\log p(x)\big],$$

with **guidance scale** $w$ trading prompt-adherence/prototypicality for diversity. Plain reading: the difference between "score with caption" and "score without caption" is *the direction the caption changes things* — guidance just walks further along that direction, exaggerating whatever the caption asks for. No separate classifier at all — this is what Stable Diffusion, Imagen, and DALL·E actually use.

## Why this matters

The escape hatch — *an $x$-independent normaliser has zero $x$-gradient* — is the exact same insight that let [[score-matching]] and [[noise-contrastive-estimation]] train EBMs without $Z$. Conditional generation unifies EBMs, score-based models, and diffusion sampling into one idea. Combined with [[efficient-diffusion-sampling|latent diffusion]], guidance operating in latent space (with the classifier accounting for the encoder/decoder) is the Stable Diffusion recipe.

Related: [[score-matching]], [[noise-contrastive-estimation]], [[partition-function]], [[diffusion-probability-flow-ode]], [[efficient-diffusion-sampling]].
