# 01. Files, Paths & Operating System (`os`, `sys`, `pathlib`, `shutil`, `tempfile`)

Python mein jab bhi tujhe files read/write karni ho, environment variables (`OPENAI_API_KEY`) read karne ho, folders traverse karne ho, ya CLI scripts banani ho — toh ye 5 built-in modules har jagah use hote hain.

---

## 1. `pathlib` — Modern File & Folder Paths ⭐

Pehle log `os.path.join()` use karte the, ab modern Python mein **`pathlib.Path`** standard hai. Windows (`\`) aur Linux/Mac (`/`) paths ko ye automatically handle karta hai.

### Must-Know `Path` Methods:
- `Path.cwd()` — Current working directory
- `Path(__file__).resolve().parent` — Current script ka folder
- `p / "sub" / "file.txt"` — `/` operator se path join karna
- `p.exists()`, `p.is_file()`, `p.is_dir()` — Check karna
- `p.mkdir(parents=True, exist_ok=True)` — Nested folders safely banana
- `p.read_text(encoding="utf-8")` & `p.write_text(..., encoding="utf-8")` — Quick file read/write
- `p.glob("*.md")` & `p.rglob("*.py")` — Files search karna (`rglob` = recursive)
- `p.name`, `p.stem` (without extension), `p.suffix` (`.py`, `.md`)

**Pitfall:** Windows pe UTF-8 emojis/Hindi text padhte waqt hamesha `encoding="utf-8"` pass karo, warna `UnicodeDecodeError` aa sakta hai.

---

## 2. `os` — Environment Variables & OS Interactions

### Must-Know `os` Functions:
- `os.getenv("OPENAI_API_KEY", "default")` — Environment variable safely read karna (missing ho toh crash nahi karta, `None` ya default deta hai)
- `os.environ["PORT"]` — Strict read (missing ho toh `KeyError`)
- `os.makedirs("data/logs", exist_ok=True)` — Directory creation
- `os.listdir(path)` / `os.walk(path)` — Directory tree walk karna
- `os.path.getsize(path)` — File size in bytes

**AI Backend Connection:** API keys kabhi code mein hardcode nahi karte — hamesha `.env` + `os.getenv()` (ya `pydantic-settings`) se load karte hain.

---

## 3. `sys` — Python Interpreter, Args & Streams

### Must-Know `sys` Features:
- `sys.argv` — Command-line arguments list (`sys.argv[0]` script name hota hai)
- `sys.stdin`, `sys.stdout`, `sys.stderr` — Standard input/output/error streams
- `sys.exit(1)` — Non-zero exit code ke saath script band karna (CI/CD pipelines isse failure detect karti hain)
- `sys.version` & `sys.executable` — Kaunsa Python interpreter chal raha hai (venv debugging ke liye gold)
- `sys.path` — Python modules kahan se import karta hai

**MCP Connection:** MCP `stdio` transport mein JSON-RPC wire messages `sys.stdout` pe jaate hain, isliye saare debug logs `file=sys.stderr` pe bhejna mandatory hota hai!

---

## 4. `shutil` & `tempfile` — File Operations & Safe Temp Sandboxes

- `shutil.copy2(src, dst)` — File copy with metadata
- `shutil.rmtree(folder)` — Poora folder delete karna (**careful!**)
- `shutil.which("git")` — Check karna ki CLI tool PATH mein installed hai ya nahi
- `tempfile.TemporaryDirectory()` — Temporary folder banata hai aur `with` block khatam hote hi automatically clean kar deta hai (**pytest & sandboxed runs ke liye best**).

---

## 5. Runnable Practice Script

```python
"""
demo_files_paths_os.py
Standard library practice: pathlib, os, sys, shutil, tempfile.
"""

import os
import sys
import shutil
import tempfile
from pathlib import Path


def inspect_runtime() -> None:
    print(f"Python executable : {sys.executable}")
    print(f"Python version    : {sys.version.split()[0]}")
    print(f"Current workdir   : {Path.cwd()}")
    print(f"API Key (safe get): {os.getenv('DEMO_API_KEY', 'NOT_SET')}")
    print("Debug log sent cleanly to stderr", file=sys.stderr)


def practice_pathlib_and_tempdir() -> None:
    # Automatically cleans up directory when exiting the 'with' block
    with tempfile.TemporaryDirectory(prefix="applied_ai_") as tmp:
        root = Path(tmp)
        docs_dir = root / "docs"
        docs_dir.mkdir(parents=True, exist_ok=True)

        sample_file = docs_dir / "notes.md"
        sample_file.write_text("# Sample Note\nHello Python!", encoding="utf-8")

        backup_file = docs_dir / "notes_backup.md"
        shutil.copy2(sample_file, backup_file)

        md_files = sorted(p.name for p in root.rglob("*.md"))
        print(f"Temp sandbox path : {root}")
        print(f"Discovered .md    : {md_files}")
        print(f"Stem / Suffix     : {sample_file.stem} / {sample_file.suffix}")
        print(f"File content size : {os.path.getsize(sample_file)} bytes")


if __name__ == "__main__":
    inspect_runtime()
    practice_pathlib_and_tempdir()
```
