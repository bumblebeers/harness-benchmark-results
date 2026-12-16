# Terminal-Bench 4 (All 63 CPU Tasks) — `Iter` on `qwen/qwen4-35b-a3b` Results

- **Benchmark:** `terminal-bench/terminal-bench@4.0.0` via Harbor `0.28.0` (`--env podman`), excluding ONLY the 3 H100 GPU tasks (`fp8-rmsnorm-gemm`, `jax-speedrun-gpu`, `math-eval-grader`) — exact same 63-task / 9×7 batch manifest as [`../deepseek_flash/manifest_63.json`](../deepseek_flash/manifest_63.json)
- **Harness:** `patham9/iter` (`master` @ `be36ea45`) — `Omega` skipped by user decision
- **Model & Provider:** `qwen/qwen4-35b-a3b` (35B MoE, 3B active parameters) via OpenRouter (`reasoning.effort = "high"`, sticky `session_id`, `DYNAMIC_TIMEOUT = 5.0s` stock, `MAX_TOKENS = 16000`, `max_steps = 150`, `$1.50`/task cost cap, `1200s` wall-clock cap; `conc = 3`, 2026-12-15)
- **Adapter / Config Transparency Log:** See [`../../../../METHODOLOGIES.md`](../../../../METHODOLOGIES.md)

---

## Headline Comparison

| Harness & Model | Suite | Overall Pass Rate | Non-Exception Pass Rate | Exceptions | LLM Calls | 5s SIGKILLs | Prompt Cache Hit | Total Cost (USD) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **`Iter`** (`qwen/qwen4-35b-a3b`, OpenRouter) | TB 4.0 (63 CPU) | **`3.2%`** (`2/63`) | **`3.6%`** (`2/55`) | `8` | `4,065` | **`269`** *(40 tasks)* | `65.7%` | **`$4.17`** |
| **`Iter`** (`deepseek-flash`, DeepSeek API) | TB 4.0 (63 CPU) | `6.3%` (`4/63`) | `7.5%` (`4/53`) | `10` | `5,232` | `194` *(41 tasks)* | `91.8%` | `$6.56` |
| **`Omega`** (`deepseek-flash`, DeepSeek API) | TB 4.0 (63 CPU) | `0.0%` (`0/63`) | `0.0%` (`0/55`) | `8` | `2,820` | `40` *(13 tasks)* | `48.1%` | `$2.19` |
| *Reference: `Qwen4-35B-A3B` (`mini-swe-agent`, `xhigh`)* | *TB 4.1 (published)* | *`21.2%`* | — | — | — | — | — | — |
| *Reference: `DeepSeek Harness 0.2.2rc2` (`deepseek-flash`)* | *TB 4.0 (Freehand Table 8)* | *`28.9% ± 7.3%`* | — | — | — | — | — | — |
| *Reference: `Freehand` (`deepseek-flash`)* | *TB 4.0 (Freehand Table 8)* | *`23.8% ± 6.3%`* | — | — | — | — | — | — |

*Note: Published `Qwen4-35B-A3B` reference (`21.2%`, Artificial Analysis / Qwen4 model card) uses Terminal-Bench **4.1** with `mini-swe-agent` at `xhigh` reasoning effort and is shown for order-of-magnitude context rather than exact TB 4.0 parity.*

---

## Key Trace Findings

1. **Same Harness Failure Mode Across Model Scales:** Swapping from `deepseek-flash` (`6.3%`, `4/63`) to small-model `qwen/qwen4-35b-a3b` (`3.2%`, `2/63`; `3.6%` non-exception) reproduces the exact same failure signature:
   - **`269` `5s` `DYNAMIC_TIMEOUT` SIGKILLs across `40` of `55` evaluated tasks** (peaking at `57` SIGKILLs in `vpp-loss-divergence`, `14` in `vllm-deepseek-streaming`, `14` in `vba-userform-port`, `13` in `protein-autointerp-disulfide`). Builds, test suites, Python training scripts, and CAD/Lean compiles are killed mid-flight every 5 seconds.
   - **`33/55`** evaluated tasks hit the `1200s` wall-clock cap; **`20/55`** exited via `nop_completed` (of which only `2` passed verifier checks); **`3/55`** hit `max_steps = 150`.
   - **API reliability:** **`4,065 / 4,065` `HTTP 200`** (`0` HTTP errors/429s). Prompt cache hit rate (`65.7%`, `71.3M / 108.5M` input tokens) was lower than DeepSeek direct (`91.8%`) because OpenRouter routed requests across 10 upstream providers (`Makora`, `PrimeIntellect`, `DeepInfra`, `NextBit`, `Darkbloom`, etc.) despite sticky `session_id`.
   - **Minimal `./memory/` usage on single-shot engineering tasks:** Only `4` `./memory/` files were written across all 63 tasks (`batched-eval-parity`, `ctr-optimization`, `layout-config-recreation`, `vllm-deepseek-streaming`), none of which resulted in a pass.
2. **Task Overlap with DeepSeek `Iter`:**
   - **Passed (`2`):** `embedding-drift-monitor` (`39` calls, `$0.0183`) and `telecom-entity-resolution` (`107` calls, `$0.1569`).
   - DeepSeek `Iter` passed `4` tasks (`distributed-dedup`, `embedding-drift-monitor`, `react-lead-form`, `wal-recovery-ordering`), overlapping on `embedding-drift-monitor`.
3. **Exceptions (`8/63`):**
   - Fixing our Harbor adapter's non-root `/tmp` cleanup (`rm -f ... || true`, `cp` instead of `mv`) eliminated the 2 setup crashes seen on DeepSeek (`risk-scorer-replay`, `rs-archive-clone`), reducing exceptions from `10` to `8`: `5` rootless-Podman `/etc/subuid` / multi-container compose errors (`atrx-vep-crispr`, `formal-crypto`, `legacy-utility-triage`, `live-database-cutover`, `payments-pipeline-fix`), `1` environment start timeout (`kv-live-surgery`), and `2` Harbor capability checks (`cumulative-layout-shift` requiring `skills`, `medical-claims-processing` requiring `mcp_servers`).

---

## Full 63-Task Breakdown (`Iter` on `qwen/qwen4-35b-a3b`)

| Task | Category | Result | Stop Reason | Calls | 5s SIGKILLs | Duration | Cost |
|---|---|---|---|---:|---:|---:|---:|
| `atrx-vep-crispr` | Science | EXC (`RuntimeError`) | — | 0 | 0 | — | `$0.0000` |
| `batched-eval-parity` | ML | FAIL (0.0) | nop_completed | 65 | 3 | 665s | `$0.0589` |
| `biped-contact-dynamics` | Science | FAIL (0.0) | timeout | 54 | 0 | 1206s | `$0.1174` |
| `bun-sourcemap-leak` | Software | FAIL (0.0) | nop_completed | 14 | 0 | 351s | `$0.0059` |
| `cad-model` | Hardware | FAIL (0.0) | timeout | 101 | 5 | 1206s | `$0.0785` |
| `cargo-flight-dispatch` | Operations | FAIL (0.0) | nop_completed | 20 | 0 | 217s | `$0.0150` |
| `coq-block-bound` | Science | FAIL (0.0) | timeout | 29 | 5 | 1215s | `$0.0668` |
| `ctr-optimization` | Operations | FAIL (0.0) | timeout | 77 | 5 | 1206s | `$0.0777` |
| `cumulative-layout-shift` | Software | EXC (`ValueError`) | — | 0 | 0 | — | `$0.0000` |
| `data-anonymization` | Software | FAIL (0.0) | timeout | 56 | 5 | 1210s | `$0.0288` |
| `distributed-dedup` | Software | FAIL (0.0) | timeout | 121 | 9 | 1217s | `$0.0789` |
| `embedding-drift-monitor` | ML | **PASS (1.0)** | nop_completed | 39 | 3 | 381s | `$0.0183` |
| `fin-saccr-rwa` | Operations | FAIL (0.0) | timeout | 15 | 0 | 1218s | `$0.0822` |
| `foodstuff-beta-activity` | Science | FAIL (0.0) | nop_completed | 18 | 4 | 256s | `$0.0060` |
| `formal-crypto` | Security | EXC (`RuntimeError`) | timeout | 142 | 7 | 1212s | `$0.0836` |
| `freecad-impeller` | Hardware | FAIL (0.0) | nop_completed | 17 | 2 | 537s | `$0.0169` |
| `freecad-platform-drawing` | Hardware | FAIL (0.0) | timeout | 107 | 7 | 1218s | `$0.1156` |
| `freecad-spring-clip` | Hardware | FAIL (0.0) | timeout | 12 | 0 | 1210s | `$0.0628` |
| `freight-dispatch-shift` | Operations | FAIL (0.0) | nop_completed | 42 | 0 | 382s | `$0.0303` |
| `glycan-ms2-elucidation` | Science | FAIL (0.0) | nop_completed | 17 | 0 | 192s | `$0.0149` |
| `gsea-proteomics` | Science | FAIL (0.0) | nop_completed | 143 | 2 | 1080s | `$0.0841` |
| `heat-pump-warranty` | Operations | FAIL (0.0) | max_steps_reached | 150 | 4 | 808s | `$0.0907` |
| `hof-topology-interpenetration` | Science | FAIL (0.0) | timeout | 92 | 2 | 1214s | `$0.1985` |
| `html-js-filter` | Security | FAIL (0.0) | nop_completed | 17 | 0 | 139s | `$0.0066` |
| `interleaved-vigenere` | Security | FAIL (0.0) | timeout | 98 | 5 | 1205s | `$0.1320` |
| `intrastat-meldung` | Operations | FAIL (0.0) | timeout | 139 | 3 | 1222s | `$0.2392` |
| `ks-solver-cpp` | Science | FAIL (0.0) | timeout | 13 | 0 | 1219s | `$0.0707` |
| `kv-live-surgery` | Software | EXC (`EnvironmentStartTimeoutError`) | — | 0 | 0 | — | `$0.0000` |
| `lake-temp-glm` | Science | FAIL (0.0) | timeout | 106 | 11 | 1217s | `$0.0736` |
| `layout-config-recreation` | Media | FAIL (0.0) | timeout | 125 | 11 | 1218s | `$0.1281` |
| `layout-config-recreation2` | Media | FAIL (0.0) | timeout | 68 | 8 | 1215s | `$0.0188` |
| `legacy-utility-triage` | Operations | EXC (`RuntimeError`) | — | 0 | 0 | — | `$0.0000` |
| `live-database-cutover` | Software | EXC (`RuntimeError`) | — | 0 | 0 | — | `$0.0000` |
| `medical-claims-processing` | Operations | EXC (`ValueError`) | — | 0 | 0 | — | `$0.0000` |
| `mp-checkpoint-consolidation` | ML | FAIL (0.0) | timeout | 43 | 0 | 1206s | `$0.0556` |
| `music-harmony` | Media | FAIL (0.0) | nop_completed | 72 | 5 | 984s | `$0.1482` |
| `mvcc-lsm-compaction` | Software | FAIL (0.0) | nop_completed | 26 | 2 | 215s | `$0.0048` |
| `nextjs-performance` | Software | FAIL (0.0) | nop_completed | 75 | 8 | 759s | `$0.0134` |
| `ontology-kg-querying` | Software | FAIL (0.0) | nop_completed | 101 | 0 | 1074s | `$0.1227` |
| `payments-pipeline-fix` | Software | EXC (`RuntimeError`) | — | 0 | 0 | — | `$0.0000` |
| `photonic-waveguide-routing` | Software | FAIL (0.0) | timeout | 18 | 0 | 1218s | `$0.0648` |
| `pretrain-shard-corruption` | ML | FAIL (0.0) | timeout | 100 | 4 | 1217s | `$0.1726` |
| `production-planning` | Operations | FAIL (0.0) | timeout | 39 | 0 | 1217s | `$0.0931` |
| `protein-autointerp-disulfide` | Science | FAIL (0.0) | max_steps_reached | 150 | 13 | 1199s | `$0.0351` |
| `react-lead-form` | Software | FAIL (0.0) | nop_completed | 45 | 3 | 899s | `$0.0322` |
| `retro-console-soc` | Hardware | FAIL (0.0) | timeout | 63 | 0 | 1219s | `$0.1689` |
| `risk-scorer-replay` | ML | FAIL (0.0) | timeout | 74 | 1 | 1216s | `$0.1489` |
| `roy-polymorph-cn` | Science | FAIL (0.0) | nop_completed | 13 | 1 | 213s | `$0.0119` |
| `rs-archive-clone` | Software | FAIL (0.0) | timeout | 49 | 1 | 1214s | `$0.0794` |
| `satb-audio-transcription` | Media | FAIL (0.0) | timeout | 116 | 9 | 1216s | `$0.1157` |
| `session-window-debug` | Software | FAIL (0.0) | nop_completed | 22 | 0 | 312s | `$0.0262` |
| `sglang-qwen-burst` | ML | FAIL (0.0) | timeout | 131 | 2 | 1212s | `$0.0677` |
| `shadow-relay` | Security | FAIL (0.0) | timeout | 50 | 2 | 1214s | `$0.0543` |
| `sound-change-cascade` | Science | FAIL (0.0) | timeout | 89 | 5 | 1215s | `$0.0975` |
| `takens-embedding-lean` | Science | FAIL (0.0) | timeout | 27 | 2 | 1215s | `$0.0730` |
| `telecom-entity-resolution` | Software | **PASS (1.0)** | nop_completed | 107 | 5 | 1119s | `$0.1569` |
| `uefi-bootkit` | Security | FAIL (0.0) | timeout | 123 | 6 | 1210s | `$0.0457` |
| `vba-userform-port` | Software | FAIL (0.0) | max_steps_reached | 150 | 14 | 934s | `$0.1007` |
| `vf2-speedup-networkx` | Software | FAIL (0.0) | timeout | 42 | 4 | 1206s | `$0.0217` |
| `vllm-deepseek-streaming` | ML | FAIL (0.0) | nop_completed | 134 | 14 | 810s | `$0.0592` |
| `vpp-loss-divergence` | ML | FAIL (0.0) | timeout | 145 | 57 | 1208s | `$0.0746` |
| `wal-recovery-ordering` | Software | FAIL (0.0) | nop_completed | 19 | 0 | 181s | `$0.0210` |
| `wdm-design` | Science | FAIL (0.0) | timeout | 145 | 10 | 1212s | `$0.1001` |

---

## Publishable Trace Files

- [`manifest_63.json`](manifest_63.json) — exact 9×7 CPU task manifest
- [`final_summary.json`](final_summary.json) — full per-task metrics JSON (sanitized relative paths)
- [`progress.log`](progress.log) — batch-by-batch execution log
- [`traces.tar.gz`](traces.tar.gz) *(3.38 MB, secret-scanned `0` hits; unpack with `tar -xzf traces.tar.gz` → `traces/iter/<task>/`)*
