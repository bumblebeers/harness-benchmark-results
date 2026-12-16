# Agent Harness Benchmarking: `Omega` & `Iter` vs. Mainstream Harnesses

We evaluated **[BGI-Foundry/Omega](https://github.com/BGI-Foundry/Omega)** and **[patham9/iter](https://github.com/patham9/iter)** head-to-head against mainstream agent harnesses across three established benchmarks covering cross-session memory, long-horizon recall, and real-world CLI coding.

![Benchmark Overview: Mainstream Baselines vs. Iter & Omega](data/charts/00_overall_scoreboard.png)

## Headline Results

| Benchmark | Model | Mainstream Baseline | `patham9/iter` | `BGI-Foundry/Omega` |
|---|---|---:|---:|---:|
| **CL-Bench** | `GPT-6.1 Sol` | **`0.715`** *(Hatchery Wiki)* | `0.625` | — |
| **CL-Bench** | `Qwen4-35B-A3B` | **`0.543`** *(stock `pi.dev`)* | `0.423` | — |
| **CL-Bench** | `DeepSeek-V4.1-Flash` | **`0.450`** *(stock `pi.dev`)* | `0.380` | `0.328`\* |
| **DolphinBench** *(Morgan)* | `GPT-5.6 Luna` | **`65.5%–78.0%`** *(Hermes / +Mem0)* | `14.5%` *(29/200)* | **DNF** *(83/3,400; over cap)* |
| **Terminal-Bench 4** *(63 CPU)* | `DeepSeek-V4.1-Flash` | **`23.8%–28.9%`** *(Freehand / DeepSeek)* | `6.3%` *(4/63)* | `0.0%` *(0/63)* |
| **Terminal-Bench 4** *(63 CPU)* | `Qwen4-35B-A3B` | *`21.2%`* *(TB 4.1 ref)* | `3.2%` *(2/63)* | — |

*\*CL-Bench rows show true cross-session runs (`Iter` and `pi.dev`); Omega's CL-Bench score is from continuous mode (it also scored `0.385` vs. Hatchery's `0.560` on `GPT-6 Luna`) and was skipped on later follow-ups.*

## Key Takeaways

- **`BGI-Foundry/Omega` lost every benchmark it ran.** Injecting shifting history and timestamps into its system prompt destroyed prompt caching (`0%` on OpenRouter, inflating costs 5–10×), while clearing conversation state every turn trapped it in repetitive read/query loops that almost never wrote memories or edited files.
- **`patham9/iter` is clean and cache-friendly, but still trailed mainstream harnesses on all three benchmarks.** Early continuous-session CL-Bench runs looked competitive only because `Iter` carried rolling chat history across episodes; once sessions reset between episodes (to match Hatchery's methodology), scores dropped 9–25 points and trailed both stock `pi.dev` and Hatchery. Past short cheat-sheet tasks, its stock 5-second command timeout broke Terminal-Bench builds, and its 3,000-character inline memory cap lost ~97% of DolphinBench's history.
- **Bolting Omega's cognitive tools onto `Iter` made it worse.** In a controlled `Qwen4-35B` ablation, adding Omega's 21 tools and 6 transforms cut `Iter`'s score by ~11 points in both continuous and cross-session modes.

## Explore the Repo

- **[`RESULTS.md`](RESULTS.md)** — Visual-first tour of all benchmark charts, ablations, and diagnostic findings.
- **[`METHODOLOGIES.md`](METHODOLOGIES.md)** — Experimental setup, pinned versions, fairness rules, and key caveats.
- **[`data/`](data/README.md)** — All high-resolution **[charts](data/charts/)** and sanitized **[execution traces & viewer artifacts](data/traces/)**.
