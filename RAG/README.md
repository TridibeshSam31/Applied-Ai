# RAG — Syllabus & Subtopic Learning Order

Is document mein **RAG** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [01-rag-fundamentals](./01-rag-fundamentals/notes.md)

> **Core Objective:** Parametric vs Non-parametric memory, 3-way decision matrix, and 3 naive RAG failure modes.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What is RAG? The Dual-Memory Paradigm**
2. **Decision Framework: RAG vs. Fine-Tuning vs. Long Context**
3. **The 3 Classic Failure Points of Naive RAG**
4. **Architectural Evolution: Naive to Advanced RAG**
5. **Senior Interview Questions & Answers 🧠**
6. **Complete Production Implementation: `naive_vs_grounded_rag.py` 💻**

---

## Topic 02: [02-retrieval-pipeline](./02-retrieval-pipeline/notes.md)

> **Core Objective:** The 4 pipeline stages, P50/P99 latency budget allocation, and Dense vs Sparse retrieval mechanics.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The 4 Fundamental Stages of RAG**
2. **Production Latency Budget Breakdown**
3. **Dense vs Sparse Retrieval: Deep Comparison**
4. **Hybrid Search Fusion: Reciprocal Rank Fusion (RRF)**
5. **Senior Interview Questions & Answers 🧠**
6. **Complete Production Implementation: `retrieval_pipeline_simulator.py` 💻**

---

## Topic 03: [03-document-ingestion](./03-document-ingestion/notes.md)

> **Core Objective:** PDF reading order, HTML DOM cleaning, SHA-256 exact vs MinHash near-deduplication, hierarchical ACL metadata.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Document Extraction Across Heterogeneous Formats**
2. **Deduplication Strategies: Exact vs Near-Duplicate**
3. **Metadata Enrichment: The Secret Sauce of Enterprise RAG**
4. **Cleaning & Boilerplate Removal Pipeline**
5. **Senior Interview Questions & Answers 🧠**
6. **Complete Production Implementation: `ingestion_pipeline.py` 💻**

---

## Topic 04: [04-chunking-strategies](./04-chunking-strategies/notes.md)

> **Core Objective:** Fixed vs Recursive vs Semantic Breakpoint vs Parent-Document / Hierarchical chunking.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The Chunk Size & Overlap Trade-Off**
2. **Token-Aware vs Character-Aware Chunking**
3. **Deep Dive into the 4 Major Chunking Paradigms**
4. **Chunking Strategy Trade-Off Matrix**
5. **Senior Interview Questions & Answers 🧠**
6. **Complete Production Implementation: `chunking_strategies_comparison.py` 💻**

---

## Topic 05: [05-embedding-and-retrieval](./05-embedding-and-retrieval/notes.md)

> **Core Objective:** Bi-encoder selection, MRL dimensions, Asymmetric search (query: vs passage: prefixing), dynamic similarity threshold pruning.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Bi-Encoder Architecture & Embedding Selection**
2. **Asymmetric Search & Query Prefixing**
3. **Mathematical Equivalence: Cosine vs Dot Product vs Euclidean Distance**
4. **Vector DB Retrieval Mechanics: Score Thresholding vs Top-K**
5. **Senior Interview Questions & Answers 🧠**
6. **Complete Production Implementation: `embedding_retrieval_engine.py` 💻**

---

## Topic 06: [06-metadata-filtering](./06-metadata-filtering/notes.md)

> **Core Objective:** Pre- vs Post- vs Single-Stage filtering, Filter Starvation catastrophe math, Multi-tenant RBAC data isolation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The 3 Paradigms of Metadata Filtering**
2. **The Filter Starvation Catastrophe: Mathematical Breakdown**
3. **Multi-Tenant Data Isolation: Software vs Storage vs Logical**
4. **Senior Interview Questions & Answers 🧠**
5. **Complete Production Implementation: `metadata_filtered_rag.py` 💻**

---

## Topic 07: [07-reranking](./07-reranking/notes.md)

> **Core Objective:** Bi-encoder fetch + Cross-encoder reranking (Cohere, BGE, ColBERT MaxSim) with 50 -> 5 tuning.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Two-Stage Retrieval? (Bi-Encoder vs Cross-Encoder)**
2. **Compute Cost & Latency Math**
3. **Popular Rerankers Deep-Dive**
4. **Top-K to Top-N Ratios: Production Tuning Guide**
5. **Production Failure Modes & Edge Cases**
6. **Complete Production Implementation: `two_stage_reranker.py` 💻**
7. **Senior Interview Questions & Answers**

---

## Topic 08: [08-context-construction](./08-context-construction/notes.md)

> **Core Objective:** Lost-in-the-Middle U-curve mitigation, Anti-U-curve sandwich reordering, injection-safe XML tags, token budget packing.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The "Lost-in-the-Middle" Phenomenon (Liu et al., Stanford/Berkeley)**
2. **Context Ordering Strategies: Countering the U-Curve**
3. **Grounding & Source Citation Formatting**
4. **Token Budget Allocation & Dynamic Truncation**
5. **Complete Production Implementation: `context_builder.py` 💻**
6. **Senior Interview Questions & Answers**

---

## Topic 09: [09-query-transformation](./09-query-transformation/notes.md)

> **Core Objective:** Vector asymmetry, Conversational Query Rewriting, HyDE (Hypothetical Document Embeddings), Multi-Query Expansion, Step-Back Prompting.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Raw Queries Fail Against Dense Vectors**
2. **The 4 Big Query Transformation Strategies**
3. **Latency & Cost Trade-offs**
4. **Complete Production Implementation: `query_transformation_suite.py` 💻**
5. **Senior Interview Questions & Answers**

---

## Topic 10: [10-hybrid-rag](./10-hybrid-rag/notes.md)

> **Core Objective:** Alphanumeric exact match failure in dense vectors, Okapi BM25, Reciprocal Rank Fusion (RRF), alpha-weighting.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Dense Vectors Fail on Exact Identifiers**
2. **Fusion Strategies: Combining the Best of Both Worlds**
3. **When Hybrid RAG is Non-Negotiable**
4. **Complete Production Implementation: `hybrid_rag_pipeline.py` 💻**
5. **Senior Interview Questions & Answers**

---

## Topic 11: [11-rag-evaluation](./11-rag-evaluation/notes.md)

> **Core Objective:** The RAG Triad (Context Relevance, Faithfulness/Groundedness, Answer Relevance) using LLM-as-a-Judge scorecards.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The RAG Triad: Deconstructing the Pipeline**
2. **Deterministic Metrics vs LLM-as-a-Judge**
3. **Mathematical Formulation of the RAG Triad**
4. **Failure Mode Taxonomy**
5. **Complete Production Implementation: `rag_evaluation_harness.py` 💻**
6. **Senior Interview Questions & Answers**

---

## Topic 12: [12-production-rag-architecture](./12-production-rag-architecture/notes.md)

> **Core Objective:** End-to-end production topology: Redis semantic cache, pgvector/Qdrant, async read pipeline, circuit breakers, fallback degradation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **End-to-End Production Architecture Topology**
2. **Deep Dive: Architectural Subsystems**
3. **Cost vs Latency Optimization Budget**
4. **Complete Production Implementation: `production_rag_orchestrator.py` 💻**
5. **Senior Interview Questions & Answers**

---
