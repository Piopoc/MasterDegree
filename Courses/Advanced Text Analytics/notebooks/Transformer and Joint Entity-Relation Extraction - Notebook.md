---
type: course-note
date: 2026-12-09
tags:
  - course
  - advanced-text-analytics
  - notebook
  - relation-extraction
  - transformers
  - joint-extraction
  - fine-tuning
  - pytorch
  - huggingface
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L18_Relation_Extraction_II_companion.ipynb]]"
  - "[[ATA_L18_Relation_Extraction_II_real_finetuning.ipynb]]"
  - "[[ATA_L18_Relation_Extraction_II_larger_finetuning.ipynb]]"
  - "[[ATA_L18_Relation_Extraction_II_Joint_Entity_Relation_Extraction.ipynb]]"
  - "https://huggingface.co/docs/transformers/index"
ai-first: true
---

## For Future Agent

Notebook companion for Lecture 18, covering all **four** notebooks:

| Part | Notebook | Topic |
|---|---|---|
| I | `companion` | concepts: marked pairs, directionality, candidates, an optional DistilBERT forward pass, span enumeration, SpERT-style decomposition, exact-match evaluation, error propagation |
| II | `real_finetuning` | 24 marked sentences, 3 labels, a full DistilBERT fine-tuning loop |
| III | `larger_finetuning` | 210 template-generated sentences, 7 labels, train/val/test split, confusion matrix, and why 100% test accuracy is suspicious |
| IV | `Joint_Entity_Relation_Extraction` | a shared DistilBERT encoder with a BIO entity head and a pair relation head trained with $L = L_{ent} + \lambda L_{rel}$ |

**The notebooks were delivered without saved outputs and were deliberately not re-executed** (user decision, 2026-12-09: describe the workflow instead). Accordingly:

- values that are **deterministic** (marked strings, span counts, pair lists, split sizes, P/R/F1 of hand-written sets, parameter counts) were **recomputed by hand or analytically** and are labelled *computed*;
- values that depend on **training** (losses, accuracies) are given only as **expectations** with a confidence marker, never as observed numbers.

The note doubles as a **reference workflow for fine-tuning a Transformer relation classifier** (Section 2). Theory: [[Transformer and Joint Entity-Relation Extraction]].

## 1. Environment and Common Setup

```bash
pip install transformers torch scikit-learn pandas matplotlib
```

- **Model:** `distilbert-base-uncased`, downloaded from the Hugging Face Hub on first use (about 270 MB), then cached in `~/.cache/huggingface`. To run offline later, set `HF_HUB_OFFLINE=1`.
- **Device selection:** the notebooks use CUDA if available, then Apple `mps`, then CPU. DistilBERT on these toy datasets also trains on a CPU in minutes.
- **Reproducibility:** `random.seed`, `np.random.seed`, `torch.manual_seed` (all 42). Results still differ **across devices and library versions** (GPU kernels are not bit-identical), so treat any printed number as one run, not a constant.

## 2. The General Workflow (How to Proceed in Practice)

Every fine-tuning notebook in this lecture (and in Lecture 19) follows the same twelve steps. This is the checklist to reuse on a new RE task:

| # | Step | What to do | What to check / pitfall |
|---|---|---|---|
| 1 | **Fix the task setting** | relation classification (gold entities) or end-to-end? | report the setting with every score |
| 2 | **Define the schema** | label set incl. `NO_RELATION`, direction, argument types | the model will not invent it for you |
| 3 | **Represent instances** | one row per ordered candidate pair: marked text + label | markers via **character offsets**, not `str.replace` |
| 4 | **Label maps** | `label2id` / `id2label`, passed to the model config | keep them identical at train and inference time |
| 5 | **Split first** | train / validation / (test), **stratified**; ideally by sentence, document or template | random splits of template data leak patterns (Part III) |
| 6 | **Tokenizer + markers** | `add_special_tokens` for `[E1] [/E1] [E2] [/E2]` | inspect `tokenizer.tokenize(sample)`: markers must stay one token |
| 7 | **Dataset / DataLoader** | `input_ids`, `attention_mask`, `labels`; fixed `max_length` | truncation can cut off a marker in long inputs |
| 8 | **Model** | `AutoModelForSequenceClassification(num_labels, id2label, label2id)` + `resize_token_embeddings` | the "MISSING classifier" warning is expected; the head is new |
| 9 | **Baseline** | evaluate **before** training | should be near chance; anything else is suspicious |
| 10 | **Train** | `zero_grad -> forward -> loss.backward() -> step`, AdamW, lr 2e-5 | training loss must fall; otherwise check lr, labels, masking |
| 11 | **Monitor** | loss curves + val accuracy + **macro-F1** each epoch | val loss rising while train loss falls means overfitting |
| 12 | **Test once, then inspect** | final test report, confusion matrix, **row-level errors**, new unseen sentences | aggregate scores hide systematic errors |

Two rules sit above the table:

- **Never tune on the test set.**
- **A high score only means something relative to how different the test data is from the training data.**

---

# Part I - Concepts Companion (`companion.ipynb`)

Mirrors the lecture order: known entities -> markers -> candidates -> optional Transformer -> spans -> SpERT-style decomposition -> evaluation -> error propagation.

## 3. A Small Legal Relation-Classification Dataset

Entities are **known**. The task is to classify an **ordered pair** `(e1, e2)`.

| # | Text | e1 (source) | e2 (target) | Label |
|---|---|---|---|---|
| 1 | Rule A cites Rule B. | Rule A | Rule B | CITES |
| 2 | Rule D is cited by Rule E. | **Rule E** | **Rule D** | CITES (passive) |
| 3 | Rule F does not cite Rule G. | Rule F | Rule G | NO_RELATION (negation) |
| 4 | The Court interpreted Article 46. | The Court | Article 46 | INTERPRETS |
| 5 | Article 46 is part of the GDPR. | Article 46 | the GDPR | IS_PART_OF |
| 6 | Regulation X amends Regulation Y. | Regulation X | Regulation Y | AMENDS |
| 7 | Regulation Y is amended by Regulation X. | **Regulation X** | **Regulation Y** | AMENDS (passive) |
| 8 | Rule H mentions Rule I. | Rule H | Rule I | NO_RELATION |

Rows 2 and 7 are the point: **the source can occur second in the sentence.**

## 4. Entity Markers (`mark_pair`)

`mark_pair(text, e1, e2)` finds each entity with `text.index(...)` and inserts `[E1] ... [/E1]` and `[E2] ... [/E2]`. It inserts the **later span first**, so that the earlier offsets are not shifted by the inserted characters. Resulting `marked_text` (computed):

| # | marked_text |
|---|---|
| 1 | `[E1] Rule A [/E1] cites [E2] Rule B [/E2].` |
| 2 | `[E2] Rule D [/E2] is cited by [E1] Rule E [/E1].` |
| 3 | `[E1] Rule F [/E1] does not cite [E2] Rule G [/E2].` |
| 4 | `[E1] The Court [/E1] interpreted [E2] Article 46 [/E2].` |
| 5 | `[E1] Article 46 [/E1] is part of [E2] the GDPR [/E2].` |
| 6 | `[E1] Regulation X [/E1] amends [E2] Regulation Y [/E2].` |
| 7 | `[E2] Regulation Y [/E2] is amended by [E1] Regulation X [/E1].` |
| 8 | `[E1] Rule H [/E1] mentions [E2] Rule I [/E2].` |

**Directionality check** for *"Rule A cites Rule B."* (computed):

```text
mark_pair(s, "Rule A", "Rule B") -> [E1] Rule A [/E1] cites [E2] Rule B [/E2].   asks CITES(A, B)
mark_pair(s, "Rule B", "Rule A") -> [E2] Rule A [/E2] cites [E1] Rule B [/E1].   asks CITES(B, A)
```

Same words, two different questions. **The markers are inputs, not labels.**

Limits of the toy helper, stated in its docstring:

- `str.index` returns the **first** occurrence only, so a repeated mention marks the wrong copy;
- a substring clash (e.g. *Rule A* inside *Rule AB*) would mark the wrong span.

Production code passes **character offsets** from the NER output.

## 5. Candidate Pairs Are Still Required

```python
entities = ["Rule A", "Rule B", "Rule C"]
candidates = list(permutations(entities, 2))
# [(A,B), (A,C), (B,A), (B,C), (C,A), (C,B)]  -> len 6 = 3 * 2   (computed)
```

The label map is built from the sorted label set (computed):

```text
{'AMENDS': 0, 'CITES': 1, 'INTERPRETS': 2, 'IS_PART_OF': 3, 'NO_RELATION': 4}
```

The standard architecture is `marked text -> Transformer -> pair representation -> softmax over relation labels`.

## 6. Optional DistilBERT Forward Pass

The markdown says this cell is *disabled by default*, but the saved code sets `RUN_TRANSFORMER = True` (the `False` line is commented out). If it is switched off, the next cell (`out`) raises a `NameError`.

Steps the cell performs:

1. load the tokenizer and add the four marker tokens;
2. load `AutoModelForSequenceClassification` with `num_labels=5`, then `resize_token_embeddings`;
3. tokenize all 8 marked texts with padding;
4. do **one forward pass with labels**, with no optimizer step.

Expected output:

- `logits shape: (8, 5)`, one row per pair and one column per label (computed);
- `initial loss` close to $\ln 5 \approx 1.61$, because a random head gives near-uniform probabilities over 5 classes (expectation, high).

**This is not training.** No parameter changes until `loss.backward()` and `optimizer.step()` (Part II). The notebook calls it an *architecture demonstration*.

## 7. From Relation Classification to Joint Extraction: Span Enumeration

Remove the "entities are given" assumption. Sentence: *"The Court interpreted Article 46 of the GDPR."* The tokenizer is `re.findall(r"\w+|[^\w\s]", ...)`, which gives 9 tokens (computed):

```text
0 The  1 Court  2 interpreted  3 Article  4 46  5 of  6 the  7 GDPR  8 .
```

`enumerate_spans(tokens, max_width=4)` produces every span `[start, end]` with width $\le 4$, which gives **30 spans** (computed). The first rows are `The`, `The Court`, `The Court interpreted`, `The Court interpreted Article`, `Court`, `Court interpreted`, and so on.

Gold entities: `(0,1)` The Court = COURT, `(3,4)` Article 46 = PROVISION, `(6,7)` the GDPR = ACT. **27 of 30 spans are `NONE`**, so the entity head must learn to reject them. This is the first cost of span-based extraction.

## 8. SpERT-Style Decomposition

1. Contextualize the tokens with a Transformer.
2. Represent each candidate span and classify it as an entity type or `NONE`.
3. Classify relations between the **retained** spans.

With the 3 gold spans retained, `permutations` gives **6 ordered pairs** (computed): (The Court, Article 46), (The Court, the GDPR), (Article 46, The Court), (Article 46, the GDPR), (the GDPR, The Court), (the GDPR, Article 46). **Joint extraction does not eliminate negative pairs either.**

**Localized context** (`between_context`, computed):

```text
Court <-> Article 46: interpreted
Article 46 <-> GDPR: of
```

SpERT max-pools exactly this kind of between-span context into the relation representation. Overlapping spans return `<OVERLAP>`.

## 9. Joint Supervision Targets

Gold relations: `((0,1),(3,4)) -> INTERPRETS` and `((3,4),(6,7)) -> IS_PART_OF`. The relation-target table has 6 rows: **2 positive and 4 `NO_RELATION`** (computed). Together with the 30 entity targets (3 typed + 27 `NONE`) this is the supervision for

$$
L = L_{entity} + \lambda L_{relation}.
$$

## 10. Exact-Match Evaluation and Error Propagation

```python
gold      = {("The Court","INTERPRETS","Article 46"), ("Article 46","IS_PART_OF","the GDPR")}
predicted = {("The Court","INTERPRETS","Article 46"), ("Article 46","IS_PART_OF","GDPR")}  # boundary
# -> {'TP': 1, 'precision': 0.5, 'recall': 0.5, 'F1': 0.5}   (computed)
```

The second tuple is semantically right, but strict matching fails on `GDPR` vs `the GDPR`.

The **pipeline error propagation** cell has gold entities `{Court of Justice, Article 46, GDPR}` and predicted entities `{Court, Article 46, GDPR}`. `Can the relation classifier even see the gold pair?` prints **`False`** (computed). A downstream RE model **cannot recover** a tuple whose argument NER never produced.

## 11. TODO Answers

| TODO | Answer |
|---|---|
| **1 - typed markers** (`[COURT]`, `[PROVISION]` instead of `[E1]`, `[E2]`) | adds **entity type** information, which helps the classifier because types narrow the valid relations. With a **noisy upstream NER**, a wrong type becomes a misleading input feature, and the model may trust it. Typed markers also need **one special token per type and role**, and they lose the explicit argument order unless they are role-typed (e.g. `[SUBJ:COURT]`, as PURE does) |
| **2 - widths up to 8** | **44 spans** instead of 30 (computed). If all spans were kept, ordered pairs would grow from 870 to **1,892** (computed, $s(s-1)$). Pruning (`NONE` filtering, width cap, type filter) is what keeps relation scoring tractable |
| **3 - exact boundary** | predicted = gold, so TP 2, **P = R = F1 = 1.0** (computed). What changed is **entity extraction** (the boundary), not the relation classifier |

---

# Part II - Small Real Fine-Tuning (`real_finetuning.ipynb`)

Goal: make the **training mechanics** visible:

```text
marked sentence -> tokenizer -> DistilBERT -> relation head -> loss -> backprop -> updated parameters
```

## 12. Data and Split

24 pre-marked sentences, **8 per label**:

| Label | Example phrasings |
|---|---|
| `CITES` | cites, refers to, *According to [E1], ... follows [E2]*, cited, makes reference to, invokes, cross-references |
| `AMENDS` | amends, modifies, replaces part of, revises, changes the wording of, updates, substitutes, alters |
| `NO_RELATION` | appear in the same chapter, discusses ... before, published in different years, **does not cite** (negation), **If ... cites** (hypothetical), listed near, concern different procedures, mentioned together |

Label map (computed): `{'AMENDS': 0, 'CITES': 1, 'NO_RELATION': 2}`.

`train_test_split(test_size=0.25, stratify=label, random_state=42)` gives **18 train (6 per class) and 6 validation (2 per class)** (computed).

Tokenizer: `new tokens added: 4`, `tokenizer size: 30526`, i.e. 30,522 + 4 (computed). `tokenizer.tokenize(sample)` should show `[E1]` and `[/E1]` as **single tokens** next to lowercased word pieces.

## 13. Training Setup

| Item | Value |
|---|---|
| `max_length` | 96, padded |
| Batch sizes | train 4 (shuffled), val 8 |
| Optimizer | `AdamW(model.parameters(), lr=2e-5)`: full fine-tuning |
| Epochs | 8, i.e. $\lceil 18/4 \rceil = 5$ steps per epoch = **40 parameter updates** (computed) |
| Metrics | val loss, accuracy, macro-F1 per epoch |
| Trainable parameters | **66,958,851 of 66,958,851 (100.00%)** (computed analytically: DistilBERT 66,362,880 + 4 marker rows x 768 + pre-classifier 768x768+768 + classifier 768x3+3) |

What to expect (not observed):

- the **baseline** before training is near chance, $\approx 1/3$ accuracy with a loss near $\ln 3 \approx 1.10$ (high);
- the **training loss should fall** across epochs (high);
- validation metrics move in **jumps of 1/6 = 16.7 points**, because there are only 6 validation sentences, so one flipped prediction changes accuracy by 0.167. The notebook warns that results "will vary": with 6 examples the curve is noise-dominated (high).

## 14. Inspection and New Predictions

The prediction table should be read for **negation, hypothetical language and paraphrases** (*refers to*, *modifies*, *revises*). The notebook then classifies four unseen sentences, `Rule X cites Rule Y`, `Article 22 revises Article 18`, `Regulation P and Q concern separate topics` and `Rule V does not cite Rule W`, and prints label and softmax confidence.

Reading tip: the last two reuse **exact templates** from the training data (*concern different ...*, *does not cite*). Getting them right shows template memorization, not understanding of negation (medium).

**Head-only variant** (optional exercise): `for p in model.distilbert.parameters(): p.requires_grad = False`. Only the pre-classifier and classifier then train, 592,899 parameters, about 0.9% (computed). This links back to the Lecture 10 strategies.

---

# Part III - Larger Fine-Tuning (`larger_finetuning.ipynb`)

The header calls itself *"Relation Extraction III"*, but it is an L18 notebook.

## 15. Template-Generated Dataset

| Item | Value |
|---|---|
| Entity pools | 27 left names, 27 right names (Rule, Article, Section, Provision, Regulation, Directive, Act, Chapter, Paragraph, Clause) |
| Labels (7) | `CITES`, `AMENDS`, `INTERPRETS`, `IS_PART_OF`, `APPLIES_TO`, `REPEALS`, `NO_RELATION` |
| Templates | 5 per positive label, 7 for `NO_RELATION` (incl. *does not cite*, *If ... cites*) |
| Generation | `generate_examples(label, n=30)`: random entity pair + random template, deduplicated per label |
| Size | 7 x 30 = **210** sentences |
| Split | 70/30, then the 30% halved: **147 train / 31 val / 32 test** (computed from sklearn's ceil rounding), stratified, so 21 train per class |
| Training | batch 8, 10 epochs, $\lceil 147/8 \rceil = 19$ steps per epoch = **190 updates** (computed); chance accuracy $1/7 \approx 0.143$ |
| Trainable parameters | **66,961,927 (100%)** (computed analytically, 7-label head) |

Note: `@torch.no_grad` is used **without parentheses** as a decorator. This is valid in PyTorch 2.x (high). The other notebooks write `@torch.no_grad()`.

## 16. Why 100% Test Accuracy Is Suspicious

The notebook itself argues this, and it is the key lesson of Part III. Templates are generated **first** and split **randomly afterwards**, so the same template appears in train and test with different entity names:

```text
TRAIN: [E1] Article 4 [/E1] amends [E2] Article 7 [/E2].
TEST:  [E1] Rule A [/E1] amends [E2] Rule B [/E2].
```

The model can succeed by learning `amends -> AMENDS`, `repeals -> REPEALS` and so on. A perfect score then says:

- the model classifies new instances **of the same patterns**;
- it does **not** show generalization to **new ways of expressing** the relations.

**Fix, applied in the Lecture 19 notebook:** keep **disjoint template families** for train and test, i.e. split by template, not by sentence. Also add unseen paraphrases, passives, negation and hypotheticals to the test set.

## 17. Evaluation Toolkit Used

1. Learning curves: train vs validation loss, and validation accuracy vs macro-F1.
2. `classification_report` on validation (used during development, so **not** the final estimate).
3. **One** evaluation on the untouched test set.
4. `ConfusionMatrixDisplay`: which relation is confused with which. Expected confusable pairs if errors appear: `AMENDS` vs `REPEALS` (*replaces and repeals*) and `CITES` vs `NO_RELATION` (*does not cite*, *If ... cites*) (medium).
5. Row-level error table `prediction_table[~correct]`.
6. Seven brand-new sentences (e.g. *Judgment Z clarifies the meaning of Article 7*, *Regulation P applies to cross-border processing*). Several reuse training phrasings verbatim (*clarifies the meaning of*, *is contained in*, *applies to*), so they test entity-name generalization more than paraphrase generalization.

---

# Part IV - Toy Joint Entity-Relation Model (`Joint_Entity_Relation_Extraction.ipynb`)

## 18. What Is Different

The input is **not** marked with `[E1]`/`[E2]`. The architecture is:

```text
raw tokens -> shared DistilBERT encoder -> entity head (BIO per token)
                                        -> relation head (pair of pooled spans)
```

## 19. Data and Labels

8 word-tokenized sentences, each with **BIO entity tags** and **exactly one gold relation** `(label, span1, span2)` over word indices:

| Sentence | Entities | Relation |
|---|---|---|
| Article 4 amends Article 7 . | PROVISION, PROVISION | AMENDS (0-1, 3-4) |
| Article 10 cites Article 2 . | PROVISION, PROVISION | CITES |
| Article 46 is part of the GDPR . | PROVISION, ACT (*GDPR* only, *the* is O) | IS_PART_OF (0-1, 6-6) |
| Regulation A amends Regulation B . | ACT, ACT | AMENDS |
| Rule A cites Rule B . | PROVISION, PROVISION | CITES |
| Section 2 belongs to Act M . | PROVISION, ACT | IS_PART_OF |
| Article 9 and Article 12 appear together . | PROVISION, PROVISION | NO_RELATION |
| Directive C and Directive D concern different issues . | ACT, ACT | NO_RELATION |

Entity labels: `O, B-ACT, I-ACT, B-PROVISION, I-PROVISION` (5). Relation labels: `AMENDS, CITES, IS_PART_OF, NO_RELATION` (4).

## 20. Subword Alignment

`tokenizer(tokens, is_split_into_words=True)` returns `word_ids()`, mapping each subword back to its word, or to `None` for `[CLS]`, `[SEP]` and padding. Labelling rule:

- the **first subword** of a word gets the word's BIO id;
- **later subwords and special tokens get `-100`**, which `CrossEntropyLoss(ignore_index=-100)` skips.

This is the same alignment as in [[Supervised Named Entity Recognition - Notebook]]. The dataset pads to `max_length=32`. A custom `collate_joint` stacks the tensors and keeps `word_ids` and `tokens` as Python lists, which the default collation cannot batch.

## 21. The Model

| Component | Shape | Parameters (computed) |
|---|---|---|
| `encoder` = DistilBERT | hidden 768 | 66,362,880 |
| `entity_classifier` | Linear 768 -> 5, applied to every token | 3,845 |
| `relation_classifier` | Linear 1536 -> 768, ReLU, Dropout 0.1, Linear 768 -> 4 | 1,183,492 |
| **Total** | | **67,550,217** |

**Pair representation.** For each span, take the positions whose `word_id` falls inside the span (all subwords), **mean-pool** their hidden states, then concatenate: $r = [\bar h_{span1}; \bar h_{span2}] \in \mathbb{R}^{1536}$. This is the "pooled entity tokens" option of the theory note, with **no context vector**.

**Training:** $L = L_{entity} + 1.0 \cdot L_{relation}$, AdamW lr 2e-5, batch 2, 12 epochs, i.e. 4 steps per epoch = **48 updates** (computed). Both losses backpropagate into the **same encoder**, which is what makes it "joint". The notebook prints `total`, `entity` and `relation` loss separately, because the two tasks can learn at **different rates**.

## 22. Evaluation, and Why It Is Optimistic

- Entities are scored at **token level** with BIO tags (only first subwords, `-100` masked out). This is not strict span-level F1.
- Relations are scored by argmax over the 4 labels.
- **Both reports evaluate on the same `loader` used for training.** Every number is an **in-sample fit**, with no held-out data. Expect near-perfect scores after 12 epochs on 8 sentences (high), and do not read them as generalization.

## 23. Why This Is Still Simplified (and How to Make It End-to-End)

| Limitation | Consequence |
|---|---|
| relation head receives **gold spans** at train and test time | entity predictions never feed the relation head, so there is no error propagation and **this is not end-to-end** |
| **one relation per sentence**, no other pairs | the model never sees the reversed pair (Article 7 -> Article 4) as `NO_RELATION`, so it **cannot learn direction** (medium) |
| token-level BIO head, not span classification | no nested entities (SpERT uses span classification) |
| in-sample evaluation | no evidence of generalization |

To turn it into true end-to-end extraction (sketch, not run):

```python
def decode_bio(word_tags):                         # word-level predicted tags
    spans, start, typ = [], None, None
    for i, t in enumerate(word_tags + ["O"]):
        if start is not None and (t == "O" or t.startswith("B-") or t[2:] != typ):
            spans.append((start, i - 1, typ)); start = None
        if t.startswith("B-") or (t.startswith("I-") and start is None):
            start, typ = i, t[2:]                  # I- without B-: repair as a new span
    return spans

pred_spans = decode_bio(predicted_word_tags)
candidates = [(a, b) for a, b in permutations(pred_spans, 2)]   # + type filter
# score each candidate with the relation head -> keep label != NO_RELATION
# evaluate (span1, type1, label, span2, type2) tuples by strict exact match
```

## 24. Cross-Notebook Synthesis

| Lesson | Evidence |
|---|---|
| Markers define the question | Part I: the same sentence gives `CITES(A,B)` vs `CITES(B,A)` |
| Direction comes from roles, not word order | Part I rows 2 and 7 (passives) |
| A forward pass is not fine-tuning | Part I (forward only) vs Parts II-IV (`backward` + `step`) |
| Full fine-tuning updates ~67M parameters | Parts II and III: 100% trainable; head-only would be about 0.9% |
| Tiny validation sets give step-shaped curves | Part II: 6 validation items, so steps of 0.167 |
| Random splits of template data inflate scores | Part III: "100% is suspicious"; Lecture 19 fixes it with disjoint test templates |
| Candidate space explodes without pruning | Part I: 30 -> 44 spans, 870 -> 1,892 pairs |
| Joint = shared encoder + summed losses | Part IV: $L = L_{ent} + \lambda L_{rel}$ |
| "Joint" does not imply "end-to-end" | Part IV: gold spans feed the relation head |

## Related

- [[Transformer and Joint Entity-Relation Extraction]] - Lecture 18 theory note: markers, pair representations, PURE, SpERT, TPLinker, evaluation settings
- [[Classical Relation Extraction - Notebook]] - Lecture 17: the same `CITES` sentences with TF-IDF + logistic regression instead of a Transformer
- [[Biomedical Relation and Event Extraction - Notebook]] - Lecture 19: the same fine-tuning loop with BiomedBERT and template-disjoint testing
- [[Fine-Tuning and Domain Adaptation - Notebook]] - Lecture 10: head-only vs full fine-tuning dry runs, `[CLS]` and NER heads
- [[Supervised Named Entity Recognition - Notebook]] - BIO encoding and subword alignment with `-100`
- [[Advanced Named Entity Recognition - Notebook]] - candidate span enumeration for NER
- [[Advanced Text Analytics]] - course hub

## Sources

- [[ATA_L18_Relation_Extraction_II_companion.ipynb]] (AY 2026/2027)
- [[ATA_L18_Relation_Extraction_II_real_finetuning.ipynb]] (AY 2026/2027)
- [[ATA_L18_Relation_Extraction_II_larger_finetuning.ipynb]] (AY 2026/2027)
- [[ATA_L18_Relation_Extraction_II_Joint_Entity_Relation_Extraction.ipynb]] (AY 2026/2027)
- Hugging Face Transformers documentation, https://huggingface.co/docs/transformers/index - reference link distributed with the L18 material (2026-12)
