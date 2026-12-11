---
type: course-note
date: 2026-11-04
tags:
  - course
  - ppia
  - information-retrieval
  - evaluation
course: "[[Privacy Preserving Information Access]]"
sources:
  - "[[IR and RS]]"
  - "[[IR RS.pdf]]"
ai-first: true
---

## For Future Agent

Study note for the [[Privacy Preserving Information Access]] course (Lecture 4, part 1) covering **information retrieval**: how IR differs from database querying, the two-pipeline ("Y") system architecture, preprocessing and inverted indexes, the lexical retrieval models (TF-IDF, vector space model, language model, BM25), and the Cranfield evaluation paradigm with set-based and rank-based measures. Created 2026-11-04 from the L4 technical report; extended 2026-12-11 from the original slide deck (AP, set-based and DCG worked examples, toy inverted index, DCG definition corrected to the slides' $\max(1,\log_b k)$ form); companion note for the same lecture is [[Recommender Systems]]. Key points: closed-world exact matching vs open-world best-match ranking, posting lists and boolean set operations, cosine as length-normalized similarity, P/R/F, DCG/nDCG with the lecture's worked numbers.

## 1. Databases vs Information Retrieval

Search is everywhere: web, library, social media, desktop, mail, product and conversational search. And a results page (SERP) is more than ten links: **query completion** (recommendation + NLP), **organic search results** (the IR part proper), side panels, related searches, and the **clicks, interaction and personalization** signals the engine records about the user - which is where privacy enters.

A **database** is a structured collection of data queried by exact semantics. **Information retrieval (IR)** deals instead with unstructured information (text, multimedia) and with *user relevance*, where exact word matching is insufficient because natural language expresses the same concept in many ways.

| Dimension | Database systems (DB) | Information retrieval (IR) |
|---|---|---|
| **Data unit** | Structured data with clear semantics, based on a formal model | Mostly unstructured data (free text with some organization) |
| **Query character** | Formally defined, unambiguous | Vague, imprecise information needs |
| **Result semantics** | Correct in a formal sense, **closed-world** assumption | Sometimes relevant, often not, **open-world** assumption |
| **Matching rule** | Exact match, no ranking | Best match, **ranked** output |
| **Interaction** | One-shot query, no user interaction | Continuous interaction is fundamental |

Two consequences worth remembering:

- The DB answer is a **set** (either a tuple satisfies the predicate or it does not); the IR answer is a **ranking** (every document gets a score, and relevance is a matter of degree).
- The IR notion of correctness is **empirical**: it cannot be proved from the schema, it must be measured against user judgments - which is exactly why the evaluation machinery in section 6 exists.

## 2. System Architecture: the "Y" Model

An IR system has two execution environments that meet in the matching stage:

1. **Offline pipeline** - the **corpus** (collection of raw documents) is processed by **indexing** into an **index** holding a **bag-of-words** representation of each document.
2. **Online pipeline** - the user formulates an **information need** as a **query**; the same **indexing** procedure produces a **query representation**; the **matching** engine applies a **retrieval model** to compare query and document representations, computes a numerical **retrieval score** per candidate, and returns **retrieval results**.

```text
[ Offline Pipeline ]                        [ Online Pipeline ]
Documents (Corpus)                          Information Need
        |                                           |
        v                                           v
     Indexing                                     Query
        |                                           |
        v                                           v
Index (Bag of Words)                            Indexing
        |                                           |
        |                                           v
        |                                  Query Representation
        |                                           |
        +---------------------+---------------------+
                              |
                              v
                 Matching (Retrieval Model)
                              |
                              v
                    Retrieval Results (ranked)
```

The shape gives the model its name: two branches converge into one matching stage. The architectural point is that **documents and queries must be represented in the same space by the same procedure** - otherwise the comparison is meaningless.

The generic retrieval model scores a document by matching topical (and quality) features of query and document, in its simplest linear form

$$R(q,d) = \sum_i q_i\, d_i$$

which returns a single number (the document score) used to sort the collection.

## 3. Document Preprocessing

Before index construction, raw text passes through three stages:

| Stage | Operation | Effect |
|---|---|---|
| **Lexical analysis / tokenization** | Split the continuous character stream into distinct **term tokens** | Defines the indexing units |
| **Stopword elimination** | Remove high-frequency words using a predefined **stoplist** | Shrinks the index, removes low-information terms |
| **Stemming** | Reduce each word to its grammatical **stem** | Merges morphological variants (`retrieval`, `retrieve` -> same stem) |

These steps are lossy by design: they buy recall and index compactness at the price of information (word order is discarded by the bag-of-words assumption, and stems are not words). Preprocessing is part of the retrieval model's inductive bias, not a neutral cleanup.

## 4. Inverted Index and Search Operations

An inverted index maps each **term** to **pointers** into the collection. It serves two purposes:

- **Computational complexity reduction** - search is restricted to documents that actually contain the query terms, instead of scanning the whole corpus.
- **Spatial complexity reduction** - repeated words are replaced by structural pointers, so the index is smaller than the raw text it represents.

### Three structural variants

| Variant | Posting content | Capabilities | Limits |
|---|---|---|---|
| **Document-only index** | Document ids | Boolean retrieval of documents containing any / all query terms | No ranking, no phrase or proximity matching |
| **Document-frequency index** | Document id + term frequency (e.g. `1:2` = document 1 contains the term twice) | Ranking by term relevance | No phrase matching, no proximity matching |
| **Document-position index** | Document id + word positions (e.g. `1:10,17` = term at positions 10 and 17 of document 1) | Ranking **and** exact phrase matching (`"small marsupial"`) **and** proximity matching (`small` within 5 words of `marsupials`) | Larger index |

The trade-off is index size against query expressiveness: positions are what make phrase and proximity operators possible.

### Toy corpus from the slides

- d1 - *The quokka, the only member of the genus Setonix, is a small marsupial about the size of a domestic cat.*
- d2 - *Wombats are small, short-legged, muscular quadrupedal marsupials that are native to Australia.*
- d3 - *Quokkas have little fear of humans and commonly approach people closely, particularly on Rottnest Island in Australia, where a prevalent population exists.*

| Term | Documents only | With frequencies | With positions |
|---|---|---|---|
| `small` | 1, 2 | 1:1, 2:1 | 1:11, 2:2 |
| `marsupial` | 1 | 1:1 | 1:12 |
| `marsupials` | 2 | 2:1 | 2:7 |
| `australia` | 2, 3 | 2:1, 3:1 | 2:12, 3:16 |

- `small AND marsupial` = $\{1,2\} \cap \{1\} = \{1\}$; `small OR marsupial` = $\{1,2\}$.
- Phrase `"small marsupial"`: positions 11 and 12 in d1 are adjacent, so d1 matches.
- Proximity "small within 5 words of marsupials": d2 has `small` at 2 and `marsupials` at 7, distance 5, so d2 matches.
- Without stemming `marsupial` and `marsupials` are two different entries and `quokka`/`quokkas` likewise: a query for `marsupial` misses d2. Stemming merges them.

### Boolean operations on posting lists

A boolean query combines terms with operators evaluated as **set operations** over posting lists:

- **AND** -> **intersection** of the posting lists (documents containing *all* terms).
- **OR** -> **union** of the posting lists (documents containing *at least one* term).

Boolean retrieval returns an unranked set; turning it into a ranking requires a retrieval model.

## 5. Lexical Retrieval Models

A retrieval model is a logical framework that represents documents and queries and defines a **ranking function** scoring document relevance.

### TF-IDF

TF-IDF weights a term by how concentrated it is in one document against how rare it is in the collection:

$$\text{TF} = \frac{\text{occurrences of the token in the document}}{\text{length of the document}} \qquad \text{IDF} = \log\left(\frac{\text{total number of documents}}{\text{number of documents containing the token}}\right)$$

$$\text{TF-IDF}(t,d) = \text{TF}(t,d)\times \text{IDF}(t)$$

High TF means the document is *about* that token; high IDF means the token is *specific* (it discriminates). A term that is frequent everywhere carries little signal (many occurrences of "are" do not make a document about the verb *to be*, even after stopword removal). The full treatment of TF-IDF, its smoothing variants and the scikit-learn implementation lives in the canonical note [[TF-IDF and Static Embeddings]] of the text analytics course - here only the exam-level definition is needed.

### Vector space model (VSM)

Documents and queries become vectors in a $V$-dimensional space, where $V$ is the number of index terms:

$$R(q,d) = \cos\left(\theta(\vec{q},\vec{d})\right) = \frac{\vec{q}\cdot\vec{d}}{\lvert\vec{q}\rvert\,\lvert\vec{d}\rvert} = \frac{\sum_{j=1}^{V} q_j\, d_j}{\sqrt{\sum_{j=1}^{V} q_j^2}\;\sqrt{\sum_{j=1}^{V} d_j^2}}$$

The denominator is **length normalization**: it removes the advantage of long documents and puts higher-ranked documents closer to the query vector. Cosine compares direction, not magnitude.

### Language model and BM25

Two further classical models are stated on the slides:

$$\text{score}(D,Q) \propto \prod_{w \in Q} \Big[\lambda\,P(w \mid D) + (1-\lambda)\,P(w \mid C)\Big] \qquad \text{(language model, Jelinek-Mercer mixture)}$$

$$\text{score}(D,Q) = \sum_{w \in Q} \text{IDF}_w \cdot \frac{\text{TF}_{w,D}\cdot(k_1+1)}{\text{TF}_{w,D} + k_1\left(1-b+b\cdot\frac{\lvert D\rvert}{\text{avgdl}}\right)} \qquad \text{(BM25)}$$

In BM25, $k_1$ controls term-frequency saturation (repeated occurrences stop adding score) and $b$ controls length normalization against the average document length $\text{avgdl}$. In the language model, $\lambda$ interpolates between the document and the collection distribution to avoid zero probabilities for unseen terms.

The original slides write the language model as $\text{score}(D,Q) \propto \prod_{w \in Q}\big(\lambda\,TF_{w,D}\cdot(1-\lambda)\,IDF_w + 1\big)$, an informal TF/IDF-flavoured variant of the same smoothing idea; the Jelinek-Mercer form above is the standard one.

**Exam scope (handwritten note on the slide):** *"non le chiede, basta sapere che ci sono"* - the instructor does not ask for these two formulas; it is enough to know the models exist and what family they belong to. The TF-IDF/VSM machinery, by contrast, is fair game.

### Other approaches (since the 1980s)

- **Learning to rank** - treat ranking as a (supervised) classification/regression problem over retrieval features.
- **Semantic search** - add semantic aspects (synonymy, polysemy) to lexical features.
- **Dense retrieval** - replace sparse vector-space representations with dense ones, usually learned by neural networks.
- **Conversational search and question answering.**

## 6. Evaluation: the Cranfield Paradigm

IR evaluation is standardized by the **Cranfield paradigm** (Cyril W. Cleverdon, mid-1960s). A **test collection** has three components:

1. A **document corpus**.
2. **Topics** - formal representations of information needs (what becomes the query).
3. **Relevance judgments** - ground truth, also called relevance assessments or **qrels**, on a binary or multi-graded scale.

The paradigm's value is **comparability and repeatability**: the same corpus, topics and qrels let different systems (or different versions of one system) be compared on identical ground.

### Taxonomy of measures

| Relevance scale | Set-based retrieval | Rank-based retrieval |
|---|---|---|
| **Binary** | Precision (P), Recall (R), F-measure (F) | P@k, R@k, R-Precision (Rprec), Average Precision (AP), Rank-Biased Precision (RBP) |
| **Multi-graded** | No widely agreed generalization | DCG, nDCG |

### Set-based measures

With $A$ = set of relevant documents and $B$ = set of retrieved documents:

$$P = \frac{\lvert A \cap B\rvert}{\lvert B\rvert} \qquad R = \frac{\lvert A\cap B\rvert}{\lvert A\rvert} \qquad F = \frac{2}{\frac{1}{P}+\frac{1}{R}} = 2\,\frac{P\cdot R}{P+R}$$

Precision answers *how clean is the result set*, recall *how complete it is*; they trade off against each other (retrieve more -> recall up, precision down). The F-measure is their harmonic mean, so it is dominated by the weaker of the two. Maximizing both is the operational reading of the **Probability Ranking Principle**: order documents by decreasing probability of relevance.

**Worked example (slides).** A run retrieves 10 documents judged Highly relevant, Not, Partially, Fairly, Not, Not, Not, Fairly, Not, Not; the pool holds $\lvert A\rvert = 8$ relevant documents. With a *lenient* mapping to binary relevance (any degree of relevance counts as 1) the run is $1,0,1,1,0,0,0,1,0,0$:

$$P = \frac{4}{10} = 0.40 \qquad R = \frac{4}{8} = 0.50 \qquad F = 2\cdot\frac{0.40\cdot 0.50}{0.40+0.50} = \frac{4}{9} = 0.44$$

### Rank-based measures: Average Precision

$$AP = \frac{1}{RB}\sum_{k \in \mathcal{R}} P(k) = \frac{1}{RB}\sum_{n=1}^{N}\Big(\frac{1}{n}\sum_{m=1}^{n} r_m\Big) r_n = \underbrace{\frac{rr}{RB}}_{\text{recall}}\cdot\underbrace{\frac{1}{rr}\sum_{k \in \mathcal{R}} P(k)}_{\text{mean of } P(k)}$$

where $\mathcal{R}$ is the set of rank positions of the relevant retrieved documents, $rr = \lvert\mathcal{R}\rvert$ the number of relevant retrieved documents, $RB$ the recall base (all relevant documents for the topic), $N$ the run length and $P(n)$ the precision at rank $n$. The decomposition shows AP rewards both completeness (recall factor) and early placement (mean precision at the relevant ranks). **MAP** (Mean Average Precision) is the mean of AP over a set of topics - the most widely used single number to summarise a system, hence its own name (Buckley and Voorhees, 2005).

Same run as above ($RB = 8$, relevant at ranks 1, 3, 4, 8):

$$AP = \frac{1}{8}\Big(P(1)+P(3)+P(4)+P(8)\Big) = \frac{1}{8}\Big(1 + \frac{2}{3} + \frac{3}{4} + \frac{4}{8}\Big) = \frac{35}{96} = 0.36$$

The four relevant documents that are never retrieved contribute zero - that is how AP embeds recall.

### Rank-based measures: DCG and nDCG

**Discounted Cumulated Gain** (Järvelin and Kekäläinen, 2002) uses graded gains and penalizes relevant documents placed low in the ranking, because the user may stop reading. The slides define it with a log base $b$:

$$DCG(k) = \begin{cases} \sum_{n=1}^{k} r_n & \text{if } k < b \\ DCG(k-1) + \dfrac{r_k}{\log_b k} & \text{if } k \ge b \end{cases} \;=\; \sum_{n=1}^{k} \frac{r_n}{\max(1, \log_b n)}$$

- $b$ models the **patience** of the user: $b = 2$ an impatient user, $b = 10$ a patient one (no discount for the first 10 ranks).
- DCG naturally handles multi-graded relevance, does not depend on the recall base, and is **not bounded** in $[0,1]$.
- Textbooks often use the variant $\sum_i g_i/\log_2(i+1)$; the course uses the $\max(1, \log_b n)$ form.

Worked example (impatient user, $b = 2$; graded run 3, 0, 1, 2, 0, 0, 0, 2, 0, 0 from Highly = 3, Fairly = 2, Partially = 1, Not = 0):

$$DCG = \frac{3}{1} + \frac{1}{\log_2 3} + \frac{2}{\log_2 4} + \frac{2}{\log_2 8} = 3 + 0.6309 + 1 + 0.6667 = 5.2976$$

(position 2 has gain 0, so the first two ranks contribute only the 3.)

**nDCG** normalizes into $[0,1]$ by dividing the run's DCG by the **ideal** DCG ($iDCG$): the DCG of the pool sorted in descending order of relevance, the best retrieval possible. With $RB = 8$ the ideal run is 3, 3, 2, 2, 2, 1, 1, 1, 0, 0:

$$iDCG = 3 + 3 + \frac{2}{\log_2 3} + \frac{2}{2} + \frac{2}{\log_2 5} + \frac{1}{\log_2 6} + \frac{1}{\log_2 7} + \frac{1}{3} = 10.1996$$

$$\text{nDCG}(k) = \frac{\text{DCG}(k)}{iDCG(k)} \qquad \text{nDCG} = \frac{5.2976}{10.1996} = 0.5194$$

Normalization is what makes runs with different pools or different numbers of judged documents comparable; a raw DCG is only meaningful against its own ideal.

## 7. Exam Hooks

- The DB/IR table is a classic short-answer question: reproduce the five dimensions (data unit, query, result semantics, matching, interaction).
- Be able to draw the "Y": corpus -> indexing -> index on the left, need -> query -> representation on the right, matching and scores at the junction.
- Know the two inverted-index variants and *which query operators each one enables* (positions buy phrases and proximity).
- AND = intersection, OR = union - and the result is unranked.
- Cosine formula with the normalization denominator spelled out; explain why normalization matters.
- Cranfield = corpus + topics + qrels; its purpose is comparability/repeatability.
- Compute P/R/F and AP by hand on a binary run (AP = sum of precisions at relevant ranks divided by $RB$, not by the number retrieved).
- Compute a DCG/nDCG by hand: discount by $\max(1,\log_b n)$ ($b = 2$ impatient user), then divide by the DCG of the ideal ordering; know that DCG is unbounded and recall-base independent.
- Toy inverted index: answer AND/OR, phrase and proximity queries from posting lists with positions; explain why stemming matters (`marsupial` vs `marsupials`).
- BM25 and the language model: existence and family only, not the formulas.

## Related

- [[Recommender Systems]] - part 2 of the same lecture; it reuses P/R, AP and nDCG as recommendation metrics
- [[TF-IDF and Static Embeddings]] - canonical treatment of TF-IDF, weighting variants and cosine similarity
- [[Privacy Evaluation Metrics]] - the privacy-side counterpart: how protection is measured, where this note measures retrieval quality
- [[Privacy-Preserving IR Systems]] - ranking with sensitive documents; TERN, SENS and cost-sensitive DCG extend the DCG/nDCG defined here

## Sources

- [[IR and RS]] (AY 2026/2027)
- [[IR RS.pdf]] - G. Faggioli, *Foundations of Information Retrieval and Recommender Systems*, PPIA slides, 92 pages (AY 2026/2027)
