---
type: concept
flagged-updated: true
tags: [cs236, autoregressive, transformers, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.4-Attention-based-Models-vs-RNNs-notes]]"]
---

# Self-Attention & the Transformer

The fix for the RNN's fixed-size hidden-state bottleneck (see [[made]]): instead of squeezing all of $x_{<i}$ through one running summary vector, let each position **read directly** from whichever earlier positions are most relevant — a content-based, soft key-value lookup ([[2.1.4-Attention-based-Models-vs-RNNs-notes]]).

## The mechanics

From each position, three learned linear projections: query $q_i=W_Q x_i$ ("what am I looking for?"), key $k_j = W_K x_j$ ("what do I advertise?"), value $v_j=W_V x_j$ ("what do I hand over if attended to?"). Score every pair by scaled dot product $e_{ij}=q_i\cdot k_j/\sqrt d$ (the $\sqrt d$ keeps dot products from growing with dimension and saturating softmax), turn each row into a distribution via softmax, and blend:

$$\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\!\Big(\frac{QK^\top}{\sqrt d}\Big)V.$$

**[[causal-masking|Causal masking]]** adds $-\infty$ to $e_{ij}$ for $j>i$ before the softmax, so future positions get exactly zero weight — the same "no peeking" invariant as [[made]], just applied to attention scores rather than weights. **Multi-head attention** runs several narrower $(W_Q,W_K,W_V)$ triples in parallel so different heads can track different relationships (coreference, tense agreement, ...).

## Why it displaced RNNs

Not raw expressiveness (RNNs are already highly expressive) but **training parallelism**: since the whole sequence is available at training time, every position's masked-attention output computes in one parallel pass, vs. an RNN's forced sequential unroll (backprop-through-time). At **sampling** time both remain sequential — the [[chain-rule-of-probability|chain rule]] itself demands conditioning on realised earlier samples.

## Trade-offs

Attention costs $O(n^2)$ in sequence length and its KV-cache grows linearly at inference — the RNN's constant-memory advantage at generation time is why state-space models (S4, Mamba) and linear-attention variants chase "Transformer to train, RNN to sample." Attention imposes no locality/translation-equivariance bias (unlike CNNs — see [[pixelrnn-pixelcnn]]), so it's more flexible but more data-hungry.

Related: [[made]], [[causal-masking]], [[autoregressive-models]], [[pixelrnn-pixelcnn]].
