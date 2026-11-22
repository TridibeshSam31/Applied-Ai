# LLM Fundamentals — Syllabus & Subtopic Learning Order

Is document mein **LLM Fundamentals** ke sabhi 10 main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai. 

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi number order mein padhna.

---

## 🗺️ Master Topic Progression
```
[1. Tokens] ──► [2. Token-Limit] ──► [3. Context-Window] ──► [4. Role-Based Messages]
                                                                     │
                                                                     ▼
[8. Error Reading] ◄── [7. streaming] ◄── [6. structured-outputs] ◄── [5. Temperature vs Top-p]
        │
        ▼
[9. Retries] ──► [10. Rate Limit] ──► [Project: Centralized LLM Gateway]
```

---

## Topic 01: [Tokens](./Tokens/notes.md)

> **Core Objective:** The foundational atomic unit of LLMs. Tokenizer internals, BPE, token IDs, and character conversion.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Token Kya Hota Hai?**
2. **Token ≠ Word — Ye Sabse Zaroori Baat Hai**
3. **Tokenization Kya Hai?**
4. **Token IDs**
5. **Input Tokens**
6. **Output Tokens**
7. **Total Tokens**
8. **AI Backend Engineering Mein Tokens Kyun Matter Karte Hain?**
9. **Tokens Aur Context Window**
10. **Tokens Aur Latency**
11. **Conversations Mein Tokens**
12. **RAG Mein Tokens**
13. **Tool Calling Mein Tokens**
14. **Token Limits**
15. **Tere LLM Gateway Mein Token Counting**
16. **Token Optimization**
17. **Token ≠ Character**
18. **Engineering Mental Model — Yaad Rakhne Wali Cheez**
19. **Confidently Ye Sab Explain Aana Chahiye**
20. **Tiktoken Kya Hai? (Deep-Dive & Complete Code Implementation) 💻**

---

## Topic 02: [Token-Limit](./Token-Limit/notes.md)

> **Core Objective:** Hard generation caps, max_tokens, dynamic budget allocation, and finish_reason inspection.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Cost Tracking Kyun Matter Karti Hai**
2. **Input vs Output Pricing**
3. **Example**
4. **Code Mein Cost Calculation**
5. **Hum Simply Characters Kyun Nahi Count Karte?**
6. **API Response Se Token Usage**
7. **Provider Usage Ko Normalize Kyun Kare?**
8. **Cost Tracking Architecture**
9. **Tujhe Kya Store Karna Chahiye?**
10. **PostgreSQL Kyun?**
11. **Per-User Cost**
12. **Cost Tracking vs Token Tracking**
13. **Token Usage + Rate Limiting**
14. **Cost Estimation vs Actual Cost**
15. **Streaming Usage Ko Complicate Karti Hai**
16. **Retries Cost Ko Complicate Karti Hain**
17. **Example Database Model**
18. **Cost Anomalies**
19. **AI Observability**
20. **Tera Final Phase 1 Architecture**
21. **Complete Production Implementation: Max Token Truncation & Finish-Reason Guard 💻**

---

## Topic 03: [Context-Window](./Context-Window/notes.md)

> **Core Objective:** Memory capacity limits, FIFO sliding window pruning, and Lost-in-the-Middle attention bias.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Context Window Kya Hai?**
2. **Context Window ≠ Memory**
3. **Context Ke Andar Kya Hota Hai?**
4. **Example**
5. **Context Window Ki Limit**
6. **Context Windows Kyun Matter Karte Hain?**
7. **Lambi Conversations**
8. **Context Management — Strategies**
9. **RAG Mein Context Window**
10. **Tool Calling Mein Context Window**
11. **Context vs Output**
12. **Context Window vs Knowledge**
13. **Bada Context Hamesha Better Kyun Nahi Hota**
14. **Backend Engineering Mental Model**
15. **Interview-Level Questions**
16. **🔥 Wo Mental Model Jo Yaad Rakhna Hai**
17. **Complete Production Implementation: Context Window Management & Compaction 💻**

---

## Topic 04: [Role-Based Messages](./Role-Based Messages/notes.md)

> **Core Objective:** System/User/Assistant/Tool message roles and multi-provider payload normalization.

### 📖 Subtopic Padhne Ka Exact Order:
1. **LLM Ko Conversation Kaise Dikhti Hai?**
2. **System Message**
3. **User Message**
4. **Assistant Message**
5. **Roles Kyun Matter Karte Hain**
6. **Important: System ≠ Security Boundary**
7. **Multi-turn Conversation**
8. **Messages Tokens Consume Karte Hain**
9. **System Prompt vs User Prompt**
10. **Assistant Messages As Context**
11. **Tool Messages — Important Preview**
12. **The Complete Mental Model**
13. **Ye Tere LLM Gateway Ke Liye Kyun Matter Karta Hai**
14. **Common Mistakes**
15. **Interview Questions**
16. **🧠 Ye Yaad Rakh**
17. **Complete Production Implementation: Role Normalization & Provider Adapter Contract 💻**

---

## Topic 05: [Temperature vs Top-p](./Temperature vs Top-p/notes.md)

> **Core Objective:** Controlling token probability distributions: temperature scaling and top-p nucleus truncation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Pehle Samajh: LLM Actually "Chooses" The Next Token**
2. **Temperature**
3. **"Temperature = Intelligence" Mat Soch**
4. **Temperature = Deterministic vs Variable**
5. **Tu Lower Temperature Kab Use Karega?**
6. **Higher Temperature Use Cases**
7. **Ab Baat Karte Hain Top-p Ki**
8. **Temperature vs Top-p**
9. **Dono Kyun Exist Karte Hain?**
10. **Kya Tujhe Dono Tune Karne Chahiye?**
11. **Modern APIs Ke Liye Ek Important Nuance**
12. **Temperature Aur Reproducibility**
13. **Tere LLM Gateway Mein Temperature Kahan Fit Hota Hai**
14. **Practical Examples**
15. **Sabse Bada Misconception**
16. **Interview-Level Answer**
17. **🧠 Final Mental Model**
18. **Complete Production Implementation: Temperature & Nucleus (Top-p) Sampling Simulator 💻**

---

## Topic 06: [structured-outputs](./structured-outputs/notes.md)

> **Core Objective:** Deterministic JSON generation via Pydantic v2 schemas and self-correction loops.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The Problem**
2. **Structured Output Kya Solve Karta Hai?**
3. **JSON ≠ Structured Output**
4. **Example Schema**
5. **Pydantic Kyun?**
6. **Real API Example**
7. **Ye Tere Backend Ke Liye Extremely Important Kyun Hai**
8. **Structured Outputs vs Function Calling**
9. **Schema Validation**
10. **Model Output Ko Kabhi Blindly Trust Mat Kar**
11. **Validation Ki Teen Layers**
12. **Tere LLM Gateway Mein Structured Outputs**
13. **Structured Outputs Aur Retries**
14. **Structured Outputs Aur Streaming**
15. **Example: Ticket Classification**
16. **Schemas Tool Calling Ke Liye Kyun Matter Karte Hain**
17. **Common Mistakes**
18. **Interview Answer**
19. **🧠 Final Mental Model**
20. **Complete Production Implementation: Pydantic v2 Structured Output Validation 💻**

---

## Topic 07: [streaming](./streaming/notes.md)

> **Core Objective:** Real-time Server-Sent Events (SSE) streaming and client disconnect detection.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Normal LLM API Request**
2. **Streaming**
3. **Streaming Exist Kyun Karti Hai?**
4. **Streaming ≠ Faster Inference**
5. **Streaming Technically Kaam Kaise Karti Hai?**
6. **Chunk Kya Hota Hai?**
7. **Tere Gateway Ke Liye Streaming Architecture**
8. **Streaming Naye Backend Problems Create Karti Hai**
9. **Client Disconnect**
10. **Streaming Ke Dauran Provider Failure**
11. **Kya Tujhe Ek Streaming Request Retry Karni Chahiye?**
12. **Streaming Aur Token Tracking**
13. **Streaming Aur Logging**
14. **Important Streaming Metrics**
15. **FastAPI Mental Model**
16. **Async Kyun Matter Karta Hai**
17. **Streaming Tere Final Architecture Mein**
18. **Common Mistakes**
19. **Interview-Level Answer**
20. **🧠 Final Mental Model**
21. **Complete Production Implementation: Real SSE Server & Client Disconnect Cancellation 💻**

---

## Topic 08: [Error Reading](./Error Reading/notes.md)

> **Core Objective:** Parsing and normalizing upstream HTTP errors (400, 401, 429, 503) without leaking keys.

### 📖 Subtopic Padhne Ka Exact Order:
1. **First Principle**
2. **HTTP Status Codes**
3. **400 — Bad Request**
4. **401 — Unauthorized**
5. **403 — Forbidden**
6. **404 — Not Found**
7. **429 — Too Many Requests ⭐⭐⭐**
8. **500 — Internal Server Error**
9. **502 / 503 / 504**
10. **Ek Retry Classification Banao**
11. **Timeouts ⭐⭐⭐**
12. **Connection Errors**
13. **Invalid Model Output**
14. **Error Handling Layers**
15. **Provider Internals Ko Blindly Expose Mat Kar**
16. **Request IDs ⭐⭐⭐**
17. **Error Logging**
18. **Streaming Failures Ko Aur Bhi Mushkil Banati Hai**
19. **Fallback Models**
20. **Error Handling Architecture**
21. **Sabse Bada Mistake**
22. **Tera Code Eventually Kaisa Dikhna Chahiye**
23. **Jo Mujhe Chahiye Tu Yaad Rakhe**
24. **Complete Production Implementation: Upstream LLM Error Classifier & Normalizer 💻**

---

## Topic 09: [Retries](./Retries/notes.md)

> **Core Objective:** Exponential backoff with Full Jitter and transient vs permanent error classification.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The Naive Retry**
2. **Basic Retry Strategy**
3. **Exponential Backoff**
4. **Why Exponential**
5. **Synchronized Retries Problem**
6. **Jitter**
7. **Exponential Backoff + Jitter**
8. **Retry Count**
9. **What Should Be Retried**
10. **Idempotency ⭐**
11. **Idempotent Operations**
12. **Idempotency Keys**
13. **Retry + Timeout Interaction**
14. **Retry Budget**
15. **Retry Flow for LLM Gateway**
16. **Implementation**
17. **Retry-After**
18. **Retry vs Fallback**
19. **Retry + Streaming**
20. **Complete Production Mental Model**
21. **Summary**
22. **Interview Answer**
23. **Complete Production Implementation: Resilient Async Retry Manager with Jitter 💻**

---

## Topic 10: [Rate Limit](./Rate Limit/notes.md)

> **Core Objective:** Dual-constraint rate limiting enforcing simultaneous RPM and TPM limits via Token Bucket.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Do We Need Rate Limiting**
2. **Rate Limit vs Quota**
3. **RPM and TPM**
4. **Why Token-Based Limiting Matters**
5. **Basic Rate Limiter**
6. **Token Bucket ⭐**
7. **Why Token Bucket Is Useful**
8. **Sliding Window**
9. **Fixed Window**
10. **Distributed Rate Limiting ⭐**
11. **Redis Solves This Problem**
12. **Concurrency**
13. **Rate Limit ≠ Concurrency Limit**
14. **Why Concurrency Matters for LLMs**
15. **Semaphore**
16. **Concurrency + Streaming**
17. **Backpressure ⭐**
18. **Queue vs Reject**
19. **Rate Limiting Per User**
20. **Rate Limiting + Provider Limits**
21. **Token-Based Rate Limiting**
22. **A Realistic Gateway Flow**
23. **Code: Simple Token Bucket**
24. **Code: Concurrency**
25. **The Interview Distinction**
26. **The Biggest Mistakes**
27. **Final Mental Model**
28. **Complete Production Implementation: Token Bucket & Sliding Window Rate Limiter 💻**

---

## 🎯 Capstone Project for This Module
Jab ye 10 topics aur unke internal subtopics complete ho jaayein, tab:
- **`llm-gateway/`** implement karna: OpenAI-compatible API gateway jo OpenAI, Google Gemini, aur Mock provider ko unified interface deta hai with real SSE streaming, jitter retries, and SQLite usage logging.
