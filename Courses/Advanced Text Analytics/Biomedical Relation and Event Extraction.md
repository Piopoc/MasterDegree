---
type: course-note
date: 2026-12-09
tags:
  - course
  - advanced-text-analytics
  - relation-extraction
  - event-extraction
  - biomedical-nlp
  - information-extraction
  - gutbrainie
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L19_Biomedical_Relation_and_Event_Extraction.pdf]]"
  - "BioASQ 2027 Challenge Overview - GutBrainIE task description (accessed 2026-12)"
  - "GutBrainIE @ CLEF 2026 public guidelines, submission example and Train Gold statistics"
  - "Lee et al. (2020), BioBERT (Bioinformatics 36(4))"
  - "Gu et al. (2021), Domain-Specific Language Model Pretraining for Biomedical NLP (ACM HEALTH)"
ai-first: true
---

## For Future Agent

Study note for the [[Advanced Text Analytics]] course (Lecture 19, *Biomedical relation extraction and event extraction*, GutBrainIE-related). It answers two questions:

1. How are biomedical entity mentions turned into **typed relations**?
2. When is a **binary relation no longer expressive enough**, so that an **event** representation is needed?

Part A covers biomedical RE:

- the GutBrainIE task (BioASQ 2027; schema from CLEF 2026): NERD + RE, end-to-end vs **standalone** RE;
- the 13 entity types and the typed relation schema (head type, predicate, tail type);
- schema-based candidate pruning;
- **mention-level vs concept-level** relations;
- biomedical encoders (BERT vs BioBERT vs BiomedBERT/PubMedBERT);
- document-level evidence and **class imbalance** (17 predicates, 1,481 vs 7 instances);
- strict tuple evaluation (micro vs macro) and the four-stage error-propagation chain.

Part B covers **biomedical event extraction**: triggers, event types, typed argument roles (Theme, Cause), **nested events**, the BioNLP standoff format, Speculation/Negation modifications, the five-step decomposition, pipeline vs joint, and an RE vs EE comparison. It also explains why GutBrainIE is **not** an event task.

Created 2026-12-09 from the L19 slides, with numbers recomputed. The Source Reconciliation section covers the slide 15 subset, label-string inconsistencies and per-predicate type combinations. Walkthroughs: [[Biomedical Relation and Event Extraction - Notebook]]. Generic RE machinery: [[Transformer and Joint Entity-Relation Extraction]].

# Part A - Biomedical Relation Extraction

## 1. From Lecture 18 to Lecture 19

**The architecture is familiar. The biomedical task definition changes the problem.**

| L18 - generic RE | L19 - biomedical RE | Then: events |
|---|---|---|
| entity pairs | **typed biomedical** entities | **triggers** |
| -> contextual representation | -> **schema-compatible** pairs | + typed arguments |
| -> relation classifier | -> biomedical relations | + **nested** structure |
| pipeline and joint settings | **mention and concept** levels | + negation / speculation |

Same Transformer machinery, with **richer domain constraints** and **richer output structures**.

## 2. Biomedical Relation Extraction

Given biomedical mentions, predict whether a **typed** relation holds between them:

```text
ENTITY 1: Butyrate (Chemical)  --IMPACT-->  ENTITY 2: gut microbiome (Microbiome)
```

What the classifier must learn: the relation depends on

- the **entity pair**;
- its **context**;
- the **task schema**;
- the **direction**,

and **not only on a trigger word**.

**Biomedical RE is still classification**, but candidate generation and the set of valid labels are **strongly constrained by domain semantics**.

## 3. GutBrainIE as the Case Study

GutBrainIE is a BioASQ task on information extraction from **gut-brain axis literature**: PubMed abstracts on how the gut microbiota relates to neurological and mental conditions.

| Subtask | What it asks |
|---|---|
| **NERD** (Named Entity Recognition and Disambiguation) | identify biomedical entity mentions **and link them to reference concepts** |
| **RE** | identify relations between entity pairs **and assign the appropriate predicate** |

Two evaluation settings for RE:

| **End-to-end RE** | **Standalone RE (gold mentions)** |
|---|---|
| the system must find the entities and the relations | gold entity mentions are supplied |
| entity boundary and type errors propagate into the relation tuples | question: *can the system classify relations correctly when entity detection is not the bottleneck?* |

The **2027 edition explicitly adds standalone RE**, so that relation performance can be **isolated from upstream NER errors**. The 2027 description reports **17 relation predicates** and **55 valid (head type, predicate, tail type) combinations**.

## 4. Entity Inventory: Biomedical Types Matter

The 2026 public schema has **13 entity categories**:

| Group | Types |
|---|---|
| Organisms / populations | Bacteria, Human, Animal, Microbiome |
| Interventions / substances | Chemical, Drug, Food, Dietary Supplement |
| Biology / anatomy | Gene, Anatomical Location |
| Clinical / methodological | Disease, Disorder, or Finding (**DDF**), Biomedical Technique, Statistical Technique |

The types are not decoration: **every relation predicate is defined together with compatible head and tail types** (next section).

## 5. The Schema Constrains Which Relations Are Possible

Examples from the GutBrainIE 2026 relation schema:

| Head type | Predicate | Tail type |
|---|---|---|
| Bacteria | **Part of** | Microbiome |
| Chemical | **Impact** | Microbiome |
| DDF | **Change abundance** | Bacteria / Microbiome |
| Microbiome | **Is linked to** | DDF |
| Drug | **Change effect** | DDF |
| Human / Animal / Microbiome | **Used by** | Biomedical Technique |

Two consequences:

1. **The label space for a candidate pair can be reduced *before* the neural classifier is called.** A (Chemical, DDF) pair can only be `Influence` or `NO_RELATION` in the teaching subset, never `Part of`.
2. **One predicate can allow several type combinations** (`Change abundance` takes Bacteria or Microbiome as tail; `Used by` takes three head types). That is why 17 predicates yield 55 valid combinations.

## 6. Candidate Pruning Is Part of the Model Design

With $m$ mentions, naive ordered-pair generation gives $m(m-1)$ candidates:

```text
30 entity mentions -> 30 x 29 = 870 ordered pairs -> keep only schema-allowed (head type, tail type) -> classify: predicate or NO_RELATION
```

Toy example from the notebook, 4 mentions (Bacteria, Microbiome, Chemical, DDF):

$$
4 \cdot 3 = 12 \text{ ordered pairs} \xrightarrow{\text{schema}} 5 \text{ type-compatible pairs} \;(41.7\%)
$$

Type constraints

- **reduce computation**,
- **remove trivial negatives** (impossible pairs never reach the classifier),
- **inject task knowledge**,

**but they do not decide whether the relation is actually stated**. A type-compatible pair is a *candidate*, not a positive. In the toy abstract, (Butyrate, Parkinson's disease) is type-compatible for `Influence` but no sentence states it, so it becomes `NO_RELATION`.

## 7. Mention-Level vs Concept-Level Relations

Entity normalization ([[Biomedical Named Entity Recognition and Concept Normalization]]) changes **what the endpoints of a relation represent**:

| **Mention level** | **Concept level** |
|---|---|
| `"intestinal microbiome" -> LOCATED IN -> "patients"` | `concept URI -> LOCATED IN -> concept URI` |
| surface mentions + offsets + types | normalized concepts abstract away lexical variation |
| each textual occurrence is a separate tuple | different mentions of the same concept **merge their evidence** into one tuple |

The GutBrainIE 2026 submission format **explicitly distinguishes** mention-level and concept-level relations.

Evaluation consequence: the same output can score differently at the two levels. Five mention tuples (*gut microbiome*, *intestinal microbiome*, *gut microbial community*, ...) that all normalize to one concept count **once** at concept level. A normalization error can, in turn, break a concept-level tuple whose mention-level version was correct (medium).

## 8. A Concrete GutBrainIE Relation

The public submission example shows a complete typed tuple:

```text
document evidence: ... patients ... intestinal microbiome ...

SUBJECT: intestinal microbiome (Microbiome)  --LOCATED IN-->  OBJECT: patients (Human)
```

The tuple carries **mentions, types and predicate**. Direction matters: the microbiome is located in the patients, not vice versa.

## 9. A Practical Biomedical RE Pipeline

The generic L18 architecture gains **domain-specific constraints and resources**:

```text
1. ENTITY MENTIONS -> 2. TYPE-COMPATIBLE PAIRS -> 3. PAIR REPRESENTATION -> 4. RELATION CLASSIFIER -> 5. TYPED TUPLES
```

| Design input | Where it acts |
|---|---|
| **Domain ontology / relation schema** | candidate pruning (step 2) and valid predicates (step 4, and post-hoc validation) |
| **Biomedical encoder** (BioBERT / BiomedBERT / other domain-adapted encoders) | pair representation (step 3) |
| **Evaluation setting** (standalone vs end-to-end; mention vs concept level) | what counts as correct at step 5 |

## 10. Biomedical Encoders: Same Architecture, Different Pretraining

| Encoder | Pretraining | Vocabulary | Notes |
|---|---|---|---|
| **BERT** | general domain (Wikipedia + books) | general WordPiece | useful baseline, but biomedical vocabulary and distributions differ |
| **BioBERT** (Lee et al., 2020) | BERT **continued** on biomedical corpora (PubMed abstracts + PMC full text) | **inherits BERT's general vocabulary** (high) | designed for biomedical text mining, including RE |
| **BiomedBERT / PubMedBERT** (Gu et al., 2021) | pretrained **from scratch** on biomedical text | **biomedical vocabulary** built from PubMed (high) | the notebook uses `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext` |

Why the vocabulary matters: a general WordPiece vocabulary splits frequent domain terms into many fragments, while an in-domain vocabulary keeps many of them as one or a few tokens. This gives shorter sequences and more meaningful units. Gu et al. found that from-scratch in-domain pretraining outperformed continued pretraining on their BLURB benchmark (high).

This is the **domain-adaptive pretraining** idea of [[Fine-Tuning and Domain Adaptation]] taken to its extreme.

**Domain-specific pretraining changes the encoder. It does not remove the need for a task-specific relation objective and careful evaluation.**

## 11. Entity Markers Still Matter

A biomedical sentence may contain many entities and many possible pairs:

```text
Parkinson's disease changes the abundance of Faecalibacterium in the gut microbiome.

Pair to classify:
[E1] Parkinson's disease [/E1] changes the abundance of [E2] Faecalibacterium [/E2] in the gut microbiome.

Output: CHANGE_ABUNDANCE (DDF -> Bacteria)
```

*gut microbiome* is a third mention. The pair (Parkinson's disease, gut microbiome) would get its own marked input, and the schema allows `Change abundance` or `Is linked to` for DDF -> Microbiome.

**Markers identify the target pair. Entity types further constrain the allowed relation labels.**

## 12. Biomedical Relations Can Be Document-Level

Evidence for a relation may be **distributed across an abstract**:

| Sentence 1 | Sentence 2 | Sentence 3 |
|---|---|---|
| introduces a bacterium and a neurological disorder | describes a metabolite linked to a microbiome change | the conclusion states an association between microbiome and disorder |

**Design decision: what context does the encoder see?**

| Context | + | - |
|---|---|---|
| sentence | focused, short, many candidates are local | misses cross-sentence evidence |
| local window | compromise | window size is a hyperparameter |
| full abstract | recovers distributed evidence | more irrelevant text, more candidate interactions, encoder length limit (512 subword tokens for BERT-style models) (high) |
| document-level encoder | designed for long inputs | more complex, more expensive |

**Longer context may recover evidence, but it also adds irrelevant information and candidate interactions.**

## 13. Relation Distributions Are Highly Imbalanced

GutBrainIE 2026 **Train Gold** counts (full table from the companion notebook; the slide shows 10 of these 17):

| Predicate | Count | | Predicate | Count |
|---|---|---|---|---|
| Influence | 1,481 | | Change Abundance | 297 |
| Located In | 1,282 | | Is A | 280 |
| Target | 1,177 | | Administered | 240 |
| Is Linked To | 888 | | Part Of | 206 |
| Affect | 831 | | Strike | 132 |
| Interact | 524 | | Change Effect | 105 |
| Impact | 512 | | Change Expression | 87 |
| Used By | 478 | | Produced By | 29 |
| | | | Compared To | **7** |

Derived figures (computed):

- total **8,556** relations;
- the top three predicates cover **46%**;
- `Compared To` is **0.08%** of the data;
- the most frequent class is about **212 times** larger than the rarest.

**A rare class can be almost invisible to micro-F1.** A system that never predicts `Compared To` loses at most 7 of 8,556 gold tuples. Countermeasures (medium): report **macro-F1 and per-class scores**, use **class-weighted loss** or oversampling, tune **per-class thresholds**, and use the schema to stop frequent labels from being predicted where only a rare one is allowed.

## 14. How Should Biomedical RE Be Evaluated?

The unit of correctness is usually the **complete structured tuple**:

| Criterion | What it does | Caveat |
|---|---|---|
| **Strict tuple match** | subject + predicate + object (+ types / offsets as required) must all match | one wrong piece = 1 FP + 1 FN |
| **Micro-F1** | counts TP / FP / FN globally over all tuples | **dominated by frequent classes** |
| **Macro / per-class F1** | averages per-class F1, treating classes more equally | essential for **rare predicates** |

Worked example (notebook). Gold = {Part of, Impact, Change abundance, Is linked to}. Predicted = 3 of those + 1 spurious `(Butyrate, Influence, Parkinson's disease)`:

$$
TP = 3,\ FP = 1,\ FN = 1 \;\Rightarrow\; P = \tfrac{3}{4} = 0.75,\ R = \tfrac{3}{4} = 0.75,\ F_1 = 0.75
$$

**Always report the evaluation setting:** gold or predicted entities? Mention or concept level?

## 15. Error Propagation in End-to-End Biomedical IE

A wrong relation label is **not the only way** to lose a relation tuple:

| Stage | Example error |
|---|---|
| 1. **NER boundary** | `gut microbiome` instead of `microbiome` |
| 2. **Entity type** | Microbiome instead of Anatomical Location |
| 3. **Normalization** | wrong concept URI |
| 4. **Relation** | Impact instead of Influence |

**Standalone RE removes the first three sources** from the relation-classification evaluation. The notebook shows the mirror case: gold `gut microbiome`, predicted `microbiome`, correct predicate, and still `exact match: False`.

# Part B - From Relations to Events

## 16. Is Every Biomedical Fact Naturally Binary?

```text
Text:          Protein A activates expression of Gene B.
Binary view:   Protein A --ACTIVATES--> Gene B
```

The binary view **loses information**. The word *expression* denotes an **event** (gene expression), and that event is **itself what is regulated**. Protein A does not act on the gene as an object; it activates the *expression* of the gene.

**We need a representation in which an event can become the argument of another event.**

## 17. Biomedical Event Extraction

An **event** has:

| Component | Example |
|---|---|
| **Event type** | `Gene_expression` |
| **Trigger**: the text span that expresses the event | *"expression"* |
| **Typed arguments** with semantic **roles** | `Theme = Gene B` |

$$
\texttt{Gene\_expression}(\text{trigger} = \textit{expression},\ \text{Theme} = \text{Gene B})
$$

RE asks *what relation holds between two entities*. Event extraction **turns an action or process into an object** with its own participants, and that object can in turn participate in another event.

**Key idea: the trigger is part of the structured output, and arguments have semantic roles.**

Common roles (BioNLP / GENIA tradition) (high):

- **Theme**: the entity or event affected;
- **Cause**: the agent of a regulation;
- location-type roles for some event types.

## 18. Nested Events

**An event can be an argument of another event.**

```text
Protein A activates expression of Gene B.

E1  Gene_expression       trigger: "expression"   Theme: Gene B
E2  Positive_regulation   trigger: "activates"    Cause: Protein A   Theme: E1   <- an event, not an entity
```

This structure records that **Protein A regulates a gene-expression event**, rather than treating the gene as the only object. A binary-relation schema cannot express "the Theme of E2 is E1".

## 19. The Classic BioNLP Representation (Standoff Format)

Triggers and entities are **text-bound annotations** (with character offsets). Events **connect triggers to typed arguments**. Full standoff for the example (offsets computed on the 41-character sentence):

```text
T1  Protein 0 9               Protein A          <- entity (given, .a1 file in the shared tasks)
T2  Gene 34 40                Gene B             <- entity
T3  Positive_regulation 10 19 activates          <- trigger (predicted, .a2 file)
T4  Gene_expression 20 30     expression         <- trigger
E1  Gene_expression:T4 Theme:T2
E2  Positive_regulation:T3 Cause:T1 Theme:E1
M1  Speculation E2                               <- only if the text says "may activate"
```

How to read it:

- `T` lines are spans: id, type, start, end, text;
- `E` lines are events: `type:trigger` followed by `role:argument` pairs, where an argument can be a `T` (entity) **or another `E`** (nesting);
- `M` lines are **modifications** such as `Speculation` or `Negation` attached to an event.

In the BioNLP Shared Tasks, entities were given in `.a1` files and systems predicted `.a2` (high).

## 20. Event Extraction Is a Structured Prediction Problem

One common decomposition predicts **several interdependent objects**:

| Step | Decision |
|---|---|
| 1. Trigger detection | which spans are event triggers? |
| 2. Event type | which event type does each trigger evoke? |
| 3. Argument candidates | which entities or events could be arguments? |
| 4. Role assignment | Theme? Cause? none? |
| 5. Event construction | assemble valid events, including nesting, under type constraints |
| (optional) attributes | Negation / Speculation / other event attributes |

Pipeline systems make these decisions **sequentially**. Joint systems **share representations** and score several decisions together.

## 21. Pipeline vs Joint Biomedical Event Extraction

| **Pipeline** | **Joint / shared** |
|---|---|
| trigger model -> argument model -> event construction | shared encoder -> triggers + arguments -> event structure |
| + modular, debuggable | + shared evidence |
| - error propagation (a missed trigger kills every event built on it, **including the outer events of a nested structure**) | - harder decoding and training |

As in entity-relation extraction, **architectural integration does not eliminate task structure**. There is no universal winner: representation, data size, event type and decoding constraints all matter. (DyGIE++, cited in Lecture 18, is one joint span-based framework that also covers events.)

## 22. Relation Extraction vs Event Extraction

| | **Relation extraction** | **Event extraction** |
|---|---|---|
| Core object | typed pair / triple | event + trigger + roles |
| Arguments | usually two | one or more, with typed roles |
| Trigger required? | not necessarily | usually explicit |
| Nested structure | usually no | **yes** |
| Negation / speculation | often handled externally | can be **event attributes** |
| Example | Microbiome -> DDF | Positive_regulation -> Gene_expression |

**Choose the representation that matches the knowledge you need to extract.**

## 23. GutBrainIE and Events: Keep the Task Boundaries Clear

| **GutBrainIE** | **Event extraction** |
|---|---|
| entities / concepts | triggers |
| + 17 relation predicates (2027 description) | + typed arguments |
| + valid typed combinations | + nesting |
| | + negation / speculation |
| **output: relation tuples** | **output: event structures** |

**GutBrainIE is a relation-extraction task. Event extraction is the conceptual extension.** Do not describe GutBrainIE relations as events unless the task schema explicitly defines event structures.

## 24. What to Look for in a Biomedical IE System

Architecture is only one component of a valid experimental design. Ask:

1. What are the **entity and relation/event schemas**?
2. Are entity mentions **gold or predicted**?
3. Are relations **mention-level or concept-level**?
4. How are **candidate pairs or event arguments generated**?
5. What **biomedical resources or pretrained encoders** are used?
6. How are **rare labels and `NO_RELATION`** handled?
7. What exactly counts as a **correct structured output**?

## 25. Take-Away

1. **Biomedical RE** = typed entities + constrained candidate pairs + relation classification.
2. **GutBrainIE** = a concrete benchmark where the relation schema, normalization, standalone vs end-to-end evaluation, and imbalance all matter.
3. **Event extraction** adds triggers, typed arguments, nested events and event attributes when binary relations are insufficient.

## 26. Source Reconciliation

| Issue | Resolution |
|---|---|
| Slide 15 bar chart shows **10** predicates. The notebook lists **17** with the same counts for the shared ones | the slide is a subset. It omits Interact 524, Used By 478, Change Abundance 297, Is A 280, Administered 240, Strike 132 and Change Effect 105. The full table is in Section 13 |
| Predicate strings differ across sources: *Part of* (slides, companion gold), *Part Of* (statistics), `PART_OF` (fine-tuning notebook) | the same predicate. For **strict string-matching evaluation**, canonicalize labels first, otherwise correct predictions count as errors |
| `LOCATED IN` appears as Microbiome -> Human (slide 10 example) and as Bacteria -> Anatomical Location (fine-tuning notebook schema) | not a contradiction: one predicate allows **several** head/tail type combinations (17 predicates -> 55 combinations) |
| Slide 17 boundary error is *"gut microbiome" instead of "microbiome"*; the notebook's is *"microbiome" instead of "gut microbiome"* | both directions are boundary errors: one too long, one too short |
| Schema facts mix editions: entity inventory and examples from **2026 @ CLEF**; 17 predicates / 55 combinations / standalone RE from the **BioASQ 2027** description (accessed Dec 2026) | kept with their editions. The 2027 schema may differ in details from the 2026 examples |
| BioBERT/PubMedBERT vocabulary details, BLURB result, 512-token limit, BioNLP roles and `.a1/.a2` files | added from the cited papers and the BioNLP tradition beyond the slide text; marked (high) |

## 27. Cheat Sheet

| Concept | Key point |
|---|---|
| Biomedical RE | typed pair + context + schema + direction, not just a trigger word |
| GutBrainIE | NERD + RE; end-to-end vs standalone (gold mentions, added 2027) |
| Schema | predicate defined with head/tail types; 17 predicates, 55 combinations (2027) |
| Pruning | 30 mentions -> 870 pairs; toy 12 -> 5; constraints do not decide truth |
| Levels | mention (surface + offsets) vs concept (normalized URIs, merged evidence) |
| Encoders | BERT (general) / BioBERT (continued, general vocab) / BiomedBERT (from scratch, in-domain vocab) |
| Markers | still needed to pick the pair; types restrict the labels |
| Context | sentence / window / abstract / document encoder: recall vs noise |
| Imbalance | Influence 1,481 vs Compared To 7; report macro and per-class scores |
| Evaluation | strict tuple; micro dominated by frequent classes; state the setting |
| Error chain | boundary -> type -> normalization -> relation |
| Event | type + trigger + role-typed arguments |
| Nesting | `Positive_regulation(Cause: Protein A, Theme: E1 = Gene_expression(Theme: Gene B))` |
| Standoff | T (spans), E (events), M (Speculation/Negation) |
| EE pipeline | triggers -> types -> argument candidates -> roles -> construction (+ modifications) |
| Boundary | GutBrainIE = relations, not events |

## 28. Review Questions

1. Why is biomedical RE "still classification", and what makes it harder than generic RE?
2. What do NERD and RE ask in GutBrainIE? Why does the 2027 edition add standalone RE?
3. Give three head-predicate-tail combinations from the schema. Why do 17 predicates give 55 combinations?
4. 30 mentions give how many ordered pairs? (Answer: 870.) Name three benefits of type constraints and the one thing they cannot do.
5. In the toy abstract, which type-compatible pair is a negative, and why?
6. Contrast mention-level and concept-level relations. How can normalization help, and how can it hurt, a concept-level score?
7. Compare BERT, BioBERT and BiomedBERT in pretraining data and vocabulary.
8. Why are entity markers still needed with a biomedical encoder? What extra role do entity types play?
9. Give the trade-offs of sentence-level vs full-abstract context.
10. A system ignores `Compared To` entirely. How much does micro-F1 suffer, and which metric would expose the problem?
11. Gold has 4 tuples; the system predicts 3 of them plus 1 spurious tuple. Compute P, R, F1. (Answer: 0.75 each.)
12. List the four stages through which an end-to-end system can lose a relation tuple. Which does standalone RE remove?
13. Why is *"Protein A activates expression of Gene B"* badly represented by a binary relation? Write its two events.
14. Write the BioNLP standoff for that sentence. How do you mark "Protein A **may** activate ..."?
15. List the five steps of event extraction. Why is error propagation worse for nested events?
16. Why should GutBrainIE relations not be called events?

## Related

- [[Biomedical Relation and Event Extraction - Notebook]] - companion walkthrough of both L19 notebooks (GutBrainIE toy abstract and events; BiomedBERT real fine-tuning)
- [[Transformer and Joint Entity-Relation Extraction]] - Lecture 18: entity markers, pair representations, pipeline vs joint, evaluation settings
- [[Biomedical Named Entity Recognition and Concept Normalization]] - Lecture 13: the NERD half (biomedical NER + concept normalization) that feeds concept-level relations
- [[Classical Relation Extraction]] - Lecture 17: schema, type constraints, candidate generation, tuple evaluation
- [[Fine-Tuning and Domain Adaptation]] - domain-adaptive pretraining behind BioBERT and BiomedBERT
- [[Knowledge Resources for Text Analytics]] - ontologies and knowledge graphs as relation schemas and concept inventories

## Sources

- [[ATA_L19_Biomedical_Relation_and_Event_Extraction.pdf]] (AY 2026/2027)
- BioASQ 2027 Challenge Overview, GutBrainIE task description - cited by the slides, accessed Dec. 2026 (AY 2026/2027)
- GutBrainIE @ CLEF 2026 public guidelines, relation schema, submission example and Train Gold statistics - cited by the slides and the companion notebook (AY 2026/2027)
- Lee, J., et al. (2020). *BioBERT: a pre-trained biomedical language representation model for biomedical text mining*. Bioinformatics 36(4). https://academic.oup.com/bioinformatics/article/36/4/1234/5566506 - cited by the slides (AY 2026/2027)
- Gu, Y., et al. (2021). *Domain-Specific Language Model Pretraining for Biomedical Natural Language Processing*. ACM Transactions on Computing for Healthcare. https://dl.acm.org/doi/10.1145/3458754 - cited by the slides (AY 2026/2027)
