---
type: concept
flagged-updated: true
tags: [classification, foundations, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Generative vs Discriminative Models

Two exact factorisations of the same joint over label $Y$ and features $\mathbf{X}$, via the [[chain-rule-of-probability]] ([[cs236-lecture-01]]):

$$p(Y, \mathbf{X}) = \underbrace{p(Y)\,p(\mathbf{X} \mid Y)}_{\text{generative}} = \underbrace{p(\mathbf{X})\,p(Y \mid \mathbf{X})}_{\text{discriminative}}$$

| | Generative ([[naive-bayes]]) | Discriminative ([[logistic-regression]]) |
|---|---|---|
| Models | $p(Y)$, $p(\mathbf{X} \mid Y)$ | $p(Y \mid \mathbf{X})$ only |
| Classify via | Bayes' rule | read off directly |
| Models $p(\mathbf{X})$? | implicitly yes | no |

## The asymmetry

Naive Bayes (binary features) **implies** the logistic-regression form: its posterior log-odds are linear in the features, $p(Y{=}1 \mid \mathbf{x}) = \sigma(\alpha_0 + \sum_i \alpha_i x_i)$, with weights determined by NB parameters. The converse fails — LR imposes no generative story, so NB classifiers are a **strict subset** of LR classifiers. Hence LR's better asymptotic accuracy; NB's independence assumption "double-counts" correlated evidence (e.g. *bank*/*account* in spam). NB wins on small samples (Ng & Jordan 2002), missing data, and speed.

## What generative models buy

1. **Missing data** — marginalise unobserved features (under NB, just drop their factors).
2. **Generation** — sample $y \sim p(Y)$, then $\mathbf{x} \sim p(\mathbf{X} \mid y)$ via [[ancestral-sampling]].
3. **Causal-direction reasoning** — query $\mathbf{X}$ given $Y$ (symptoms given disease).
4. **Anomaly detection** — evaluate $p(\mathbf{x})$ directly.

The price: modelling the full joint is much harder than the conditional. CS236 chooses the generative path because of these richer capabilities — mostly for *unconditional* models of $p(\mathbf{X})$ alone ([[generative-models]]).
