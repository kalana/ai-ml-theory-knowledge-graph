---
type: entity
flagged-updated: true
tags: [cs236, autoregressive, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.3-Autoregressive-Models-vs-Autoencoders-notes]]"]
---

# MADE (Masked Autoencoder for Distribution Estimation)

Germain, Gregor, Murray & Larochelle (2015): notice that an [[autoregressive-models|autoregressive model]] and a plain autoencoder are almost the same computation graph — both take $x$ in and produce $\hat x$ out via a per-coordinate loss — and the *only* real difference is that the autoencoder is allowed to "cheat" by letting $\hat x_i$ see $x_i$ itself. Apply [[causal-masking]] to a feedforward autoencoder and you get exactly the autoregressive property, with **all $n$ conditionals produced in a single forward pass**.

## The construction

Assign every unit a **degree** (clearance rank): input $j$ gets $m(j)=j$; each hidden unit gets a degree in $\{1,\dots,n-1\}$; output $i$ gets $m(i)=i$. Two masks: hidden-from-input keeps a wire iff $m(\text{hidden}) \geq m(\text{input})$; output-from-hidden keeps a wire iff $i > m(\text{hidden})$. Multiply weight matrices elementwise by these 0/1 masks before the forward pass. Every surviving path from $x_j$ to $\hat x_i$ forces $j < i$ — guaranteed by the ranking, not learned.

## What changes, what doesn't

The training loss is **identical** to the plain per-coordinate cross-entropy an autoencoder already minimises — masking changes only the wiring. **Training:** one masked forward pass yields all $n$ conditionals (vs. $n$ separate passes for [[fvsbn]]/[[nade]]). **Sampling:** still sequential and unchanged — the masking benefit is training-time only.

## A second route to the same goal: RNNs

Instead of masking a fixed graph, a **recurrent neural network** reuses one small weight set at every position, sweeping a fixed-size hidden state $h_t$ ("a notepad") left to right: $h_{t+1}=\sigma(W_{hh}h_t + W_{xh}x_{t+1}+b_h)$, reading the next-token distribution off $h_t$. Parameter count is $O(1)$ in sequence length $n$ (vs. FVSBN's $O(n^2)$, NADE's $O(nd)$) — but training is **inherently sequential** (backprop-through-time can't parallelise across time), and $h_t$ is a fixed-size bottleneck that must compress all of $x_{\le t}$, which is exactly what motivates [[self-attention]].

Related: [[causal-masking]], [[nade]], [[autoregressive-models]], [[self-attention]], [[variational-autoencoders]].
