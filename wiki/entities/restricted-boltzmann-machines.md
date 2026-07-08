---
type: entity
flagged-updated: true
tags: [cs236, energy-based-models, model, history]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[6.1.2-Energy-based-Models-EBMs-notes]]"]
---

# Restricted Boltzmann Machine (RBM)

An [[energy-based-models|EBM]] over two groups of **binary** variables — visible units $x\in\{0,1\}^n$ (e.g. pixels) and latent units $z\in\{0,1\}^m$ (learned features) — with joint

$$p_{W,b,c}(x,z) = \frac{1}{Z}\exp\!\big(x^\top W z + b^\top x + c^\top z\big),$$

parameters: weights $W\in\mathbb{R}^{n\times m}$, visible biases $b$, hidden biases $c$ ([[6.1.2-Energy-based-Models-EBMs-notes]]). Plain reading of the energy: $x^\top W z$ scores how well the pixels agree with the active features ($W_{ij}$ = "pixel $i$ and feature $j$ like to be on together"), and the bias terms score how often each unit likes being on at all. Configurations where pixels and features agree get high $f$, hence high probability.

## "Restricted"

The energy has **no** $x_i x_j$ or $z_i z_j$ terms — only visible-hidden cross terms. This makes the conditional $p(z\mid x)$ factorise across hidden units (easy, important for training), but the global [[partition-function]] $Z(W,b,c)$ still sums over $2^{n+m}$ configurations — intractable ($2^{1284}\approx10^{386}$ for a $28\times28$ MNIST image with 500 hidden units).

## Historical importance

RBMs were **the first deep generative models that actually worked**. In the mid-2000s, before ReLU, good initialisation, and large-scale SGD, even supervised deep nets couldn't be trained from scratch. Hinton, Osindero & Teh (2006) trained a *stack* of RBMs layer by layer as unsupervised generative pretraining, then fine-tuned with a supervised objective — the trick that made "deep learning" work for several years. Now mostly historical (random init + ReLU + SGD won out), but the "pretrain a generative model, use it as a representation" idea lives on in self-supervised learning.

Exact maximum-likelihood training is impossible ($Z$); **[[contrastive-divergence]]** (Hinton 2002) made it practical.

Related: [[energy-based-models]], [[contrastive-divergence]], [[partition-function]], [[product-of-experts]], [[latent-variable-models]].
