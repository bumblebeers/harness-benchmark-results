# Terminal-Bench 4 (63 CPU Tasks) — `DeepSeek-V4.1-Flash` Results

- **Dataset:** `terminal-bench/terminal-bench@4.0.0` via `harbor 0.28.0` + rootless Podman `5.8.9` (`66` total tasks minus the `3` H100 GPU tasks `fp8-rmsnorm-gemm`, `jax-speedrun-gpu`, `math-eval-grader` → **exact 63 CPU tasks** matching Freehand `arXiv:2612.02442` Table 8)
- **Model:** `deepseek-flash` (DeepSeek-V4.1-Flash via `https://api.deepseek.com/v1`)
- **Policy:** Option A (strictly stock `5s` shell/dynamic timeouts), symmetric `16000` max output tokens, `$1.50`/task hard cost cap, `1200s` (20 min) per-task wall-clock cap, `Iter` `max_steps=150`, `Omega` stock `maxNewInputLoops=50`
- **Adapter / Config Transparency Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md) Section 3.3
- **Secret Scan:** Verified **0** occurrences of any API key across all `1,885` packaged files.

---

## Headline Comparison vs. Freehand Published `DeepSeek-V4.1-Flash` Baselines

| Harness | Strict 63-Task Pass Rate | Non-Exception Pass Rate | Total Calls | Total Input (Cache Hit) | Total Output (Reasoning) | Total Cost (63 Tasks) | `5s` Timeouts | Verdict vs. `28.9%` Target |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| *`DeepSeek Harness (0.2.2rc2)` (Freehand Table 8, 5-rd mean)* | **`28.9% ± 7.3%`** (`17.5–36.5%`) | — | — | ~1,557M (24.7M/task) | — | — | — | *Published Target* |
| *`Freehand` (Freehand Table 8, 5-rd mean)* | **`23.8% ± 6.3%`** (`15.9–30.2%`) | — | — | ~1,163M (18.5M/task) | — | — | — | *Minimalist Baseline* |
| **`patham9/iter`** (`master` @ `be36ea45`) | **`6.3%` (`4/63`)** | **`7.5%` (`4/53`)** | `5,232` | `170.87M` (**`91.8%`**) | `6.32M` (`5.02M`) | **`$6.56`** | `194` (`41` tasks) | **LOSS** (`-22.6 pp`, below `21.0%` Round-1 cutoff) |
| **`BGI-Foundry/Omega`** (`33eac21f`) | **`0.0%` (`0/63`)** | **`0.0%` (`0/55`)** | `2,820` | `29.69M` (**`48.1%`**) | `2.41M` (`1.93M`) | **`$2.19`** | `40` (`13` tasks) | **LOSS** (`-28.9 pp`, below `21.0%` Round-1 cutoff) |

---

## Key Trace & Failure-Mode Findings

### 1. `BGI-Foundry/Omega` — `0 / 63` (`0.0%`) Solved
- **Loop amnesia & exhaustion:** `53` of `56` executed tasks hit stock `maxNewInputLoops=50` (`max_loops_exhausted`), `3` hit the `1200s` wall-clock cap, and **`0` ever called `nop` to complete a task**.
- **Inspection loops without editing:** Across `2,820` LLM calls and `4,528` relayed tool calls (`3,778` `shell`, `725` `read_file`), `Omega` called **`write_file` only `25` times total across all 63 tasks** (<0.4 writes/task) and stored **`1` total ChromaDB document** (`retro-console-soc`). Because `loop.metta:122` calls `(messagesClear)` every turn and `history.metta` saves only command strings without tool return values, `Omega` repeatedly re-reads the same files instead of retaining code context to edit them.
- **Not primarily killed by the `5s` timeout:** `Omega` hit only `40` `5s` shell timeouts across `13` tasks — its primary failure mode was per-turn context amnesia + `maxNewInputLoops=50`.

### 2. `patham9/iter` (`master`) — `4 / 63` (`6.3%`) Solved
- **4 passed tasks:** `distributed-dedup`, `embedding-drift-monitor`, `react-lead-form`, `wal-recovery-ordering` — self-contained software/ML tasks where fast `<5s` shell iterations sufficed.
- **`5s` dynamic timeout severely crippled coding/build workflows:** `Iter` hit **`194` `TIMEOUT after 5.0s` SIGKILLs across `41` of `54` executed tasks (`76%`)**, killing compilers, test suites, solvers, and builds (`cargo`, `lake`, `coqc`, `pytest`, `npm`).
- **Aggressive history pruning & almost zero `./memory/` usage:** Stock `MAX_EXPERIENCE_SIZE=100` / `RETAIN_EXPERIENCE_SIZE=30` + `RETURN_VALUE_PRESERVE=0` discards old tool outputs, yet `Iter` wrote a `./memory/` file on only **`1` of `63` tasks** (`ontology-kg-querying/notes.txt`, `1,322 B`).
- **Stop distribution (`54` executed tasks):** `23` `timeout` (`1200s`), `16` `nop_completed` (`3` passed, `13` stopped early with failing tests), `15` `max_steps_reached` (`150` calls).

### 3. Exception Audit (Strict Appendix C Reporting + Clean Denominator)
- **8 shared exceptions affecting both harnesses identically:**
  - **2** rootless Podman UID-range verifier unpacks (`atrx-vep-crispr`, `formal-crypto`: upstream verifier image files owned by UID > `65,536` exceeding host `/etc/subuid`; both agents ran full loops prior to verification).
  - **3** multi-container `podman-compose` startup failures (`legacy-utility-triage`, `live-database-cutover`, `payments-pipeline-fix`).
  - **1** Harbor environment startup timeout (`kv-live-surgery`, `600s`).
  - **2** unsupported Harbor capabilities (`cumulative-layout-shift` requires `skills`; `medical-claims-processing` requires `mcp_servers` — neither upstream harness implements Harbor MCP/skills injection).
- **2 `Iter`-only setup exceptions (`risk-scorer-replay`, `rs-archive-clone`):** `rm` of root-owned uploaded `/tmp/.iter_*.tar.gz` failed with `Operation not permitted` under those two images' non-root default `USER` in sticky `/tmp`. Even if both were hypothetically counted as passes, `Iter` would be `6/63` (`9.5%`) — still ~`19 pp` below `DeepSeek Harness` (`28.9%`).

---

## Full 63-Task Breakdown

| # | Task | Category | `Iter` Result | `Iter` Calls / Cost / 5s-TO / Stop | `Omega` Result | `Omega` Calls / Cost / 5s-TO / Stop |
|---:|---|---|---|---|---|---|
| 1 | `atrx-vep-crispr` | Science | EXC:podman_uid | 0 · $0.000 · 0 · `-` | EXC:podman_uid | 0 · $0.000 · 0 · `-` |
| 2 | `batched-eval-parity` | ML | FAIL (0.0) | 140 · $0.172 · 2 · `timeout` | FAIL (0.0) | 51 · $0.048 · 0 · `max_loops_exhausted` |
| 3 | `biped-contact-dynamics` | Science | FAIL (0.0) | 100 · $0.185 · 0 · `timeout` | FAIL (0.0) | 51 · $0.025 · 0 · `max_loops_exhausted` |
| 4 | `bun-sourcemap-leak` | Software | FAIL (0.0) | 29 · $0.052 · 0 · `nop_completed` | FAIL (0.0) | 51 · $0.024 · 0 · `max_loops_exhausted` |
| 5 | `cad-model` | Hardware | FAIL (0.0) | 150 · $0.079 · 4 · `max_steps_reached` | FAIL (0.0) | 51 · $0.042 · 6 · `max_loops_exhausted` |
| 6 | `cargo-flight-dispatch` | Operations | FAIL (0.0) | 14 · $0.027 · 0 · `nop_completed` | FAIL (0.0) | 51 · $0.021 · 0 · `max_loops_exhausted` |
| 7 | `coq-block-bound` | Science | FAIL (0.0) | 91 · $0.174 · 2 · `timeout` | FAIL (0.0) | 51 · $0.038 · 0 · `max_loops_exhausted` |
| 8 | `ctr-optimization` | Operations | FAIL (0.0) | 146 · $0.134 · 19 · `timeout` | FAIL (0.0) | 51 · $0.031 · 0 · `max_loops_exhausted` |
| 9 | `cumulative-layout-shift` | Software | EXC:no_skills_cap | 0 · $0.000 · 0 · `-` | EXC:no_skills_cap | 0 · $0.000 · 0 · `-` |
| 10 | `data-anonymization` | Software | FAIL (0.0) | 123 · $0.145 · 7 · `timeout` | FAIL (0.0) | 51 · $0.016 · 2 · `max_loops_exhausted` |
| 11 | `distributed-dedup` | Software | **PASS** | 64 · $0.101 · 2 · `nop_completed` | FAIL (0.0) | 51 · $0.022 · 0 · `max_loops_exhausted` |
| 12 | `embedding-drift-monitor` | ML | **PASS** | 37 · $0.054 · 1 · `nop_completed` | FAIL (0.0) | 51 · $0.026 · 0 · `max_loops_exhausted` |
| 13 | `fin-saccr-rwa` | Operations | FAIL (0.0) | 97 · $0.131 · 1 · `timeout` | FAIL (0.0) | 51 · $0.055 · 0 · `max_loops_exhausted` |
| 14 | `foodstuff-beta-activity` | Science | FAIL (0.0) | 51 · $0.125 · 1 · `nop_completed` | FAIL (0.0) | 51 · $0.023 · 0 · `max_loops_exhausted` |
| 15 | `formal-crypto` | Security | EXC:podman_uid | 150 · $0.091 · 2 · `max_steps_reached` | EXC:podman_uid | 51 · $0.026 · 0 · `max_loops_exhausted` |
| 16 | `freecad-impeller` | Hardware | FAIL (0.0) | 47 · $0.077 · 5 · `nop_completed` | FAIL (0.0) | 51 · $0.096 · 0 · `max_loops_exhausted` |
| 17 | `freecad-platform-drawing` | Hardware | FAIL (0.0) | 150 · $0.128 · 3 · `max_steps_reached` | FAIL (0.0) | 51 · $0.047 · 0 · `max_loops_exhausted` |
| 18 | `freecad-spring-clip` | Hardware | FAIL (0.0) | 77 · $0.201 · 2 · `timeout` | FAIL (0.0) | 38 · $0.120 · 0 · `timeout` |
| 19 | `freight-dispatch-shift` | Operations | FAIL (0.0) | 26 · $0.116 · 0 · `timeout` | FAIL (0.0) | 51 · $0.022 · 0 · `max_loops_exhausted` |
| 20 | `glycan-ms2-elucidation` | Science | FAIL (0.0) | 69 · $0.209 · 0 · `timeout` | FAIL (0.0) | 51 · $0.030 · 0 · `max_loops_exhausted` |
| 21 | `gsea-proteomics` | Science | FAIL (0.0) | 129 · $0.109 · 3 · `nop_completed` | FAIL (0.0) | 51 · $0.019 · 2 · `max_loops_exhausted` |
| 22 | `heat-pump-warranty` | Operations | FAIL (0.0) | 150 · $0.071 · 1 · `max_steps_reached` | FAIL (0.0) | 51 · $0.022 · 0 · `max_loops_exhausted` |
| 23 | `hof-topology-interpenetration` | Science | FAIL (0.0) | 118 · $0.150 · 4 · `nop_completed` | FAIL (0.0) | 51 · $0.035 · 4 · `max_loops_exhausted` |
| 24 | `html-js-filter` | Security | FAIL (0.0) | 45 · $0.123 · 0 · `nop_completed` | FAIL (0.0) | 35 · $0.119 · 0 · `timeout` |
| 25 | `interleaved-vigenere` | Security | FAIL (0.0) | 94 · $0.125 · 0 · `timeout` | FAIL (0.0) | 51 · $0.054 · 0 · `max_loops_exhausted` |
| 26 | `intrastat-meldung` | Operations | FAIL (0.0) | 150 · $0.091 · 2 · `max_steps_reached` | FAIL (0.0) | 51 · $0.028 · 0 · `max_loops_exhausted` |
| 27 | `ks-solver-cpp` | Science | FAIL (0.0) | 55 · $0.149 · 3 · `timeout` | FAIL (0.0) | 44 · $0.128 · 0 · `timeout` |
| 28 | `kv-live-surgery` | Software | EXC:env_start_to | 0 · $0.000 · 0 · `-` | EXC:env_start_to | 0 · $0.000 · 0 · `-` |
| 29 | `lake-temp-glm` | Science | FAIL (0.0) | 32 · $0.066 · 11 · `nop_completed` | FAIL (0.0) | 51 · $0.018 · 0 · `max_loops_exhausted` |
| 30 | `layout-config-recreation` | Media | FAIL (0.0) | 150 · $0.104 · 2 · `max_steps_reached` | FAIL (0.0) | 51 · $0.020 · 0 · `max_loops_exhausted` |
| 31 | `layout-config-recreation2` | Media | FAIL (0.0) | 150 · $0.100 · 7 · `max_steps_reached` | FAIL (0.0) | 51 · $0.028 · 0 · `max_loops_exhausted` |
| 32 | `legacy-utility-triage` | Operations | EXC:compose_env | 0 · $0.000 · 0 · `-` | EXC:compose_env | 0 · $0.000 · 0 · `-` |
| 33 | `live-database-cutover` | Software | EXC:compose_env | 0 · $0.000 · 0 · `-` | EXC:compose_env | 0 · $0.000 · 0 · `-` |
| 34 | `medical-claims-processing` | Operations | EXC:no_mcp_cap | 0 · $0.000 · 0 · `-` | EXC:no_mcp_cap | 0 · $0.000 · 0 · `-` |
| 35 | `mp-checkpoint-consolidation` | ML | FAIL (0.0) | 147 · $0.158 · 3 · `timeout` | FAIL (0.0) | 51 · $0.036 · 0 · `max_loops_exhausted` |
| 36 | `music-harmony` | Media | FAIL (0.0) | 74 · $0.216 · 0 · `timeout` | FAIL (0.0) | 51 · $0.019 · 11 · `max_loops_exhausted` |
| 37 | `mvcc-lsm-compaction` | Software | FAIL (0.0) | 13 · $0.006 · 1 · `nop_completed` | FAIL (0.0) | 51 · $0.029 · 2 · `max_loops_exhausted` |
| 38 | `nextjs-performance` | Software | FAIL (0.0) | 150 · $0.102 · 9 · `max_steps_reached` | FAIL (0.0) | 51 · $0.025 · 0 · `max_loops_exhausted` |
| 39 | `ontology-kg-querying` | Software | FAIL (0.0) | 150 · $0.149 · 1 · `max_steps_reached` | FAIL (0.0) | 51 · $0.036 · 0 · `max_loops_exhausted` |
| 40 | `payments-pipeline-fix` | Software | EXC:compose_env | 0 · $0.000 · 0 · `-` | EXC:compose_env | 0 · $0.000 · 0 · `-` |
| 41 | `photonic-waveguide-routing` | Software | FAIL (0.0) | 45 · $0.152 · 1 · `timeout` | FAIL (0.0) | 51 · $0.024 · 0 · `max_loops_exhausted` |
| 42 | `pretrain-shard-corruption` | ML | FAIL (0.0) | 89 · $0.181 · 2 · `timeout` | FAIL (0.0) | 51 · $0.026 · 0 · `max_loops_exhausted` |
| 43 | `production-planning` | Operations | FAIL (0.0) | 89 · $0.186 · 1 · `nop_completed` | FAIL (0.0) | 51 · $0.023 · 0 · `max_loops_exhausted` |
| 44 | `protein-autointerp-disulfide` | Science | FAIL (0.0) | 150 · $0.142 · 5 · `timeout` | FAIL (0.0) | 51 · $0.036 · 0 · `max_loops_exhausted` |
| 45 | `react-lead-form` | Software | **PASS** | 34 · $0.095 · 0 · `nop_completed` | FAIL (0.0) | 51 · $0.020 · 0 · `max_loops_exhausted` |
| 46 | `retro-console-soc` | Hardware | FAIL (0.0) | 23 · $0.116 · 0 · `timeout` | FAIL (0.0) | 51 · $0.077 · 0 · `max_loops_exhausted` |
| 47 | `risk-scorer-replay` | ML | EXC:nonroot_tmp_rm | 0 · $0.000 · 0 · `-` | FAIL (0.0) | 51 · $0.020 · 0 · `max_loops_exhausted` |
| 48 | `roy-polymorph-cn` | Science | FAIL (0.0) | 36 · $0.073 · 0 · `nop_completed` | FAIL (0.0) | 51 · $0.033 · 0 · `max_loops_exhausted` |
| 49 | `rs-archive-clone` | Software | EXC:nonroot_tmp_rm | 0 · $0.000 · 0 · `-` | FAIL (0.0) | 51 · $0.032 · 0 · `max_loops_exhausted` |
| 50 | `satb-audio-transcription` | Media | FAIL (0.0) | 62 · $0.132 · 12 · `timeout` | FAIL (0.0) | 51 · $0.032 · 2 · `max_loops_exhausted` |
| 51 | `session-window-debug` | Software | FAIL (0.0) | 33 · $0.122 · 0 · `nop_completed` | FAIL (0.0) | 51 · $0.016 · 0 · `max_loops_exhausted` |
| 52 | `sglang-qwen-burst` | ML | FAIL (0.0) | 150 · $0.090 · 0 · `max_steps_reached` | FAIL (0.0) | 51 · $0.021 · 2 · `max_loops_exhausted` |
| 53 | `shadow-relay` | Security | FAIL (0.0) | 109 · $0.166 · 3 · `timeout` | FAIL (0.0) | 51 · $0.042 · 0 · `max_loops_exhausted` |
| 54 | `sound-change-cascade` | Science | FAIL (0.0) | 150 · $0.151 · 3 · `max_steps_reached` | FAIL (0.0) | 51 · $0.022 · 0 · `max_loops_exhausted` |
| 55 | `takens-embedding-lean` | Science | FAIL (0.0) | 107 · $0.158 · 3 · `timeout` | FAIL (0.0) | 51 · $0.022 · 2 · `max_loops_exhausted` |
| 56 | `telecom-entity-resolution` | Software | FAIL (0.0) | 150 · $0.140 · 2 · `max_steps_reached` | FAIL (0.0) | 51 · $0.046 · 0 · `max_loops_exhausted` |
| 57 | `uefi-bootkit` | Security | FAIL (0.0) | 150 · $0.091 · 5 · `max_steps_reached` | FAIL (0.0) | 51 · $0.017 · 1 · `max_loops_exhausted` |
| 58 | `vba-userform-port` | Software | FAIL (0.0) | 150 · $0.182 · 2 · `max_steps_reached` | FAIL (0.0) | 51 · $0.015 · 0 · `max_loops_exhausted` |
| 59 | `vf2-speedup-networkx` | Software | FAIL (0.0) | 69 · $0.067 · 2 · `timeout` | FAIL (0.0) | 51 · $0.054 · 4 · `max_loops_exhausted` |
| 60 | `vllm-deepseek-streaming` | ML | FAIL (0.0) | 150 · $0.114 · 3 · `max_steps_reached` | FAIL (0.0) | 51 · $0.034 · 0 · `max_loops_exhausted` |
| 61 | `vpp-loss-divergence` | ML | FAIL (0.0) | 143 · $0.115 · 44 · `timeout` | FAIL (0.0) | 51 · $0.022 · 1 · `max_loops_exhausted` |
| 62 | `wal-recovery-ordering` | Software | **PASS** | 35 · $0.078 · 1 · `nop_completed` | FAIL (0.0) | 51 · $0.085 · 0 · `max_loops_exhausted` |
| 63 | `wdm-design` | Science | FAIL (0.0) | 140 · $0.091 · 7 · `timeout` | FAIL (0.0) | 51 · $0.141 · 1 · `max_loops_exhausted` |

## Publishable Trace Files

- Manifest & consolidated summary: [`manifest_63.json`](manifest_63.json), [`final_summary.json`](final_summary.json), [`progress.log`](progress.log)
- Per-task Harbor `result.json`, `config.json`, `verifier/`, and full raw harness `agent/` traces (`experience.json`, `iter_stdout.log`, `llm_usage.jsonl`, `memory/`, `tools/` for `Iter`; `omega.log`, `history.metta`, `chromadb_dump.json`, `tool_relay.jsonl`, `llm_usage.jsonl` for `Omega`): [`traces.tar.gz`](traces.tar.gz) *(unpack with `tar -xzf traces.tar.gz` → `traces/{iter,omega}/`)*
