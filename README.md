# Agent Harness Benchmarking: `Omega` & `Iter` vs. Mainstream Harnesses

We evaluated **[BGI-Foundry/Omega](https://github.com/BGI-Foundry/Omega)** and **[patham9/iter](https://github.com/patham9/iter)** head-to-head against mainstream agent harnesses across three established benchmarks covering cross-session memory, long-horizon recall, and real-world CLI coding.

![Benchmark Overview: Mainstream Baselines vs. Iter & Omega](data/charts/00_overall_scoreboard.png)

## Headline Results

| Benchmark | What It Tests | Mainstream Baseline | `patham9/iter` | `BGI-Foundry/Omega` |
|---|---|---:|---:|---:|
| **CL-Bench** *(true cross-session)* | Schema memory & belief revision across 40 SQL episodes | **`0.715`** *(Hatchery Wiki, Sol)*<br>**`0.543`** / **`0.450`** *(stock `pi.dev`, Qwen4 / DeepSeek)* | **`0.625`** *(Sol)*<br>**`0.423`** / **`0.380`** *(Qwen4 / DeepSeek)* | **`0.385`** *(Luna)* / **`0.328`** *(DeepSeek)*\* |
| **DolphinBench** *(`Morgan`, 200 tests)* | 3,400-message (~500K token) recall + app actions | **`78.0%`** *(Hermes + Mem0)*<br>**`65.5%`** *(Hermes Built-in)* | **`14.5%`** *(29/200, \$12.18)* | **DNF** *(stopped at 83/3,400; proj. \$54 > \$45 cap)* |
| **Terminal-Bench 4** *(63 CPU tasks)* | Multi-step CLI software engineering | **`28.9%`** *(DeepSeek Harness)*<br>**`23.8%`** *(Freehand)* | **`6.3%`** *(DeepSeek)*<br>**`3.2%`** *(Qwen4)* | **`0.0%`** *(0/63, DeepSeek)* |

*\*Omega's CL-Bench numbers are from continuous-session runs (before cross-session resets), where it already trailed both bare logs and built-in in-context learning.*

## Key Takeaways

- **`BGI-Foundry/Omega` lost every benchmark it ran.** Injecting shifting history and timestamps into its system prompt destroyed prompt caching (`0%` on OpenRouter, inflating costs 5–10×), while clearing conversation state every turn trapped it in repetitive read/query loops that almost never wrote memories or edited files.
- **`patham9/iter` is clean and cache-friendly, but still trailed mainstream harnesses on all three benchmarks.** Early continuous-session CL-Bench runs looked competitive only because `Iter` carried rolling chat history across episodes; once sessions reset between episodes, scores dropped 9–25 points and trailed both stock `pi.dev` and Hatchery. Past short cheat-sheet tasks, its stock 5-second command timeout broke Terminal-Bench builds, and its 3,000-character inline memory cap lost ~97% of DolphinBench's history.
- **Bolting Omega's cognitive tools onto `Iter` made it worse.** In a controlled `Qwen4-35B` ablation, adding Omega's 21 tools and 6 transforms cut `Iter`'s score by ~11 points in both continuous and cross-session modes.

## Explore the Repo

- **[`RESULTS.md`](RESULTS.md)** — Visual-first tour of all benchmark charts, ablations, and diagnostic findings.
- **[`METHODOLOGIES.md`](METHODOLOGIES.md)** — Experimental setup, pinned versions, fairness rules, and key caveats.
- **[`data/`](data/README.md)** — All high-resolution **[charts](data/charts/)** and sanitized **[execution traces & viewer artifacts](data/traces/)**.
