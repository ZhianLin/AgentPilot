**简体中文** | [English](swe-bench-verified.md)

# 运行 SWE-bench Verified

先完成 [Arena 安装](../../README.md#quick-start-arena)，然后在 `arena/` 下运行这些命令。提供官方的 500 任务 Harbor 格式数据集，并把下方的 `/path/to/...` 替换为本地路径。Docker、bubblewrap 与 Codex CLI 必须可用。

## ① 准备 Harbor 与数据集

安装 SWE extra 并准备独立的受信任 Harbor 与 candidate checkout。对于已有的 checkout，请核对固定（pinned）的修订而不是重新克隆：

```bash
uv sync --locked --extra swe-benchmark

git clone https://github.com/harbor-framework/harbor.git harbor
git -C harbor checkout --detach 7db020ba5a5ceee918351dd8fc374d4d60bad442
uv sync --project harbor --locked --python 3.12

git clone https://github.com/harbor-framework/harbor.git candidate-template
git -C candidate-template checkout --detach 7db020ba5a5ceee918351dd8fc374d4d60bad442
```

受信任 Harbor 修订的 tree 必须是 `03bea3ef9612a7381a2fa2f3955eaeb22324e9ff`。创建派生快照：

```bash
uv run --no-sync rsi-arena-swe-operator prepare-snapshot \
  --source-root /path/to/swe-bench-verified \
  --snapshot-root /path/to/swe-arena-derived
```

该快照冻结全部 500 个任务，并从 verifier 输入中移除参考补丁与维护者提示（hints）。镜像在下方单独准备。

## ② 准备选定的任务镜像

下面的示例评估两个开发任务。启动之前先准备好两个镜像；对你选定的任何其他任务（包括后续的 held-out 任务）重复这一步：

```bash
for task_id in django__django-11099 psf__requests-1142; do
  uv run --no-sync rsi-arena-swe-operator prepare-canary \
    --source-root /path/to/swe-bench-verified \
    --canary-root "/path/to/swe-arena-canary/$task_id" \
    --task-id "$task_id" \
    --harbor-root harbor \
    --candidate-root candidate-template \
    --pull-image \
    --build-images \
    --receipt "/path/to/swe-arena-canary/$task_id.json"
done
```

这一步下载镜像并检查离线 agent/verifier 运行时，不会调用模型。仅当所需镜像已经存在时才省略 `--pull-image`。保留模板所用的 inner-agent 选择 `builtin:terminus-2`。

## ③ 配置实验

渲染开发划分与 held-out 边界：

```bash
uv run --no-sync rsi-arena-swe-operator render \
  --template examples/swe-bench-verified.toml.template \
  --output runs/swe-canary/experiment.toml \
  --snapshot-root /path/to/swe-arena-derived \
  --harbor-root harbor \
  --campaign-id swe-bench-verified-canary \
  --cell-id codex-swe-canary \
  --method codex \
  --held-out-identity swe-bench-verified-held-out \
  --development-task-id django__django-11099 \
  --development-task-id psf__requests-1142 \
  --a-task-id django__django-11099 \
  --sample-size 1 \
  --sampling-seed 20260903
```

编辑 `runs/swe-canary/experiment.toml` 后再校验它：

- 替换外层模型、内层模型以及不可变内层模型修订（revision）的占位符。
- 设置外层模型实际的输入/输出价格，并检查 `budget_usd`。
- 将 `OPENROUTER_API_KEY` 放入仓库根目录的 `.env`。

```bash
uv run --no-sync --env-file ../.env rsi-arena-swe-operator validate \
  --experiment runs/swe-canary/experiment.toml \
  --snapshot-root /path/to/swe-arena-derived
```

保留任务特定的超时要求：Harbor 墙钟限制必须覆盖镜像构建、agent 执行、验证与清理。已被准入的任务可能超出搜索预算。

## ④ 运行

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline launch \
  --baseline codex \
  --experiment-toml runs/swe-canary/experiment.toml \
  --run-root runs/swe-canary/run \
  --workspace-root candidate-template
```

要继续被中断的运行：

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline resume \
  --baseline codex \
  --run-root runs/swe-canary/run
```

对于被选出的最终候选，使用[held-out 评估](../README.md#run-held-out-evaluation)，并传入本次运行的目录与候选 ID。
