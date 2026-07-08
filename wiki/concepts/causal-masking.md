---
type: concept
flagged-updated: true
tags: [cs236, autoregressive, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.3-Autoregressive-Models-vs-Autoencoders-notes]]", "[[2.1.4-Attention-based-Models-vs-RNNs-notes]]"]
---

# Causal Masking ("No Peeking")

The single architectural idea that recurs across every one-pass [[autoregressive-models|autoregressive model]]: **forbid a network from connecting an output to its own or any future input**, so $\hat x_i$ genuinely depends only on $x_{<i}$ and can be read as $p_\theta(x_i\mid x_{<i})$ rather than a cheating copy of $x_i$ itself.

## The problem it solves

A plain [[variational-autoencoders|autoencoder]]-shaped network with every output wired to every input will, when trained on reconstruction, simply learn the **identity map** — $\hat x_i$ copies $x_i$, which achieves zero loss but tells you nothing about a conditional distribution. Masking is what turns "autoencoder" into "autoregressive model" — same computation graph, same per-coordinate cross-entropy loss, different wiring.

## Three implementations of the same rule

- **[[made|MADE]] (masked feedforward):** assign every input, hidden, and output unit a "degree" $m(\cdot)$; keep a hidden-from-input wire iff $m(\text{hidden})\ge m(\text{input})$, and an output-from-hidden wire iff $m(\text{output}) > m(\text{hidden})$. Every surviving path from $x_j$ to $\hat x_i$ then forces $j<i$ — enforced by construction, no training needed.
- **[[self-attention|Causal self-attention]]:** add $-\infty$ to attention scores $e_{ij}$ whenever $j>i$, before the softmax — future positions get exactly zero weight.
- **[[pixelrnn-pixelcnn|Masked convolutions]] (PixelCNN):** zero the kernel entries corresponding to "future" pixels (right of and below centre in raster order); **Mask A** additionally zeros the centre itself (used only in the very first layer, which reads raw pixels); **Mask B** keeps the centre (safe in later layers, since by then it's already a legal-past summary).

## The training/inference asymmetry

Masking (or the running-sum trick in [[nade|NADE]]) buys a **training-time** win only: all $n$ conditionals compute in one parallel forward pass instead of $n$ separate passes. **Sampling stays sequential no matter what** — you must draw the actual value of $x_i$ before you can compute $\hat x_{i+1}$, since each conditional depends on realised earlier samples, not just their distributions. This is intrinsic to the [[chain-rule-of-probability|chain-rule]] factorisation itself, not a flaw of any particular architecture.

## A subtlety: naive 2D masking has a blind spot

Stacking masked 3×3 convolutions does *not* actually give each output pixel its full legal-past receptive field — a wedge of upper-right pixels is unreachable, because any path through an intermediate pixel is blocked by that intermediate's own mask. Fixed by **Gated PixelCNN** (two parallel stacks with different mask geometries feeding each other).

Related: [[made]], [[self-attention]], [[pixelrnn-pixelcnn]], [[autoregressive-models]], [[nade]].
