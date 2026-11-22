# Embeddings & Vector DB — Syllabus & Subtopic Learning Order

Is document mein **Embeddings & Vector DB** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Embeddings Fundamentals](./Embeddings Fundamentals/notes.md)

> **Core Objective:** Core intuition: mapping text to dense vector space, semantic closeness in n-dimensions.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Embedding Hota Kya Hai?**
2. **Embeddings Ki Zarurat Kyun Hai?**
3. **The Core Idea**
4. **Vector Kya Hota Hai?**
5. **Dimensions Ka Meaning Kya Hai?**
6. **Example**
7. **Embeddings Sirf Text Ke Liye Nahi Hain**
8. **Keyword Search vs Semantic Search**
9. **Embedding Pipeline**
10. **Document Embedding vs Query Embedding**
11. **Embedding Model**
12. **Similar Meaning → Usually Closer Vectors**
13. **Embeddings Sentence Ko "Store" Nahi Karte**
14. **Tere Roadmap Ke Liye Embeddings Kyun Matter Karte Hain**
15. **Minimal Python Example**
16. **Bahut Important Engineering Rule**
17. **Interview Question**

---

## Topic 02: [How Text Becomes a Vector](./How Text Becomes a Vector/notes.md)

> **Core Objective:** Token embeddings, Transformer self-attention pooling (mean/CLS pooling), and normalization.

### 📖 Subtopic Padhne Ka Exact Order:
1. **High-Level Pipeline**
2. **Step 1 — Raw Text**
3. **Step 2 — Tokenization**
4. **Step 3 — Token IDs → Model**
5. **Context Matter Karta Hai**
6. **Step 4 — Hidden Representations**
7. **Step 5 — Pooling**
8. **Fixed Size Kyun?**
9. **The Final Vector**
10. **Important: Embedding ≠ Token Embedding**
11. **Real API Example**
12. **Multiple Texts**
13. **Document + Query**
14. **Same Model Kyun Matter Karta Hai**
15. **Dimension ≠ Quality**
16. **Embedding Storage**
17. **Normalization**
18. **Full Mental Model**
19. **Tujhe Abhi Ye Seekhne Ki Zarurat NAHI Hai**
20. **🔥 Interview Questions**

---

## Topic 03: [Embedding Models](./Embedding Models/notes.md)

> **Core Objective:** Model selection, MTEB benchmarks, Bi-encoders vs Cross-encoders, and latency vs dimension trade-offs.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Embedding Model Kya Karta Hai?**
2. **Main Types**
3. **API Model vs Self-Hosted**
4. **Tu Kaise Choose Kare?**
5. **Quality Sabse Important Hai**
6. **Embedding Model ≠ LLM**
7. **Ek Common Architecture**
8. **Index + Query Ke Liye Same Embedding Model**
9. **Model Migration**
10. **Apni Embeddings Ko Version Kar**
11. **Multilingual Embeddings**
12. **Domain-Specific Embeddings**
13. **Code Embeddings**
14. **Dimension Trade-Off**
15. **Quantization**
16. **Batch Embedding**
17. **Embeddings Ko Cache Kar**
18. **Production Mein Embedding Pipeline**
19. **Sirf Leaderboard Se Model Mat Pick Kar**
20. **Practical Model Selection Process**
21. **Real Engineering Example**
22. **Code: Embedding Wrapper**
23. **Batch Version**
24. **🔥 Interview Questions**
25. **🧠 The Mental Model**

---

## Topic 04: [Embeddings Dimensions](./Embeddings Dimensions/notes.md)

> **Core Objective:** 384D vs 768D vs 1536D memory footprints, RAM calculations, and Matryoshka Representation Learning (MRL).

### 📖 Subtopic Padhne Ka Exact Order:
1. **Dimension Kya Hota Hai?**
2. **Higher Dimension ≠ Automatically Better**
3. **Higher Dimensions Zyada Cost Kyun Kar Sakte Hain**
4. **Scale Pe Ye Huge Ban Jaata Hai**
5. **10 Million Vectors**
6. **Memory Bhi Matter Karta Hai**
7. **Compute Cost**
8. **Exact Search**
9. **Dimension Aur ANN Indexes**
10. **Quality vs Cost**
11. **Matryoshka Representation Learning 🔥**
12. **Ye Useful Kyun Hai**
13. **Normalization**
14. **Normalize Kyun Kare?**
15. **Dimension vs Normalization**
16. **Dimensionality Reduction**
17. **Visualization**
18. **Dimension Aur Database Choice**
19. **Example: Tera Future Code Search**
20. **The Engineering Decision**
21. **Model Selection Matrix**
22. **Interview Questions**
23. **Complete Production Code Implementation 💻**

---

## Topic 05: [Cosine Similarity & Distance Metrics](./Cosine Similarity & Distance Metrics/notes.md)

> **Core Objective:** Dot product, Cosine similarity, Euclidean (L2), and why normalized vectors make dot product identical to cosine.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Cosine Similarity**
2. **Dot Product**
3. **Vector Magnitude**
4. **Full Cosine Calculation**
5. **Intuition — Angle**
6. **Opposite Direction**
7. **Perpendicular Vectors**
8. **Basic Range**
9. **Direction Kyun?**
10. **Euclidean Distance**
11. **Cosine vs Euclidean**
12. **Dot Product**
13. **Cosine Aur Dot Product Ka Relationship**
14. **Actual Semantic Search Example**
15. **Manual Implementation**
16. **Zero-Vector Protection Add Kar**
17. **Ek Query Ko Kai Documents Ke Against Compare Karna**
18. **Top-K**
19. **Vector Databases Ki Zarurat Kyun Hai**
20. **Exact vs Approximate Search**
21. **Ek Important Correction**
22. **🔥 Interview Questions**

---

## Topic 06: [Semantic Similarity](./Semantic Similarity/notes.md)

> **Core Objective:** Polysemy, synonyms, semantic overlap vs exact keyword match limitations.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Semantic Similarity Kya Hai?**
2. **Vector Space Mein Imagine Karo**
3. **Semantic ≠ Lexical Similarity**
4. **Example: Search**
5. **Hum Isse Calculate Kaise Karte Hain?**
6. **Simple Vector Example**
7. **Direction vs Magnitude**
8. **Sirf Euclidean Distance Kyun Nahi?**
9. **Similarity Score**
10. **Similarity Ka Matlab "Truth" Nahi Hai**
11. **Similarity Threshold**
12. **Ranking**
13. **Semantic Similarity Pipeline**
14. **Python: Basic Similarity Experiment**
15. **Real Embeddings**
16. **Ek Major Limitation**
17. **Semantic Similarity vs Semantic Search**
18. **Interview Questions**

---

## Topic 07: [chunking](./chunking/notes.md)

> **Core Objective:** Fixed-size vs Recursive vs Semantic breakpoint chunking; chunk size vs overlap trade-offs.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chunking Ki Zarurat Kyun Hai?**
2. **Chunk Exactly Kya Hai?**
3. **Fundamental Trade-Off**
4. **Fixed-Size Chunking**
5. **Overlap Kyun?**
6. **Character vs Token Chunking**
7. **Simple Character Chunker**
8. **Ek Important Bug Samajh**
9. **Sentence-Based Chunking**
10. **Paragraph-Based Chunking**
11. **Structure-Aware Chunking ⭐**
12. **JWT**
13. **Refresh Tokens**
14. **RBAC**
15. **Code Ko Special Treatment Chahiye**
16. **Metadata Extremely Important Hai**
17. **Chunk ID vs Document ID**
18. **Parent-Child Chunking**
19. **Chunking RAG Ko Directly Affect Karta Hai**
20. **Chunk Size Kaise Choose Kare?**
21. **Interview-Level Answer**
22. **Common Mistakes ❌**
23. **Wo Mental Model Jo Tujhe Yaad Rakhna Chahiye**

---

## Topic 08: [vector storage](./vector storage/notes.md)

> **Core Objective:** How vectors are persisted to disk, memory-mapped files, and index durability.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Core Idea**
2. **Top-K Ka Matlab**
3. **Similarity Calculate Kaise Hoti Hai?**
4. **Python Mein Actual Top-K**
5. **Algorithm Ko Line-by-Line Samajh**
6. **Lekin Production Mein Python Loop Nahi Karenge**
7. **Exact Nearest Neighbor Search**
8. **Top-K Kyun Enough Nahi Hai**
9. **Exact vs Approximate Search 🔥**
10. **Recall Important Ban Jaata Hai**
11. **RAG Mein Retrieval Recall Kyun Matter Karta Hai**
12. **Top-K Selection Ka Ek Trade-off Hai**
13. **Retrieval Pipeline**
14. **Bahut Important Distinction**
15. **Real pgvector Example**
16. **Ek Subtle Production Issue**
17. **🧠 Interview Questions**

---

## Topic 09: [similarity search](./similarity search/notes.md)

> **Core Objective:** Exact k-NN flat scan vs Approximate Nearest Neighbor (ANN) trade-offs.

### 📖 Subtopic Padhne Ka Exact Order:
1. **pgvector Kya Hai?**
2. **Extension Enable Karna**
3. **Table Create Karna**
4. **Ek Vector Insert Karte Hain**
5. **Ab Actual Vector Search 🔥**
6. **Similarity vs Distance — VERY IMPORTANT**
7. **Different Distance Operators**
8. **Top-K Retrieval**
9. **Real RAG Query**
10. **pgvector + Metadata**
11. **Python → pgvector**
12. **Ab BIG Problem: Scale**
13. **Exact vs Approximate Search**
14. **HNSW Index Example**
15. **IVF Index Example**
16. **Ek Complete Mini Example**
17. **🧠 Poori Cheez Ek Picture Mein**

---

## Topic 10: [HNSW & IVF](./HNSW & IVF/notes.md)

> **Core Objective:** Hierarchical Navigable Small World graphs vs Inverted File Voronoi partitions (nprobe, efSearch, M).

### 📖 Subtopic Padhne Ka Exact Order:
1. **ANN Kya Solve Karta Hai?**
2. **HNSW — Hierarchical Navigable Small World**
3. **Graph Intuition**
4. **"Small World" Kyun?**
5. **HNSW Mein Layers Hote Hain ⭐**
6. **Search Example**
7. **HNSW Parameters 🔥**
8. **M**
9. **ef_construction**
10. **ef_search**
11. **Teeno Parameters Saath Mein**
12. **pgvector HNSW**
13. **ef_search Set Karna**
14. **HNSW Ka Sabse Bada Advantage**
15. **Ab IVF**
16. **Centroid Kya Hai?**
17. **IVF Search**
18. **lists**
19. **probes**
20. **HNSW vs IVF**
21. **Visual Difference**
22. **Tu HNSW Kab Choose Karega?**
23. **IVF Kab Sense Banata Hai?**
24. **Ek BAHUT Important Distinction**
25. **Full Production Flow**
26. **🧠 Interview Questions**
27. **Complete Production Implementation: HNSW & IVF Simulation & Recall Benchmark 💻**

---

## Topic 11: [pgvector](./pgvector/notes.md)

> **Core Objective:** PostgreSQL pgvector extension, HNSW/IVFFlat indexes, SQL queries, and transactional memory.

### 📖 Subtopic Padhne Ka Exact Order:
1. **pgvector Kya Hai?**
2. **Extension Enable Karna**
3. **Table Create Karna**
4. **Ek Vector Insert Karte Hain**
5. **Ab Actual Vector Search 🔥**
6. **Similarity vs Distance — VERY IMPORTANT**
7. **Different Distance Operators**
8. **Top-K Retrieval**
9. **Real RAG Query**
10. **pgvector + Metadata**
11. **Python → pgvector**
12. **Ab BIG Problem: Scale**
13. **Exact vs Approximate Search**
14. **HNSW Index Example**
15. **IVF Index Example**
16. **Ek Complete Mini Example**
17. **🧠 Poori Cheez Ek Picture Mein**

---

## Topic 12: [metadata search](./metadata search/notes.md)

> **Core Objective:** Pre-filtering vs Post-filtering catastrophe (Filter Starvation) and single-stage payload indices.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Metadata Kya Hai?**
2. **Vector + Metadata**
3. **Metadata Filtering**
4. **Ye Extremely Important Kyun Hai**
5. **Semantic Search vs Metadata Filtering**
6. **Example**
7. **Hard Filters vs Soft Relevance**
8. **Security Example 🔐**
9. **Proper Columns Ke Saath PostgreSQL Example**
10. **JSONB Metadata**
11. **Filtering + Top-K Together**
12. **Pre-Filter vs Post-Filter ⭐**
13. **Filtering Scale Pe Kyun Difficult Ban Sakti Hai**
14. **Metadata Hamesha Sirf JSON Nahi Hoti**
15. **Metadata Aur Citations**
16. **Metadata Aur Document Updates**
17. **Metadata Filtering ≠ Security By Itself**
18. **Production RAG Retrieval**
19. **🧠 Interview Questions**
20. **Complete Production Implementation: Metadata-Filtered Vector Search Engine 💻**

---

## Topic 13: [Hybrid Search](./Hybrid Search/notes.md)

> **Core Objective:** Combining Dense semantic vectors with Sparse BM25 lexical search using Reciprocal Rank Fusion (RRF).

### 📖 Subtopic Padhne Ka Exact Order:
1. **Problem With Vector Search Alone**
2. **Problem With Keyword Search Alone**
3. **Keyword Search Kya Hai?**
4. **BM25 Kya Hai?**
5. **Vector Search vs BM25**
6. **Hybrid Search**
7. **Real Example**
8. **Hybrid Search Ka Actual Challenge**
9. **Method 1 — Weighted Score Fusion**
10. **Normalization Kyun?**
11. **Method 2 — Reciprocal Rank Fusion ⭐**
12. **RRF Example**
13. **RRF Useful Kyun Hai**
14. **RAG Mein Hybrid Search**
15. **Hybrid Search vs Reranking**
16. **Sirf Vector Search Kyun Nahi?**
17. **Tere Semantic Code Search Project Ke Liye Hybrid Search**
18. **Ek Aur Important Problem: Synonyms**
19. **Metadata Ke Saath Hybrid Search Architecture**
20. **Important Engineering Point**
21. **Interview-Level Answer**
22. **Ek Aur Interview Question**
23. **Final Phase 3 Mental Model 🧠**
24. **🚨 Ek Critical Distinction**
25. **Complete Production Implementation: Hybrid Search Engine (BM25 + Dense + RRF) 💻**

---
