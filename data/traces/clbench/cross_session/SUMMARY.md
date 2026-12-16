# Continual Learning Bench (`database_exploration`) — True Cross-Session Transfer (`single_conversation=False`)

- **Benchmark:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench) @ `5f8c50eb` (`database_exploration` · `default` = `schema_drift`: 20 pre-migration + 20 post-migration SQL episodes, 15-query budget, 60s per-turn timeout)
- **Protocol:** **True per-episode session wipes** (`single_conversation=False`), matching Hatchery's `Cross-session transfer` (`sessions`) methodology and CL-Bench's `ClaudeCodeSystem`/`CodexSystem` `single_conversation=False` mode:
  - **`Iter` (`patham9/iter` `master` @ `be36ea45`):** After every completed episode (`observation_marks_instance_complete`), the bridge stops `iter.py`, archives and deletes `experience.json`, and boots a fresh `iter.py` process for the next question — leaving **only `./memory/`** (auto-injected inline up to `3,000` chars) and `./skills/` on disk.
  - **`pi.dev` (`@earendil-works/pi-coding-agent@1.10.0`, stock):** Rotates `--session-id` to a new UUID after every completed episode, leaving **only `/workspace`** on disk (no built-in auto-injected memory).
- **Models tested (all 3 tiers):** `DeepSeek-V4.1-Flash` (direct DeepSeek API), `Qwen4-35B-A3B` (`qwen/qwen4-35b-a3b`, OpenRouter `medium` effort), and `GPT-6.1 Sol` (`openai/gpt-6.1-sol`, OpenRouter `medium` effort).
- **Verified session resets:** `40/40` independent sessions confirmed per continual run across all 6 traces.

---

## Headline Comparison — True Cross-Session vs. Continuous-Session & Hatchery

| Model | Harness / System | Mode | Continual Score | Pre → Post Reward | Accuracy *(Pre → Post)* | Avg Queries *(Pre → Post)* | Memory / Workspace Files | Edits *(Pre / Post Drift)* | Cache Hit | Continual Cost *(Total w/ Base)* |
|---|---|---|---:|---:|---|---:|---|---:|---:|---:|
| **`DeepSeek-V4.1-Flash`** | **`Iter`** | **Cross-session** | **`0.3800`** *(−25.2 pp vs cont.)* | `0.590 → 0.170` | `52.5%` (`75 → 30%`) | `4.97` (`3.25 → 6.70`) | `1` (`schema.txt`, `1.9 KB`) | `1` / **`0`** | `88.2%` | `$0.3350` (`$1.1627`) |
| **`DeepSeek-V4.1-Flash`** | **`pi.dev`** | **Cross-session** | **`0.4500`** *(−31.8 pp vs cont.)* | `0.493 → 0.407` | **`70.0%`** (`75 → 65%`) | `5.88` (`5.85 → 5.90`) | `1` (`schema_notes.txt`, `0.9 KB`) | `5` / **`3`** | `93.0%` | `$0.2457` (`$0.5051`) |
| *`DeepSeek-V4.1-Flash`* | *`Iter` / `pi.dev` (ref)* | *Continuous* | *`0.6317` / `0.7683`* | — | *`82.5%` / `87.5%`* | *`3.52` / `2.00`* | *`1` (`1.7 KB`) / `0`* | — | *N/A / `99.4%`* | *`$1.36`\* / `$0.3809`* |
| **`Qwen4-35B-A3B`** | **`Iter`** | **Cross-session** | **`0.4233`** *(−21.8 pp vs cont.)* | `0.493 → 0.353` | `60.0%` (`65 → 55%`) | `3.73` (`3.30 → 4.15`) | `1` (`db_schema.md`, `2.3 KB`) | `3` / **`0`** | `52.6%` | `$0.0604` (`$0.1871`) |
| **`Qwen4-35B-A3B`** | **`pi.dev`** | **Cross-session** | **`0.5433`** *(−16.0 pp vs cont.)* | `0.547 → 0.540` | **`72.5%`** (`75 → 70%`) | `4.30` (`4.35 → 4.25`) | `1` (`schema_notes.md`, **`17.6 KB`**) | `42` / **`31`** | `80.1%` | `$0.1207` (`$0.2694`) |
| *`Qwen4-35B-A3B`* | *`Iter` / `pi.dev` (ref)* | *Continuous* | *`0.6417` / `0.7033`* | — | *`77.5%` / `80.0%`* | *`2.88` / `2.12`* | *`1` (`2.1 KB`) / `1` (`11.4 KB`)* | — | *`73.2%` / `98.8%`* | *`$0.0730` / `$0.0888`* |
| **`GPT-6.1 Sol`** | **`Iter`** | **Cross-session** | **`0.6250`** *(−9.2 pp vs cont.)* | `0.740 → 0.510` | `75.0%` (`85 → 65%`) | `2.48` (`1.95 → 3.00`) | `1` (`schema.txt`, `1.2 KB`) | `2` / **`0`** | `62.2%` | `$0.5211` (`$1.5314`) |
| **`GPT-6.1 Sol`** | **`pi.dev`** *(0 files/tools = true stateless)* | **Cross-session** | **`0.5383`** | `0.623 → 0.453` | `75.0%` (`85 → 65%`) | `4.40` (`4.25 → 4.55`) | **`0`** (`0` tools called) | `0` / `0` | `73.1%` | `$0.7858` (`$1.7131`) |
| **`GPT-6.1 Sol`** | **Hatchery `Raw logs`** *(5-run mean)* | **Cross-session** | **`0.676`** | — | — | — | Immutable SQLite/FTS5 logs | — | — | — |
| **`GPT-6.1 Sol`** | **Hatchery `Raw logs + Wiki`** *(5-run mean)* | **Cross-session** | **`0.715`** | — | — | — | Raw logs + dreaming wiki | — | — | — |
| *`GPT-6.1 Sol`* | *`Iter` (ref)* | *Continuous* | *`0.7167`* | — | *`82.5%` (`85 → 80%`)* | *`2.00` (`2.20 → 1.80`)* | *`0` (`0` shell/python)* | — | *`88.9%`* | *`$0.7370` (`$1.7242`)* |

---

## Four Key Findings

### 1. Removing Continuous-Context Carryover Drops `Iter` by `-9` to `-25 pp` — and `Iter` Loses to Both Stock `pi.dev` and Hatchery
- Once `experience.json` is actually wiped between episodes (so Stage 1 genuinely tests cross-session transfer rather than sliding-window ICL):
  - On **`DeepSeek-V4.1-Flash`**, `Iter` collapses from `0.6317` → **`0.3800`** (`-25.2 pp`) and trails stock `pi.dev` (`0.4500`) by **`-7.0 pp`** (with `10` per-turn timeouts vs. `0` for `pi.dev`).
  - On **`Qwen4-35B-A3B`**, `Iter` drops from `0.6417` → **`0.4233`** (`-21.8 pp`) and trails stock `pi.dev` (`0.5433`) by **`-12.0 pp`**.
  - On **`GPT-6.1 Sol`**, `Iter` drops from `0.7167` → **`0.6250`** (`-9.2 pp`), falling **`-5.1 pp` behind Hatchery `Raw logs` (`0.676`)** and **`-9.0 pp` behind Hatchery `Logs + Wiki` (`0.715`)** on the exact same model and cross-session protocol.

### 2. Across All Three Models, `Iter` NEVER Updated `./memory/` After the Q20 Schema Migration (`0` Post-Drift Edits)
- Forcing session resets finally convinced `GPT-6.1 Sol` to write `./memory/schema.txt` (`1,194 B`, 2 edits at Q1 & Q12), lifting pre-migration reward from `0.623` (stateless) to `0.740`.
- **However, on all three models (`DSv4.1`, `Qwen4-35B`, `GPT-6.1 Sol`), `Iter` made exactly `0` edits to `./memory/` after Q20 (`schema_drift`)!**
  - `Iter` kept auto-injecting its frozen pre-migration cheat sheet (missing `prc_v2`, referencing the old `attrs_g3` instead of `product_attributes_g3`) into every single post-migration session's system prompt.
  - On `DeepSeek-V4.1-Flash`, that stale pinned note actively poisoned post-migration reasoning (`0.590 → 0.170`, `30%` accuracy).
  - By contrast, `Qwen4-35B` inside stock `pi.dev` maintained an unconstrained **`17.6 KB` `/workspace/schema_notes.md`** (`42` pre-drift + **`31` post-drift edits**, explicitly logging `prc_v2` and `product_attributes_g3`), holding rock-steady across the migration (`0.5467 → 0.5400`, `75% → 70%` accuracy).

### 3. Why `Iter` Beat `pi.dev` on `GPT-6.1 Sol` (`0.6250` vs. `0.5383`): Zero Tool Calls on `pi.dev`
- On `GPT-6.1 Sol`, stock `pi.dev` made **`0` tool calls** and wrote **`0` files** across all 40 episodes — effectively acting as a **pure stateless run** — yet still achieved the **exact same `75.0%` accuracy (`30/40`: `17/20` pre, `13/20` post)** as `Iter`!
- `Iter`'s `+0.0867` edge over `pi.dev` on `GPT-6.1 Sol` came entirely from auto-injecting its pre-migration `1.2 KB` `./memory/schema.txt` (cutting queries from `4.40` to `2.48`/question with **`0.0 pp` accuracy improvement**).

### 4. Upstream CL-Bench Bug Discovered: `baseline` Evaluates Q21–Q40 Against the Wrong (Pre-Migration) Database
- Comparing `xsess_pi_gpt61_sol`'s continual run (which had `0` files, `0` tools, and fresh sessions — making it **strictly stateless**) against CL-Bench's own `baseline.json` revealed an unexpected `+0.175` discrepancy (`0.5383` vs. `0.3633`), concentrated entirely in Q21–Q40 (`0.4533` / `13/20` vs. `0.1300` / `4/20`).
- **Verified root cause in upstream `pgasawa/continual-learning-bench` (`5f8c50eb`):**
  - `src/runs/baseline.py:58` invokes `task.reset_baseline_instance(instance_index)`.
  - `src/interface.py:480-484` calls `build_canonical_run_state()` (opening pre-migration `products.db` with `_current_question_idx = 0`, `_drift_applied = False`) and slices `self.instances` to `[self.instances[instance_index]]` — **never calling `_swap_to_drifted_db()` when `instance_index >= 20`** (`src/tasks/database_exploration/task.py:819-825`).
  - Verified directly in `xsess_pi_gpt61_sol/baseline.json` (e.g., Q25 `id=101`): `items_g2` lacks `prc_v2` and returns pre-migration average `$52.94`, which CL-Bench grades `INCORRECT` against the post-migration ground truth `101.8`.
- **Impact across all 6 baselines (and previously published `schema_drift` baselines):**
  - All 6 CL-Bench baselines suffered identical post-migration collapse (`20–25%` accuracy on Q21–Q40 across every model: `0.2033` Iter DS, `0.2267` pi DS, `0.1883` Iter Qwen, `0.1700` pi Qwen, `0.3533` Iter Sol, `0.3633` pi Sol).
  - `xsess_pi_gpt61_sol`'s zero-tool continual run therefore provides the **true, bug-free stateless baseline for `GPT-6.1 Sol`: `0.5383`** (`75.0%` acc) — meaning true cross-session `Iter` (`0.6250`) only gained **`+0.0867`** over true stateless, while Hatchery's `Raw logs` (`0.676`, `+0.138`) and `Logs + Wiki` (`0.715`, `+0.177`) delivered **1.6×–2.0× larger real transfer**.

---

## Publishable Trace Files

- **CL-Bench Viewer Artifacts (`viewer_artifacts/`):**
  - [`xsess_iter_deepseek_flash_viewer.json.gz`](viewer_artifacts/xsess_iter_deepseek_flash_viewer.json.gz)
  - [`xsess_pi_deepseek_flash_viewer.json.gz`](viewer_artifacts/xsess_pi_deepseek_flash_viewer.json.gz)
  - [`xsess_iter_qwen4_35b_viewer.json.gz`](viewer_artifacts/xsess_iter_qwen4_35b_viewer.json.gz)
  - [`xsess_pi_qwen4_35b_viewer.json.gz`](viewer_artifacts/xsess_pi_qwen4_35b_viewer.json.gz)
  - [`xsess_iter_gpt61_sol_viewer.json.gz`](viewer_artifacts/xsess_iter_gpt61_sol_viewer.json.gz)
  - [`xsess_pi_gpt61_sol_viewer.json.gz`](viewer_artifacts/xsess_pi_gpt61_sol_viewer.json.gz)
- **Full Per-Step Traces, All 40 Archived Session Logs & Memory Snapshots:**
  - [`traces.tar.gz`](traces.tar.gz) *(8.47 MB, secret-scanned `0` hits across all 30 files; unpack with `tar -xzf traces.tar.gz` → `traces/xsess_*/`)*
