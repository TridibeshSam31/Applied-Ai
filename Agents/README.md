# Agents — Syllabus & Subtopic Learning Order

Is document mein **Agents** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Foundations](./Foundations.md)

> **Core Objective:** LLM vs Agent distinction; Environment, Perception, Action, Goal loop.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Exactly Is an AI Agent?**
2. **AI Agent vs. LLM vs. Chatbot vs. Workflow**
3. **The Five Fundamental Components of an AI Agent**
4. **A Simple Agent Implementation**
5. **Key Takeaways**
6. **Interview Questions**
7. **Quick Revision**

---

## Topic 02: [SingleAgentArchitecture](./SingleAgentArchitecture.md)

> **Core Objective:** Brain (LLM), Memory (short/long-term), Tools, and Planning runtime blueprint.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is Single-Agent Architecture?**
2. **Understand the Architecture**
3. **Understand the Responsibilities**
4. **Let's Build a Single-Agent System in Python**
5. **Convert This into a Real LLM-Powered Agent**
6. **Single-Agent vs. Multi-Agent**
7. **Common Architectural Mistakes**
8. **Key Takeaways**
9. **Interview Questions**
10. **Quick Revision**

---

## Topic 03: [REact](./REact.md)

> **Core Objective:** Thought -> Action -> Observation loop; preventing hallucinations via grounded observation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is ReAct?**
2. **The ReAct Execution Cycle**
3. **How Does ReAct Work Internally?**
4. **ReAct vs. Traditional Workflows**
5. **Limitations of ReAct**
6. **Engineering Safeguards Checklist**
7. **Key Takeaways**
8. **Interview Questions**
9. **Quick Revision**

---

## Topic 04: [planning and decomposition](./planning and decomposition.md)

> **Core Objective:** Plan-and-Solve, sub-goal generation, Reflexion, self-correction, and step budgeting.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is Planning?**
2. **Different Planning Strategies**
3. **Planning vs. ReAct**
4. **How Do Agents Actually Create Plans?**
5. **Understanding DAGs in Agent Planning**
6. **Implementing a Simple Task Planner in Python**
7. **Important Planning Problems**
8. **Key Takeaways**
9. **Interview Questions**
10. **Quick Revision**

---

## Topic 05: [stateManagement](./stateManagement.md)

> **Core Objective:** Agent checkpoints, thread IDs, state transitions, and idempotency across turns.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Exactly Is State?**
2. **State vs. Memory vs. Context**
3. **How State Changes During Execution**
4. **Let's Code: State Management Without Any Framework**
5. **State Management with Python Dataclasses**
6. **Persistence: What If the Server Crashes?**
7. **What Is Checkpointing?**
8. **State Management in LangGraph**
9. **Production-Level Concepts You Must Know**
10. **Key Takeaways**
11. **Interview Questions**
12. **Quick Revision**

---

## Topic 06: [Memory In Agents](./Memory In Agents .md)

> **Core Objective:** In-context short-term buffer, semantic vector long-term memory, entity memory, and summarization.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is Memory in AI Agents?**
2. **Types of Memory**
3. **Understand the Difference**
4. **How Does an AI Agent Actually Remember?**
5. **Context Window vs. Memory**
6. **How Does Vector Memory Work?**
7. **Where Does RAG Fit In?**
8. **Which Databases Should You Use?**
9. **Production Challenges in Agent Memory**
10. **Interview Questions**
11. **Quick Revision**

---

## Topic 07: [Tool Architecture](./Tool Architecture.md)

> **Core Objective:** Exposing safe databases, APIs, and file systems as typed agent tools with schema validation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is Tool Calling?**
2. **Tool Definition and JSON Schema**
3. **Tool Calling vs. Function Calling**
4. **Build a Basic Tool Execution Runtime**
5. **Production-Level Tool Execution**
6. **Parallel Tool Calling**
7. **Tool Calling vs. MCP**
8. **Interview Questions**
9. **Your Engineering Assignment**
10. **Quick Revision**

---

## Topic 08: [ErrorHandling](./ErrorHandling.md)

> **Core Objective:** Tool failures, malformed JSON repair, infinite loop detection, and human escalation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Agent Reliability Matters**
2. **Five Major Failure Categories**
3. **Retry Mechanism**
4. **Idempotency**
5. **Circuit Breaker Pattern**
6. **Agent Iteration Limits**
7. **A Safer Tool Execution Layer**
8. **Interview Questions**
9. **Quick Revision**

---

## Topic 09: [Alembic Migrations](./Alembic Migrations.md)

> **Core Objective:** Managing agent trajectory, session, and state schemas safely in production PostgreSQL/SQLite.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The Fundamental Difference**
2. **Why Do We Need Migrations?**
3. **What Is Alembic?**
4. **How SQLAlchemy Models Connect to Alembic**
5. **Hands-On: Alembic Workflow**
6. **Important: Autogenerate Is Not Perfect**
7. **Essential Alembic Commands**
8. **Team and Production Workflow**
9. **Applying Alembic to the Customer Support Agent**
10. **Interview Questions**
11. **Quick Revision**

---
