---
type: course-note
date: 2026-12-01
tags:
  - course
  - advanced-text-analytics
  - relation-extraction
  - information-extraction
  - bootstrapping
  - distant-supervision
  - open-ie
  - legal-nlp
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L17_Relation_Extraction_I.pdf]]"
  - "[[ATA_L17_Relation_Extraction_I_Notebook_Walkthrough.pdf]]"
  - "[[ATA_L17_Chapter20_Walkthrough.pdf]]"
  - "Jurafsky & Martin, Speech and Language Processing (3rd ed.), Chapter 20, sections 20.1-20.2.6"
ai-first: true
---

## For Future Agent

Study note for the [[Advanced Text Analytics]] course (Lecture 17, *Relation Extraction I: from entities to relations*) on **classical relation extraction (RE)**: turning entity mentions into typed, directed edges `(source, RELATION, target)`. Covers relation schemas and type constraints, directionality, relation type vs instance, candidate generation ($n(n-1)$ ordered pairs) vs classification (`relation` vs `NO_RELATION`), gold relation vs gold entity annotation, linguistic traps (passive, negation, hypothetical, modality, coordination), and the five method families of textbook Chapter 20 - patterns (Hearst), feature-based supervised classification (shortest dependency path, entity markers), bootstrapping (semantic drift), distant supervision (bags, KB incompleteness), Open IE (predicate boundaries) - plus tuple-level evaluation, pipeline error propagation, pipeline vs joint extraction and sampled precision when no exhaustive gold exists. Created 2026-12-01 from the L17 slides and the two notebook-walkthrough PDFs; a Source Reconciliation section fixes the slide-20 count and flags the in-sample rule score. Runnable walkthroughs: [[Classical Relation Extraction - Notebook]]. Lecture 18 replaces the hand-built features with contextual neural encoders.

## 1. From Entities to Relations

Named entity recognition ([[Advanced Named Entity Recognition]]) produces **nodes**: mentions and their types. It says nothing about how those entities interact. **Relation extraction (RE)** adds **typed, directed edges** between mentions:

```text
entity mentions          relation                  structured fact
Rule A, Rule B, Rule C   Rule A --CITES--> Rule B  (Rule A, CITES, Rule B)
```

RE asks whether a **pair of mentions** participates in a **predefined semantic relation**, and often in **which direction**. The output is a typed tuple over entity mentions:

$$
(\text{source} = \text{Rule A},\ \text{relation} = \texttt{CITES},\ \text{target} = \text{Rule B})
$$

In *"Rule A cites Rule B and discusses Rule C."*, Rule C **is** an entity mention but is **not** part of the gold `CITES` relation. Being an entity does not make a mention an argument.

### 1.1 Three Layers of Information Extraction

| Layer | Question | Output | Course note |
|---|---|---|---|
| **NER** | which mentions exist, of what type? | spans + types | [[Annotation and Evaluation of Information Extraction]] (BIO, span F1) |
| **Normalization** | which canonical concept does a mention denote? | concept IDs | [[Biomedical Named Entity Recognition and Concept Normalization]] |
| **Relation extraction** | which semantic links hold between mentions/concepts? | typed tuples | this note |

Worked example: *"The Court interpreted Article 46(1) of the GDPR."*

- NER: `Court`, `Article 46(1)`, `GDPR`
- RE: `Court --INTERPRETS--> Article 46(1)` and `Article 46(1) --PART_OF--> GDPR`

A **knowledge graph needs both the nodes and the edges**. This is exactly the gap left open in [[Legal Information Extraction and Knowledge Graphs]], where the extracted entities were real but relations like `ex:interprets` were asserted by hand: RE is the step that populates them automatically.

## 2. The Relation Schema

### 2.1 Labels Come With Argument Types

A relation label is meaningful **only together with its permitted arguments**. The schema is defined **before** any model is trained:

| Relation | Permitted source -> target | Direction |
|---|---|---|
| `CITES` | Rule -> Rule, Case -> Case | asymmetric |
| `INTERPRETS` | Court / Case -> Provision | asymmetric |
| `PART_OF` | Provision -> Legal act | asymmetric |
| `FOUNDED` (notebook) | PERSON -> ORG | asymmetric |
| `HUB_AT` (notebook) | airline -> airport | asymmetric |
| `IS_A` (Hearst) | hyponym -> category | asymmetric |

**Type constraints are not mere post-processing**: they shrink the candidate space and encode domain knowledge (Section 3.2).

### 2.2 Directionality and Argument Roles

For most relations, swapping the arguments changes the meaning:

$$
\texttt{CITES}(A,B) \neq \texttt{CITES}(B,A)
$$

- **Symmetric** relations: e.g. `COREFERS_WITH` - the order is irrelevant.
- **Asymmetric** relations: `CITES`, `PART_OF`, `TREATS`, `CAUSES` - the order **is** the fact.

Direction is therefore **part of the target tuple**, not a formatting choice. Argument roles follow the **semantics**, not the surface order: in *"Rule D is cited by Rule E"* the citing rule (source) is E even though D comes first.

### 2.3 Relation Type vs Relation Instance

| Concept | What it is | Example |
|---|---|---|
| **Relation type** | a semantic category defined by the task (a class) | `CITES` |
| **Relation instance** | one concrete extracted tuple (a member of the class) | `(Rule A, CITES, Rule B)`, `(Rule E, CITES, Rule D)`, `(Rule L, CITES, Rule N)` |

Supervised RE learns to decide **which candidate entity pair instantiates which relation type**.

## 3. RE as Candidate-Pair Classification

The classical formulation breaks RE into steps whose intermediate objects are all visible:

```text
1 MENTIONS        2 CANDIDATES        3 FEATURES               4 CLASSIFIER
NER / gold spans  ordered pairs       context representation   relation / NO_RELATION
```

Strictly, steps 2-4 are **relation classification** over candidate pairs; **relation extraction** additionally includes finding the mentions themselves (step 1).

### 3.1 Candidate Generation

Once mentions are known, enumerate every **ordered** pair of distinct mentions in the same sentence. With $n$ mentions:

$$
\#\text{candidates} = n(n-1)
$$

For *"Rule A cites Rule B and discusses Rule C."* ($n = 3$): $(A,B), (A,C), (B,A), (B,C), (C,A), (C,B)$ - six candidates, each then classified as `CITES` or `NO_RELATION`.

```python
from itertools import permutations
for source, target in permutations(spans, 2):     # compact form
    candidates.add((source, "CITES", target))

for source in spans:                               # equivalent nested loops
    for target in spans:
        if source != target:
            candidates.add((source, "CITES", target))
```

The two loops do **not** mean two tasks: they are one enumeration of all source-target combinations. Ordered pairs (permutations, not combinations) are what make **direction explicit**: $(A,B)$ and $(B,A)$ are two separate classification instances. For a symmetric relation one could use unordered pairs ($n(n-1)/2$).

> **Key distinction.** Candidate generation says *"this pair could be classified"*. It does **not** say the relation is present. Generating $(A,C)$ does not claim that A cites C; it only creates an instance for the classifier to decide. Treating every generated pair as a predicted relation is the most common conceptual mistake (and is exactly the "all pairs" baseline in the notebook, which scores perfect recall and poor precision).

### 3.2 Type Constraints Reduce the Candidate Space

Domain knowledge eliminates impossible pairs **before** classification:

```text
ALL PAIRS                SCHEMA                     VALID CANDIDATES
PERSON -> PERSON         INTERPRETS:                COURT -> PROVISION
PERSON -> PROVISION      COURT / CASE -> PROVISION  CASE  -> PROVISION
PROVISION -> COURT
COURT -> PROVISION ...
```

Trade-off:

| Effect | Why |
|---|---|
| + efficiency | fewer pairs to represent and classify |
| + fewer false positives | type-impossible pairs can never be predicted |
| - possible recall loss | an **overly strict** constraint (or a wrong NER type) silently removes true relations |

Notebook illustration: in *"Mira founded Orchid Press in Lyon."* there are 3 mentions and 6 ordered pairs, but only `Mira -> Orchid Press` passes the PERSON-ORG filter. The type check makes a pair **eligible**; the gold annotation says whether it **holds**.

### 3.3 The Negative Class: `NO_RELATION`

Most candidate pairs do **not** instantiate the target relation. For the running sentence: $(A, \texttt{CITES}, B)$ is positive; $(A, \texttt{CITES}, C)$ and $(B, \texttt{CITES}, A)$ are negatives. The classifier therefore learns **both which relation holds and when no target relation holds**.

**Class imbalance** is the norm: in the 16-sentence toy corpus, 44 candidates contain 13 `CITES` and 31 `NO_RELATION` (70%). The same structural imbalance appeared for span classification (the `NONE` class) in the advanced NER lecture. With $k$ relation types the task becomes $(k+1)$-way classification; `NO_RELATION` stays a real, usually dominant, class.

### 3.4 Gold Annotation Is at Relation Level

| Annotation | Tells us | Example |
|---|---|---|
| **Entity annotation** | which mentions exist | Rule A, Rule B, Rule C |
| **Relation annotation** | which pair has which relation | `(Rule A, CITES, Rule B)` |

A list such as `[("A", "B")]` in the toy data is the **gold relation pair**, not the gold entity list. Gold tuples are keyed as `(sentence_id, source, relation, target)`: the sentence ID matters because the same label (e.g. Rule A) can recur in different sentences.

## 4. Linguistic Phenomena That Make RE Hard

Even a single relation (`CITES`) exposes the core difficulties:

| Sentence | Gold | Phenomenon | Why it is hard |
|---|---|---|---|
| Rule A cites Rule B. | A -> B | active | the easy case: `SOURCE + cites + TARGET` |
| Rule D is cited by Rule E. | E -> D | **passive** | surface order is the reverse of argument order |
| Rule F does not cite Rule G. | none | **negation** | the trigger word *cite* is present, the fact is denied |
| If Rule H cites Rule I, a notice follows. | none | **hypothetical** | condition, not an assertion |
| Rule W may cite Rule X in a future amendment. | none | **modality** | possibility, not fact |
| Rule S mentions Rule T without citing it. | none | **negated scope** | *citing* appears but is negated by *without* |
| Rule L and Rule M both cite Rule N. | L -> N, M -> N | **coordination** | one sentence, two relation instances |
| Rule J refers to Rule K. / Rule Y relies on Rule Z. | J -> K, Y -> Z | **lexical variation** | the same relation with different verbs |
| Rule A cites Rule B and discusses Rule C. | A -> B only | **distractor mention** | C co-occurs but is not an argument |

Relation meaning depends on **context, scope and argument order** - not just on the presence of a trigger word.

### 4.1 Multiple and Overlapping Relations

RE is **not** one-label-per-sentence. The unit of prediction is the **candidate pair**, so one sentence can yield several tuples (coordination above). One pair can also, in a multi-relation schema, carry more than one relation type (e.g. a provision that both `CITES` and `AMENDS` another) - then a multi-label rather than a single softmax decision is needed.

### 4.2 Sentence-Level vs Document-Level Relations

| Level | Example | Difficulty |
|---|---|---|
| **Sentence-level** | "Rule A cites Rule B." | both arguments and the cue are local |
| **Document-level** | sentence 1 introduces a case; sentence 4 mentions the provision it interprets | crosses sentence boundaries: needs **coreference** and wider context |

Lecture 17 stays at sentence level; document-level RE adds coreference and context problems.

## 5. Method Families: Who Supplies the Predicate?

Textbook Chapter 20 organizes RE methods by a single question: **who supplies the predicate, and what counts as evidence?**

| Family | Predicate supplied by | Evidence | Labels needed | Main risk |
|---|---|---|---|---|
| **Hand-written patterns** | the pattern author | a lexico-syntactic match | none | low recall, brittle |
| **Supervised classification** | the annotator (fixed schema) | features of the candidate pair | many labeled pairs | annotation cost, unseen phenomena |
| **Bootstrapping** | a few seed pairs | contexts shared with known pairs | a handful of seeds | **semantic drift** |
| **Distant supervision** | an existing knowledge base | co-occurrence of a KB pair | none (KB instead) | context mismatch, KB incompleteness |
| **Open IE** | **the sentence itself** | the phrase between the arguments | none | predicate boundaries, lost qualifiers, no schema |

### 5.1 Lexico-Syntactic Patterns

Relations are often expressed by **explicit lexical or syntactic patterns**: `SOURCE cites TARGET`, `TARGET is cited by SOURCE`. Rules are **interpretable baselines**, and their errors are visible.

**Hearst patterns** (Hearst 1992) extract **hyponymy (`IS_A`)** and connect **common-noun concepts**, not only named entities:

$$
\text{NP}_0 \text{ such as } \text{NP}_1, \ldots, (\text{and}|\text{or})\ \text{NP}_n \;\Rightarrow\; \forall i:\ \texttt{IS\_A}(\text{NP}_i, \text{NP}_0)
$$

In *"wetland birds such as herons and bitterns"* the **category occurs first but is the second argument**: `(herons, IS_A, wetland birds)`, `(bitterns, IS_A, wetland birds)`. Other classical Hearst constructions: *such NP as NP*, *NP, including NP*, *NP, especially NP*, *NP and other NP*, *NP or other NP*.

Limits:

- **Coverage**: *"herons and bitterns are wetland birds"* expresses the same membership with another construction; a single pattern does not match it. A **failure to match is an abstention**, not a negative judgment.
- **Phrase boundaries**: a toy rule assuming two single-word hyponyms breaks on *"grey herons and little bitterns"*; real extractors need NP chunking and coordination analysis.
- **Scope**: a rule that fires on *cites* also fires on *does not cite* unless negation/hypothesis/modality is explicitly handled (the notebook baseline abstains on a hand-listed set of cues).

### 5.2 Feature-Based Supervised Classification

Represent each candidate pair with **evidence from the sentence**, turn it into a feature vector, and train a classifier (logistic regression, SVM, ...):

| Family | Features |
|---|---|
| **Entities** | argument types, order (is E1 before E2?), distance |
| **Lexical** | tokens between the arguments, verbs, n-grams |
| **Syntactic** | dependency path, grammatical roles |
| **Context** | negation, modality, clause cues (*if*, *without*) |

Notebook feature example for the passive *"Vale Press was founded by Omar."* (candidate `(Omar, Vale Press)`): `direction=reverse, reverse:was, reverse:founded, reverse:by`. The direction feature lets the classifier learn that a passive gap (`was ... by`) with reversed order still yields the semantic order `FOUNDED(Omar, Vale Press)`.

#### Shortest Dependency Path

The **shortest path between the two arguments in the dependency tree** (see dependency grammar in [[NLP Linguistic Structures and Annotation]]) is a compact representation of the relation context (Bunescu & Mooney 2005):

$$
\text{Court} \xleftarrow{\ \text{nsubj}\ } \text{interpreted} \xrightarrow{\ \text{obj}\ } \text{Article 46(1)}
$$

The path keeps the **predicate** (*interpreted*) and the **argument roles** (subject vs object) and drops material that does not connect the two entities (*the*, *of the GDPR*). Earlier, Zelenko et al. (2002) used **kernel methods** over parse structures for RE; Bunescu & Mooney made the shortest path itself the kernel input.

#### Marking the Two Arguments

The classifier must know **which two mentions define the current candidate**, especially when the sentence contains others. **Entity markers** wrap the source and target:

```text
Original:   Rule A cites Rule B and discusses Rule C.
Pair (A,B): [E1] Rule A [/E1] cites [E2] Rule B [/E2] and discusses Rule C.
Pair (B,A): [E2] Rule A [/E2] cites [E1] Rule B [/E1] and discusses Rule C.
```

The same sentence is **re-marked once per candidate**. `[E1]` always marks the source and `[E2]` the target, so direction is encoded in the input. This idea carries straight into Transformer-based relation classification (Baldini Soares et al. 2019, *Matching the Blanks*) in Lecture 18.

#### Data Split by Sentence

Split **sentence IDs first**, then collect their candidates. Splitting candidate rows at random would put pairs from the same sentence into both train and test, leaking the lexical context and inflating scores.

### 5.3 Semi-Supervised Bootstrapping

Start from a few **seed pairs** and alternate:

```text
seed tuples --(find sentences containing them)--> patterns
patterns    --(find new pairs matched by them)--> more tuples --> repeat
```

Example for `HUB_AT(airline, airport)` with seed `(Meridian Air, Larch Airport)`:

| Round | Patterns induced | New pairs |
|---|---|---|
| 1 | *operates a hub at* | (Vale Air, Elm Airport) |
| 2 | + *flies to* (Vale Air also flies to Elm Airport) | (Orchid Air, Bay Airport) - **wrong**: a destination, not a hub |
| 3 | + *offers weekend trips to* | (Ash Air, Reed Airport) - wrong, inherited from the round-2 error |

This is **semantic drift**: a correct pair that also occurs in a *non-relation* context imports a pattern for a **different** relation, and every later round amplifies the error. Countermeasures in production bootstrapping (e.g. Snowball): **score patterns and tuples** (confidence based on how many known-good vs unknown/bad pairs a pattern retrieves) and promote only high-confidence ones; cap iterations; human review of new patterns.

### 5.4 Distant Supervision

Use an **existing knowledge base** to label training sentences automatically (Mintz et al. 2009; the mechanism and its failure modes are introduced in [[Low-Resource Information Extraction]]):

> If a pair $(e_1, e_2)$ is in the KB under relation $r$, label every sentence where both co-occur as a weak positive for $r$.

| Sentence | KB match | Actually asserts founding? |
|---|---|---|
| Mira founded Orchid Press. | yes | yes |
| Mira visited Orchid Press. | yes | **no** - false positive weak label |
| Nora reviewed Elm Press. | yes | **no** - false positive weak label |
| Omar founded Vale Press. | **no** | yes - a positive the KB misses |

Key ideas:

- **Bags**: group all sentences mentioning the same entity pair. The **multi-instance ("at least one") assumption** relaxes "every sentence expresses $r$" to "at least one sentence in the bag expresses $r$". Mira's bag satisfies it (1 of 2 sentences); **Nora's bag does not** (her only sentence is a review) - grouping mentions does not guarantee the bag contains supporting evidence.
- **KB incompleteness**: Omar's pair is absent from the KB, yet the sentence is positive. A **missing fact cannot establish a negative label** (the closed-world assumption is unsafe).
- **Contrast with bootstrapping**: bootstrapping **expands** its seed set iteratively; distant supervision uses an existing, fixed KB to **label training evidence** once, and then a classifier is trained on that evidence.

### 5.5 Open Information Extraction

In a fixed schema we **choose the predicate (`FOUNDED`) before reading** the sentence. In **Open IE** (TextRunner, ReVerb) **the sentence supplies the predicate phrase**: the output is `(arg1, relation phrase, arg2)` with no predefined inventory.

The core design issue is the **predicate boundary**:

| Sentence | Truncated predicate | Full predicate | Problem |
|---|---|---|---|
| Nora took responsibility for the archive. | *took* | *took responsibility for* | **uninformative** extraction: *took* loses the meaning carried by the noun phrase |
| Mira may have founded Orchid Press. | *founded* | *may have founded* | dropping the **modal** turns a tentative claim into an assertion |
| Meridian Air operates a hub at Larch Airport. | *operates* | *operates a hub at* | light verb + noun + preposition is the real predicate |

ReVerb addresses this with a **syntactic constraint** (the relation phrase must be a verb, a verb + preposition, or a verb + nouns/adjectives/adverbs + preposition, taking the longest match) and a **lexical constraint** (a relation phrase must occur with many distinct argument pairs in a large corpus, which filters over-specific phrases). Open questions an Open IE output always raises: which tuples can be **safely mapped** to a fixed relation inventory, and which **qualifiers** (modality, negation, time) must be kept.

## 6. Evaluation

### 6.1 Tuple-Level Precision, Recall and F1

Evaluate **predicted relation instances**, not sentences (the general P/R/F1 machinery is in the course evaluation note linked in Section 1.1). With directed tuples keyed by sentence:

$$
TP = |\text{Pred} \cap \text{Gold}|,\qquad FP = |\text{Pred} \setminus \text{Gold}|,\qquad FN = |\text{Gold} \setminus \text{Pred}|
$$

$$
P = \frac{TP}{TP+FP},\qquad R = \frac{TP}{TP+FN},\qquad F_1 = \frac{2PR}{P+R} = \frac{2\,TP}{2\,TP+FP+FN}
$$

An **exact mention-level match** requires the same sentence, the same relation type, the same source and the same target. For directional relations $(D, \texttt{CITES}, E)$ does **not** match $(E, \texttt{CITES}, D)$.

**Worked example (lecture):**

| Gold | Predicted | Outcome |
|---|---|---|
| (A, CITES, B) | (A, CITES, B) | TP |
| (E, CITES, D) | (D, CITES, E) | wrong direction -> **one FP and one FN** |
| (L, CITES, N) | (L, CITES, N) | TP |

$TP = 2$, $FP = 1$, $FN = 1$, so $P = R = F_1 = 2/3 \approx 0.67$. A direction error is penalized **twice**: once as a spurious tuple and once as a missed one (see Section 10).

When **several relation types** are evaluated together, report **micro** averaging (pool TP/FP/FN across types - dominated by frequent relations) and **macro** averaging (mean of per-type F1 - every relation weighs equally).

### 6.2 Pipeline Errors Propagate

A relation cannot be extracted if one of its arguments was missed:

```text
NER ERROR             NO CANDIDATE                     RE FALSE NEGATIVE
miss Article 46(1) -> Court -> Article 46(1) never  -> INTERPRETS missed
                      generated
```

Evaluate components **separately** when possible: entity detection quality, and relation classification **given gold entities** (an upper bound), alongside the end-to-end score.

### 6.3 When There Is No Exhaustive Reference Set

For large-scale (especially Open IE) output, nobody can list every true fact. Practical protocol:

1. collect the **distinct** proposed tuples (deduplicate repeated evidence for the same fact, otherwise frequent facts are over-weighted);
2. draw a **random sample**;
3. have a human judge each sampled tuple **against its evidence**;
4. report **sampled precision** (with its sample size).

This estimates **output precision only**. **Recall cannot be recovered** without information about the facts the system omitted (e.g. a separately annotated sample of documents, or pooled outputs of several systems for relative recall).

## 7. Pipeline vs Joint Extraction

| Design | How | + | - |
|---|---|---|---|
| **Pipeline** | 1. detect entities, 2. generate pairs, 3. classify relations | modular, interpretable, each step inspectable | **error propagation** from NER to RE |
| **Joint model** | predict entities and relations together | can **share evidence** between the two tasks | more complex training and decoding |

Lecture 17 uses the pipeline because every intermediate decision is visible.

## 8. Connection to Low-Resource IE

The supervision strategies of Lecture 16 apply directly to relations:

| Strategy | Relation version |
|---|---|
| **Rules** | *"X cites Y"* -> weak `CITES` label |
| **Knowledge base** | known linked entities -> distant labels (Section 5.4) |
| **Weak supervision** | combine noisy relation signals (labeling functions over pairs) |
| **Active learning** | ask experts about the most uncertain candidate **pairs** |

Low-resource RE is often **harder** than low-resource NER because the **number of candidate pairs grows quadratically** with the number of mentions ($n(n-1)$), and almost all of them are negatives.

## 9. Legal Transfer

For *"Rule A cites Rule B and discusses Rule C"*:

- mentions: Rule A, Rule B, Rule C (all type RULE);
- type-compatible directed candidates for `CITES` (Rule -> Rule): all $3 \cdot 2 = 6$ ordered pairs;
- gold `CITES` edges: only `A -> B` (`discusses` is a different relation, so `A -> C` is `NO_RELATION` for `CITES`).

Legal citation language is formulaic (*cites*, *refers to*, *pursuant to*, *as amended by*), so a **pattern baseline with scope handling** is a sensible first method (medium); a supervised classifier with entity markers follows once enough gold pairs exist, and distant supervision can reuse citation registries (e.g. CELEX/ELI links) as a KB.

## 10. Source Reconciliation

| # | Source claim | Issue | Correct reading |
|---|---|---|---|
| 1 | Slide 20 "Match" box: *2 correct, 1 wrong direction, 1 missed* | reads like 4 outcomes for 3 gold tuples | the "missed" tuple is $(E, \texttt{CITES}, D)$, missed **because** of the wrong-direction prediction: $TP=2, FP=1, FN=1$, $P=R=F_1=0.67$ |
| 2 | Notebook: rule baseline reaches $P=R=F_1=1.0$ | evaluated on the same 16 sentences the rules (and the abstention list *does not cite / if / may cite / without citing*) were written for | an **in-sample** score: it shows the rules are consistent with the corpus, not that they generalize (high) |
| 3 | Notebook TF-IDF model: errors on sentences 4 and 11 | the training split contains **no** hypothetical (*if*) or modal (*may*) example | the errors are expected: the model never saw the cue |
| 4 | Chapter 20 classifier: *"did not found"* predicted positive | none of *did / not / found* occurs in the 8 training documents | only `direction=forward` and the intercept fire: logit $0.586 - 0.294 = 0.292$, $p \approx 0.57$ -> positive (recomputed) |

## 11. Exam Cheat Sheet

| Concept | One-line answer |
|---|---|
| RE output | typed, directed tuple `(source, RELATION, target)` over mentions |
| NER vs RE | NER gives nodes, RE gives typed edges |
| Schema | relation labels + permitted argument types, fixed before training |
| Direction | $\texttt{CITES}(A,B) \neq \texttt{CITES}(B,A)$; roles follow semantics, not surface order |
| Candidates | all ordered pairs, $n(n-1)$; a candidate is **not** a prediction |
| Type constraints | fewer pairs and FPs, but can delete true relations if too strict |
| `NO_RELATION` | real and dominant class (70% in the toy corpus) |
| Gold | relation annotation (pairs) $\neq$ entity annotation (mentions) |
| Hard phenomena | passive, negation, hypothetical, modality, coordination, lexical variation |
| Features | entity (type/order/distance), lexical (between words), syntactic (dependency path), context (negation/modality) |
| Entity markers | `[E1]...[/E1]`, `[E2]...[/E2]` identify the pair and its direction |
| Hearst | *X such as Y and Z* -> `IS_A(Y, X)`; no match = abstain |
| Bootstrapping risk | semantic drift - score patterns/tuples before promotion |
| Distant supervision | KB pair co-occurs -> weak positive; bags + at-least-one; missing KB fact $\neq$ negative |
| Open IE | sentence supplies the predicate; keep full phrase and qualifiers |
| Evaluation | P/R/F1 on directed tuples; wrong direction = 1 FP + 1 FN |
| No exhaustive gold | sample distinct tuples -> precision only, recall unknown |
| Pipeline vs joint | modular/interpretable vs shared evidence/complex |

## 12. Review Questions

1. Why is NER not enough to build a knowledge graph? Give the GDPR example with both relations.
2. How many candidates do 4 mentions produce for an asymmetric relation? For a symmetric one? (Answer: 12; 6.)
3. Explain why generating the candidate $(A, C)$ does not claim that A cites C.
4. Give one benefit and one risk of type constraints.
5. For *"Rule D is cited by Rule E"*, what is the gold tuple? Which feature lets a classifier get the direction right?
6. Name four sentences in which the trigger *cite* appears but no `CITES` relation holds, and the phenomenon in each.
7. Write the Hearst *such as* pattern and the tuples it yields for *"mammals such as otters and badgers"*. Why does *"otters and badgers are mammals"* yield nothing?
8. Describe semantic drift with the airline example. What would happen if *flies to* were blocked? (Answer: no new pair after round 1; *offers weekend trips to* never appears, because it was induced from the drifted pair.)
9. Distinguish bootstrapping from distant supervision. Why can an absent KB fact not yield a negative label?
10. Why does *took* vs *took responsibility for* matter in Open IE? Why must *may have* be retained?
11. Gold $\{(A,B), (E,D), (L,N)\}$, predicted $\{(A,B), (D,E), (L,N)\}$: compute P, R, F1.
12. How can you estimate the quality of an Open IE system without an exhaustive gold set, and what can you **not** estimate?

## Related

- [[Classical Relation Extraction - Notebook]] - companion walkthrough of both L17 notebooks (CITES pipeline and Chapter 20 experiments)
- [[Knowledge Resources for Text Analytics]] - KBs and knowledge graphs as the target (and distant source) of extracted relations
- [[Fine-Tuning and Domain Adaptation]] - classification heads on contextual encoders, the representation Lecture 18 uses for RE
- [[Transformer and Joint Entity-Relation Extraction]] - Lecture 18: entity markers feed a fine-tuned Transformer; pipeline vs joint and end-to-end evaluation in depth
- [[RDF Data Model]] - cross-course bridge ([[Graph Databases]]): relation tuples as RDF triples

## Sources

- [[ATA_L17_Relation_Extraction_I.pdf]] (AY 2026/2027)
- [[ATA_L17_Relation_Extraction_I_Notebook_Walkthrough.pdf]] (AY 2026/2027)
- [[ATA_L17_Chapter20_Walkthrough.pdf]] (AY 2026/2027)
- Jurafsky, D., & Martin, J. H. *Speech and Language Processing*, 3rd ed. draft, Chapter 20, sections 20.1-20.2.6 - the chapter the Chapter 20 walkthrough follows (AY 2026/2027)
