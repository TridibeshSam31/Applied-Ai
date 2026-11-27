# 04. Collections, Math & Functional Utils (`collections`, `itertools`, `functools`, `math`, `random`)

Data structures, token frequencies (BM25), sliding windows, caching, aur retry jitter jaise backend algorithms in built-in modules se 5 lines mein likhe jaate hain.

---

## 1. `collections` — Powerhouse Data Structures ⭐

- **`Counter`:** Word/token frequency count karne ke liye (`Counter(["ai", "ml", "ai"]).most_common(1)`). BM25 aur analytics mein har jagah use hota hai.
- **`defaultdict(list)` / `defaultdict(int)`:** Missing key pe `KeyError` ke bajaye automatically empty list/0 bana deta hai (e.g., inverted index mapping `word -> [(doc_id, freq)]`).
- **`deque(maxlen=N)`:** Fixed-size queue — O(1) push/pop from both ends! Sliding window rate limiters aur recent chat buffer ke liye best (`list.pop(0)` O(n) hota hai, `deque.popleft()` O(1)).

---

## 2. `itertools` — Memory-Efficient Looping

Badi lists ko memory mein duplicate kiye bina process karta hai:
- `itertools.batched(iterable, n)` *(Python 3.12+)* — Records ko fixed batches (e.g., 100 chunks per embedding API call) mein todna.
- `itertools.islice(iter, 5)` — Generator/stream se sirf pehle 5 items lena bina poori list banaye.
- `itertools.chain.from_iterable(lists)` — Nested lists ko flatten karna.

---

## 3. `functools` — Caching & Function Utilities

- `@functools.lru_cache(maxsize=256)` — Pure functions (jaise tokenizer load karna ya config parse karna) ke results memory mein cache karta hai.
- `@functools.wraps(fn)` — Custom decorators likhte waqt original function ka name aur docstring preserve karta hai.
- `functools.partial(fn, fixed_arg=10)` — Function ke kuch arguments pehle se bind karna.

---

## 4. `math` & `random`

- **`math`:** `math.ceil` (token rounding), `math.log` (BM25 IDF aur HNSW layer probability), `math.sqrt`, `math.isclose` (float comparisons safely karna!).
- **`random`:** `random.uniform(0, delay)` — **Exponential backoff + jitter** ke liye (thundering herd rokne ke liye). *(Security tokens ke liye `random` nahi, `secrets` use karna!)*

---

## 5. Runnable Practice Script

```python
"""
demo_collections_utils.py
Standard library practice: collections, itertools, functools, math, random.
"""

import math
import random
from collections import Counter, defaultdict, deque
from functools import lru_cache
from itertools import islice


@lru_cache(maxsize=128)
def cached_idf(total_docs: int, doc_freq: int) -> float:
    return math.log((total_docs - doc_freq + 0.5) / (doc_freq + 0.5) + 1.0)


def demo_collections() -> None:
    tokens = ["fastapi", "async", "fastapi", "sqlite", "async", "fastapi"]
    freq = Counter(tokens)
    print("Top 2 tokens:", freq.most_common(2))

    # Inverted index with defaultdict
    inverted: defaultdict[str, list[int]] = defaultdict(list)
    for doc_id, word in enumerate(tokens):
        inverted[word].append(doc_id)
    print("Inverted index:", dict(inverted))

    # Sliding window of last 3 latencies (O(1) append/evict)
    recent_latencies_ms: deque[float] = deque(maxlen=3)
    for val in [120.5, 95.0, 210.3, 88.1]:
        recent_latencies_ms.append(val)
    print("Sliding window (last 3):", list(recent_latencies_ms))


def demo_itertools_and_jitter() -> None:
    stream = (f"chunk-{i}" for i in range(100))
    first_three = list(islice(stream, 3))
    print("First 3 chunks:", first_three)

    idf = cached_idf(total_docs=1000, doc_freq=25)
    jitter = random.uniform(0.1, 1.5)
    print(f"Cached IDF: {idf:.4f} | Sample Retry Jitter: {jitter:.2f}s")


if __name__ == "__main__":
    demo_collections()
    demo_itertools_and_jitter()
```
