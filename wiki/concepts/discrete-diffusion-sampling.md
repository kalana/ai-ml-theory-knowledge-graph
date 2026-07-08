---
type: concept
flagged-updated: true
tags: [cs236, discrete-data, diffusion, markov-chain, generative-models]
created: 2026-07-08
updated: 2026-07-08
sources: ["[[10.1.3-Sampling-notes]]"]
---

# Discrete Diffusion via Continuous-Time Markov Chains

A trained [[concrete-score|concrete score]] is not yet a sampler. Continuous diffusion turns a trained score into samples by running a forward-noising SDE backwards; the discrete analogue replaces "add Gaussian noise" (impossible — you can't add half a token) with **jumps** governed by a continuous-time Markov chain (CTMC) ([[10.1.3-Sampling-notes]]).

## Forward process: a rate matrix

Picture a CTMC concretely: the sequence sits still, then at random moments a single token spontaneously mutates — how *eagerly* each token mutates into each other is what the **rate matrix** $Q_t$ encodes. Run long enough, any text dissolves into gibberish; that's the forward process. Formally, represent the distribution at time $t$ as a vector $p_t$ and let it evolve by a linear ODE, $\frac{d}{dt}p_t = Q_t p_t$, where $Q_t$ says how fast probability mass flows between states. Two hard requirements keep $p_t$ a valid distribution: columns sum to zero (mass conserved) and off-diagonal entries are non-negative (rates can't be negative). Over a small step, $P(x_{t+\Delta t}=j\mid x_t=i)\approx \delta_{ij}+(Q_t)_{ji}\Delta t$ — the discrete cousin of Euler–Maruyama stepping.

Two canonical choices of $Q$, distinguished by where mass ends up as $t\to\infty$: **uniform** (every token equally likely — corruption randomly swaps tokens) or **absorbing/MASK** (everything decays into a special blank token — corruption replaces tokens with blanks). Both give a trivial base distribution $p_{\text{base}}$ to start generation from.

## Keeping it tractable: factorise over tokens

A sequence-level rate matrix would be $N^d\times N^d$. Restricting jumps to **one token at a time** (the same one-edit-neighbour locality as the [[concrete-score]]) lets the process factorise into $d$ independent token-level chains — this is also exactly what the denoising score-entropy kernel ratios need, so training and forward diffusion are the same object.

## The reverse process: the one key formula

The time-reversal of a CTMC is itself a CTMC, with rate

$$(\bar Q_t)_{ji} = \frac{p_t(j)}{p_t(i)}(Q_t)_{ij} \approx s_\theta(i,t)_j \cdot (Q_t)_{ij}.$$

**Reverse rate = concrete score × forward rate.** To reverse a jump, take the forward jump the other way and reweight by how much more probable the destination is than the origin — precisely the ratio the network was trained to output. Because the network emits the whole row of ratios in one pass, all neighbours can be considered in parallel.

## Speeding it up: multi-token jumps ($\tau$-leaping)

Exact reverse sampling un-jumps one token per infinitesimal step — extremely slow for long sequences. The fix, a discrete analogue of larger Euler–Maruyama steps, lets **several tokens change simultaneously** within one coarser step (unmask two blanks at once). This trades discretisation error for speed and hands the user a genuine **compute-vs-quality dial** (64 steps ≈ fast/GPT-2-ish; 1024–2048 steps ≈ slower/markedly better) — something autoregressive decoding cannot offer.

## What this buys: infilling

Because the reverse CTMC denoises all positions in parallel rather than extending strictly left-to-right, holding a subset of positions fixed (never letting them jump) and letting the rest evolve gives principled infilling anywhere in the sequence — beginning, end, or scattered holes. Standard autoregressive models can only condition on a strict prefix.

Assembling training ([[concrete-score]]) and this sampler gives **SEDD** — see [[sedd]].

Related: [[concrete-score]], [[score-based-sde]], [[langevin-dynamics]], [[efficient-diffusion-sampling]], [[sedd]].
