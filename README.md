# Termination Lag Dataset: Per-Step Trajectories and Patches

The dataset holds 3,936 agent runs: four open-weight models on three software-engineering benchmarks, all with the
OpenHands agent framework. For every run it has the full trajectory, the repository patch saved after **every agent
step**, and a grade for every distinct patch from the benchmark's official tests. It can be used to study when an agent
first solves a task, what it does after that, and when it stops.

## Runs

| Split | Model | Benchmark | Tasks | Solved | Patches | Size (MB) |
|---|---|---|---:|---:|---:|---:|
| `qwen3coder_verified` | Qwen3-Coder-30B-A3B | SWE-bench Verified | 488 | 236 | 3,268 | 10 |
| `qwen3coder_multilingual` | Qwen3-Coder-30B-A3B | SWE-bench Multilingual | 296 | 95 | 2,488 | 8 |
| `qwen3coder_pro` | Qwen3-Coder-30B-A3B | SWE-bench Pro | 200 | 79 | 1,946 | 5 |
| `laguna_verified` | Laguna-XS.2 | SWE-bench Verified | 488 | 321 | 6,922 | 18 |
| `laguna_multilingual` | Laguna-XS.2 | SWE-bench Multilingual | 296 | 181 | 5,624 | 13 |
| `laguna_pro` | Laguna-XS.2 | SWE-bench Pro | 200 | 139 | 2,735 | 8 |
| `devstral_verified` | Devstral-Small-2-24B | SWE-bench Verified | 488 | 295 | 8,154 | 14 |
| `devstral_multilingual` | Devstral-Small-2-24B | SWE-bench Multilingual | 296 | 132 | 5,542 | 10 |
| `devstral_pro` | Devstral-Small-2-24B | SWE-bench Pro | 200 | 107 | 4,227 | 7 |
| `nemotron_verified` | Nemotron-3-Ultra | SWE-bench Verified | 488 | 337 | 2,833 | 18 |
| `nemotron_multilingual` | Nemotron-3-Ultra | SWE-bench Multilingual | 296 | 175 | 2,642 | 13 |
| `nemotron_pro` | Nemotron-3-Ultra | SWE-bench Pro | 200 | 134 | 1,608 | 9 |
| **Total** | | | **3,936** | **2,231** | **47,989** | **133** |

One run per task and model. We keep only tasks whose reference patch passes the benchmark tests in our evaluation
environment: 488 SWE-bench Verified tasks, 296 SWE-bench Multilingual tasks, and a random sample of 200 SWE-bench Pro
tasks. "Solved" counts runs whose submitted patch passes the official tests.

## Files

```
data/<split>/trajectories/part-NN.parquet   one row per task
data/<split>/patches/part-NN.parquet        one row per distinct patch
```

Each table is stored in several Parquet parts so that every file stays under 8 MB. Reading the folder returns the whole
table.

```python
import json
import pyarrow.parquet as pq

traj = pq.read_table("data/qwen3coder_verified/trajectories")      # all parts of the folder
patches = pq.read_table("data/qwen3coder_verified/patches")

row = traj.slice(0, 1).to_pylist()[0]
steps = json.loads(row["trajectory"])                               # list of steps
print(row["instance_id"], row["first_correct"], row["stop"], len(steps))
```

`pandas.read_parquet("data/qwen3coder_verified/trajectories")` reads the same folder into a data frame.

## `trajectories`: one row per task

| Field | Description |
|---|---|
| `instance_id` | benchmark task id |
| `model`, `benchmark`, `framework` | the setting |
| `run` | step limit and context window of the run |
| `first_edit` | first step whose patch differs from the initial repository |
| `first_correct` | F: first step whose patch passes the official tests (null if none) |
| `stop` | S: number of steps the agent ran |
| `outcome` | how the run ended: `finished` (the agent stopped on its own), `step_limit`, `stuck`, `context_full` or `time_limit` |
| `finished` | `outcome == "finished"` |
| `resolved` | the submitted patch passes the official tests |
| `step_patch_ids` | `patch_id` of the patch saved after each step; index 0 = step 1 (null: empty patch) |
| `final_patch_id` | `patch_id` of the submitted patch |
| `task_prompt` | the first user message (task instructions and issue) |
| `trajectory` | JSON list of steps (see below); null when no conversation log exists |
| `trajectory_complete` | `trajectory` holds all `stop` steps |

A **step** is one model response with the tool calls it makes. Each element of `trajectory`:

```json
{"step": 21,
 "message": "text the model wrote",
 "reasoning": "reasoning content, when the model returns it",
 "tool_calls": [{"tool": "file_editor", "arguments": "{\"command\": \"str_replace\", ...}"}],
 "observations": ["tool output, one entry per tool call"]}
```

Termination lag is `stop - first_correct`; normalized termination lag is `(stop - first_correct) / stop`. The paper
reports their medians over runs that are `resolved` and have a `first_correct` step.

## `patches`: one row per distinct patch

| Field | Description |
|---|---|
| `instance_id` | benchmark task id |
| `patch_id` | id referenced by `step_patch_ids` and `final_patch_id` |
| `patch` | `git diff` of the repository against the task's base commit |
| `resolved` | the patch passes the official tests (a test run that timed out counts as not passing) |
| `dependency_files_removed` | number of files under dependency folders the agent installed inside the repository (`vendor/bundle`, `.venv`, `venv`, `node_modules`, `site-packages`) removed from the stored patch; the grade is for the full patch |

Patches were recorded between the agent and the model server, before each model request, without touching the agent's
repository. The agent never saw the grades. Patches contain every changed file, including scripts the agent created
(for example reproduction scripts).

## License

CC BY 4.0. Benchmark task content (issue texts, repositories, tests) remains under the licenses of its original authors.
