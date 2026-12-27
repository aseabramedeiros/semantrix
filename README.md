# SemantriX — Aligning Vector Similarity and Semantic Relevance

An explainable hybrid retrieval methodology for Retrieval-Augmented Generation (RAG), integrating dense semantic embeddings, metadata-enriched filtering, and cross-encoder reranking.

## Overview

Vector similarity is a useful mechanism for identifying related documents, but geometric proximity in an embedding space does not necessarily establish semantic relevance. Documents may share terminology with a query while failing to address its intent, context, or specific information requirements.

SemantriX addresses this gap through a coordinated retrieval pipeline that progressively refines candidate evidence. Its objective is to improve the semantic alignment between user queries and retrieved information, supporting more precise, context-aware, and interpretable responses in knowledge-intensive applications.

## Methodology

<p align="center">
  <img src="assets/methodology.png" alt="SemantriX methodology: user query, enhanced semantic embeddings generation, enriched metadata filtering, cross-encoder reranking, retrieved documents, and user feedback." width="460">
</p>

*Original SemantriX methodology figure from the foundational paper.*

The methodology integrates three complementary retrieval mechanisms:

| Component | Purpose |
|---|---|
| **Dense Semantic Embeddings** | Represents queries and documents in an embedding space and retrieves semantically related candidates through vector similarity. |
| **Metadata-Enriched Filtering** | Restricts the candidate space using structured contextual attributes, including identifiers, document types, validity periods, and relevant entities. |
| **Cross-Encoder Reranking** | Jointly evaluates the query and each candidate document to capture fine-grained contextual relationships and prioritize relevant evidence. |

These mechanisms complement one another: embeddings identify candidate documents, metadata establishes relevant contextual constraints, and cross-encoders refine the ranking through contextualized query-document interactions.

### Human-in-the-Loop

The proposed methodology also incorporates a user feedback loop. Users can validate or refine the retrieved evidence and reformulate queries, creating a foundation for iterative alignment with domain-specific information needs.

## Scientific Contributions

- **Similarity–relevance distinction:** characterizes the difference between vector-space proximity and semantic relevance to a query.
- **Coordinated hybrid retrieval:** integrates dense embeddings, metadata constraints, and cross-encoder reranking as complementary mechanisms within an explainable retrieval pipeline.
- **Context-sensitive grounding:** incorporates structured document attributes and query-specific context to reduce ambiguity and irrelevant retrieval.
- **Empirical evaluation:** compares the complete methodology with independent retrieval and reranking strategies in a real-world question-answering domain.

The approach is designed to make retrieval decisions more inspectable through the role of metadata constraints, candidate evidence, and relevance scores. Further work on a dedicated explanation layer and adaptive feedback is a research direction rather than a separately validated result of the reported experiment.

## Application Domain: Contract Management

SemantriX was evaluated in a question-answering system for public-sector contract management. This setting illustrates why lexical or vector similarity alone may be insufficient: contractual clauses often share terminology, while their relevance depends on the correct contract, clause type, and particular question.

| Retrieval challenge | SemantriX approach |
|---|---|
| **Ambiguous queries** | Uses metadata to constrain retrieval to the relevant contract and context. |
| **Context misalignment** | Applies semantic reranking to distinguish directly relevant clauses from adjacent or superficially similar passages. |
| **Partial information retrieval** | Supports retrieval of complementary evidence distributed across multiple clauses. |

For example, a query about delivery-delay penalties may retrieve clauses about delivery schedules, general penalties, and specific contractual conditions. Metadata constraints help identify the relevant contract, while cross-encoder reranking prioritizes the evidence that directly addresses the penalty conditions.

## Experimental Evaluation

The foundational study evaluated SemantriX using a real-world dataset of administrative contracts and associated queries, comparing the coordinated pipeline with four alternative retrieval configurations.

| Retrieval approach | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Baseline (Cosine Similarity) | 0.65 | 0.70 | 0.67 |
| Metadata Enrichment | 0.80 | 0.75 | 0.77 |
| Hybrid Retrieval (BM25 + Dense) | 0.87 | 0.83 | 0.85 |
| Cross-Encoder Reranking | 0.91 | 0.88 | 0.89 |
| **SemantriX (Full)** | **0.95** | **0.92** | **0.93** |

Compared with the cosine-similarity baseline, the full SemantriX configuration achieved improvements of **30 percentage points in precision**, **22 percentage points in recall**, and **26 percentage points in F1-score**.

These results demonstrate the value of coordinating semantic and contextual retrieval mechanisms in the evaluated contract-management scenario. Cross-encoder reranking introduces additional computational cost because it evaluates query-document pairs jointly. The reported retrieval metrics do not constitute an independent validation of explanation faithfulness or human feedback effectiveness.

## Publication

**SemantriX: An Explainable Hybrid Model for Aligning Vector Similarity and Semantic Relevance**  
Antony Seabra, Claudio Cavalcante, Edward Hermann Hauesler, Daniel Schwabe, and Sergio Lifschitz.

EXPLAINS 2025, associated with the 17th International Joint Conference on Computational Intelligence (IJCCI 2025). Published in *Computational Intelligence*, Springer, 2026, pp. 197–212.

[Publication — DOI: 10.1007/978-3-032-15638-9_12](https://doi.org/10.1007/978-3-032-15638-9_12)

## Citation

> Seabra, A., Cavalcante, C., Hauesler, E. H., Schwabe, D., & Lifschitz, S. (2026). SemantriX: An Explainable Hybrid Model for Aligning Vector Similarity and Semantic Relevance. In *Computational Intelligence* (IJCCI 2025), pp. 197–212. Springer. https://doi.org/10.1007/978-3-032-15638-9_12
