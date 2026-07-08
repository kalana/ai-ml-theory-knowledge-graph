---
type: concept
flagged-updated: true
tags: [cs236, information-theory, generative-models, foundations]
created: 2026-07-05
updated: 2026-07-08
sources: ["[[2.2.1-KL-Divergence-and-Maximum-Likelihood-notes]]"]
---

# KL Divergence and Maximum Likelihood

The training-objective foundation for every likelihood-based generative model in the course ([[2.2.1-KL-Divergence-and-Maximum-Likelihood-notes]]). Given an unknown $p_{\text{data}}$ and a model family $\{p_\theta\}$, we need a notion of "close" and a way to optimise it from samples alone.

## Definition and properties

$$\mathrm{KL}(p\|q) = \mathbb E_{x\sim p}\Big[\log\frac{p(x)}{q(x)}\Big] \ge 0, \quad =0 \iff p=q.$$

Plain reading: draw a typical example from reality $p$, compare how probable *reality* thought it was vs how probable *the model* thought it was, take the log-gap, average. If the model consistently under-rates the things that actually happen, KL is large; if it matches reality's odds everywhere, KL is zero.

Proved non-negative via Jensen's inequality ($\log$ concave): $-\mathrm{KL}(p\|q) = \mathbb E_p[\log(q/p)] \le \log\mathbb E_p[q/p] = \log\sum_x q(x) = \log 1 = 0$. **Not a metric** — asymmetric, no triangle inequality — but still a valid divergence. (Note the double-bar $\|$ notation flags a divergence, distinct from the single-bar $\mid$ of a conditional probability — see [[math-notation-and-foundations]] for this and other recurring notational conventions.)

## The compression interpretation

$\mathrm{KL}(p\|q) = H(p,q) - H(p)$ (cross-entropy minus entropy): the *extra* bits per message wasted encoding data from $p$ using a code optimised for $q$ instead of the optimal code for $p$ itself. Zero waste iff $q=p$.

## Why minimising KL to the data is maximum likelihood

$$\arg\min_\theta \mathrm{KL}(p_{\text{data}}\|p_\theta) = \arg\min_\theta\big[-H(p_{\text{data}}) - \mathbb E_{p_{\text{data}}}[\log p_\theta(x)]\big] = \arg\max_\theta \mathbb E_{p_{\text{data}}}[\log p_\theta(x)],$$

since $-H(p_{\text{data}})$ doesn't depend on $\theta$ — the "how inherently unpredictable is reality" term is a fixed offset we can't change, so minimising the gap to reality reduces to just "make the model assign high log-probability to real data." Approximating the expectation with the sample mean over the training set (see [[monte-carlo-estimation]]) gives the **maximum likelihood estimator**:

$$\theta^\star_{\text{MLE}} = \arg\max_\theta \frac1N\sum_j \log p_\theta(x^{(j)}).$$

**A sharp caveat:** because $H(p_{\text{data}})$ is unknown, you can *compare* two models by which has higher log-likelihood (the entropy term cancels in the difference) but you can never know the *absolute* KL divergence of either — "you can tell which of two points is closer, but never the length of the segment."

## Forward vs. reverse KL — mode-covering vs. mode-seeking

**Forward** $\mathrm{KL}(p_{\text{data}}\|p_\theta)$ (what MLE uses): the expectation is over $p_{\text{data}}$, so any $x$ with $p_{\text{data}}(x)>0$ but $p_\theta(x)=0$ blows the divergence to $+\infty$ — the model is forced to **cover every mode**, at the cost of spreading mass into low-density valleys between modes if capacity is limited (blurriness). **Reverse** $\mathrm{KL}(p_\theta\|p_{\text{data}})$: expectation over $p_\theta$, so the model only "cares" where it already puts mass — it can commit to one mode and ignore the rest (**mode-seeking**, high precision, low recall). Forward KL reduces to tractable MLE (only needs $\log p_\theta$ on data); reverse KL needs $p_{\text{data}}$ inside a log-ratio, which we don't have — this asymmetry in *tractability*, not just philosophy, is why MLE dominates and why GANs (implicitly a different, more mode-seeking-flavoured divergence) exist as an alternative.

## Where this recurs

The VAE ELBO decomposes forward KL into a tractable bound involving a KL between approximate and true posteriors; [[score-matching]] and [[denoising-score-matching]] replace KL/likelihood entirely with a Fisher-divergence-based objective when likelihood is intractable; GANs implicitly minimise a different (Jensen-Shannon-like) divergence with mode-seeking flavour. See [[likelihood-vs-sample-quality]] for why maximising likelihood is not itself a guarantee of good samples — the observation that motivates GANs.

Related: [[monte-carlo-estimation]], [[autoregressive-models]], [[score-matching]], [[fisher-divergence]]. The forward/reverse asymmetry resurfaces in evaluating discrete diffusion: strong perplexity certifies forward-KL mode coverage but not immunity to reverse-KL-flavoured "leakage" — see [[discrete-diffusion-likelihood-bound]].
