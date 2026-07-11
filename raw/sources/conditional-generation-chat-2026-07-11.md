---
type: source
status: done
tags:
  - conditional-generation
  - generative-models
  - diffusion
  - chat
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# Chat: Why generative models learn p(x | y), not p(x)

Conversational walkthrough (Kalana ↔ Claude, 2026-07-11) of how "general-purpose" generative models work: why training on one category learns a category-specific $p(x)$, and how switching to a **conditioned** distribution $p(x\mid y)$ turns one shared model into a many-category (or open-ended text-driven) generator.

## Key takeaways

- **$p(x)$ is always relative to the training data.** A model trained only on cats learns "how cat-like is $x$"; a hotdog just lands in the low-probability tail, indistinguishable from TV static. Three separately trained models = three unrelated distributions, each blind to the others — the naive, brittle setup.
- **The fix is to learn $p(x\mid y)$, not $p(x)$.** One model trained on the *union* of the data (cats + dogs + hotdogs) learns a single landscape with a basin per category; the condition $y$ selects which basin the sampler walks into. $y$ can be a class label, a caption, or any side information.
- **$y$ is injected as an extra input.** Class-conditional models turn $y$ into a small embedding added into the network's layers; text-to-image models turn a caption into embeddings the denoiser **cross-attends to at every step**. One network reads the condition and shapes its output — not a bank of per-class networks.
- **Generalisation ladder:** $p(x)$ (one category) → $p(x\mid y)$ (many categories, $y$ = selector) → $p(x\mid y{=}\text{text})$ (effectively infinite categories, $y$ = natural language).
- **Why it isn't "many models glued together":** the basins share one network and its low-level features (edges, textures, shading), so knowledge transfers across categories — the reason big conditional/text models generalise.
- **Module 6–10 connections:** conditional VAEs/GANs concatenate $y$ into the generator/encoder; diffusion uses this via [[diffusion-guidance|classifier-free guidance]]; EBM/score models condition by walking downhill on the $y$-selected slice of the energy landscape.

Digested into [[conditional-generation]] (new concept page); cross-links added to [[diffusion-guidance]], [[generative-models]], [[variational-autoencoders]], [[generative-adversarial-networks]].
