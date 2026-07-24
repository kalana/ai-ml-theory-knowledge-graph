---
type: project
status: idea
tags:
  - llm-pretraining
  - curriculum-learning
  - sinhala
  - multilingual
  - morphology
  - representation-geometry
created: 2026-07-22
updated: 2026-07-22
sources:
  - basque-first-llm-eichler-2026
---

# Idea: Sinhala-First LLM Pretraining

**Status: idea — not yet pursued.** Provenance note: this page mixes a cited external paper, Claude's explanatory synthesis, and net-new speculation. The three are kept in clearly separate sections below — don't blend them when editing.

## The question

Would pretraining a language model **Sinhala-first** (rather than English-first, or fine-tuning an existing English-first model with Sinhala data — the current common practice) produce a model with a meaningfully different, and in some ways better, internal representation of reasoning structure? And specifically: are there tasks where a model trained Sinhala-first and then post-trained/fine-tuned into English would outperform an English-first model, because of *what Sinhala's grammar forces the model to encode explicitly* that English leaves implicit?

## 1. What the source paper argues (Eichler, 2026 — [[basque-first-llm-eichler-2026]])

This section is pure summary of the cited paper — no added interpretation.

The paper proposes "training language curriculum order" as a third axis of LLM development (alongside compute and data scale), largely unexplored at frontier scale. Its core claims:

- Every major production LLM is trained English-first, for practical/accidental reasons (corpus size, researcher demographics), not principled ones.
- English is morphologically impoverished: no case marking on nouns, no evidentiality marking, vestigial aspect. It carries argument structure (who-did-what-to-whom) primarily through **word order** — a positional heuristic.
- Basque, the paper's proposed contrast case, marks argument structure **twice**: once via ergative/absolutive/dative case suffixed to the noun, and again via polypersonal verb agreement (the verb cross-references the same arguments). The paper's central mechanistic claim is that this *redundancy* — two independent encodings of one relation that must agree with each other — acts as a consistency constraint on the model, closer to supervision than to a soft statistical cue. Morphological richness alone is not claimed to be the operative variable; the doubling is.
- Architecturally, the paper hypothesizes English-first training biases attention heads toward tracking positional/relative-distance patterns (SVO spacing), while Basque-first training would bias heads toward sub-word/morphological token correlations, producing position-invariant argument-structure representations.
- Proposes a concrete (untested) experiment: train two 1–3B models, one English-first and one Basque-first via an English→Spanish→Basque "disambiguation cascade" (to solve Basque's small-corpus problem), then compare on argument-structure/entailment/negation/quantifier-scope benchmarks and on J-space organization (verbalizable-representation subspace, from Gurnee et al. 2026's interpretability work). Includes a native-corpus control condition to separate the morphological-encoding effect from a "semantic origin" confound (the cascade's content/worldview remains English even once rendered in Basque).
- Extends the idea to a proposed synthetic, non-natural "logical substrate" language as an eventual replacement for any natural-language foundation, with English relegated to a last-mile output-rendering layer.
- Explicit about being a position paper: no experiments have been run. Section 7 names real open risks — whether early-training structure survives the volume of later English data (catastrophic forgetting), whether the translation cascade's bias is actually resolved, and whether a "reasoning flywheel" from verified synthetic proofs would actually compound or introduce new pathologies.

## 2. Claude's synthesis of the mechanism (explanatory layer, not new claims)

This is Claude's restatement/explanation of *why* the paper's mechanism is supposed to work, offered when discussing it with Kalana — still describing the paper's logic, not adding new linguistic content.

The throughline is: to predict the next token, a model must implicitly learn *something* about argument structure, because coherent continuation depends on logic (who did what to whom, what follows from what). The question the paper poses is not *whether* models learn this, but *how* — via a strong signal (explicit morphological marking that must be internally consistent) or via a weak signal (statistical correlation with token position). Basque is chosen specifically because it supplies the strong version of that signal *twice over*, which the paper treats as the operative variable rather than "morphological richness" as a vague catch-all. This reframes the research question narrowly and testably: not "is Basque a richer language than English" (true but not directly useful), but "does redundant, non-positional grammatical encoding change what a transformer's early layers learn to attend to, in a way that persists and shows up in downstream reasoning benchmarks."

## 3. Sinhala-specific analysis (Claude's addition — prompted by Kalana's question, not in the source paper)

This section is net-new: it does not appear in Eichler (2026) at all. It's Claude's linguistic analysis of Sinhala specifically, produced in response to Kalana asking whether Sinhala has comparably distant grammatical structure from English.

Sinhala (Indo-Aryan, SOV, postpositional) is typologically distant from English in ways that partially overlap with Basque and partially diverge:

- **Case marking on nouns**, like Basque: nominative, accusative, dative, genitive, instrumental, ablative — so, like Basque, Sinhala doesn't need to lean on word order the way English does.
- **Not ergative-absolutive.** Unlike Basque, Sinhala is nominative-accusative in alignment, so it lacks the specific ergative/absolutive argument split the paper's mechanism is built around.
- **Volitive/involitive verb distinction** — arguably Sinhala's most distinctive feature for this research question, and one Basque doesn't have. Sinhala verb morphology systematically distinguishes intentional from accidental action (e.g., "I broke it on purpose" vs. "it broke on me, accidentally"), independent of tense/agreement. English has no obligatory grammatical marking for this at all — it relies on lexical choice or pragmatics. This is a distinction about *agentivity/causal structure*, more directly relevant to reasoning tasks like causal attribution and intent detection than Basque's case-marking mechanism.
- **Dative-subject (experiencer) constructions.** For psychological/perceptual predicates, Sinhala marks the experiencer with dative case rather than nominative, with the verb agreeing with the theme instead (e.g. "mata therenawā" — literally "to-me it-is-understood," for "I understand"). English collapses agent and experiencer into the same nominative subject slot; Sinhala forces an explicit case distinction between semantic roles that English speakers don't even perceive as absent from their own language.
- **Diglossia between literary/formal and spoken/colloquial registers**, which matters directly for testing the paper's actual mechanism: colloquial spoken Sinhala has largely lost verb person/number agreement (a simplification roughly parallel to what happened to English after Old English), while literary/formal Sinhala retains more of it. Since the paper's mechanism is specifically the *redundancy* between noun-case and verb-agreement, a Sinhala corpus built from colloquial/social text would supply much weaker redundant structure than a Basque corpus (which retains full polypersonal agreement in every register). Corpus register selection is therefore not a side detail for a Sinhala version of this experiment — it may be close to the whole ballgame.
- **SOV/postpositional clause structure**, including relative clauses preceding the head noun (as in Japanese) — a different recursive/nesting structure than English's, potentially relevant to how a model builds representations of embedded clauses.

**Assessment of the analogy to Basque:** Sinhala is a legitimate, distinct typological contrast case, not a weaker copy of Basque. Its distinguishing value isn't "more morphology than English" (the generic framing the paper uses for Basque) but two *specific* grammaticalized distinctions — intentional-vs-accidental causation, and experiencer-vs-agent subjecthood — that are narrower and more falsifiable than a generic morphological-richness claim, and plausibly more relevant to the causal/agentive reasoning tasks people actually care about in LLMs.

## 4. Kalana's original research idea (net-new, not in the paper or in Claude's linguistic analysis above)

Kalana's own framing, distinct from both the paper and from the Sinhala linguistic analysis: instead of the common practice of fine-tuning an *existing* (English-first) model with Sinhala data, what if a model were pretrained with a Sinhala-based representation/logic **first**, and only later fine-tuned/post-trained into English? Open questions Kalana raised: would this produce different neural network behavior, a different internal representation/logic, or unique advantages? Would specific tasks perform better under a Sinhala-first-then-English-post-trained curriculum than under standard English-first training?

## 5. Claude's assessment / suggested next steps

- **Predicted locus of advantage, if the mechanism is real:** tasks that hinge on semantic-role distinctions English blurs — causal attribution and intent classification (deliberate vs. accidental), semantic role labeling, agency/event reasoning in narrative text, and possibly negation/quantifier-scope tasks where Sinhala clause structure forces resolution of ambiguities English leaves implicit. Not expected: general reasoning or world-knowledge gains, or anything dependent on English-specific idiom/fluency — those come from corpus volume/content, not morphology.
- **Corpus problem is worse than Basque's, not comparable.** Basque has an institutional backing (Euskaltzaindia, HiTZ Center) with human-authenticated parallel corpora and an existing benchmark suite (Latxa/EusProficiency etc.) the source paper leans on directly. Sinhala has no equivalent at that scale — both a translation cascade and an evaluation suite would need to be built from a much thinner base, and would need auditing against native (non-translated) Sinhala text for translationese artifacts, per the same caveat the source paper raises about Basque.
- **Catastrophic forgetting is the central risk for this specific framing.** The paper's own cited evidence (Etxaniz et al. 2024; Elhady et al. 2025) — about the *reverse* direction (adapting English-first models to Basque) — found that retaining a small proportion of the *original* language during adaptation was necessary to prevent early structure from washing out. If the end goal is an English-fluent model and English is introduced at fine-tuning stage in volume that dwarfs Sinhala pretraining, the "unique geometry" plausibly gets overwritten rather than preserved. The more defensible design keeps a persistent Sinhala fraction throughout rather than a hard switch.
- **Suggested minimal experiment**, mirroring the source paper's Section 3.2 design: train two 1–3B models — English-first vs. Sinhala-first-with-English-introduced-gradually — and evaluate specifically on volitionality/agentivity classification, semantic role labeling, and causal-attribution tasks in English (not just general benchmarks), since those are the narrowest, most falsifiable places the Sinhala-specific grammar plausibly matters. A second control comparing literary-register vs. colloquial-register Sinhala corpora would test whether the paper's "redundant encoding" mechanism is actually load-bearing, or whether case-marking alone suffices — a distinction the Basque paper can't test (Basque retains full agreement in every register).

## Open questions to resolve before pursuing

- Is there any existing Sinhala equivalent of Latxa (curated corpus + eval suite) to build on, or would this require building both from scratch?
- Would a literary-register-only Sinhala corpus be large enough for even a 1–3B-scale pretraining run?
- Worth scoping a smaller pilot: probe an *existing* multilingual model's representations for Sinhala volitive/involitive and dative-experiencer sentences, to see if there's already a measurable representational signature before committing to a from-scratch pretraining run.
