# Benchmark Data & Graphics

This directory holds every chart embedded in [`README.md`](../README.md) and [`RESULTS.md`](../RESULTS.md), along with the complete, sanitized execution traces, viewer bundles, and per-run summaries from all benchmark stages.

All archives have been scrubbed of API keys, credentials, local host paths, and archive user metadata.

## Charts (`charts/`)

| File | Description |
|---|---|
| [`00_overall_scoreboard.png`](charts/00_overall_scoreboard.png) | Three-benchmark headline overview (featured in `README.md`) |
| [`01_clbench_continuous.png`](charts/01_clbench_continuous.png) | Stage 1A — Continual Learning Bench continuous-session runs |
| [`02_clbench_cross_session.png`](charts/02_clbench_cross_session.png) | Stage 1B — Continual Learning Bench true cross-session transfer |
| [`03_clbench_iter_omega_ablation.png`](charts/03_clbench_iter_omega_ablation.png) | Controlled ablation — `pi.dev` vs. `Iter master` vs. `Iter + Omega` (`Qwen4-35B`) |
| [`04_dolphinbench_morgan.png`](charts/04_dolphinbench_morgan.png) | Stage 2 — DolphinBench `Morgan` leaderboard & ingestion cost curves |
| [`05_terminal_bench_4.png`](charts/05_terminal_bench_4.png) | Stage 3 — Terminal-Bench 4 pass rates & 63-task failure audit |
| [`06_architectural_diagnostics.png`](charts/06_architectural_diagnostics.png) | Prompt cache telemetry & Omega memory read/write imbalance |

## Execution Traces & Summaries (`traces/`)

| Path | Stage / Experiment | Contents |
|---|---|---|
| [`traces/clbench/continuous_gpt6_luna/`](traces/clbench/continuous_gpt6_luna/SUMMARY.md) | CL-Bench Continuous (`GPT-6 Luna`) | `SUMMARY.md`, viewer bundles, `traces.tar.gz` |
| [`traces/clbench/continuous_gpt61_sol/`](traces/clbench/continuous_gpt61_sol/SUMMARY.md) | CL-Bench Continuous (`GPT-6.1 Sol`, `Iter`) | `SUMMARY.md`, viewer bundle, `traces.tar.gz` |
| [`traces/clbench/continuous_deepseek_flash/`](traces/clbench/continuous_deepseek_flash/SUMMARY.md) | CL-Bench Continuous (`DeepSeek-V4.1-Flash`) | `SUMMARY.md`, viewer bundles, `traces.tar.gz` |
| [`traces/clbench/continuous_qwen4_35b/`](traces/clbench/continuous_qwen4_35b/SUMMARY.md) | CL-Bench Continuous (`Qwen4-35B-A3B`) | `SUMMARY.md`, viewer bundles, `traces.tar.gz` |
| [`traces/clbench/continuous_pi_ref/`](traces/clbench/continuous_pi_ref/SUMMARY.md) | CL-Bench Continuous (stock `pi.dev` × 3 models) | `SUMMARY.md`, viewer bundles, `traces.tar.gz` |
| [`traces/clbench/cross_session/`](traces/clbench/cross_session/SUMMARY.md) | CL-Bench True Cross-Session (`Iter` & `pi.dev` × 3 models) | `SUMMARY.md`, [`UPSTREAM_BASELINE_BUG.md`](traces/clbench/cross_session/UPSTREAM_BASELINE_BUG.md), viewer bundles, `traces.tar.gz` |
| [`traces/clbench/iter_omega_ablation/`](traces/clbench/iter_omega_ablation/SUMMARY.md) | `Iter` (`omega` branch) Ablation (`Qwen4-35B`) | `SUMMARY.md`, viewer bundles, `traces.tar.gz` |
| [`traces/dolphinbench/`](traces/dolphinbench/SUMMARY.md) | DolphinBench `Morgan` (`GPT-5.6 Luna`) | `SUMMARY.md`, `iter_summary.json`, `traces.tar.gz` (incl. 252 frozen memory notes & 200 grades) |
| [`traces/terminal_bench_4/deepseek_flash/`](traces/terminal_bench_4/deepseek_flash/SUMMARY.md) | Terminal-Bench 4 (`DeepSeek-V4.1-Flash`, 63 CPU) | `SUMMARY.md`, `manifest_63.json`, `final_summary.json`, `progress.log`, `traces.tar.gz` |
| [`traces/terminal_bench_4/qwen4_35b/`](traces/terminal_bench_4/qwen4_35b/SUMMARY.md) | Terminal-Bench 4 (`Qwen4-35B-A3B`, `Iter`, 63 CPU) | `SUMMARY.md`, `manifest_63.json`, `final_summary.json`, `progress.log`, `traces.tar.gz` |

### Unpacking a Trace Archive

```bash
tar -xzf data/traces/dolphinbench/traces.tar.gz -C data/traces/dolphinbench/
```

CL-Bench `viewer_artifacts/*.json.gz` files can be loaded directly in the upstream `continual-learning-bench` viewer.
