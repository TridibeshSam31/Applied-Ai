# 06. Async Concurrency & Context Managers (`asyncio`, `contextlib`, `concurrent.futures`)

Applied AI backends mostly **I/O-bound** hote hain (LLM APIs aur Vector DBs ke network responses ka wait karna). `asyncio` aur `contextlib` Python backend performance ki backbone hain.

---

## 1. `asyncio` — Non-Blocking Concurrency ⭐

Ek sync server 1 LLM request (2 seconds) wait karte waqt freeze rehta hai; `asyncio` ek hi thread mein hundreds of concurrent requests handle karta hai.

### Must-Know `asyncio` Primitives:
- `async def` & `await` — Coroutine define karna aur non-blocking wait karna
- `asyncio.run(main())` — Top-level entry point (scripts/tests chalane ke liye)
- `asyncio.gather(*tasks, return_exceptions=True)` — Multiple parallel tool calls ya multi-query RAG searches ek saath chalana (`return_exceptions=True` ensures ek crash baaki ko nahi girata)
- `asyncio.Semaphore(5)` — Max concurrent calls limit karna (taaki rate limit hit na ho)
- `asyncio.wait_for(coro, timeout=5.0)` — Strict timeout lagana
- `asyncio.create_task(coro)` & `task.cancel()` — Background task start aur client disconnect par cancel karna (`asyncio.CancelledError` ko catch karke cleanup ke baad hamesha re-raise karo!)
- `asyncio.Queue` — Producer-consumer streaming buffers

**Golden Rule:** `async def` ke andar kabhi blocking calls (`time.sleep()`, `requests.get()`, sync `sqlite3`) mat chalao — warna poora server freeze ho jaata hai.

---

## 2. `contextlib` — Resource Safety (`with` / `async with`) ⭐

Connections, files, DB sessions, aur upstream HTTPX streams leak na hon (even if error/disconnect aaye), iske liye context managers use hote hain.

- **`@contextmanager` / `@asynccontextmanager`:** Generator syntax (`setup` → `yield resource` → `finally: cleanup`) se custom `with` / `async with` blocks banana!
- `FastAPI lifespan` aur `provider.open_stream()` isi `@asynccontextmanager` pattern pe chalte hain.
- `contextlib.suppress(FileNotFoundError)` — Clean way to ignore expected harmless errors.

---

## 3. `concurrent.futures` — CPU-Bound Offloading

Agar CPU-heavy kaam (PDF OCR, NumPy clustering) async server mein karna ho toh `ThreadPoolExecutor` / `ProcessPoolExecutor` + `asyncio.to_thread(fn)` use karke event loop ko free rakhte hain.

---

## 4. Runnable Practice Script

```python
"""
demo_async_contextlib.py
Standard library practice: asyncio, contextlib.
"""

import time
import asyncio
from contextlib import asynccontextmanager
from typing import AsyncIterator


@asynccontextmanager
async def managed_upstream_stream(provider_name: str) -> AsyncIterator[str]:
    print(f"[OPEN] Connecting to {provider_name}...")
    try:
        yield f"stream-handle-{provider_name}"
    finally:
        # Runs even if an exception or cancellation occurs!
        print(f"[CLOSE] Upstream socket for {provider_name} released cleanly.")


async def fetch_tool_result(name: str, delay: float, sem: asyncio.Semaphore) -> dict:
    async with sem:
        await asyncio.sleep(delay)
        if name == "broken_tool":
            raise RuntimeError("Upstream 503")
        return {"tool": name, "status": "ok"}


async def main() -> None:
    # 1. Parallel execution with Semaphore + return_exceptions=True
    sem = asyncio.Semaphore(3)
    t0 = time.perf_counter()
    results = await asyncio.gather(
        fetch_tool_result("crm_lookup", 0.15, sem),
        fetch_tool_result("broken_tool", 0.10, sem),
        fetch_tool_result("invoice_api", 0.20, sem),
        return_exceptions=True,
    )
    elapsed_ms = (time.perf_counter() - t0) * 1000.0
    print(f"Parallel batch took {elapsed_ms:.1f} ms (max of delays, not sum):")
    for r in results:
        print(" ->", repr(r))

    # 2. Managed async context cleanup even on early break
    async with managed_upstream_stream("gemini") as handle:
        print(f"Reading first chunk from {handle}, then simulating client disconnect...")


if __name__ == "__main__":
    asyncio.run(main())
```
