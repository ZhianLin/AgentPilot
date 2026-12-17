**简体中文** | [English](host-coding.md)

# 在你的编码 agent 中使用 AgentPilot

使用 `/agentpilot`（或下表中你的宿主的调用写法）来准备并运行一个 RSI 实验。当前 agent 会补全缺失的 task/eval 输入，然后在其 adapter 与 evaluation 就绪时启动现有的 Arena 或核心 runner。如果缺少前置条件，它会说明需要什么；它不会用自己的编辑循环取代 AgentPilot。

<a id="install-once"></a>

## 一次性安装

在仓库根目录执行：

```bash
python install.py --host codex
```

安装器会在 `~/.local/share/agentpilot/host-runtime` 创建一个专用 runtime，安装核心包，对其进行检查，并添加 `agentpilot` skill。如果已安装 `uv`，它会选用 Python 3.12；否则请用 Python 3.11+ 且 `venv`/pip 可用的解释器来运行安装器。runtime 安装可能下载 Python 或构建依赖。它不会修改模型设置或凭据、不会安装项目依赖，也不会启动模型或 benchmark 运行。其输出会给出确切的 Python 启动器与 skill 路径。

使用 `--prefix /path/to/runtime` 选择不同的 runtime，用 `--skill-dir /path/to/skills` 选择某个宿主的 skill 根目录。在更新后的 checkout 中重新运行同一命令即可完成更新。更新会在替换 runtime 之前检查 skill 文件冲突，保留无关文件，并拒绝覆盖在本安装器之外被修改过的 skill。它从不 commit 或 push。

如果你更倾向于使用 uv 的工具安装方式：

```bash
uv tool install --python 3.12 ./agentpilot
agentpilot setup --host codex
```

<a id="supported-hosts"></a>

### 支持的宿主

使用 `python install.py --host NAME`。所有宿主共用同一个 skill；安装器会选择对应宿主的 skill 目录与调用方式。

| 宿主 | `NAME` | 默认 skill 目录 | 调用方式 |
| --- | --- | --- | --- |
| Codex | `codex` | `~/.agents/skills` | `$agentpilot` 或 `/skills`；可选下文的桌面插件。 |
| Claude Code | `claude-code` | `~/.claude/skills` | `/agentpilot` |
| OpenCode | `opencode` | `~/.config/opencode/skills` | CLI：`/agentpilot`（已在 1.19.5 验证）；V2 还支持 `@agentpilot`。 |
| Cursor | `cursor` | `~/.cursor/skills` | `/agentpilot` |
| GitHub Copilot CLI | `copilot` | `~/.copilot/skills` | `/agentpilot` |
| Meta Muse Code | `muse` | `~/.agents/skills` | `/agentpilot` |
| CodeBuddy Code | `codebuddy` | `~/.codebuddy/skills` | `/agentpilot` |
| Hermes Agent | `hermes` | `~/.hermes/skills` | `/agentpilot` |
| nanobot | `nanobot` | 其配置的 `workspace/skills` | `$agentpilot` |
| DeepSeek Harness | `dsh` | `~/.agents/skills` | `/agentpilot`（需启用 skill 支持）。 |
| Grok Build | `grok` | `~/.grok/skills` | `/agentpilot` |
| WorkBuddy | `workbuddy` | ZIP 导出 | 通过 Skills 导入生成的 ZIP，然后选择它。 |

OpenCode、Hermes 和 DSH 分别遵循 `XDG_CONFIG_HOME`、`HERMES_HOME` 和 `DSH_AGENTS_HOME`。nanobot 会读取其默认配置，失败时回退到 workspace 环境设置；如需独立实例请使用 `--skill-dir`。对于其他兼容宿主，使用 `--host generic --skill-dir /its/documented/skills/path`。

宿主需要支持 skill、本地文件编辑和命令执行。仅有 CLI 并不代表具备这些能力。WorkBuddy 的 ZIP 中包含绝对路径的 runtime 启动器：请在将要运行该 skill 的机器上进行导出。WorkBuddy 与 CodeBuddy 是不同的产品；本文不假定存在任何 WorkBuddy CLI 或斜杠命令写法。Grok Build 指本地编码 agent，而非 Grok Bot。这里的 Muse 指 Meta Muse Code。如果新安装的 skill 不可见，请重启宿主或开启新会话。

这些集成方式遵循 [AutoSwarm 的宿主配置](https://github.com/HKUDS/AutoSwarm/blob/main/src/autoswarm/setup.py) 以及[注册表](../src/agentpilot/host/hosts.py)中链接的宿主文档。安装 skill 后，宿主即可准备输入并操作 AgentPilot。正式 worker 则需要单独的 adapter 来处理任务输入、执行选项和结果；仅有 CLI 是不够的。

<a id="codex-plugin"></a>

### 可选的 Codex 插件与 @ 入口

仓库中还包含一个本地 Codex 插件。在支持插件的 Codex CLI 上，可以一起安装 runtime、skill 与插件：

```bash
python install.py --host codex --plugin
```

`--plugin` 会将本 checkout 注册为一个本地 marketplace，并在 Codex 中安装其 AgentPilot 插件。等价的仅插件命令为：

```bash
codex plugin marketplace add .
codex plugin add agentpilot@agentpilot-local
```

另一种方式：在 Codex 中打开本仓库，并在 Plugins 中从 `agentpilot-local` 源安装 AgentPilot。开启新会话后用 `@` 选择已安装的插件。它的 onboarding skill 会定位或安装核心 runtime，并加载同一套编码工作流。这是一个在本地执行的本地插件；它尚未发布到公共插件目录。插件的可用性与 `@` 选择取决于客户端；仅运行 `setup --host codex` 安装的是 skill 而非插件。参见[官方插件指南](https://developers.openai.com/plugins/build/plugins)。

### 其他组件

```bash
python install.py --host claude-code --components agentpilot openspace rsi-arena
```

这会在 Claude Code 中添加 `/agentpilot`、`/openspace` 和 `/rsi-arena`（在 Codex CLI 中这些名称使用 `$`）。后两者是进入其现有配置流程的引导入口：OpenSpace 仍需要其 runtime 和 MCP 连接，Arena 仍需要所选 benchmark 的依赖、任务与模型配置。它们仅在显式请求时安装，不会包含在普通编码运行中。冒号命名空间属于宿主的插件系统，与这些 skill 名称无关。

## 在项目中启动

```text
$agentpilot Help me improve this project's performance and make it run faster.
```

直接单独调用也可以。agent 会读取项目，在可行时推断出有用的目标，并准备合适的检查项。当有可用的 evaluator 时，它会执行一次初始测量。对于性能任务，这包括有代表性的 workload 和正确性检查。它只会询问无法推断的必要信息。准备工作使用宿主的常规工具，无需单独的会话或 JSON 计划。

agent 会根据实际配置与评估结果来判断就绪状态。在具备兼容的 adapter、可用的 evaluation、model/worker 访问与预算的情况下，它会通过现有 runner 进入 **proposer → worker → eval → policy feedback** 流程。runner 负责管理候选变更、运行记录与恢复。普通项目测试仍需要 environment adapter 才能进入这一循环。

<a id="datasets-and-evaluation"></a>

## 数据集与评估

**已配置完成：** 把 runtime 配置或已有的运行目录交给 agent。它会按照与该配置相匹配的 [Arena 集成](../integrations/arena/README.md)、[核心环境](environment-adapters.md) 或 [Arena benchmark 指南](../../arena/README.md)执行。正式的 UCB/Textual Policy Learning 循环及其持久化状态保持不变。

**缺少 task 或 eval：** 当前 agent 会检查项目、准备缺失的输入并验证实际的 evaluator。它可以使用[现有的准备接口](../integrations/arena/docs/preparation.md)而无需再派发一个 worker。就绪后它会启动已配置的 runner；否则会报告缺失的前置条件。尚不支持对任意项目自动进行正式集成。内置的 Arena 配置面向 AIME 或 Terminal-Bench 上的 Harbor/Terminus 2；其他项目需要已实现的 [environment adapter](environment-adapters.md)。

**自定义 eval：** 给出命令与成功判据，例如：`Use python evaluation/check.py; preserve output quality while reducing runtime.` agent 会验证该命令确实度量了目标并能检测相关失败。正式运行还需要对应的任务来源、worker 和 environment adapter。仅有一条可以通过的测试命令或静态配置检查是不够的。

**模型访问：** 当 API 凭据缺失时，Arena 研究运行器可以为 proposer 和 Memory policy 调用复用已配置 worker CLI 的模型/登录。使用 `--proposer-access worker --policy-access worker` 显式选择该方式。任务评估与 UCB embeddings 仍保留其 provider 要求；自定义核心 adapter 自行负责其 provider 组装。CLI 调用仍受预算限制且按外部计费，因此复用登录并不能让整个循环完全免费。参见 [worker 访问](../integrations/arena/docs/workers.md#reuse-the-worker-for-proposer-and-policy-calls)。

**A/B/C 数据集：** 遵循所选正式环境的协议。A 提供开发证据，B 提供验证反馈，C 则保留到最终评估才使用。不要用 C 来指导后续改进。发现项目测试并不会自动创建这些划分。

## 检查与恢复

安装器会返回一个使用其自带 Python 的绝对路径启动器。它接受 `validate-config`、`run` 和 `resume` 等核心命令；请使用实际安装了所选 adapter 与 provider 依赖的环境。仅通过配置验证并不能证明 evaluator 可以运行。

一个可选的只读助手可以提示项目现有的 pytest、unittest、Node、Cargo 和 Go 测试命令：

```bash
agentpilot project inspect --cwd /path/to/project
```

它既不执行检查，也不创建会话。agent 也可以直接使用项目常用的工具来发现并运行测试。

从会话与项目产物继续准备工作。使用原有的 runner 与运行标识来恢复实验。不存在单独的宿主改进循环。重新运行安装会更新受管理的 skill，同时保护本地修改。

[已安装的 skill](../src/agentpilot/host/skills/agentpilot/SKILL.md) 包含路由规则；[正式工作流详情](../src/agentpilot/host/skills/agentpilot/references/formal.md) 仅在相关时才会加载。由 agent 决定如何准备不完整的输入；已配置的 runner 负责 policy 学习与评估。commit 限制仍然适用：在“禁止 commit”的总括指令下，无法使用会创建候选 commit 的 runner。
