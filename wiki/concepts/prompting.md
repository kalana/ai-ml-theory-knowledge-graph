---
type: concept
flagged-updated: true
tags: [cs236, evaluation, autoregressive-models, llm]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[8.1.3-Evaluating-Latent-Representations-and-Prompting-notes]]"]
---

# Prompting vs. Fine-Tuning

The fourth evaluation goal — **promptability** ([[8.1.3-Evaluating-Latent-Representations-and-Prompting-notes]]). A language model's only mechanical move is "predict the next token." Prompting arranges the input text so that the right continuation *is* the answer to your task — e.g. `Review: "best episode ever." Sentiment: ___` and reading off the model's completion. No weight updates, no gradients, no labelled data: purely writing the task as text and querying stored knowledge.

## Why it works

From [[density-estimation-evaluation|likelihood-as-compression]]: next-token pre-training on web-scale text is MLE, MLE is compression, and compressing well forces the model to absorb enormous structure and world knowledge. Prompting is a way of *extracting* that stored knowledge rather than teaching new knowledge. Few-shot ("in-context") prompting shows worked examples first to demonstrate the desired format; **instruction fine-tuning** (further tuning on instruction-style data) makes raw next-token models actually willing to follow natural-language requests zero-shot.

## Prompting vs. fine-tuning

| | Prompting | Fine-tuning |
|---|---|---|
| Weights | frozen | updated |
| Cost | write text | compute + labelled data + ML expertise |
| Power per task | lower | higher |
| Access needed | black-box (input/output only) | white-box (gradients) |

A parallel exists for image models: **preference tuning** — collect pairwise human preferences over generations and fine-tune (e.g. a diffusion model) toward higher aesthetic value or less toxicity/bias, the seed of RLHF-style alignment.

## Evaluating language models: no single number

Perplexity (=likelihood=compression) is computable but doesn't reflect what people actually want from an LM — QA, reasoning, math, summarisation. Since no single task defines "good," the field evaluates **holistically** across a grid of scenarios × adaptation strategies × metrics:

- **HELM** (Stanford, Liang et al. 2022) — many scenarios, many metrics (accuracy, robustness, calibration, bias, toxicity, efficiency), deliberately multi-dimensional.
- **BIG-bench** — 200+ community-contributed tasks probing diverse capabilities.

## The meta-lesson of this whole evaluation module

Across [[density-estimation-evaluation|likelihood]], [[sample-quality-metrics|sample quality]], [[representation-evaluation|representations]], and prompting: **the metric must match the intended use**, and evaluating generative models remains an open problem — no single scalar is a universal verdict.

Related: [[density-estimation-evaluation]], [[representation-evaluation]], [[autoregressive-models]].
