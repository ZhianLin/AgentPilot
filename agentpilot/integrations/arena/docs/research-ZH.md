**简体中文** | [English](research.md)

# 高级 Research 参考

安装、配置与常规运行请遵循 [AgentPilot + Arena 指南](../README.md#run)。本参考内容为可选阅读。

## 模型访问

`--proposer-access auto` 在存在 proposer 已配置的 API key 时使用该 key，否则复用已配置 worker CLI 的 model/login。`--policy-access auto` 对 Memory 排序与摘要独立应用同样的规则。两者默认均为 `auto`；选择 `worker` 表示强制复用 CLI，选择 `api` 表示强制要求 API key。API 失败绝不会静默切换路由。所有受支持的 worker 后端都遵循同一份[完成调用契约](workers.md#reuse-the-worker-for-proposer-and-policy-calls)。

访问选择与实际生效的角色模型会保存在 `completion-routes` 中。恢复运行时予以保留；如果新出现的凭据改变了自动选择结果，请显式选择原来的访问模式，或者换一个新的输出目录。CLI 调用保留其单次调用预算额度，并记录外部计费，不会杜撰单次调用价格。任务评估与 UCB embeddings 仍需要各自已配置的 provider。

## Research 工具

| 工具 | 行为 |
| --- | --- |
| `experiment(instruction=...)` | 运行一次 worker 实验；保留其报告、脚本、回执与源码改动。A/B 评估不会自动进行。 |
| `read_experiment(ticket="X1")` | 读取一条结果；省略 ticket 可浏览历史，或使用 `track="T1"` 查看某条研究线当前的判断与证据。 |
| `list_cases(view="tasks")` | 读取 visible-A 任务要求，不含答案、结果或 trace 正文。 |
| `build(instruction=...)` | 实现并检查一个候选，当 admission 已配置时，自动将其与工作版本在 B 上进行对比。 |
| `build(from_experiment="X1", instruction=...)` | 在完成候选之前，采纳某次实验保留的源码改动。 |
| `evaluate(artifact="C1")` | 在 B 上对比一个既有候选，而无需重新构建。 |
| `note`、`drop`、`close` | 保存一条判断、停止某条 track 上的新工作，或在保留运行中的任务与结果的前提下结束会话。 |

实验可以通过 host 托管的 helper 调用已配置的 proposer/solver 模型，并显式请求 visible-A 测量，包括任务子集。在 build 指令中引用某次实验会传递其发现；`from_experiment` 还会采纳其改动。临时改动只有通过 build 才会成为候选。局部发现可为 Textual Policy Learning 中的研究与方向排序提供输入；有效的 B 对比则提供有效性观察。实验工具仅暴露有限的 B 摘要，不提供原始 B 或 held-out C 材料。

## 判断与异步工作

proposer 阅读任务要求与源码，然后记录一个初步解释或能力设想、一个备选解释，以及可能推翻它的证据。单个任务、一次局部修复或更大范围的能力变更都是有效范围。对 trace 阅读没有强制的假设格式或门禁。相互矛盾的发现应当修订或终止一条研究线。

`note(text=..., track="new")` 会创建一个 T 标识符。后续 note 记录发生变化的判断、不确定性，以及提供支持的 X ticket。未关联的 note 仍属于会话笔记。需求来自任务简报或记录在案的最初用户输入，截断处需做标记；后续 agent 的解释不会被视为需求。

在实验运行期间，独立的读取与任务可以继续进行。当下一个决策需要该实验结果时，一条不含工具调用的非空 assistant note 即触发执行。控制器会保存这次等待，并在工作完成时唤醒；等待本身不会在轮询上消耗模型调用。

保存的判断有三类消费者：

- 后续的 proposer 请求会收到相关判断与结果预览，包括压缩（compaction）之后。
- worker 会收到相关判断以及被引用的报告、脚本与输出。已提交的 worker 输入在重启之间保持冻结。
- inspector 将 worker 观察与 proposer 判断分开呈现；它不会生成另一套叙述。

一次完成的实验并不能证明其假设成立。commit、track、ticket 与会话检查点各自独立持久化。

## 观察模式

将这些旗标添加到 [research 命令](../README.md#run)中。两种观察模式都要求 `--execute`，会发起真实模型调用，并且需要各自的 `--output` 目录。已有的输出目录不能在观察模式与常规 research 模式之间切换。

| 旗标 | 行为 |
| --- | --- |
| `--proposer-only` | 记录源码/trace 阅读与 note；在 experiment、build 或评估派发之前停止。历史证据无需与当前测量装置一致。 |
| `--experiments-only` | 运行实验并将结果返回给 proposer；在 build 或 B admission 之前停止。允许 visible-A 任务测量。 |
| `--turns` | 在 experiments-only 模式下，限制首次完成的实验之前的调查调用次数。 |
| `--feedback-turns` | 在 experiments-only 模式下预留结果产出之后的调用次数；默认 16。 |
| `--max-experiments` | 在 experiments-only 模式下限制提交的实验数量；默认 2。 |

experiments-only 会检查 runtime/tasks 并记录历史与当前的测量身份标识，但不会重新标注结果或放宽 B 校验。限制在 resume 之后依然生效；已启动的任务会在观察边界之后落定。proposer-only 会保存 `proposer-input.json`、`proposer-observations.json`、`proposer-conversation.json` 与 `session-result.json`；所请求的工作尚未执行。

## 恢复

- `--resume` 使用相同的 configuration、evidence、model 与 output 继续已保存的会话。`--session NAME` 开启一段新会话；`--rounds` 规划一个持久化的序列。
- 已完成的测量与持久化回执会被复用。结果未知的在途调用需要核对（reconcile）；回执缺失既不代表零成本，也不授权再次发起请求。
- 预留额度是估计值，在途调用按实际成本结算。更改已冻结的 runtime 或测量装置需要一次单独的运行。
- 旧版测量哈希不会被改写；请使用其原始环境，或重新采集一个新 baseline。

<details>
<summary>可选：固定配置的多基准研究</summary>

`run_formal_research.py` 使用固定模型配置与冻结源码进行 policy 研究；它不是常规安装路径。派发之前请先检查生成的 TOML 与 `experiment.json`。

在仓库根目录下：

```bash
uv run --project agentpilot/integrations/arena --no-sync python agentpilot/experiments/run_formal_research.py prepare --output runs/formal-research --aime-config /path/to/aime-runtime.toml --tb21-config /path/to/tb21-runtime.toml
uv run --project agentpilot/integrations/arena --no-sync python agentpilot/experiments/run_formal_research.py preflight --output runs/formal-research --benchmarks aime tb21 --methods memory --rounds 5 --budget-usd 200
```

将 `preflight` 换成 `run` 并加上 `--env-file .env` 即可执行；使用 `resume` 配合原始设置继续运行。此处 USD 200 按每个基准分配，包含其共享 baseline。`--baseline-repeats` 设置 A 的重复次数，共享任务池限制并发。`reconcile` 只获取既有回执，不进行新的推理。

UCB 需要 `--ucb-calibration`。可选的 `--provider-selection` 会冻结路由与输出上限；`--host-tmpdir` 为本地 socket 选择一个短路径目录。

</details>

使用[进度查看器](../README.md#results)检查任务、判断、谱系、代码改动、policy 与账目。正式研究请设置 `--research-root runs/formal-research`。

关于既有的单次行动式 campaign，参见[旧版 campaign 参考](legacy-campaigns.md)。
