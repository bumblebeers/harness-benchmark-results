# Benchmark Results

A visual walkthrough of every experiment we ran—from short-horizon SQL memory and controlled ablations to 500K-token long-horizon recall, 63-task CLI coding, and the architectural diagnostics behind the scores. For experimental setup and caveats, see [`METHODOLOGIES.md`](METHODOLOGIES.md).

---

## 1. Continual Learning Bench — Continuous Sessions (Stage 1A)

Forty sequential SQL questions over a database that undergoes a schema migration halfway through. In this first pass, each harness kept its conversation history alive across episodes.

![Stage 1A: Continual Learning Bench Continuous-Session Runs](data/charts/01_clbench_continuous.png)

*Caption: Mean episode scores (0–1, colored bars) alongside CL-Bench's stateless baseline (gray bars) across frontier (`GPT-6 Luna`), mid-tier (`DeepSeek-V4.1-Flash`), and small (`Qwen4-35B-A3B`) models.*

- **`Omega` failed immediately:** Scored `0.385` on `GPT-6 Luna` (below Hatchery's bare logs at `0.442`) and `0.328` on `DeepSeek` (worse accuracy than its own stateless baseline), while firing 170–177 memory queries against an almost-empty database at 5–10× the cost.
- **`Iter` looked strong on paper—mostly without using memory:** On `GPT-6 Luna` (`0.605`) and a follow-up on `GPT-6.1 Sol` (`0.717`), `Iter` wrote **zero memory files** and made zero shell/Python calls. Both frontier models treated `Iter` purely as a rolling chat window.
- **Stock `pi.dev` beat `Iter` on mid-tier and small models:** Fresh stock `pi.dev` outscored `Iter` on both `DeepSeek` (`0.768` vs. `0.632`) and `Qwen4-35B` (`0.703` vs. `0.642`). On `GPT-6 Luna`, `pi.dev` kept all 40 episodes in one unbroken session (growing to ~95K tokens, or 8.56M cumulative input tokens across 176 turns), anchoring the model on stale pre-migration rules (`0.450`, matching Hatchery's raw logs at `0.442`). By contrast, `Iter`'s sliding window evicted older turns right around the migration, accidentally working around the drift.

*Traces:* [`continuous_gpt6_luna`](data/traces/clbench/continuous_gpt6_luna/SUMMARY.md) · [`continuous_gpt61_sol`](data/traces/clbench/continuous_gpt61_sol/SUMMARY.md) · [`continuous_deepseek_flash`](data/traces/clbench/continuous_deepseek_flash/SUMMARY.md) · [`continuous_qwen4_35b`](data/traces/clbench/continuous_qwen4_35b/SUMMARY.md) · [`continuous_pi_ref`](data/traces/clbench/continuous_pi_ref/SUMMARY.md)

---

## 2. Continual Learning Bench — True Cross-Session Transfer (Stage 1B)

Because Hatchery wipes conversation history after every episode, we re-ran `Iter` and stock `pi.dev` with strict per-episode session resets (`40/40` independent sessions verified), forcing all knowledge transfer through files on disk.

![Stage 1B: True Cross-Session Transfer](data/charts/02_clbench_cross_session.png)

*Caption: Left — dropping continuous conversation history (hatched bars) to true per-episode resets (solid bars). Right — pre-migration (Q1–Q20) vs. post-migration (Q21–Q40) scores and how often each harness updated its notes after the schema changed.*

- **Removing continuous chat dropped `Iter` by 9 to 25 points across every model:** `DeepSeek` fell to `0.380`, `Qwen4-35B` to `0.423`, and `GPT-6.1 Sol` to `0.625`—losing to stock `pi.dev` on `DeepSeek` (`0.450`) and `Qwen4-35B` (`0.543`), and trailing both Hatchery `Raw logs` (`0.676`) and `Logs + Wiki` (`0.715`) on `GPT-6.1 Sol`.
- **`Iter` never updated its notes after the schema migration (0 post-drift edits across all 3 models):** Every fresh post-migration session automatically injected stale pre-migration notes into the prompt, dragging down accuracy (most severely on `DeepSeek`, dropping from `0.590` to `0.170`). By contrast, `Qwen4-35B` in stock `pi.dev` actively edited a `17.6 KB` workspace file (`31` post-drift edits) and held steady (`0.547 → 0.540`).
- **Upstream baseline bug caught:** On `GPT-6.1 Sol`, `pi.dev` called zero tools and wrote zero files—acting as a strictly stateless run—yet scored `0.538` while CL-Bench's built-in baseline reported only `0.363`, exposing an [upstream bug](data/traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md) where CL-Bench evaluates post-drift baseline questions against the old database.

*Traces:* [`cross_session`](data/traces/clbench/cross_session/SUMMARY.md)

---

## 3. Controlled Ablation — Adding Omega's Cognitive Stack to `Iter`

To test whether Omega's specialized memory and symbolic reasoning stack helps when paired with a clean, cache-friendly loop, we overlaid `Iter`'s official `omega` branch (21 cognitive tools + 6 transformations) onto `Iter` `master` and ran `Qwen4-35B-A3B` in both modes.

![Controlled Ablation: Iter master vs. Iter + Omega Extensions](data/charts/03_clbench_iter_omega_ablation.png)

*Caption: Left — holding the model, benchmark, and base loop constant, adding cognitive scaffolding consistently lowered scores (`pi.dev` > `Iter master` > `Iter + Omega`). Right — breakdown of Omega tool usage across 40 cross-session episodes.*

- **Roughly −11 points in both regimes:** Adding Omega's extensions dropped `Iter` from `0.642 → 0.537` (`-10.5 pp`) in continuous mode and `0.423 → 0.315` (`-10.8 pp`) in cross-session mode.
- **Tool-schema bloat hurt even when unused:** In continuous mode, `Qwen4-35B` made zero Omega tool calls and wrote zero notes—the extra tool definitions alone degraded accuracy from `77.5%` to `65.0%`.
- **In cross-session mode, the cognitive tools backfired:** The model abandoned simple schema notes in favor of 52 retrieval calls (`33` transcript searches + `19` vector queries), never once used the symbolic/NAL reasoning tools (`0` calls), and failed half (`4/8`) of its `remember` writes—including its only post-migration write—due to strict parameter-validation friction.

*Traces:* [`iter_omega_ablation`](data/traces/clbench/iter_omega_ablation/SUMMARY.md)

---

## 4. DolphinBench — Long-Horizon Memory (`Morgan` Persona)

Three thousand four hundred chronological messages (~500K tokens of simulated life history) ingested into persistent memory, frozen read-only, and tested with 200 fresh-conversation app-action tasks on `GPT-5.6 Luna` (`high` effort).

![Stage 2: DolphinBench Morgan Accuracy & Ingestion Cost Trajectory](data/charts/04_dolphinbench_morgan.png)

*Caption: Left — official Morgan action-test accuracy across harnesses and memory systems vs. `patham9/iter`. Right — cumulative ingestion spend across the 3,400-message history compared against the \$45 protocol cap.*

- **`Omega` couldn't finish within budget:** With `0.0%` prompt caching and `76%` of turns looping until the step cap (`184` memory reads vs. `2` writes), spend hit `$0.016/message`—projecting **`$54` for ingestion alone** (over the `$45` hard cap and 4.3× Hermes Built-in). Stopped cleanly at `83 / 3,400` (`$1.13` spent).
- **`Iter` finished cheaply—but scored `14.5%` (`29/200`):** Prompt caching worked well (`83.5%` hit rate, `$9.91` ingestion vs. Hermes Built-in's `$12.61`), yet accuracy landed **51 points behind Hermes Built-in (`65.5%`)** and **63.5 points behind Hermes + Mem0 (`78.0%`)**.
- **Why `Iter` collapsed at 500K tokens:** Under its stock 3,000-character inline memory ceiling, `Iter` compressed 2 MB of history into 252 tiny snippets totaling just `58.9 KB`—keeping only 13 recent August notes inline and rotating 239 older notes into hidden overflow files. Roughly 97% of factual detail vanished, and even across the 114 tests where `Iter` ran 960 shell greps over overflow notes, it passed only `19.3%` (`22/114`).

*Traces:* [`dolphinbench`](data/traces/dolphinbench/SUMMARY.md)

---

## 5. Terminal-Bench 4 — Real-World CLI Coding

All 63 CPU tasks from Terminal-Bench 4 (`DeepSeek-V4.1-Flash` for both harnesses, plus `Qwen4-35B-A3B` for `Iter`)—the exact benchmark where Freehand showed structured harnesses provide their biggest boost on mid-tier models.

![Stage 3: Terminal-Bench 4 Pass Rates & Outcome Audit](data/charts/05_terminal_bench_4.png)

*Caption: Left — strict 63-task pass rates vs. published baselines (dots show Freehand's 5 individual rounds). Right — task-by-task stop reasons and stock 5-second command timeout counts.*

- **`Omega` solved `0 / 63` tasks (`0.0%`):** Across 55 non-exception tasks, `52` exhausted Omega's 50-loop limit, `3` hit the 20-minute timeout, and zero ended cleanly. It ran `3,778` shell commands and `725` file reads, yet called `write_file` only **`25` times total across all 63 tasks** (<0.4 edits per task).
- **`Iter` solved `4 / 63` on DeepSeek (`6.3%`; `7.5%` non-exception) and `2 / 63` on Qwen4 (`3.2%`; `3.6%` non-exception):** Both fell far below DeepSeek Harness (`28.9%`), Freehand (`23.8%`), and Qwen4's TB 4.1 reference (`21.2%`).
- **Two bottlenecks crippled `Iter` on engineering tasks:** Its stock 5-second command timeout SIGKILLed compilers, solvers, and test suites **`194` times on DeepSeek** (41 tasks) and **`269` times on Qwen4** (40 tasks). Even when `Iter` finished voluntarily without hitting step or wall-clock limits, it passed only `3/16` (DeepSeek) and `2/20` (Qwen4) because aggressive history pruning discarded earlier tool outputs.

*Traces:* [`deepseek_flash`](data/traces/terminal_bench_4/deepseek_flash/SUMMARY.md) · [`qwen4_35b`](data/traces/terminal_bench_4/qwen4_35b/SUMMARY.md)

---

## 6. Under the Hood — Why Both Harnesses Struggled

Measured API telemetry and tool counts across all three benchmarks point directly to two root causes in `Omega` and two structural walls in `Iter`.

![Architectural Diagnostics: Prompt Cache Collapse & Memory Read/Write Imbalance](data/charts/06_architectural_diagnostics.png)

*Caption: Left — API-reported prompt cache hit rates across benchmarks. Right — Omega's ChromaDB read (`query`) vs. write (`remember`) tool calls.*

- **Why `Omega` collapsed everywhere:**
  1. *Cache-busting system prompt:* Injecting shifting action history and live wall-clock timestamps into the system message invalidated prompt caches on every turn (`0.0%` on OpenRouter, `5.9%` on DeepSeek CL-Bench), multiplying API spend 5–10×.
  2. *Turn-by-turn amnesia:* Wiping conversation messages every cycle while logging only command strings (without tool outputs) trapped Omega in endless inspection loops—querying an empty or 2-item vector store 85–184 times without writing new memories or editing code.
- **Why `Iter` hit hard ceilings:**
  1. *Great plumbing, fragile defaults:* `Iter`'s rolling message loop kept prompt caching high (`83–92%`), making it fast and inexpensive on small, self-contained tasks.
  2. *Scale & runtime walls:* Beyond a single 2 KB cheat sheet, its 3,000-character inline memory ceiling lost ~97% of multi-month context (DolphinBench), stale inline notes went unrevised after schema drift (CL-Bench cross-session), and its stock 5-second command kill switch broke real software builds (Terminal-Bench 4).
