---
type: course-note
date: 2026-12-09
tags:
  - course
  - advanced-text-analytics
  - relation-extraction
  - information-extraction
  - transformers
  - joint-extraction
  - span-based-models
  - legal-nlp
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L18_Relation_Extraction_II.pdf]]"
  - "Baldini Soares et al. (2019), Matching the Blanks (ACL)"
  - "Zhong & Chen (2021), A Frustratingly Easy Approach for Entity and Relation Extraction - PURE (NAACL)"
  - "Eberts & Ulges (2020), Span-based Joint Entity and Relation Extraction with Transformer Pre-training - SpERT (ECAI)"
  - "Wang et al. (2020), TPLinker (COLING)"
  - "Wadden et al. (2019), Entity, Relation, and Event Extraction with Contextualized Span Representations - DyGIE++ (EMNLP-IJCNLP)"
ai-first: true
---

## For Future Agent

Study note for the [[Advanced Text Analytics]] course (Lecture 18, *Relation Extraction II: Transformer and joint entity-relation models*). The task is the same as in Lecture 17, typed directed tuples `(source, RELATION, target)`, but hand-built features are replaced by **contextual Transformer representations**. The note covers:

- **relation classification** (gold entities given) vs **end-to-end extraction** (entities must be found);
- **entity markers**: untyped, typed and role-specific;
- three ways to build the **pair representation**;
- why candidate generation, type constraints and negative sampling survive the move to Transformers;
- **pipeline** Transformer RE (PURE) vs **joint** extraction, and the three architectural meanings of "joint";
- **span-based** joint models (SpERT) with the multi-task loss $L = L_{ent} + \lambda L_{rel}$;
- nested entities and overlapping triples, and **TPLinker** handshaking tagging;
- gold-entity vs predicted-entity **evaluation**, strict tuple matching, document-level RE (DyGIE++) and an error taxonomy;
- architecture selection and a four-step experimental progression.

Created 2026-12-09 from the L18 slide deck, with worked numbers recomputed by hand. The Source Reconciliation section records a DyGIE vs DyGIE++ citation mismatch found in the L12 notes (since corrected). Runnable walkthroughs: [[Transformer and Joint Entity-Relation Extraction - Notebook]]. Lecture 19 carries the same machinery into the biomedical domain.

## 1. From Lecture 17 to Lecture 18

**The task stays the same. What changes is the representation and the prediction architecture.**

| Stage | Lecture | Input -> output path |
|---|---|---|
| Classical RE | L17 ([[Classical Relation Extraction]]) | known entities -> candidate pairs -> rules / lexical features / supervised classifier |
| Transformer RE | L18 | entity-aware contextual representations -> relation classifier |
| Joint extraction | L18 | entities **and** relations detected in one coordinated model |

All three produce the **same output target**, typed tuples such as:

$$
(\text{Article 46},\ \texttt{APPLIES\_TO},\ \text{transfers to third countries})
$$

## 2. Two Different Problems Called "Relation Extraction"

| | **A. Relation classification** | **B. End-to-end entity-relation extraction** |
|---|---|---|
| Entities | already given (gold or from an upstream system) | **not** given |
| Input | sentence + one entity pair | raw text |
| Output | relation type or `NO_RELATION` | entities **+** relation tuples |
| Example | `[E1] Rule A [/E1] cites [E2] Rule B [/E2]` -> `CITES` | text -> {Rule A, Rule B} + (Rule A, CITES, Rule B) |
| What is measured | relation decisions only | entity detection **and** relation decisions together |

**Exam rule: never compare two systems' scores without checking which setting each one assumes.** A relation-classification F1 of 0.90 and an end-to-end F1 of 0.60 can come from systems of equal quality, because the end-to-end score also pays for every entity error (Section 11).

## 3. Transformer Relation Classification

### 3.1 The Architecture

```text
MARKED INPUT                                 TRANSFORMER                         RELATION HEAD
[E1] Rule A [/E1] cites [E2] Rule B [/E2] -> contextual token vectors h1..hn -> CITES / AMENDS / ... / NO_RELATION
```

The encoder learns contextual token vectors. A task-specific head turns an **entity-pair representation** into relation scores.

**Key difference from L17.** We no longer specify surface features by hand (e.g. "the token between the two mentions is *cites*", the shortest dependency path, ORDER/DIST tokens). The pretrained model already encodes syntax and semantics, and fine-tuning lets it learn which contextual patterns signal each relation.

### 3.2 Why Mark the Two Entities?

A sentence can contain several candidate pairs, and a Transformer sees the **whole sentence**. Without markers it cannot know which pair it is being asked about.

```text
Sentence: Rule A cites Rule B and discusses Rule C.

Pair 1: [E1] Rule A [/E1] cites [E2] Rule B [/E2] and discusses Rule C.  -> CITES
Pair 2: [E1] Rule A [/E1] cites Rule B and discusses [E2] Rule C [/E2].  -> NO_RELATION (for CITES)
```

The same sentence is re-encoded **once per candidate pair**, with different markers each time. This is the *entity marker* approach popularized by Baldini Soares et al. (2019, *Matching the Blanks*).

### 3.3 Marker Design Is Part of the Input Representation

| Marker style | Example | What it exposes |
|---|---|---|
| **Untyped** | `[E1] Article 46 [/E1] ... [E2] GDPR [/E2]` | entity **boundaries** and which mention is argument 1 vs 2 |
| **Typed** | `[PROVISION] Article 46 [/PROVISION] ... [ACT] GDPR [/ACT]` | boundaries **+ entity types** (gold or predicted) |
| **Role-specific** | `[SUBJ] Article 46 [/SUBJ] ... [OBJ] GDPR [/OBJ]` | boundaries **+ argument roles**, so **direction** is preserved |

Three properties to remember:

- markers make entity boundaries explicit;
- typed markers also inject entity types into the input. This is a strong signal, but in a pipeline the types come from an **upstream NER model**, so a type error becomes a corrupted input (medium);
- role-specific markers preserve direction: $(e_1, e_2)$ is not the same question as $(e_2, e_1)$.

**Direction is encoded by the roles, not by word order.** In *"Rule D is cited by Rule E"*, the gold source of `CITES` is Rule E, so Rule E receives `[E1]` even though Rule D occurs first.

**Markers are inputs, not labels.** `[E1]` says "this span is argument 1". It does not say anything about the relation.

### 3.4 Where Does the Relation Representation Come From?

| Option | How $r$ is built | Strength | Weakness |
|---|---|---|---|
| **[CLS] / pooled** | sentence-level vector after the markers have identified the pair | simplest; works with an off-the-shelf `AutoModelForSequenceClassification` | relation information is **compressed globally** into one vector |
| **Entity-marker states** | hidden states at `[E1]` and `[E2]` (marker start tokens), or tokens pooled inside each entity | makes the **two arguments explicit** | ignores words between the entities unless attention brought them in |
| **Entity + context** | entity vectors combined with the tokens **between / around** them | useful when **local context expresses the relation** (*cites*, *amends*) | more design choices (window, pooling) |

In Baldini Soares et al. (2019), concatenating the hidden states at the two **start markers** `[E1]` and `[E2]` was the strongest variant among those compared (high).

The classifier learns from **contextual representations** of the markers, not from the raw marker strings themselves.

### 3.5 A Simple Transformer Relation Classifier

For a candidate pair $(e_1, e_2)$:

$$
h_1, \dots, h_n = \text{Transformer}(x) \qquad
r = g(h_{e_1}, h_{e_2}, h_{\text{context}}) \qquad
P(y \mid x, e_1, e_2) = \text{softmax}(W r + b)
$$

Training minimizes **cross-entropy over relation labels, including `NO_RELATION`**:

$$
\mathcal{L}_{rel} = -\sum_{(x, e_1, e_2, y)} \log P(y \mid x, e_1, e_2)
$$

**The key architectural decision is how to build $r$ so that it represents *this specific* entity pair.**

### 3.6 Implementation Mechanics (Hugging Face)

The notebooks implement the [CLS]-based variant with `AutoModelForSequenceClassification`:

1. `tokenizer.add_special_tokens({"additional_special_tokens": ["[E1]", "[/E1]", "[E2]", "[/E2]"]})` adds 4 tokens. With a 30,522-token vocabulary the tokenizer size becomes **30,526**, so each marker stays one token instead of being split into `[`, `e`, `##1`, `]`.
2. `model.resize_token_embeddings(len(tokenizer))` adds 4 embedding rows. They start **untrained**: recent `transformers` versions initialize them from the mean and covariance of the old embeddings.
3. The classification head is **new and randomly initialized** (the "MISSING `classifier.weight`" warning on load).
4. `AdamW(model.parameters(), lr=2e-5)` updates **everything** (encoder + head + marker embeddings). This is **full fine-tuning**, as opposed to head-only training (freeze `model.distilbert`) or PEFT/LoRA ([[Fine-Tuning and Domain Adaptation]]).
5. Training loop: `optimizer.zero_grad()` -> forward -> `loss.backward()` -> `optimizer.step()`. A forward pass alone is **not** fine-tuning.

## 4. Transformers Do Not Remove Candidate Generation

$m$ known entities still induce $m(m-1)$ ordered pairs, and each pair needs its own marked forward pass.

```text
m entities  ->  m(m-1) ordered pairs  ->  [type constraints]  ->  relation classifier
```

| Tool | Purpose | Example |
|---|---|---|
| **Type constraints** | score only pairs compatible with the relation schema | `PROVISION -> ACT` is valid for `IS_PART_OF`; `PERSON -> DATE` may not be |
| **Negative sampling / class weighting** | most pairs are `NO_RELATION`, so training batches are dominated by negatives | subsample negatives, or up-weight positive classes in the loss |

**A Transformer makes the representation stronger. It does not make the combinatorial candidate problem disappear.**

## 5. Pipeline Transformer RE

```text
RAW TEXT --> NER MODEL --> PAIR BUILDER --> RE MODEL --> relations
            (entities     (candidate       (marked pair
             + types)      pairs)           classifier)
```

- The NER and RE models can use **separate Transformer encoders**.
- **Errors propagate**: a missed entity cannot take part in any predicted relation.
- **Modularity** makes training, debugging and replacing components easier.

**PURE** (Zhong & Chen, NAACL 2021, *A Frustratingly Easy Approach for Entity and Relation Extraction*) is the reference example. It is a plain pipeline with two independent encoders. The relation model receives the entity predictions as **typed markers** inserted into the input (early fusion of entity information). It matched or beat contemporary joint models on standard benchmarks (high). Its message for this course: **"joint" does not automatically mean "better"**.

## 6. Why Consider Joint Entity-Relation Extraction?

Entity and relation decisions **carry information about each other**:

| Direction | Example |
|---|---|
| entity -> relation | "Court of Justice" looks like a `COURT` mention, so `INTERPRETS` becomes a plausible relation for it |
| relation -> entity | if X `INTERPRETS` Article 46, X is likely a court or judicial body |

A pipeline makes the two decisions **independently and sequentially**. Joint models try to exploit these dependencies.

**"Joint" does not necessarily mean one output head.** It usually means a shared encoder plus coordinated entity and relation objectives.

### 6.1 What "Joint" Means Architecturally

| Family | Mechanism | Interaction |
|---|---|---|
| **Shared encoder** | one Transformer produces token representations; entity and relation heads consume them; **losses optimized together** | implicit, through shared parameters |
| **Coordinated decoding** | entity predictions **constrain** relation candidates; relation evidence may **refine** entity decisions | explicit or implicit |
| **Single-stage output** | the model directly predicts linked token/span structures or triples (e.g. TPLinker) | no separate NER-then-RE inference |

**These are different design families, not interchangeable definitions of "joint".**

## 7. Span-Based Joint Extraction

Treat **every short token span** as a possible entity.

Example: *"The Court interpreted Article 46."*

```text
1. ENUMERATE SPANS        2. ENTITY SCORING                3. RELATION SCORING
The, Court, The Court,    The Court  -> COURT              (The Court, Article 46) -> INTERPRETS
Article, Article 46, ...  Article 46 -> PROVISION
                          others     -> NONE
```

- Span enumeration naturally supports **multi-token** and **nested** mentions, which BIO tagging handles awkwardly.
- The candidate space **grows quickly**, so a **maximum span width** and **pruning** are needed.

### 7.1 Worked Example: How Fast the Candidate Space Grows

*"The Court interpreted Article 46 of the GDPR."* has $n = 9$ tokens, counting the final period. With maximum width $w$, the number of spans is $\sum_{i=0}^{n-1} \min(w, n - i)$:

| Max width $w$ | Candidate spans | Ordered span pairs if **all** were kept ($s(s-1)$) |
|---|---|---|
| 4 | 30 | 870 |
| 8 | 44 | 1,892 |
| unlimited | $n(n+1)/2 = 45$ | 1,980 |

Only **3** of these spans are gold entities (`The Court`, `Article 46`, `the GDPR`), which give $3 \cdot 2 = 6$ ordered relation candidates. That is why **filtering non-entity spans before relation scoring** is essential. (Counts recomputed for this note.)

### 7.2 SpERT: A Concrete Span-Based Transformer Model

Eberts & Ulges, ECAI 2020.

```text
BERT token vectors
      |
SPAN REPRESENTATION (tokens in span + width embedding)
      |
ENTITY HEAD (type / NONE)  -->  FILTER (keep entity spans)
                                      |
                       RELATION HEAD (entity pair + localized context -> relation score(s))
```

| Component | SpERT detail |
|---|---|
| Span representation | **max-pooling** over the span's token vectors + a learned **width embedding**; the entity classifier also sees `[CLS]` (high) |
| Entity head | softmax over entity types + `NONE` |
| Filter | spans classified `NONE` are dropped **before** relation scoring |
| Relation representation | two span representations + **localized context**: max-pooled tokens **between** the two spans (high) |
| Relation head | **sigmoid per relation type** (multi-label), so one pair can hold several relations (high) |
| Training signal | **negative entity spans** and **negative entity pairs** are sampled and are crucial training signals |
| Efficiency | **one Transformer pass** supports many span and relation hypotheses: the sentence is not re-encoded per pair, unlike marker-based classification |

The last row is a key contrast with Section 3. Marker-based RE needs one forward pass **per candidate pair**. SpERT encodes once and scores all spans and pairs from the shared token vectors.

### 7.3 Joint Training Uses More Than One Objective

$$
L = L_{entity} + \lambda \, L_{relation}
$$

| Term | Question it supervises |
|---|---|
| $L_{entity}$ | does each candidate span correspond to an entity, and of which type? |
| $L_{relation}$ | for pairs of retained (or gold) spans, which relation(s) hold? |
| $\lambda$ | relative contribution of the two tasks |

Both losses backpropagate through **the same encoder**, so entity evidence shapes the representations used for relations and vice versa. Real systems may add pruning, coreference or other auxiliary objectives.

## 8. Nested Entities and Overlapping Relations

| Structure | Example | Why BIO struggles |
|---|---|---|
| **Nested entity** | *"Court of Justice of the European Union"* contains *"European Union"* | one tag per token cannot mark two overlapping spans |
| **Overlapping relations** | A -R1-> B and A -R2-> C: one entity takes part in several triples | a per-token tag cannot record the pairing |

Overlap is often subdivided into **SEO** (single entity overlap: triples share one entity) and **EPO** (entity pair overlap: the same pair holds two relations) (high).

**The output is a set of structures, not one tag per token.** This motivates **span-based**, **token-pair**, **table-filling** and **set-prediction** formulations.

## 9. TPLinker: Relation Extraction as Token-Pair Linking

Wang et al., COLING 2020. Instead of producing entity spans first and then classifying every pair, TPLinker encodes entity and relation links **between token positions**.

| Link type | Connects | Meaning |
|---|---|---|
| **EH-to-ET** | entity **head** token -> entity **tail** token | marks an entity span (boundaries) |
| **SH-to-OH** (one matrix per relation) | **subject head** -> **object head** | "subject starting here relates to object starting there" |
| **ST-to-OT** (one matrix per relation) | **subject tail** -> **object tail** | the same for span ends |

The **handshaking tagging scheme** turns joint extraction into **structured token-pair classification**. It enumerates the upper triangle of the $n \times n$ token-pair matrix, $n(n+1)/2$ pairs, and classifies each link. A triple is decoded when its entity spans (EH-to-ET) and both relation links (SH-to-OH, ST-to-OT) agree. Because each relation type has its own link matrices, **overlapping triples** (SEO and EPO) are representable. Decoding happens in **one stage**, which avoids the train/inference mismatch (exposure bias) of cascaded decoders (high).

## 10. Pipeline versus Joint: There Is No Universal Winner

| | **Pipeline** | **Joint** |
|---|---|---|
| + | modular and interpretable | shared representations / objectives |
| + | can reuse **strong NER models** | can exploit **entity-relation dependencies** |
| + | easier to annotate and debug stages | natural end-to-end output |
| - | **entity errors propagate** | more complex candidate spaces and losses |
| - | tasks cannot directly help each other at prediction time | harder to diagnose, sometimes harder to train |

The choice depends on **data, evaluation setting and engineering constraints**. PURE (Section 5) is the standing warning against assuming joint is automatically better.

## 11. Evaluation: Gold Entities vs Predicted Entities

| | **Relation classification with gold entities** | **End-to-end extraction** |
|---|---|---|
| Given | gold entity boundaries and types | nothing but text |
| Evaluated on | mainly relation decisions | entity spans/types **and** relations |
| Use | isolates the relation model | realistic system quality |
| Difficulty | easier | **much stricter** |

**Always report which setting produced the score.**

### 11.1 Strict Exact-Match Tuple Evaluation

A relation prediction is a **structured exact-match decision**. Gold: `(Court of Justice, INTERPRETS, Article 46)`.

| Prediction | Verdict | Why |
|---|---|---|
| (Court of Justice, INTERPRETS, Article 46) | **correct** (TP) | everything matches |
| (Court, INTERPRETS, Article 46) | **wrong** (1 FP + 1 FN) | **entity boundary** error: *Court* $\neq$ *Court of Justice* |
| (Court of Justice, CITES, Article 46) | **wrong** (1 FP + 1 FN) | **relation label** error |

End-to-end relation P/R/F1 therefore **combine entity detection errors and relation classification errors** in a single number.

Worked example (notebook Part I). Gold = {(The Court, INTERPRETS, Article 46), (Article 46, IS_PART_OF, the GDPR)}. Predicted = the same but with `GDPR` instead of `the GDPR`. Then TP = 1, FP = 1, FN = 1:

$$
P = \tfrac{1}{2} = 0.5 \qquad R = \tfrac{1}{2} = 0.5 \qquad F_1 = 0.5
$$

The relation classifier was right both times. **The score dropped only because of the entity boundary.** Fixing the boundary gives P = R = F1 = 1.0, a change in entity extraction, not in relation classification.

Many papers distinguish a **"strict"** criterion (boundaries **and** entity types of both arguments must be correct) from a looser **"boundaries"** criterion (boundaries only). Mixing them is a common source of invalid comparisons (high).

## 12. Document-Level Extraction

Relations may depend on **coreference** and on **evidence spread across sentences**:

```text
Sentence 1: The Court of Justice issued the judgment.
Sentence 2: It interpreted Article 46 of the GDPR.
            "It" -> Court of Justice (coreference)
Result:     (Court of Justice, INTERPRETS, Article 46)
```

A sentence-level model sees only `(It, INTERPRETS, Article 46)`, which is useless for a knowledge graph. **DyGIE++** (Wadden et al., EMNLP 2019) is a span-based framework that **jointly** models entities, relations and events and **propagates information across spans** through a span graph with coreference and relation links.

## 13. What Can Go Wrong? An Error Taxonomy

Error analysis should **separate the stages and structures**:

| Entity errors | Pair errors | Relation errors | Document errors |
|---|---|---|---|
| missed span | gold pair **never generated** | wrong label | coreference failure |
| wrong boundary | **type filter too strict** | **direction reversed** | cross-sentence evidence missed |
| wrong type | **long-distance pair pruned** | `NO_RELATION` confusion | entity linking mismatch |
| spurious entity | | multiple relations missed | |

The middle column is new compared with L17: **pair errors** come from the candidate generator (type filter, span width, distance pruning), not from the classifier. A gold pair that is never generated is a guaranteed false negative.

## 14. For Legal and Biomedical IE, Schemas Still Matter

**A Transformer does not define the ontology of relations for you.**

| Legal | Biomedical |
|---|---|
| `PROVISION -IS_PART_OF-> ACT` | `DRUG -TREATS-> DISEASE` |
| `COURT -INTERPRETS-> PROVISION` | `GENE -ASSOCIATED_WITH-> DISEASE` |
| `ACT -AMENDS-> ACT` | `PROTEIN -INTERACTS_WITH-> PROTEIN` (symmetric) |
| `CASE -CITES-> CASE` | |

- **Direction and argument types are part of the task definition.**
- Some relations are **symmetric** (`INTERACTS_WITH`), many are not.
- **Model architecture and annotation schema are separate design decisions.** The biomedical side is developed in [[Biomedical Relation and Event Extraction]].

## 15. Which Architecture Should You Choose?

| **Transformer pair classifier** | **Span-based joint model** | **Token-pair / triple model** |
|---|---|---|
| entities are already available | entities must also be detected | **overlapping triples** are central |
| relation schema is fixed | **nested entities** matter | you want a **single-stage** formulation |
| modularity matters | shared entity/relation representations are useful | the output structure fits the decoder |
| you want a strong **first neural baseline** | | |

### 15.1 A Sensible Experimental Progression

| Step | Setup | What it isolates |
|---|---|---|
| 1 | **gold entities** + Transformer RE | quality of the **relation representation** alone |
| 2 | **predicted entities** + the **same** RE model | cost of **entity errors** (step 1 minus step 2 = propagation loss) |
| 3 | **joint** span-based model | whether **genuinely joint modelling** recovers part of that loss |
| 4 | error analysis by entity / pair / relation | **where** the remaining errors come from (Section 13) |

This progression tells you whether gains come from a better relation representation, better entity detection, or genuinely joint modelling.

## 16. Source Reconciliation

| Issue | Resolution |
|---|---|
| The deck has 26 pages but the slide numbers run to 27 (no slide 26 is printed) | numbering gap only, no missing content: the last slide is the summary "What should you retain?" |
| Slide 5 citation reads *"Matching the Blanks: Distributional Similarity for Relation Learnin"* (truncated) | full title: *Matching the Blanks: Distributional Similarity for Relation Learning* (Baldini Soares et al., ACL 2019) |
| Slide 21 attributes **DyGIE++** to Wadden et al., EMNLP 2019 (ACL Anthology D19-1585) | correct. The Sources footer of [[Advanced Named Entity Recognition]] lists *"Luan et al. (2019) ... Dynamic Span Graphs (DyGIE++)"*, which **conflated two papers**: Luan et al. (NAACL 2019) is the original **DyGIE**, and DyGIE++ is Wadden et al. (EMNLP-IJCNLP 2019). The conflation originates in the L12 raw notebook explanation; corrected on 2026-12-09 (user-approved) in that note and in its notebook companion |
| Section 3.4 (start-marker variant best), SpERT internals in 7.2, SEO/EPO in Section 8, TPLinker link types in Section 9, strict vs boundaries in 11.1 | added from the cited papers beyond the slide text; marked (high) |

## 17. Cheat Sheet

| Concept | Key point |
|---|---|
| RE classification vs end-to-end | gold entities given vs entities predicted; never compare across settings |
| Entity markers | tell the encoder which pair; untyped / typed / role-specific; inputs, not labels |
| Pair representation $r$ | [CLS] (global) / marker states (explicit arguments) / entity + context |
| Loss | cross-entropy over relation labels **including** `NO_RELATION` |
| Marker tokens in HF | `add_special_tokens` + `resize_token_embeddings`; new rows and head start untrained |
| Candidates | still $m(m-1)$; type constraints + negative sampling |
| Pipeline (PURE) | separate encoders, typed markers; joint is not automatically better |
| Joint | shared encoder / coordinated decoding / single-stage output |
| Span-based | enumerate spans (width cap) -> entity/NONE -> filter -> relations; one encoder pass |
| SpERT | max-pool span + width embedding; localized context; negative spans and pairs |
| Multi-task loss | $L = L_{entity} + \lambda L_{relation}$ |
| Overlap | nested entities, SEO/EPO triples; BIO cannot represent them |
| TPLinker | handshaking token-pair links EH-ET, SH-OH, ST-OT; single stage |
| Evaluation | strict tuple exact match; a boundary error costs 1 FP + 1 FN |
| Document level | coreference + cross-sentence evidence; DyGIE++ |
| Errors | entity / pair / relation / document |

## 18. Review Questions

1. Distinguish relation classification from end-to-end RE. Why can a system with F1 0.90 in one setting be equivalent to one with F1 0.60 in the other?
2. Why are entity markers needed at all, given that the Transformer sees the whole sentence? Give the Rule A / B / C example.
3. Compare untyped, typed and role-specific markers. What risk do typed markers introduce in a pipeline?
4. For *"Regulation Y is amended by Regulation X"*, which mention gets `[E1]` for `AMENDS`? Why does word order not decide it?
5. List three ways to build the pair representation $r$ and one weakness of the [CLS] option.
6. What do `add_special_tokens` and `resize_token_embeddings` do, and what state are the new embeddings and the head in before training?
7. Why do Transformers not remove the candidate-generation problem? Name two countermeasures.
8. State PURE's main lesson. Give one benefit and one cost of a pipeline.
9. Name the three architectural meanings of "joint".
10. A 9-token sentence with span width 4 gives how many spans, and how many ordered span pairs before filtering? (Answer: 30 and 870.) Why does SpERT filter before relation scoring?
11. Write the joint multi-task loss and explain $\lambda$.
12. Why can BIO tagging not represent *"Court of Justice of the European Union"* together with *"European Union"*? Which formulations solve this?
13. Describe TPLinker's three link types. Why can it represent overlapping triples?
14. Gold `(Court of Justice, INTERPRETS, Article 46)`, predicted `(Court, INTERPRETS, Article 46)`: TP, FP, FN? (Answer: 0, 1, 1.)
15. Give an example of a pair error that is not an entity error or a relation error.
16. Describe the four-step experimental progression and what step 2 minus step 1 measures.

## Related

- [[Transformer and Joint Entity-Relation Extraction - Notebook]] - companion walkthrough of the four L18 notebooks (markers, real fine-tuning, larger fine-tuning, toy joint model)
- [[Classical Relation Extraction]] - Lecture 17: schema, candidates, `[E1]/[E2]` marking with TF-IDF features, pipeline vs joint introduced
- [[Biomedical Relation and Event Extraction]] - Lecture 19: the same Transformer RE machinery under biomedical schemas, plus event extraction
- [[Fine-Tuning and Domain Adaptation]] - Lecture 10: task heads, full vs head-only fine-tuning, PEFT
- [[Advanced Named Entity Recognition]] - Lecture 12: span enumeration and span classification, the entity half of span-based joint models
- [[Annotation and Evaluation of Information Extraction]] - strict vs relaxed matching and pipeline evaluation
- [[Legal Information Extraction and Knowledge Graphs]] - the legal schema (`INTERPRETS`, `IS_PART_OF`, `CITES`) these models populate

## Sources

- [[ATA_L18_Relation_Extraction_II.pdf]] (AY 2026/2027)
- Baldini Soares, L., FitzGerald, N., Ling, J., & Kwiatkowski, T. (2019). *Matching the Blanks: Distributional Similarity for Relation Learning*. ACL. https://aclanthology.org/P19-1279/ - cited by the slides (AY 2026/2027)
- Zhong, Z., & Chen, D. (2021). *A Frustratingly Easy Approach for Entity and Relation Extraction*. NAACL. https://aclanthology.org/2021.naacl-main.5/ - cited by the slides (AY 2026/2027)
- Eberts, M., & Ulges, A. (2020). *Span-based Joint Entity and Relation Extraction with Transformer Pre-training*. ECAI. https://ebooks.iospress.nl/publication/55116 - cited by the slides (AY 2026/2027)
- Wang, Y., et al. (2020). *TPLinker: Single-stage Joint Extraction of Entities and Relations Through Token Pair Linking*. COLING. https://aclanthology.org/2020.coling-main.138/ - cited by the slides (AY 2026/2027)
- Wadden, D., Wennberg, U., Luan, Y., & Hajishirzi, H. (2019). *Entity, Relation, and Event Extraction with Contextualized Span Representations*. EMNLP-IJCNLP. https://aclanthology.org/D19-1585/ - cited by the slides (AY 2026/2027)
