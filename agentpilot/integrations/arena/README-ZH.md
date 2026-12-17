**简体中文** | [English](README.md)

# 使用 Arena 配置 AgentPilot

先完成[仓库安装](../../../README.md#quick-start-harness)，然后在仓库根目录按以下四个步骤操作。该工作流需要 Linux、Docker 和 bubblewrap（`bwrap`）；它使用一个 coding worker 来改进运行在 AIME 或 Terminal-Bench 2.1 上的 Harbor agent。

<a id="worker"></a>

## ① 连接你的 worker

```bash
mkdir -p runs/my-agent
```

把你在 [worker 配置](docs/workers.md)中做出的选择保存为 `runs/my-agent/worker.toml`。该 worker 负责编辑程序代码；它可以使用你的 harness 已有的模型/登录，也可以使用 OpenRouter 之类的 provider。

<a id="program"></a>

## ② 准备你的程序与任务

如果你还没有初始程序或评估，可以使用可选的 [preparation worker](docs/preparation.md)。它会找到或适配缺失的输入并返回结构化的交接结果；其他任务则使用该文档中描述的自定义环境路线。

本工作流改进的是 Harbor/Terminus 2 程序。请把它的可编辑 checkout 与受信任的 evaluator 分开存放：

```bash
git clone https://github.com/harbor-framework/harbor.git runs/my-agent/harbor
git -C runs/my-agent/harbor checkout --detach 7db020ba5a5ceee918351dd8fc374d4d60bad442
uv sync --project runs/my-agent/harbor --package harbor --no-dev --locked --python 3.12
git clone --no-hardlinks runs/my-agent/harbor runs/my-agent/program
```

如果你已有 Harbor 程序，跳过最后一条命令，并在下文的 `--program` 中填入其路径。配置之前请先 commit 它的变更。如需复用已有的 evaluator checkout，可在 `--harbor` 中提供其路径。

| 任务 | 准备工作 |
| --- | --- |
| AIME 2024+2025 | 已内置 60 个任务和[任务划分](src/agentpilot_arena/aime/data/split.example.json)；步骤 ③ 构建任务镜像。 |
| Terminal-Bench 2.1 | 先完成[任务与镜像准备](docs/tb21.md)，再继续 ③。 |

<a id="policy"></a>

## ③ 选择 policy 与模型

从 Textual Policy Learning（`policy.method = "memory"`）开始，它在保持语言模型权重固定的情况下，从评估反馈中把可复用的经验教训学习进 Policy Memory。把 `OPENROUTER_API_KEY` 放入仓库根目录的 `.env`，然后把 `vendor/model-id` 替换为一个支持工具调用与结构化响应的 OpenRouter 模型。该模型服务于 proposer、direction ranker、memory summarizer 和任务求解器；你的 worker 则沿用 ① 中的配置。运行对应你的 benchmark 的命令。

研究命令会在某个角色的 API 凭据缺失时，自动复用你 worker 的模型/登录来执行 proposer、ranker 或 summarizer 角色。即使已有可用的共享 API key，仍想让这三个角色全部使用 worker，可在步骤 ④ 的研究命令中加上 `--proposer-access worker --policy-access worker`。任务求解器仍使用其 API 配置。参见 [worker 登录复用](docs/workers.md#reuse-the-worker-for-proposer-and-policy-calls)。

**AIME：**

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-setup \
  --benchmark aime \
  --output runs/my-agent \
  --program runs/my-agent/program \
  --harbor runs/my-agent/harbor \
  --worker-config runs/my-agent/worker.toml \
  --model vendor/model-id \
  --cell-max-cost-usd 2
```

**Terminal-Bench 2.1：**

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-setup \
  --benchmark tb21 \
  --output runs/my-agent \
  --program runs/my-agent/program \
  --harbor runs/my-agent/harbor \
  --worker-config runs/my-agent/worker.toml \
  --model vendor/model-id \
  --cell-max-cost-usd 2 \
  --tasks runs/my-agent/tb21/tasks \
  --verifier-authority runs/my-agent/tb21/cache/build/offline-verifier-authority.json \
  --docker-inner-address-pool base=10.128.0.0/12,size=24
```

这一步会生成 `runs/my-agent/runtime.toml`，期间不会发起模型调用。对于 Terminal-Bench，请选择一个未被你的 Docker 网络占用的地址池。`--cell-max-cost-usd` 设置 benchmark 任务的成本阈值；进行中的调用可能超出该值。coding worker 使用其 ① 中的自有配置。

### 可选的配置捷径

对于小规模的 Terminal-Bench 运行，可在上面的 TB2.1 setup 命令后追加 `--tb2-split 4 4`。这会取每个打包开发组中的前四个任务，并保持 held-out 组不变。B 内的采样上限会相应调整为新的规模。省略该选项则保留原来的 16 和 24 个任务。更改划分时请使用全新的输出目录。

两个 setup 命令都接受 `--proposer-model`、`--ranker-model`、`--summarizer-model` 和 `--solver-model`。例如，使用 `--model vendor/default --solver-model vendor/solver` 可以只修改任务求解器。未指定的角色继承 `--model`。worker 设置以及研究命令的 worker 访问选项仍然适用。

如需其他设置，请在步骤 ④ 之前编辑生成的 TOML。[配置参考](../../configs/README.md#policy)列出了各字段。UCB-based Policy Learning（`policy.method = "ucb"`）改为更新结果统计而非文本经验教训，需要经过校准的 policy 配置，其说明见该文档。

<a id="run"></a>

## ④ 开始改进

收集起始程序在可见任务上的结果：

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-baseline \
  --config runs/my-agent/runtime.toml \
  --output runs/my-agent/baseline \
  --env-file .env --execute \
  --budget-usd 50 --cell-allowance-usd 0.25 \
  --task-pool runs/my-agent/task-pool
```

然后开始改进：

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-research \
  --config runs/my-agent/runtime.toml \
  --evidence runs/my-agent/baseline/packet \
  --output runs/my-agent/search \
  --env-file .env --execute \
  --budget-usd 250 --call-allowance-usd 0.50 --cell-allowance-usd 0.25 \
  --task-pool runs/my-agent/task-pool
```

这些命令会发起模型调用，示例预算分别为初始评估 50 美元、研究 250 美元（两者相互独立）。请根据你的实际工作负载设置这些预算和每次调用的预留估计；它们既不是价格估计，也不是对进行中调用的硬性上限。两条命令默认每次处理一个 benchmark 任务。

<a id="results"></a>

查看进度与结果：

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-webui --research-root runs/my-agent/search --serve
```

打开打印出的 URL。结果还会以 `session-result.json` 和 `accepted-artifacts.json` 的形式保存在 `runs/my-agent/search` 中。中断之后，保持配置与输出不变，用 `--resume` 重新运行研究命令即可。[高级选项](docs/research.md)。

开发者参考：[核心环境接口](../../docs/environment-adapters.md)。
