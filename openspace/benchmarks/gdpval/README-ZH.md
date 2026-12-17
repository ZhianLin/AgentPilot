**简体中文** | [English](README.md)

# GDPVal 基准测试

用于评估 OpenSpace 在 [GDPVal](https://huggingface.co/datasets/openai/gdpval)（覆盖 9 个行业、44 种职业的 220 个职业任务）上表现的基准测试。通过将每个任务运行两次，衡量 skill 积累带来的 token 节省：

- **Phase 1** — 冷启动。任务按顺序运行，skill 逐步积累。
- **Phase 2** — 热启动。使用完整的 Phase 1 skill 库重新运行所有任务。

评估采用 [ClawWork](https://github.com/HKUDS/ClawWork) 的 LLM evaluator（相同的 rubrics、相同的 0.6 payment cliff）。

## 项目结构

```
parent/
├── OpenSpace/                   ← this repo
│   └── benchmarks/gdpval/       ← this directory
└── ClawWork/                    ← required
    ├── eval/meta_prompts/       ← evaluation rubrics
    └── livebench/data/agent_data/  ← ClawWork agent results (for leaderboard)
```

## 环境准备

```bash
pip install -e . && pip install datasets
git clone https://github.com/HKUDS/ClawWork.git ../ClawWork
pip install -r benchmarks/gdpval/requirements-eval.txt
export OPENROUTER_API_KEY="sk-or-..."
export EVALUATION_API_KEY="sk-..."
```

## 运行

```bash
python -u -m benchmarks.gdpval.run_benchmark \
  --task-list benchmarks/gdpval/tasks_50.json \
  --model openrouter/qwen/qwen3.5-plus-02-15 \
  --use-clawwork-productivity \
  --clawwork-root ../ClawWork \
  --resume
```

关键参数：`--phase1-only`、`--phase2-only`、`--no-eval`、`--concurrency N`、`--max-tasks N`、`--prefetch-only`、`--dry-run`。

## 包含的数据

```
skills/                        # evolved skills
.openspace/openspace.db        # skill & tool quality DB (auto-generated during evolution)
```

`skills/` 包含 evolution 产出的完整 skill 库 —— 每个子目录保存一个 `SKILL.md`。`.openspace/openspace.db` 记录各次基准运行积累下来的 skill lineage、工具质量记录与执行分析。

## 输出

```
results/<run_name>/
├── phase1_results.jsonl      # per-task Phase 1
├── phase2_results.jsonl      # per-task Phase 2
├── comparison.jsonl          # Phase 1 vs Phase 2 deltas
├── summary.json              # aggregate statistics
├── skills_snapshot.json      # skills after Phase 1
├── config.json               # run config
├── workspace/                # agent working directories
└── recordings/               # execution trajectories
```

## 分析

```bash
python -m benchmarks.gdpval.calc_subset_performance
```

该命令会生成 leaderboard（OpenSpace 与 ClawWork 各 agent 的对比）、正面对比（head-to-head）以及 token 节省明细。

## 任务列表

- **[`tasks_50.json`](tasks_50.json)** — 50 个任务 ID（GDPVal-220 的确定性子集）。
- **[`tasks_50_full.jsonl`](tasks_50_full.jsonl)** — 从 [HuggingFace](https://huggingface.co/datasets/openai/gdpval) 下载的完整任务数据。每行一个 JSON 对象，包含全部原始字段（`task_id`、`sector`、`occupation`、`prompt`、`reference_files`、`reference_file_urls`、`rubric_json` 等）。覆盖全部 9 个行业与 44 种职业。
