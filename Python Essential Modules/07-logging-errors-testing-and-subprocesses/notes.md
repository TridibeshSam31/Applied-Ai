# 07. Logging, Debugging, Testing & Subprocesses (`logging`, `traceback`, `subprocess`, `unittest`, `copy`)

Production code likhne ke baad usse debug, log, aur test karna padta hai. Ye 5 standard library modules zero external dependencies ke saath ye sab handle karte hain.

---

## 1. `logging` — Production Logging (Stop Using `print()`) ⭐

Production servers mein `print()` use nahi karte — `logging` levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`), timestamps, module names, aur stream routing (`stderr`) deta hai.

### Must-Know Patterns:
- `logger = logging.getLogger(__name__)` — Har module mein apna named logger banana
- `logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")`
- `logger.exception("Failed request %s", req_id)` — `except` block ke andar automatic full stack trace print karta hai!
- **Security Rule:** Kabhi logs mein raw `api_key`, authorization headers, ya user PII print mat karo.

---

## 2. `traceback` — Inspecting Exceptions Cleanly

- `traceback.format_exc()` — Full error stack trace string mein lena taaki internal audit log mein save kar sako (client ko raw traceback kabhi mat bhejo!).

---

## 3. `subprocess` — Running CLI Tools & MCP Servers

Git commands, Docker checks, ya isolated code sandbox commands Python se chalane ke liye `subprocess.run(...)` use hota hai (sync scripts ke liye; async apps mein `asyncio.create_subprocess_exec`).

- `subprocess.run(["git", "status"], capture_output=True, text=True, timeout=10, check=True)`
- **Security Rule:** Kabhi untrusted user input ke saath `shell=True` mat lagao — Command Injection vulnerability ho jaati hai! Hamesha list args pass karo.

---

## 4. `unittest` (`TestCase` & `unittest.mock`)

`pytest` use karte waqt bhi mocking ke liye built-in **`unittest.mock`** hi use hota hai:
- `AsyncMock` & `MagicMock` — Fake LLM responses / HTTP clients simulate karne ke liye bina paise kharch kiye
- `patch("module.target")` — Temporarily kisi function ya dependency ko mock se replace karna

---

## 5. `copy` (`copy` vs `deepcopy`)

Python mein lists aur nested dicts reference se pass hote hain! Agar tune `new_msgs = messages` karke modify kiya, toh original list bhi mutate ho jayegi.
- `copy.deepcopy(nested_dict)` — Payload normalize karne se pehle independent clone banane ke liye safe hai.

---

## 6. Runnable Practice Script

```python
"""
demo_logging_testing_subprocess.py
Standard library practice: logging, traceback, subprocess, unittest.mock, copy.
"""

import copy
import logging
import subprocess
import sys
import traceback
from unittest.mock import AsyncMock
import asyncio


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger("essential_modules_demo")


def demo_logging_and_traceback() -> None:
    try:
        _ = 10 / 0
    except ZeroDivisionError:
        tb_str = traceback.format_exc()
        logger.error("Handled expected math error safely (trace lines=%d)", len(tb_str.splitlines()))


def demo_deepcopy_safety() -> None:
    original = [{"role": "user", "meta": {"tokens": 5}}]
    cloned = copy.deepcopy(original)
    cloned[0]["meta"]["tokens"] = 999
    print(f"Original untouched: {original} | Cloned modified: {cloned}")


def demo_safe_subprocess() -> None:
    # Safe list-form subprocess (never shell=True with user input)
    proc = subprocess.run(
        [sys.executable, "-c", "print('hello from isolated python child')"],
        capture_output=True,
        text=True,
        timeout=5,
        check=True,
    )
    print("Subprocess stdout:", proc.stdout.strip())


async def demo_mocking() -> None:
    fake_provider = AsyncMock(return_value={"content": "Mocked offline response"})
    res = await fake_provider(model="gpt-4o")
    print("AsyncMock output:", res, "| Call count:", fake_provider.await_count)


if __name__ == "__main__":
    demo_logging_and_traceback()
    demo_deepcopy_safety()
    demo_safe_subprocess()
    asyncio.run(demo_mocking())
```
