---
type: course-note
date: 2026-11-27
tags:
  - course
  - advanced-text-analytics
  - low-resource-ie
  - weak-supervision
  - distant-supervision
  - active-learning
  - legal-nlp
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L16]]"
  - "[[ATA_L16_notebook]]"
ai-first: true
---

## For Future Agent

Study note for the [[Advanced Text Analytics]] course (Lecture 16) on **Low-Resource Information Extraction**: how to build an IE system when expert gold labels are scarce but rules, dictionaries, knowledge bases and unlabeled text are abundant. Covers the supervision spectrum (rules, gazetteers, distant supervision, weak supervision / data programming with labeling functions, human gold), label aggregation (majority vote vs probabilistic label model), active learning (entropy, margin, least confidence, plus diversity and representativeness), pipeline-level evaluation, gold-set isolation and the seven-step project recipe, with the legal span-classification case study. Created 2026-11-27 from `raw/ATA_L16.md`; the case-study claims were cross-checked against the notebook analysis report, and a **Source Reconciliation** section lists where the theory source overstates results (most importantly: the active-learning "gain" is an evaluation artefact). Worked uncertainty numbers are recomputed here. Runnable walkthrough: [[Low-Resource Information Extraction - Notebook]].

## 1. The Problem: Knowledge Without Gold Labels

In specialized domains (law, biomedicine) **expert gold annotation is the scarce resource**: domain experts are expensive and slow. What is *not* scarce:

- **unlabeled domain text** (judgments, regulations, clinical notes);
- **indirect domain knowledge**: hand-crafted rules, dictionaries and gazetteers, ontologies and terminologies ([[Knowledge Resources for Text Analytics]]), legacy systems, external knowledge bases (KBs).

Key reframing: *low-resource* does **not** mean *zero knowledge*. It means the knowledge exists in a form other than gold labels. The engineering goal is to **turn imperfect resources and limited expert time into useful model supervision**:

$$
\text{Low-Resource IE} = \text{Unlabeled Text} + \text{Imperfect Knowledge Sources} + \text{Targeted Expert Supervision}
$$

The architecture rests on three pillars:

| Pillar | What it does | Output |
|---|---|---|
| **Programmatic label generation** | converts domain knowledge into scalable, noisy labels | a label matrix (one column per source) |
| **Label aggregation** | combines overlapping and conflicting source outputs | one (probabilistic) weak label per candidate |
| **Targeted active learning** | selects the most informative items for the expert | a small, trusted, high-value gold set |

IE thereby stops being a pure manual annotation task and becomes an **iterative supervision engineering** process: you design, diagnose and refine *sources of labels*, not just a model.

## 2. The Supervision Spectrum

Real systems **combine** sources rather than picking one.

| Source | Annotation cost | Coverage | Label noise | Mechanism | Main limitation |
|---|---|---|---|---|---|
| **Rules and patterns** | low (expert setup) | medium, brittle | low | regex, context grammars | fails on unseen phrasings |
| **Dictionaries / gazetteers** | low (resource setup) | high | medium | string match against term lists | ambiguity, incompleteness, domain mismatch |
| **Distant supervision** | low | high | high | automatic KB-to-text alignment | context mismatch, false positives |
| **Weak supervision** | medium (writing LFs) | high | medium | labeling functions + statistical aggregation | depends on source quality, correlated sources |
| **Human gold** | high | low | very low | expert span annotation | slow, expensive, does not scale |

Read the table as a trade-off curve: moving down from rules to gold, cost rises and noise falls. Low-resource IE tries to get **gold-like quality at rule-like cost** by mixing the cheap rows and spending the expensive row only where it matters.

### 2.1 Direct Rules vs Rules as Weak Supervision

The same regex can play two very different roles:

| Role | What the rule produces | What happens on an unseen phrasing |
|---|---|---|
| **Direct extraction** | the final output entities | the system misses it - coverage = rule coverage |
| **Weak supervision** | candidate *training labels* on unlabeled text; a discriminative model is trained on them | the model may still catch it, because it learned **contextual features** that co-occur with the rule's hits |

This is the conceptual heart of the lecture: in the second role, the rule is a *teacher* whose mistakes are averaged out and whose blind spots can be partially filled by generalization. The rules of the legal pipeline in [[Legal Information Extraction and Knowledge Graphs]] are used in the first role; here they are recycled in the second.

### 2.2 Dictionaries and Terminologies

A dictionary match is **evidence** of an entity, not ground truth. Four operational limits:

1. **Limited coverage** - no list contains every entity, especially emerging names.
2. **Surface ambiguity** - the same string denotes different types in different contexts (*Commission* the EU body vs *a commission* paid to an agent).
3. **Outdated knowledge** - static lists miss vocabulary drift.
4. **Label-normalization coupling** - a dictionary entry often bundles *"this is a mention"* with *"this mention is concept X"*. Good pipelines **separate mention extraction from entity linking**, as in the normalization pipeline of [[Biomedical Named Entity Recognition and Concept Normalization]].

### 2.3 Weak Supervision and Data Programming

**Weak supervision** creates training sets programmatically from imperfect sources. **Data programming** (Ratner et al. 2016; the Snorkel framework, Ratner et al. 2017) formalizes it with **labeling functions (LFs)**: small functions that take a candidate (span + context) and return a class label **or `ABSTAIN`**.

```python
def lf_provision_regex(span_row):
    """Emits PROVISION if the text span matches article syntax."""
    if matches_article_pattern(span_row["span"]):
        return "PROVISION"
    return "ABSTAIN"
```

**Abstention is the fundamental design principle**: an LF should speak only when it has strong local evidence, and stay silent otherwise. A source that always guesses pollutes the label matrix; a source that abstains just leaves the decision to others.

Applying $m$ LFs to $n$ candidates gives an $n \times m$ **label matrix** $\Lambda$, with $\Lambda_{ij}$ = output of LF $j$ on candidate $i$. On each candidate, the LFs show four behaviours:

| Behaviour | Definition |
|---|---|
| **Emission** | an LF assigns a class label |
| **Abstention** | an LF emits nothing |
| **Overlap** | two or more LFs are active on the same candidate |
| **Conflict** | two or more active LFs disagree |

From these, the standard per-LF and per-matrix diagnostics:

$$
\text{coverage}(j) = \frac{|\{i : \Lambda_{ij} \neq \texttt{ABSTAIN}\}|}{n}
\qquad
\text{overlap rate} = \frac{|\{i : \geq 2 \text{ LFs active}\}|}{n}
\qquad
\text{conflict rate} = \frac{|\{i : \text{active LFs disagree}\}|}{n}
$$

Coverage needs no gold labels. **Accuracy of an LF** (how often it is right when active) does - which is why a small development gold set is needed even in a weakly supervised project.

### 2.4 Label Aggregation

| Aggregator | How it works | Weakness |
|---|---|---|
| **Majority vote (MV)** | most frequent non-abstaining label; tie -> abstain (in the notebook) | treats every LF as equally reliable and every pair as independent |
| **Probabilistic label model** (Snorkel `LabelModel`) | a generative model estimates each LF's **accuracy, coverage and correlations** from the agreement/disagreement pattern alone, **without gold labels**, and outputs probabilistic labels | needs enough overlap to estimate; assumptions can fail with few LFs |

Why a label model can learn accuracies without gold: if LF A agrees with most other LFs whenever they overlap, and LF B keeps disagreeing with everyone, then A is probably more accurate than B. Agreement structure is the signal (high).

Two classic failure modes of MV, both visible in the case study:

- **Correlated sources double-count evidence.** If a KB was built from the same lists as a gazetteer, MV counts one piece of evidence as two votes.
- **A noisy LF erases labels through ties.** One correct vote plus one wrong vote = tie = abstain: the noisy source does not create a wrong label, it *destroys* a right one.

### 2.5 Distant Supervision

**Distant supervision** (Mintz et al. 2009, originally for relation extraction) aligns facts from an external KB to unlabeled sentences automatically. The **alignment assumption**:

> If two entities stand in relation $r$ in the KB, any sentence mentioning both expresses $r$.

Example: KB contains *(Schrems, litigant_in, Case C-311/18)*; every sentence mentioning both is labeled `litigant_in` - including *"Schrems commented on press coverage of Case C-311/18"*, which expresses no such relation.

Three structural failure modes:

| Failure | What goes wrong | Example |
|---|---|---|
| **Context mismatch** | the pair is related in the KB, but this sentence does not say so | the press-coverage sentence above |
| **Entity ambiguity** | the surface name matches a KB entity, but refers to something else | *Court* the institution vs *court* in a sports article |
| **KB incompleteness** | true entities missing from the KB are treated as negatives | a newly created agency labeled as background text |

Conclusion: distant supervision is a **high-coverage, high-noise** label source - one more LF, never ground truth. For entity typing (as in the notebook) the "relation" collapses to *"this span is an instance of type T in the KB"*.

## 3. Active Learning: Spending Expert Time Well

**Active learning (AL)** (Lewis and Gale 1994; Settles 2009) replaces random annotation with **querying**: the model chooses which unlabeled items the expert (the *oracle*) should label next. Pool-based loop:

```
train model on labeled set L
repeat:
    score every item in unlabeled pool U
    pick a batch B of the most informative items
    ask the oracle for gold labels of B
    L <- L + B ; U <- U - B ; retrain
```

### 3.1 Uncertainty Sampling

Query the items on which the current model is least sure. With predicted class distribution $p(y \mid x)$ over $K$ classes and $\hat{y}_1, \hat{y}_2$ the top two classes:

| Measure | Formula | Query items with | Range |
|---|---|---|---|
| **Entropy** | $H(x) = -\sum_{k} p(y_k \mid x) \ln p(y_k \mid x)$ | **highest** $H$ | $[0, \ln K]$ |
| **Margin** | $M(x) = p(\hat{y}_1 \mid x) - p(\hat{y}_2 \mid x)$ | **smallest** $M$ | $[0, 1]$ |
| **Least confidence** | $LC(x) = 1 - p(\hat{y}_1 \mid x)$ | **highest** $LC$ | $[0, 1 - 1/K]$ |

Entropy uses the whole distribution; margin only the top two; least confidence only the top one. (The source phrases the third as "inverse confidence of the highest class probability" - the standard form is $1 - \max_k p$.)

**Worked example** (the lecture's two spans, $K = 3$, natural log, recomputed):

| Span | $p$ (PROVISION, COURT, OTHER) | Entropy | Margin | Least confidence | Decision |
|---|---|---|---|---|---|
| A | 0.96, 0.02, 0.02 | $0.039 + 0.078 + 0.078 \approx 0.196$ | 0.94 | 0.04 | skip |
| B | 0.39, 0.34, 0.27 | $0.367 + 0.367 + 0.354 \approx 1.088$ | 0.05 | 0.61 | **query** |

Span B's entropy is 99% of the maximum $\ln 3 \approx 1.099$: the model is essentially guessing. All three measures agree here; they diverge on distributions like $(0.5, 0.5, 0)$ vs $(0.4, 0.3, 0.3)$, where margin prefers the first and entropy the second.

### 3.2 Why Pure Uncertainty Is Not Enough

Top-$k$ uncertainty tends to pick **near-duplicates** (five similar person names, or five spans from the same paragraph): the expert labels the same lesson five times. Good batch strategies combine:

| Criterion | Question | Typical implementation |
|---|---|---|
| **Uncertainty** | is the model unsure here? | entropy / margin |
| **Diversity** | are the batch items different from each other? | maximize pairwise distance (e.g. cosine in TF-IDF space), clustering, core-set |
| **Representativeness** | does the item stand for many others? | prefer dense regions of feature space (density-weighted uncertainty) |

Representativeness guards against the opposite trap: uncertainty also loves **outliers** (garbled OCR, one-off strings) that teach the model nothing transferable.

A structural caveat (high): uncertainty sampling only helps if the model's uncertainty is *informative*. A model trained on very little data is uncertain **everywhere**; ranking by entropy then behaves almost like random sampling. This is exactly what the notebook shows (Section 6).

### 3.3 Weak Supervision vs Active Learning

They solve **different bottlenecks** and are complementary:

| | Weak supervision | Active learning |
|---|---|---|
| Decides | *which labels to create* | *which examples to annotate* |
| Output | large, cheap, noisy training set | small, expensive, trusted training set |
| Uses | existing knowledge | expert time |

## 4. Evaluating a Low-Resource Pipeline

A single final F1 hides where the system fails. Track the whole loop:

$$
\text{Pipeline Performance} = f(\text{LF Coverage}, \text{LF Overlap}, \text{LF Conflict}, \text{Model F1}, \text{Expert Cost})
$$

| Dimension | Measures | Needs gold? |
|---|---|---|
| **Coverage** | share of candidates with at least one non-abstain label | no |
| **Overlap and conflict** | how often sources agree / contradict | no |
| **Precision and recall** | extraction accuracy on an isolated gold test set ([[Annotation and Evaluation of Information Extraction]]) | yes |
| **Calibration** | do predicted probabilities match observed accuracy? (matters because AL relies on them) | yes |
| **Learning curves** | F1 vs number of expert annotations | yes |
| **Cost per gain** | marginal F1 gain per hour of expert time | yes |

A learning curve or a cost-per-gain figure is only meaningful against a **baseline with the same budget** (random sampling) and on the **same fixed test set** before and after each round.

### 4.1 Gold-Set Isolation

| Set | Size | Built by | Used for |
|---|---|---|---|
| **Weakly labeled pool** | large | LFs + aggregation | training only |
| **Annotation pool** | medium | unlabeled | AL queries |
| **Trusted gold set** (dev + test) | small | experts | LF diagnosis (dev), final evaluation (test) |

**Critical constraint**: never tune LFs, thresholds or hyperparameters against the final test set. Every LF you rewrite after looking at test errors leaks test information into the system design, and the reported score stops measuring generalization. Tune on a **separate dev set**.

## 5. The Hybrid Closed-Loop Architecture

```
Unlabeled text corpus
      |
      v
Labeling functions (rules, dictionaries, distant KB, heuristics)
      |
      v
Label aggregation (majority vote / probabilistic label model)
      |
      v
Noisy weak training set
      |
      v
Discriminative model (TF-IDF + LR, or a Transformer)
      |
      v
Active-learning query strategy (uncertainty + diversity)
      |
      v
Expert verification (oracle labels)
      |
      v
Trusted training set --> retrain the model (and revise the LFs) --> loop
```

Why train a discriminative model at all, if the LFs already label the data? Because the model sees **features the LFs never looked at** (context n-grams, preceding prepositions, verbs like *ruled*), so it can label candidates on which every LF abstains - the generalization step of Section 2.1.

### 5.1 Domain Instantiations

| Entity class | Legal supervision source | Example |
|---|---|---|
| Provision | regex | *Article 46(1)* |
| Legal act | ELI / act dictionaries | *Regulation (EU) 2016/679* |
| Court | authority lists | *Court of Justice* |
| Legal topic | SKOS terminologies / EuroVoc | *right to erasure* |
| Person, organization | gazetteers + context rules | *Maximillian Schrems*, *European Commission* |

Biomedical analogue: genes, diseases and drugs via terminology/ontology alias dictionaries; measurements and mutation notations via rule grammars; known gene-disease associations via distant links to curated databases.

### 5.2 Seven-Step Project Recipe

1. **Define the target** - exact boundaries and definitions of each entity/relation class.
2. **Inventory knowledge** - rules, dictionaries, gazetteers, KBs, legacy models.
3. **Write weak sources** - LFs that prefer abstention to forced wrong guesses.
4. **Diagnose weak labels** - coverage, overlap, conflict matrix, systematic biases (including: *is every class, especially the negative one, ever emitted?*).
5. **Train and evaluate a baseline** - aggregate, train, measure F1 on separate gold data.
6. **Query experts** - AL plus error analysis to collect targeted trusted labels.
7. **Iterate** - revise LFs and model, without touching the final test set.

## 6. Case Study: Legal Span Classification

The companion notebook runs the whole loop on a toy legal dataset. Detailed walkthrough and numbers in [[Low-Resource Information Extraction - Notebook]]; the essentials:

- **Task**: span classification (spans are given, not detected), 44 spans, 7 classes: `PROVISION`, `LEGAL_ACT`, `COURT`, `PERSON`, `ORGANIZATION`, `LEGAL_TOPIC`, `NONE`. Pre-specifying spans isolates the supervision layer from boundary detection ([[Advanced Named Entity Recognition]] discusses the span-classification formulation).
- **Sources**: eight LFs in four families - regex rules, gazetteers, a mock KB (distant supervision) and a deliberately noisy heuristic (`capitalized_org_guess`: every all-capitalized multi-word span -> `ORGANIZATION`).
- **Aggregation**: majority vote, tie -> abstain.
- **End model**: TF-IDF (word 1-2 grams over `span [CTX] context`) + class-balanced logistic regression.
- **AL**: one round, top-5 entropy, simulated oracle, retrain.

The illustrative label matrix of the lecture:

| Span | Rule | Dictionary | Distant KB | Heuristic | MV label |
|---|---|---|---|---|---|
| *Article 46(1)* | `PROVISION` | - | - | - | `PROVISION` |
| *Regulation (EU) 2016/679* | `LEGAL_ACT` | - | `LEGAL_ACT` | - | `LEGAL_ACT` |
| *Maximillian Schrems* | - | `PERSON` | `PERSON` | `ORGANIZATION` | `PERSON` (2 vs 1) |
| *personal data* | - | `LEGAL_TOPIC` | `LEGAL_TOPIC` | - | `LEGAL_TOPIC` |

(`-` = abstain. The lecture assigns the *Regulation* vote to the dictionary column; in the notebook it comes from the `legal_act_pattern` rule - corrected here.)

What the re-run of the notebook actually shows:

| Finding | Number | Lesson |
|---|---|---|
| Weak labels are precise | 96.6% accuracy on covered rows | the LFs are good teachers... |
| ...but cover little | 65.9% coverage; **0** `NONE` and **1** `PERSON` training example | ...with systematic blind spots |
| End model is weak | 35.7% test accuracy | **coverage gaps, not label noise**, are the bottleneck |
| The noisy heuristic causes ties, not errors | 6 correct labels lost | a bad LF can hurt by *erasing* |
| Fixing the heuristic | aggregate coverage 65.9% -> 79.5%, test accuracy 35.7% -> 42.9% | lower coverage of one LF can **raise** aggregate coverage |
| AL "gain" 35.7% -> 55.6% | first model also scores 55.6% on the same 9 rows | an **evaluation artefact**, not a gain |

## 7. From Teaching Pipeline to Production

| Teaching component | Production equivalent | Function |
|---|---|---|
| Given candidate list | neural span proposer / token classifier | find entity boundaries |
| Majority vote | probabilistic label model (Snorkel) | estimate source accuracies and dependencies |
| Mock KB | linked-data graphs (ELI, ECLI, EuroVoc, domain KGs) | authoritative identifiers and relations |
| TF-IDF + logistic regression | domain-adapted Transformer (Legal-BERT, RoBERTa) ([[Fine-Tuning and Domain Adaptation]]) | contextual representations |
| Simulated oracle | annotation UI (e.g. Label Studio) | collect expert labels |
| Entropy-only query | hybrid acquisition (uncertainty + core-set) | maximize information per annotation |

Take-home: the efficient use of **existing knowledge and expert effort** matters more than the choice of any single technique.

## 8. Source Reconciliation

Where `raw/ATA_L16.md` (theory) and the notebook analysis report disagree, the report wins: it is based on a re-execution of the code.

| Theory source claims | Notebook evidence | Resolution |
|---|---|---|
| retraining after AL "yields improved classification accuracy" | 55.6% after AL vs 55.6% for the first model on the same 9 rows; identical predictions | **no measurable gain**; the jump from 35.7% is caused by removing 5 hard rows from the test subset (stated) |
| AL selects from "all unlabeled candidate spans in the pool" | the pool is the test set itself | simplification acknowledged by the notebook authors; pre/post scores are not comparable |
| four LFs: regex, dictionary, distant KB, heuristic | eight LFs in four families (3 rules, 3 gazetteers, 1 KB, 1 heuristic) | the four are *families* |
| *Regulation (EU) 2016/679* voted by the dictionary | voted by `legal_act_pattern` (rule) + KB | rule, not dictionary |
| distant KB as an independent source | all 9 KB entries are also matched by a rule or gazetteer | KB adds **no coverage**, only a correlated second vote |
| active learning after Settles (2011) | notebook cites Settles (2009), *Active Learning Literature Survey* | both exist; the 2009 survey is the standard reference for the strategies listed (medium) |

## 9. Exam Cheat Sheet

| Concept | One-line definition | Classic pitfall |
|---|---|---|
| Low-resource IE | knowledge exists, gold labels do not | treating "low-resource" as "no knowledge" |
| Labeling function | candidate -> label or `ABSTAIN` | LFs that never abstain |
| Coverage | share of candidates with a non-abstain vote | mistaking coverage for accuracy |
| Conflict | active LFs disagree | ignoring ties (MV abstains -> lost labels) |
| Majority vote | equal-weight vote | double-counting correlated sources |
| Label model | learns LF accuracies from agreements, no gold | needs overlap to estimate anything |
| Distant supervision | KB facts projected onto text | context mismatch, ambiguity, KB incompleteness |
| Uncertainty sampling | query highest entropy / smallest margin | near-duplicates, outliers, uniform posteriors |
| Diversity / representativeness | batch items differ and stand for many | - |
| Gold isolation | separate train / annotation / dev / test | tuning LFs on the test set |
| Negative class | `NONE`, usually the largest | no LF ever emits it -> end model cannot predict it |

## 10. Review Questions

1. Why is "low-resource" not the same as "no domain knowledge"? Name four forms knowledge can take.
2. Explain the difference between a regex used for direct extraction and the same regex used as weak supervision. Which one can find a phrasing the regex does not match, and why?
3. Why is abstention the key design principle of a labeling function?
4. Define coverage, overlap and conflict. Which of them can be measured without gold labels? What about LF accuracy?
5. Give two ways majority vote can go wrong that a probabilistic label model is designed to fix.
6. State the distant-supervision alignment assumption and its three failure modes, with an example each.
7. Compute entropy, margin and least confidence for $p = (0.5, 0.3, 0.2)$. (Answer: $H \approx 1.030$, $M = 0.2$, $LC = 0.5$.)
8. Why can pure uncertainty sampling waste annotation budget? Which two criteria fix it?
9. In the notebook, weak labels are 96.6% accurate but the model reaches 35.7%. Explain.
10. Why is the reported AL improvement from 35.7% to 55.6% not a real improvement? What experimental design would make it measurable?

## Related

- [[Low-Resource Information Extraction - Notebook]] - companion walkthrough of the L16 notebook
- [[Legal Information Extraction and Knowledge Graphs]] - Lecture 14: the legal rules, gazetteers, ELI/ECLI/EuroVoc reused here as weak sources
- [[Automatic Term Extraction]] - Lecture 15: same legal domain, knowledge resources as evidence not filters
- [[Advanced Named Entity Recognition]] - span classification and the structural `NONE` imbalance
- [[Knowledge Resources for Text Analytics]] - gazetteers, terminologies, KBs as supervision inventory
- [[Annotation and Evaluation of Information Extraction]] - P/R/F1 and macro averaging used to evaluate the end model
- [[Classical Relation Extraction]] - Lecture 17: rules, KB distant labels, weak supervision and active learning applied to relation pairs

## Sources

- [[ATA_L16]] (AY 2026/2027)
- [[ATA_L16_notebook]] (AY 2026/2027)
