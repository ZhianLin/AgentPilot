**简体中文** | [English](environment-adapters.md)

# 核心环境接口参考

本参考面向实现 AgentPilot 环境绑定（environment bindings）的开发者。通过这些接口接入一个基准测试，需要实现任务来源（task source）、动作执行器（action runner）、评估计划（evaluation plan）与结果集成（result integration）。现有可运行工作流与编码 worker 的配置见 [AIME/Terminal-Bench 配置指南](../integrations/arena/README.md)。

如果初始程序或评估缺失，[准备工作流](../integrations/arena/docs/preparation.md)可以找到可复用的输入，并检查现有的 adapter。当不存在兼容的 adapter 时，实现这些绑定是一项独立的开发任务；仅靠准备流程无法启动正式循环。

在通过[快速开始](../../README-ZH.md#quick-start)克隆仓库后，从仓库根目录安装核心：

```bash
uv sync --project agentpilot --locked --python 3.12 --extra providers
```

如需离线冒烟测试，可使用合成示例（需要 Git）。它的结果与成本均为模拟：

```bash
mkdir -p agentpilot/runs
uv run --project agentpilot --no-sync agentpilot run --config agentpilot/configs/synthetic.example.toml --run-id example --batch-id example-1 --rounds 2
```

`native` / `provider` worker 选项目前已接入 Arena 研究工作流。自定义核心 adapter 需要自带动作执行器；仅设置这些 worker 选项并不会自动创建一个。

## Adapter 接口

将 `environment.factory` 设置为一个可导入的调用对象，例如 `my_adapter:create_dependencies`。AgentPilot 会以 `AppConfig` 调用它；它返回 `AssemblyDependencies`，其中包含一个 `ProviderRegistry`、一个环境工厂，以及一个可选的 UCB 语义校准包。

环境工厂为每个批次接收一个 `BatchAssemblyContext`，并返回 `Environment`：

| 必需字段 | 职责 |
| --- | --- |
| `search_inputs` | 一个 `DurableSearchInputSource`，用于暴露程序与已记录的结果。通过 `CanonicalSearchReadModelWriter` 播种初始程序与基线。 |
| `action_runner` | 一个 `ActionRunnerBinding`，在活跃执行租约（execution lease）下运行 worker 与评估。 |
| `evaluation_plan_freezer` | 在动作执行前冻结任务与配对测量。 |
| `effectiveness_rule` | 判定测量到的改动是否有效。 |
| `trace_store` | 与运行绑定的 `TraceStore`，为每个可选择的程序持久化 Visible-A trace 捕获与清单（manifest）。 |
| `definition_reader` | 从所选父版本的不可变源码快照中读取定义。 |

UCB 还需要兼容的 embedding 提供方、校准（calibration）、邻域谓词（neighborhood predicates）与适用性构建器（applicability builder）。[合成 adapter 示例](../src/agentpilot/examples/synthetic_adapter.py)展示了完整的接口；它对外部 worker 与模型使用确定性的替代实现。确切的类型定义见 [bindings.py](../src/agentpilot/app/bindings.py)。

## 运行已实现的 Adapter

实现 adapter 并使其包在 AgentPilot 环境中可导入之后，把 [Textual Policy Learning 模板](../configs/memory.template.toml)复制为 `agentpilot/configs/my-agent.toml`。替换所有 `REPLACE_ME` 值，设置你的工厂与模型配置（model profiles），并在 `.env` 中提供所需的凭据。字段说明见[配置参考](../configs/README.md)。

在仓库根目录下，使用模板的默认输出路径：

```bash
mkdir -p agentpilot/runs
uv run --project agentpilot --no-sync agentpilot run --config agentpilot/configs/my-agent.toml --env-file .env --run-id my-run --batch-id batch-1 --rounds 2
```

新的运行请使用全新的 run 与 batch ID。要继续被中断的批次，请保留其配置与 ID；参见 [campaigns 与断点续跑](../configs/README.md#campaigns-and-resume)。

## 校准开放式评估

当现有版本（incumbent）通过了全部检查时，更弱的版本可能也能通过。adapter 可以在已完成的批次之间使用 [calibrate_evaluation](../src/agentpilot/evaluation/open_ended.py) 来寻找这类缺口。该函数接收一个不可变的工件 ID 与一个目标（goal）。首次调用时，adapter 负责设计任务与维度。后续调用可以复用同一套已冻结的测试套件。

```python
from agentpilot.evaluation.open_ended import calibrate_evaluation

result = calibrate_evaluation(
    goal,
    incumbent_id,
    adapter,
    suite=previous_suite,  # None on the first call
    positive_controls=equivalent_ids,  # optional, independently prepared alternatives
    max_challenges=2,
    max_revisions=1,
)
```

在受信任的环境中实现 `CalibrationAdapter` 的四个方法。

1. `design` 为每个任务把一个开发用例与一个不同的验证用例配对。在每个规格说明中包含评分规则与全部输入，或使用指向它们的不可变引用。
2. `evaluate` 针对某个版本运行每个用例。每个任务返回一个布尔值。遇到缺失证据、基础设施错误或无效测量时应抛出异常。
3. `challenge` 基于目标、现有版本与开发用例构造一个貌似合理的回归。它可以弃权（abstain）。只有同一任务在两侧都失败，才能证明当前套件已经能检测出该回归。
4. `review` 独立检查该改动是否损害了原始目标。它返回对缺口的描述或弃权。确认的缺口会回到 `design`，且不携带反例或私有验证输入。

提案必须保留所有此前的判定。每个新增任务必须在现有版本与每个等价对照上通过，并在挑战者上失败，且两侧一致。只有开发侧反馈才能触发修订。首个通过开发侧的提案获得一次验证机会。被拒绝的提案不会影响当前生效的套件。

`result.saturated` 报告现有版本是否通过了当前生效的检查。`result.has_unresolved_gaps` 标记"提案检查被拒绝"的已确认缺口。检查 `result.attempts` 可以了解弃权与其他结果。通过分数或有界搜索都无法证明套件是完备的。

保持套件、对照与尝试记录私有。给每位作者、审查者与判定者隔离的上下文。adapter 负责对判定者隐藏版本标签、强制执行拆分隔离，并持久化观察结果与提供方回执以便回放。只向 solver 暴露 `result.suite.development`。如果 `suite_id` 发生变化，请使用新的评估兼容键开始一次新的运行，并在同一套件上重新测量候选。不要修改进行中的计划、跨套件复用分数、把对照纳入归档，或因 solver 修改评估而授予 Effectiveness。封存的保留集（sealed holdouts）不参与此循环。

<a id="try-the-text-example"></a>

### 试试文本示例

[文本 adapter 示例](../src/agentpilot/examples/open_ended.py)会生成一篇短文档，设计一个初始配对任务，并尝试一次挑战（最多一次开发修订）。它使用相互独立的结构化 completion 请求，并在内存中缓存用例判定。这个独立示例会产生付费的模型调用，并把目标与生成的文本发送给所配置的提供方。请使用支持结构化 Chat Completions 的模型，并在环境中设置 `OPENAI_API_KEY` 与 `MODEL`。将 `INPUT_USD` 与 `OUTPUT_USD` 设为你的每百万 Token 参考价格。当提供方返回 Token 计数而不含价格时，adapter 会使用这些费率进行成本核算。

```bash
uv run --project agentpilot --locked --extra openai python -m agentpilot.examples.open_ended \
  --model "$MODEL" --usd-per-million "$INPUT_USD" "$OUTPUT_USD" \
  "Help a first-time attendee prepare for a book club discussion"
```

示例会打印文本、公开任务、饱和状态与校准结果。它不会启动 solver 批次，也不会更改默认评估策略。
