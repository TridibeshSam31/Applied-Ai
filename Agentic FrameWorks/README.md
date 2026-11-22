# Agentic FrameWorks — Syllabus & Subtopic Learning Order

Is document mein **Agentic FrameWorks** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Why_FrameWorks](./Why_FrameWorks.md)

> **Core Objective:** Scratch code vs Framework trade-offs; when LCEL/LangGraph actually helps vs adds overhead.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The Problem with Building Agents from Scratch**
2. **What Is an Agent Framework?**
3. **The Three Approaches You Must Understand**
4. **LangChain vs LangGraph --- Understand the Difference**
5. **Understand with a Small Example**
6. **Which One Should You Choose?**
7. **Quick Revision**

---

## Topic 02: [LangChain_Fundamentals](./LangChain_Fundamentals.md)

> **Core Objective:** ChatModels, PromptTemplates, OutputParsers, and unified provider interfaces.

### 📖 Subtopic Padhne Ka Exact Order:
1. **LangChain Architecture**
2. **Core Components**
3. **Set Up Your LangChain Environment**
4. **Configure Your API Key**
5. **Your First LangChain Application**
6. **Three Important Execution Methods**
7. **What Exactly Does LangChain Return?**
8. **Quick Revision**

---

## Topic 03: [Langchain_continued](./Langchain_continued.md)

> **Core Objective:** Model I/O, Document Loaders, Embeddings, and standard retrieval chains.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Understanding the Three Building Blocks**
2. **Prompt Engineering with LangChain**
3. **Connect a Prompt Template with an LLM**
4. **Dynamic Conversation History**
5. **The Problem with Normal LLM Output**
6. **Output Parsers**
7. **Pydantic --- The Important Part**
8. **Complete Mini-Project: Customer Support Analyzer**
9. **Common Mistakes to Avoid**
10. **Interview Questions**
11. **Quick Revision**

---

## Topic 04: [Tool_Calling_Langchain](./Tool_Calling_Langchain.md)

> **Core Objective:** Tool decorators, Pydantic tool schemas, .bind_tools(), and tool node runners.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is a Tool?**
2. **Tool Calling Architecture**
3. **Create Your First LangChain Tool**
4. **Inspect Your Tool Schema**
5. **Bind Tools to the LLM**
6. **Execute the Tool**
7. **Complete Tool-Calling Loop**
8. **Multiple Tools**
9. **Tool Calling vs Normal Function Calling**
10. **Handling Multiple Tool Calls Correctly**
11. **What About LangGraph's `ToolNode`?**
12. **Interview Questions**
13. **Quick Revision**

---

## Topic 05: [Chains, Runnables and LCEL](./Chains, Runnables and LCEL.md)

> **Core Objective:** LangChain Expression Language (LCEL), RunnablePassthrough, .invoke(), .batch(), .stream().

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chains, Runnables and LCEL**
2. **What is a Chain?**
3. **What is LCEL?**
4. **First LCEL implementation**
5. **What is a Runnable?**
6. **RunnableSequence**
7. **RunnableParallel**
8. **RunnableLambda --- connecting your own Python functions**
9. **RunnablePassthrough --- passing data forward**
10. **RunnableBranch --- conditional execution**
11. **Putting everything together**
12. **Important concepts for production**
13. **Interview questions**
14. **Engineering takeaway**

---

## Topic 06: [LangGraph_Fundamental](./LangGraph_Fundamental.md)

> **Core Objective:** Why cyclic graphs represent agents better than linear chains; StateGraph basics.

### 📖 Subtopic Padhne Ka Exact Order:
1. **LangGraph Fundamentals**
2. **What is LangGraph?**
3. **The four core concepts**
4. **State --- the shared data of a graph**
5. **Nodes --- functions that do the work**
6. **Edges --- controlling execution order**
7. **Compile --- turning the graph into an executable workflow**
8. **Complete runnable implementation**
9. **LangChain vs LangGraph**
10. **Five mistakes beginners make**
11. **Engineering takeaway**

---

## Topic 07: [state_node_reducers](./state_node_reducers.md)

> **Core Objective:** TypedDict / Pydantic state, Nodes (functions), Edges, and Reducers.

### 📖 Subtopic Padhne Ka Exact Order:
1. **State, Nodes, Edges and Reducers --- Deep Dive**
2. **State schema --- defining workflow data**
3. **Partial state updates**
4. **The real problem --- multiple nodes updating the same state**
5. **What is a Reducer?**
6. **Understanding `Annotated`**
7. **Custom reducers**
8. **`add_messages` --- managing conversation history**
9. **Parallel execution and reducers**
10. **Reducers don't solve every state conflict**
11. **Complete practical implementation**
12. **What you've learned**
13. **Engineering takeaway**

---

## Topic 08: [conditional_Routing_Loops](./conditional_Routing_Loops.md)

> **Core Objective:** Conditional edges (should_continue), human-in-the-loop interruption, and memory checkpoints.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Conditional Routing, Loops and Checkpointing in LangGraph**
2. **What is Conditional Routing?**
3. **Build a conditional workflow**
4. **Agent → Tool → Agent loop**
5. **Infinite loops and recursion limits**
6. **Checkpointing --- saving agent progress**
7. **`thread_id`, `checkpoint_id`, and persistence**
8. **Production checkpointing**
9. **Human-in-the-loop --- a powerful use of checkpointing**
10. **Key concepts recap**
11. **Interview questions**
12. **Engineering takeaway**

---

## Topic 09: [Parallel_Execution_Langraph](./Parallel_Execution_Langraph.md)

> **Core Objective:** Fan-out / Fan-in parallel nodes, async execution, streaming token deltas from graph runs.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Streaming, Async Execution and Parallel Graph Execution in LangGraph**
2. **What is Streaming?**
3. **LangGraph streaming**
4. **Async execution --- why do we need it?**
5. **Async execution in LangChain**
6. **Parallel graph execution in LangGraph**
7. **Concurrency vs Parallelism**
8. **Production considerations**
9. **How these concepts fit together**
10. **Key concepts recap**
11. **Interview questions**
12. **Engineering takeaway**

---
