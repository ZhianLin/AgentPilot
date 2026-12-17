**简体中文** | [English](browsecomp-plus.md)

# 运行 BrowseComp-Plus

先完成 [Arena 安装](../../README.md#quick-start-arena)，然后在 `arena/` 下运行这些命令。默认候选是所提供参考 runner 使用的一个 prompt，不需要 Harbor。

## ① 准备数据与依赖

安装 extra 并选择 Java 21 或更高版本；Pyserini 0.44.0 无法使用 Java 17：

```bash
uv sync --locked --extra browsecomp-plus
java -version
```

在候选工作区之外提供以下匹配的资源：

- 官方的 830 行目录（catalog）JSONL，混淆版或明确解密版。
- 对应的语料库（corpus）JSONL，包含 `docid`、`text` 与 `url`。
- 由该语料库构建的 Lucene 索引。

Arena 不会下载私有数据，也不会构建索引。启动时会在冻结运行之前检查数据、索引与分词器。

## ② 配置实验

替换下方的目录路径、来源摘要与选定的 A 任务 ID。在开始运行之前确定 A 任务、B 采样数量与采样种子：

```bash
uv run --no-sync python -m rsi_arena.benchmarks.browsecomp_plus.operator render \
  --template examples/browsecomp-plus.toml.template \
  --output runs/browsecomp-plus/experiment.toml \
  --catalog /trusted/browsecomp-plus/catalog.jsonl \
  --catalog-format official-obfuscated-jsonl \
  --campaign-id browsecomp-plus-formal \
  --cell-id browsecomp-plus-codex \
  --method codex \
  --source-reference sha256:REPLACE_WITH_OFFICIAL_SOURCE_DIGEST \
  --held-out-identity browsecomp-plus-official-held-out \
  --a-task-id QUERY_ID_SELECTED_BEFORE_THE_RUN \
  --sample-size 32 \
  --sampling-seed 20260903
```

编辑 `runs/browsecomp-plus/experiment.toml`：填入 catalog/corpus/index 路径以及外层模型、solver 模型与 judge 模型。将 `OPENROUTER_API_KEY` 放入仓库根目录的 `.env`，然后校验配置：

```bash
uv run --no-sync python -m rsi_arena.benchmarks.browsecomp_plus.operator validate \
  --experiment runs/browsecomp-plus/experiment.toml \
  --catalog /trusted/browsecomp-plus/catalog.jsonl \
  --catalog-format official-obfuscated-jsonl
```

渲染会冻结开发/-held-out 划分，且不暴露答案或 held-out ID。渲染与校验不会调用模型。

## ③ 创建候选

在一个新的或空的输出目录中创建 prompt 候选：

```bash
uv run --no-sync python -m rsi_arena.benchmarks.browsecomp_plus.operator prepare-candidate \
  --output runs/browsecomp-plus/candidate
```

worker 可以改进 `inner_prompt.txt`。保留模板中的 `python:browsecomp_agent:run` 引用：受信任的 runner 负责检索以及必需的结构化 `submit_answer` 响应。

## ④ 运行

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline launch \
  --baseline codex \
  --experiment-toml runs/browsecomp-plus/experiment.toml \
  --run-root runs/browsecomp-plus/run \
  --workspace-root runs/browsecomp-plus/candidate
```

要继续被中断的运行：

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline resume \
  --baseline codex \
  --run-root runs/browsecomp-plus/run
```

更改数据、索引、分词器或 runner 都需要一次新的运行。对于被选出的最终候选，使用[held-out 评估](../README.md#run-held-out-evaluation)，并传入本次运行的目录与候选 ID。

<details>
<summary>可选：Terminus-2 或多 benchmark</summary>

对于 Terminus-2 候选，请使用 `benchmark_runtime.inner_agent.ref = "builtin:terminus-2"`、包含该包的 candidate checkout、固定的 Harbor 运行时、本地 DIND Unix socket 以及所需的不可变任务镜像。

混合 cell 使用一个共享的 `CampaignFreeze` 和一个有序的 `cells.<cell>.benchmarks` 列表。请用 `CampaignConfig`、`DatasetBoundary`、`freeze_development_set`、`freeze_held_out_set_for_evaluator` 与 `CampaignFreeze.create` 来构建它；不要拼接各自独立冻结的实验。它唯一的 inner-agent 引用必须支持该 cell 中的每一个 benchmark。

</details>
