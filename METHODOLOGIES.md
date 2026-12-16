# Methodologies & Experimental Setup

This study compares **[BGI-Foundry/Omega](https://github.com/BGI-Foundry/Omega)** and **[patham9/iter](https://github.com/patham9/iter)** directly against published mainstream harness baselines on exact model/benchmark pairings drawn from two recent reference evaluations:

1. **Hatchery — *The Bitter Lesson for Agent Memory*** (Dec 2, 2026)
2. **Freehand — *The Bitter Lesson Comes to Agent Harnesses*** ([arXiv:2612.02442](https://arxiv.org/abs/2612.02442), Dec 9, 2026)

Where helpful for apples-to-apples comparisons, we also ran a fresh, stock install of **[`pi.dev`](https://pi.dev)** (`@earendil-works/pi-coding-agent` `1.10.0`) with zero extensions or memory plugins as a mainstream coding-harness reference.

---

## Harnesses & Pinned Versions

| Component | Upstream Source | Pinned Version / Notes |
|---|---|---|
| **Omega** | `BGI-Foundry/Omega` | Commit `33eac21f` (`PeTTa v1.0.4`, FAISS, local `e5-large-v2`, ChromaDB) |
| **Iter (`master`)** | `patham9/iter` | Commit `be36ea45` (minimal core loop + `./memory/` folder) |
| **Iter (`omega` overlay)** | `patham9/iter` (`omega` branch) | Commit `44418bf0` overlaid on `master` (21 cognitive tools + 6 transforms) for controlled ablation |
| **`pi.dev` *(ref)*** | `@earendil-works/pi-coding-agent` | `1.10.0` stock npm install, zero custom plugins or memory extensions |

---

## Benchmarks & Models

| Stage | Benchmark | Task & Scale | Models Tested | Mainstream Baselines | Cap *(Actual Spend)* |
|---|---|---|---|---|---|
| **1A / 1B** | **[Continual Learning Bench](https://github.com/pgasawa/continual-learning-bench)** (`5f8c50eb`) | `database_exploration` (`schema_drift`): 40 sequential SQL episodes with a mid-run database migration after Q20 | `GPT-6 Luna`, `GPT-6.1 Sol`, `DeepSeek-V4.1-Flash`, `Qwen4-35B-A3B` | Hatchery Raw Logs / Logs + Wiki; CL-Bench built-in ICL; stock `pi.dev` | \$10 / run\* *(actual: \$0.05–\$1.82 per continual run)* |
| **2** | **[DolphinBench](https://github.com/mem0ai/dolphinbench)** *(official release)* | `Morgan` persona: ingest 3,400 chronological messages (~500K tokens), freeze memory read-only, then run 200 fresh action tests | `GPT-5.6 Luna` (`high` effort); graded by official checks + `GPT-5.6 Sol` (`medium`) | Hermes Built-in (`65.5%`), Hermes + Hindsight/Honcho (`72.0%`), Hermes + Mem0 (`78.0%`) | \$45 / harness *(Iter: \$12.18 + \$1.17 judge; Omega halted at \$1.13, proj. ~\$54)* |
| **3** | **[Terminal-Bench 4](https://github.com/harbor-framework/terminal-bench)** (`4.0.0`, Harbor `0.28.0`) | All 63 CPU tasks (excluding the 3 H100 GPU tasks) with official container verifiers | `DeepSeek-V4.1-Flash` (`Iter` & `Omega`), `Qwen4-35B-A3B` (`Iter` only) | DeepSeek Harness (`28.9% ± 7.3%`), Freehand (`23.8% ± 6.3%`); TB 4.1 `mini-swe-agent` ref (`21.2%`) | \$1.50 / task = \$94.50 max / round *(actual: \$2.19–\$6.56 / round; cap never hit)* |

*\*Stage 1's \$10 ceiling was a pre-run budget guideline (originally sized for Claude Sonnet); actual runs on the tested models cost \$0.05–\$1.82 each, so no automated proxy cutoff was needed. Stages 2 and 3 enforced hard proxy caps in code. After Omega failed both CL-Bench and Terminal-Bench 4 and breached the projected cost cap on DolphinBench, follow-up small-model (`Qwen4-35B-A3B`) and cross-session studies focused on `Iter` and `pi.dev`.*

---

## Environment & Fairness Rules

- **Upstream code untouched:** Neither `Omega`, `Iter`, `pi.dev`, nor any upstream benchmark repository was patched on disk. Everything ran inside isolated rootless **Podman** containers using only external adapters, CLI/environment configuration, and two strictly scoped ephemeral container shims (a tool relay so Omega's 5.2 GB sidecar container could run commands inside Terminal-Bench task containers, and a static tool-metadata cache so Iter didn't spend ~27 seconds per step reloading 44 Python tool processes during DolphinBench's 3,400-message ingestion).
- **API key isolation & metered telemetry:** All API traffic routed through a host-side reverse proxy holding keys outside the containers. The proxy logged exact token counts, prompt cache hits, and USD costs per call, enforced hard budget caps, paced requests under OpenRouter rate limits, and normalized provider quirks (such as stripping Iter's hardcoded `enable_thinking` flag on OpenRouter and setting matching `reasoning.effort` and a symmetric 16,000-token output cap so reasoning models weren't cut off mid-thought).
- **Headless I/O & tool bridges:** Because both `Omega` and `Iter` are interactive chat daemons rather than CLI runners, we connected them via their official I/O mechanisms (`websocket` channel for Omega; a non-blocking file channel for Iter) and exposed DolphinBench's local MCP tools through each harness's native tool/plugin API with shared argument coercion (both harnesses restrict native tool parameters to strings).
- **Stock harness limits preserved:** We evaluated both harnesses out-of-the-box without tuning their core behavior—preserving both harnesses' stock **5-second shell/command timeout**, Iter's **3,000-character inline memory cap** and rolling history window, and Omega's **30 KB rolling history** and per-turn conversation reset.
- **Verified read-only memory on DolphinBench:** After ingestion, memory checkpoints were SHA-256 hashed, mounted read-only during all 200 fresh-conversation tests, and re-verified afterward (zero mutations).

### Harness Adjustments, Shims & Workarounds

| Harness | Benchmark(s) | Adjustment / Shim Applied | Upstream Code Edited? | Why It Was Needed |
|---|---|---|---|---|
| **Omega & Iter** | All | Container entrypoints overridden to `sleep infinity` until invoked | No | Both are continuous daemons that loop and burn tokens on startup with no user input |
| **Omega & Iter** | All | Host-side reverse proxy isolating API keys, metering tokens/cost, pacing OpenRouter rate limits (`429`/`5xx` retries), stripping Iter's hardcoded `enable_thinking` flag on OpenRouter, and setting matching `reasoning.effort` + `16k` max output tokens | No | Stock 5k–6k output caps starved reasoning models before emitting tool calls; agents ran `env \| sort` inside containers; OpenRouter required rate-limit pacing |
| **Omega** | All | Configured via CLI flags: WebSocket channel (instead of IRC), disabled startup version banner, 24h idle wakeup interval, disabled host Landlock policy inside isolated containers | No | Required for headless programmatic I/O without an IRC server, banner frames, or host-path blocks |
| **Omega** | DolphinBench | Exposed local MCP tools via Omega's native plugin API with shared string-to-JSON argument coercion; mounted frozen checkpoint read-only + startup write-guard during tests; capped ingestion at 4 loops/message | No | Omega restricts native tool arguments to strings; enforces read-only memory during evaluation; prevents runaway amnesia loops during ingestion |
| **Omega** | Terminal-Bench 4 | Ephemeral tool-relay shim inside the 5.2 GB sidecar container forwarding `shell` (preserving stock 5s timeout) and file ops into each Harbor task container | Ephemeral container copy only | Omega's PeTTa/PyTorch/ChromaDB stack cannot be installed inside heterogeneous task images |
| **Iter** | All | Disabled blocking terminal channel (`_terminal.py`) and added a file-based channel via Iter's native channel API | No | Stock terminal channel blocks on `stdin` and discards tool `stdout` |
| **Iter** | CL-Bench *(cross-session)* | Archived/deleted `experience.json` and restarted `iter.py` after each completed episode while preserving `./memory/` | No | Enforces true per-episode session wipes matching Hatchery's protocol |
| **Iter (`omega` overlay)** | CL-Bench *(ablation)* | Disabled personal remote-upload scripts and online websearch (`_`-prefix); isolated per-run `$HOME`/ChromaDB; proxied OpenRouter embeddings; cached static tool metadata | Ephemeral container copy only | Offline hygiene and per-run isolation; metadata cache cut 21-tool reload time from ~10s to ~1.3s/step (zero logic change) |
| **Iter** | DolphinBench | Exposed 39 MCP tools as native `tools/*.py` (`MAX_TOOLS=60`, `2500`-char descriptions) with string-to-JSON coercion; cached static tool metadata & fast-pathed `--invoke`; kernel-enforced read-only `memory/` for tests; capped at 6 ingest / 15 test steps | Ephemeral container copy only | Supports >30 MCP tools with full descriptions and non-string args; cut 44-tool spawn overhead from ~27s to ~2ms/step (zero logic change); guarantees read-only test memory |
| **Iter** | Terminal-Bench 4 | Unpacked standalone Python 3.12 + `openai` runtime into each task container; stripped ANSI codes from `pwd`; added container supervisor (`150` steps / `20 min` / `$1.50` cap); fixed non-root `/tmp` cleanup before Qwen4 | No | Task images span Coq, Rust, Java, FreeCAD, etc. without compatible Python; cleanly terminates and collects traces |
| **`pi.dev`** *(ref)* | CL-Bench | Stock npm install (`1.10.0`) with zero extensions; overrode only `baseUrl` in `models.json` to route through streaming host proxy; piped prompts via `stdin`; rotated `--session-id` per episode in cross-session mode | No | Isolates keys, handles gzip SSE & rate limits, avoids Linux's 128 KiB CLI arg limit on large SQL tables, and enforces per-episode wipes |
| **CL-Bench `icl`** *(ref)* | CL-Bench *(Qwen4-35B)* | Set `provider_mode="litellm_chat"` and `500K` context limit via CLI flags | No | Default mode sent OpenAI `previous_response_id` (ignored by OpenRouter), causing turn-to-turn history loss |

---

## Crucial Caveats & Audit Notes

- **CL-Bench continuous vs. true cross-session runs:** Our initial Stage 1A runs kept conversation history alive across episodes (CL-Bench's default mode for coding agents), whereas Hatchery wiped sessions between episodes. Stage 1B resolved this by wiping `Iter`'s conversation history and rotating `pi.dev`'s session ID after every episode (`40/40` fresh sessions verified per run), leaving only files on disk.
- **Upstream CL-Bench baseline bug discovered:** While auditing our cross-session runs, we uncovered a bug in upstream `continual-learning-bench` (`5f8c50eb`): its stateless baseline runner evaluates post-migration questions (Q21–Q40) against the *old* pre-migration database while grading against *post-migration* ground truth, depressing reported stateless baselines by ~0.15–0.18. We left the benchmark untouched per protocol; a standalone reproduction and patch are archived in [`data/traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md`](data/traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md).
- **DolphinBench scope & caps:** We ran 1 of 3 personas (`Morgan`, 200/600 tests) and compared strictly against official Morgan-only baselines. `Iter` used per-message caps of 6 steps during ingestion and 15 steps during tests (hitting the 15-step cap on 53/200 tests while grepping overflow notes—though even crediting every capped zero-action test would still leave `Iter` at `23.0%` vs. Hermes Built-in's `65.5%`). Hermes Built-in also includes raw session search over past transcripts, an architectural advantage over `Iter`'s flat-file memory.
- **Terminal-Bench 4 limits & exceptions:** We ran a single 63-task round per configuration (vs. Freehand's 5-round average) with a 20-minute wall-clock cap and 150-step cap on `Iter` (`$1.50`/task cap was never triggered). Eight tasks hit shared rootless Podman/Harbor infrastructure exceptions (plus 2 early `Iter`-only non-root `/tmp` cleanup errors on DeepSeek, fixed before Qwen4); both strict 63-task and non-exception pass rates are reported in [`RESULTS.md`](RESULTS.md).

---

*For charts and plain-English takeaways, see [`RESULTS.md`](RESULTS.md). All sanitized raw traces and per-run summaries live under [`data/traces/`](data/traces/).*
