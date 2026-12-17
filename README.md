# Persistent Append-Only Key-Value Store

A Redis-inspired, crash-recoverable command-line key-value database built in **Python 3.10+** using a **custom hash table index** (no built-in `dict` / map types), an immediate **append-only log (`data.db`)** with full startup replay, transactions, TTL expiration, and automated testing/CI.



---

## Key Features & Architecture

* **Custom In-Memory Index:** Implements key storage using a custom hash table rather than Python's built-in dictionary, enforcing last-write-wins semantics across updates.
* **Append-Only Persistence & Recovery:** Writes mutations immediately to `data.db` as an append-only log and replays the log on startup to rebuild database state across process restarts.
* **Read-Your-Writes Transactions:** Supports `BEGIN`, `COMMIT`, and `ABORT` blocks with isolated uncommitted reads and rollback on abort.
* **Lazy TTL Expiration:** Tracks key lifetimes (`EXPIRE` / `TTL`) with lazy expiration checks upon access.
* **Rich Command Set (22 Commands):** Covers strings, batch operations, lexicographical range queries, counters, hashes, lists, and database resets.
* **Modular Layout & Quality Gates:** Structured with a `src/` package layout and verified via `pytest` unit tests, `ruff` linting/formatting, and GitHub Actions CI.

### Evaluation Result
* Scored **99.50% (99.5/100)** on the automated Gradebot black-box test suite (**100%** across all 17 functional, persistence, test, and CI rubric checks).

---

## Supported Commands

| Category | Commands |
| :--- | :--- |
| **Core Strings & Keys** | `SET`, `GET`, `DEL`, `EXISTS`, `MSET`, `MGET`, `INCR`, `DECR` |
| **Expiration & Range** | `EXPIRE`, `TTL`, `RANGE` |
| **Transactions** | `BEGIN`, `COMMIT`, `ABORT` |
| **Hashes** | `HSET`, `HGET`, `HGETALL` |
| **Lists** | `LPUSH`, `RPUSH`, `LRANGE`, `LPOP` |
| **Admin** | `FLUSHDB` |

---

## Project Layout

* `main.py` — CLI entry point and command loop
* `src/` — Modular storage engine, custom index, command handlers, and persistence logic
* `data.db` — Append-only persistence log created/replayed at runtime
* `tests/` — `pytest` unit test suite *(confirm folder name if organized differently)*

---

## Getting Started

### Prerequisites
* Python 3.10+
* `pytest` (for running the test suite)
* `ruff` (optional, for linting and formatting checks)

### Run the Database
```bash
git clone [https://github.com/sabaloberoi9/CSCE-4350-project.git](https://github.com/sabaloberoi9/CSCE-4350-project.git)
cd CSCE-4350-project
python main.py
```

### Run Tests & Linting
```bash
# Run the test suite
pytest -v

# Check lint & formatting (if installed)
ruff check .
ruff format --check .
```

---

## Next Steps / Potential Extensions

* Add log compaction/snapshotting to bound `data.db` growth under heavy overwrite workloads.
* Document time/space complexity benchmarks across larger key counts and range queries.
