---
type: concept
flagged-updated: true
tags: [cs236, probability, statistics]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[6.1.1-Parameterizing-Probability-Distributions-notes]]", "[[6.1.2-Energy-based-Models-EBMs-notes]]"]
---

# Exponential Family

A broad class of distributions of the form

$$p_\theta(x) = h(x)\,\exp\!\big(\theta \cdot T(x) - A(\theta)\big), \qquad A(\theta) = \log Z(\theta) = \log\!\int h(x)\exp(\theta\cdot T(x))\,dx,$$

where $T(x)$ is a vector of **sufficient statistics**, $h(x)$ a non-negative base measure, $\theta$ the natural parameters, and $A(\theta)$ the **log-partition function** ([[6.1.1-Parameterizing-Probability-Distributions-notes]]). The umbrella covers Normal, Bernoulli, Poisson, Beta, Gamma, Dirichlet, Wishart — the workhorses of classical statistics — all of which have a closed-form [[partition-function]].

## Relation to EBMs

An [[energy-based-models|EBM]] is a direct generalisation: set $f_\theta(x) = \log h(x) + \theta\cdot T(x)$ and $\log Z(\theta) = A(\theta)$, then replace the linear-in-$\theta$ statistic with an *arbitrary neural network*. The tidy closed-form $Z$ of the exponential family is exactly what is lost when $f_\theta$ becomes a deep net ([[6.1.2-Energy-based-Models-EBMs-notes]]).

## Moment matching

At the maximum-likelihood fixed point, the model's expected sufficient statistics equal the data's empirical ones. This is the exponential-family special case of the general EBM training condition $\nabla_\theta f_\theta(x_{\text{data}}) = \mathbb{E}_{x\sim p_\theta}[\nabla_\theta f_\theta(x)]$ ([[contrastive-divergence]]).

Related: [[energy-based-models]], [[partition-function]], [[continuous-random-variables]].
