---
type: entity
flagged-updated: true
tags: [cs236, autoregressive, generative-models]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[2.1.2-NADE-notes]]"]
---

# NADE (Neural Autoregressive Density Estimation)

Larochelle & Murray (2011)'s fix for [[fvsbn|FVSBN]]'s linearity: give every conditional a one-hidden-layer neural network instead of logistic regression — but make all conditionals **share one first-layer weight matrix** $\mathbf W\in\mathbb R^{d\times n}$, so column $j$ ("what pixel $j$ contributes") means the same thing to every predictor that can see pixel $j$:

$$\mathbf h_i = \sigma_h\Big(\sum_{j<i}\mathbf w_j x_j + \mathbf c\Big), \qquad \hat x_i = \sigma(\mathbf v^\top \mathbf h_i + b_i).$$

## Why tying works — three wins at once

**Parameters:** naive "private network per pixel" costs $O(n^2 d)$ (worse than FVSBN); tying brings it to $O(nd)$ — roughly linear, matching FVSBN's cost while buying real non-linearity. **Sharing:** what predictor $i$ learns about pixel $j$'s contribution is reused by every later predictor, rather than relearned from scratch. **Speed:** the pre-activation is a running sum, $\mathbf a_{i+1} = \mathbf a_i + \mathbf w_i x_i$ — each step costs $O(d)$ instead of a fresh $O(di)$ matrix-vector product, giving an $O(nd)$ full pass instead of $O(dn^2)$.

## Same assumption as CNNs and RNNs

Weight tying bakes in "the feature a pixel contributes doesn't depend on which pixel you're currently predicting" — the same locality/reuse bet as convolutional filters shared across space or RNN weights shared across time.

## Beyond binary

Swap the output layer only: **softmax** for categorical data (colour intensities), or a **mixture of Gaussians** (means unconstrained, $\log\sigma$ exponentiated for positivity, mixing weights via softmax) for continuous data needing multimodal conditionals.

## Where it leads

NADE still loops over positions by hand at inference. [[made]] pushes the same weight-sharing idea into a single feedforward network producing *all* conditionals in one pass via masking.

Related: [[fvsbn]], [[autoregressive-models]], [[made]], [[neural-networks]].
