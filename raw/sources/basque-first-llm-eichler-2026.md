---
type: source
status: to-read
tags:
  - llm-pretraining
  - curriculum-learning
  - multilingual
  - morphology
  - interpretability
  - position-paper
created: 2026-07-22
updated: 2026-07-22
sources: []
---

# Source: "Curriculum Order and the Geometry of Learned Representations: The Basque First Hypothesis" (Eichler, 2026)

Position paper (DEIA Solutions, 2026; raw PDF at `raw/assets/basque-first-llm-eichler-2026.pdf`), publicized via a LinkedIn article. Proposes that **training-language curriculum order** — which language a model is pretrained on first — is a third, largely unexplored axis of LLM development alongside compute and data scale.

## Key claims

- English-first pretraining is the de facto standard for accidental reasons (corpus size, researcher demographics), not principled ones.
- English is morphologically impoverished: it carries argument structure (who-did-what-to-whom) mainly through **word order**, a positional heuristic. The model is hypothesized to encode this as position-dependent statistical correlation rather than explicit structure.
- Basque, by contrast, marks argument structure **twice**: once via ergative/absolutive/dative case on the noun, and again via polypersonal verb agreement — a *redundant* encoding the paper argues functions as a consistency constraint (closer to supervision) rather than a soft cue.
- Proposes a "Basque First" experiment: pretrain small (1–3B) models English-first vs. Basque-first (via an English→Spanish→Basque "disambiguation cascade" to solve Basque's corpus-size problem), then compare on argument-structure/entailment/quantifier-scope benchmarks and on J-space organization (the verbalizable-representation subspace from Gurnee et al. 2026's interpretability work).
- Extends the idea to a proposed synthetic, non-human logical training language ("dark energy of the model") and a speculative data flywheel from verifiable formal proofs.
- Explicitly a position paper: no experiments have been run. Section 7 names open risks — catastrophic forgetting of early structure, unresolved semantic-origin bias in the translation cascade, unknown flywheel dynamics.

## Status

To-read (full PDF available; discussed in depth with Claude 2026-07-22, see [[sinhala-first-llm-pretraining]] for the resulting idea page).
