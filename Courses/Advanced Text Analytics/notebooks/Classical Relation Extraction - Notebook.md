---
type: course-note
date: 2026-12-01
tags:
  - course
  - advanced-text-analytics
  - notebook
  - relation-extraction
  - bootstrapping
  - distant-supervision
  - open-ie
  - scikit-learn
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L17_Relation_Extraction_I_companion.ipynb]]"
  - "[[ATA_L17_Chapter20_Companion.ipynb]]"
ai-first: true
---

## For Future Agent

Notebook companion for Lecture 17, covering **both** notebooks. **Part I** = `ATA_L17_Relation_Extraction_I_companion.ipynb`: a 16-sentence legal `CITES` corpus taken through the full classical pipeline (regex mentions with offsets -> gold tuple set -> 44 ordered candidates -> CITES/NO_RELATION labels -> transparent rule baseline -> `[E1]/[E2]` marking + ORDER/DIST tokens -> sentence-level split -> TF-IDF + logistic regression -> tuple evaluation and error analysis); rule baseline F1 1.0 (in-sample), classifier P 0.60 / R 1.00 / F1 0.75 with errors on the hypothetical and modal sentences. **Part II** = `ATA_L17_Chapter20_Companion.ipynb`: one controlled experiment per textbook section 20.1-20.2.6 (type-filtered `FOUNDED` candidates, a Hearst *such as* rule, `DictVectorizer` direction/gap features, bootstrapping with semantic drift on `HUB_AT`, distant supervision with bags, Open IE predicate boundaries, tuple scoring and a sampled precision audit). Both notebooks were **re-executed on 2026-12-01** (Python 3, scikit-learn): every output quoted here matches the saved outputs and the walkthrough PDFs. Extra diagnostics (feature weights, tokenizer output, probabilities) were computed here and are marked as such. Theory: [[Classical Relation Extraction]].

## 1. Purpose and Roadmap

Both notebooks teach one discipline: **keep candidate generation, relation prediction and evaluation conceptually separate**, and make every intermediate object printable.

| Part | Notebook | Relation(s) | Question it answers |
|---|---|---|---|
| I | Relation Extraction I companion | `CITES` (Rule -> Rule) | how does the classical supervised pipeline turn sentences into evaluated tuples? |
| II | Chapter 20 companion | `FOUNDED`, `IS_A`, `HUB_AT`, open predicates | **who supplies the predicate** (annotator, pattern, seeds, KB, sentence) and what errors can we measure? |

---

# Part I - The CITES Pipeline

Roadmap (8 stages): corpus + gold -> mentions -> candidate pairs -> gold labels -> rule baseline -> marked input -> classifier -> tuple evaluation. The notebook deliberately **does not start with a classifier**: it first defines what a relation instance is.

## 2. Toy Corpus and Gold Relations

Each example is a sentence plus its gold **directed** `CITES` pairs. The pair list is the **relation annotation**, not the entity annotation.

| sid | Sentence | Gold | Phenomenon |
|---|---|---|---|
| 1 | Rule A cites Rule B and discusses Rule C. | (A, B) | distractor mention |
| 2 | Rule D is cited by Rule E. | (E, D) | passive |
| 3 | Rule F does not cite Rule G. | - | negation |
| 4 | If Rule H cites Rule I, a notice follows. | - | hypothetical |
| 5 | Rule J refers to Rule K. | (J, K) | lexical variant |
| 6 | Rule L and Rule M both cite Rule N. | (L, N), (M, N) | coordination |
| 7 | Rule O cites Rule P. | (O, P) | active |
| 8 | Rule Q was cited by Rule R. | (R, Q) | passive (past) |
| 9 | Rule S mentions Rule T without citing it. | - | negated scope |
| 10 | Rule U expressly cites Rule V. | (U, V) | adverb insertion |
| 11 | Rule W may cite Rule X in a future amendment. | - | modality |
| 12 | Rule Y relies on Rule Z. | (Y, Z) | lexical variant |
| 13 | Rule A cites Rule D. | (A, D) | label reuse across sentences |
| 14 | Rule E discusses Rule H. | - | other relation |
| 15 | Rule J is cited by Rule N. | (N, J) | passive |
| 16 | Rule P and Rule Q cite Rule R. | (P, R), (Q, R) | coordination |

Totals: 16 sentences, **13 gold tuples**, 6 sentences with no relation.

## 3. Mention Detection With Offsets

```python
for m in re.finditer(r"Rule ([A-Z])", sentence):
    spans[m.group(1)] = {"text": m.group(0), "start": m.start(), "end": m.end()}
```

Sentence 1 -> `{'A': {start 0, end 6}, 'B': {start 13, end 19}, 'C': {start 34, end 40}}`. Mention detection is deterministic here (in a real pipeline: NER, a dictionary or gold spans). The **character offsets** are kept because later steps need the text *between* two arguments and their order/distance.

## 4. Gold Tuple Set

```python
gold = {(sid, source, "CITES", target)
        for sid, (_, links) in enumerate(examples, 1)
        for source, target in links}          # 13 tuples
```

The **sentence ID is part of the key**: labels recur (A in sentences 1 and 13, J in 5 and 15, N in 6 and 15...), so `(A, CITES, D)` must mean "in sentence 13", not "anywhere".

## 5. Candidate Generation

```python
candidates = {(sid, source, "CITES", target)
              for sid, spans in mentions.items()
              for source, target in permutations(spans, 2)}
```

Output: **44 candidates**. Check: sentences 1, 6, 16 have 3 mentions ($3 \cdot 2 = 6$ each, 18 total); the other 13 have 2 mentions ($2$ each, 26 total); $18 + 26 = 44$. The nested-loop version (`for source in spans: for target in spans: if source != target`) builds the identical set (`candidates == nested_loop_candidates` -> `True`).

## 6. Labels and Imbalance

Each candidate is labeled `CITES` if its tuple is in `gold`, else `NO_RELATION`:

```text
NO_RELATION    31
CITES          13
```

Sentence 1 shows all six candidates: only `A -> B` is `CITES`; `B -> A` (reverse direction) and every pair involving C are `NO_RELATION`. Direction is part of the target: $(A,B)$ and $(B,A)$ are different instances with different labels.

## 7. Transparent Rule Baseline

```python
def rule_baseline(sentence):
    lower = sentence.lower()
    if ("does not cite" in lower or lower.startswith("if ")
            or "may cite" in lower or "without citing" in lower):
        return set()                                   # abstain on scope cues
    # active (optionally "expressly"):  Rule X cites Rule Y        -> (X, Y)
    # coordination:  Rule X and Rule Y (both) cite Rule Z          -> (X, Z), (Y, Z)
    # passive:       Rule X is/was cited by Rule Y                 -> (Y, X)   swapped!
    # lexical:       Rule X refers to / relies on Rule Y           -> (X, Y)
```

Each rule encodes one phenomenon of Section 2; the passive rule **swaps** the captured groups so the tuple follows semantic, not surface, order. Tuple-level result:

```text
tp 13   fp 0   fn 0   precision 1.0   recall 1.0   f1 1.0
```

> **Caveat (high).** This is an **in-sample** score. The patterns and, above all, the abstention list (`does not cite`, `if `, `may cite`, `without citing`) were written while looking at these exact sentences. It proves the rules are consistent with the corpus, not that they generalize: *"Rule A never cites Rule B"*, *"Unless Rule A cites Rule B"*, *"Rule A might cite Rule B"* or *"Rule A quotes Rule B"* would all break it. A rule baseline is valuable precisely because these assumptions and failure points are **visible**.

## 8. Marking the Candidate Pair

```python
def mark_pair(sentence, source, target):
    sentence = re.sub(rf"\bRule {source}\b", f"[E1] Rule {source} [/E1]", sentence)
    sentence = re.sub(rf"\bRule {target}\b", f"[E2] Rule {target} [/E2]", sentence)
    return sentence
```

```text
(A,B): [E1] Rule A [/E1] cites [E2] Rule B [/E2] and discusses Rule C.
(B,A): [E2] Rule A [/E2] cites [E1] Rule B [/E1] and discusses Rule C.
```

The same sentence becomes a **different input for each candidate**; `[E1]` = source, `[E2]` = target, so the direction lives in the text. The `\b...\b` anchors replace only the complete mention.

## 9. Structural Pair Features as Tokens

```python
source_before_target = int(s["start"] < t["start"])      # ORDER_1 / ORDER_0
distance_chars = abs(t["start"] - s["end"])
extra = f" ORDER_{source_before_target} DIST_{min(distance_chars // 10, 5)}"
model_text = mark_pair(...) + extra
```

Order and a coarse distance bucket (0-5, in steps of 10 characters) are appended as **pseudo-words** so a bag-of-n-grams model can use them. Example: `[E2] Rule D [/E2] is cited by [E1] Rule E [/E1]. ORDER_0 DIST_1` - `ORDER_0` + *cited by* is exactly the passive signal.

## 10. Sentence-Level Split

```python
train_ids, test_ids = train_test_split(sorted(mentions), test_size=0.30, random_state=11)
```

```text
train sentences: [1, 2, 3, 5, 6, 8, 10, 12, 13, 14, 15]   -> 30 candidates
test sentences : [4, 7, 9, 11, 16]                        -> 14 candidates (3 CITES, 11 NO_RELATION)
```

Splitting **sentence IDs** (not candidate rows) keeps all pairs of a sentence on the same side, avoiding leakage of lexical context. Note what the split implies: the training data contains a negation (3) and passives (2, 8, 15), but **no hypothetical (*if*) and no modal (*may*) example** - both of those are in the test set.

## 11. TF-IDF + Logistic Regression

```python
model = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2), min_df=1),
    LogisticRegression(max_iter=2000, class_weight="balanced", random_state=7))
model.fit(train_df["model_text"], train_df["label"])
```

`class_weight="balanced"` reweights classes inversely to their frequency, countering the 70% `NO_RELATION` majority.

```text
              precision    recall  f1-score   support
       CITES       0.60      1.00      0.75         3
 NO_RELATION       1.00      0.82      0.90        11
    accuracy                           0.86        14
   macro avg       0.80      0.91      0.82        14
```

**What the model actually sees** (diagnostic added here - analyzer output for the sentence-4 candidate):

```text
['if', 'e1', 'rule', 'e1', 'cites', 'e2', 'rule', 'e2', 'notice', 'follows', 'order_1', 'dist_0',
 'if e1', 'e1 rule', 'rule e1', 'e1 cites', 'cites e2', ...]
```

Two consequences of the default token pattern (`\b\w\w+\b`, lowercase):

- **single-letter labels vanish** (`A`, `H`, `I`...) and so does *a*: the model cannot memorize rule identities, which is good;
- **`[E1]` and `[/E1]` both become `e1`**: opening and closing markers are indistinguishable, but bigrams such as `e1 cites` / `cites e2` still encode which argument precedes the verb.

## 12. Back to Tuples and Error Analysis

Predictions labeled `CITES` are converted back into `(sid, source, "CITES", target)` and compared with the test gold:

```text
tp 3   fp 2   fn 0   precision 0.60   recall 1.00   f1 0.75
```

Full test decisions (recomputed):

| sid | Candidate | Gold | Predicted |
|---|---|---|---|
| 4 | H -> I | NO_RELATION | **CITES** (FP) |
| 4 | I -> H | NO_RELATION | NO_RELATION |
| 7 | O -> P | CITES | CITES |
| 7 | P -> O | NO_RELATION | NO_RELATION |
| 9 | S -> T, T -> S | NO_RELATION | NO_RELATION |
| 11 | W -> X | NO_RELATION | **CITES** (FP) |
| 11 | X -> W | NO_RELATION | NO_RELATION |
| 16 | P -> R, Q -> R | CITES | CITES |
| 16 | four other pairs | NO_RELATION | NO_RELATION |

Both errors are **scope errors**: *If Rule H cites Rule I* and *Rule W may cite Rule X* contain `e1 cites e2` / `cite e2` in forward order, the strongest positive evidence the model learned; the cue that should cancel it (*if*, *may*) never appeared in training. The model gets direction right everywhere (all reverse pairs are negative) and handles the coordination in 16. Checklist from the walkthrough for any RE error:

1. Was the relation cue lexicalized differently from training?
2. Did passive voice reverse the arguments?
3. Was negation or modality missed? **<- both errors here**
4. Did coordination create multiple true relations?
5. Is the training set too small or imbalanced?

## 13. Candidates Are Not Relations

The closing cell prints all six candidates of sentence 1 next to the single gold tuple `(1, 'A', 'CITES', 'B')`. Candidate = *"could these two mentions be related?"*; prediction = *"does CITES hold for this ordered pair?"*. Generating `(A, C)` claims nothing.

## 14. TODO and Optional Extension

**TODO - add a second relation type** (`DISCUSSES` or `AMENDS`). Expected answers:

| Question | Answer |
|---|---|
| Does candidate generation change? | **No** - the same $n(n-1)$ ordered pairs; only labels change (unless type constraints differ per relation) |
| Does the negative class change? | **Yes** - `NO_RELATION` now means "neither CITES nor DISCUSSES"; e.g. `(1, A, C)` becomes `DISCUSSES` and leaves the negative class |
| Can one pair have more than one relation? | Yes in principle (a rule can cite *and* discuss another) -> multi-label output (one binary classifier per relation, or sigmoid outputs) instead of a single softmax |
| How to evaluate a multi-class classifier? | per-relation P/R/F1 on typed tuples `(sid, source, REL, target)`, plus micro and macro averages; exclude `NO_RELATION` from the averaged positive classes |

**Optional - dependency paths**: with a parser, represent the candidate by the shortest dependency path, e.g. `Court <-nsubj- interpreted -obj-> Article 46(1)`. Kept optional so the notebook stays offline (no spaCy model download).

---

# Part II - Chapter 20 Experiments

Guiding questions at every stage: **who supplies the predicate? what counts as evidence? what errors can we measure?**

## 15. Section 20.1 - From Text to a Labelled Pair

Twelve one-sentence documents; each supplies gold mentions with types and an annotation list of asserted `FOUNDED(founder, organization)` pairs (empty list = no positive relation under this policy). Names occur once per row.

| sid | Sentence | Positive? |
|---|---|---|
| 1 | Mira founded Orchid Press in Lyon. | yes (+ PLACE mention Lyon) |
| 2 | Nora established Elm Press. | yes |
| 3 | Vale Press was founded by Omar. | yes (passive) |
| 4 | Pia visited Birch Press. | no |
| 5 | Ravi reviewed Cedar Press. | no |
| 6 | Sana founded Ash Press. | yes |
| 7 | Iris visited Pine Press. | no |
| 8 | Reed Press was founded by Leo. | yes (passive) |
| 9 | Ada founded Moss Press. | yes |
| 10 | Eli visited Bay Press. | no |
| 11 | Fern Press was founded by Uma. | yes (passive) |
| 12 | Noa did not found Snow Press. | no (negation) |

Candidate loop with a type filter (only PERSON -> ORG is compatible). For document 1:

```text
Mira → Orchid Press | type-compatible: True
Mira → Lyon | type-compatible: False
Orchid Press → Mira | type-compatible: False
Orchid Press → Lyon | type-compatible: False
Lyon → Mira | type-compatible: False
Lyon → Orchid Press | type-compatible: False
First retained candidate: (1, 'Mira', 'Orchid Press')
Its gold relation: [('Mira', 'Orchid Press')]
```

Six ordered pairs, one survives. The **type check makes the pair eligible; the annotation says whether it holds**. Every document ends up with exactly one candidate (12 in total).

## 16. Section 20.2.1 - A Hearst Pattern

```python
def such_as(phrase):
    match = re.fullmatch(r"([a-z ]+) such as ([a-z]+) and ([a-z]+)", phrase)
    if match is None:
        return []                                     # abstain
    category, first, second = match.groups()
    return [(first, "IS_A", category), (second, "IS_A", category)]
```

```text
wetland birds such as herons and bitterns => [('herons', 'IS_A', 'wetland birds'), ('bitterns', 'IS_A', 'wetland birds')]
herons and bitterns are wetland birds => []
mammals such as otters and badgers => [('otters', 'IS_A', 'mammals'), ('badgers', 'IS_A', 'mammals')]
```

The category appears first in the text but is the **second** IS_A argument. The second phrase states the same membership with another construction: the empty list is an **abstention**, not a "false". The rule assumes exactly two single-word examples.

**Experiment 1 - second construction "X and Y are Z"** (sketch, not in the notebook):

```python
def are_pattern(phrase):
    m = re.fullmatch(r"([a-z]+) and ([a-z]+) are ([a-z ]+)", phrase)
    if m is None:
        return []
    first, second, category = m.groups()
    return [(first, "IS_A", category), (second, "IS_A", category)]
```

`"otters and badgers are mammals"` -> two IS_A tuples. Negative example: `"otters and badgers are rare"` would also yield `IS_A(otters, rare)` - the copula *are* introduces any predicate, not only a category noun. The justifying cue must be a **plural noun phrase after the copula**, which needs POS tags (adjective vs noun); a pure regex over words cannot tell.

## 17. Section 20.2.2 - Supervised Classification

Features: the words **between** the two mentions, prefixed by the **direction** of the PERSON relative to the ORG; the arguments keep their semantic order even when the ORG comes first.

```python
if text.index(person) < text.index(org):
    left, right, direction = person, org, "forward"
else:
    left, right, direction = org, person, "reverse"
gap = text[text.index(left) + len(left):text.index(right)].lower().split()
result = {"direction=" + direction: 1}
for word in gap:
    result[direction + ":" + word] = 1
```

```text
Vale Press was founded by Omar.
{'direction=reverse': 1, 'reverse:was': 1, 'reverse:founded': 1, 'reverse:by': 1}
```

Omar is the source although he occurs second; `text.index` locates both spans (safe because names occur once), then the gap is sliced.

**Fit on documents 1-8, predict on 9-12** with `DictVectorizer` + `LogisticRegression(random_state=17)`:

```text
Ada founded Moss Press. | predicted: True | gold: True
Eli visited Bay Press. | predicted: False | gold: False
Fern Press was founded by Uma. | predicted: True | gold: True
Noa did not found Snow Press. | predicted: True | gold: False
```

**Why the negation fails** (diagnostic computed here). Learned weights:

| Feature | Weight |
|---|---|
| intercept | +0.586 |
| `direction=forward` | -0.294 |
| `direction=reverse`, `reverse:was`, `reverse:founded`, `reverse:by` | +0.293 each |
| `forward:founded` | +0.587 |
| `forward:established` | +0.346 |
| `forward:reviewed` | -0.459 |
| `forward:visited` | -0.767 |

The Noa candidate has features `direction=forward, forward:did, forward:not, forward:found` - but **did, not, found never occur in training**, so the vectorizer drops them. Only the intercept and `direction=forward` remain: logit $= 0.586 - 0.294 = 0.292$, $p = \sigma(0.292) \approx 0.57 > 0.5$ -> positive. The training set (5 positives, 3 negatives) has **no negation example**, so the model has no way to learn that *not* cancels a relation. Test probabilities: Ada 0.707, Eli 0.384, Uma 0.853, Noa 0.573.

**Experiment 3** asks to add a negated training sentence in a separate document and keep 9-12 as a diagnostic set. Caution: once you add *"X did not found Y"* to training, document 12 is no longer a fair test of negation (its exact phrasing was seen) - write a **fresh held-out sentence** with a different negation (*"never founded"*, *"was not founded by"*) before claiming the model handles negation.

## 18. Section 20.2.3 - Bootstrapping and Semantic Drift

Relation `HUB_AT(airline, airport)`; each corpus row supplies the two mentions and the exact words between them:

| Airline | Words between | Airport |
|---|---|---|
| Meridian Air | operates a hub at | Larch Airport |
| Vale Air | operates a hub at | Elm Airport |
| Vale Air | flies to | Elm Airport |
| Orchid Air | flies to | Bay Airport |
| Orchid Air | offers weekend trips to | Bay Airport |
| Ash Air | offers weekend trips to | Reed Airport |

```python
def bootstrap_round(known, corpus):
    patterns = set()
    for airline, words, airport in corpus:
        if (airline, airport) in known:
            patterns.add(words)                  # contexts of known pairs -> patterns
    expanded = known.copy()
    for airline, words, airport in corpus:
        if words in patterns:
            expanded.add((airline, airport))     # patterns -> new pairs
    return patterns, expanded
```

Seed: `{(Meridian Air, Larch Airport)}`.

```text
Round 1 | patterns: ['operates a hub at'] | new pairs: [('Vale Air', 'Elm Airport')]
Round 2 | patterns: ['flies to', 'operates a hub at'] | new pairs: [('Orchid Air', 'Bay Airport')]
Round 3 | patterns: ['flies to', 'offers weekend trips to', 'operates a hub at'] | new pairs: [('Ash Air', 'Reed Airport')]
```

Round 2 is the **first drift**: Vale Air is a correct hub pair, but it is *also* described as a destination (*flies to*). The loop admits that pattern, which retrieves Orchid Air / Bay Airport - the corpus supports a destination claim for it but **no hub evidence**. Round 3 compounds the error (*offers weekend trips to* -> Ash Air). The loop promotes every induced pattern; production systems **score patterns and tuples** before promotion.

**Experiment 2 - block *flies to*** (answer): round 1 is unchanged; in round 2 the only admissible pattern from the known pairs is *operates a hub at*, so **no new pair** appears; round 3 is identical. *Offers weekend trips to* **disappears** because it was only ever induced from `(Orchid Air, Bay Airport)`, a pair that existed solely thanks to the drifted pattern. One bad pattern contaminates every later round.

## 19. Section 20.2.4 - Distant Supervision

KB of known founders: `{(Mira, Orchid Press), (Nora, Elm Press)}`.

```text
Mira founded Orchid Press. | KB match: True | sentence asserts founding: True
Mira visited Orchid Press. | KB match: True | sentence asserts founding: False
Nora reviewed Elm Press. | KB match: True | sentence asserts founding: False
Omar founded Vale Press. | KB match: False | sentence asserts founding: True
('Mira', 'Orchid Press') | any supporting sentence in bag: True
('Nora', 'Elm Press') | any supporting sentence in bag: False
```

| Finding | Example | Lesson |
|---|---|---|
| **False positive weak label** | Mira *visited* Orchid Press (KB match, no founding) | co-occurrence is not expression |
| **Bag with support** | Mira's bag: 1 of 2 sentences asserts founding | the *at-least-one* assumption holds |
| **Bag without support** | Nora's only retrieved sentence is a review | grouping does not guarantee evidence; the at-least-one assumption fails |
| **Unsupported negative inference** | Omar founded Vale Press, KB has no entry | KB incompleteness: a missing fact cannot establish a negative |

Bootstrapping expands its seed set; distant supervision uses the existing KB to label training evidence.

## 20. Section 20.2.5 - Open IE Predicate Boundaries

Arguments are supplied by brackets so that only the predicate decision is isolated:

```python
parts = re.fullmatch(r"\[([^\]]+)\] (.+?) \[([^\]]+)\]\.", marked)
```

```text
First word: took | Full tuple: ('Nora', 'took responsibility for', 'the archive')
First word: operates | Full tuple: ('Meridian Air', 'operates a hub at', 'Larch Airport')
First word: may | Full tuple: ('Mira', 'may have founded', 'Orchid Press')
```

- *took* alone loses the meaning carried by *responsibility for* -> keep the full phrase.
- Deleting *may have* turns a tentative claim into an assertion -> keep modal qualifiers.
- For the third sentence the "first word" heuristic returns *may*, which is not even the relation verb: first-word truncation fails in both directions.

This mimics one ReVerb design issue (longest relation phrase); ReVerb also applies syntactic POS constraints and a corpus-based lexical constraint, which this demo does not.

## 21. Section 20.2.6 - Evaluation

### 21.1 Exact Tuple Scoring

Held-out set = the four test candidates (documents 9-12), all type-correct. Two systems: **all pairs** (predict every PERSON-ORG candidate) vs the **classifier**:

```text
method: TP FP FN precision recall F1
all pairs (2, 2, 0, 0.5, 1.0, 0.67)
 Extra: [(10, 'Eli', 'Bay Press'), (12, 'Noa', 'Snow Press')]  Missed: []
classifier (2, 1, 0, 0.67, 1.0, 0.8)
 Extra: [(12, 'Noa', 'Snow Press')]  Missed: []
```

The F1 formula used is $2TP/(2TP+FP+FN)$, equivalent to the harmonic mean. The "all pairs" baseline shows that **type-compatible is not positive**: perfect recall, 0.5 precision. The classifier removes the *visited* FP; the remaining FP is the **negated sentence 12** (Section 17). Read the score *with* the error list: one F1 number would hide that the only residual error is a negation.

### 21.2 Sampled Precision Without Exhaustive Gold

```python
audit = [
    (("Nora", "took responsibility for", "archive"), True),
    (("Nora", "took responsibility for", "archive"), True),    # repeated evidence
    (("Nora", "took", "archive"), False),                     # truncated predicate
    (("Meridian Air", "operates a hub at", "Larch Airport"), True),
    (("Mira", "founded", "Orchid Press"), False),             # lost modal
    (("Mira", "may have founded", "Orchid Press"), True),
]
judgements = dict(audit)                                       # 6 records -> 5 distinct tuples
sample = Random(17).sample(sorted(judgements), 3)
```

```text
('Nora', 'took responsibility for', 'archive') | accepted: True
('Nora', 'took', 'archive') | accepted: False
('Mira', 'founded', 'Orchid Press') | accepted: False
Sampled tuple precision: 1 / 3
```

Interpretation:

- `dict(audit)` **deduplicates**: the repeated Nora record counts once, so frequent facts do not dominate the estimate.
- The estimate is **1/3** from a 3-tuple sample; the full distinct pool has 3 accepted out of 5 (**0.60**, computed here). The gap is sampling variance - a sample of 3 is far too small to trust.
- If **records** (repeated mentions) were sampled instead of distinct tuples, the pool precision would be 4/6 = 0.67 (computed here): repeated correct evidence inflates precision.
- The audit says **nothing about recall**: it never looks at facts the extractor missed.

## 22. Exit Ticket - Experiment 4 (Legal Transfer)

For *"Rule A cites Rule B and discusses Rule C"*:

| Item | Answer |
|---|---|
| Mentions | Rule A, Rule B, Rule C (type RULE) |
| Type-compatible directed candidates for `CITES` (Rule -> Rule) | all 6: A->B, A->C, B->A, B->C, C->A, C->B |
| Gold `CITES` edges | A -> B only |
| First method to try | a pattern baseline with scope handling (citation verbs are formulaic and the data is small), then supervised classification with entity markers once gold pairs accumulate (medium) |

## 23. Cross-Notebook Synthesis

| Lesson | Part I evidence | Part II evidence |
|---|---|---|
| A candidate is not a relation | 44 candidates vs 13 gold | "all pairs" baseline: P 0.50 |
| Direction is part of the tuple | reverse pairs always `NO_RELATION`; passive rule swaps groups | `direction=reverse` features; Omar is source though second |
| Scope cues decide truth | FPs on *if* and *may* | FP on *did not found* |
| Unseen cues cannot be learned | no *if*/*may* in training split | *did/not/found* absent from training vocabulary |
| Evaluate on held-out data, read errors | rule F1 1.0 is in-sample | score printed with Extra/Missed lists |
| Predicate source shapes errors | annotator (fixed CITES schema) | pattern, seeds (drift), KB (false positives), sentence (boundaries) |

## Related

- [[Classical Relation Extraction]] - Lecture 17 theory note: schema, candidates, phenomena, method families, evaluation
- [[Low-Resource Information Extraction - Notebook]] - Lecture 16: rules, KB votes and TF-IDF + logistic regression on weak labels
- [[Legal Information Extraction and Knowledge Graphs - Notebook]] - Lecture 14: legal mentions and the hand-asserted `ex:interprets` edges
- [[Advanced Named Entity Recognition - Notebook]] - candidate enumeration and logistic regression for spans, the NER analogue of pair classification
- [[TF-IDF and Static Embeddings - Notebook]] - `TfidfVectorizer` basics
- [[Transformer and Joint Entity-Relation Extraction - Notebook]] - Lecture 18: the same marked-pair idea with DistilBERT fine-tuning and a toy joint model
- [[Advanced Text Analytics]] - course hub

## Sources

- [[ATA_L17_Relation_Extraction_I_companion.ipynb]] (AY 2026/2027)
- [[ATA_L17_Chapter20_Companion.ipynb]] (AY 2026/2027)
