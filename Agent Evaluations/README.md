# Agent Evaluations — Syllabus & Subtopic Learning Order

Is document mein **Agent Evaluations** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Fundamentals_Agent_Eval](./Fundamentals_Agent_Eval.md)

> **Core Objective:** Trajectory vs Final Output; stochastic agent paths; deterministic vs non-deterministic evaluation.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Why Do We Need Agent Evaluation?**
2. **What Exactly Should We Evaluate?**
3. **Three Important Evaluation Approaches**
4. **The Difference Between Evaluating an LLM and an Agent**
5. **Build a Tiny Evaluation System**
6. **Key Terminology**
7. **Interview Questions**
8. **Core Takeaway**

---

## Topic 02: [Agent_Evaluation_Metrics](./Agent_Evaluation_Metrics.md)

> **Core Objective:** Task Success Rate, Tool Call Accuracy, Steps-to-Success efficiency, Cost, and Wall-clock Latency.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Task Success Rate**
2. **Tool Call Accuracy**
3. **Trajectory Accuracy**
4. **Hallucination Rate**
5. **Latency**
6. **Token Usage and Cost**
7. **Reliability and Tool Execution Metrics**
8. **Build a Small Agent Evaluation Dashboard**
9. **Which Metrics Matter Most?**
10. **Practical Exercise**
11. **Core Takeaway**

---

## Topic 03: [Dataset_Eval](./Dataset_Eval.md)

> **Core Objective:** Synthetic vs Real golden datasets, edge cases, distractor tools, and sandbox seed environments.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is an Evaluation Dataset?**
2. **What Is a Golden Dataset?**
3. **Different Categories of Test Cases**
4. **Dataset Structure --- Practical Implementation**
5. **Golden Dataset vs Test Dataset vs Production Data**
6. **How Many Test Cases Do You Need?**
7. **Create a Dataset Loader and Validator**
8. **Dataset Quality --- What Makes a Good Test Case?**
9. **What Real Evaluation Frameworks Do With Datasets**
10. **Practical Assignment**
11. **Core Takeaway**

---

## Topic 04: [LLM_As_Judge](./LLM_As_Judge.md)

> **Core Objective:** Using a stronger model (GPT-4o) to grade agent trajectories, position bias, and pairwise comparisons.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is LLM-as-a-Judge?**
2. **Why Do We Need an LLM Judge?**
3. **Evaluation Rubric --- How Should the Judge Evaluate?**
4. **Build Your First LLM Judge**
5. **Weighted Scoring**
6. **Major Problem: LLM Judge Bias**
7. **Judge Calibration**
8. **Pointwise vs Pairwise Evaluation**
9. **Where Should LLM-as-a-Judge Be Used?**
10. **Practical Assignment**
11. **Core Takeaway**

---

## Topic 05: [Trajactory_Eval](./Trajactory_Eval.md)

> **Core Objective:** Assessing tool selection correctness, parameter validity, exploratory loops, and error recovery.

### 📖 Subtopic Padhne Ka Exact Order:
1. **What Is an Agent Trajectory?**
2. **What Exactly Should We Evaluate?**
3. **Build a Trajectory Evaluator**
4. **Precision, Recall and F1 for Tool Calls**
5. **Tool Execution Evaluation**
6. **Trajectory Evaluation vs Final Answer Evaluation**
7. **Frameworks for Trajectory and Tool Evaluation**
8. **What Does a Real Agent Trace Look Like?**
9. **Advanced Concept: Expected vs Valid Trajectory**
10. **Practical Assignment**
11. **Core Takeaway**

---

## Topic 06: [Eval_Frameworks](./Eval_Frameworks.md)

> **Core Objective:** Deep dive into Ragas, DeepEval, Promptfoo, LangSmith evals, and custom test harness design.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Important Frameworks**
2. **LangSmith --- Tracing, Experiments and Evaluation**
3. **Ragas --- Specialized Evaluation Metrics**
4. **OpenAI Evals --- Important 2026 Status**
5. **Arize Phoenix --- Observability and Evaluation**
6. **Framework Comparison**
7. **Build a Repeatable Experiment Workflow**
8. **Implement a Basic Experiment Runner Yourself**
9. **Offline vs Online Evaluation**
10. **Framework Selection Exercise**
11. **Core Takeaway**

---

## Topic 07: [Production_Agent_Eval](./Production_Agent_Eval.md)

> **Core Objective:** Regression testing in CI/CD, production trace sampling, latency alerts, and drift detection.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Offline Evaluation vs Online Evaluation**
2. **Production Monitoring --- What Should We Monitor?**
3. **Tracing --- The Foundation of Production Debugging**
4. **Regression Testing --- What to Check After an Agent Update**
5. **CI/CD Integration for Agent Evaluation**
6. **Online Evaluation and Production Feedback Loops**
7. **Canary Releases and Rollback**
8. **Production Evaluation Architecture**
9. **Production Evaluation Checklist**
10. **Practical Project: Build a Production Agent Evaluation Pipeline**
11. **Final Takeaway**

---
