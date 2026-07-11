---
type: source
status: to-read
tags: [synthesis, generative-models, cs236, chat]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

# Chat: The five generative-model families, one map

Study-summary chat (2026-07-11) walking through CS236 Modules 6–10 — [[normalizing-flows|flows]], [[generative-adversarial-networks|GANs]], [[energy-based-models|EBMs]], [[score-based-models|score-based]], and [[diffusion-as-hierarchical-vae|diffusion]] — as five strategies for the *same* goal: get a usable handle on an intractable data distribution $p(x)$. Organised around three "wishes" (fast sampling / exact likelihood / stable high-quality training) and the recurring villain, the uncomputable normaliser $Z$.

Digested into the synthesis [[generative-model-families-(synth)]] (the durable comparison lives there; per-family detail already lives on each concept page, not duplicated here).
