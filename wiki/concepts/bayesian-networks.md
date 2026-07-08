---
type: concept
flagged-updated: true
tags: [probability, graphical-models, cs236]
created: 2026-07-05
updated: 2026-07-05
sources: ["[[cs236-lecture-01]]"]
---

# Bayesian Networks

A **Bayesian network** is a pair $(G, P)$: a **directed acyclic graph** $G$ whose nodes are random variables, plus one **conditional probability distribution (CPD)** per node given its parents $\text{Pa}(i)$. The joint factorises as ([[cs236-lecture-01]]):

$$p(x_1, \ldots, x_n) = \prod_{i} p(x_i \mid x_{\text{Pa}(i)})$$

**Validity.** Acyclicity guarantees a topological ordering; the factorisation is the [[chain-rule-of-probability]] in that ordering with non-parent conditioning variables dropped — each drop being a [[conditional-independence]] assumption encoded by the graph's missing edges. Any CPDs plugged in yield a valid distribution.

**Parameter count.** Exponential in the max number of parents, not in $n$: with at most $k$ parents per node, $O(n \cdot 2^k)$ (binary case). Special cases: no edges → full independence ($n$ params); chain → first-order Markov ($2n-1$); fully connected → no savings ($2^n - 1$).

**Operations:**

- *Density evaluation*: multiply CPD lookups, $O(n)$.
- *Sampling*: [[ancestral-sampling]] — sample each node in topological order given sampled parents.

**Classic example** (Koller & Friedman student network): Difficulty, Intelligence → Grade; Intelligence → SAT; Grade → Letter. Factorisation $p(D)p(I)p(G \mid I,D)p(S \mid I)p(L \mid G)$: 10 parameters vs 31 unrestricted, encoding e.g. $L \perp \{I,D,S\} \mid G$.

## Role in CS236

Tabular CPDs break down for images/text (a node depending on 399 pixels needs a $2^{399}$-entry table). The course's pivot: keep the chain-rule/BN framework but **replace tables with neural networks** — full conditioning, compact parameterisation, learned ("soft") independence. Classical PGM machinery (structure learning, message passing) is CS228 territory; CS236 uses BN *notation* for simple 2–3-vector graphs like $z \to x$ in VAEs ([[cs236-lecture-01]], [[autoregressive-models]]).
