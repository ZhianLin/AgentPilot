<div align="center">

**简体中文** | [English](README.md)

<img src="assets/agentpilot-logo.png" alt="AgentPilot" width="720">

## AgentPilot：让你的 Agent 走得更好、更快

[![Python](https://img.shields.io/badge/Python-3.12+-FCE7D6?style=flat)](https://www.python.org/) [![License](https://img.shields.io/badge/License-MIT-EDEDED?style=flat)](https://opensource.org/licenses/MIT/) [![Feishu](https://img.shields.io/badge/Feishu-Group-E9DBFC?style=flat)](./COMMUNICATION.md) [![WeChat](https://img.shields.io/badge/WeChat-Group-C5EAB4?style=flat&logo=wechat&logoColor=white)](./COMMUNICATION.md)

### ✨一个 9B 策略模型，指引你的 Agent 走出下一步。更优的决策，更少的 Token 浪费。✨

</div>

## 🎯 为什么选择 AgentPilot？

Agent 能执行任务，却常常难以判断下一步尝试什么才值得。

AgentPilot 使用一个轻量的 9B 策略模型，指导体量大得多的前沿模型执行编码任务。

AgentPilot 帮助你的 Agent 从每一次试验中学习，选出更好的下一步行动：
- **改什么**：基于哪些做法有效、哪些失败来决定修改方向。
- **下一个尝试哪种方法**：避免重蹈覆辙。
- **何时继续探索、何时停下**：避免浪费试验预算。

更大的模型负责执行，9B 模型负责提供策略，并通过真实反馈不断改进自己的决策。

**目标很简单**：**更优的下一步行动**，**更少的 Token 浪费**。

### 🔌 自由接入你的 Agent
指引你的 Agent 走出下一步：[Codex](https://github.com/openai/codex)、[Claude Code](https://github.com/anthropics/claude-code)、[Hermes](https://github.com/NousResearch/hermes-agent)、[nanobot](https://github.com/HKUDS/nanobot)、[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)、[WorkBuddy](https://www.workbuddy.ai)、[Grok Bot](https://x.ai/bot)。

**你的 Agent 负责执行，AgentPilot 则是选出更优策略与下一步行动的决策系统。**

它从每一次试验中学习，引导 Agent 在以下场景中走向更优策略：

- **💻 算法开发**  
  探索更优的算法、架构与实现方案。

- **🔍 深度研究**  
  决定该调查哪些问题、追寻哪些方向，以及把研究精力投到哪里。

- **🖱️ 电脑操作**  
  学习高效的操作序列，从失败中恢复，更可靠地完成复杂任务。

**你的 Agent 负责执行，AgentPilot 决定下一步尝试什么。**

三大组件帮助你的 Agent 实现自我改进：

- **🧠 在线策略学习（Online Policy Learning）**：提升 AI 的学习能力——提出有前景的设计、决定下一步尝试什么，并合理分配预算。
- **🛠️ Agent 工作区（Agent Workspaces）**：提供真实的执行环境，用于检验改进效果并从结果中学习。
- **🛡️ [RSI Arena](arena/README-ZH.md)**：检验 AI 系统的学习与改进能力，而不只是它一次性的表现。

<p align="center">
  <a href="assets/agentpilot-overview.svg"><img src="assets/agentpilot-overview.svg" width="100%" alt="AgentPilot 总览"></a>
</p>

## 🔥 新闻

### [2026.12.16] [新特性] RSI Arena 支持 Token 用量统计与更简化的配置

使用 `rsi-arena-usage` 查看 optimizer、harness 与 judge 的输入/输出 Token 用量，报告中会标记不完整的记录。在 `agentpilot-arena-setup` 中可以为每个角色选择模型，或通过 `--solver-model` 只更换 solver。要快速跑一遍 **Terminal-Bench 2.1**，`--tb2-split 4 4` 会从每个开发分组中各选 4 个任务。

### [2026.12.15] [新特性] 开放式任务的自适应评估

自定义**评估任务与标准**，或用一句自然语言目标自动生成。AgentPilot 还可以对评估本身应用**递归自我改进（RSI）**：找出"有缺陷却仍能通过"的解法，然后补充检查项来捕获这些缺陷，同时不误杀有效的替代方案。[试试文本示例](./agentpilot/docs/environment-adapters-ZH.md#try-the-text-example)。

### [2026.12.14] [新特性] RSI Arena 支持灵活的任务抽样与小规模实验
RSI Arena 现已支持可配置的开发任务拆分与可复现的任务抽样。你可以指定任务 ID、用固定随机种子抽样，或定义自定义抽样策略。针对 Terminal-Bench 2.1，可以只用少量开发任务跑小规模实验，便于调试 Agent 实现、验证改动，并在大规模实验前以更低的计算成本快速迭代。

### [2026.12.13] [案例展示] LeetCode 热题 100 的可视化调试 Harness — [在线体验](https://hkuds.github.io/AgentPilot/showcase/leetcode/)

我们用 **AgentPilot**（我们的递归自我改进框架）为 **LeetCode 热题 100** 的全部题目进化出一个可视化调试 harness。你可以编写自己的 **Python** 或 **C++** 解法、设置断点，逐步观察变量、指针和数据结构的变化；回溯通过与失败的运行，定位计算出错的位置。如果代码有语法错误，编辑器会高亮对应行并给出提示。

<p align="center">
  <a href="https://hkuds.github.io/AgentPilot/media/leetcode-hot-100-4k.mp4" title="观看 4K 演示"><img src="https://raw.githubusercontent.com/HKUDS/AgentPilot/gh-pages/media/leetcode-hot-100-1080p.webp" width="100%" alt="四个调试会话逐步缩放，展示全部 100 道 LeetCode 题目。观看 4K 演示。"></a>
</p>

## ✨ 核心特性

### 🧠 在线策略学习：帮助你的 Agent 判断什么值得尝试。
- 🎯 **选择起点** — 帮助 Agent 决定从哪里开始，而不是每次都从零出发。
- 🧭 **决定尝试什么** — 通过低成本的小实验验证想法，引导下一步改进。
- 💰 **分配预算** — 把更多试验机会留给有效的方向，舍弃无效的。
- 🔄 **强化决策** — 从每一次试验中学习，让决策随时间越来越聪明。

<table>
  <tr>
    <td width="33.33%" align="center"><img src="assets/policy-guidance.png" alt="指引 Agent 的下一步行动" width="100%"></td>
    <td width="33.33%" align="center"><img src="assets/policy-budget-allocation.png" alt="把试验预算分配给有前景的方向" width="100%"></td>
    <td width="33.33%" align="center"><img src="assets/policy-learning.png" alt="从试验中学习以改进策略决策" width="100%"></td>
  </tr>
  <tr>
    <td width="33.33%" valign="top">
      <p align="center"><strong>🧠 指引 Agent 的下一步行动</strong></p>
      <p>基于过往尝试的证据，帮助你的 Agent 决定接下来改进什么。</p>
    </td>
    <td width="33.33%" valign="top">
      <p align="center"><strong>💰 把预算花在刀刃上</strong></p>
      <p>优先投入有前景的方向，在昂贵的评估之前先小成本验证想法。</p>
    </td>
    <td width="33.33%" valign="top">
      <p align="center"><strong>📈 强化决策</strong></p>
      <p>从成功与失败中学习，让 RSI 策略在每一次决策中都更加精准。</p>
    </td>
  </tr>
</table>

### Agent 工作区：让 Agent 在每一次运行中行动、学习并持续改进的工作区。
- 🛠️ **执行** — 在真实环境中运行任务，并记录发生的一切。
- ✅ **评估** — 依据结果判断哪些做法有效、哪些失败。
- 🤝 **复用与共享** — 把经过验证的工作流用于未来的任务和其他 Agent。
- 🔄 **改进** — 结合执行反馈打磨工作流，并在复用前验证改动。

<table>
  <tr>
    <td width="33.33%" align="center"><img src="assets/workspace-shared-workflows.png" alt="跨 Agent 共享与复用工作流" width="100%"></td>
    <td width="33.33%" align="center"><img src="assets/workspace-self-hosted.png" alt="把 Agent 工作区与数据留在你自己的基础设施上" width="100%"></td>
    <td width="33.33%" align="center"><img src="assets/workspace-evolution.png" alt="让 Agent 工作流随每次运行不断改进" width="100%"></td>
  </tr>
  <tr>
    <td width="33.33%" valign="top">
      <p align="center"><strong>🌐 所有 Agent 共用一个工作区</strong></p>
      <p>让你的 Agent 检索、复用并共享工作流与过往经验，让每个任务都建立在此前的进展之上。</p>
    </td>
    <td width="33.33%" valign="top">
      <p align="center"><strong>🔒 你的工作区，你的数据，你的基础设施</strong></p>
      <p>在自己的基础设施上运行 Agent，执行数据与工作流尽在掌控，共享与否由你决定。</p>
    </td>
    <td width="33.33%" valign="top">
      <p align="center"><strong>📈 随每次运行不断演进的工作区</strong></p>
      <p>记录任务结果，保留有效的工作流，打磨失败的方法，为 Agent 的下一次尝试指明方向。</p>
    </td>
  </tr>
</table>

### 面向 AI Agent 的技能管理层

在 OpenSpace 的加持下，AgentPilot 帮助 Agent **检索**、**评估**、**进化**并共享技能——让每一次试验都建立在过往经验之上。

- 🔍 **检索**与任务相关的技能。
- 📊 **评估**：通过真实执行结果检验技能。
- 🧬 **进化**：借助反馈和经过验证的更新打磨技能。
- 🤝 **共享**：在任务与 Agent 之间共享经过验证的工作流。

AgentPilot 指引下一步行动，OpenSpace 管理让行动落地的技能。

### RSI Arena
大多数 AI 基准测试衡量的是 AI 在一组固定任务上的能力。

RSI Arena 评估的是 AI 的学习能力——而不只是它一时的表现。

RSI Arena 关注两个根本问题：
- **AI 真的能学习吗？**<br>
它能否从反馈中自我进化，并随时间做出更好的决策？

- **AI 的提升速度有多快？**<br>
- 在相同的试验次数与预算下，哪个系统学得更快、表现更好？

## 📋 目录

- [🎯 快速开始](#quick-start)
- [🚀 技术创新与实现](#technical-innovation)
- [📊 AgentPilot 实战](#agentpilot-in-action)
  - [超越任务表现的学习](#execution-vs-learning)
  - [9B 提案者带来更强的学习](#learning-progress)
  - [策略引导能力发现](#policy-and-capability)
- [📖 代码结构](#-代码结构)
- [🔗 相关项目](#-相关项目)

<a id="quick-start"></a>

## 🎯 快速开始与使用指南

### ① 安装

你无需阅读文档、执行命令或手动配置任何东西。把下面的文本块粘贴给你的 Agent（例如 Codex、Claude Code——任何有终端/文件访问能力的 Agent），剩下的交给它处理：

```text
Install AgentPilot as a skill for this agent.
Repository: https://github.com/HKUDS/AgentPilot
For Codex desktop, also install the local plugin for @ selection.
Keep my existing configuration and verify the installation.
```

### ② 使用

在你的项目中，根据你的 Agent 选择下面对应的调用方式，然后描述你的任务：

| 调用方式 | Agent |
| --- | --- |
| **`/agentpilot`** | Claude Code、OpenCode CLI、Cursor、Copilot CLI、CodeBuddy Code、Hermes、DeepSeek Harness、Grok Bot (Grok Build CLI) |
| **`@agentpilot`** | OpenCode |
| **`@`** → 选择 **AgentPilot** | Codex desktop（已安装插件） |
| **`$agentpilot`** | Codex CLI、nanobot |
| 导入 skill ZIP，然后选择 **AgentPilot** | WorkBuddy |

任务示例：`帮我提升这个项目的性能，让它运行得更快。`

Agent 会补齐缺失的任务/评估输入，并检查 adapter、评估以及模型/worker 的配置；一切就绪后启动 RSI 循环，否则会说明还缺什么。[任务与评估配置](agentpilot/docs/host-coding-ZH.md#datasets-and-evaluation)。

[接入其他 Agent](agentpilot/docs/host-coding-ZH.md#supported-hosts)。

<details>
<summary>👤 手动安装</summary>

手动安装 skill 请参阅 [Agent 配置指南](agentpilot/docs/host-coding-ZH.md#install-once)。若要单独配置某个组件，按需选择：

| 目标 | 从这里开始 | 用途 |
| --- | --- | --- |
| 为某类任务探索更好的设计 | **[AgentPilot 核心](#quick-start-harness)** | 发现并测试新的 harness 设计，学习如何更高效地改进。 |
| 学习工具、偏好与常用工作流 | **[OpenSpace](#quick-start-skills)** | 捕获新技能、打磨现有技能，为未来的任务沉淀有用的经验。 |
| 衡量 AI 系统的学习与泛化能力 | **[RSI Arena](#quick-start-arena)** | 跟踪多次尝试中的学习进展与性能提升，再在未见任务上检验泛化。 |

安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后克隆仓库：

```bash
git clone https://github.com/HKUDS/AgentPilot.git
cd AgentPilot
[ -f .env ] || cp .env.example .env
```

<a id="quick-start-harness"></a>

#### 🧠 AgentPilot — 改进你的 Agent

```bash
uv sync --project agentpilot/integrations/arena --locked --python 3.12
```

[① 连接你的编码 Agent](agentpilot/integrations/arena/README-ZH.md#worker) → [② 准备你的程序与任务](agentpilot/integrations/arena/README-ZH.md#program) → [③ 选择策略](agentpilot/integrations/arena/README-ZH.md#policy) → [④ 开始改进](agentpilot/integrations/arena/README-ZH.md#run)。

<a id="quick-start-skills"></a>

#### 🛠️ OpenSpace — 学习并复用技能

```bash
uv venv --python 3.12 openspace/.venv
uv pip install --python openspace/.venv/bin/python -e ./openspace
```

[连接到你的 Agent](openspace/README_zh.md#-路径-a为你的-agent-接入)，或[直接在命令行运行任务](openspace/README_zh.md#-路径-b命令行使用)。

<a id="quick-start-arena"></a>

#### 🛡️ RSI Arena — 评估你的 Agent 的学习能力

```bash
uv sync --project arena --locked --python 3.12
```

[① 选择基准](arena/README-ZH.md#quick-start) → [② 配置改进方法](arena/README-ZH.md#configure-method) → [③ 评估学习能力](arena/README-ZH.md#run) → [④ 查看结果](arena/README-ZH.md#results)。

</details>

<a id="technical-innovation"></a>

## 🚀 技术创新与实现

**AgentPilot** 帮助 AI 系统学会如何完成任务，并从经验中不断改进。

**AgentPilot** 把这些经验转化为更好的决策，并在**未来任务**上带来更强的表现。

<p align="center">
  <a href="assets/agentpilot-framework.svg"><img src="assets/agentpilot-framework.svg" width="100%" alt="AgentPilot 框架"></a>
</p>

### 🧩 挑战一：提升 Agent 的学习能力

**问题所在**。大多数 Agent 能执行任务，但并未真正从经验中学习。

真正的自我改进要求 Agent 能够：
- 从反馈中学习；
- 复用成功的经验；
- 避免重蹈覆辙；
- 合理分配改进预算。
  
#### ✅ AgentPilot 的方案：从反馈中学习改进策略

AgentPilot 维护一个**共享搜索状态（Shared Search State）**。

它记录：
- 已尝试的版本；
- 版本谱系；
- 成功与失败的尝试；
- 尚未探索的方向；
- 剩余的改进预算。

基于这一状态，AgentPilot 做出三个决策：
- **D1 — 选择父版本**：应该改进哪个版本？
- **D2 — 生成方向**：是探索新想法，还是打磨已有方向？
- **D3 — 选择行动**：哪个方向最有前景且可行？

每次试验结束后，结果会反馈回系统。Agent 由此学会该优先做什么、避免什么，以及下一步精力投在哪里。

AgentPilot 支持两种互补的学习机制：

**基于 UCB 的策略学习**使用 KL-UCB 指导父版本与方向的选择。
- 利用有效、可归因的反馈更新结果统计。
- 在已验证的有效性与不确定性、探索之间取得平衡。

**基于记忆的策略学习**把经验提炼进策略记忆（Policy Memory）。
- 存储可复用的经验教训，附带适用条件与具体指导。
- 随着新证据的到来，强化、修订或淘汰相应的经验教训。

简而言之，AgentPilot 帮助 Agent 成为**更好的学习者——而不只是更好的执行者**。

---

### 🧩 挑战二：超越渐进式修补

**问题所在**。大多数 Agent 只会改进已有之物。

它们修补 bug、调整参数，在熟悉的方法上做小幅改动。

但真正的进步不止于渐进式修补。

一个能自我改进的 Agent 还应该能够：
- 质疑当前方法的局限；
- 提出根本不同的方法；
- 探索新的推理方式、工具用法与工作组织方式；
- 验证这些新想法能否带来真实收益。

#### ✅ AgentPilot 的方案：从修补方法到发明方法

AgentPilot 的[研究工作流](agentpilot/integrations/arena/docs/research-ZH.md)围绕明确的能力假设组织研究。

提案者（proposer）研究任务、当前 harness 以及过往证据。

随后识别出：
- 缺失什么能力；
- 什么新方法可以补上这一能力；
- 什么证据能支持或否定这个想法。
执行者（worker）实现并测试所提议的方法。
它负责调试、记录实现过程，并返回基于实际执行的证据。

简而言之，AgentPilot 帮助 Agent 从"**修补已有的**"走向"**发明所需的**"。

---

<a id="evaluation-with-rsi-arena"></a>

### 🧩 挑战三：评估学习能力与泛化能力

**问题所在**。大多数基准测试衡量的是 AI 系统已经掌握的东西。

它们测的是一组固定任务上的表现。

但衡量一个自我改进系统，不能只看它的初始分数。

我们还需要知道：
- 它能否从反馈中学习？
- 它的提升速度有多快？
- 它的改进能否迁移到新任务上？

#### ✅ RSI Arena 的方案：把任务基准变成学习基准

RSI Arena 把现有的任务基准扩展为对学习能力的评估。

它保留原有的任务与评分方式。

并增加了一套受控协议，用于度量多次试验中的改进。

**RSI Arena** 评估两项关键能力：
- **学习能力**：度量在固定预算内，系统从初始性能提升了多少。
- **泛化能力**：在未参与改进过程的未见任务上评估最终系统。

同一协议也可用于比较由以下不同要素构建的系统：
- 模型；
- Harness；
- 改进策略；
- 训练或搜索方法。

简而言之，RSI Arena 度量的**不仅是 AI 的表现有多好**，**还有它学得有多好、改进有多快、泛化有多强**。

<a id="arena-benchmarks"></a>
<a id="arena-methods"></a>

<a id="experimental-setup"></a>
<a id="observed-baseline-results"></a>

<a id="agentpilot-in-action"></a>

## 📊 AgentPilot 实战

我们在 **AIME 2024+2025** 和 **Terminal-Bench 2.1** 上评估 Agent 的学习与改进能力。

我们比较 AgentPilot 的两个变体：
- **基于 UCB 的策略学习**：使用 KL-UCB 指导父版本与方向的选择；
- **基于记忆的策略学习**：把经验提炼成可复用的策略记忆。

同时与四个基线对比：**Codex**、**DeepSeek Harness**、**OpenEvolve**、**ShinkaEvolve**

这些配置的差异在于**如何选择下一步改进**：

| 方法 | 决策方式 |
| --- | --- |
| **[Codex](https://github.com/openai/codex) / [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)** | 由 LLM 根据当前会话轨迹（已做的修改、工具输出和开发反馈）选择下一处代码改动。 |
| **[OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve)** | 每一步从三种方式中选择：候选池均匀采样（20%）、归档均匀采样（70%），或按评估分加权的候选池采样（10%）。 |
| **[ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve)** | 先随机选择一个候选组，再按权重采样一个版本——权重随分数升高、随已记录的修改尝试次数降低。 |

对 OpenEvolve 和 ShinkaEvolve 而言，上述规则只决定起始版本；随后由 LLM 结合其代码、参考程序与评估反馈提出修改。

所有方法都用 Arena 进行评估，同时保留各自的执行工作流。详见[实验设置](arena/docs/evaluation-ZH.md#experimental-setup)。

<a id="execution-vs-learning"></a>

### 1. Agent 的学习能力有多强？

任务表现告诉我们 Agent **今天**能做什么。

对自我改进的 AI 而言，我们还要度量它学得有多好、能提升多少。

经过 **10 次改进尝试**，AgentPilot 在未见任务上的表现提升为：
- **AIME 2024+2025 上提升 22.2 个百分点**
- **Terminal-Bench 2.1 上提升 24.5 个百分点**

**核心结论**：关键在于 Agent 从经验中学习的效率，以及它能成长到多远。

![迄今为止被接受的程序：AgentPilot 与各基线在 AIME 和 Terminal-Bench 2.1 上全量 Seen 与 Unseen 的表现](assets/results/01-combined-progress.png)

![AgentPilot 与各基线的初始参考成绩与最终 Unseen 成绩](assets/results/04-initial-final-performance.png)

<a id="learning-progress"></a>

### 2. 小模型做出更好的下一步决策

AgentPilot 由一个 **9B 策略模型**驱动，引导 Agent 的改进过程。

AgentPilot 决定 Agent 的下一步行动：
-**下一步尝试什么**
-**在哪些经验基础上继续**
-**如何分配改进预算**

AgentPilot 不负责执行整个任务。

它的角色是为 Agent 选出下一步行动。

尽管**9B 策略模型**远小于 **DeepSeek V4 Flash（总参数 284B）**，在我们的实验中，它做出的策略决策却更胜一筹。

![六种方法在 10 次尝试中的表现，含能力里程碑以及候选分数的均值与波动](assets/results/02-seen-quality.png)

在两个基准上，UCB 与基于记忆的策略学习的平均已见（seen）样本得分都超过全部四个基线。

在 Terminal-Bench 2.1 上：
- **AgentPilot：63.8%**
- **最佳基线：55.5%**

AgentPilot 的策略在候选程序之间的波动也更小。

核心结论：在决定下一步尝试什么时，更好的策略学习可能比模型规模更重要。

一个 9B 策略模型可以比大得多的模型更有效地引导改进。

<a id="policy-and-capability"></a>

### 3. 在线策略学习带来能力发现

AgentPilot 不只是修复已知的失败。

它的策略能够发现并探索新能力。

**在 Terminal-Bench 2.1 上：**
- **基于 UCB 的策略学习**利用一个实用状态探针（state probe）的反馈来引导下一个候选。
- 未见任务准确率从 55.1% 提升至 63.3%。

**基于记忆的策略学习**把失败转化为可复用的策略：
- 重试失败后，它要求有新鲜且匹配的证据才允许复用。
- 在配对评估中，一次带防护的重试比其父版本多解出一道任务。
- 它在回放保存的命令前，增加了一道实时状态检查。
- Agent 先检查当前环境，再判断过往命令是否仍然有效。

**核心结论**：**在线策略学习**帮助 Agent 发现并验证新行为——而不只是修补现有方法。

![在 12 道 Seen 任务上的配对反馈引导 UCB 与基于记忆的策略学习；另一条曲线显示全部 24 道 Seen 任务上最佳已接受分数](assets/results/03-policy-on-curve.png)

[实验细节](arena/docs/evaluation-ZH.md)

## 📖 代码结构

> **图例**：⚡ AgentPilot 核心 | 🛡️ 评估学习能力 | 🔧 集成 | 🧬 技能进化

```text
AgentPilot/
├── agentpilot/                  ⚡ AgentPilot 核心与自有集成
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── configs/                策略模板与可运行的合成配置
│   ├── src/agentpilot/          搜索、策略、实现、评估、CLI
│   └── integrations/
│       └── arena/              🔧 独立分发的 AgentPilot → Arena 集成
│
├── arena/                      🛡️ 度量学习能力与泛化能力
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── examples/               公开的正式实验配置
│   └── src/rsi_arena/
│       ├── benchmarks/         AIME、TB2.1、SWE 与 BrowseComp 适配器
│       └── baselines/          Codex、DSH、OpenEvolve、ShinkaEvolve
│
└── openspace/                  🧬 OpenSpace 项目
    ├── README.md               技能进化、安装与云端访问
    ├── pyproject.toml
    ├── openspace/              运行时、技能引擎、记忆与云端客户端
    ├── apps/                   本地仪表盘与 TUI
    └── legacy/v1/              保留的 OpenSpace v1（自带独立环境）
```

## 🔗 相关项目

### 基准与评估

- **[Harbor](https://github.com/harbor-framework/harbor)**：在容器化环境中评估 Agent 的框架。
- **AIME 2024+2025**：竞赛数学题，来自 [AIME 2024](https://huggingface.co/datasets/Maxwell-Jia/AIME_2024) 和 [AIME 2025](https://huggingface.co/datasets/yentinglin/aime_2025)。
- **[Terminal-Bench 2.1](https://github.com/harbor-framework/terminal-bench-2-1)**：在终端环境中完成复杂任务的基准测试。
- **[SWE-bench Verified](https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified)**：经人工校验的、解决真实 GitHub issue 的任务。
- **[BrowseComp-Plus](https://huggingface.co/datasets/Tevatron/browsecomp-plus)**：基于固定网页文档语料的深度研究基准。

### 方法与基线

- **[Codex](https://github.com/openai/codex)**：编辑代码并执行终端命令的编码 Agent。
- **[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)**：围绕模块化插件架构构建的 Agent harness。
- **[OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve)**：AlphaEvolve 的开源实现，用于程序进化。
- **[ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve)**：利用 LLM 进行高效程序进化的框架。

---

<div align="center">

</div>
