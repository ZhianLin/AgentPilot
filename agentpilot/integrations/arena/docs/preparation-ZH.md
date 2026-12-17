**简体中文** | [English](preparation.md)

# 准备输入并继续 AgentPilot

当初始程序或评估缺失时使用本步骤。复用兼容的输入与已实现的 adapter；仅凭数据集或测试命令并不构成可运行的 AgentPilot 环境。通用 adapter 开发是另一项独立任务。已有可用配置时，可按常规的[安装与运行指南](../README.md)继续。

## 使用当前 agent 进行准备

在已安装的[集成环境](../../../../README.md#quick-start-harness)中，生成准备提示词（preparation prompt）：

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-prepare \
  --goal "Prepare the starting program and comparable evaluation for the actual task" \
  --output runs/my-agent/preparation
```

如已有现成输入，可追加 `--program /path/to/program` 或 `--eval /path/to/evaluation`。阅读生成的 `prompt.md`，并用当前编码 agent 完成其中要求。保持所提供的输入不变；将适配改动放入独立的工作区。复用合适的干净程序 revision，并保留用户的修改与提交限制。如果所需的 revision 或 adapter 不可用，应记录缺失的前置条件，而不是悄悄创建 commit 或更改任务。

要将准备工作委托给已配置好的 worker，可追加 `--worker-config /path/to/worker.toml --execute`，以及可选的已配置 `--env-file`。这只会发起一次 worker 调用，不会启动改进流程。worker 的费用仍由外部结算，其预留额度既不是硬性上限，也不是经过核实的账单。当由当前 agent 自己准备输入时，无需单独的 worker。

使用全新的 `--output`；已存在的目录不会被覆盖，失败的 worker 调用也不会自动重试。保留有用的文件，并在检查前完成同一交付物：

```bash
uv run --project agentpilot/integrations/arena --no-sync agentpilot-arena-prepare \
  --check runs/my-agent/preparation/prepared.json
```

## 交付物与就绪状态

| 文件 | 用途 |
| --- | --- |
| `prompt.md`、`request.json` | 准备说明与原始请求。 |
| `prepared.json` | 程序 revision、评估路线、产物路径与来源信息，或受阻结果。 |
| `PREPARATION.md` | 安装过程、实际冒烟命令/日志、指标与对比协议、缺失配置以及 runner 调用方式。 |
| `worker-result.json` | 委托准备的诊断信息与外部计费记录。 |

`agentpilot-preparation/v1` 交接格式将评估资源保留在可编辑程序之外。路径相对于 manifest 所在目录解析。`--check` 校验文件、Git 身份与配置结构；它不会执行 adapter，也不为 adapter 作认证。

在开始改进之前，核实已实现的 adapter 使用的是目标程序与评估器，且二者当前的身份标识与实际冒烟结果一致。评估必须通过有意义的用例、可对比的输入与正确性约束来度量用户的目标；噪声较大的指标需要适当增加重复次数。普通正确性测试不能证明加速效果。保留 adapter 既有的 development/comparison/held-out 协议。

Arena baseline 标记为 `complete` 时也可能包含无效采集。请检查测量数据与诊断信息：有效的错误答案或零分是可用证据；未解决的测量装置故障可能使预期的对比无法度量。未知费用保持未知，绝不能当作零。确保既有的 provider、worker、环境与已授权预算均可用。research runner 可以[复用 worker 登录](workers.md#reuse-the-worker-for-proposer-and-policy-calls)来发起 proposer 与 Memory policy 调用；任务评估与 UCB embeddings 仍需要各自已配置的 provider。

## 进入真正的 runner 继续

当输入与前置条件在用户请求范围内均已就绪时，当前 agent 必须调用已配置的 AgentPilot runner，而不是仅仅打印一条命令或继续自己的优化循环。方向选择、worker 调度、评估与 policy 反馈均由 AgentPilot 负责。如果无法确认就绪，应报告准备未完成及具体缺失的前置条件。

对于在 AIME 或 Terminal-Bench 2.1 上运行的 Harbor/Terminus 2，使用 `evaluation.kind = "arena_setup"`。通过 `agentpilot-arena-setup --prepared /path/prepared.json` 导入交接物，并沿用[安装指南](../README.md#policy)中既有的 worker/model/environment 选择。然后执行其 [baseline 与 research 命令](../README.md#run)。复用匹配的既有 runtime/证据，而不是重复劳动。使用用户既有或已确定的预算；指南中的数额仅为示例，并非默认值。恢复 baseline 采集时使用相同参数与输出目录，恢复 research 时使用相同的 configuration/evidence/output 并加上 `--resume`。

对于使用**已实现** adapter 的其他任务，使用 `evaluation.kind = "core_config"`。此时[核心环境绑定](../../../docs/environment-adapters.md)必须已经提供程序种子注入（program seeding）、真实 worker 执行、冻结的成对评估与反馈。先将其安装到所选环境并运行文档中的冒烟检查，再执行核心命令：

```text
agentpilot validate-config --config /path/runtime.toml
agentpilot run --config /path/runtime.toml --run-id RUN --batch-id BATCH --rounds N
agentpilot resume --config /path/runtime.toml --batch-id BATCH
```

使用已配置的运行轮数与凭据。保留原始 batch 与配置以便恢复；全新的 ID 会开启一次新的运行。自定义核心 adapter 不会自动注册到内置的 Arena research CLI。如果不存在兼容的绑定，应交付受阻的 handoff，并说明所需的 adapter 开发工作。
