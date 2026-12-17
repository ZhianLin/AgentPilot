**简体中文** | [English](README.md)

# 配置参考

安装与读取顺序请从[快速开始](../../README.md#quick-start)入手。本页描述核心 TOML 字段。未知的 framework 键会被拒绝；相对路径以 TOML 文件所在目录为基准解析。`environment.settings` 由其 adapter 负责校验。

模板：[Textual Policy Learning](memory.template.toml)、[UCB-based Policy Learning](ucb.template.toml)，以及一个可直接运行的[合成示例](synthetic.example.toml)。Textual 与 UCB 模板需要一个 adapter，且所有 `REPLACE_ME` 值都必须替换。

## Policy

两种方法都在保持语言模型权重固定的情况下学习用于改进 agent 的 policy。UCB-based Policy Learning 更新结果统计，并使用 KL-UCB 来平衡探索与利用。Textual Policy Learning 则更新存储在 Policy Memory 中的可复用经验教训。

| 表 / 字段 | 用途 |
| --- | --- |
| `policy.method` | 选择 `"memory"` 表示 Textual Policy Learning，或 `"ucb"` 表示 UCB-based Policy Learning。 |
| `policy.direction_slate_size` | 一个候选 slate 中的方向数量。 |
| `policy.max_planning_attempts` | 每个逻辑轮次允许的整 slate 替换次数上限。 |
| `policy.proposer` | 提出变更时的模型与调查限额。 |
| `policy.memory.ranker` | 使用 Policy Memory 对方向进行排序的模型；Textual 会选择排名第一的项。 |
| `policy.memory.summarizer` | 根据已完成的执行与评估反馈对 Policy Memory 进行提炼与修订的模型。 |
| `policy.memory.max_chars` | Policy Memory 的最大容量。 |
| `policy.semantic` | UCB embedding 模型、校准标识与匹配阈值。 |
| `policy.cooldown`, `policy.effectiveness`, `policy.neighborhood` | UCB 的重试、改进与探索规则。 |

在核心 batch runner 中，Textual 在整个 batch 期间使用一份冻结的 Policy Memory 快照。在 batch 的 action 落定之后，`MemorySummarizer` 会把先前的经验教训与提案、代码变更和评估结果合并为一份经过校验的总结；`SingleFileMemoryCarrier` 将其保存到该运行的 `memory.md`。更新后的经验教训会指导下一个 batch 的父任务、方向分配与提案选择决策。

异步的 Arena 研究工作流会在构建结果及其 B 对比落定时复用 `MemorySummarizer`。它把修订后的经验教训保存在 `research-policy/memory` checkpoint 中供后续决策使用，而无需等待整个搜索 batch 完成。

每个 completion profile 都会显式设置 `provider`、`model`、`max_output_tokens`、`temperature` 和 `disable_reasoning`；各 profile 之间不相互继承取值。provider 名称必须与 adapter 的 `ProviderRegistry` 匹配。对于 UCB，请使用 [UCB 模板](ucb.template.toml)中的 policy 表；embedding 维度、标识与阈值必须与一个受接受的校准 bundle 匹配。替换 policy 表时请保留现有的 environment 与 worker 设置，并在收集基线证据之前完成这项配置。

对于 Arena 研究，请分别编辑每个 policy profile 的 `model` 字段。任务求解器使用 `environment.settings.action_runtime.program.model_name`，格式为 `openrouter/vendor/model-id`。coding worker 使用其[独立的模型配置](../integrations/arena/docs/workers.md)。

对于 proposer 调查，`max_proposer_turns` 限制轮数；`max_trace_reads` 与 `max_repository_reads` 限制读取次数；可选的 `max_read_calls` 增加一个共享读取上限。`max_read_bytes` 限制返回的证据量，`max_context_bytes` 限制序列化后的请求历史，而非模型的 token 窗口。工具行为参见[研究参考](../integrations/arena/docs/research.md)。

## Runtime

| `runtime` 下的字段 | 用途 |
| --- | --- |
| `database_path` | 用于持久运行记录的 SQLite 数据库。 |
| `runs_root` | 候选工作区与生成的产物。 |
| `worker_slots` | 最大并发 action 数。 |
| `sqlite_timeout_seconds` | SQLite 锁超时。 |
| `lease_ttl_seconds` | 一次 action 所有权声明保持有效的时长。 |
| `lease_renew_interval_seconds` | 声明续期间隔；必须短于 TTL。 |
| `require_provider_reported_cost` | 要求以 provider 报告的权威成本数据为准；缺失的数据不能按零处理。 |

运行之前请先创建配置的输出目录，并把它们放在 `runs/` 之类的被忽略目录之下。

## Environment Adapter

| `environment` 下的字段 | 用途 |
| --- | --- |
| `factory` | 导入路径，例如 `my_adapter:create_dependencies`。调用时传入 `AppConfig`；返回 `AssemblyDependencies`。 |
| `identity` | 任务环境的稳定名称。 |
| `settings` | adapter 特有的 program、task、worker 与 evaluation 配置。 |

`AssemblyDependencies` 提供 provider registry 和一个按 batch 的 environment factory，外加可选的 UCB 校准。该环境将持久化的搜索输入、action runner、冻结的评估计划与有效性规则连接起来。实现契约参见[核心环境接口参考](../docs/environment-adapters.md)；Arena 研究 worker 参见 [worker 配置](../integrations/arena/docs/workers.md)。

针对特定 benchmark 的任务划分与评估选项，请在仓库根目录通过 `uv run --project agentpilot/integrations/arena --no-sync` 运行 `agentpilot-arena-aime-build --help` 或 `agentpilot-arena-tb2-build --help`。两个 builder 都接受 `--worker-config` 和 `--model`；角色专属的模型参数会覆盖 `--model`。

## Campaigns 与恢复（Resume）

可选的 `campaign` 表由 `agentpilot campaign` 使用：

| 字段 | 用途 |
| --- | --- |
| `total_processes`, `actions_per_process` | 搜索进程数量以及每个进程的 action 数。 |
| `max_planning_batches_per_process` | 替换规划 batch 数的上限。 |
| `max_stalled_resumes` | 连续出现此次数的 resume 且没有持久进展后停止。 |
| `poll_interval_seconds` | 监督进程的轮询间隔。 |
| `reconciliation_deadline_seconds` | 等待 provider 结算的最长时间。 |

恢复需要原始配置与 batch ID。AgentPilot 会拒绝会改变某个活跃 batch 的配置或 adapter 变更。在 batch runner 中，Policy Memory 总结尝试耗尽属于终结性的 policy 更新失败，而不是可恢复的中断。

## 凭据

请把凭据保存在环境变量或基于仓库 [`.env.example`](../../.env.example) 的本地 `.env` 中；adapter 设置里只存放环境变量名。`--env-file` 会在执行时加载该文件，且已有的宿主环境变量优先。`validate-config` 只检查 framework TOML 结构，不会加载凭据、导入 adapter 或联系 provider。
