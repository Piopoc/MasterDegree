---
type: course-note
date: 2026-11-27
tags:
  - course
  - advanced-text-analytics
  - notebook
  - low-resource-ie
  - weak-supervision
  - active-learning
  - scikit-learn
course: "[[Advanced Text Analytics]]"
sources:
  - "[[ATA_L16_notebook]]"
ai-first: true
---

## For Future Agent

Notebook companion for Lecture 16, `ATA_L16_Low_Resource_IE_companion.ipynb`, derived from `raw/ATA_L16_notebook.md` - an **analysis report** of the notebook (written by someone who re-executed it with scikit-learn 1.9.1 and added diagnostics), not the notebook itself. Pipeline: 44 legal candidate spans, 7 classes -> 8 labeling functions (rules, gazetteers, mock KB, noisy capitalization heuristic) -> LF diagnostics -> majority vote -> TF-IDF + logistic regression -> one round of entropy-based active learning. Key results: weak labels 96.6% accurate but only 65.9% coverage; end model 35.7% test accuracy because **no `NONE` and only one `PERSON` training example** survive; the AL "gain" to 55.6% is an artefact of shrinking the test subset; an improved heuristic (TODO 1) lifts coverage to 79.5% and accuracy to 42.9%. All aggregate numbers were re-derived here from the report's appendix table and match. Theory note: [[Low-Resource Information Extraction]].

## 1. Purpose

The notebook asks: *how can imperfect resources and limited expert time give useful supervision?* It is a **teaching** pipeline - each source stays visible, each vote is traceable - not an experiment. Learning objectives:

1. distinguish rules for direct extraction from rules for weak supervision;
2. combine noisy sources with labeling functions (LFs);
3. examine coverage, overlap and conflict;
4. explain how distant supervision transfers labels from a KB;
5. use active learning to select examples for annotation;
6. keep a small trusted gold set for evaluation.

| Stage | Notebook sections | Content |
|---|---|---|
| Motivation | 1 | why low-resource IE |
| Data | 2 | 44 spans with context and a hidden gold label |
| Supervision sources | 3-6 | rules, gazetteers, distant supervision, noisy heuristic |
| Label combination | 7-10 | LF matrix, diagnostics, majority vote, error inspection |
| End model | 11 | TF-IDF + logistic regression on weak labels |
| Active learning | 12-13 | entropy selection, one simulated round |
| Synthesis | 14-15 | comparison table, hybrid workflow diagram |
| Exercises | 16-17 | TODO 1 (fix an LF), TODO 2 (batch selection) |
| Critical notes | 18-20 | simplifications, link to relation extraction, references |

(The report once mentions a "Section 22" warning about gold labels for the full pool, although it lists only 20 sections - probably a slip; the warning itself is consistent with Section 18.)

## 2. Data

Each of the 44 records has three fields: `span` (candidate string), `context` (one sentence containing it), `gold` (hidden true type, evaluation only). Spans are **given**, so the task is **span classification**, not full NER ([[Advanced Named Entity Recognition]]).

| Class | Count | Share | Example |
|---|---:|---:|---|
| `NONE` | 10 | 22.7% | *Monday*, *the applicant*, *document* |
| `LEGAL_TOPIC` | 7 | 15.9% | *right to erasure*, *personal data* |
| `COURT` | 6 | 13.6% | *Court of Justice*, *Tribunal* |
| `ORGANIZATION` | 6 | 13.6% | *European Commission*, *supervisory authority* |
| `PROVISION` | 5 | 11.4% | *Article 46(1)*, *Section 5* |
| `LEGAL_ACT` | 5 | 11.4% | *GDPR*, *Directive 95/46/EC* |
| `PERSON` | 5 | 11.4% | *Maximillian Schrems*, *Maria Rossi* |

### 2.1 Deliberate Hard Cases

| Row | Span | Gold | Why it is hard |
|---|---|---|---|
| 41 | *Court* | `COURT` | bare head noun... |
| 42 | *Article* | `NONE` | ...same shape, different class |
| 43 | *Regulation* | `NONE` | ...same shape, different class |
| 34 | *Commission* | `ORGANIZATION` | no modifier |
| 37 | *supervisory authority* | `ORGANIZATION` | lowercase - defeats capitalization cues |

These test whether a model uses **context** and not only surface form.

### 2.2 Train/Test Split

Fixed and **positional**: rows 0-29 train, rows 30-43 test. Not stratified, so the test set (n = 14) has **no `PROVISION` and no `LEGAL_ACT`**:

| `NONE` | `ORGANIZATION` | `COURT` | `PERSON` | `LEGAL_TOPIC` | `PROVISION` | `LEGAL_ACT` |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 3 | 2 | 2 | 2 | 0 | 0 |

Consequence: the classification report has two zero-support rows containing only false positives, which drags macro-F1 down and makes it hard to interpret.

## 3. The Labeling Functions

Each LF takes one row and returns a label or `ABSTAIN`. Eight LFs in four families:

| Family | LF | Fires when | Emits |
|---|---|---|---|
| **Rule** | `provision_regex` | `Article`/`Section` + number + optional parenthesized parts (`Article 5(1)(a)`) | `PROVISION` |
| **Rule** | `legal_act_pattern` | span contains `Regulation`, `Directive`, `Convention`, or is `GDPR` (word-boundary search) | `LEGAL_ACT` |
| **Rule** | `court_pattern` | lowercase span contains `court`, or is `tribunal` | `COURT` |
| **Gazetteer** | `person_dict` | exact, case-insensitive match against 5 names | `PERSON` |
| **Gazetteer** | `org_dict` | same, 6 organizations | `ORGANIZATION` |
| **Gazetteer** | `topic_dict` | same, 7 legal topics | `LEGAL_TOPIC` |
| **Distant supervision** | `distant_kb` | exact, **case-sensitive** match in a 9-entry mock KB | KB type |
| **Noisy heuristic** | `capitalized_org_guess` | multi-word span, every word capitalized | `ORGANIZATION` |

A minimal shape of the heuristic, to see why it is noisy:

```python
def capitalized_org_guess(row):
    words = row["span"].split()
    if len(words) >= 2 and all(w[0].isupper() for w in words):
        return "ORGANIZATION"
    return "ABSTAIN"
```

Person names (*Maria Rossi*) and courts (*General Court*) are also capitalized multi-word spans - so the heuristic fires on them with the wrong label. It was added **on purpose** to create conflicts. *Council of the European Union* escapes it because *of* and *the* are lowercase.

**Correlated sources.** All 9 KB entries are also matched by a rule or a gazetteer, so `distant_kb` adds **zero new coverage** - it only adds a second vote for things already labeled. Majority vote counts those two correlated votes as independent evidence; a learned label model (Ratner et al. 2016) would detect the correlation.

## 4. LF Diagnostics

The notebook reports coverage only; the report adds accuracy-when-active (needs gold - in a real project this would come from a dev set).

| LF | Active rows | Coverage | Accuracy when active |
|---|---:|---:|---:|
| `capitalized_org_guess` | 10 | 22.7% | **30.0%** |
| `distant_kb` | 9 | 20.5% | 100.0% |
| `topic_dict` | 7 | 15.9% | 100.0% |
| `legal_act_pattern` | 6 | 13.6% | 83.3% |
| `court_pattern` | 6 | 13.6% | 100.0% |
| `org_dict` | 6 | 13.6% | 100.0% |
| `provision_regex` | 5 | 11.4% | 100.0% |
| `person_dict` | 5 | 11.4% | 100.0% |

**The highest-coverage LF is the least accurate one** - the notebook's slogan *coverage is not accuracy* in one table. The single `legal_act_pattern` error is the bare word *Regulation* (row 43, gold `NONE`): a word-boundary search fires on the generic noun as well as on a real act.

Matrix-level:

- **Overlap**: 17/44 rows (38.6%) have two or more active LFs.
- **Conflict**: 7/44 rows (15.9%) - all caused by `capitalized_org_guess`: two courts (*General Court*, *Supreme Court*) and five person names labeled `ORGANIZATION`.

The notebook inspects these errors **before** training a model (Section 10) - good engineering order: fix the teachers before teaching.

## 5. Majority-Vote Aggregation

Rule: most frequent non-abstaining vote; **tie -> abstain**. Confidence = share of active LFs that agree with the winner.

| Result | Value |
|---|---|
| Weak-label coverage | 29/44 = **65.9%** |
| Accuracy on covered rows | 28/29 = **96.6%** (the error: *Regulation*) |

Where the 15 uncovered rows come from:

| Group | Rows | Cause |
|---|---|---|
| **Ties** | 6: *General Court*, *Supreme Court*, *Maria Rossi*, *John Smith*, *Anna Bianchi*, *David Miller* | one correct vote vs one `ORGANIZATION` vote -> tie -> abstain (confidence 0.50) |
| **No active LF** | 9: all `NONE` spans (*Monday*, *three months*, *the applicant*, *appeal*, *document*, *Tuesday*, *request*, *paragraph*, *Article*) | no LF can emit `NONE` |

Two lessons:

- The noisy LF causes **lost** labels, not wrong ones. *Maximillian Schrems* survives only because it has two correct votes (`person_dict` + `distant_kb`) against one (confidence 0.67).
- The `NONE` class is **structurally invisible** to the supervision layer.

## 6. The Discriminative End Model

```python
from sklearn.pipeline import make_pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

text = df["span"] + " [CTX] " + df["context"]
model = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2)),
    LogisticRegression(class_weight="balanced", max_iter=1000),
)
model.fit(text[train_covered], weak_label[train_covered])
```

(Reconstructed from the report's description - word 1-2-gram TF-IDF over `span [CTX] context`, class-balanced logistic regression; exact arguments such as `max_iter` are not stated.)

Only the **21 of 30** training rows with a weak label are used:

| `PROVISION` | `LEGAL_ACT` | `LEGAL_TOPIC` | `ORGANIZATION` | `COURT` | `PERSON` | `NONE` |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 5 | 5 | 3 | 2 | **1** | **0** |

### 6.1 Results

Test accuracy **35.7%** (5/14), macro-F1 0.23.

| Span | Gold | Predicted | OK |
|---|---|---|:---:|
| Tribunal | COURT | LEGAL_TOPIC | no |
| Anna Bianchi | PERSON | ORGANIZATION | no |
| David Miller | PERSON | LEGAL_TOPIC | no |
| Council of the European Union | ORGANIZATION | ORGANIZATION | yes |
| Commission | ORGANIZATION | ORGANIZATION | yes |
| data minimisation | LEGAL_TOPIC | LEGAL_TOPIC | yes |
| proportionality | LEGAL_TOPIC | COURT | no |
| supervisory authority | ORGANIZATION | ORGANIZATION | yes |
| Tuesday | NONE | ORGANIZATION | no |
| request | NONE | LEGAL_ACT | no |
| paragraph | NONE | LEGAL_TOPIC | no |
| Court | COURT | COURT | yes |
| Article | NONE | PROVISION | no |
| Regulation | NONE | LEGAL_ACT | no |

### 6.2 Why It Fails

| Cause | Effect | Errors explained |
|---|---|---|
| **Missing class** - zero `NONE` training rows | a classifier cannot predict a class it never saw | 5 of 9 (every `NONE` row) |
| **Class starvation** - one `PERSON` row | the class is not learned | 2 (both test persons) |
| **Shared feature space** - span and context in one TF-IDF vector | *proportionality* in *"The court assessed proportionality."* -> `COURT`, because the context word *court* weighs as much as a span word | 1 |

The `[CTX]` separator does not help: TF-IDF puts every token into the same vocabulary, so *court* in the span and *court* in the context are the **same feature**.

**The central diagnosis**: weak labels are 96.6% accurate, yet the model trained on them is 35.7% accurate. The bottleneck is **not label noise** but **systematic coverage gaps** - classes the LFs never produce.

## 7. Active Learning Round

1. The model predicts class probabilities on each test row and computes entropy.
2. The 5 rows with the highest entropy go to a **simulated oracle** (the hidden gold label).
3. They are added to the training set; the model is retrained.
4. Accuracy is measured on the 9 remaining test rows.

### 7.1 The Posterior Is Nearly Uniform

Maximum entropy for 7 classes is $\ln 7 \approx 1.946$. The selected rows have $H \approx 1.77$ (91% of maximum) and $\max_k p \approx 0.19$-$0.21$, barely above the uniform $1/7 \approx 0.143$. The model is uncertain on **every** test row, so ranking by entropy carries little information - uncertainty sampling degenerates towards random sampling.

Selected batch: *David Miller*, *Anna Bianchi*, *Tribunal*, *paragraph*, *request* - two `PERSON` and two `NONE`, exactly the classes the weak labels miss. So the selection is useful **in principle** - but note it contains two near-duplicate person names (the diversity problem from the theory note).

### 7.2 The Gain That Is Not There

| Model | Evaluated on | Accuracy |
|---|---|---|
| first model | all 14 test rows | 35.7% |
| retrained model (after AL) | remaining 9 rows | 55.6% |
| **first model** | **same remaining 9 rows** | **55.6%** (identical predictions) |

The jump from 35.7% to 55.6% comes entirely from **removing 5 hard rows** from the evaluation set. Why the 5 new labels change nothing:

- the 3 remaining `NONE` rows (*Tuesday*, *Article*, *Regulation*) share no words with the 2 new `NONE` examples (*paragraph*, *request*); a bag-of-words model cannot generalize from two lexically unrelated examples;
- no `PERSON` row is left in the evaluation set, so the 2 new `PERSON` labels cannot show any effect.

Root cause: the notebook uses **the test set as the annotation pool** (an acknowledged simplification). Pre- and post-AL scores are therefore measured on different data and are not comparable.

## 8. TODO 1: Fixing the Noisy Heuristic

An improved `capitalized_org_guess` (the report's own solution, not part of the notebook) fires only if:

- the span has 2+ capitalized words, **and**
- one word is an organizational cue (*Commission*, *Authority*, *Council*, *Union*, *Ireland*), **and**
- the span does not contain *court*.

| Metric | Original | Improved |
|---|---:|---:|
| Heuristic coverage | 22.7% | 6.8% |
| Heuristic accuracy | 30.0% | 100.0% |
| Rows with conflict | 15.9% | 0.0% |
| Weak-label coverage | 65.9% | **79.5%** |
| Weak-label accuracy | 96.6% | 97.1% |
| `PERSON` training examples | 1 | 3 |
| `COURT` training examples | 2 | 4 |
| Test accuracy | 35.7% | **42.9%** |

Re-derivation: the 6 tie rows now get their correct label, so coverage goes from 29 to 35 of 44 (79.5%), with the *Regulation* error still there (34/35 = 97.1%). The heuristic now fires on only 3 rows (*European Commission*, *Facebook Ireland*, *Data Protection Authority*, 3/44 = 6.8%). In training, *Maria Rossi* and *John Smith* join *Schrems* (`PERSON` 1 -> 3), *General Court* and *Supreme Court* join (`COURT` 2 -> 4). On test, *Tribunal* becomes correct (6/14 = 42.9%).

**Counter-intuitive lesson**: *lowering* one LF's coverage *raised* the aggregate coverage, because the noisy LF was erasing correct labels through ties. Still unfixed: both test persons and all `NONE` rows. Caveat: the cue list is tiny and fitted to this dataset - in a real project an expert validates it on a dev set.

## 9. TODO 2: Diversity-Aware Batch Selection

The exercise replaces top-5 entropy with a selector that also enforces diversity. A standard greedy recipe (one possible solution, in the spirit of the report's recommendation):

```python
from sklearn.metrics.pairwise import cosine_distances

def select_diverse(X, entropy, k=5, alpha=0.5):
    chosen = [int(entropy.argmax())]
    while len(chosen) < k:
        d = cosine_distances(X, X[chosen]).min(axis=1)  # distance to nearest chosen
        score = alpha * entropy / entropy.max() + (1 - alpha) * d
        score[chosen] = -1
        chosen.append(int(score.argmax()))
    return chosen
```

`alpha` trades uncertainty against novelty; $d$ is the cosine distance in TF-IDF space to the closest already-selected item, so a second person name right after *David Miller* gets a low diversity score. With a near-uniform posterior (Section 7.1) the diversity term effectively drives the choice.

## 10. Critical Assessment

**Strengths**: every LF is a few lines and every vote is traceable; correct conceptual separations (direct extraction vs weak supervision, and weak supervision vs active learning); honest list of simplifications; error inspection before training; a bridge to relation extraction (Section 19).

**Methodological weaknesses** (acceptable for teaching, not to be copied into a real experiment):

| # | Weakness | Consequence |
|---|---|---|
| 1 | no negative LF | `NONE`, usually the largest class in real IE, is never learned |
| 2 | non-stratified split | two classes absent from test; macro scores hard to read |
| 3 | evaluation on a changing subset | the AL gain is an artefact |
| 4 | correlated sources | MV counts the same evidence twice |
| 5 | shared feature space for span and context | span word and context word are indistinguishable |
| 6 | near-uniform posterior with 21 training rows | uncertainty sampling ~ random sampling |

## 11. Recommendations

**Weak supervision**

1. Add at least one **negative LF**: weekdays and months; generic heads (*paragraph*, *request*, *document*); bare *Article* / *Regulation* without a number.
2. Make `legal_act_pattern` require an **identifier** (a number or known acronym) - removes the *Regulation* error.
3. Report LF **accuracy** on a small dev gold set, not only coverage.
4. Compare MV with a learned label model (`snorkel.labeling.model.LabelModel`).

**Model**

5. Use a **stratified** split so every class appears in test.
6. Use **separate feature spaces** for span and context (two vectorizers in a `ColumnTransformer`), plus **character n-grams** on the span so *Article 8* and *Article 17* share features.

**Active learning**

7. Keep three disjoint sets: weak-label training pool, annotation pool, untouched gold test set.
8. Evaluate before and after each round on the **same** test set.
9. Add a **random-sampling baseline** with the same budget; without it no gain can be attributed to the strategy.
10. For TODO 2, combine entropy with a diversity term (Section 9).

A sketch of recommendation 6:

```python
from sklearn.compose import ColumnTransformer

features = ColumnTransformer([
    ("span_words", TfidfVectorizer(ngram_range=(1, 2)), "span"),
    ("span_chars", TfidfVectorizer(analyzer="char_wb", ngram_range=(2, 4)), "span"),
    ("context",    TfidfVectorizer(ngram_range=(1, 2)), "context"),
])
```

Now *court* in the context and *court* in the span live in different columns, so the model can learn that only the second makes the span a `COURT`.

## 12. Takeaways

1. Weak labels can be **precise and still useless** if whole classes are missing - always check the class distribution of the weak training set.
2. A noisy LF under majority vote with tie-abstention **destroys** labels rather than corrupting them.
3. Correlated sources inflate confidence without adding coverage.
4. Uncertainty sampling needs a model whose uncertainty is informative.
5. Compare before/after on the **same** test set, against a random baseline - otherwise the gain is not measurable.
6. Fixing the teachers (LFs) gave more (35.7% -> 42.9%) than one AL round (no gain).

## Appendix: Full Weak-Label Table

Confidence = share of active LFs agreeing with the MV winner (0.50 = tie, 0.00 = no active LF).

| # | Span | Gold | Weak label | Conf. | Active LFs |
|---:|---|---|---|---:|---:|
| 0 | Article 46(1) | PROVISION | PROVISION | 1.00 | 1 |
| 1 | Article 17 | PROVISION | PROVISION | 1.00 | 1 |
| 2 | Section 5 | PROVISION | PROVISION | 1.00 | 1 |
| 3 | Regulation (EU) 2016/679 | LEGAL_ACT | LEGAL_ACT | 1.00 | 2 |
| 4 | GDPR | LEGAL_ACT | LEGAL_ACT | 1.00 | 2 |
| 5 | Directive 95/46/EC | LEGAL_ACT | LEGAL_ACT | 1.00 | 2 |
| 6 | Court of Justice | COURT | COURT | 1.00 | 2 |
| 7 | General Court | COURT | ABSTAIN | 0.50 | 2 |
| 8 | Supreme Court | COURT | ABSTAIN | 0.50 | 2 |
| 9 | Maximillian Schrems | PERSON | PERSON | 0.67 | 3 |
| 10 | Maria Rossi | PERSON | ABSTAIN | 0.50 | 2 |
| 11 | John Smith | PERSON | ABSTAIN | 0.50 | 2 |
| 12 | European Commission | ORGANIZATION | ORGANIZATION | 1.00 | 3 |
| 13 | Facebook Ireland | ORGANIZATION | ORGANIZATION | 1.00 | 2 |
| 14 | Data Protection Authority | ORGANIZATION | ORGANIZATION | 1.00 | 2 |
| 15 | right to erasure | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 2 |
| 16 | appropriate safeguards | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 1 |
| 17 | personal data | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 2 |
| 18 | legal certainty | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 1 |
| 19 | legitimate interest | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 1 |
| 20 | Monday | NONE | ABSTAIN | 0.00 | 0 |
| 21 | three months | NONE | ABSTAIN | 0.00 | 0 |
| 22 | the applicant | NONE | ABSTAIN | 0.00 | 0 |
| 23 | appeal | NONE | ABSTAIN | 0.00 | 0 |
| 24 | document | NONE | ABSTAIN | 0.00 | 0 |
| 25 | Article 8 | PROVISION | PROVISION | 1.00 | 1 |
| 26 | Article 5(1)(a) | PROVISION | PROVISION | 1.00 | 1 |
| 27 | Regulation 1/2003 | LEGAL_ACT | LEGAL_ACT | 1.00 | 1 |
| 28 | Convention | LEGAL_ACT | LEGAL_ACT | 1.00 | 1 |
| 29 | European Court of Human Rights | COURT | COURT | 1.00 | 2 |
| 30 | Tribunal | COURT | COURT | 1.00 | 1 |
| 31 | Anna Bianchi | PERSON | ABSTAIN | 0.50 | 2 |
| 32 | David Miller | PERSON | ABSTAIN | 0.50 | 2 |
| 33 | Council of the European Union | ORGANIZATION | ORGANIZATION | 1.00 | 1 |
| 34 | Commission | ORGANIZATION | ORGANIZATION | 1.00 | 1 |
| 35 | data minimisation | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 1 |
| 36 | proportionality | LEGAL_TOPIC | LEGAL_TOPIC | 1.00 | 1 |
| 37 | supervisory authority | ORGANIZATION | ORGANIZATION | 1.00 | 1 |
| 38 | Tuesday | NONE | ABSTAIN | 0.00 | 0 |
| 39 | request | NONE | ABSTAIN | 0.00 | 0 |
| 40 | paragraph | NONE | ABSTAIN | 0.00 | 0 |
| 41 | Court | COURT | COURT | 1.00 | 1 |
| 42 | Article | NONE | ABSTAIN | 0.00 | 0 |
| 43 | Regulation | NONE | LEGAL_ACT | 1.00 | 1 |

Interesting detail: *Convention* (row 28) is gold `LEGAL_ACT` while *Regulation* (row 43) is gold `NONE` - both bare nouns caught by the same pattern. The context decides; the pattern cannot see it.

## Related

- [[Low-Resource Information Extraction]] - Lecture 16 theory note: supervision spectrum, label models, active learning, gold isolation
- [[Legal Information Extraction and Knowledge Graphs - Notebook]] - Lecture 14: the same legal entity classes extracted with regex + `EntityRuler`
- [[Automatic Term Extraction - Notebook]] - Lecture 15: same GDPR domain, TF-IDF signals
- [[Advanced Named Entity Recognition - Notebook]] - span classification with logistic regression and the `NONE` imbalance
- [[TF-IDF and Static Embeddings - Notebook]] - `TfidfVectorizer` basics
- [[Advanced Text Analytics]] - course hub
- [[Classical Relation Extraction - Notebook]] - Lecture 17: distant supervision bags, bootstrapping drift and a TF-IDF + logistic regression relation classifier

## Sources

- [[ATA_L16_notebook]] (AY 2026/2027)
