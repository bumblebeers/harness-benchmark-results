# DolphinBench (`Morgan` Persona) — Final `openai/gpt-5.6-luna` Results

- **Benchmark:** [`mem0ai/dolphinbench`](https://github.com/mem0ai/dolphinbench) (`Morgan` persona: `3,400` chronological history messages / ~500K tokens → durable SHA-256 frozen read-only checkpoint → `200` fresh-conversation action tests)
- **Model & Reasoning:** `openai/gpt-5.6-luna` via OpenRouter (`reasoning.effort = "high"`, `max_tokens = 16000`)
- **Semantic Judge:** `openai/gpt-5.6-sol` via OpenRouter (`reasoning.effort = "medium"`), paired with DolphinBench's unmodified `graders/mechanical.py` & `graders/explicit.py` (`check_version = 2`)
- **Checkpoint Integrity:** Frozen `./memory/` SHA-256 tree manifest verified cleanly both before and after all 200 read-only tests (`0` write leaks).
- **Adapter / Config Log:** See [`../../../METHODOLOGIES.md`](../../../METHODOLOGIES.md) Section 3.2 and `../../adapters/dolphinbench/custom_drivers/` *(adapter summarized in [METHODOLOGIES.md](../../../METHODOLOGIES.md))*

---

## Headline Comparison vs. Official `Morgan` Baselines (`GPT-5.6 Luna`)

| System | Morgan Accuracy (200 Tests) | Ingest Cost | Test Cost | Total Agent Cost | Prompt Cache (Ingest / Tests) | Outcome |
|---|---:|---:|---:|---:|---:|---|
| *Hermes + Mem0* | **`78.0%`** (`156/200`) | `$22.11` | `$0.85` | `$22.96` | — | *Published Top Target* |
| *Hermes + Hindsight* | **`72.0%`** (`144/200`) | `$18.89` | `$1.00` | `$19.89` | — | *Published Baseline* |
| *Hermes + Honcho* | **`72.0%`** (`144/200`) | — | — | `$22.57`* | — | *Published Baseline* |
| *Hermes + Supermemory* | **`69.0%`** (`138/200`) | — | — | `$85.37` | — | *Published Baseline* |
| *Hermes Built-in* | **`65.5%`** (`131/200`) | `$12.61` | `$2.02` | `$14.63` | — | *Published Built-in Target* |
| *Claude Code + Honcho (`Sonnet 5`)* | *`46.5%`* (`93/200`) | — | — | *`$349.41`* | — | *Cross-Model Ref* |
| *Claude Code Built-in (`Sonnet 5`)* | *`34.5%`* (`69/200`) | — | — | *`$261.96`* | — | *Cross-Model Ref* |
| **`patham9/iter`** (`master` @ `be36ea45`) | **`14.5%`** (`29/200`) | **`$9.91`** | `$2.27` | **`$12.18`** *(+`$1.17` judge)* | **`83.5%` / `28.2%`** | **DECISIVE LOSS** (`-51.0 pp` vs. Hermes Built-in, `-63.5 pp` vs. Mem0) |
| **`BGI-Foundry/Omega`** (`33eac21f`) | **DNF (stopped at `83/3,400`)** | `$1.13` *(proj. `$54.20`)* | — | — | **`0.0%`** | **BUDGET DNF** (`0.0%` cache + `76%` loop-cap amnesia projected `>$45` cap) |

*\*Honcho agent cost only; external memory processing cost not broken out per persona in upstream `cost.json`.*

---

## Forensic Analysis: Why `Iter` Scored `14.5%` (`29/200`)

`Iter`'s runtime execution and prompt caching worked cleanly throughout all `3,400` ingestion messages (`15,298` calls, `83.5%` cache hit, `$9.91` — cheaper than Hermes Built-in's `$12.61`) and all `200` read-only tests (`1,885` calls, `$2.27`; `153` `nop`, `46` `max_steps=15`, `1` timeout). Its failure was squarely a **long-horizon memory architecture bottleneck**:

1. **Extreme Lossy Compression Under the `3,000`-Char Inline Budget:**
   - Across `3,400` chronological messages (~500K tokens / ~2 MB of conversation and tool history), `Iter` ran `3,715` `shell`/`python` calls during ingestion and ended with **`252` files totaling just `58,890` characters (`58.9 KB`)** — dropping ~97% of factual nuance, exact policies, contact details, and state updates.
   - To respect `iter.py`'s stock `MAX_MEMORY_CHARS = 3000` pinned inline limit, `Iter` kept only **`13` recent August 2026 notes inline (`2,652` chars)** and rotated **`239` older notes (`56,238` chars, ~235 chars each)** into `_`-prefixed overflow files hidden from automatic prompt injection.
2. **Failure Breakdown Across All `171` Failed Tests (`105/591` = `17.8%` Individual Checks Passed):**
   - **`139 / 171` (`81.3%`) — Semantic memory recall failure (`field_llm_judge`):** `Iter` called the right app tool (`send_email`, `send_sms`, `send_slack_message`, `create_doc`, etc.) but relied on stale inline notes, missing policy details, or generic hallucinations (e.g., Test 002 sent a stale Aug 10 note for Kibo's walk; Test 003 cited API v2 instead of GraphQL; Test 006 omitted `cc` and invented an Evergreen policy).
   - **`21 / 171` (`12.3%`) — Zero app calls:** Either refused to act when required preferences were hidden in `_`-prefixed overflow (e.g., Test 001 forgot Morgan's Blue Bottle coffee order — which it had passed in the 5-message smoke test when the note was still inline!), or burned all `15` steps grepping fragmented daily files without acting.
   - **`11 / 171` (`6.4%`) — Mechanical check failures only** (wrong recipient/tool/field arguments).
3. **Manual Overflow Grep Was Insufficient:**
   - During the 200 tests, `Iter` actively invoked `shell`/`python` (`960` `shell` + `21` `python` calls) to search its `_`-prefixed overflow directory on **`114 / 200` tests**, passing **`22 / 114` (`19.3%`)**. On the **`86 / 200` tests** where it did not invoke `shell`/`python`, it passed only **`7 / 86` (`8.1%`)**.
   - Even with 960 shell searches, searching 239 tiny ad-hoc text snippets with no full-text index, entity graph, or raw transcript archive could not recover multi-hop updates across a 6-month history.
4. **Accuracy Decayed Across Test Difficulty Blocks:**
   - Tests `001–050`: `13/50` (`26.0%`) · Tests `051–100`: `7/50` (`14.0%`) · Tests `101–150`: `4/50` (`8.0%`) · Tests `151–200`: `5/50` (`10.0%`).

---

## `BGI-Foundry/Omega` Partial Diagnostic (`83 / 3,400`, Stopped)

- Stopped cleanly at `83 / 3,400` messages (`$1.13` spent) after observing **`0.0%` prompt cache hits** (`0 / 4.31M` tokens, despite setting stock `OPENROUTER_SESSION_ID`), **`62/82` (`76%`)** turns hitting `ingest_max_loops=4` in amnesia loops (`184` `query` + `77` `internal_search_v2` vs. only **`2` `remember`** calls), and a steady-state burn rate of `$0.0160/msg` (`$54.20` projected ingestion alone, exceeding the `$45/harness` cap).

---

## Publishable Trace Files

- [`iter_summary.json`](iter_summary.json) — exact machine-readable final `Iter` Morgan scorecard & costs
- [`traces.tar.gz`](traces.tar.gz) *(2.79 MB, secret-scanned `0` hits; unpack with `tar -xzf traces.tar.gz` → `traces/iter/{summary.json,run_identity.json,checkpoints/morgan.json,frozen_memory/*,tests/morgan/*.json,grades/morgan/*.json,llm_usage.jsonl,judge_usage.jsonl}` + `traces/omega/` partial 83-message logs)*
