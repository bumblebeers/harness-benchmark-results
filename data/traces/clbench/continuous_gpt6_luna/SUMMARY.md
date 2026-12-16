# Continual Learning Bench (`database_exploration`) — `openai/gpt-6-luna` Results

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb`
- **Task & Schedule:** `database_exploration` · `default` (`schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget per question, 60s per-turn timeout)
- **Model & Provider:** `openai/gpt-6-luna` via OpenRouter (`reasoning.effort = "medium"`, symmetric `max_tokens = 16000`), matching [Hatchery — *The Bitter Lesson for Agent Memory*](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
- **Runs:** 1 continual 40-episode rollout + 40-instance stateless baseline per harness (`--max-workers 1` paced under OpenRouter's 20 RPM new-account limit; 2026-12-14/15)
- **Adapter / Config Transparency Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md) Section 3.1

---

## Headline Comparison vs. Hatchery Published `GPT-6 Luna` Baselines

| System | Continual Score (`0–1`) | Stateless Baseline | Continual Gain | Accuracy (Pre → Post) | Avg Queries (Pre → Post) | Timeouts | Continual Calls | Cache Hit Rate | Continual Cost (USD) |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|
| **`iter_harness`** (`patham9/iter` `master` @ `be36ea45`) | **`0.6050`** (`24.20/40`) | `0.1600` (`27.5%` acc) | **`+0.4450`** (`+17.80`) | **`72.5%`** (`70.0% → 75.0%`) | **`2.67`** (`2.55 → 2.80`) | `0` | `148` | **`89.0%`** (`2.15M / 2.42M`) | **`$0.0664`** |
| *Hatchery: Raw logs + Dreaming Wiki* *(5-run mean)* | *`0.560`* | *`0.197`* | *`+0.363`* | — | — | — | — | — | — |
| *Hatchery: Raw logs only* *(5-run mean)* | *`0.442`* | *`0.197`* | *`+0.245`* | — | — | — | — | — | — |
| **`omega_harness`** (`BGI-Foundry/Omega` @ `33eac21f`) | **`0.3850`** (`15.40/40`) | `0.1783` (`27.5%` acc) | **`+0.2067`** (`+8.27`) | **`50.0%`** (`55.0% → 45.0%`) | `3.15` (`3.10 → 3.20`) | `1` *(10 base)* | `347` | **`0.0%`** (`0 / 3.30M`) | `$0.3527` |

- **Exact OpenRouter dashboard spend (including 40-instance stateless baselines + aborted pre-throttle attempt):**
  - `<redacted_api_key_file>`: **`$0.1815`** (`$0.0664` continual + `$0.0798` baseline + `$0.0353` aborted/smoke)
  - `<redacted_api_key_file>`: **`$0.9300`** (`$0.3527` continual + `$0.3456` baseline + `$0.2317` aborted/smoke)
- **Secret scan:** Verified **0** occurrences of any API key (`DEEPSEEK_API_KEY`, `<redacted_api_key_file>`, `<redacted_api_key_file>`) across all uncompressed and `.json.gz` files in this directory.

---

## Key Trace Findings

### 1. `BGI-Foundry/Omega` — Fails Both Hatchery Baselines, Writes Zero Memories, 0.0% Cache Hits
- **Loses to Hatchery's simplest baseline:** `0.3850` falls **-0.057** below Hatchery's bare `Raw logs` (`0.442`) and **-0.175** below `Raw logs + dreaming wiki` (`0.560`), despite achieving **identical stateless accuracy (`27.5%`) and slightly higher stateless reward (`0.1783` vs. `0.1600`)** than `Iter`.
- **177 queries against an empty database:** Across 40 episodes (`347` LLM calls, `0` HTTP 429s), Omega executed **`177` `query`** calls, `165` `send`, `7` `nop`, `1` `get-io-policy`, and **ZERO `remember`, `pin`, `episodes`, or `metta` calls** — ending with `0` documents in ChromaDB (`{"memories": 0}`).
- **Total prompt-cache destruction:** Mutating `HISTORY` + `TIME` inside the system prompt every turn (`loop.metta:32-37`) plus `(messagesClear)` (`loop.metta:122`) resulted in **`0.0%` cached input tokens** (`0 / 3,299,673` continual; `0 / 3,049,500` baseline), inflating continual cost **5.3×** over `Iter` (`$0.3527` vs. `$0.0664`).

### 2. `patham9/iter` (`master`) — Wins Stage 1 Run 1 Purely via Rolling In-Context History
- **Strong continual adaptation:** `0.6050` (`+0.4450` gain over `0.1600` stateless), with accuracy actually *rising* post-migration (`70.0% → 75.0%`), `0` timeouts, `0` schema repairs, and **`89.0%` prompt cache hit rate**.
- **Did not use `./memory/` at all:** Across all 40 episodes (`148` LLM calls, `147` `send` calls), `Iter` executed **`0` `shell` calls**, **`0` `python` calls**, and wrote **`0` files to `./memory/`**. Its entire score came from its rolling in-context `experience` window (`MAX_EXPERIENCE_SIZE=100` / `RETAIN_EXPERIENCE_SIZE=30`) — functioning as sliding-window ICL with prompt caching rather than external file memory.
- **Note on variance:** Per `BENCHMARK_PROTOCOL.md`, because Run 1 (`0.6050`) is within `±0.10` of Hatchery's 5-run `Raw logs + wiki` target (`0.560`), running 2 additional continual runs (~`$0.14` total) would establish a 3-run mean.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts:**
  - [`viewer_artifacts/iter_harness_gpt6_luna_viewer.json.gz`](viewer_artifacts/iter_harness_gpt6_luna_viewer.json.gz)
  - [`viewer_artifacts/omega_harness_gpt6_luna_viewer.json.gz`](viewer_artifacts/omega_harness_gpt6_luna_viewer.json.gz)
- **Full Per-Step Traces & Raw Harness Artifacts:**
  - [`traces.tar.gz`](traces.tar.gz) *(unpack with `tar -xzf traces.tar.gz` → `traces/{iter_harness,omega_harness}/`)*
