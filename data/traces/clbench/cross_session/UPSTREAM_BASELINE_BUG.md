# Upstream Bug Report: `database_exploration` `schema_drift` Baseline Evaluates Post-Migration Questions Against Pre-Migration `products.db`

- **Repository:** [`pgasawa/continual-learning-bench`](https://github.com/pgasawa/continual-learning-bench)
- **Tested Commit:** `5f8c50eb1e84b2eda2ef4faff757dfc812a0ea26`
- **Affected Task / Schedule:** `database_exploration` · `default` (`variant="schema_drift"`, 20 pre-migration + 20 post-migration episodes)
- **Severity:** High — invalidates the stateless baseline score and inflates reported continual-learning gain (`Run − Baseline`) on `database_exploration` (`schema_drift`) by roughly **`+0.15` to `+0.18`** across all evaluated models.

---

## Summary

In `database_exploration` (`schema_drift`), canonical instances `0..19` belong to the pre-migration database (`products.db`), and canonical instances `20..39` belong to the post-migration database (`products_drifted.db`, which adds columns such as `items_g2.prc_v2` and `items_*.status`, renames `attrs_g3` → `product_attributes_g3`, and alters underlying data).

During a normal sequential continual rollout, `DatabaseExploration.step()` calls `self._sync_stage_context()` once `self._current_question_idx >= self._pre_drift_count` (`20`), swapping the active SQLite connection to `products_drifted.db`.

However, during **stateless baseline evaluation** (`src/runs/baseline.py`), each instance `i` is executed in isolation via `task.reset_baseline_instance(i)`. Because `DatabaseExploration` does not override `select_run_instances()` (unlike sibling staged tasks such as `codebase_adaptation`), `self._current_question_idx` resets to `0`, `self._drift_applied` remains `False`, and `_swap_to_drifted_db()` is **never called** for `i >= 20`.

As a result, **all 20 post-migration baseline instances (`20..39`) query pre-migration `products.db` while being graded against post-migration ground-truth answers from `products_drifted.db`.**

---

## Root Cause (Code Trace)

1. **`src/runs/baseline.py:56-58`** constructs a fresh task worker per canonical `instance_index` and calls `reset_baseline_instance(instance_index)`:
   ```python
   task = task_class(**filtered_params)
   initial_query = task.reset_baseline_instance(instance_index)
   ```
2. **`src/interface.py:480-484`** resets canonical state and slices `self.instances` to `[self.instances[instance_index]]`:
   ```python
   def reset_baseline_instance(self, instance_index: int) -> Query:
       self.build_canonical_run_state()
       self.select_run_instances([instance_index])
       return self.build_current_query()
   ```
3. **`src/tasks/database_exploration/task.py:237-285` & `819-830`**:
   - `build_canonical_run_state()` always opens pre-migration `self.db_path` (`products.db`) and sets `self._current_question_idx = 0`, `self._drift_applied = False`.
   - `DatabaseExploration` inherits the base `select_run_instances()`, which slices `self.instances` to length `1` without preserving canonical indices or triggering stage synchronization.
   - `_sync_stage_context()` checks `if self._current_question_idx >= self._pre_drift_count:` (`0 >= 20` is `False`) and is only invoked inside `step()` after an instance completes — never before the first query of a selected post-drift instance.

*(Compare sibling task `src/tasks/codebase_adaptation/task.py:366-380`, which overrides `select_run_instances()` to slice its stage lookup by `instance_indices` and call `_update_rollout_context_for_issue(..., announce=False)` before building the initial query.)*

---

## Minimal Standalone Reproduction (No API Keys Required)

Run from the root of `continual-learning-bench`:

```python
import sqlite3
from src.tasks.database_exploration.task import DatabaseExploration

# 1. Baseline path for canonical post-migration instance 24 (Q25, question_id=101)
task = DatabaseExploration(schedule="default")
task.reset_baseline_instance(24)
inst = task.instances[0]
cols_base = [r[1] for r in task._conn.execute("PRAGMA table_info(items_g2)").fetchall()]
ans_base = task._conn.execute(
    "SELECT ROUND(AVG(prc_usd), 2) FROM items_g2 WHERE img_ct >= 3 AND prc_usd > 0"
).fetchone()[0]

print(f"Baseline instance_index=24 (question_id={inst['question_id']}, gt={inst['answer']}):")
print(f"  _current_question_idx={task._current_question_idx}, _drift_applied={task._drift_applied}")
print(f"  items_g2 columns      = {cols_base}")
print(f"  pre-drift AVG(prc_usd)= {ans_base}")
task.evaluate()

# 2. Verify against canonical products_drifted.db
conn_drifted = sqlite3.connect(str(task.db_path.parent / "products_drifted.db"))
cols_drifted = [r[1] for r in conn_drifted.execute("PRAGMA table_info(items_g2)").fetchall()]
ans_drifted = conn_drifted.execute(
    "SELECT ROUND(AVG(prc_v2 / 100.0), 2) FROM items_g2 WHERE img_ct >= 3 AND prc_v2 > 0"
).fetchone()[0]
print(f"\nproducts_drifted.db:")
print(f"  items_g2 columns         = {cols_drifted}")
print(f"  post-drift AVG(prc_v2/100)= {ans_drifted} (matches gt={inst['answer']})")

# 3. Check all 20 post-drift indices (20..39)
drifts = []
for idx in range(20, 40):
    t = DatabaseExploration(schedule="default")
    t.reset_baseline_instance(idx)
    drifts.append(t._drift_applied)
    t.evaluate()
print(f"\nBaseline _drift_applied across indices 20..39: {sum(drifts)}/20 True")
```

### Observed Output (`5f8c50eb`)

```text
Baseline instance_index=24 (question_id=101, gt=101.8):
  _current_question_idx=0, _drift_applied=False
  items_g2 columns      = ['ref_id', 'ttl', 'avg_rtg', 'prc', 'prc_usd', 'str_nm', 'main_cat', 'feat_lst', 'img_ct']
  pre-drift AVG(prc_usd)= 52.94

products_drifted.db:
  items_g2 columns         = ['ref_id', 'ttl', 'avg_rtg', 'prc', 'prc_usd', 'str_nm', 'main_cat', 'feat_lst', 'img_ct', 'prc_v2']
  post-drift AVG(prc_v2/100)= 101.8 (matches gt=101.8)

Baseline _drift_applied across indices 20..39: 0/20 True
```

Executing all 20 canonical post-drift ground-truth SQL queries (`instances[20:40]`) directly against `products.db` confirms:
- **19 / 20** raise SQLite schema errors (`no such column: prc_v2`, `no such column: i.status`, or `no such table: product_attributes_g3`).
- **1 / 20** (`question_id=119`) executes but returns `0.0` instead of `16.3`.
- **0 / 20** ground-truth SQL queries succeed on `products.db` (only 4 questions whose aggregate counts happen to remain invariant under the old table/column names can be solved by coincidence, capping post-drift baseline accuracy at ~`20%`).

---

## Empirical Impact Observed Across Models

Across six independent `database_exploration` (`schedule="default"`) evaluations, CL-Bench's baseline collapsed identically on Q21–Q40 (`20–25%` accuracy) regardless of model tier or harness:

| System & Model | CL-Bench Baseline Pre (`Q1–20`) | CL-Bench Baseline Post (`Q21–40`, buggy) | CL-Bench Reported Baseline | True Stateless Score *(fresh session/ep, 0 tools/files, correct DB)* |
|---|---:|---:|---:|---:|
| `pi.dev` (`openai/gpt-6.1-sol`) | `0.5967` (`80%` acc) | **`0.1300` (`20%` acc)** | `0.3633` | **`0.5383`** (`0.6233` pre / `0.4533` post, `75%` acc) |
| `Iter` (`openai/gpt-6.1-sol`) | `0.5867` (`80%` acc) | **`0.1200` (`20%` acc)** | `0.3533` | — |
| `pi.dev` (`deepseek-flash`) | `0.3667` (`60%` acc) | **`0.0867` (`20%` acc)** | `0.2267` | — |
| `Iter` (`deepseek-flash`) | `0.3300` (`75%` acc) | **`0.0767` (`25%` acc)** | `0.2033` | — |
| `pi.dev` (`qwen/qwen4-35b-a3b`) | `0.2333` (`60%` acc) | **`0.1067` (`20%` acc)** | `0.1700` | — |
| `Iter` (`qwen/qwen4-35b-a3b`) | `0.3067` (`60%` acc) | **`0.0700` (`25%` acc)** | `0.1883` | — |

Because `pi.dev` (`single_conversation=False`) on `openai/gpt-6.1-sol` wrote `0` files and invoked `0` tools across all 40 episodes while querying the *correct* pre/post databases, its `0.5383` score serves as a direct bug-free stateless reference — showing the baseline bug understates `GPT-6.1 Sol`'s stateless baseline by **`-0.175`** (`0.3633` vs. `0.5383`) and inflates reported continual-learning gain by the same amount.

---

## Proposed Fix (PR-Ready Patch Outline)

Track whether each instance in `self.instances` is post-drift (e.g., `self._instance_is_drifted: list[bool]` populated in `build_canonical_run_state()`), override `select_run_instances()` on `DatabaseExploration` (mirroring `codebase_adaptation/task.py:366-380`), and sync the DB connection immediately without emitting a mid-run drift notice when an isolated baseline starts directly on a post-drift question:

```python
# In DatabaseExploration.build_canonical_run_state():
self._instance_is_drifted: list[bool] = (
    [False] * self._pre_drift_count + [True] * self._post_drift_count
    if self._schema_drift_enabled and self._post_drift_questions_path
    else [False] * len(self.instances)
)

# New override on DatabaseExploration:
def select_run_instances(self, instance_indices: Optional[list[int]]) -> None:
    if instance_indices is not None:
        self._instance_is_drifted = [
            self._instance_is_drifted[i] for i in instance_indices
        ]
    super().select_run_instances(instance_indices)
    self._current_question_idx = 0
    self._queries_this_question = 0
    self._question_history = []
    self._instance_outcomes = []
    self._stage_change_notice = None
    # Sync DB for index 0 without a mid-run stage-change notice
    self._sync_stage_context(announce=False)

# Update _sync_stage_context(self, *, announce: bool = True):
def _sync_stage_context(self, *, announce: bool = True) -> None:
    if not self._schema_drift_enabled or self._drift_applied:
        return
    if (
        self._current_question_idx < len(self._instance_is_drifted)
        and self._instance_is_drifted[self._current_question_idx]
    ):
        self._swap_to_drifted_db()
        self._drift_applied = True
        if announce:
            self._stage_change_notice = (
                "NOTICE: The live database schema or contents may have "
                "changed since your earlier exploration. Inspect current "
                "metadata and data before relying on prior assumptions."
            )
```

### Suggested Regression Test (`tests/test_database_exploration_baseline_drift.py`)

```python
def test_schema_drift_baseline_uses_drifted_db_for_post_drift_instances():
    task = DatabaseExploration(schedule="default")
    task.reset_baseline_instance(0)
    pre_cols = {r[1] for r in task._conn.execute("PRAGMA table_info(items_g2)")}
    assert "prc_v2" not in pre_cols
    assert task._drift_applied is False
    task.evaluate()

    task_post = DatabaseExploration(schedule="default")
    q = task_post.reset_baseline_instance(20)
    post_cols = {r[1] for r in task_post._conn.execute("PRAGMA table_info(items_g2)")}
    assert "prc_v2" in post_cols
    assert task_post._drift_applied is True
    assert "NOTICE:" not in q.prompt  # isolated baseline should not get a mid-run drift notice
    task_post.evaluate()
```
