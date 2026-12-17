**简体中文** | [English](README.md)

# 使用 RSI Arena 评估学习能力

使用 RSI Arena 评估 AI 系统从反馈中学习、提升任务表现并泛化到未见任务的能力。协议、实验设置与结果详见[评估学习能力：协议与结果](docs/evaluation.md)。

<a id="supported-benchmarks"></a>

## 支持的 benchmark

Arena 复用以下 benchmark 来衡量学习进展与泛化能力。

| 领域            | Benchmark              | 上游                                                                                                                                             |
| --------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 数学            | **AIME 2024+2025**     | [AIME 2024 数据](https://huggingface.co/datasets/Maxwell-Jia/AIME_2024) / [AIME 2025 数据](https://huggingface.co/datasets/yentinglin/aime_2025) |
| 编程 / 终端     | **Terminal-Bench 2.1** | [Terminal-Bench 2.1](https://github.com/harbor-framework/terminal-bench-2-1)                                                                     |
| 软件修复        | **SWE-bench Verified** | [SWE-bench](https://github.com/SWE-bench/SWE-bench)                                                                                            |
| 研究 / 浏览     | **BrowseComp-Plus**    | [BrowseComp-Plus](https://huggingface.co/datasets/Tevatron/browsecomp-plus)                                                                     |

<a id="supported-methods"></a>

## 支持的方法

Arena 独立于 AgentPilot 运行，允许外部方法使用其评估接口，同时保留各自的改进策略。

| 类别                     | 方法                                                                                                                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| AgentPilot               | **基于 UCB 的策略学习 / 文本策略学习**                                                                                              |
| Agentic coding 基线      | [Codex](https://github.com/openai/codex) / [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)                      |
| 进化基线                 | [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) / [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) |

UCB 与 Textual 使用 [AgentPilot 集成](#agentpilot-integration)。两者都在保持语言模型权重不变的情况下从反馈中学习改进策略：UCB 更新结果统计量，Textual 修订存储在 Policy Memory 中的可复用经验。下文的直接启动步骤涵盖外部基线。

<a id="agentpilot-integration"></a>

在使用 AgentPilot？请遵循 [AgentPilot 设置指南](../agentpilot/integrations/arena/README.md)。本页通过 Arena 直接运行其他搜索方法。

<a id="quick-start"></a>

先完成 [Arena 安装](../README.md#quick-start-arena)，然后从仓库根目录进入 `arena/`：

```bash
cd arena
```

以下所有命令均在 `arena/` 目录下执行。

<a id="public-formal-experiment-configs"></a>

## ① 选择 benchmark 并准备程序

选择以下路线之一：

| Benchmark | 下一步 |
| --- | --- |
| AIME | 继续下文。 |
| Terminal-Bench 2.1 | [准备任务镜像](docs/tb21-offline-verifier.md)，然后继续下文。 |
| SWE-bench Verified | 遵循其完整的[准备 → 配置 → 运行指南](docs/swe-bench-verified.md)。 |
| BrowseComp-Plus | 遵循其完整的[准备 → 配置 → 运行指南](docs/browsecomp-plus.md)。 |

其余步骤涵盖 AIME 与 Terminal-Bench。所提供的配置各运行十个候选：

| 方法 | AIME | Terminal-Bench 2.1 |
| --- | --- | --- |
| Codex | [codex-aime.toml](examples/codex-aime.toml) | [codex-tb21.toml](examples/codex-tb21.toml) |
| DSH | [dsh-aime.toml](examples/dsh-aime.toml) | [dsh-tb21.toml](examples/dsh-tb21.toml) |
| OpenEvolve | [openevolve-aime.toml](examples/openevolve-aime.toml) | [openevolve-tb21.toml](examples/openevolve-tb21.toml) |
| ShinkaEvolve | [shinkaevolve-aime.toml](examples/shinkaevolve-aime.toml) | [shinkaevolve-tb21.toml](examples/shinkaevolve-tb21.toml) |

<a id="prepare-harbor-and-the-initial-candidate"></a>

### 准备 Harbor 与初始候选

示例需要两个独立的 checkout：`harbor/` 运行受信任的评估器，`candidate-template/` 包含待改进的程序。按所提供配置使用的修订准备它们：

```bash
git clone https://github.com/harbor-framework/harbor.git harbor
git -C harbor checkout --detach 7db020ba5a5ceee918351dd8fc374d4d60bad442
uv sync --project harbor --package harbor --no-dev --locked --python 3.12

git clone https://github.com/harbor-framework/harbor.git candidate-template
git -C candidate-template checkout --detach 7db020ba5a5ceee918351dd8fc374d4d60bad442

test -x harbor/.venv/bin/harbor
test -x harbor/.venv/bin/python
test -f candidate-template/src/harbor/agents/terminus_2/terminus_2.py
```

对于已有的 checkout，请核对其修订而不是重新克隆。若要使用其他位置，请修改 `benchmarks.config.adapter`（AIME）或 `benchmarks.config.backend`（Terminal-Bench）下的 `trusted_harbor_root`，并修改启动命令中的 `--workspace-root`。相对路径从 `arena/` 解析。

<a id="configure-method"></a>

## ② 配置方法

将 `OPENROUTER_API_KEY` 放入仓库根目录的 `.env`；运行命令通过 `--env-file ../.env` 加载它。从 Codex × AIME 开始：

```bash
cp examples/codex-aime.toml experiment.toml
command -v codex
command -v bwrap
```

对于 Codex × Terminal-Bench，改为复制 `examples/codex-tb21.toml`，并将已有的 `benchmarks.config.backend.offline_verifier_authority_path` 设置为 `tb21-closure-cache/build/offline-verifier-authority.json`。使用与镜像准备期间相同的 Docker socket，并在步骤 ③–④ 中选择单独的运行目录，例如 `runs/codex-tb21`。

检查 `experiment.toml` 中的模型与运行时路径，并安装所选方法的 CLI。Codex 不需要额外的 Python 依赖组。对于其他方法，请添加对应的依赖组：

| 选择 | Extra |
| --- | --- |
| DSH | `dsh-baseline` |
| OpenEvolve | `openevolve-baseline` |
| ShinkaEvolve | `shinka-baseline` |

例如，使用 `uv sync --locked --python 3.12 --extra openevolve-baseline` 安装 OpenEvolve 依赖。重复 `--extra` 可组合多个选择。

示例未设置美元限额。尝试次数与超时仍然生效。若启用，`cell_budget.max_cost_usd` 会拒绝超支的结果并停止后续 provider 调用；进行中的调用可能超出该限额。

<a id="run"></a>

## ③ 运行

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline launch \
  --baseline codex \
  --experiment-toml experiment.toml \
  --run-root runs/codex-aime \
  --workspace-root candidate-template
```

这会启动模型调用与 benchmark 任务。若要使用其他提供的配置，请使用与其匹配的 `--baseline`：`codex`、`dsh`、`openevolve` 或 `shinkaevolve`。单独的 `rsi-arena launch` 命令用于定义了 `baseline.command` 的自定义方法。

<a id="results"></a>

## ④ 查看或恢复

要按 optimizer、task harness 与 judge 检查记录到的 token 用量，请针对你提供给 Web UI 的
同一个 Arena 运行目录运行这条只读报告。

```bash
uv run --no-sync rsi-arena-usage --run-root runs/codex-aime
uv run --no-sync rsi-arena-usage --run-root runs/codex-aime --json
```

表格把记录到的输入与输出 token 只累加一次。短横线表示未知。
不完整的记录将其已知值计入观测小计。在 JSON 中，
空组或不完整记录的 `total_tokens` 保持为 null。缓存与
thinking 字段单独展示。统计仅覆盖本次运行的 usage ledger。
Arena 之外的调用或未入账的调用无法由本报告恢复。
该命令使用与 Web UI 相同的运行校验，且不需要模型调用。

要查看单个候选并对比多次运行，请启动 Web UI。

```bash
uv run --no-sync rsi-arena-webui --run-root runs/codex-aime
```

打开打印出的 URL 查看进度与结果。重复传入 `--run-root` 可对比多次运行。中断后，可恢复既有运行而无需重新加载其创建时的 TOML：

```bash
uv run --no-sync --env-file ../.env rsi-arena baseline resume \
  --baseline codex \
  --run-root runs/codex-aime
```

<a id="run-held-out-evaluation"></a>

### 可选：评估最终候选

搜索结束后，将 `candidate-...` 替换为交付的候选 ID：

```bash
uv run --no-sync --env-file ../.env python - <<'PY'
from rsi_arena import run_held_out_evaluation

run_held_out_evaluation(
    run_root="runs/codex-aime",
    candidate_id="candidate-...",
)
PY
```

在该调用中加入 `retry_inconclusive=True` 可仅重试无法判定（inconclusive）的任务。

### 其他集成

要接入其他搜索方法，请参考 [client API](src/rsi_arena/client.py)、[session API](src/rsi_arena/runner.py) 与[基线实现](src/rsi_arena/baselines/)。OpenEvolve 与 ShinkaEvolve 适配保留了其上游搜索算法；出处声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
