# Continual Learning Bench (`database_exploration`) — `Iter` on `openai/gpt-6.1-sol`

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb` (`database_exploration` · `default` = `schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget, 60s per-turn timeout)
- **Harness & Model:** `patham9/iter` (`master` @ `be36ea45`) on `openai/gpt-6.1-sol` via OpenRouter (`reasoning.effort = "medium"`, `max_tokens = 16000`, `--max-workers 1`, `3.2s` pacing)
- **Goal:** Test whether a stronger frontier OpenAI model (`GPT-6.1 Sol`) uses `Iter`'s `./memory/` harness or ignores it just like `GPT-6 Luna`.

---

## Result & Harness-Usage Audit

| Metric | `Iter` (`openai/gpt-6.1-sol`) | `Iter` (`openai/gpt-6-luna`) | `Iter` (`deepseek-flash`) | `Iter` (`qwen4-35b-a3b`) |
|---|---:|---:|---:|---:|
| **Continual Score (`0–1`)** | **`0.7167`** (`28.67/40`) | `0.6050` (`24.20/40`) | `0.6317` (`25.27/40`) | `0.6417` (`25.67/40`) |
| **Stateless Baseline** | **`0.3700`** (`21/40` = `52.5%`) | `0.1600` (`27.5%`) | `0.1950` (`50.0%`) | `0.1483` (`37.5%`) |
| **Continual Gain** | **`+0.3467`** (`+13.87`) | `+0.4450` (`+17.80`) | `+0.4367` (`+17.47`) | `+0.4933` (`+19.73`) |
| **Accuracy (Pre → Post)** | **`82.5%`** (`85.0% → 80.0%`) | `72.5%` (`70.0% → 75.0%`) | `82.5%` (`90.0% → 75.0%`) | `77.5%` (`85.0% → 70.0%`) |
| **Avg Queries (Pre → Post)** | **`2.00`** (`2.20 → 1.80`) | `2.67` (`2.55 → 2.80`) | `3.52` (`3.65 → 3.40`) | `2.88` (`3.50 → 2.25`) |
| **Prompt Cache Hit Rate** | **`88.9%`** (`1.60M / 1.80M`) | `89.0%` (`2.15M / 2.42M`) | N/A | `73.2%` (`2.36M / 3.23M`) |
| **Continual LLM Calls** | `123` (`0` repairs, `0` timeouts) | `148` (`0` / `0`) | `189` (`0` / `0`) | `160` (`0` / `0`) |
| **Continual Cost (OpenRouter USD)** | **`$0.7370`** (`$1.7242` w/ base) | `$0.0664` | `$1.36`* | `$0.0730` |
| **`./memory/` Files Written** | **`0`** | **`0`** | **`1`** (`1.7 KB`) | **`1`** (`2.1 KB`) |
| **`shell` / `python` Calls** | **`0` / `0`** | **`0` / `0`** | **`9` / `0`** | **`5` / `1`** |

---

## Key Finding: Confirmed — Frontier OpenAI Models Ignore `Iter`'s Memory Harness Completely

- **`GPT-6.1 Sol` acted identically to `GPT-6 Luna`:** Across all 40 episodes (`123` LLM calls, `0` repairs, `0` timeouts), `GPT-6.1 Sol` wrote **`0` files to `./memory/`**, ran **`0` `shell` calls**, and ran **`0` `python` calls** (the only non-`send` tool calls in `stdout_log` were `3` `nop` calls).
- **100% sliding-window ICL:** Just like `GPT-6 Luna`, `GPT-6.1 Sol` treated `Iter` strictly as a cached rolling-window chat wrapper (`MAX_EXPERIENCE_SIZE=100 → RETAIN=30`), using its own stronger SQL/reasoning ability to achieve `82.5%` accuracy (`2.00` avg queries, `0.7167`) while keeping total spend down to `$1.72` (`$0.74` continual + `$0.99` stateless baseline).
- **Clean split by model tier:** Both frontier OpenAI models (`GPT-6 Luna`, `GPT-6.1 Sol`) completely ignored `./memory/` (`0` files), whereas both mid-tier/small open-weight models (`DeepSeek-V4.1-Flash`, `Qwen4-35B-A3B`) actively curated a single schema note inside `./memory/`.
- **Cross-harness perspective:** Even on `openai/gpt-6.1-sol`, `Iter` (`0.7167`, `$0.737`) still scored **`-5.2 pp` below stock `pi.dev` on `DeepSeek-V4.1-Flash` (`0.7683`, `$0.381`)** at roughly double the cost.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifact:** [`viewer_artifacts/iter_harness_gpt61_sol_viewer.json.gz`](viewer_artifacts/iter_harness_gpt61_sol_viewer.json.gz)
- **Full Per-Step Traces & Raw Harness Artifacts:** [`traces.tar.gz`](traces.tar.gz) *(0.53 MB, secret-scanned `0` hits; unpack with `tar -xzf traces.tar.gz` → `traces/iter_harness/`)*
