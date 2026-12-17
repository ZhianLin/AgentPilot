**简体中文** | [English](evaluation.md)

# 评估学习能力：协议与结果

RSI Arena 评估 AI 系统从已见任务中学习的有效程度，以及由此获得的性能提升能否泛化到未见任务。学习可以借助允许的开发材料与执行经验，而验证分数用于指导候选筛选。本页记录评估协议、实验设置与观测结果。

- [评估协议](#evaluation-protocol)
- [实验设置](#experimental-setup)
- [观测到的基线结果](#observed-baseline-results)
- [AgentPilot 结果](#agentpilot-in-action)：[搜索与泛化](#search-and-generalization-eval)、[策略演化](#policy-evolution)与[程序谱系](#program-lineage)

要运行实验，请遵循[基线运行指南](../README.md#quick-start)或 [AgentPilot 集成指南](../../agentpilot/integrations/arena/README.md)。

<a id="evaluation-protocol"></a>

## 评估协议

RSI Arena 检验改动是否在受控条件下改进了 agent，以及选出的版本能否泛化到未见任务。它独立于 AgentPilot 运行，并通过共享的评估接口支持其他 RSI 框架。

- **受控比较。** Arena 冻结候选代码并记录评估结果，使每个结果与产生它的版本绑定。成对尝试（paired attempts）让两个版本在相同的任务与评估设置上比较。
- **受保护评估。** 方法可以在修改自身工作区的同时使用获授权的开发材料与反馈。私有评估材料始终保留在受信任的评估环境中，评分逻辑位于方法可编辑范围之外。

<p align="center">
  <a href="../../assets/rsi-arena-framework.svg"><img src="../../assets/rsi-arena-framework.svg" width="100%" alt="RSIArena Framework"></a>
</p>

在 AgentPilot 的 Arena 集成中，已见任务承担两种角色：开发与验证。独立的测试集在最终候选冻结后衡量泛化能力：

| 划分 | 用途 | 结果如何使用 |
| --- | --- | --- |
| **A — 开发** | 开发与调试候选 | 任务级证据支持实现与聚焦的实验。 |
| **B — 验证** | 比较候选并指导搜索 | 重复的、有预算的反馈为候选筛选与改进决策提供依据。 |
| **C — 测试** | 衡量对未见任务的泛化 | 在搜索结束且最终候选冻结后评估；结果绝不反馈进改进。 |

Arena 负责提供评估，同时各方法保留自己的搜索与筛选策略。AgentPilot 通过其 [Arena 集成](../../agentpilot/integrations/arena/README.md)接入。

<a id="experimental-setup"></a>

## 实验设置

要对比 Codex、DeepSeek Harness、OpenEvolve 与 ShinkaEvolve，请在[安装 Arena](../../README.md#quick-start-arena) 后遵循[基线运行指南](../README.md#quick-start)。

在下面的实验中，所有方法在每个 benchmark 内演进的都是同一个 Harbor Terminus 2 harness。面向任务的模型运行在 Terminus 2 内部，外层模型负责搜索并实现 harness 改进。

| 设置                                      | AIME 2024+2025                                                                                   | Terminal-Bench 2.1                                                                               |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| **A / B / C 任务数**                      | 6 / 18 / 36                                                                                      | 16 / 24 / 49                                                                                     |
| **被演进的程序**                          | Terminus 2 + Qwen 3.5 9B，temperature 0                                                          | Terminus 2 + DeepSeek V4 Flash 0731，temperature 0                                               |
| **外层搜索 / 实现模型**                   | DeepSeek V4 Flash 0731                                                                           | DeepSeek V4 Flash 0731                                                                           |
| **B 反馈**                                | AgentPilot 与基线使用 18 选 9 的 B wave。                                                         | AgentPilot 与基线使用 24 选 12 的 B wave。                                                        |
| **搜索预算**                              | AgentPilot：每个 carrier 10 批 × 2 动作 = 20 个动作。基线：每个方法 10 个候选。                   | AgentPilot：每个 carrier 10 批 × 2 动作 = 20 个动作。基线：每个方法 10 个候选。                   |
| **AgentPilot 策略提议者**                 | Qwen 3.5 9B，temperature 0.3                                                                     | Qwen 3.5 9B，temperature 0.3                                                                     |
| **筛选与最终测试**                        | 冻结最佳的 B 程序，然后在全部 36 个 C 任务上评估一次。                                            | 冻结最佳的 B 程序，然后在全部 49 个 C 任务上评估一次。                                            |

<a id="observed-baseline-results"></a>

## 观测到的基线结果

### AIME 2024+2025

基线结果包含来自 Codex、DeepSeek Harness、OpenEvolve 与 ShinkaEvolve 的经隐私最小化处理的聚合证据。每个方法产生十个候选实例，各自采样 18 选 9 的 B 子集，并在 C 打开之前冻结一个由 B 选出的候选。

<a href="../../assets/results/baselines/aime-formal.png">
  <img src="../../assets/results/baselines/aime-formal.png" width="100%" alt="Observed AIME B trajectories for Codex, DeepSeek Harness, OpenEvolve, and ShinkaEvolve with selected final-C candidates">
</a>

观测到的运行揭示了三种模式：

- **B 与 C 对候选的排序并不一致：** DeepSeek Harness 在 B 上达到 `9/9`，但在 C 上与 Codex 并列 `22/36`。OpenEvolve 在 B 上达到 `8/9`，却在 C 上跌至 `17/36`；而 ShinkaEvolve 从一个 `7/9` 的 B 候选产出了最强的 C 结果（`25/36`）。
- **重放方差相当可观：** 同一个 DeepSeek Harness 实现的得分是 `8/9` 与 `5/9`，而一次 OpenEvolve 重放的得分是 `8/9` 与 `6/9`。
- **B 指导搜索而非充当排行榜：** 9 任务的 B wave 有助于候选筛选，但方差过大，无法提供稳定的排名或因果效应估计。

### Terminal-Bench 2.1

Terminal-Bench 面板报告同样的四种方法各十个候选实例。每次 B 评估从 24 个验证任务中采样 12 个；装置性排除（apparatus exclusions）后，单个候选留下 9–12 个可判定任务。C 在全部 49 个测试任务上评估被选出的候选。

<a href="../../assets/results/baselines/tb21-formal.png">
  <img src="../../assets/results/baselines/tb21-formal.png" width="100%" alt="Observed Terminal-Bench 2.1 B trajectories for Codex, DeepSeek Harness, OpenEvolve, and ShinkaEvolve with selected final-C candidates">
</a>

Terminal-Bench 的运行进一步印证了搜索反馈与泛化之间的区别：

- **最强的 B 候选不是最强的 C 候选：** OpenEvolve 在 B 上达到 `10/11`，在 C 上达到 `29/49`；而 ShinkaEvolve 在 B 上为 `7/10`，却拿到了最强的 C 结果 `34/49`。
- **重放方差依然可见：** 同一个 Codex 快照的得分是 `8/11`、`6/10`、`0/11` 与 `5/12`；同一个 DeepSeek Harness 快照的范围从 `5/11` 到 `7/11`。
- **C 同时暴露收益与退化：** 相对于 `27/49` 的根程序，Codex 达到 `33/49`，ShinkaEvolve 达到 `34/49`，OpenEvolve 达到 `29/49`，而 DeepSeek Harness 跌至 `26/49`。

<a id="agentpilot-in-action"></a>

## AgentPilot 结果

下面的结果追踪 agent 表现、试次反馈如何改变策略决策，以及哪些开发路径获得进一步探索。

**UCB** 指基于 UCB 的策略学习，**Textual** 指文本策略学习。两者都在保持语言模型权重不变的情况下从反馈更新策略状态。

<a id="search-and-generalization-eval"></a>

### 1. 搜索与泛化评估

B 在改进过程中提供自适应反馈。C 在运行结束且 B 选出的候选冻结之前保持在搜索循环之外。

源场景在 AIME 上的初始分数为 20/36，在 Terminal-Bench 上为 22/49。上文独立的 Terminal-Bench 基线运行从 27/49 起步，因此它们的增益使用了不同的参照点。

| 方法          | B 上选出 |      最终 C | 相对 C 根的增益 |
| ------------- | ------------: | ------------: | ---------------: |
| AIME UCB      | 17/18 (94.4%) | 28/36 (77.8%) |            +8/36 |
| AIME Textual  |  18/18 (100%) | 25/36 (69.4%) |            +5/36 |
| TB2.1 UCB     | 20/24 (83.3%) | 31/49 (63.3%) |            +9/49 |
| TB2.1 Textual | 21/24 (87.5%) | 34/49 (69.4%) |           +12/49 |

纵观四次运行：

- **B 筛选与 C 泛化可能不一致：** AIME Textual 找到更高的 B 主候选（`18/18` 对 `17/18`），而 UCB 在 C 上高出 `3/36` 收尾。
- **策略学习行为随 benchmark 而变化：** 在 TB2.1 上，Textual 在 B（`+1/24`）与 C（`+3/49`）上都领先 UCB。
- **门控把分数与准入分开：** AIME UCB 尝试 `#1` 在 B 上得 `18/18`，却因实现偏差被拒，随后在 C 上得 `18/36`。尝试 `#4` 以 `13/18` 进入 archive，因为准入取决于成对改进与约束条件，而不是仅看绝对 B 分数。

#### AIME: UCB

<a href="../../assets/results/bc/aime-ucb.png"><img src="../../assets/results/bc/aime-ucb.png" width="100%" alt="AIME UCB trace: adaptive-B search above and post-run sealed-C evaluation below"></a>

#### AIME: Textual

<a href="../../assets/results/bc/aime-memory.png"><img src="../../assets/results/bc/aime-memory.png" width="100%" alt="AIME Textual trace: adaptive-B search above and post-run sealed-C evaluation below"></a>

#### Terminal-Bench 2.1: UCB

<a href="../../assets/results/bc/tb21-ucb.png"><img src="../../assets/results/bc/tb21-ucb.png" width="100%" alt="Terminal-Bench UCB trace: adaptive-B search above and post-run sealed-C evaluation below"></a>

#### Terminal-Bench 2.1: Textual

<a href="../../assets/results/bc/tb21-memory.png"><img src="../../assets/results/bc/tb21-memory.png" width="100%" alt="Terminal-Bench Textual trace: adaptive-B search above and post-run sealed-C evaluation below"></a>

<a id="policy-evolution"></a>

### 2. 策略演化

AgentPilot 在批次屏障（batch barrier）处从可归因的、搜索可见的 B 证据更新策略。UCB 更新父代与方向的结果统计量；Textual 在 Policy Memory 中添加、修订、复用或退役有界数量的经验。这些学习到的统计量或经验指导下一批的父代、方向分配与提案筛选决策。

策略图突出三种动态：

- **UCB 让不确定性保持显式：** AIME 以 5 个已注册 arm 结束，TB2.1 为 6 个。重复的负面证据把部分指数压低至 AIME 的 `0.72` 与 TB2.1 的 `0.60`，而成功或探索不足的 arm 保持在 `1.00` 附近。这些是乐观的选择指数，不是成功概率。
- **Textual 修订而非一味增长：** AIME 执行 6 次添加、8 次修订与 1 次退役，最终有 5 条活跃经验。TB2.1 执行 7 次添加与 8 次修订，最终有 7 条活跃经验。
- **更新发生在批次屏障处：** 每个 Bn 列展示的是批次 n 之前冻结的策略，该批次的结果只会出现在下一列。

#### AIME: UCB

<a href="../../assets/results/policy/aime-ucb.png"><img src="../../assets/results/policy/aime-ucb.png" width="100%" alt="AIME UCB policy evolution across batches"></a>

#### AIME: Textual

<a href="../../assets/results/policy/aime-memory.png"><img src="../../assets/results/policy/aime-memory.png" width="100%" alt="AIME Textual policy evolution across batches"></a>

#### Terminal-Bench 2.1: UCB

<a href="../../assets/results/policy/tb21-ucb.png"><img src="../../assets/results/policy/tb21-ucb.png" width="100%" alt="Terminal-Bench UCB policy evolution across batches"></a>

#### Terminal-Bench 2.1: Textual

<a href="../../assets/results/policy/tb21-memory.png"><img src="../../assets/results/policy/tb21-memory.png" width="100%" alt="Terminal-Bench Textual policy evolution across batches"></a>

<a id="program-lineage"></a>

### 3. 程序谱系

每次尝试都与其被选中的父代、实现结果、成对 B 准入决策以及 archive 状态转换保持关联。被拒绝与不可归因的尝试仍作为后续搜索的证据保持可见。

谱系图突出三个结构性事实：

- **archive 准入因方法与 benchmark 而异：** 在 20 次尝试中，AIME 在 UCB 下准入 9 个、在 Textual 下准入 5 个；TB2.1 在 UCB 下准入 8 个、在 Textual 下准入 7 个。其他分支保持可见，但不会成为可搜索的父代。
- **B 选出的主候选在 C 之前冻结：** AIME 选出 UCB `#9`（B `17/18`，C `28/36`）与 Textual `#15`（B `18/18`，C `25/36`）。TB2.1 选出 UCB `#17`（B `20/24`，C `31/49`）与 Textual `#17`（B `21/24`，C `34/49`）；`#19` 在 B 上打平但未替换已冻结的主候选。
- **边编码不同的关系：** 绿色边表示获准入的祖先关系，而紫色虚线的 Textual 边表示跨分支的证据复用，而非父子关系。

#### AIME: UCB

<a href="../../assets/results/lineage/aime-ucb.png"><img src="../../assets/results/lineage/aime-ucb.png" width="100%" alt="AIME UCB program lineage with accepted, rejected, and skipped children"></a>

#### AIME: Textual

<a href="../../assets/results/lineage/aime-memory.png"><img src="../../assets/results/lineage/aime-memory.png" width="100%" alt="AIME Textual lineage with cross-branch Policy Memory influence"></a>

#### Terminal-Bench 2.1: UCB

<a href="../../assets/results/lineage/tb21-ucb.png"><img src="../../assets/results/lineage/tb21-ucb.png" width="100%" alt="Terminal-Bench UCB program lineage with accepted, rejected, and skipped children"></a>

#### Terminal-Bench 2.1: Textual

<a href="../../assets/results/lineage/tb21-memory.png"><img src="../../assets/results/lineage/tb21-memory.png" width="100%" alt="Terminal-Bench Textual lineage with cross-branch Policy Memory influence"></a>
