# 05. Time, IDs, Hashing & Security (`time`, `datetime`, `uuid`, `hashlib`, `secrets`, `hmac`)

Latency measure karna, request IDs generate karna, RAG documents deduplicate karna, aur API keys/canary tokens safely handle karna — ye sab in 6 modules par depend karta hai.

---

## 1. `time` — Latency Profiling & Rate Limit Clocks ⭐

**CRITICAL RULE:** Duration/latency measure karne ke liye **`time.time()` kabhi use mat karo** (system clock NTP se peeche/aage ja sakti hai!). Hamesha monotonic clock use karo:
- `time.perf_counter()` — Sabse high-resolution timer (benchmarks & `latency_ms` ke liye best)
- `time.monotonic()` — Rate limit buckets & timeouts ke liye (kabhi reverse nahi jaata)
- `int(time.time())` — Sirf Unix epoch timestamps (`created: 1732700000` OpenAI schema mein)
- `time.sleep(sec)` — Sync pause (**Warning:** `async def` ke andar kabhi `time.sleep()` mat lagao! Event loop freeze ho jayega — `await asyncio.sleep()` use karo).

---

## 2. `datetime` — UTC Timestamps & Durations

- `datetime.now(timezone.utc)` — Modern Python mein `datetime.utcnow()` deprecated hai! Hamesha timezone-aware UTC use karo.
- `.isoformat()` — Database/JSON logs ke liye (`"2026-11-27T17:30:00+00:00"`).
- `timedelta(minutes=5)` — Expiry / TTL calculations ke liye.

---

## 3. `uuid` — Unique Request & Trace IDs

- `uuid.uuid4().hex[:12]` — Unique `request_id` (`chatcmpl-a1b2c3d4e5f6`), `tool_call_id`, aur correlation IDs.

---

## 4. `hashlib`, `secrets` & `hmac` — Hashing & Crypto Safety

- **`hashlib.sha256(text.encode("utf-8")).hexdigest()`:**
  - Document deduplication (RAG ingestion mein same PDF dobara index hone se rokna).
  - API keys ko plain text mein DB mein store karne ke bajaye unka SHA-256 hash store karna.
- **`secrets.token_urlsafe(32)`:**
  - Cryptographically secure tokens (`random` module guessing ke liye vulnerable hota hai — API keys & canary tokens ke liye hamesha `secrets` use karo).
- **`hmac.compare_digest(a, b)`:**
  - Constant-time string comparison (timing attacks se bachne ke liye webhook signatures ya API key hashes verify karte waqt `==` ke bajaye `hmac.compare_digest` use karo).

---

## 5. Runnable Practice Script

```python
"""
demo_time_ids_hashing.py
Standard library practice: time, datetime, uuid, hashlib, secrets, hmac.
"""

import hmac
import time
import uuid
import hashlib
import secrets
from datetime import datetime, timedelta, timezone


def demo_timing_and_dates() -> None:
    start = time.perf_counter()
    _ = sum(range(100_000))
    latency_ms = (time.perf_counter() - start) * 1000.0

    now_utc = datetime.now(timezone.utc)
    expires_at = now_utc + timedelta(hours=1)
    request_id = f"chatcmpl-{uuid.uuid4().hex[:12]}"

    print(f"Request ID : {request_id}")
    print(f"Latency    : {latency_ms:.3f} ms")
    print(f"Created UTC: {now_utc.isoformat()}")
    print(f"Expires UTC: {expires_at.isoformat()}")


def demo_hashing_and_secrets() -> None:
    doc_text = "FastAPI lifespan manages shared HTTPX connection pools."
    content_hash = hashlib.sha256(doc_text.encode("utf-8")).hexdigest()
    print(f"Doc SHA-256: {content_hash[:24]}...")

    # Secure canary / API token generation & constant-time check
    canary = f"CANARY_{secrets.token_hex(8).upper()}"
    digest_1 = hashlib.sha256(canary.encode()).hexdigest()
    digest_2 = hashlib.sha256(canary.encode()).hexdigest()
    is_valid = hmac.compare_digest(digest_1, digest_2)
    print(f"Canary Token: {canary} | Verified safely: {is_valid}")


if __name__ == "__main__":
    demo_timing_and_dates()
    demo_hashing_and_secrets()
```
