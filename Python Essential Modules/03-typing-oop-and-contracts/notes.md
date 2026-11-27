# 03. Typing, OOP & Contracts (`typing`, `dataclasses`, `enum`, `abc`)

Modern Python backend code (especially FastAPI + Pydantic + LLM Providers) clean **types**, **data containers**, aur **interfaces** par chalta hai. Ye 4 modules code ko bug-free aur interview-ready banate hain.

---

## 1. `typing` — Type Hints & Generic Safety ⭐

Python dynamically typed hai, par production code mein type hints lagane se IDE autocomplete deta hai aur bugs pehle pakde jaate hain.

### Must-Know `typing` Constructs:
- `Optional[str]` (ya Python 3.10+ mein `str | None`) — Value `str` ya `None` ho sakti hai
- `List[str]`, `Dict[str, Any]`, `Tuple[int, str]`, `Set[str]` (Python 3.9+ mein built-in `list[str]`, `dict[str, int]` bhi chalta hai)
- `Literal["system", "user", "assistant"]` — Sirf allowed exact values
- `Callable[[int], str]` — Function ko argument ki tarah pass karna
- `Awaitable[T]` & `AsyncGenerator[Chunk, None]` — Async functions & streaming return types
- `TypeVar("T")` — Generic wrappers (jaise retry function jo kisi bhi return type pe chale)

---

## 2. `dataclasses` — Boilerplate-Free Data Containers

Har chhoti class ke liye `__init__`, `__repr__`, `__eq__` haath se likhne ke bajaye `@dataclass` lagao.

- `@dataclass(frozen=True)` — Immutable object (values accidentally change nahi ho sakti, hashable bhi ban jaata hai)
- `field(default_factory=list)` — **CRITICAL RULE:** Mutable defaults (list/dict) kabhi directly `= []` mat likho, hamesha `field(default_factory=list)` use karo!

*(Difference: Internal lightweight objects ke liye `dataclass` fast hai; API validation / JSON parsing boundaries ke liye `Pydantic BaseModel` use hota hai.)*

---

## 3. `enum` — Fixed Constants Without Magic Strings

Magic strings (`"pending"`, `"pnding"` typo) bugs laate hain. `Enum` (especially `StrEnum` Python 3.11+ mein) fixed choices enforce karta hai.

- `class Status(StrEnum):` → Strings ki tarah JSON/logs mein directly serialize ho jaata hai!

---

## 4. `abc` — Abstract Base Classes (Interfaces) ⭐

`BaseProvider` (OpenAI, Gemini, Mock sab ek hi contract follow karein) isi se banta hai.

- `class BaseProvider(ABC):`
- `@abstractmethod` lagane se agar koi subclass method implement karna bhool jaye, toh Python object banate hi `TypeError` throw kar dega!

---

## 5. Runnable Practice Script

```python
"""
demo_typing_oop_contracts.py
Standard library practice: typing, dataclasses, enum, abc.
"""

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import StrEnum
from typing import Dict, List, Literal, Optional


class ProviderName(StrEnum):
    OPENAI = "openai"
    GEMINI = "gemini"
    MOCK = "mock"


@dataclass(frozen=True)
class ModelUsage:
    prompt_tokens: int
    completion_tokens: int
    tags: List[str] = field(default_factory=list)

    @property
    def total_tokens(self) -> int:
        return self.prompt_tokens + self.completion_tokens


class BaseLLMClient(ABC):
    @abstractmethod
    def generate(self, prompt: str, role: Literal["user", "system"] = "user") -> str:
        """Every provider adapter must implement generate()."""


class MockLLMClient(BaseLLMClient):
    def __init__(self, provider: ProviderName = ProviderName.MOCK) -> None:
        self.provider = provider

    def generate(self, prompt: str, role: Literal["user", "system"] = "user") -> str:
        return f"[{self.provider.value}:{role}] Echo -> {prompt}"


def run_demo(client: BaseLLMClient, extra_note: Optional[str] = None) -> Dict[str, object]:
    reply = client.generate("Explain ABC in Python")
    usage = ModelUsage(prompt_tokens=12, completion_tokens=20, tags=["demo"])
    return {"reply": reply, "total_tokens": usage.total_tokens, "note": extra_note}


if __name__ == "__main__":
    output = run_demo(MockLLMClient())
    print(output)
```
