---
type: concept
flagged-updated: true
tags: [cs236, discrete-data, generative-models, language-models]
created: 2026-07-08
updated: 2026-07-08
sources: ["[[10.1.1-Why-Is-Discrete-Modeling-Difficult-notes]]"]
---

# Why Discrete Data Breaks Continuous Generative Models

Every generative-modelling trick built so far — [[normalizing-flows]], [[generative-adversarial-networks|GANs]], [[diffusion-as-hierarchical-vae|diffusion]] — leans on calculus over $\mathbb R^d$. Text, DNA, and protein sequences live instead on a **lattice**: $\mathcal X=\{1,\dots,N\}^d$, a grid of isolated points with no "in between." Each continuous tool wanders into that void and breaks in its own instructive way ([[10.1.1-Why-Is-Discrete-Modeling-Difficult-notes]]).

## Where each tool dies

- **Flows.** [[change-of-variables|Change of variables]] needs a Jacobian determinant, which measures *volume* stretch. A discrete bijection only relabels lattice points — no volume, no determinant, so the map adds zero expressivity. The base distribution would have to already be as complex as the data. *No volume ⇒ no Jacobian ⇒ no gain.*
- **GANs.** Backprop into the generator needs $\partial(\text{output})/\partial\theta$; a discrete-valued output only jumps between isolated values, so that derivative is zero almost everywhere and the discriminator's gradient signal dies before reaching $\theta$. (Gumbel-Softmax and REINFORCE are patches, not a native fix.)
- **Embed-then-round diffusion.** Embedding tokens into $\mathbb R^k$ and diffusing there works for images (pixel values sit densely, in order, on a line — rounding is safe) but fails for text: tokens are sparse islands with no natural ordering, so a generated point almost always lands in empty void between them, and "nearest token" is a gamble.

## The one thing that works: autoregressive modelling

[[autoregressive-models|Autoregressive]] (GPT-style) models sidestep all three failures with a single move: **stop modelling the discrete value, model the continuous probability of each value instead.** The chain-rule factorisation

$$p_\theta(x) = \prod_{i=1}^d p_\theta(x_i \mid x_{<i})$$

makes each factor a softmax — a smooth, continuous probability vector even though the underlying tokens are discrete. Calculus works again, but only on the probabilities, never on the tokens. This is scalable (each factor normalises over only $N$ values, not $N^d$), universal (exact factorisation, no approximation in the form), and a reasonable inductive bias for left-to-right language.

## The catch

Autoregression pays for this with four costs: sampling drift (errors accumulate token by token), a poor inductive bias for non-sequential data like DNA, forced causal attention, and slow one-token-at-a-time sampling. All four trace back to being forced into left-to-right factorisation in the first place — itself forced by the need to dodge the intractable normalisation $\sum_x p_\theta(x)=1$ over $N^d$ sequences.

## The seed of the next idea

Continuous [[score-matching|score matching]] dodged an almost identical normalisation wall by modelling $\nabla_x\log p(x)$ instead of $p(x)$ — the gradient kills the normalising constant $Z$ outright. That motivates the question driving the rest of the module: can score matching be generalised to a lattice, where $\nabla_x$ isn't even defined? See [[concrete-score]] for the answer.

Related: [[autoregressive-models]], [[normalizing-flows]], [[generative-adversarial-networks]], [[change-of-variables]], [[score-matching]], [[concrete-score]].
