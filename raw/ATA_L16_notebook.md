# Analysis Report: Lecture 16 Companion Notebook — Low-Resource Information Extraction

**Source file:** `ATA_L16_Low_Resource_IE_companion.ipynb`
**Course:** Advanced Text Analytics (ATA), Lecture 16
**Scope of the report:** structure, method, results, limitations, and recommendations
**Writing standard:** ASD-STE100 Simplified Technical English (approximately 80% compliance; some academic terms are kept where no approved word gives the same meaning)

---

## Abstract

This report analyses the companion notebook of Lecture 16. The notebook shows a small pipeline for Information Extraction (IE) when gold labels are scarce. It uses 44 legal spans and seven entity types. The pipeline uses four sources of supervision: rules, dictionaries, distant supervision, and one noisy heuristic. Majority vote combines these sources into weak labels. A TF–IDF and logistic regression classifier then learns from the weak labels. Finally, one round of uncertainty-based active learning selects five examples for human annotation.

The weak labels have high precision (96.6%) but low coverage (65.9%). The classifier has low accuracy on the held-out set (35.7%). We re-ran the notebook and found two important causes. First, the weak-label training set contains no `NONE` examples, so the model cannot predict this class. Second, the noisy heuristic removes most `PERSON` examples from the training set. We also found that the active-learning round gives no real gain. The apparent increase from 0.36 to 0.56 accuracy comes from a change of the evaluation subset, not from a better model. The report gives these findings with evidence and recommends specific changes.

---

## 1. Introduction

### 1.1 Problem statement

Many specialised domains have a large quantity of unlabelled text. They also have dictionaries, ontologies, and expert rules. But they have only a small quantity of expert annotation. The notebook asks this question: *how can imperfect resources and limited expert time give useful supervision?*

### 1.2 Learning objectives of the notebook

The notebook gives six objectives. The student must be able to:

1. Distinguish rules for direct extraction from rules for weak supervision.
2. Combine noisy sources with labeling functions (LFs).
3. Examine coverage, overlap, and conflict.
4. Explain how distant supervision transfers labels from a knowledge base (KB).
5. Use active learning to select examples for manual annotation.
6. Keep a small trusted gold set for evaluation.

### 1.3 Method of this analysis

We read all 44 cells of the notebook. We then executed the code again (scikit-learn 1.9.1). The outputs agree with the stored outputs. We also added diagnostic code. This code calculates the accuracy of each LF, the class distribution of the training set, and the predictions for each test row. Section 6 gives two small additional experiments. These experiments are ours. They are not part of the original notebook.

---

## 2. Structure of the Notebook

The notebook has 20 sections. Table 1 shows the logical stages.

**Table 1 — Logical stages of the notebook**

| Stage | Sections | Content |
|---|---|---|
| Motivation | 1 | Why low-resource IE is necessary |
| Data | 2 | 44 candidate spans with context and a hidden gold label |
| Supervision sources | 3–6 | Rules, gazetteers, distant supervision, noisy heuristic |
| Label combination | 7–10 | LF matrix, diagnostics, majority vote, error inspection |
| End model | 11 | TF–IDF + logistic regression trained on weak labels |
| Active learning | 12–13 | Entropy-based selection and one simulated round |
| Synthesis | 14–15 | Comparison table and hybrid workflow diagram |
| Exercises | 16–17 | Two TODO tasks (LF diagnosis, batch selection) |
| Critical notes | 18–20 | Simplifications, link to relation extraction, references |

The notebook is a teaching tool. Each source of supervision stays visible. The authors say this clearly in Section 18. The design choices are therefore didactic, not experimental.

---

## 3. Data

### 3.1 Composition

The dataset has 44 records. Each record has three fields:

- `span`: the candidate entity string;
- `context`: one sentence that contains the span;
- `gold`: the hidden correct type, used only for evaluation.

The notebook gives the candidate spans. It does not detect them. Thus the task is **span classification**, not full named-entity recognition.

**Table 2 — Gold class distribution**

| Class | Count | Share |
|---|---:|---:|
| `NONE` | 10 | 22.7% |
| `LEGAL_TOPIC` | 7 | 15.9% |
| `COURT` | 6 | 13.6% |
| `ORGANIZATION` | 6 | 13.6% |
| `PROVISION` | 5 | 11.4% |
| `LEGAL_ACT` | 5 | 11.4% |
| `PERSON` | 5 | 11.4% |

### 3.2 Hard cases

The authors include some ambiguous spans on purpose:

- `Court` (row 41) is a `COURT`, but `Article` (row 42) and `Regulation` (row 43) are `NONE`. All three are bare head nouns.
- `Commission` (row 34) is an `ORGANIZATION` without a modifier.
- `supervisory authority` (row 37) is lowercase, but it is an `ORGANIZATION`.

These cases test whether a model can use context and not only surface form.

### 3.3 Train/test split

The split is fixed and positional: rows 0–29 for training, rows 30–43 for test. The split is not stratified. As a result, the test set has **no** `PROVISION` and **no** `LEGAL_ACT` gold examples (Table 3). The classification report therefore shows rows with zero support for these two classes. These rows contain only false positives.

**Table 3 — Gold distribution of the test set (n = 14)**

| `NONE` | `ORGANIZATION` | `COURT` | `PERSON` | `LEGAL_TOPIC` | `PROVISION` | `LEGAL_ACT` |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 3 | 2 | 2 | 2 | 0 | 0 |

---

## 4. Supervision Sources (Labeling Functions)

Each LF receives one row. It returns one class label or `ABSTAIN`. The notebook defines eight LFs in four families.

### 4.1 Deterministic rules

- `provision_regex`: matches `Article` or `Section`, then a number, then optional parenthesised parts (for example, `Article 5(1)(a)`).
- `legal_act_pattern`: fires when the span contains `Regulation`, `Directive`, or `Convention`, or when the span is `GDPR`.
- `court_pattern`: fires when the lowercase span contains `court`, or when it is `tribunal`.

### 4.2 Dictionaries (gazetteers)

- `person_dict`: five person names.
- `org_dict`: six organisation names.
- `topic_dict`: seven legal topics.

Matching is exact and case-insensitive. The notebook correctly states that a dictionary match is a weak label, not the truth.

### 4.3 Distant supervision

`distant_kb` looks up the span in a mock KB of nine entries. Matching is exact and case-sensitive. The notebook warns that KB alignment is noisy: a KB fact does not guarantee the same meaning in every context.

### 4.4 Noisy heuristic

`capitalized_org_guess` labels every multi-word span with only capitalised words as `ORGANIZATION`. The authors add this LF on purpose to cause conflicts.

### 4.5 Observation: overlap between sources

The dictionaries and the KB are not independent. All nine KB entries are also matched by a rule or by a gazetteer. Thus `distant_kb` adds **no new coverage** in this dataset. It only adds a second vote. Majority vote treats two correlated votes as two independent votes. This is a known weakness that a learned label model (Ratner et al., 2016) tries to correct.

---

## 5. Results

### 5.1 LF diagnostics

The notebook reports coverage only. We also calculated the accuracy of each LF when it is active (Table 4).

**Table 4 — Coverage and accuracy of each LF (n = 44)**

| Labeling function | Active rows | Coverage | Accuracy when active |
|---|---:|---:|---:|
| `capitalized_org_guess` | 10 | 22.7% | **30.0%** |
| `distant_kb` | 9 | 20.5% | 100.0% |
| `topic_dict` | 7 | 15.9% | 100.0% |
| `legal_act_pattern` | 6 | 13.6% | 83.3% |
| `court_pattern` | 6 | 13.6% | 100.0% |
| `org_dict` | 6 | 13.6% | 100.0% |
| `provision_regex` | 5 | 11.4% | 100.0% |
| `person_dict` | 5 | 11.4% | 100.0% |

The LF with the highest coverage is also the LF with the lowest accuracy. This result supports the statement of the notebook: *coverage is not accuracy*.

The single error of `legal_act_pattern` is the bare noun `Regulation` (row 43). The pattern uses a word boundary search, so it fires on the generic word as well as on a real act.

### 5.2 Overlap and conflict

- Rows with two or more active LFs: **38.6%** (17 of 44).
- Rows with conflicting LFs: **15.9%** (7 of 44).

All seven conflicts have the same cause: `capitalized_org_guess`. It labels two courts (`General Court`, `Supreme Court`) and five person names as `ORGANIZATION`.

### 5.3 Majority-vote aggregation

The aggregation rule selects the most frequent non-abstaining vote. It abstains on a tie.

- Weak-label coverage: **29 of 44 (65.9%)**.
- Weak-label accuracy on covered rows: **96.6%** (28 of 29).

The 15 uncovered rows belong to two groups:

1. **Ties (6 rows).** `General Court`, `Supreme Court`, and four person names have one correct vote and one `ORGANIZATION` vote. The tie rule then abstains. Thus the noisy LF does not cause wrong labels here. It causes *lost* labels.
2. **No active LF (9 rows).** These rows are all `NONE` spans. No LF can emit `NONE`.

`Maximillian Schrems` keeps its `PERSON` label because two LFs (`person_dict` and `distant_kb`) agree against one.

### 5.4 Discriminative model

The input text is the span, a separator token `[CTX]`, and the context. The model is a TF–IDF vectoriser (word unigrams and bigrams) followed by a class-balanced logistic regression.

Only 21 of the 30 training rows have a weak label. Table 5 shows their distribution.

**Table 5 — Class distribution of the weak-label training set (n = 21)**

| `PROVISION` | `LEGAL_ACT` | `LEGAL_TOPIC` | `ORGANIZATION` | `COURT` | `PERSON` | `NONE` |
|---:|---:|---:|---:|---:|---:|---:|
| 5 | 5 | 5 | 3 | 2 | 1 | **0** |

Test accuracy is **35.7%** (5 of 14). Macro-F1 is 0.23. Table 6 gives each prediction.

**Table 6 — Predictions of the first model on the test set**

| Span | Gold | Predicted | Correct |
|---|---|---|:---:|
| Tribunal | COURT | LEGAL_TOPIC | ✗ |
| Anna Bianchi | PERSON | ORGANIZATION | ✗ |
| David Miller | PERSON | LEGAL_TOPIC | ✗ |
| Council of the European Union | ORGANIZATION | ORGANIZATION | ✓ |
| Commission | ORGANIZATION | ORGANIZATION | ✓ |
| data minimisation | LEGAL_TOPIC | LEGAL_TOPIC | ✓ |
| proportionality | LEGAL_TOPIC | COURT | ✗ |
| supervisory authority | ORGANIZATION | ORGANIZATION | ✓ |
| Tuesday | NONE | ORGANIZATION | ✗ |
| request | NONE | LEGAL_ACT | ✗ |
| paragraph | NONE | LEGAL_TOPIC | ✗ |
| Court | COURT | COURT | ✓ |
| Article | NONE | PROVISION | ✗ |
| Regulation | NONE | LEGAL_ACT | ✗ |

We identify three causes for the errors:

1. **Missing class.** The training set has no `NONE` example. The model cannot predict `NONE`. Thus all five `NONE` rows are wrong. This alone explains 5 of the 9 errors.
2. **Class starvation.** Only one `PERSON` example remains for training. The model does not learn the class. Both test persons are wrong.
3. **Lexical cues in context.** `proportionality` is predicted as `COURT` because its context is *"The court assessed proportionality."* The bag-of-words model gives weight to the word `court` in the context. The `[CTX]` token does not separate span features from context features, because TF–IDF puts all tokens in one vector space.

The weak labels are 96.6% accurate. But the model trained on them is only 35.7% accurate. Therefore the main problem is not label noise. The main problem is **systematic gaps in coverage**: the LFs never produce some classes.

### 5.5 Active learning

The model computes the class probabilities for each test row. It then computes the entropy. The five rows with the highest entropy go to a simulated oracle (the gold label).

The maximum possible entropy for seven classes is ln 7 ≈ 1.946. The selected rows have an entropy of approximately 1.77, and a maximum probability of approximately 0.19–0.21. The distribution is therefore almost uniform. The model is uncertain on **all** test rows, not only on the selected ones. In this condition, the ranking by entropy has little discriminative value.

The selected batch is: `David Miller`, `Anna Bianchi`, `Tribunal`, `paragraph`, `request`. This batch contains two `PERSON` and two `NONE` examples. These are the two classes that the weak labels miss. The selection is therefore useful in principle.

After retraining, the notebook reports **55.6%** accuracy on the remaining nine rows. This looks like a gain from 35.7%. **It is not a real gain.** We evaluated the *first* model on the *same* nine rows. Its accuracy is also **55.6%**, and its predictions are identical to the predictions of the second model. The apparent improvement comes only from the removal of five difficult rows from the evaluation set.

There are two reasons why the new labels have no effect:

- The three remaining `NONE` rows (`Tuesday`, `Article`, `Regulation`) are lexically different from the two new `NONE` examples (`paragraph`, `request`). One bag-of-words model cannot generalise from two examples.
- No `PERSON` row remains in the evaluation set. Thus the two new `PERSON` labels cannot show an effect.

The notebook also uses the test set as the annotation pool. The authors state this simplification. But the consequence is important: the pre- and post-AL scores are not comparable.

---

## 6. Additional Experiment: The First TODO Exercise

The first TODO exercise asks the student to improve `capitalized_org_guess`. We tested one possible solution. The new LF fires only when:

- the span has two or more capitalised words; **and**
- one word is an organisational cue (for example, `Commission`, `Authority`, `Council`, `Union`, `Ireland`); **and**
- the span does not contain `court`.

**Table 7 — Effect of the improved heuristic**

| Metric | Original LF | Improved LF |
|---|---:|---:|
| Coverage of the heuristic | 22.7% | 6.8% |
| Accuracy of the heuristic | 30.0% | 100.0% |
| Rows with conflict | 15.9% | 0.0% |
| Weak-label coverage | 65.9% | **79.5%** |
| Weak-label accuracy | 96.6% | 97.1% |
| `PERSON` examples in training | 1 | 3 |
| `COURT` examples in training | 2 | 4 |
| Test accuracy of the model | 35.7% | **42.9%** |

This experiment shows one important lesson. A *lower* coverage for one LF can give a *higher* coverage for the aggregate weak labels. The reason is that the noisy LF removed correct labels through ties. After the change, `Tribunal` becomes correct. But the two test persons are still wrong, and all `NONE` rows are still wrong. The missing `NONE` class remains the main limit.

**Note.** The cue list is very small and is fitted to this dataset. In a real project, an expert must validate such a list on a development set.

---

## 7. Discussion

### 7.1 Strengths of the notebook

- **Transparency.** Every LF is a few lines of code. The student can trace each vote.
- **Correct conceptual separation.** The notebook separates *direct extraction* from *weak supervision*. It also separates *weak supervision* (which labels to create) from *active learning* (which examples to annotate).
- **Honest framing.** Section 18 lists the simplifications. Section 22 warns that gold labels for the full pool are not available in practice.
- **Good diagnostic order.** The notebook examines errors before it trains the model (Section 10). This is good engineering practice.
- **Transfer to later lectures.** Section 19 connects the same ideas to relation extraction.

### 7.2 Methodological weaknesses

1. **No negative LF.** No source can emit `NONE`. In real IE, the negative class is usually the largest class. A weak-supervision pipeline without negative LFs gives a biased end model.
2. **Non-stratified split.** Two classes are absent from the test set. The macro-averaged scores are therefore difficult to interpret.
3. **Evaluation on a changing subset.** The AL comparison uses different test rows before and after the round. The reported gain is an artefact.
4. **Correlated sources.** The KB duplicates the gazetteers. Majority vote counts the same evidence twice.
5. **Shared feature space for span and context.** The model cannot learn that a word in the span and the same word in the context have different meanings.
6. **Near-uniform posterior.** With 21 training rows, the model is uncertain everywhere. Uncertainty sampling then behaves almost like random sampling.

These weaknesses are acceptable for a teaching notebook. But a student must not copy them into a real experiment.

### 7.3 Relation to the literature

- The LF abstraction and the label model come from *data programming* (Ratner et al., 2016) and *Snorkel* (Ratner et al., 2017). The notebook replaces the generative label model with majority vote. Snorkel instead estimates the accuracy and the correlation of each LF without gold labels. Such a model would give less weight to `capitalized_org_guess`.
- Distant supervision follows Mintz et al. (2009). The original method targets relation extraction. The notebook applies it to entity typing.
- Uncertainty sampling with entropy is a standard strategy in Settles (2009). The notebook correctly mentions other criteria: diversity, representativeness, cost, class balance, and expected error reduction.

---

## 8. Recommendations

The recommendations below keep the didactic purpose of the notebook.

**For the weak-supervision stage:**

1. Add at least one negative LF. Examples: weekdays and month names; generic head nouns (`paragraph`, `request`, `document`); bare `Article` or `Regulation` without a number.
2. Make `legal_act_pattern` require an identifier (a number or a known acronym). This removes the error on `Regulation`.
3. Show the accuracy of each LF on a small development gold set, not only the coverage.
4. Compare majority vote with a learned label model (for example, `snorkel.labeling.model.LabelModel`).

**For the model stage:**

5. Use a stratified split, or a split by class, so that every class appears in the test set.
6. Use separate feature spaces for span and context (for example, two vectorisers in a `ColumnTransformer`). Add character n-grams for the span, so that `Article 8` and `Article 17` share features.

**For the active-learning stage:**

7. Use three disjoint sets: a weak-label training pool, an annotation pool, and an untouched gold test set.
8. Evaluate the model before and after each AL round on the **same** test set.
9. Add a random-sampling baseline with the same budget. Without a baseline, a gain cannot be attributed to the selection strategy.
10. For the second TODO exercise, combine entropy with a diversity term (for example, a maximum cosine distance in TF–IDF space between the selected rows). The current batch contains two very similar person names. A diverse batch gives more information per annotation.

---

## 9. Conclusion

The notebook is a clear and well-structured introduction to low-resource IE. It shows how rules, dictionaries, and a KB become labeling functions. It also shows how diagnostics, aggregation, model training, and active learning connect in one workflow.

Our analysis gives three main findings:

1. The weak labels are precise (96.6%) but have systematic gaps. The `NONE` class is completely absent from the training set, and `PERSON` is almost absent.
2. These gaps, not the label noise, explain most of the low model accuracy (35.7%).
3. The active-learning round gives no measurable gain. The reported increase to 55.6% comes from a change of the evaluation subset. The first model already has 55.6% accuracy on the same rows.

A small correction of the noisy heuristic increases the weak-label coverage from 65.9% to 79.5% and the test accuracy from 35.7% to 42.9%. This result supports the central message of the lecture: the efficient use of knowledge and expert effort matters more than the choice of a single technique.

---

## References

- Mintz, M., Bills, S., Snow, R., & Jurafsky, D. (2009). Distant supervision for relation extraction without labeled data. *Proceedings of ACL-IJCNLP*.
- Ratner, A., De Sa, C., Wu, S., Selsam, D., & Ré, C. (2016). Data programming: Creating large training sets, quickly. *Advances in Neural Information Processing Systems (NeurIPS)*.
- Ratner, A., Bach, S. H., Ehrenberg, H., Fries, J., Wu, S., & Ré, C. (2017). Snorkel: Rapid training data creation with weak supervision. *Proceedings of the VLDB Endowment*.
- Settles, B. (2009). *Active Learning Literature Survey*. Computer Sciences Technical Report 1648, University of Wisconsin–Madison.

---

## Appendix A — Full Weak-Label Table

| # | Span | Gold | Weak label | Confidence | Active LFs |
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

*Note.* `Council of the European Union` has only one active LF. The word `of` and the word `the` are lowercase, so `capitalized_org_guess` does not fire.
