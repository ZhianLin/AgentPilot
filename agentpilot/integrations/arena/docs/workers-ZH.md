**简体中文** | [English](workers.md)

# 接入一个 Worker

worker 会运行你的编码 harness 来修改代码并进行实验。将下面任意一份配置保存为 `runs/my-agent/worker.toml`：

| 模式 | 模型与登录 |
| --- | --- |
| `native` | 使用 harness 既有的配置。 |
| `provider` | 为本次运行提供模型与 provider。 |

保存文件后，继续[② 程序与任务](../README.md#program)。setup 在生成 runtime 配置时会读取该文件。

同一份配置还可以运行一个可选的[准备任务](preparation.md)，在 setup 之前找到缺失的初始程序或评估。其独立的提示词包含 Arena 测量接口与所需的 handoff 格式。

<a id="native"></a>

## 使用 harness 的模型与登录

安装并登录 CLI，然后设置其可执行文件路径：

```toml
[worker]
backend = "codex"
mode = "native"
command = ["/absolute/path/to/codex"]
runtime_root = "/absolute/path/to/worker-runtime"
sandbox_backend = "host"
reservation_usd = 2.0
```

`runtime_root` 用于在仓库之外存放临时文件。Hermes 还会在其登录 profile 旁边创建并删除一个临时 profile。`host` 使用 harness 自身的执行权限。`reservation_usd` 为每个任务分配一笔预算额度。

预设包括：`codex`、`claude_code`、`hermes`、`nanobot`、`codebuddy` 和 `dsh`。请为无人值守执行配置好 CLI 的权限。如果使用自定义配置目录，应将其变量（例如 `CODEX_HOME`）加入 `env_allowlist`；凭据变量则加入 `secret_env_names`。

<a id="provider"></a>

## 使用 OpenRouter 等 provider

把同一个 worker 表改为 `mode = "provider"`，然后添加：

```toml
[worker.provider]
name = "openrouter"
model = "vendor/model-id"
api_key_env = "OPENROUTER_API_KEY"
```

通过环境变量或仓库根目录的 `.env` 提供 `OPENROUTER_API_KEY`。setup 会把 key 名称加入生成的配置；OpenRouter 端点会自动填入。

若使用其他兼容服务，请设置 `name` 与 `base_url`。Codex 使用 Responses，Claude Code 使用 Messages，nanobot/CodeBuddy 使用兼容的模型端点。Hermes 预设支持 OpenRouter。

<a id="custom-command"></a>

## 其他 harness（自定义命令）

当你的 harness 没有内置预设时使用本节，例如公司内部的编码 agent。保留上文选定的 `native` 或 `provider` 模式，并把 `backend` 与 `command` 替换为：

```toml
backend = "command"
command = ["/absolute/path/to/my-worker", "--task-file", "{prompt_file}", "--cwd", "{workspace}", "--session-id", "{session_id}", "--state-dir", "{session_root}"]
```

请使用你的 harness 实际的非交互命令与旗标。本例传递了一个任务文件、工作目录、全新的 session ID 与私有状态目录。wrapper 必须以空历史启动，并把全部会话状态与自动 memory 放入该目录。它必须继续单独使用自己既有的登录/模型配置。两个会话占位符都是必需的；缺少隔离绑定的不透明命令会被拒绝。

如果你的 wrapper 通过环境变量接收会话设置，则改为绑定两者：

```toml
[worker.session_env]
MY_SESSION_ID = "{session_id}"
MY_SESSION_DIRECTORY = "{session_root}"
```

wrapper 必须实际消费这些变量。AgentPilot 可以强制注入全新取值并执行清理，但无法强制任意外部程序的内部行为。

任务默认通过 stdin 发送。当你的 CLI 期望一个参数时，使用 `{prompt}` 或 `{prompt_file}`。harness 必须在退出前将其代码改动留在 `{workspace}` 中。

对于 provider 模式，把这三个值全部映射为 wrapper 读取的变量：

```toml
[worker.provider_env]
MY_MODEL = "{model}"
MY_BASE_URL = "{base_url}"
MY_API_KEY = "{api_key}"
```

DSH 的 provider 覆盖同样使用消费这些变量的 wrapper/profile。其他预设会自动配置 provider。

## 会话隔离

proposer/policy 调用与执行 worker 复用认证与模型设置，但使用相互独立的 CLI 会话。每次启动（包括重试与并发任务）都会获得全新的会话状态。已知的 resume/continue/fork 选项与固定 session ID 会被拒绝，继承自父会话的环境变量会被移除。内置命令在 runtime 追加其隔离旗标之前，不能包含选项终止符（`--`）。AgentPilot 显式提供的任务提示词、仓库文件与证据仍然可用。

| 后端 | 隔离方式 |
| --- | --- |
| Codex | `exec --ephemeral`，无提示词历史，禁用自动 memory。 |
| Claude Code / CodeBuddy | 全新 UUID，`--no-session-persistence`，禁用自动 memory。 |
| Hermes | 一次性 profile，拥有自己的历史/memory 存储，禁用 memory provider，凭据池原生回退到既有登录。OAuth 授权不会被复制。私有的 `.env` 投影会移除会话选择器，并在不修改原文件的情况下保留显式 provider 覆盖。请使用加入 allowlist 的 `HERMES_HOME` 选择源 profile，而不是 `--profile`。 |
| nanobot | 全新 `--session`，位于私有 config 相对路径的会话存储，显式任务工作区而非登录默认工作区/memory。proposer 工作区为空；执行工作区包含任务 checkout。 |
| DSH | 一次性 `headless` profile 加一个最终 overlay，隔离会话、搜索与附件存储。登录/模型设置保留在原始 DSH home 中。 |
| 自定义命令 | 由 wrapper 消费的显式 `{session_id}` 与 `{session_root}` 绑定。 |

请使用支持所列旗标与存储行为的 CLI 版本（Hermes 需要共享 profile 的凭据回退；nanobot 需要 config 相对路径的会话存储）。不受支持的 CLI 会导致调用失败；runtime 不会在关闭隔离的情况下重试。临时状态会在正常完成、启动失败与超时后清理。`host` 仍是所配置的执行策略；会话隔离不会限制文件系统访问。

## 复用 worker 进行 proposer 与 policy 调用

Arena 的 **research** 命令默认使用 `--proposer-access auto` 与 `--policy-access auto`。每个角色在存在已配置 API 凭据时使用该凭据；当凭据缺失时，则以 worker 的模型与登录调用已配置的 worker CLI。上述七种后端在 `native` 与 `provider` 两种模式下均受支持。来自 API 的认证失败不会触发切换到 worker 访问。

即使 API key 可用也要使用 worker 时，在 research 命令中添加这些旗标：

```bash
--proposer-access worker --policy-access worker
```

`--policy-access` 控制 Textual Policy Learning 的 ranker 与 summarizer。改用 `api`（而非 `auto`）可强制要求 API，并在缺少 key 时立即失败。API key 名称来自 `environment.settings.provider_runtime.providers`；没有绑定信息的旧版 OpenRouter 配置使用 solver 已配置的 key 名称。

worker 访问会保留 worker 的 model/provider 与生成设置。请在 worker CLI 或 `worker.toml` 中设置这些内容；不要为这些调用传入不同的 `--model` 或 API 端点 allowlist。每次调用都使用全新的临时目录与隔离的 CLI 会话，接收对话与工具定义，并返回 JSON。proposer 的多轮历史由 AgentPilot 显式提供；执行 worker 的会话历史永远不会被附加。AgentPilot 会验证并执行所请求的 proposer 工具。已保存的回复会在中断后重放；没有回执的已派发调用不会被重复。恢复运行时，请保持相同的访问模式与 worker profile。

自定义命令可以把 JSON 回复写入 `AGENTPILOT_COMPLETION_OUTPUT` 指定的路径，或通过 stdout 返回。所提供的提示词描述了输出契约。内置 CLI 也可以在其临时工作区中保存 `agentpilot-response.json`。任何登录 token 都不会被复制进 runtime TOML 或提示词。

CLI 计费仍由外部结算：每次完成的调用都保留其预算预留，实际金额未知而非零。CLI token 用量在报告时予以记录。API 的 temperature/output-token 设置不会覆盖 worker CLI 的生成设置；超时与响应字节上限仍然适用。

基准任务 solver 与 UCB embedding 模型保留各自的 provider 要求。特别是，完整的 Arena 运行仍需要任务 solver 的 API；`--proposer-only` 可以仅凭 worker 登录检视既有证据。旧版单次行动 campaign 与自定义核心 adapter 沿用其既有的 provider 组装方式。
