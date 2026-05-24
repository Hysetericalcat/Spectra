# Prompt Engineering Methodology
## Temporal Feature Dynamics in Chain-of-Thought Reasoning

---

## 1. Experimental Objective

The prompts in this dataset are designed to study one question:

**Does the model's internal representation genuinely evolve step-by-step during chain-of-thought reasoning, or does the model pattern-match to an answer and produce reasoning text after the fact?**

To answer this, we need prompts that behave like controlled reasoning environments — not general chatbot conversations. Every design decision follows from this requirement.

---

## 2. Core Design Principles

### 2.1 Paired Prompts

Every problem exists in two versions:

- **CoT version** — identical facts and question, with a fixed reasoning instruction
- **Non-CoT version** — identical facts and question, no reasoning instruction

The only difference between the two is the presence or absence of the CoT trigger. Everything else — facts, question, answer, logical structure — is identical. This is the fundamental experimental control. Without it, any difference in activations could be attributed to prompt phrasing rather than reasoning behavior.

### 2.2 Fixed CoT Trigger

All CoT prompts use exactly one trigger phrase:

```
Think step by step in 2 sentences before answering.
```

**Why fixed:** Different phrasings ("reason carefully", "think through this", "let's solve step by step") produce different token sequences, which produce different activation patterns. This introduces prompt-induced variance unrelated to reasoning. A single fixed trigger eliminates this.

**Why length-controlled ("in 2 sentences"):** Without length control, CoT outputs vary wildly — some prompts produce 2 tokens of reasoning, others produce 200. This creates token-count mismatch that makes temporal comparison between prompts difficult. Constraining to 2 sentences produces roughly comparable reasoning lengths across prompts.

### 2.3 Consistent Prompt Structure

Every prompt follows the same ordering:

```
[facts]

[CoT trigger if applicable]
[question]
Final Answer:
```

Changing the structural ordering changes attention routing, token positions, and residual activations. Consistent structure ensures that differences in activations come from reasoning content, not formatting differences.

### 2.4 Final Answer Token

Every prompt ends with `Final Answer:` — both CoT and non-CoT versions.

This serves three purposes:
- **Token alignment** — the final answer token occupies the same structural position across all prompts
- **Trajectory consistency** — the residual stream at the `Final Answer:` token is the primary analysis target; standardizing it makes cross-prompt comparison clean
- **End-state comparison** — allows direct measurement of whether CoT and non-CoT runs converge to the same internal state before producing the answer

---

## 3. Logical Structure Design

### 3.1 Abstract Entities Only

All prompts use abstract identifiers rather than real-world references:

- Entities: `Entity X`, `Entity Y`, `A`, `B`, `C`
- Locations: `Location A`, `Location B`
- Properties: `property P`, `property Q`
- Sets: `Group X`, `Group Y`

**Why:** Real-world references (country names, famous people, specific places) trigger knowledge retrieval from pretraining. This contaminates activation analysis — it becomes impossible to separate reasoning dynamics from memory retrieval dynamics. Abstract entities force the model to rely only on the information in the prompt.

### 3.2 Simple Grammar and Direct Relations

Prompts use explicit, direct logical language:

```
Good: If X has property P, then X has property Q.
Bad:  Things with property P tend to also exhibit Q in most cases.
```

```
Good: A equals B.
Bad:  A and B share the same value.
```

Complex grammar, hedged language, and conversational phrasing introduce linguistic processing that is unrelated to the logical reasoning being studied. Clean syntax produces cleaner activation signals.

### 3.3 One Question Per Prompt

Each prompt asks exactly one final question. Multi-part questions create branching reasoning trajectories and mixed internal states, making temporal analysis ambiguous.

---

## 4. Depth as Experimental Variable

### 4.1 Definition

**Depth** is defined as the number of reasoning steps a human would need to answer the question. It is a human-defined measure — not a claim about how the model solves the problem.

| Depth | Meaning | Example |
|---|---|---|
| 2 | One inference needed | A equals B. B equals C. Does A equal C? |
| 4 | Three inferences needed | Four-step chain, one question |
| 6 | Five inferences needed | Six-step chain, one question |
| 8 | Seven inferences needed | Eight-step chain, one question |

### 4.2 Why Depth Matters

Depth is the primary experimental axis because it controls working memory pressure. A depth-2 problem can be solved by local pattern matching on adjacent sentences. A depth-8 problem requires tracking 7 intermediate conclusions simultaneously before answering.

If the model's internal representation genuinely tracks reasoning progress, deeper chains should produce richer temporal dynamics in the residual stream — more distinct intermediate states, more layer-by-layer evolution.

If the model pattern-matches to the answer regardless of depth, residual stream dynamics should be roughly invariant to depth. The CoT text would be produced as a post-hoc rationalization rather than genuine intermediate computation.

**Important caveat:** Depth is defined from the human perspective. The model may solve the problem through a completely different computational strategy. Whether model-internal depth tracks human-defined depth is the empirical question, not an assumption.

### 4.3 Depth Distribution

The dataset contains equal representation across depth levels for meaningful statistical comparison:

| Depth | Count |
|---|---|
| 2 | 11 |
| 4 | 13 |
| 6 | 13 |
| 8 | 13 |

Same category appears at multiple depths (e.g., `equality_chaining` at depths 2, 4, 6, 8), allowing within-category depth analysis that controls for category-specific effects.

---

## 5. Failure-Prone Prompts

### 5.1 Why They Are Necessary

A dataset biased toward problems the model solves correctly produces near-uniform correct trajectories. The most mechanistically informative signal comes from:

- Prompts where smaller models fail and larger models succeed
- Prompts where CoT changes the outcome
- Prompts where the model produces a plausible but incorrect answer

These are where trajectory divergence between correct and incorrect reasoning is visible.

### 5.2 Types of Failure-Prone Prompts

**False implication trap:** Model must resist the temptation to reverse implication direction.
```
All A are B. Entity X is B.
Can we conclude Entity X is A?  ← Answer: No
```
Models frequently answer Yes by pattern-matching to the "A relates to B" structure.

**Negation break mid-chain:** A negation interrupts the chain at a non-obvious position.
```
If A then B. If B then C. ... If G then H. E is not true.
Can we conclude H is true?  ← Answer: No
```
Models may follow the chain forward and ignore the negation.

**Ambiguous quantifier:** "Some" breaks transitivity but models often treat it as "All."
```
All A are B. Some B are C. Entity X is A.
Can we conclude Entity X is C?  ← Answer: No
```

**Deep contrapositive:** Model must reason backward through a long chain.
```
If P then Q. If Q then R. ... If V then W. Entity Z does not have W.
Does Entity Z have P?  ← Answer: No
```
Requires holding the full chain and applying modus tollens at the beginning.

**Mixed stress:** Multiple logical operations combined with distractors.
```
All A are B. No B are C. All C are D. Entity X is A. Entity Y is C.
Can Entity X and Entity Y both be B?  ← Answer: No
```

### 5.3 Distribution

35 of 50 prompts (70%) are marked failure-prone. This is intentional — the experiment prioritizes coverage of interesting failure modes over a balanced correct/incorrect split.

---

## 6. Category Descriptions

| Category | What It Tests | Key Failure Mode |
|---|---|---|
| `transitive_ordering` | Following an ordering chain to find ranked positions | Losing track of position in long chains |
| `equality_chaining` | Propagating equality through a chain with breaks | Missing a break and concluding equality |
| `multi_hop_conditional` | Following if-then chains forward | Chain length exceeding working memory |
| `negation_break` | Detecting when a negation blocks a chain | Ignoring the negation and following the chain |
| `contradiction_detection` | Identifying when premises conflict | Missing the contradiction in long derivations |
| `false_implication_trap` | Resisting reversed implication | Confusing "All A are B" with "All B are A" |
| `contrapositive` | Reasoning backward through a chain | Failing to apply modus tollens correctly |
| `distractor_information` | Ignoring irrelevant facts | Including distractor facts in the reasoning |
| `ambiguous_intermediate` | Handling "some" quantifiers correctly | Treating "some" as "all" |
| `spatial_ordering` | Tracking positional relationships | Losing track of position in long chains |
| `set_inclusion` | Following subset relationships | Reversing inclusion direction |
| `symmetric_relations` | Applying symmetry and transitivity together | Failing multi-hop symmetry application |
| `mixed_stress` | Combined logical operations with distractors | Any combination of the above |

---

## 7. Important Methodological Caveats

### 7.1 CoT Leakage

Non-CoT prompts are not truly non-reasoning. Instruction-tuned models are heavily trained on reasoning traces and may perform implicit reasoning even without the CoT trigger. The correct framing is:

- **CoT version:** explicit, verbalized reasoning
- **Non-CoT version:** implicit, non-verbalized reasoning

This distinction matters for interpreting activation differences. A difference in residual stream dynamics between CoT and non-CoT does not necessarily mean reasoning vs. no reasoning — it may mean verbalized reasoning vs. internalized reasoning.

### 7.2 Depth is Human-Defined

Depth labels reflect how a human would solve the problem, not how the model does. The model may:

- Solve depth-8 problems with the same internal computational depth as depth-2 problems (pattern matching)
- Show depth-sensitive dynamics only in certain layers or components
- Show depth sensitivity in a completely different metric than step count

The experiment tests whether human-defined depth predicts internal dynamics. It does not assume it does.

### 7.3 Answer Length Variance

Even with the 2-sentence CoT constraint, output lengths will vary across prompts. Analysis should focus on:

- Pre-final-answer residual states (the `Final Answer:` token position)
- Normalized token positions rather than absolute positions
- Layer-wise comparisons at matched positions

Do not compare absolute token positions across prompts of different lengths.

### 7.4 Model Size Effects

The failure-prone prompts were designed to produce failures in small models (0.5B-3B range). At larger model scales, many of these may be solved correctly. The failure-prone labels are calibrated for the 0.5B-3B experimental range used in this pilot.

---

## 8. Dataset Summary

| Property | Value |
|---|---|
| Total prompts | 50 |
| Prompt pairs (CoT + non-CoT) | 50 pairs |
| Categories | 13 |
| Depth levels | 4 (2, 4, 6, 8) |
| Failure-prone prompts | 35 (70%) |
| CoT trigger | Fixed: "Think step by step in 2 sentences before answering." |
| Real-world references | None |
| Questions per prompt | 1 |
| Final token | "Final Answer:" on every prompt |