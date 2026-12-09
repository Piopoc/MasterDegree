# Graph Report - .  (2026-12-09)

## Corpus Check
- 31 files · ~83,219 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 329 nodes · 723 edges · 12 communities
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 55 edges (avg confidence: 0.79)
- Token cost: 235,917 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Span-Based NER Theory|Span-Based NER Theory]]
- [[_COMMUNITY_Linguistic Structures and Course Hub|Linguistic Structures and Course Hub]]
- [[_COMMUNITY_Biomedical RE Notebooks|Biomedical RE Notebooks]]
- [[_COMMUNITY_Span NER Notebook|Span NER Notebook]]
- [[_COMMUNITY_Biomedical Normalization Notebook|Biomedical Normalization Notebook]]
- [[_COMMUNITY_Classical RE Theory|Classical RE Theory]]
- [[_COMMUNITY_Biomedical RE and Events Theory|Biomedical RE and Events Theory]]
- [[_COMMUNITY_Concept Normalization Theory|Concept Normalization Theory]]
- [[_COMMUNITY_Classical RE Notebook|Classical RE Notebook]]
- [[_COMMUNITY_RNN and Embeddings|RNN and Embeddings]]
- [[_COMMUNITY_Automatic Term Extraction|Automatic Term Extraction]]
- [[_COMMUNITY_Low-Resource Weak Supervision|Low-Resource Weak Supervision]]

## God Nodes (most connected - your core abstractions)
1. `Classical Relation Extraction` - 28 edges
2. `Legal Information Extraction and Knowledge Graphs - Notebook` - 25 edges
3. `Biomedical Named Entity Recognition and Concept Normalization` - 24 edges
4. `Annotation and Evaluation of Information Extraction` - 23 edges
5. `Transformer and Joint Entity-Relation Extraction` - 23 edges
6. `Biomedical Relation and Event Extraction` - 22 edges
7. `Legal Information Extraction and Knowledge Graphs` - 22 edges
8. `Advanced Named Entity Recognition` - 21 edges
9. `Low-Resource Information Extraction` - 21 edges
10. `Transformers and Contextual Representations` - 21 edges

## Surprising Connections (you probably didn't know these)
- `Nested Events` --semantically_similar_to--> `C-value (nested terms)`  [AMBIGUOUS] [semantically similar]
  Biomedical Relation and Event Extraction.md → Automatic Term Extraction.md
- `GLiNER (label-conditioned spans)` --semantically_similar_to--> `Bi-Encoder Normalization`  [INFERRED] [semantically similar]
  Advanced Named Entity Recognition.md → Biomedical Named Entity Recognition and Concept Normalization.md
- `Lexico-Syntactic (Hearst) Patterns` --semantically_similar_to--> `POS Patterns as Filters`  [INFERRED] [semantically similar]
  Classical Relation Extraction.md → Automatic Term Extraction.md
- `Schema-Based Candidate Pruning` --semantically_similar_to--> `Type Constraints on Candidate Pairs`  [INFERRED] [semantically similar]
  Biomedical Relation and Event Extraction.md → Classical Relation Extraction.md
- `Semi-Supervised Bootstrapping (semantic drift)` --semantically_similar_to--> `Weak Supervision / Data Programming`  [INFERRED] [semantically similar]
  Classical Relation Extraction.md → Low-Resource Information Extraction.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Text Representation Progression (sparse -> static -> recurrent -> contextual)** — tf_idf_and_static_embeddings_bag_of_words, tf_idf_and_static_embeddings_tf_idf, tf_idf_and_static_embeddings_static_embeddings, recurrent_neural_networks_and_lstms_lstm, transformers_and_contextual_representations_contextual_representations [EXTRACTED 1.00]
- **IE Layers Feeding a Knowledge Graph (NER -> normalization -> relations -> KG)** — advanced_named_entity_recognition_span_classification, biomedical_named_entity_recognition_and_concept_normalization_concept_normalization, classical_relation_extraction_candidate_pair_classification, knowledge_resources_for_text_analytics_knowledge_graphs [EXTRACTED 1.00]
- **Supervision Sources Without Gold Labels** — knowledge_resources_for_text_analytics_gazetteers, low_resource_information_extraction_rules_as_weak_supervision, low_resource_information_extraction_distant_supervision, low_resource_information_extraction_labeling_functions, low_resource_information_extraction_active_learning [EXTRACTED 1.00]
- **Transformer Relation Fine-Tuning Progression (L10 -> L18 -> L19)** — notebooks_fine_tuning_and_domain_adaptation___notebook_full_finetuning, notebooks_transformer_and_joint_entity_relation_extraction___notebook_fine_tuning_workflow, notebooks_transformer_and_joint_entity_relation_extraction___notebook_distilbert, notebooks_biomedical_relation_and_event_extraction___notebook_biomedbert, notebooks_biomedical_relation_and_event_extraction___notebook_template_disjoint_test_split [EXTRACTED 1.00]
- **Classical Pair-Classification RE Pipeline** — notebooks_classical_relation_extraction___notebook_candidate_pair_generation, notebooks_classical_relation_extraction___notebook_e1_e2_pair_marking, notebooks_classical_relation_extraction___notebook_sentence_level_split, notebooks_classical_relation_extraction___notebook_tf_idf_logistic_regression, notebooks_classical_relation_extraction___notebook_exact_tuple_scoring [EXTRACTED 1.00]
- **Biomedical Concept Normalization: Retrieve then Rerank** — notebooks_biomedical_named_entity_recognition_and_concept_normalization___notebook_exact_synonym_dictionary, notebooks_biomedical_named_entity_recognition_and_concept_normalization___notebook_char_ngram_tf_idf_retrieval, notebooks_biomedical_named_entity_recognition_and_concept_normalization___notebook_bi_encoder_retrieval, notebooks_biomedical_named_entity_recognition_and_concept_normalization___notebook_cross_encoder_reranking, notebooks_biomedical_named_entity_recognition_and_concept_normalization___notebook_accuracy_at_1_recall_at_k [EXTRACTED 1.00]

## Communities (12 total, 0 thin omitted)

### Community 0 - "Span-Based NER Theory"
Cohesion: 0.08
Nodes (45): Advanced Named Entity Recognition, Candidate Span Enumeration, GLiNER (label-conditioned spans), NER Paradigm Selection Table, Span Classification, Span Vector Representation (13-dim), spaCy SpanCategorizer, Structural NONE Class Imbalance (+37 more)

### Community 1 - "Linguistic Structures and Course Hub"
Cohesion: 0.08
Nodes (45): Advanced Text Analytics, Character N-gram TF-IDF Retrieval, Lists and Gazetteers, NLP Linguistic Structures and Annotation, Linguistic Annotation Pipeline (lemma, morphology, POS, dependency, entities), Bag-of-Words Failure, Constituency Grammar, Dependency Grammar (+37 more)

### Community 2 - "Biomedical RE Notebooks"
Cohesion: 0.09
Nodes (44): Biomedical Relation and Event Extraction - Notebook, BiomedBERT Relation Fine-Tuning, Concept-Level Relations, Biomedical Event Extraction (Triggers, Nested Events, BioNLP Standoff), Strict Tuple Evaluation, GutBrainIE-Style Toy Abstract, 17-Predicate Imbalance Table, Schema-Based Pair Pruning (+36 more)

### Community 3 - "Span NER Notebook"
Cohesion: 0.11
Nodes (30): Advanced Named Entity Recognition - Notebook, Candidate Span Enumeration, GLiNER, Nested Entities in doc.spans['sc'], Open-Label Cosine Matching, 13-dim Span Vector, spaCy SpanCategorizer, spaCy SpanFinder (+22 more)

### Community 4 - "Biomedical Normalization Notebook"
Cohesion: 0.12
Nodes (30): Biomedical Named Entity Recognition and Concept Normalization - Notebook, Accuracy@1 and Recall@k, Bi-Encoder Retrieval (all-MiniLM-L6-v2), Character N-gram TF-IDF Candidate Retrieval, Cross-Encoder Reranking (ms-marco-MiniLM-L-6-v2), spaCy EntityRuler Baseline, Exact Synonym Dictionary Baseline, Retrieve-then-Rerank (+22 more)

### Community 5 - "Classical RE Theory"
Cohesion: 0.13
Nodes (28): Knowledge Resources as Evidence, Not Filters, Classical Relation Extraction, Semi-Supervised Bootstrapping (semantic drift), RE as Candidate-Pair Classification, Relation Directionality and Argument Roles, Distant Supervision for RE (Mintz et al. 2009), [E1]/[E2] Argument Marking, Feature-Based Supervised RE (+20 more)

### Community 6 - "Biomedical RE and Events Theory"
Cohesion: 0.13
Nodes (24): Pipeline Evaluation, Biomedical Relation and Event Extraction, BioBERT, BiomedBERT / PubMedBERT, BioNLP Standoff Format, End-to-End Error Propagation Chain, Biomedical Event Extraction, Event Triggers and Argument Roles (Theme, Cause) (+16 more)

### Community 7 - "Concept Normalization Theory"
Cohesion: 0.17
Nodes (23): Biomedical Named Entity Recognition and Concept Normalization, BC5CDR Corpus, Bi-Encoder Normalization, Concept Normalization, Cross-Encoder Re-ranking, Rule-Based Dictionary Normalization, Four-Stage Normalization Pipeline (detection, candidate generation, ranking, assignment), Hybrid Normalization Pipelines (DNorm, TaggerOne, scispacy) (+15 more)

### Community 8 - "Classical RE Notebook"
Cohesion: 0.16
Nodes (22): Classical Relation Extraction - Notebook, Bootstrapping and Semantic Drift (HUB_AT), Ordered Candidate Pair Generation, 16-Sentence Legal CITES Corpus, DictVectorizer Direction/Gap Features, Distant Supervision with Bags, [E1]/[E2] Pair Marking with ORDER/DIST Tokens, Exact Tuple Scoring (+14 more)

### Community 9 - "RNN and Embeddings"
Cohesion: 0.20
Nodes (16): Static vs Contextual Embeddings, Recurrent Neural Networks and LSTMs - Notebook, Bidirectional RNN Run, Embedding Lookup, Label-Score Projection, LSTM Step and Gates, Parameter Sharing Across Time, rnn_step Recurrence (+8 more)

### Community 10 - "Automatic Term Extraction"
Cohesion: 0.29
Nodes (11): Automatic Term Extraction, C-value (nested terms), DETECH 2027 Experimental Systems A-F, Domain Specificity (corpus contrast), Hybrid Multi-Signal Ranking Fusion, NC-value, Pointwise Mutual Information (unithood), POS Patterns as Filters (+3 more)

### Community 11 - "Low-Resource Weak Supervision"
Cohesion: 0.35
Nodes (11): Low-Resource Information Extraction, Active Learning, Distant Supervision, Gold-Set Isolation, Hybrid Closed-Loop Architecture, Label Aggregation (majority vote vs label model), Labeling Functions and Abstention, Direct Rules vs Rules as Weak Supervision (+3 more)

## Ambiguous Edges - Review These
- `NER Paradigm Selection Table` → `DyGIE++ (Wadden et al. 2019)`  [AMBIGUOUS]
  Transformer and Joint Entity-Relation Extraction.md · relation: references
- `C-value (nested terms)` → `Nested Events`  [AMBIGUOUS]
  Biomedical Relation and Event Extraction.md · relation: semantically_similar_to
- `MinMax-Normalized Weighted Hybrid Ranking` → `Majority-Vote Aggregation`  [AMBIGUOUS]
  notebooks/Low-Resource Information Extraction - Notebook.md · relation: semantically_similar_to

## Knowledge Gaps
- **14 isolated node(s):** `ZeroNER (hard zero-shot evaluation)`, `NCBI Disease Corpus`, `BC5CDR Corpus`, `RE Error Taxonomy`, `LLM-Assisted ATE (optional)` (+9 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `NER Paradigm Selection Table` and `DyGIE++ (Wadden et al. 2019)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `C-value (nested terms)` and `Nested Events`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._
- **What is the exact relationship between `MinMax-Normalized Weighted Hybrid Ranking` and `Majority-Vote Aggregation`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._
- **Why does `Classical Relation Extraction` connect `Classical RE Theory` to `Span-Based NER Theory`, `Linguistic Structures and Course Hub`, `Biomedical RE and Events Theory`, `Concept Normalization Theory`, `Classical RE Notebook`, `Low-Resource Weak Supervision`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **Why does `Legal Information Extraction and Knowledge Graphs - Notebook` connect `Biomedical Normalization Notebook` to `Classical RE Notebook`, `Span NER Notebook`, `Classical RE Theory`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Why does `Transformers and Contextual Representations` connect `Linguistic Structures and Course Hub` to `Biomedical RE Notebooks`, `Biomedical RE and Events Theory`?**
  _High betweenness centrality (0.114) - this node is a cross-community bridge._
- **What connects `UniversalNER (targeted distillation)`, `ZeroNER (hard zero-shot evaluation)`, `NCBI Disease Corpus` to the rest of the system?**
  _17 weakly-connected nodes found - possible documentation gaps or missing edges._