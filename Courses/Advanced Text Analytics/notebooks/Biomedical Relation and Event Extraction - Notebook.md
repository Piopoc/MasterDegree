---
type: course-note
date: 2026-12-09
tags:
  - course
  - advanced-text-analytics
  - notebook
  - relation-extraction
  - event-extraction
  - biomedical-nlp
  - gutbrainie
  - fine-tuning
  - huggingface
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L19_Biomedical_Relation_and_Event_Extraction_companion.ipynb]]"
  - "[[ATA_L19_Biomedical_RE_Transformer_Real_Finetuning.ipynb]]"
ai-first: true
---

## For Future Agent

Notebook companion for Lecture 19, covering **both** notebooks.

**Part I** = `Biomedical_Relation_and_Event_Extraction_companion.ipynb`. A GutBrainIE-style toy abstract with 4 gold mentions and 4 gold relations is taken through:

- 12 ordered candidate pairs pruned to 5 by the schema;
- entity marking on the whole abstract;
- positive and negative pair labels;
- a disabled BiomedBERT scaffold;
- strict tuple evaluation (P = R = F1 = 0.75);
- the standalone vs end-to-end boundary error;
- concept-level tuples and the 17-predicate imbalance table.

It then moves to events: triggers, a nested `Positive_regulation(Theme: Gene_expression)`, BioNLP standoff and a Speculation modification. **The notebook has no saved outputs.** Every cell is deterministic (pandas/matplotlib only; the Transformer cell is off), so all outputs quoted here were **computed by hand** and are marked *computed*.

**Part II** = `Biomedical_RE_Transformer_Real_Finetuning.ipynb`: real fine-tuning of BiomedBERT on 168 synthetic training sentences (7 relations + `NO_RELATION`), with **template-disjoint positive test sentences**. Its **saved outputs** (run on Apple `mps`) are quoted as *observed*: validation 1.000 from epoch 2, **test accuracy 0.85 / macro-F1 0.767**, and 9 errors (all `INFLUENCE -> IS_LINKED_TO` and half of `LOCATED_IN -> PART_OF`). The notebooks were **not re-executed** (user decision, 2026-12-09).

Added analysis:

- **all 9 test errors violate the notebook's own schema**, so schema validation would turn them into abstentions: positive-tuple P 0.786 -> 1.0 (computed);
- test negatives reuse the training negative templates;
- in Part I, the first-occurrence marking puts markers on the wrong sentence for 3 of 4 gold relations.

Theory: [[Biomedical Relation and Event Extraction]].

## 1. Roadmap

| Part | Notebook | Pipeline |
|---|---|---|
| I | companion (no training) | biomedical entities -> type-compatible pairs -> relations -> evaluation -> events |
| II | real fine-tuning | gold mentions -> type-compatible pairs -> markers -> **BiomedBERT** -> relation head -> predicted tuples -> schema validation |

Part II reuses the **twelve-step fine-tuning workflow** from [[Transformer and Joint Entity-Relation Extraction - Notebook]] (Section 2) and **fixes its main weakness**, random splits of template data, by testing on unseen paraphrase templates.

---

# Part I - GutBrainIE-Style Companion

## 2. Toy Abstract and Gold Mentions

```text
Faecalibacterium is part of the gut microbiome. Butyrate impacts the gut microbiome.
Parkinson's disease changes the abundance of Faecalibacterium. The gut microbiome is linked to Parkinson's disease.
```

The setting is **standalone RE**: gold mentions are supplied. Offsets come from `text.find(mention)`, i.e. the **first occurrence** (computed):

| id | Mention | Type | start | end | Occurrences in text |
|---|---|---|---|---|---|
| E1 | Faecalibacterium | Bacteria | 0 | 16 | 2 |
| E2 | gut microbiome | Microbiome | 32 | 46 | **3** |
| E3 | Butyrate | Chemical | 48 | 56 | 1 |
| E4 | Parkinson's disease | DDF | 85 | 104 | 2 |

The notebook itself warns that production systems store offsets for **every** mention. Section 5 shows what goes wrong otherwise.

## 3. Gold Relations and Candidates

Gold mention-level tuples, printed sorted (computed):

```text
('E1', 'Part of', 'E2')
('E2', 'Is linked to', 'E4')
('E3', 'Impact', 'E2')
('E4', 'Change abundance', 'E1')
```

All ordered pairs: `entities: 4`, `ordered pairs: 12` ($4 \cdot 3$) (computed). An abstract with about 30 mentions would give 870 pairs before pruning.

## 4. Schema-Based Pruning

The teaching schema (a subset of GutBrainIE 2026):

| (head type, tail type) | Allowed predicates |
|---|---|
| (Bacteria, Microbiome) | Part of |
| (Chemical, Microbiome) | Impact, Produced by |
| (DDF, Bacteria) | Change abundance |
| (Microbiome, DDF) | Is linked to |
| (Chemical, DDF) | Influence |

Surviving candidates (computed, in `permutations` order):

| source | source_type | target | target_type | allowed_predicates |
|---|---|---|---|---|
| E1 | Bacteria | E2 | Microbiome | [Part of] |
| E2 | Microbiome | E4 | DDF | [Is linked to] |
| E3 | Chemical | E2 | Microbiome | [Impact, Produced by] |
| E3 | Chemical | E4 | DDF | [Influence] |
| E4 | DDF | E1 | Bacteria | [Change abundance] |

`all ordered pairs: 12`, `type-compatible pairs: 5`, `fraction retained: 0.417` (computed).

Type constraints reduce negatives, block impossible labels and define the task. **The classifier still decides whether a relation is expressed, and which one when more than one predicate is allowed** (E3 -> E2 has two).

## 5. Entity Marking on the Whole Abstract, and a Hidden Pitfall

`mark_pair(text, source, target)` inserts `[E1]`/`[E2]` at the stored offsets, later span first, into the **whole abstract**. That makes it a document-level input. The notebook's example, `mark_pair(text, E3, E2)`, gives (computed):

```text
Faecalibacterium is part of the [E2] gut microbiome [/E2]. [E1] Butyrate [/E1] impacts the gut microbiome. Parkinson's disease ...
```

**The marked `gut microbiome` is the one in sentence 1. The sentence that states Impact (sentence 2) contains an unmarked copy.** Because offsets are first occurrences, the same thing happens for three of the four gold relations (computed):

| Gold relation | Evidence sentence | Marked mentions sit in |
|---|---|---|
| E1 Part of E2 | 1 | sentence 1 + sentence 1 (correct) |
| E3 Impact E2 | 2 | **sentence 1** (E2) + sentence 2 (E3) |
| E4 Change abundance E1 | 3 | sentence 3 (E4) + **sentence 1** (E1) |
| E2 Is linked to E4 | 4 | **sentence 1** (E2) + **sentence 3** (E4) |

A model trained on such inputs must learn to look **away** from the marked tokens to the evidence sentence, a much harder and noisier problem (medium). This is the **mention-level vs concept-level** distinction in practice: the gold relations are really **concept-level** facts (E2 = "the gut microbiome" as a concept), while the markers are **mention-level**. Fix: keep offsets for every mention and generate one candidate per **mention pair**, or mark the mention pair inside the evidence sentence.

## 6. Positive and Negative Instances

Each type-compatible pair gets the gold predicate or `NO_RELATION` (computed):

| source | target | label |
|---|---|---|
| E1 | E2 | Part of |
| E2 | E4 | Is linked to |
| E3 | E2 | Impact |
| E3 | E4 | **NO_RELATION** |
| E4 | E1 | Change abundance |

(Butyrate, Parkinson's disease) is type-compatible for `Influence`, but no sentence states it, which makes it a **hard negative created by the schema**.

## 7. Disabled BiomedBERT Scaffold

`RUN_TRANSFORMER = False`, so the cell prints `Transformer section skipped.` If enabled, it would:

1. load `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`;
2. add the 4 marker tokens;
3. build a 5-label head (`Change abundance, Impact, Is linked to, NO_RELATION, Part of`);
4. run one forward pass, giving `logits shape: (5, 5)` (5 candidates x 5 labels) (computed).

As in Lecture 18, this is only a forward pass. Training happens in Part II.

## 8. Exact Tuple Evaluation

Predicted = 3 correct tuples + 1 false positive `(E3, Influence, E4)`, i.e. exactly the hard negative of Section 6:

```text
TP: 3 FP: 1 FN: 1
precision: 0.75
recall: 0.75
F1: 0.75          (computed)
```

The missed gold tuple is `(E4, Change abundance, E1)`.

## 9. Standalone vs End-to-End

```python
gold_tuple                   = ("gut microbiome", "Microbiome", "Is linked to", "Parkinson's disease", "DDF")
predicted_with_boundary_error = ("microbiome",    "Microbiome", "Is linked to", "Parkinson's disease", "DDF")
# exact match: False   (computed)
```

The predicate is correct, but the tuple fails because of the **entity boundary**. Standalone RE exists to remove exactly this confound.

## 10. Concept-Level Relations

`concept_map` replaces mention ids with teaching URNs (not official ontology URIs). Printed sorted (computed):

```text
('urn:concept:butyrate', 'Impact', 'urn:concept:gut-microbiome')
('urn:concept:faecalibacterium', 'Part of', 'urn:concept:gut-microbiome')
('urn:concept:gut-microbiome', 'Is linked to', 'urn:concept:parkinsons-disease')
('urn:concept:parkinsons-disease', 'Change abundance', 'urn:concept:faecalibacterium')
```

Here the mapping is 1:1, so the two levels have the same size. With real normalization, **several mention tuples collapse into one concept tuple**, so evidence from different surface forms is merged.

## 11. Imbalance Table

`relation_counts_2026_gold` holds the 17 GutBrainIE 2026 Train Gold counts, sorted ascending and plotted as a horizontal bar chart:

- **Compared To 7** is the smallest;
- **Influence 1,481** is the largest;
- the total is **8,556** (computed).

The full table and derived percentages are in the theory note, Section 13.

Lesson: good **micro-F1** can hide poor performance on rare predicates, so macro-F1 and per-class analysis are needed.

## 12. Part II of the Companion: From Relations to Events

Sentence: *"Protein A activates expression of Gene B."*

| id | kind | type | text |
|---|---|---|---|
| T1 | entity | Protein | Protein A |
| T2 | entity | Gene | Gene B |
| T3 | trigger | Positive_regulation | activates |
| T4 | trigger | Gene_expression | expression |

Events:

```python
E1 = {"type": "Gene_expression",     "trigger": "T4", "arguments": {"Theme": "T2"}}
E2 = {"type": "Positive_regulation", "trigger": "T3", "arguments": {"Cause": "T1", "Theme": "E1"}}
```

**The Theme of E2 is the event E1, not an entity.** That nesting is what binary RE cannot express.

BioNLP-style serialization printed by the notebook (tab-separated, computed):

```text
T3	Positive_regulation	activates
T4	Gene_expression	expression
E1	Gene_expression:T4 Theme:T2
E2	Positive_regulation:T3 Cause:T1 Theme:E1
```

Simplifications versus real standoff:

- the loop prints **only triggers**, not the entity lines T1/T2;
- there are **no character offsets**. Real `.a1/.a2` files have `T1	Protein 0 9	Protein A`. The full version with offsets is in the theory note, Section 19.

**Modification** for *"Protein A **may** activate ..."*: `{"id": "M1", "type": "Speculation", "event": "E2"}`, serialized as `M1	Speculation E2`. It attaches to the **outer** event, because what is uncertain is the regulation.

The **relation view vs event view** cell prints both structures:

- a flat dict `subject / predicate / object`;
- a nested dict `Positive_regulation -> Theme -> Gene_expression -> Theme: Gene B`.

## 13. TODO Answers (Part I)

| TODO | Answer |
|---|---|
| **1 - add a mention** | e.g. append *"Akkermansia occurs in the colon."* and add `("E5", "colon", "Anatomical Location")`: 5 mentions -> $5 \cdot 4 = 20$ ordered pairs (computed) |
| **2 - extend the schema** | add `("Bacteria", "Anatomical Location"): {"Located in"}`. With only E1 as Bacteria, the new candidate is (E1, E5), so **6 of 20** survive (0.30) (computed). If *Akkermansia* is added as a Bacteria mention too, (Akkermansia, colon) also survives |
| **3 - boundary error** | predict E2 as `microbiome`. Standalone RE is unaffected (gold mentions), so P = R = F1 = 0.75 as before. End-to-end strict scoring breaks **every** tuple that touches E2: all 3 E2 tuples in the prediction set plus the false positive fail, so TP 0, FP 4, FN 4 and **P = R = F1 = 0** (computed). One boundary error can wipe out a whole star of relations around a hub entity |
| **4 - Negation** | `{"id": "M2", "type": "Negation", "event": "E2"}`, i.e. `M2	Negation E2`, for *"Protein A does not activate expression of Gene B"*. The structure is unchanged; only the event's **attribute** changes |

---

# Part II - BiomedBERT Real Fine-Tuning (Saved Outputs)

## 14. Setup and Data Design

- Device: `mps` (Apple GPU) **(observed)**. Seeds 42. Model `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`, loaded from the local cache because the Hub was unreachable (a warning in the output).
- Labels (8, observed): `PART_OF 0, IMPACT 1, CHANGE_ABUNDANCE 2, IS_LINKED_TO 3, INFLUENCE 4, PRODUCED_BY 5, LOCATED_IN 6, NO_RELATION 7`.
- Schema (7 type pairs): the companion's 5 plus `(DDF, Microbiome): {CHANGE_ABUNDANCE, IS_LINKED_TO}` and `(Bacteria, Anatomical Location): {LOCATED_IN}`. `PRODUCED_BY` is typed **Chemical -> Microbiome** (the chemical is produced by the microbiome).
- Entity pools: 8 Bacteria, 4 Microbiome, 6 Chemical, 6 DDF, 4 Anatomical Location.

| Split | Positive source | Negative source | Size (observed) |
|---|---|---|---|
| train | 3 **train templates** per label, 18 per label | 42 from 6 negative templates | **168** |
| validation | the **same train templates**, 6 per label | 14 from the same 6 negative templates | **56** |
| test | **1 unseen template** per label, 6 per label | 18 from the **same** 6 negative templates | **60** |

Test-only paraphrases (one per label):

- *forms part of*;
- *is modified by exposure to* (passive, E2 first);
- *Levels of [E2] differ in subjects with [E1]* (E2 first);
- *Evidence connects [E1] with [E2]*;
- *The progression of [E2] may be shaped by [E1]* (passive, E2 first, modal);
- *Production of [E1] is attributed to [E2]*;
- *The [E2] harbors [E1]* (E2 first).

**Hard negatives** are type-compatible and contain misleading cues:

- *was not shown to be part of*;
- *It remains unclear whether ... impacts*;
- *did not change the abundance*;
- *No association was detected*;
- *tested whether ... but found no evidence*;
- *was compared with bacteria located in*.

## 15. Tokenizer and Model Loading (Observed)

```text
new tokens added: 4
tokenizer size: 30526
[E1] acetate [/E1] modulates processes related to [E2] constipation [/E2].
['[E1]', 'acetate', '[/E1]', 'modulates', 'processes', 'related', 'to', '[E2]', 'constipation', '[/E2]', '.']
```

The markers stay atomic, and the **biomedical vocabulary keeps *acetate* and *constipation* as single tokens**, a visible effect of in-domain vocabulary.

The load report reads:

- `UNEXPECTED cls.predictions.* / cls.seq_relationship.*`: the MLM and NSP pretraining heads are discarded;
- `MISSING classifier.weight / classifier.bias`: the new RE head;
- the 4 new embedding rows are initialized from the mean and covariance of the old embeddings.

Trainable parameters (not printed; computed analytically): BERT-base 109,482,240 + 4 x 768 marker rows + 768 x 8 + 8 head = **109,491,464**, about 1.6x DistilBERT.

## 16. Baseline and Training Curve (Observed)

Before training: `validation loss 2.0772, accuracy 0.1429, macro-F1 0.0417`. The loss is almost exactly $\ln 8 = 2.0794$: a random head spreads probability **uniformly over 8 labels** (computed comparison).

Training: AdamW lr 2e-5, batch 8, 5 epochs, i.e. 21 steps per epoch = 105 updates (computed).

| epoch | train loss | val loss | val acc | val macro-F1 |
|---|---|---|---|---|
| 1 | 1.8342 | 1.4007 | 0.821 | 0.814 |
| 2 | 1.0855 | 0.5661 | **1.000** | **1.000** |
| 3 | 0.4669 | 0.2105 | 1.000 | 1.000 |
| 4 | 0.2108 | 0.1048 | 1.000 | 1.000 |
| 5 | 0.1182 | 0.0645 | 1.000 | 1.000 |

Validation is perfect from epoch 2, but **validation shares the training templates**. It measures in-template fit, the same trap as Lecture 18 Part III.

## 17. Test Results (Observed)

`test loss 0.37`, `test accuracy 0.85`, `test macro-F1 0.7667`.

| Label | P | R | F1 | support |
|---|---|---|---|---|
| PART_OF | 0.67 | 1.00 | 0.80 | 6 |
| IMPACT | 1.00 | 1.00 | 1.00 | 6 |
| CHANGE_ABUNDANCE | 1.00 | 1.00 | 1.00 | 6 |
| IS_LINKED_TO | 0.50 | 1.00 | 0.67 | 6 |
| INFLUENCE | **0.00** | **0.00** | **0.00** | 6 |
| PRODUCED_BY | 1.00 | 1.00 | 1.00 | 6 |
| LOCATED_IN | 1.00 | 0.50 | 0.67 | 6 |
| NO_RELATION | 1.00 | 1.00 | 1.00 | 18 |

Consistency check (computed): 51/60 = 0.85, and the mean of the 8 F1 values is 6.133/8 = 0.767.

The **val 1.000 vs test 0.85** gap is the generalization cost of new paraphrases. This is exactly the measurement Lecture 18 Part III could not make.

## 18. Error Analysis (Observed Errors, Interpreted)

All 9 errors:

| Gold | Predicted | Count | Test template |
|---|---|---|---|
| INFLUENCE (Chemical -> DDF) | IS_LINKED_TO | **6/6** | *The progression of [E2] DDF [/E2] may be shaped by [E1] chemical [/E1].* |
| LOCATED_IN (Bacteria -> Anatomical Location) | PART_OF | **3/6** | *The [E2] colon / intestine / gut lumen [/E2] harbors [E1] bacterium [/E1].* |

Likely causes (medium):

- **LOCATED_IN -> PART_OF.** The test template has **exactly the surface shape** of the PART_OF training template *"The [E2] {b} [/E2] contains [E1] {a} [/E1]."*: a container noun first, a "holds" verb (*harbors* ~ *contains*), then the bacterium. The model learned *"[E2] container ... [E1] bacterium"* as PART_OF.
- **INFLUENCE -> IS_LINKED_TO.** The test template **reverses surface order** (DDF first), is **passive** and **modal**, and talks about disease *progression*. Every INFLUENCE training template has the chemical first, so the nearest learned pattern is the association-style IS_LINKED_TO family, which also ends on a DDF.

The same template, used on a new sentence, gives `IS_LINKED_TO` with confidence **0.376**: the probability mass is spread, which signals uncertainty.

**Key observation: every one of the 9 errors is schema-incompatible** (computed against the notebook's own `schema`):

- `(Chemical, IS_LINKED_TO, DDF)`: the schema allows only `{INFLUENCE}` for (Chemical, DDF);
- `(Bacteria, PART_OF, Anatomical Location)`: the schema allows only `{LOCATED_IN}`.

The notebook defines `relation_is_schema_compatible` (Section 20 of the notebook) but applies it only to **three hand-written triples**, never to the test predictions. Applying it to the test predictions:

| Policy | Positive-tuple P | Positive-tuple R | F1 |
|---|---|---|---|
| raw argmax (observed predictions) | 33/42 = 0.786 | 33/42 = 0.786 | 0.786 |
| **schema filter**: an invalid prediction becomes `NO_RELATION` | 33/33 = **1.000** | 33/42 = 0.786 | **0.880** |
| **constrained decoding**: argmax over allowed labels $\cup$ {`NO_RELATION`} | 1.000 | between 0.786 and 1.000 | not computable without logits |

(Computed from the observed confusion counts: 42 positive gold tuples, 33 correct, 9 wrong-label.) Constrained decoding would pick `INFLUENCE` or `NO_RELATION` for every (Chemical, DDF) pair. Whichever is chosen, the false positives disappear, and recall rises if `INFLUENCE` is the second-best label. **This is the practical meaning of "the schema is part of the model design".**

## 19. Caveats the Notebook Does Not State

| Caveat | Evidence | Consequence |
|---|---|---|
| **Test negatives are not unseen** | train, validation and test negatives are all drawn from the same 6 templates with random entities; only 196 distinct negative sentences exist (computed) | some test negatives probably duplicate training sentences verbatim, roughly 4 of 18 in expectation (speculation). NO_RELATION F1 = 1.00 measures template memorization |
| **Cue-word negatives** | negatives always contain *not*, *unclear*, *No association*, *no evidence*, *compared* | the model can learn "negation word -> NO_RELATION", which fails on *"did not only change but ..."* or a positive with *no* elsewhere (medium) |
| **Speculation policy is inconsistent** | the INFLUENCE **positive** template *"may affect the course of"* is modal, while *"It remains unclear whether"* is a **negative** | the labelling policy for hedged statements must be fixed in the annotation guidelines (Lecture 17 treated modality as a scope cue) |
| **Hardware dependence** | trained on `mps` | the same code on CPU or CUDA gives different numbers |
| **Standalone only** | no NER in the loop | scores ignore the boundary, type and normalization stages of the error chain |

## 20. Prediction Utilities (Observed)

`predict_relation(marked_text)` returns the label, its confidence and the full probability dict. On four new sentences:

| Text (abridged) | Prediction | Confidence | Comment |
|---|---|---|---|
| Faecalibacterium **forms part of** the intestinal microbiome | PART_OF | 0.933 | correct (the test template is learned) |
| Evidence **connects** the gut microbiome with Parkinson's disease | IS_LINKED_TO | 0.875 | correct |
| The progression of depression **may be shaped by** butyrate | IS_LINKED_TO | **0.376** | wrong, should be INFLUENCE, and schema-invalid for (Chemical, DDF) |
| Bifidobacterium **was not shown to be part of** the gut microbiome | NO_RELATION | 0.968 | correct, but a training negative template |

Schema check outputs (observed):

```text
Bacteria PART_OF Microbiome -> True
Chemical IMPACT Microbiome  -> True
Chemical PART_OF Microbiome -> False
```

Final structured tuple (observed): `('Faecalibacterium', 'Bacteria', 'PART_OF', 'intestinal microbiome', 'Microbiome')`. In a real corpus it would also carry **offsets** and possibly **concept ids**.

## 21. The Complete Pipeline, and Where Each Lecture-19 Idea Lives

```text
typed biomedical mentions        <- standalone setting (gold)
-> candidate pair                <- schema pruning (Part I, Section 4)
-> entity markers                <- one pair per input
-> BiomedBERT                    <- in-domain pretraining + vocabulary
-> relation-classification head  <- new, trained with cross-entropy incl. NO_RELATION
-> supervised fine-tuning        <- 105 AdamW updates
-> predicted relation
-> schema validation             <- defined but not applied to the test set: would remove all 9 FPs
-> structured biomedical tuple   <- + offsets / concept ids in a real corpus
```

## 22. Cross-Notebook Synthesis

| Lesson | Part I | Part II |
|---|---|---|
| Schema prunes candidates | 12 -> 5 pairs | 7 type pairs define each label's domain |
| Schema validates outputs | - | all 9 errors are schema violations |
| Hard negatives come from the schema | (Butyrate, PD) is type-valid but unstated, and the FP in the evaluation | template-built hard negatives with cue words |
| Offsets matter | first-occurrence marking points to the wrong sentence | marked text is generated, so no offset issue |
| Evaluation setting decides the score | boundary error: end-to-end P = R = F1 = 0 in TODO 3 | standalone only |
| Test design decides what is measured | - | template-disjoint positives expose the val 1.00 vs test 0.85 gap |
| Binary vs event structure | nested Positive_regulation | - |

## Related

- [[Biomedical Relation and Event Extraction]] - Lecture 19 theory note: GutBrainIE schema, levels, encoders, imbalance, events
- [[Transformer and Joint Entity-Relation Extraction - Notebook]] - Lecture 18: the generic fine-tuning workflow and the template-leakage lesson this notebook addresses
- [[Biomedical Named Entity Recognition and Concept Normalization - Notebook]] - Lecture 13: biomedical mention detection and normalization that produce the inputs here
- [[Classical Relation Extraction - Notebook]] - Lecture 17: type-filtered candidates and tuple scoring without neural encoders
- [[Advanced Text Analytics]] - course hub

## Sources

- [[ATA_L19_Biomedical_Relation_and_Event_Extraction_companion.ipynb]] (AY 2026/2027)
- [[ATA_L19_Biomedical_RE_Transformer_Real_Finetuning.ipynb]] (AY 2026/2027)
