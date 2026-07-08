---
type: entity
flagged-updated: true
tags: [cs236, autoregressive, generative-models, images]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.4-Attention-based-Models-vs-RNNs-notes]]"]
---

# PixelRNN & PixelCNN

Applying the [[autoregressive-models|autoregressive]] recipe to images: flatten an image to a length-$n=HW$ sequence in raster order and factorise $p(x)=\prod_i p(x_i\mid x_{<i})$, with colour channels further ordered R→G→B within each pixel ([[2.1.4-Attention-based-Models-vs-RNNs-notes]]).

## PixelRNN

Run an RNN over the flattened pixel sequence. Works — can complete a masked bottom-half of an image given the top — but must unroll a recursion of length $HW$ ($10^3$–$10^5$ steps), inheriting every RNN weakness (see [[self-attention]]).

## PixelCNN — [[causal-masking|masked convolutions]]

Swap the RNN for a feed-forward, GPU-parallel CNN whose kernels have "future" entries (right of and below centre, in raster order) zeroed. **Mask A** additionally zeros the kernel's own centre — used only in the first layer, which reads raw pixels, to stop a pixel from seeing itself. **Mask B** keeps the centre — safe in deeper layers, since by then the centre of the feature map is already a legal-past summary. All conditionals emerge in one forward pass, the 2D analogue of [[made]].

## The blind-spot bug and its fix

Naively stacking masked 3×3 convolutions leaves a **wedge of upper-right pixels permanently unreachable** — information from them would have to route through an intermediate pixel whose own mask blocks exactly that path. **Gated PixelCNN** (van den Oord et al. 2016) fixes this with two parallel stacks (a vertical stack over rows-above feeding a horizontal stack over the current row) so the full legal-past receptive field is actually covered.

## A real use of likelihood: anomaly/adversarial detection

$\log p_\theta(x) = \sum_i \log p_\theta(x_i\mid x_{<i})$ computes in one pass and is a genuine deliverable, not just a training target. Song et al. (2018, PixelDefend) show natural and *adversarially perturbed* images get well-separated likelihoods under a PixelCNN trained on natural images — a classifier only needs whatever features separate classes, but a generative model must capture the full joint pixel structure, so an adversarial nudge's fingerprint shows up as anomalously low likelihood. **Caveat:** Nalisnick et al. (2019) showed the opposite failure mode — flow models trained on CIFAR-10 can assign *higher* likelihood to out-of-distribution SVHN images than to their own training data. Read $\log p(x)$ as "meaningful sometimes," not a universally reliable OOD score.

Related: [[causal-masking]], [[autoregressive-models]], [[self-attention]], [[made]].
