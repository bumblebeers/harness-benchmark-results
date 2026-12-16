# Continual Learning Bench (`database_exploration`) — DeepSeek-V4.1-Flash Results

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb`
- **Task & Schedule:** `database_exploration` · `default` (`schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget per question, 60s per-turn timeout)
- **Model:** `deepseek-flash` (DeepSeek-V4.1-Flash via `https://api.deepseek.com/v1`)
- **Runs:** 1 continual 40-episode rollout + 40-instance stateless baseline per system (2026-12-14)
- **Adapter / Config Transparency Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md)

---

## Headline Comparison (Same Model: `deepseek-flash`)

| System | Continual Score (`0–1`) | Stateless Baseline | Continual Gain | Accuracy (Pre → Post) | Avg Queries (Pre → Post) | Timeouts | Continual LLM Calls | Prompt Cache Hit Rate | Continual Compute (CL-Bench USD)* |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|
| **`iter_harness`** (`patham9/iter` `master` @ `be36ea45`) | **`0.6317`** (`25.27/40`) | `0.1950` (`50.0%` acc) | **`+0.4367`** (`+17.47`) | **`82.5%`** (`90.0% → 75.0%`) | **`3.52`** (`3.65 → 3.40`) | `0` | `189` | N/A *(not logged by `tui.py`)* | `$1.36`* (`4.27M` tok) |
| **`icl`** (CL-Bench built-in bare ICL) | `0.5217` (`20.87/40`) | `0.1267` (`45.0%` acc) | `+0.3950` (`+15.80`) | `65.0%` (`75.0% → 55.0%`) | `3.92` (`4.65 → 3.20`) | `0` | `197` | **`98.8%`** (`7.53M / 7.62M`) | **`$0.18`** (`7.71M` tok) |
| **`omega_harness`** (`BGI-Foundry/Omega` @ `33eac21f`) | **`0.3283`** (`13.13/40`) | `0.1983` (`52.5%` acc) | **`+0.1300`** (`+5.20`) | **`50.0%`** (`55.0% → 45.0%`) | **`6.80`** (`6.60 → 7.00`) | `5` | `452` | **`5.9%`** (`0.32M / 5.47M`) | `$1.82` (`5.70M` tok) |

*\*Cost note: CL-Bench's `litellm` pricer priced `deepseek/deepseek-flash` natively for all three systems. Because `patham9/iter`'s `tui.py` logs total prompt/completion tokens without separating `cached_input_tokens`, CL-Bench priced all `4.18M` `iter_harness` input tokens as uncached — making `$1.36` an upper bound (actual cached spend is substantially lower). By contrast, `Omega`'s `5.9%` cache hit rate is measured directly from DeepSeek's API `cached_tokens` telemetry.*

---

## Key Trace Findings

### 1. `BGI-Foundry/Omega` — Architecture Actively Hurts Continual Learning & Cost
- **Worse accuracy with memory than without:** Continual accuracy (`50.0%`, `20/40`) was *lower* than Omega's own stateless baseline (`52.5%`, `21/40`), and average queries **increased** after the mid-run migration (`6.60 → 7.00`).
- **Stateless parity proves the harness is the bottleneck:** Omega (`0.1983`) and Iter (`0.1950`) scored nearly identically on the 40-instance stateless baseline, isolating the `0.303` score gap entirely to Omega's continual loop and memory architecture.
- **Excessive tool churn, almost no memory writes:** Across 40 episodes (`452` LLM calls, `568` tool executions), Omega ran **`170` `query`**, `34` `pin`, `16` `episodes`, `10` `shell`, `3` `metta`, and **only `2` `remember`** calls — never writing another ChromaDB memory after Question 3 (including after the mid-run schema migration). One of its 2 stored ChromaDB memories recorded a *wrong* Q1 conclusion (`Answer to Q1: 0` vs. ground truth `58`).
- **Prompt cache destruction:** Mutating the system prompt every turn (`HISTORY` + `TIME` in `loop.metta`) dropped cache hits from `98.8%` (`icl`) to `5.9%` (`omega`), inflating cost **10.3×** (`$1.82` vs. `$0.18`) on fewer total tokens (`5.70M` vs. `7.71M`), while also suffering `5` step timeouts (`55s`).

### 2. `patham9/iter` (`master`) — Minimalist Pinned-File Memory Worked Well on This Model Tier
- **Strong continual transfer:** `iter_harness` (`master`, without Omega/PeTTa/ChromaDB extensions) beat bare `icl` by **`+11.0 pp`** (`0.6317` vs. `0.5217`) and `Omega` by **`+30.3 pp`**, maintaining `75.0%` post-migration accuracy (`3.40` avg queries) with `0` timeouts and `0` schema repairs.
- **How it worked:** Across all 40 episodes (`189` LLM calls, `191` tool calls), Iter ran only **`9` `shell` calls** purely to maintain a single concise, curated schema note (`./memory/schema_bench_io.txt`, `1,679` chars — staying under its `3,000`-char pinned context budget). This mirrors Hatchery's finding that pinned curated notes/wikis provide strong gains on smaller/mid-tier models (where raw ICL degrades across long/migrating trajectories).

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts** (load directly in CL-Bench viewer):
  - [`viewer_artifacts/icl_viewer.json.gz`](viewer_artifacts/icl_viewer.json.gz)
  - [`viewer_artifacts/iter_harness_viewer.json.gz`](viewer_artifacts/iter_harness_viewer.json.gz)
  - [`viewer_artifacts/omega_harness_viewer.json.gz`](viewer_artifacts/omega_harness_viewer.json.gz)
- **Full Per-Step Traces & Raw Harness Artifacts** (`run_0000.json`, `baseline.json`, and `artifacts/run_0000/artifacts.json` containing Iter's `experience.json` + `./memory/schema_bench_io.txt` + `stdout_log`, and Omega's `history.metta` + `chromadb_dump.json` + `omega_log`):
  - [`traces.tar.gz`](traces.tar.gz) *(unpack with `tar -xzf traces.tar.gz` → `traces/{icl,iter_harness,omega_harness}/`)*
