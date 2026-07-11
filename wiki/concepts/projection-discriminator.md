---
type: concept
flagged-updated: true
tags: [cs236, gans, conditional-generation, generative-models]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[xcs236-ta-notes-flows-gans-2026-07-11]]"]
---

# Projection Discriminator (Conditional GANs)

The principled way for a **conditional [[generative-adversarial-networks|GAN]]**'s discriminator to use the class label $y$. Making a GAN conditional is easy on the generator side — feed it the label alongside the noise ($G(z,y)$) and it learns "given this label, produce this kind of image." The discriminator side is subtler: its job changes from "is this a real image?" to "is this a real image *of class $y$*?" — a perfect sneaker is still a bad output if the label asked for a t-shirt ([[xcs236-ta-notes-flows-gans-2026-07-11]]).

## Concatenation is the naive answer

The obvious move is to glue $y$ (a one-hot vector) onto the image or an intermediate feature vector and carry on. It works to a degree, but it's arbitrary — nothing says that's the *right* way to fold in the label.

## The theoretically-optimal form

Recall the optimal discriminator's logit is the log density-ratio, $h^*(x)=\log\frac{p_{\text{data}}(x)}{p_\theta(x)}$ (the same fact that turns the GAN game into divergence minimisation). Make it conditional and it becomes $h^*(x,y)=\log\frac{p_{\text{data}}(x\mid y)}{p_\theta(x\mid y)}$. Under a simplifying assumption — that a feature extractor $\varphi(x)$ maps each class to a Gaussian blob — expanding those two Gaussian densities makes the $\|\varphi(x)\|^2$ terms cancel, leaving a term **linear** in the features:

$$h^*(x,y) = y^\top\big(A\,\varphi(x) + b\big).$$

In words: run the image through a feature network $\varphi$, then score it with a *class-specific* linear readout. Because $y$ is one-hot, $y^\top$ just **selects the row of $A$** belonging to class $y$ — so every class gets its own linear projection of the shared feature vector, and the discriminator is literally asking "do these features look like what I expect from class $y$?"

## Why it matters

This isn't an arbitrary architecture — it's the *shape the optimal conditional discriminator would take*, so building it in gives the network the right inductive bias from the start rather than hoping concatenation discovers it. This is the "projection discriminator" (Miyato & Koyama 2018): extract features, then dot with the label-selected projection.

Practical tell that the label is actually being used: sampling a grid of images with one class per column should give visibly different, recognisable categories per column. If every column looks the same, the discriminator is ignoring $y$ and the generator has no incentive to condition on it.

Related: [[generative-adversarial-networks]], [[conditional-generation]], [[wasserstein-gan]], [[two-sample-tests]].
