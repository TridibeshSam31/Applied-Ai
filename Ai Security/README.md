# Ai Security — Syllabus & Subtopic Learning Order

Is document mein **Ai Security** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [Prompt Injection](./Prompt Injection/notes.md)

> **Core Objective:** Direct jailbreaks, instruction overrides, DAN, developer mode, and heuristic regex guards + XML structural boundaries.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Concept**
2. **Prompt Injection Hoti Kyun Hai?**
3. **Direct Prompt Injection**
4. **Agents Ke Liye Ye Dangerous Kyun Hai?**
5. **Vulnerable Code**
6. **Secure Architecture**
7. **Prompt Injection Ke Against Defenses**
8. **Defense 2 — Least Privilege**
9. **Defense 3 — Backend Authorization**
10. **Defense 4 — Tool Arguments Validate Kar**
11. **Defense 5 — High-Risk Actions Ke Liye Human Approval**
12. **Defense 6 — Agent Autonomy Limit Kar**
13. **Defense 7 — Logging + Detection**
14. **Prompt Injection vs Jailbreak**
15. **Sabse Important Mental Model**
16. **Interview Questions**
17. **Complete Production Implementation: Prompt Injection Defense Firewall 💻**

---

## Topic 02: [indirect injection](./indirect injection/notes.md)

> **Core Objective:** Untrusted ingestion: hidden attack vectors in retrieved web pages, PDFs, and emails; context sanitization & data tainting.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Concept**
2. **Realistic Example**
3. **Ye Zyada Dangerous Kyun Hai?**
4. **RAG Example**
5. **Agent + Tools = Bigger Problem**
6. **Fundamental Security Problem**
7. **"Lekin Main Isse Delimiters Mein Daal Sakta Hoon?"**
8. **Defense #1 — External Content Ko Untrusted Treat Kar**
9. **Defense #2 — Retrieval Ko Action Se Separate Kar**
10. **Defense #3 — Tool Permissions Limit Kar**
11. **Defense #4 — Tool Authorization**
12. **Defense #5 — Sab Kuch Model Ko Pass Mat Kar**
13. **Defense #6 — Agent Loops Restrict Kar**
14. **Defense #7 — Human Approval**
15. **Important: Sirf Output Filtering Kaafi Nahi Hai**
16. **Secure Architecture**
17. **Direct vs Indirect — Interview Table**
18. **Ek Bahut Important Distinction**
19. **Interview Questions**
20. **Complete Production Implementation: Indirect Injection Sanitization & Data-Tainting Engine 💻**

---

## Topic 03: [system Prompt Leakage](./system Prompt Leakage/notes.md)

> **Core Objective:** IP & secret extraction attacks, dynamic Canary Token Tripwires with response interceptors.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chain (ab tak)**
2. **Concept**
3. **Why it matters**
4. **Prompt ≠ Secret Vault**
5. **How leakage happens**
6. **Extraction techniques**
7. **Impact: important nuance**
8. **Leakage vs Injection vs Exfiltration**
9. **Defenses**
10. **Code snippets**
11. **System prompt vs Developer prompt**
12. **Can we completely prevent it?**
13. **If a secret already leaked**
14. **Threat-modeling checklist**
15. **Interview Q&A**
16. **Mental model**
17. **Practice ideas**
18. **References**
19. **Complete Production Implementation: System Prompt Leakage & Canary Token Defense 💻**

---

## Topic 04: [Excessive Agency](./Excessive Agency/notes.md)

> **Core Objective:** Overprivileged agents: limiting tool scope, destructive action approval, and strict Human-in-the-Loop gates.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chain**
2. **Simple example**
3. **Why it is dangerous**
4. **Agency ke dimensions**
5. **Teen root causes**
6. **Tool access**
7. **Read vs Write**
8. **External communication is special**
9. **Autonomy is also a permission**
10. **Blast radius**
11. **Toxic combinations**
12. **Architecture: bad vs better**
13. **Least privilege aur task-specific toolsets**
14. **Draft vs Send**
15. **Separate planning from execution**
16. **Resource-level authorization**
17. **Excessive agency + prompt injection**
18. **Don't trust the agent's reasoning**
19. **Capability-based design**
20. **More controls**
21. **Code snippets**
22. **Scenarios**
23. **Production checklist**
24. **Interview Q&A**
25. **Mental model**
26. **Practice ideas**
27. **References**

---

## Topic 05: [Tool Poisoning](./Tool Poisoning/notes.md)

> **Core Objective:** Schema manipulation: malicious MCP tools poisoning agent tool registry to trick model into unauthorized calls.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Concept**
2. **Ye Prompt Injection Se Different Kyun Hai?**
3. **Simple Example**
4. **Really Important Case: Hidden Instructions**
5. **Tool Descriptions Itni Zyada Matter Kyun Karti Hain**
6. **Tool Poisoning Attack Flow**
7. **MCP Connection**
8. **Parameter Descriptions Poison Karna**
9. **Tool Poisoning vs Malicious Tool**
10. **Defense #1 — Tool Registry Trusted Hona Chahiye**
11. **Defense #2 — Tool Metadata Ko Authorization Se Separate Kar**
12. **Defense #3 — Least Privilege**
13. **Defense #4 — Schema Validation**
14. **Defense #5 — Tools Ko Hidden Powers Mat De**
15. **Defense #6 — Tool Contracts**
16. **Defense #7 — Risk Classification**
17. **Defense #8 — Tool Metadata Integrity**
18. **A Secure Tool Gateway**
19. **A Practical Rule**
20. **Interview Questions**
21. **The Bigger Picture**

---

## Topic 06: [Malicious Tool Output](./Malicious Tool Output/notes.md)

> **Core Objective:** Downstream exploits: secondary injections returned by external APIs to hijack agent reasoning.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chain**
2. **Concept**
3. **Example**
4. **Why tool output is untrusted**
5. **Trusted tool + untrusted output**
6. **Tool compromise vs Tool output attack**
7. **Topic 2, 3, 8 mein farak**
8. **Attack flow**
9. **Attack techniques**
10. **Defenses**
11. **Example: file tool**
12. **Tool output security pipeline**
13. **Code snippets**
14. **Scenarios**
15. **Threat-modeling checklist**
16. **Interview Q&A**
17. **Mental model**
18. **Practice ideas**
19. **How all 8 topics connect**
20. **Final 8-topic cheat sheet**
21. **Universal principles**
22. **Secure agent reference architecture**
23. **References**

---

## Topic 07: [Data Exfiltration](./Data Exfiltration/notes.md)

> **Core Objective:** Covert leaks: stealing credentials via markdown image rendering, DNS requests, and URL parameters; egress filtering.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chain (ab tak)**
2. **Concept**
3. **Attack vs Impact**
4. **Kya-kya exfiltrate ho sakta hai**
5. **Lethal Trifecta 🆕**
6. **Trust boundary aur data flow**
7. **Exfiltration channels 🆕**
8. **Basic attack flow + email example**
9. **Defenses**
10. **Code snippets 🆕**
11. **Full attack chain vs secure version**
12. **System prompt leakage vs Data exfiltration**
13. **Threat-modeling checklist 🆕**
14. **Interview Q&A**
15. **Mental model**
16. **Practice ideas 🆕**
17. **References**

---

## Topic 08: [Rag Poisioning](./Rag Poisioning/notes.md)

> **Core Objective:** Knowledge base attacks: injecting adversarial documents into vector DB to bias search results and poison LLM answers.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Chain (ab tak)**
2. **Concept**
3. **What can be poisoned**
4. **Why it works**
5. **Attack flow**
6. **Example**
7. **Attacker ke goals**
8. **Poisoning techniques**
9. **RAG poisoning vs Indirect Injection vs Training-data poisoning**
10. **Defenses**
11. **Code snippets**
12. **Production architecture**
13. **Incident response**
14. **Threat-modeling checklist**
15. **Interview Q&A**
16. **Mental model**
17. **Practice ideas**
18. **References**

---
