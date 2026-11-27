# Module: Python Essential Modules (Standard Library Handbook)

Agar tu Python pehli baar production backend / Applied AI ke liye use kar raha hai, toh external libraries (`FastAPI`, `HTTPX`, `LangGraph`) se pehle **Python ke ye core built-in modules** aane chahiye. Pure Applied AI repo ke har script mein yahi modules backbone ki tarah use huye hain.

---

## 📌 Recommended Learning Order (Padhne Ka Sahi Sequence)

Basics (files & text) → Code Structure (typing & OOP) → Algorithms & Time → Async & Production Debugging:

```
[01. Files, Paths & OS] ──► [02. Data Formats, Text & URLs] ──► [03. Typing, OOP & Contracts]
                                                                          │
                                                                          ▼
[06. Async & Context] ◄── [05. Time, IDs & Hashing] ◄── [04. Collections & Utils]
        │
        ▼
[07. Logging, Debugging, Testing & Subprocesses]
```

### Detailed Module Breakdown:

| Order | Topic Folder | Python Modules Covered | Where Used in Applied AI Projects |
|:---:|:---|:---|:---|
| **01** | [`01-files-paths-and-os/`](./01-files-paths-and-os/notes.md) | `pathlib`, `os`, `sys`, `shutil`, `tempfile` | Reading `.env` API keys, traversing docs for RAG, `stderr` logging in MCP |
| **02** | [`02-data-formats-and-text/`](./02-data-formats-and-text/notes.md) | `json`, `re`, `csv`, `urllib.parse`, `base64` | OpenAI/Gemini JSON payloads, PII/injection regex guards, SSRF URL validation |
| **03** | [`03-typing-oop-and-contracts/`](./03-typing-oop-and-contracts/notes.md) | `typing`, `dataclasses`, `enum`, `abc` | `BaseProvider` abstract contracts, strict type hints, immutable usage containers |
| **04** | [`04-collections-and-functional-utils/`](./04-collections-and-functional-utils/notes.md) | `collections`, `itertools`, `functools`, `math`, `random` | BM25 `Counter`/inverted index, `deque` sliding windows, `@lru_cache`, retry jitter |
| **05** | [`05-time-ids-hashing-and-security/`](./05-time-ids-hashing-and-security/notes.md) | `time`, `datetime`, `uuid`, `hashlib`, `secrets`, `hmac` | `perf_counter` latency tracking, request IDs, SHA-256 doc deduplication, canary tokens |
| **06** | [`06-async-concurrency-and-context/`](./06-async-concurrency-and-context/notes.md) | `asyncio`, `contextlib`, `concurrent.futures` | Parallel tool calls (`gather`), rate `Semaphore`, SSE stream cleanup (`@asynccontextmanager`) |
| **07** | [`07-logging-errors-testing-and-subprocesses/`](./07-logging-errors-testing-and-subprocesses/notes.md) | `logging`, `traceback`, `subprocess`, `unittest.mock`, `copy` | Production structured logs, `AsyncMock` offline tests, spawning MCP/sandbox processes |

---

## ⚡ Quick Cheat Sheet: Kaunsa Kaam Kis Module Se?

- **Path join / file read-write:** `pathlib.Path` (not string concatenation!)
- **Latency timer:** `time.perf_counter()` (not `time.time()`!)
- **UTC timestamp:** `datetime.now(timezone.utc)` (not deprecated `utcnow()`)
- **Random secret / canary token:** `secrets.token_hex()` (not `random`!)
- **Random jitter for retries:** `random.uniform()`
- **Parallel async API calls:** `asyncio.gather(..., return_exceptions=True)`
- **Limit max concurrent calls:** `asyncio.Semaphore(N)`
- **Guaranteed cleanup (`finally`):** `@contextlib.asynccontextmanager`
- **Safe URL inspection:** `urllib.parse.urlparse()`
- **Mocking external APIs in tests:** `unittest.mock.AsyncMock`
