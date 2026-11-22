# mcp-engineering-handbook — Syllabus & Subtopic Learning Order

Is document mein **mcp-engineering-handbook** ke sabhi main topics aur unke andar ke **saare internal subtopics ka exact sequence (padhne ka order)** diya gaya hai.

Jab bhi tu koi topic khole, uske andar ke subtopics ko isi order mein padhna taaki concept step-by-step build ho.

---

## Topic 01: [01-foundations-and-architecture](./topics/01-foundations-and-architecture.md)

> **Core Objective:** Why MCP replaces bespoke N*M API integrations; Host vs Client vs Server responsibilities.

### 📖 Subtopic Padhne Ka Exact Order:
1. **The integration problem**
2. **What MCP is and is not**
3. **The three participants**
4. **Example request flow**
5. **MCP versus function calling**
6. **MCP versus REST**
7. **Keep domain logic separate**
8. **Practical exercise**
9. **Interview questions**
10. **Complete Production Implementation: Core MCP Architecture Simulator 💻**

---

## Topic 02: [02-primitives-tools-resources-prompts](./topics/02-primitives-tools-resources-prompts.md)

> **Core Objective:** The Core Primitives: Tools (dynamic actions), Resources (read-only context/files), Prompts (templates).

### 📖 Subtopic Padhne Ka Exact Order:
1. **Tools: operations a client can invoke**
2. **Resources: addressable context**
3. **Prompts: reusable interaction templates**
4. **Choosing the correct primitive**
5. **Naming and description guidelines**
6. **Illustrative Python tool**
7. **Security implications**
8. **Practical tasks**
9. **Interview questions**

---

## Topic 03: [03-json-rpc-lifecycle-capabilities](./topics/03-json-rpc-lifecycle-capabilities.md)

> **Core Objective:** The Wire Protocol: 3-step handshake (initialize -> negotiate -> initialized), JSON-RPC envelopes, correlation IDs.

### 📖 Subtopic Padhne Ka Exact Order:
1. **JSON-RPC message categories**
2. **Common JSON-RPC error codes**
3. **Initialization lifecycle**
4. **Protocol version negotiation**
5. **Capability negotiation**
6. **Listing and calling tools**
7. **Notifications and server-initiated messages**
8. **Concurrency and request IDs**
9. **Debugging raw messages**
10. **Practical tasks**
11. **Interview questions**
12. **Complete Production Implementation: Full JSON-RPC 2.0 Lifecycle Protocol Engine 💻**

---

## Topic 04: [04-transports-stdio-streamable-http](./topics/04-transports-stdio-streamable-http.md)

> **Core Objective:** The Pipes: Stdio (local process with strict stderr logging) vs Streamable HTTP / Server-Sent Events (remote services).

### 📖 Subtopic Padhne Ka Exact Order:
1. **Transport as a separate layer**
2. **stdio transport**
3. **Streamable HTTP**
4. **Transport comparison**
5. **Common failures**
6. **Deployment checklist**
7. **Practical tasks**
8. **Interview questions**
9. **Complete Production Implementation: Stdio & Streamable SSE Transports 💻**

---

## Topic 05: [05-python-sdk-server-client](./topics/05-python-sdk-server-client.md)

> **Core Objective:** Building servers and clients with the official mcp Python SDK (FastMCP decorators and async clients).

### 📖 Subtopic Padhne Ka Exact Order:
1. **Project setup**
2. **FastMCP concept**
3. **Small tool server**
4. **Keep domain logic outside decorators**
5. **Resources and prompts**
6. **Client lifecycle**
7. **Async and resource management**
8. **Testing strategy**
9. **Practical tasks**
10. **Interview questions**

---

## Topic 06: [06-fastapi-authentication-identity](./topics/06-fastapi-authentication-identity.md)

> **Core Objective:** Securing HTTP SSE transports with Bearer JWTs, API keys, and multi-tenant context extraction.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Two interfaces, one application layer**
2. **Authentication versus authorization**
3. **Trusted identity propagation**
4. **JWT validation checklist**
5. **OAuth and delegated access**
6. **FastAPI integration pattern**
7. **Multi-tenant isolation**
8. **Practical tasks**
9. **Interview questions**

---

## Topic 07: [07-authorization-security-threats](./topics/07-authorization-security-threats.md)

> **Core Objective:** Tool poisoning, confused deputy, SSRF protection for fetchers, and Human-in-the-Loop consent gates.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Threat model**
2. **Prompt injection**
3. **Tool poisoning and misleading descriptions**
4. **Confused deputy**
5. **Least privilege**
6. **Destructive operations and human approval**
7. **SSRF and resource access**
8. **Secret handling**
9. **Security test matrix**
10. **Practical tasks**
11. **Interview questions**
12. **Complete Production Implementation: MCP Security & Authorization Middleware 💻**

---

## Topic 08: [08-errors-cancellation-observability](./topics/08-errors-cancellation-observability.md)

> **Core Objective:** Protocol errors vs Tool errors, handling notifications/cancelled, and idempotency keys on retries.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Separate failure layers**
2. **Protocol error versus tool result error**
3. **Error response design**
4. **Retry policy**
5. **Idempotency**
6. **Cancellation**
7. **Progress**
8. **Logging and tracing**
9. **Metrics**
10. **Practical tasks**
11. **Interview questions**
12. **Complete Production Implementation: Error Handling, Cancellation & Observability 💻**

---

## Topic 09: [09-production-design-and-testing](./topics/09-production-design-and-testing.md)

> **Core Objective:** Concurrency benchmarks, p50/p95/p99 latency measurement, unit tests, and connection pool sizing.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Reference architecture**
2. **Design bounded capabilities**
3. **Reliability controls**
4. **Data and tenant design**
5. **Testing pyramid**
6. **Load testing method**
7. **Deployment**
8. **Operational runbook**
9. **Production readiness checklist**
10. **Practical tasks**
11. **Interview questions**
12. **Complete Production Implementation: MCP Automated Test Suite & Load Test Harness 💻**

---

## Topic 10: [10-claude-integration-and-interviews](./topics/10-claude-integration-and-interviews.md)

> **Core Objective:** claude_desktop_config.json setup, debugging Stdio subprocesses, and senior interview questions.

### 📖 Subtopic Padhne Ka Exact Order:
1. **Integration mental model**
2. **Local stdio integration**
3. **Claude Code and developer workflows**
4. **Debugging**
5. **Strong demo strategy**
6. **Explain the project in an interview**
7. **Interview questions with answer outlines**
8. **Final assessment**
9. **Final challenge**
10. **Complete Production Implementation: Claude Desktop & Cursor Integration Simulator 💻**

---
