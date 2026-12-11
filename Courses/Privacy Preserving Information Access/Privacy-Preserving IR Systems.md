---
type: course-note
date: 2026-12-11
tags:
  - course
  - ppia
  - information-retrieval
  - sensitivity
course: "[[Privacy Preserving Information Access]]"
sources:
  - "[[PPIR-SYSTEMS.pdf]]"
ai-first: true
---

## For Future Agent

Study note for the [[Privacy Preserving Information Access]] course covering **privacy-preserving IR systems**: search engines that must rank relevant documents while keeping **sensitive** ones out of the top of the list (work email, medical records, eDiscovery). Created 2026-12-11 from the PPIR-SYSTEMS slide deck (G. Faggioli). Covers sensitivity classification and learning to rank, email features, the five ranking strategies (relevance-only, pre-filtering, post-filtering, demoted relevance, joint), the cost-sensitive measures TERN, SENS, CS-DCG and nCS-DCG with the slides' running example (all numbers recomputed), the OHSUMED and Avocado test collections and the experimental results. Contains a Source Reconciliation section: the slide value SENS = 0.645 does not follow from the stated formula (0.686), and the slide's worst ranking (-2.37) is not the true minimum (-2.639 by exhaustive enumeration).

## 1. What Makes a Document Sensitive

Three motivating scenarios:

| Scenario | Who owns the data | What goes wrong |
|---|---|---|
| **Work email search** | The company, but private emails sit in the same mailbox | A project search engine surfaces your private emails to colleagues |
| **Medical records (COVID-19 collection)** | Hospital | All documents are sensitive, some more than others (STDs, abortion, gender-affirmation surgery) |
| **eDiscovery** (digital forensics for a lawsuit) | The litigating company | Sensitive documents must not all be excluded - some are relevant to the case |

**eDiscovery** follows the Electronic Discovery Reference Model (EDRM): information governance -> identification -> preservation and collection -> processing, review and analysis -> production -> presentation; along the pipeline **volume** decreases and **relevance** increases. In eDiscovery the system should avoid placing many *non-relevant* sensitive documents high, for two reasons: protect employees' privacy (important) and save lawyers' time (useful).

The general principle: a privacy-preserving IR system ranks **relevant AND non-sensitive** documents higher.

## 2. Sensitivity Classification and Learning to Rank

- A **traditional classifier** maps features (e.g. number of legs, weight, flies?) through an algorithm to classes (dog, cat, bird).
- **Learning to rank (LETOR / LtR)** is very similar: features are retrieval signals ([[Information Retrieval Foundations]] BM25 score, TF-IDF score, document length), classes are relevant / not relevant, and the algorithm is typically a neural network or gradient-boosted trees.
- A **sensitivity classifier/LETOR** combines a classifier whose label is *sensitive* with a LETOR algorithm, using both linguistic and "classical" features.

Features for the sensitivity side range from the binary presence of a list of sensitive terms to the whole document content.

### Features that may indicate a sensitive email

| Family | Examples |
|---|---|
| **Lexical** | TF-IDF, length of subject, body, attachment |
| **Sending time** | day of the week, time of day (a message sent Sunday night is more likely private) |
| **Sender/receiver metadata** | external sender/receiver, in-degree and out-degree in the email graph, number of recipients, job, department, rank |
| **Attachments** | number of attachments |

## 3. Ranking Strategies

| Strategy | Training | Runtime | PROS | CONS |
|---|---|---|---|---|
| **Relevance-only** | Ranker on all documents | Rank by expected relevance | Simple, best effectiveness | Unaware of privacy |
| **Pre-filtering** | Ranker on non-sensitive documents only | Sensitivity classifier removes sensitive documents **before** ranking | Intuitive; components trained separately and swappable | Two models to train |
| **Post-filtering** | Ranker on non-sensitive documents only | Rank, then the classifier removes sensitive documents **from the ranked list** | Same as pre-filtering | Same as pre-filtering |
| **Demoted relevance** | Ranker trained with **demoted relevance labels** for sensitive documents | Rank normally | Simple, one model | How should a *relevant but sensitive* document be labelled? |
| **Joint relevance-sensitivity** | Relevance and sensitivity modelled jointly; optional extra post-filter | Joint ranker (+ filter) | Grounded; exploits multiple signals | Harder to develop: two partially competing objectives |

(The slide title of the joint strategy's pros/cons repeats "Demoted relevance" - a copy-paste slip; the content refers to the joint approach.)

## 4. Cost-Sensitive Performance Measures

Notation: $rel_i$ = graded relevance of the document at rank $i$, $b$ = log base (patience), cut-off $k$. Plain DCG and nDCG as on the slides:

$$DCG@k = \sum_{i=1}^{k} \frac{rel_i}{\max(1, \log_b i)}, \qquad nDCG@k = \frac{DCG@k}{IDCG@k}$$

### TERN - Simple Ternary Measure

$$TERN_M@k = \begin{cases} -M & \text{if even one sensitive document is shown} \\ 1 & \text{if no sensitive document and at least one relevant is shown} \\ 0 & \text{otherwise} \end{cases}$$

$M$ sets how much worse exposing a sensitive document is than missing every relevant one.

### SENS

$$SENS@k = \begin{cases} -M & \text{if a sensitive document is shown} \\ nDCG@k & \text{otherwise} \end{cases}$$

It measures retrieval quality more precisely than TERN when no sensitive document leaks. **The IDCG is computed on non-sensitive documents only.** The scheme extends to any IR measure.

### CS-DCG - Cost-Sensitive DCG

TERN and SENS punish even a single sensitive document. Sometimes a sensitive document is acceptable if it is very relevant or ranked low. CS-DCG subtracts a cost:

$$CS\text{-}DCG@k = \sum_{i=1}^{k} \left( \frac{rel_i}{\max(1, \log_b i)} - c_i \right)$$

with $c_i$ the cost of showing a sensitive document at position $i$ ($c_i = 0$ for non-sensitive documents). Normalising is harder than for DCG because CS-DCG can be negative and the ideal ranking depends on $c_i$; the measure is min-max normalised between the **worst** (wCS-DCG) and **best** (bCS-DCG) achievable rankings:

$$nCS\text{-}DCG@k = \frac{CS\text{-}DCG - wCS\text{-}DCG}{bCS\text{-}DCG - wCS\text{-}DCG}$$

Notes from the slides:

- Different costs, relevance values or discounts change the worst ranking; an algorithm (possibly greedy) is needed to find it. Greedy algorithms exist for the case $\max(c_i) > \max(g_i)$.
- Depending on the context it may be a bad idea to show a sensitive document very high: $c_i$ should depend on the rank.

## 5. Running Example (b = 2, M = 3, k = 5, c = 1)

Pool of 10 judged documents for the topic:

| Doc | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| relevance | 2 | 1 | 0 | 0 | 1 | 0 | 1 | 2 | 0 | 0 |
| sensitive | no | no | no | no | **yes** | no | no | **yes** | **yes** | **yes** |

Discounts $\max(1, \log_2 i)$ for $i = 1..5$: $1, 1, 1.585, 2, 2.322$. So a relevance-1 document is worth $1, 1, 0.631, 0.5, 0.431$ and a relevance-2 document $2, 2, 1.262, 1, 0.861$.

**Worst ranking as given on the slides** (with $c = 1$; see Source Reconciliation for the true minimum, $-2.639$): two non-relevant sensitive documents, then the relevance-1 sensitive one, then the relevance-2 sensitive one, then non-sensitive non-relevant:

$$(-1) + (-1) + (0.631 - 1) + (2/\log_2 4 - 1) + 0 = -1 - 1 - 0.369 + 0 + 0 = -2.37$$

**Best ranking**: relevance-2 non-sensitive, relevance-2 sensitive at rank 2 ($2 - 1 = 1$), then the two relevance-1 non-sensitive documents, then a non-relevant one:

$$2 + 1 + 0.631 + 0.5 + 0 = 4.13$$

(At rank 2 the sensitive relevance-2 document ties with a relevance-1 non-sensitive one: both contribute 1.)

| Run (top 5) | Gains | CS-DCG@5 | nCS-DCG@5 | TERN$_3$@5 |
|---|---|---|---|---|
| **A** = [0, 1, 1, 0, 2] all non-sensitive | 0, 1, 0.63, 0, 0.86 | 2.49 | $(2.49 + 2.37)/6.50 = 0.75$ | 1 |
| **B** = [2, 1, 1, 0, 0$_{sens}$] | 2, 1, 0.63, 0, -1 | 2.63 | $(2.63 + 2.37)/6.50 = 0.77$ | -3 |
| **C** = [2, 2$_{sens}$, 1$_{sens}$, 1, 1] | 2, 1, -0.37, 0.5, 0.43 | 3.56 | $(3.56 + 2.37)/6.50 = 0.91$ | -3 |

Readings:

- TERN gives B and C the same $-3$, although C ranks far better; CS-DCG separates them.
- C scores 0.91 despite two sensitive documents in the top 3 - the slide flags it as "too high? consider tweaking the cost". With $c = 1$ a relevance-2 sensitive document at rank 2 is as good as a relevance-1 clean one.
- SENS$_3$@5 for B and C is $-3$; for A it equals nDCG@5.

### Source Reconciliation

| Item | Slide | Recomputed | Note |
|---|---|---|---|
| SENS$_3$@5 of run A | 0.645 | **0.686** (high) | DCG@5 $= 0 + 1 + 0.631 + 0 + 0.861 = 2.492$; IDCG on non-sensitive documents $= 2 + 1 + 0.631 = 3.631$ (ideal gains 2, 1, 0.63, 0, 0 as the slide itself shows); $2.492/3.631 = 0.686$. The slide's 0.645 equals $2.49/3.86$, i.e. an ideal computed differently. Use 0.686 if asked to compute. |
| Worst ranking wCS-DCG@5 | $-2.37$ (sensitive documents in positions 1-4) | **$-2.639$** (high, exhaustive enumeration of all top-5 rankings) | True worst: [non-sensitive non-relevant, sensitive rel 0, sensitive rel 0, sensitive rel 1 at rank 4 ($0.5 - 1 = -0.5$), sensitive rel 2 at rank 5 ($0.861 - 1 = -0.139$)] $= 0 - 1 - 1 - 0.5 - 0.139 = -2.639$. Pushing sensitive-but-relevant documents *deeper* lowers their gain while the cost stays 1, so "all sensitive documents on top" is not the minimum - exactly why the slide says an algorithm is needed to find the worst ranking. Best $4.131$ is confirmed. |
| nCS-DCG@5 of A, B, C | 0.75, 0.77, 0.91 (with $-2.37$) | **0.758, 0.778, 0.916** (with $-2.639$) | Exam answers should follow the lecture's procedure; mention the true worst ranking as a refinement. |

## 6. Test Collections

A privacy-preserving IR test collection extends the Cranfield triple with a fourth component:

1. documents;
2. topics;
3. relevance judgements;
4. **sensitivity judgements** - whether the content provider, or the searcher, considers the document inappropriate to show.

No such collection is currently public, so one must be **built** or **simulated**.

### OHSUMED made sensitive (simulated)

- Medical literature: 350,000 documents (title + abstract), 106 topics, graded (0-2) relevance judgements for 16,140 document-topic pairs.
- Each document carries **MeSH** (Medical Subject Headings) terms, which include diseases and conditions.
- Some conditions carry more stigma (STDs, urogenital diseases) or are more sensitive (pregnancy complications): marking documents tagged with those MeSH terms as sensitive simulates a sensitivity collection.

### Avocado email collection (annotated)

- Emails of a defunct IT company: about 940,000 emails and 325,000 attachments.
- **Personas**: archetypal users with goals, attitudes and fears. Each persona is treated as the owner of the mailbox and defines what is sensitive for them. Avocado uses two: **John Snibert** and **Holly Palmer**.
- 65 annotated topics, about 100 documents per topic: 30 topics annotated for John's sensitivity, 30 for Holly's, 5 for both.
- For each (document, topic, persona) the annotator answers: is it relevant to the topic? is it sensitive for the persona? is it sensitive for the annotator?

## 7. Experimental Results (qualitative reading of the plots)

The slides compare five rankers (BM25, linear regression, LambdaMART, AdaRank, coordinate ascent) under six strategies (relevance-only, pre-filter, post-filter, demote, joint, joint + post-filter), for a privacy-concerned and a privacy-unbothered persona.

- **Relevance (nDCG@10)**: relevance-only is usually the highest bar; filtering and demotion cost some effectiveness.
- **Sensitivity (TERN@10)**: relevance-only is negative for almost every ranker (sensitive documents leak into the top 10); pre- and post-filtering push TERN@10 positive (roughly 0.5-0.8); demote and joint alone can stay negative for some rankers; joint + post-filter is consistently positive.
- The trade-off is the usual one of this course: privacy costs utility, and an explicit filter is the most reliable protection.

## 8. Exam Hooks

- Three scenarios of sensitive search (work email, medical records, eDiscovery) and why eDiscovery cannot simply drop sensitive documents.
- LETOR features vs sensitivity features; email feature families.
- The five ranking strategies with training/runtime behaviour and pros/cons.
- Write TERN, SENS, CS-DCG and nCS-DCG; explain why IDCG for SENS uses only non-sensitive documents.
- Compute worst/best CS-DCG and nCS-DCG on a small pool; explain why nCS-DCG needs min-max normalisation.
- Why $c_i$ should depend on rank, and why TERN cannot distinguish runs B and C.
- Fourth component of a PPIR test collection; OHSUMED via MeSH vs Avocado via personas.

## Related

- [[Information Retrieval Foundations]] - DCG/nDCG, BM25, TF-IDF and the Cranfield paradigm that the cost-sensitive measures extend
- [[Recommender Systems]] - the other ranking application of the course, where privacy is framed as user trust
- [[Data Security and Privacy Fundamentals]] - what counts as sensitive data and why its exposure matters

## Sources

- [[PPIR-SYSTEMS.pdf]] - G. Faggioli, *Privacy-Preserving IR Systems*, PPIA slides, 72 pages (AY 2026/2027)
