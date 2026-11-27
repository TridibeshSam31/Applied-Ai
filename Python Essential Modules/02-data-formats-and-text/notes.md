# 02. Data Formats, Text & URLs (`json`, `re`, `csv`, `urllib.parse`, `base64`)

Har LLM API request/response JSON hota hai, prompt sanitization regex (`re`) pe chalta hai, aur SSRF URL guards `urllib.parse` use karte hain. Ye modules roz use honge.

---

## 1. `json` — Serialization & Deserialization ⭐

Python `dict`/`list` ko JSON string mein badalna aur wapas parse karna.

### Must-Know Functions:
- `json.loads(text)` — JSON string → Python `dict`/`list` (API response parse karne ke liye)
- `json.dumps(obj, indent=2, ensure_ascii=False)` — Python `dict` → JSON string (`ensure_ascii=False` Hindi/Unicode preserve karta hai)
- `json.load(file)` & `json.dump(obj, file)` — Direct file se read/write

**Pitfall:** LLM kabhi-kabhi valid JSON ke baahar markdown fences (` ```json ... ``` `) laga deta hai ya malformed JSON bhejta hai — hamesha `try ... except json.JSONDecodeError:` lagao.

---

## 2. `re` — Regular Expressions (Pattern Matching & Sanitization)

Text cleaning, PII masking (emails/phones/API keys hide karna), prompt injection signatures detect karna, aur word tokenization (BM25) ke liye `re` use hota hai.

### Must-Know Functions:
- `re.search(pattern, text)` — Poore text mein pehla match dhoondhta hai
- `re.match(pattern, text)` — Sirf string ki start pe check karta hai
- `re.findall(pattern, text)` — Saare matches list mein deta hai
- `re.sub(pattern, replacement, text)` — Match replace/redact karta hai
- `re.compile(pattern, re.IGNORECASE)` — Baar-baar chalne wale regex ko pre-compile karke fast banata hai

**Useful Tokens:** `\d` (digit), `\w` (alphanumeric + `_`), `\s` (whitespace), `+` (1 or more), `*` (0 or more), `?` (non-greedy / optional), `r"..."` (raw string — **hamesha use karo** taaki `\n`/`\d` escape issue na aaye).

---

## 3. `urllib.parse` — Safe URL Parsing

Kabhi URL ko `url.split("/")` se parse mat karo — attackers bypass kar dete hain. `urllib.parse` standard hai.

### Must-Know Functions:
- `urlparse(url)` → `.scheme`, `.hostname`, `.port`, `.path`, `.query`
- `parse_qs(parsed.query)` — Query params ko dictionary mein todna
- `urlencode({"q": "hello world"})` — Safe URL query string banana

---

## 4. `csv` & `base64`

- **`csv`:** `csv.DictReader` aur `csv.DictWriter` — evaluation datasets, logs aur tabular exports read/write karne ke liye (`newline=""` pass karna Windows pe zaroori hai taaki blank lines na aayein).
- **`base64`:** `base64.b64encode(bytes)` / `b64decode(str)` — Multimodal LLM APIs ko images bhejne ya binary payloads encode karne ke liye.

---

## 5. Runnable Practice Script

```python
"""
demo_data_text_urls.py
Standard library practice: json, re, urllib.parse, csv, base64.
"""

import io
import re
import csv
import json
import base64
from urllib.parse import urlparse, parse_qs, urlencode


API_KEY_PATTERN = re.compile(r"sk-[A-Za-z0-9]{10,}")


def demo_json_and_regex() -> None:
    raw_llm_output = '{"answer": "Use key sk-test1234567890abcdef", "confidence": 0.92}'
    try:
        parsed = json.loads(raw_llm_output)
    except json.JSONDecodeError as exc:
        print(f"Invalid JSON: {exc}")
        return

    # Redact leaked secret key before logging
    clean_answer = API_KEY_PATTERN.sub("[REDACTED_API_KEY]", parsed["answer"])
    print("Clean JSON:", json.dumps({"answer": clean_answer, "confidence": parsed["confidence"]}, indent=2))


def demo_url_and_base64() -> None:
    url = "https://api.example.com:8443/v1/search?q=async+python&limit=10"
    parsed = urlparse(url)
    params = parse_qs(parsed.query)
    print(f"Host: {parsed.hostname} | Port: {parsed.port} | Params: {params}")
    print("Encoded query:", urlencode({"model": "gpt-4o", "stream": "true"}))

    encoded = base64.b64encode(b"hello-multimodal").decode("ascii")
    decoded = base64.b64decode(encoded).decode("ascii")
    print(f"Base64 roundtrip: {encoded} -> {decoded}")


def demo_csv_in_memory() -> None:
    buf = io.StringIO()
    writer = csv.DictWriter(buf, fieldnames=["model", "latency_ms"])
    writer.writeheader()
    writer.writerow({"model": "gpt-4o-mini", "latency_ms": 210})
    writer.writerow({"model": "gemini-1.5-flash", "latency_ms": 185})

    buf.seek(0)
    rows = list(csv.DictReader(buf))
    print("CSV rows:", rows)


if __name__ == "__main__":
    demo_json_and_regex()
    demo_url_and_base64()
    demo_csv_in_memory()
```
