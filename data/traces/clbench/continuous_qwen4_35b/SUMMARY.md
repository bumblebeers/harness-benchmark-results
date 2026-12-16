# Continual Learning Bench (`database_exploration`) — `qwen/qwen4-35b-a3b` Results

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb`
- **Task & Schedule:** `database_exploration` · `default` (`schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget per question, 60s per-turn timeout)
- **Model & Provider:** `qwen/qwen4-35b-a3b` (35B MoE, 3B active parameters, 1M native context) via OpenRouter (`reasoning.effort = "medium"`, `max_tokens = 16000` for `iter_harness`; `provider_mode = "litellm_chat"`, `max_tokens = 500000` for `icl` to preserve full chat history without server-side `previous_response_id` state loss)
- **Runs:** 1 continual 40-episode rollout + 40-instance stateless baseline per system (`--max-workers 1`, 2026-12-15; `Omega` skipped by user decision)
- **Adapter / Config Transparency Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md)

---

## Headline Comparison (Same Small Model: `qwen/qwen4-35b-a3b`)

| System | Continual Score (`0–1`) | Stateless Baseline | Continual Gain | Accuracy (Pre → Post) | Avg Queries (Pre → Post) | Timeouts | Continual Calls | Prompt Cache Hit Rate | Continual Cost (OpenRouter USD) |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|
| **`iter_harness`** (`patham9/iter` `master` @ `be36ea45`) | **`0.6417`** (`25.67/40`) | `0.1483` (`37.5%` acc, `15/40`) | **`+0.4933`** (`+19.73`) | **`77.5%`** (`85.0% → 70.0%`) | **`2.88`** (`3.50 → 2.25`) | `0` | `160` | **`73.2%`** (`2.36M / 3.23M`) | **`$0.0730`** |
| **`icl`** (CL-Bench built-in bare ICL, `litellm_chat`) | **`0.3717`** (`14.87/40`) | `0.0767` (`32.5%` acc, `13/40`) | `+0.2950` (`+11.80`) | `47.5%` (`55.0% → 40.0%`) | `3.62` (`4.30 → 2.95`) | `0` | `185` | **`94.6%`** (`7.65M / 8.09M`) | `$0.0735` |

- **Total OpenRouter spend across both runs (continual + 40-instance stateless baselines):**
  - `iter_harness`: **`$0.1645`** (`$0.0730` continual + `$0.0915` baseline)
  - `icl`: **`$0.2125`** (`$0.0735` continual + `$0.1390` baseline)
- **Secret scan:** Verified **0** occurrences of any API key across all uncompressed, `.json.gz`, and `.tar.gz` artifacts in this directory.

---

## Key Trace Findings

### 1. Small-Model Memory Leverage: `Iter`'s Pinned File Beats Bare `icl` by `+27.0 pp`
- **Strongest relative memory gain across all three tested model tiers:** On `Qwen4-35B-A3B` (only 3B active parameters), bare full-context `icl` (`0` context truncations, `94.6%` cache hit, `8.09M` input tokens) degraded sharply across 40 episodes and the mid-run schema migration (`0.3717`, `47.5%` accuracy, `55.0% → 40.0%`).
- **`Iter` actively curated and updated `./memory/bench_db_schema.txt`:** Across all 40 episodes (`160` LLM calls, `0` timeouts, `0` schema repairs), `Iter` executed just **`5` `shell` calls** and **`1` `python` call** to:
  1. Write a structured `1,414`-character schema cheat sheet after Question 1 (`items_g1..g3`, `fdbk_g1..g3`, timestamp units, dataset-to-category mapping, and grader semantics), and
  2. Append a post-migration update (`2,085` chars total, staying comfortably within Iter's `3,000`-char pinned context budget) documenting the `attrs_g3 → product_attributes_g3` rename and price-in-cents (`prc_usd = prc/100`) discovery.
- **Better score at lower token count and equal cost:** `Iter` achieved **`0.6417`** (`+0.2700` over `icl`), cutting average queries from `3.50 → 2.25` post-migration while consuming **2.5× fewer input tokens** (`3.23M` vs. `8.09M`) at slightly lower exact OpenRouter cost (`$0.0730` vs. `$0.0735`).

### 2. Three-Model Scaling Pattern (Empirical Bitter Lesson Curve)
Comparing `Iter` against raw-context baselines across all three model sizes tested on `database_exploration`:
- **Frontier (`openai/gpt-6-luna`):** `Iter` = `0.6050` with **`0` `./memory/` files** (pure sliding-window ICL; Hatchery `Raw logs + wiki` = `0.560`, `Raw logs` = `0.442`).
- **Mid-tier (`deepseek-flash`):** `Iter` = `0.6317` (`1` `./memory/` file) vs. `icl` = `0.5217` (**`+11.0 pp`**).
- **Small MoE (`qwen/qwen4-35b-a3b`):** `Iter` = **`0.6417`** (`1` `./memory/` file, updated post-migration) vs. `icl` = **`0.3717`** (**`+27.0 pp`**).

As model scale drops, raw in-context history becomes harder for the model to attend over cleanly across schema drift, while a concise pinned markdown/text schema note (`./memory/`) gives progressively larger leverage.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts:**
  - [`viewer_artifacts/iter_harness_qwen4_35b_viewer.json.gz`](viewer_artifacts/iter_harness_qwen4_35b_viewer.json.gz)
  - [`viewer_artifacts/icl_qwen4_35b_viewer.json.gz`](viewer_artifacts/icl_qwen4_35b_viewer.json.gz)
- **Full Per-Step Traces & Raw Harness Artifacts:**
  - [`traces.tar.gz`](traces.tar.gz) *(unpack with `tar -xzf traces.tar.gz` → `traces/{iter_harness,icl}/`)*
