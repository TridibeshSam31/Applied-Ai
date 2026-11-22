# Tool Calling — Syllabus & Subtopic Learning Order

Is document mein **Tool Calling** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Fundamentals](./Fundamentals/notes.md)

> **Core Objective:** Core ReAct loop: LLM proposes tools via JSON, backend dispatches, results returned to LLM.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Tool Calling Actually Hai Kya?**
2. **Basic Architecture**
3. **Tools Ki Zarurat Kyun Hai?**
4. **Tools Do Major Cheezein Kar Sakte Hain**
5. **Tool Calling vs Normal API Calling**
6. **Example**
7. **Ek Tool Definition Mein Kya Hota Hai?**
8. **Model Ka Kaam**
9. **Backend Ka Kaam**
10. **The Core Loop ⭐⭐⭐**
11. **Ye "Agent" Kyun Ban Jaata Hai**
12. **Tool Calling Magic Nahi Hai**
13. **Pehla Code Example**
14. **Tool Registry Kyun?**
15. **Lekin Ek HUGE Security Problem Hai**
16. **Tool Calling ≠ Authorization**
17. **Tool Calling Aur Hallucination**
18. **Tool Results Bhi Untrusted Hain**
19. **Tool Calling vs API Endpoint**
20. **Wo Abstraction Jo Hum Bana Rahe Hain**
21. **Wo Mental Model Jo Tujhe YAAD Rakhna HAI**
22. **Complete Production Implementation: Core Tool Calling Execution Loop 💻**

---

## Topic 02: [Tool Schemas](./Tool Schemas/notes.md)

> **Core Objective:** JSON Schema contracts, parameter typing, required fields, and semantic descriptions.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Tool Schema Kya Hota Hai?**
2. **Schema Kyun Matter Karta Hai?**
3. **JSON Arguments**
4. **Multiple Arguments**
5. **Types Matter Karte Hain**
6. **Enum Values**
7. **Required vs Optional**
8. **Nested Arguments**
9. **Pydantic Isse Easier Banata Hai**
10. **Better Tool Architecture**
11. **Actual OpenAI Tool Definition**
12. **`strict` Kya Kar Raha Hai**
13. **Raw Model Arguments Ko Kabhi Directly Execute Mat Kar**
14. **Unknown Arguments**
15. **Schema Descriptions Matter Karte Hain**
16. **Tool Schema Ek API Contract Hai**
17. **Schema vs Implementation**
18. **Hamare Project Ke Saath Example**
19. **Full Flow**
20. **Critical Distinction**

---

## Topic 03: [Tool Execution](./Tool Execution/notes.md)

> **Core Objective:** String argument parsing, type validation, dynamic dispatch tables, and execution safety.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Loop Ki Zarurat Kyun Hai?**
2. **The Core Algorithm**
3. **Chal Isse Break Down Karte Hain**
4. **LLM Ek Tool Call Return Karta Hai**
5. **Tool Dhoond**
6. **Unknown Tool**
7. **Arguments Validate Kar**
8. **Execute Kar**
9. **Result Wapas LLM Ko Bhej**
10. **Yehi Loop Hai**
11. **Real Code — Simplified Version**
12. **Ab Actual Loop**
13. **Ek Important Correction**
14. **Multi-Step Example**
15. **Notice Kar Kya Hua**
16. **Agar Model Ek Aur Tool Call Kare Toh?**
17. **Lekin Infinite Loops Possible Hain ⚠️**
18. **Ek Maximum Number of Steps Add Kar**
19. **Max Steps Kyun Matter Karta Hai**
20. **Tool Execution Isolated Hona Chahiye**
21. **Tool Result Controlled Hona Chahiye**
22. **Tool Result Errors**
23. **Errors Ke Saath Tool Loop**
24. **Tool Loop + Authorization**
25. **Tool Loop + Observability**
26. **Ye Basically Agents Ki Foundation Hai**
27. **Full Architecture**
28. **5 Cheezein Jo Tujhe Yaad Rakhni Hain**

---

## Topic 04: [Tool Security](./Tool Security/notes.md)

> **Core Objective:** Argument injection, SSRF prevention, least privilege, and Human-in-the-Loop consent gates.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Authentication vs Authorization**
2. **Never Trust the LLM**
3. **Tool-Level Permissions**
4. **RBAC**
5. **Dynamic Tool Availability**
6. **Why Double Check**
7. **Least Privilege ⭐**
8. **Dangerous Tools**
9. **Human Approval**
10. **Prompt Injection**
11. **Tool Poisoning**
12. **Data Exfiltration**
13. **Object-Level Authorization**
14. **Security Architecture**

---

## Topic 05: [Tool selection](./Tool selection/notes.md)

> **Core Objective:** Routing strategies, auto vs forced tool_choice, and handling large tool registries without context bloat.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Simple Example**
2. **Model Ko Tools Kaise Pata Chalte Hain?**
3. **Tool Description BAHUT Important Hai**
4. **Tools Ko Zyada Broad Mat Bana**
5. **Tools Ko Unnecessarily Granular Bhi Mat Bana**
6. **Tool Selection Deterministic Business Logic Nahi Hai**
7. **Tool Choice Modes**
8. **Tool Selection Kyun Fail Ho Sakti Hai**
9. **Tool Availability Dynamic Ho Sakti Hai**
10. **Tool Routing Layer**
11. **Example: Customer Support**
12. **Tool Selection ≠ Tool Execution**
13. **Agar Model Galat Tool Choose Kare Toh?**
14. **Application Logic Ke Saath Tool Routing**
15. **Bahut Zyada Tools Ek Real Problem Hai**
16. **Tool Descriptions Ko Behavior Describe Karna Chahiye**
17. **Tool Selection Aur Security**
18. **Actual API Flow**
19. **Important Architecture**
20. **The Golden Rule**

---

## Topic 06: [Tools chaining](./Tools chaining/notes.md)

> **Core Objective:** Multi-step workflows: Tool A -> Tool B -> Tool C, state passing, and infinite loop detection.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Tool Chaining Kya Hai?**
2. **Sequential vs Independent Tools**
3. **Real Example**
4. **Ek Important Point: Chain Hardcode Mat Karna**
5. **Tool Dependencies**
6. **Tool Result Design Matter Karta Hai**
7. **Clean Tool Contracts**
8. **Chaining Linear Hona Zaroori Nahi Hai**
9. **Critical Business Rules LLM Ko Mat De**
10. **Tool Chaining + State**
11. **Chain Mein Failures**
12. **Side Effects + Idempotency**
13. **Tool Chaining + Authorization**
14. **Chaining vs Orchestration**
15. **Ek Giant Tool Mat Bana**
16. **Lekin Tools Ko Over-Fragment Bhi Mat Kar**
17. **Hamara Project**
18. **🧠 Jo Tujhe Yaad Rakhna Hai**
19. **🎯 Interview Question**
20. **Complete Production Implementation: Dynamic Multi-Step Tool Chaining Pipeline 💻**

---

## Topic 07: [Parallel Tool Calls](./Parallel Tool Calls/notes.md)

> **Core Objective:** Concurrent execution with asyncio.gather, return_exceptions=True partial failure isolation, and semaphores.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Problem with Sequential Execution**
2. **Parallel Execution**
3. **When Can Tools Run in Parallel**
4. **Visualizing Dependencies**
5. **How OpenAI Tool Calling Returns Multiple Calls**
6. **Naive Execution**
7. **Async Execution**
8. **What gather() Does**
9. **Example**
10. **Tool Results Must Still Go Back to LLM**
11. **Conversation State After Parallel Calls**
12. **What If One Tool Fails**
13. **gather() Failure Behavior**
14. **Parallelism Is Not Free**
15. **Concurrency Limits**
16. **External APIs Make This Important**
17. **Parallel vs Sequential Interview Question**
18. **Detecting Dependency**
19. **Real Enterprise Workflow**
20. **Architecture**
21. **Production Concern: Duplicate Writes**
22. **Read vs Write Tools**
23. **What Companies Actually Do**
24. **Mental Model**
25. **Things You Must Remember**
26. **Complete Production Implementation: Async Parallel Tool Execution Engine 💻**

---

## Topic 08: [Tool observability](./Tool observability/notes.md)

> **Core Objective:** Latency percentiles, error classification, redaction of sensitive parameters, and OpenTelemetry spans.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is Observability**
2. **Tool Logs**
3. **What Should You Log**
4. **Metrics**
5. **p50 / p95 / p99**
6. **Tracing an Agent**
7. **Request ID vs Run ID vs Tool Call ID**
8. **Agent Trajectory**
9. **Reliability Metrics**
10. **Cost Observability**
11. **Reliability Budget**
12. **Circuit Breaker**
13. **Tool Health**
14. **Observability Code**
15. **Better Architecture**

---

## Topic 09: [Tool Conclusion](./Tool Conclusion/notes.md)

> **Core Objective:** Production readiness checklist, failure recovery patterns, and senior interview preparation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Conversation State Kya Hai?**
2. **Hum Sirf Latest Tool Result Kyun Nahi Bhej Sakte?**
3. **Tool Call Aur Tool Result Paired Hote Hain**
4. **Conversation State Ka Example**
5. **Multi-Step Example**
6. **State Multi-Step Reasoning Enable Karti Hai**
7. **State Ko Memory Se Confuse Mat Kar**
8. **State Object**
9. **Step Kyun Matter Karta Hai**
10. **Tool Result Structured Hona Chahiye**
11. **Unnecessary Data Expose Mat Kar**
12. **Tool Result ≠ Final Answer**
13. **Tool Result Errors**
14. **State + Retries**
15. **Ek Response Mein Multiple Tool Calls**
16. **State Mutation**
17. **Teen Prakaar Ki State**
18. **State Ka Matlab "Sab Kuch Forever Store Karo" Nahi Hai**
19. **Tool Loop Ab Aisa Dikhta Hai**
20. **Actual State Implementation**
21. **Important Production Rule**
22. **Ab Tujhe Ye Samajhna Chahiye**
23. **🧠 Golden Mental Model**

---
