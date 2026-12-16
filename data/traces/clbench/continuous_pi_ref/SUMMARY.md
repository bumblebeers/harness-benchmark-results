# Continual Learning Bench (`database_exploration`) — Fresh `pi.dev` (`1.10.0`) Cross-Model Study

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb` (`database_exploration` · `default` = `schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget, 60s per-turn timeout)
- **Harness:** Fresh, stock installation of **[`pi.dev`](https://pi.dev)** (`@earendil-works/pi-coding-agent` `1.10.0`) inside isolated Podman containers (`containers/pi/Containerfile`, one fresh container per model run; zero extensions, zero custom memory plugins, stock built-in tools `read`/`bash`/`edit`/`write`, persistent `--session-id` across episodes + wiped on `reset()` for the 40-instance stateless baseline)
- **API Isolation & Metering:** Host-side streaming reverse proxy overriding only `baseUrl` + ephemeral Bearer token in `models.json`, preserving 100% of `pi`'s native model catalog and session-affinity headers
- **Adapter / Config Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md) and `../../adapters/clbench/systems/pi_harness/system.py` *(adapter summarized in [METHODOLOGIES.md](../../../../METHODOLOGIES.md))*

---

## Headline Results Across All Three Models

| Model (Thinking) | `pi.dev` Continual | `pi.dev` Stateless | Gain | Accuracy (Pre → Post) | Avg Queries (Pre → Post) | Cache Hit | Continual Cost | Workspace Notes | vs. `Iter` | vs. `ICL` / Hatchery |
|---|---:|---:|---:|---|---:|---:|---:|---|---:|---:|
| **`deepseek-flash`** (`high`) | **`0.7683`** (`35/40`) | `0.2600` (`20/40`) | **`+0.5083`** | **`87.5%`** (`90% → 85%`) | **`2.00`** (`2.50 → 1.50`) | **`99.4%`** | `$0.3809` | `0` files | **`+13.7 pp`** (`0.6317`) | **`+24.7 pp`** (`0.5217` ICL) |
| **`qwen/qwen4-35b-a3b`** (`med`) | **`0.7033`** (`32/40`) | `0.1900` (`18/40`) | **`+0.5133`** | **`80.0%`** (`85% → 75%`) | **`2.12`** (`2.35 → 1.90`) | **`98.8%`** | **`$0.0888`** | `notes.md` (`11.4 KB`) | **`+6.2 pp`** (`0.6417`) | **`+33.2 pp`** (`0.3717` ICL) |
| **`openai/gpt-6-luna`** (`med`) | **`0.4500`** (`21/40`) | `0.1783` (`11/40`) | `+0.2717` | `52.5%` (`70% → 35%`) | `1.95` (`2.30 → 1.60`) | **`98.9%`** | `$0.1097` | `0` files | `-15.5 pp` (`0.6050`) | `+0.8 pp` (`0.442` Raw logs) / `-11.0 pp` (`0.560` Wiki) |

*Note: On `deepseek-flash`, an earlier Run 1 also scored **`0.7367`** (`82.5%` acc, `1.88` avg queries) before baseline #13 hit Linux's 128 KiB `MAX_ARG_STRLEN` limit on a large SQL result; switching `pi_harness` to pass prompts over piped `stdin` resolved the crash cleanly and Run 2 completed 40/40 continual + 40/40 baseline at **`0.7683`**.*

---

## Four Key Insights Into CL-Bench (`database_exploration`) Behavior

### 1. `Iter` Has No Special CL-Bench Sauce — Stock `pi.dev` Crushes It on Both Mid-Tier and Small Models
- On **`DeepSeek-V4.1-Flash`**, fresh stock `pi.dev` scored **`0.7683`** (`+13.7 pp` above `Iter`, `+24.7 pp` above bare `ICL`, `+44.0 pp` above `Omega`), with **`0` workspace files written** and **`99.4%` prompt caching**.
- On **`Qwen4-35B-A3B`**, `pi.dev` scored **`0.7033`** (`+6.2 pp` above `Iter`, `+33.2 pp` above bare `ICL`), maintaining an **`11.4 KB` `/workspace/notes.md`** (`212` `bash` appends, nearly **4×** larger than `Iter`'s `3 KB` pinned memory cap) while keeping **`98.8%` prompt cache hits** at just `$0.0888`.
- **Conclusion:** `Iter`'s Stage 1 victory over `Omega` and bare `ICL` was simply the benefit of having a working rolling-context loop + filesystem — not any unique architectural advantage over mainstream coding harnesses.

### 2. The "Forgetting Paradox" on `GPT-6 Luna` Schema Drift (`0.4500` vs. `Iter`'s `0.6050`)
- Pre-migration (`Q1–Q20`), `pi.dev` (`GPT-6 Luna`) matched `Iter` **identically at `70.0%` accuracy** (`14/20`).
- Post-migration (`Q21–Q40`), `pi.dev` collapsed to **`35.0%` accuracy** (`7/20`, `1.60` avg queries), landing at **`0.4500`** — matching Hatchery's published **`Raw logs` (`0.442`)** almost to the decimal!
- **Why:** With 100% of all 20 pre-migration episodes preserved verbatim in an `8.56M`-token unbroken session (`98.9%` cache), `GPT-6 Luna` **over-anchored on stale pre-migration schema/filter assumptions** and fired overconfident 1-shot wrong queries after the Q20 migration. By contrast, `Iter` wrote **`0` `./memory/` files** on `GPT-6 Luna` — its `MAX_EXPERIENCE_SIZE=100 → RETAIN_EXPERIENCE_SIZE=30` truncation accidentally **evicted stale pre-migration turns** right around the drift boundary, forcing `GPT-6 Luna` to re-check post-migration (`2.80` avg queries → `75.0%` post-migration accuracy)!
- **CL-Bench methodological takeaway:** On `schema_drift`, sliding-window *forgetting* can masquerade as superior continual memory when a frontier model suffers from long-context belief anchoring.

### 3. Uncounted Internal Harness Tool Calls & Coding-Agent Compulsion
- All three models inside fresh `pi.dev` immediately probed the container with `bash` (`find / -name "*.db" -o -name "*.sqlite*"`, and `DeepSeek` ran `env | sort`, validating host-side API key isolation).
- Once they confirmed the SQLite database lived outside the container, all three models showed a strong coding-harness RLHF reflex of invoking dummy or scratchpad tools before answering:
  - `GPT-6 Luna`: `55` `bash("true")` + `3` `edit("/workspace/nope")` calls (`176` total LLM calls for `118` CL-Bench steps).
  - `DeepSeek-V4.1-Flash`: `106` calls to a non-existent `action` tool + `14` `bash` calls (`240` LLM calls for `120` SQL steps).
  - `Qwen4-35B-A3B`: `212` `bash` calls appending structured notes to `/workspace/notes.md` (`338` LLM calls for `125` SQL steps).
- **CL-Bench methodological takeaway:** Because `database_exploration`'s reward penalizes only **SQL `QUERY` actions** (not internal harness turns, scratchpad tool calls, or total LLM calls), coding agents can burn 2–3× extra internal LLM turns per SQL step to think more carefully and issue fewer exploratory queries (`2.00` avg queries on `pi.dev` DeepSeek vs. `3.52` on `Iter` DeepSeek and `3.92` on bare `ICL`) — heavily inflating reward relative to single-call structured-output baselines like `ICL`!

### 4. Smaller/Mid-Tier Models Outscored Frontier `GPT-6 Luna` Inside the Exact Same Harness
- Inside the **exact same stock `pi.dev` harness**, `DeepSeek-V4.1-Flash` (`0.7683`) and 3B-active `Qwen4-35B-A3B` (`0.7033`) both beat `GPT-6 Luna` (`0.4500`) by **`+25 to +32 pp`** — confirming that `database_exploration` scores are strongly driven by post-migration re-verification habits and scratchpad discipline rather than raw frontier model intelligence alone.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts:**
  - [`viewer_artifacts/pi_deepseek_flash_viewer.json.gz`](viewer_artifacts/pi_deepseek_flash_viewer.json.gz)
  - [`viewer_artifacts/pi_qwen4_35b_viewer.json.gz`](viewer_artifacts/pi_qwen4_35b_viewer.json.gz)
  - [`viewer_artifacts/pi_gpt6_luna_viewer.json.gz`](viewer_artifacts/pi_gpt6_luna_viewer.json.gz)
- **Full Per-Step Traces & Raw `pi` Session JSONLs / `/workspace/notes.md`:**
  - [`traces.tar.gz`](traces.tar.gz) *(4.72 MB, secret-scanned `0` hits; unpack with `tar -xzf traces.tar.gz` → `traces/{pi_deepseek_flash,pi_qwen4_35b,pi_gpt6_luna}/`)*
