---
type: concept
flagged-updated: true
tags: [neural-networks, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Neural Networks (as Conditional Parameterisers)

The idea that puts the "deep" in deep generative models: **replace tabular conditional distributions with learned functions** ([[cs236-lecture-01]], §1.1.4). A network reads the conditioning values and outputs the parameters of a distribution — conditioning on everything without exponential storage, and generalising to unseen configurations.

## From logistic regression to hidden layers

[[logistic-regression]] is a monotone S-curve — it cannot draw "up-then-down" shapes (the *coffee hill*: you enjoy coffee only in a warm middle band). Fix: transform inputs into learned features first, then classify:

$$\mathbf{h} = f(\mathbf{A}\mathbf{x} + \mathbf{b}), \qquad p(Y{=}1 \mid \mathbf{x}) = \sigma(\alpha_0 + \boldsymbol{\alpha}^\top \mathbf{h})$$

The non-linearity $f$ (ReLU, tanh, sigmoid) is essential — without it, a linear map of a linear map is still linear. Features like $\max(0, \text{comfort}-\text{temp})$ and $\max(0, \text{temp}-\text{comfort})$ make the hill linearly separable *in feature space* (V-shaped boundary in the worked example).

**Deep networks** stack layers: $\mathbf{h}^{(\ell)} = f(\mathbf{A}^{(\ell)}\mathbf{h}^{(\ell-1)} + \mathbf{b}^{(\ell)})$. The **universal approximation theorem** says one wide-enough hidden layer suffices in principle; in practice depth reaches the same quality with fewer parameters.

## Output heads by variable type

| Variable type | Network outputs |
|---|---|
| Binary | one probability via sigmoid |
| Categorical (e.g. next token) | probability vector via **softmax** |
| Continuous | mean and variance of a Gaussian |

## Weight tying

Naïvely the autoregressive recipe needs a different network per position — a parameter explosion. **Weight tying** reuses one shared network across positions, with position-specific information carried by the input (recurrent state in RNNs, masked attention in Transformers). This is what makes [[autoregressive-models]] over thousands of tokens feasible.

Caveat (no free lunch): universal approximation says nothing about network size, data requirements, or inference speed — which is why distinct [[generative-models|model families]] still exist.
