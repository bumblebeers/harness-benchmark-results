# Continual Learning Bench (`database_exploration`) — `patham9/iter` (`omega` Branch Extensions) on `Qwen4-35B-A3B`

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb` (`database_exploration` · `default` = `schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget, 60s per-turn timeout)
- **Harness:** `patham9/iter` `master @ be36ea45` overlaid with `origin/omega @ 44418bf0` `tools/` and `transformations/` (equivalent to `./get_omega_extensions.sh`) inside `localhost/harness-iter-omega:latest` (layered on `localhost/harness-omega:latest` with PeTTa + SWI-Prolog + ChromaDB `1.5.9`).
  - Personal deployment `scp`/`ssh` uploaders (`z_dashboard_*.py`) and online `websearch.py` disabled via `Iter`'s native `_`-prefix convention; isolated per-run `$HOME` (`~/iter`, `~/PeTTa/chroma_db`, `~/PeTTa/repos/mettaclaw/memory`, `~/iter/metta/space.metta`); OpenRouter `/api/v1/embeddings` (`openai/text-embedding-3-large`) routed and metered via host proxy; content-addressed static tool-metadata cache applied to ephemeral `iter.py` copy (identical to DolphinBench shim — cuts 21-tool reload overhead from `~10s/step` → `~1.3s/step` with zero logic change).
- **Model:** `qwen/qwen4-35b-a3b` via OpenRouter (`reasoning.effort = "medium"`, `max_tokens = 16000`).

---

## Controlled Ablation on Identical Model (`qwen/qwen4-35b-a3b`)

| Mode | Harness | Continual Score | Pre → Post Reward | Accuracy *(Pre → Post)* | Avg Queries *(Pre → Post)* | Continual Calls *(Emb)* | Cache Hit | Continual Cost *(Total w/ Base)* | Memory / Cognitive Tool Usage |
|---|---|---:|---:|---|---:|---:|---:|---:|---|
| **Continuous** | **`pi.dev`** (`1.10.0`, 4 tools) | **`0.7033`** | — | **`80.0%`** (`85 → 75%`) | **`2.12`** (`2.35 → 1.90`) | `338` (`0`) | `98.8%` | `$0.0888` (`$0.2968`) | `11.4 KB` `/workspace/notes.md` (`212` `bash`) |
| **Continuous** | **`Iter` (`master`, 4 tools)** | **`0.6417`** | — | **`77.5%`** (`85 → 70%`) | `2.88` (`3.50 → 2.25`) | `160` (`0`) | `73.2%` | `$0.0730` (`$0.1645`) | `2.1 KB` `./memory/bench_db_schema.txt` (`5` `shell`, `1` `python`) |
| **Continuous** | **`Iter` (`omega`, 21 tools + 6 xforms)** | **`0.5367`** *(`-10.5 pp` vs `master`)* | `0.610 → 0.463` | `65.0%` (`75 → 55%`) | `2.92` (`3.40 → 2.45`) | `169` (`0`) | `86.1%` | `$0.0521` (`$0.1862`) | **`0` `./memory/` files, `0` ChromaDB writes, `0` Omega tool calls** (`9` `shell` only; `515 KB` `history` + `34 KB` `transcript` never queried) |
| **Cross-Session** | **`pi.dev`** (`1.10.0`, 4 tools) | **`0.5433`** | `0.547 → 0.540` | **`72.5%`** (`75 → 70%`) | `4.30` (`4.35 → 4.25`) | `520` (`0`) | `80.1%` | `$0.1207` (`$0.2694`) | **`17.6 KB` `/workspace/schema_notes.md`** (`42` pre + **`31` post-drift edits**) |
| **Cross-Session** | **`Iter` (`master`, 4 tools)** | **`0.4233`** | `0.493 → 0.353` | `60.0%` (`65 → 55%`) | **`3.73`** (`3.30 → 4.15`) | `267` (`0`) | `52.6%` | `$0.0604` (`$0.1871`) | `2.3 KB` `./memory/db_schema.md` (`3` pre + `0` post-drift edits) |
| **Cross-Session** | **`Iter` (`omega`, 21 tools + 6 xforms)** | **`0.3150`** *(`-10.8 pp` vs `master`, `-22.8 pp` vs `pi.dev`)* | `0.323 → 0.307` | `57.5%` (`65 → 50%`) | **`6.62`** (`7.05 → 6.20`) | `419` (`23` = `$0.000085`) | `73.3%` | `$0.0910` (`$0.2183`) | `33` `search_transcript`, `19` `chroma_query`, `8` `remember` (**`4` stored, `4` failed `provenance_type`**), `3` `start_new_task`, `1` `pin`, **`0` `support`/`contradict`/`memory_update`/`metta`/`formalize_metta`/`episodes`**, **`0` `./memory/` schema files** |

*(CL-Bench's stock baseline runner reported `0.1983` / `0.1917` on the two `iter-omega` runs due to the upstream `schema_drift` baseline bug documented in [`../../../../data/traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md`](../../../../data/traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md).)*

---

## Why Adding Omega's Cognitive Stack Hurt `Iter` by `-10.5` to `-10.8 pp` in Both Modes

1. **In Cross-Session Mode (`0.3150` vs. `master` `0.4233` vs. `pi.dev` `0.5433`), `Qwen4-35B` Actively Tried to Use Omega's Stack — and It Actively Backfired:**
   - Facing 21 cognitive tools (`remember`, `chroma_query`, `memory_update`, `support`, `contradict`, `formalize_metta`, `metta`, `episodes`, `search_transcript`, `start_new_task`, `pin`, etc.), `Qwen4-35B` **stopped curating a `./memory/` schema file altogether** (writing only `memory/tasks/current_tasks.txt` via `start_new_task`).
   - Instead, it made **`52` retrieval calls** (`33` `search_transcript` over `66.6 KB` `transcript.txt` + `19` `chroma_query`) and `8` `remember` calls (`23` OpenRouter `text-embedding-3-large` calls total, costing `$0.000085`).
   - **Tool-schema friction killed half of its ChromaDB writes (`4/8` failed):** `iter.py:230` forces every function parameter (including `provenance_type="observed"`) into OpenAI `"required"` fields while sending only the 1-line `DESCRIPTION` (omitting the docstring enum `{'observed', 'inferred', 'model_estimated'}`). `Qwen4-35B` guessed blindly and failed 4 of 8 writes — including its **only post-migration write attempt** (Q28, `provenance_type="task"` → `ERROR`), leaving all 4 stored ChromaDB memories frozen on Q7/Q10/Q12/Q19 pre-migration facts.
   - **Zero symbolic/NAL adoption:** Across `396` LLM turns, `support`, `contradict`, `memory_update`, `formalize_metta`, `metta`, and `episodes` were called **`0` times** (`space.metta` stayed empty).
   - **Net effect:** Nearly **2× more exploratory SQL queries (`6.62` vs. `3.73`/question)**, **1.5× more LLM calls (`396` vs. `267`)**, and **1.5× higher cost (`$0.0910` vs. `$0.0604`)** for **`-10.8 pp` lower score** than plain `Iter` `master` (and **`-22.8 pp`** below stock `pi.dev`).
2. **In Continuous Mode (`0.5367` vs. `master` `0.6417`), Tool-Schema Bloat Alone Degraded Performance by `-10.5 pp`:**
   - With `21` tool schemas + `6` transformation descriptions injected on every turn, `Qwen4-35B` wrote **`0` `./memory/` files** and **`0` ChromaDB memories** (making `0` Omega tool calls across `169` turns), dropping accuracy from `77.5% → 65.0%` (`0.6417 → 0.5367`).
3. **Textbook Bitter Lesson Ablation:** Holding the model (`Qwen4-35B-A3B`), benchmark, and base loop (`iter.py`) 100% constant, adding Omega's specialized cognitive memory/reasoning scaffolding reduced performance cleanly in both regimes: `pi.dev (4 tools) > Iter master (4 tools) > Iter omega (21 tools + 6 transformations)`.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts:**
  - [`viewer_artifacts/iter_omega_qwen4_35b_cont_viewer.json.gz`](viewer_artifacts/iter_omega_qwen4_35b_cont_viewer.json.gz) *(1.80 MB)*
  - [`viewer_artifacts/iter_omega_qwen4_35b_xsess_viewer.json.gz`](viewer_artifacts/iter_omega_qwen4_35b_xsess_viewer.json.gz) *(10.70 MB)*
- **Full Per-Step Traces, ChromaDB Dumps, `transcript.txt`, `history_12_2026.metta` & `space.metta`:**
  - [`traces.tar.gz`](traces.tar.gz) *(19.26 MB, secret-scanned `0` hits; unpack with `tar -xzf traces.tar.gz` → `traces/iter_omega_qwen4_35b_{cont,xsess}/`)*
