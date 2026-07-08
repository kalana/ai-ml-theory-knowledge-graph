---
type: concept
flagged-updated: true
tags: [cs236, discrete-data, score-matching, generative-models]
created: 2026-07-08
updated: 2026-07-08
sources: ["[[10.1.2-Score-Matching-on-Discrete-Spaces-notes]]"]
---

# The Concrete Score, Score Entropy, and Denoising Score Entropy

The discrete analogue of $\nabla_x\log p(x)$, built to answer the question closing [[discrete-generative-modeling]]: can score matching escape the $N^d$-normalisation wall the way it escaped the partition function $Z$ in continuous space? ([[10.1.2-Score-Matching-on-Discrete-Spaces-notes]])

## From gradient to finite difference

A derivative is a limit of finite differences, $f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$. On a lattice you can't shrink $h\to0$ — the smallest step is to a neighbouring point — so keep the raw difference. Rewriting the score via the chain rule, $\nabla_x\log p(x) = \nabla_x p(x)/p(x)$, and swapping the numerator for a finite difference $p(y)-p(x)$ gives, after dropping an uninformative constant offset, the **concrete score**:

$$\big[\text{concrete score}\big]_y = \frac{p(y)}{p(x)} \quad \text{for each neighbour } y.$$

Each entry is a *ratio*, so the normalising constant $Z$ cancels top and bottom — exactly as in continuous score matching. Running example: for the sequence *the cat sat*, the concrete score lists, for every one-token edit, "how many times more (or less) likely would the sequence become?" — e.g. *the cat sag* scores a tiny ratio, *the cat sit* a moderate one. Where the continuous score points uphill, the concrete score ranks the neighbouring rungs of the ladder.

## Keeping it local: one-token edits only

Letting $y$ range over every other sequence costs $O(N^{2d})$ — hopeless. Restricting to sequences that differ from $x$ at **exactly one position** costs only $O(N\cdot d)$ (vocabulary size × sequence length): a local construction, like a gradient only comparing immediate neighbours. A non-autoregressive, BERT-style sequence-to-sequence network $s_\theta$ outputs the whole $d\times N$ ratio table in one parallel forward pass — no causal mask required.

## Score entropy: a consistent but circular loss

Copying the shape of continuous score matching gives **score entropy**, a cross-entropy-like loss per neighbour pair, $\ell(s) = s - r\log s$ where $r=p(y)/p(x)$ is the true ratio and $s=s_\theta(x)_y$ the prediction. Setting $d\ell/ds=0$ gives $s=r$ uniquely (the loss is convex in $s$), so score entropy is *consistent* — minimising it recovers the true concrete score everywhere. But $\mathcal L_{\text{SE}}$ still contains the unknown true ratio $p(y)/p(x)$: circular, exactly like plain (non-denoising) [[score-matching]] needing the unknown data score.

## Denoising score entropy: the tractable fix

Mirroring [[denoising-score-matching]], assume the data is a convolution of a clean base $p_0$ with a known **transition kernel** $p(\cdot\mid x_0)$. Substituting the kernel decomposition into $\mathcal L_{\text{SE}}$ and applying Fubini's theorem to swap sums, every occurrence of the unknown ratio collapses into a ratio of the *known* kernel:

$$\mathcal L_{\text{DSE}}(\theta) = \mathbb E_{x_0\sim p_0}\,\mathbb E_{x\sim p(\cdot\mid x_0)} \sum_y \Big[s_\theta(x)_y - \frac{p(y\mid x_0)}{p(x\mid x_0)}\log s_\theta(x)_y + \text{const}\Big].$$

One clean pass: sample clean $x_0$, sample corrupted $x$, one forward pass of the network gives $s_\theta(x)$, and the target ratios $p(y\mid x_0)/p(x\mid x_0)$ are computed analytically from the chosen kernel. This is the training objective behind **SEDD** — see [[sedd]].

Related: [[discrete-generative-modeling]], [[score-matching]], [[denoising-score-matching]], [[sedd]], [[discrete-diffusion-sampling]].
