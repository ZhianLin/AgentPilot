**简体中文** | [English](legacy-campaigns.md)

# 旧版 Campaign（Legacy Campaigns）

最初的 `agentpilot-arena launch` 工作流参考。它使用旧版 Codex worker。原生/provider worker 请遵循[当前设置指南](../README.md)。先完成[仓库安装](../../../../README.md#quick-start-harness)。在同一个 Bash 会话中从仓库根目录运行命令，并为每个工作流使用独立的 run 与 trace 目录。

方法标识 `memory` 与 `ucb` 分别选择 Textual Policy Learning 与基于 UCB 的策略学习（UCB-based Policy Learning）。

<a id="aime"></a>

## AIME

### ① 设置路径与模型

复制准备模板：

```bash
mkdir -p runs/aime
cp agentpilot/integrations/arena/examples/aime-build.env.example runs/aime/build.env
chmod 600 runs/aime/build.env
```

填写 `runs/aime/build.env` 中的路径、修订、模型 ID 与限额。启动前填好 campaign 运行 ID；仅 UCB 需要的字段只在使用 UCB 时填写。将 `TRACE_ROOT` 设为一个为本运行预留的全新空目录；不要复用其他研究或旧版运行的 trace。API key 保存在仓库根目录的 `.env`；`PROVIDER_KEY_ENV` 指定包含该 key 的变量名。benchmark 执行需要 Docker 与 bubblewrap。

```bash
set -a
. runs/aime/build.env
set +a

ARENA_ROOT="$REPOSITORY_ROOT/arena"
INTEGRATION_ROOT="$REPOSITORY_ROOT/agentpilot/integrations/arena"
INTEGRATION_PYTHON="$INTEGRATION_ROOT/.venv/bin/python"
INTEGRATION_CLI="$INTEGRATION_ROOT/.venv/bin/agentpilot-arena"
CONFIG_ROOT="$EXPERIMENT_ROOT/config"
RUNTIME_ROOT="$EXPERIMENT_ROOT/state"
TASKS_ROOT="$EXPERIMENT_ROOT/tasks"
ROOT_BASELINE="$EXPERIMENT_ROOT/root-baseline.json"
ENV_FILE="$REPOSITORY_ROOT/.env"
export PYTHONPATH="$REPOSITORY_ROOT/agentpilot/integrations/arena/src:$REPOSITORY_ROOT/arena/src:$REPOSITORY_ROOT/agentpilot/src"
export DOCKER_HOST="$AIME_DOCKER_HOST"
```

### ② 准备 Harbor 与程序

受信任的 Harbor checkout 与待改进的程序保持分离。对于已有的 checkout，请核对其修订而不是重新克隆。

```bash
git clone "$HARBOR_REMOTE" "$TRUSTED_HARBOR_ROOT"
git -C "$TRUSTED_HARBOR_ROOT" checkout --detach "$HARBOR_REVISION"
uv sync --project "$TRUSTED_HARBOR_ROOT" --locked --python 3.12

git clone "$HARBOR_REMOTE" "$PROGRAM_REPOSITORY"
git -C "$PROGRAM_REPOSITORY" checkout --detach "$HARBOR_REVISION"
```

`ROOT_COMMIT` 必须与干净的程序 checkout 一致；`TRUSTED_HARBOR_COMMIT` 与 `TRUSTED_HARBOR_TREE` 必须与受信任 checkout 一致。复用测量结果时，保持这些修订、`ROOT_AVAILABLE_AT` 以及所提供的 build overlay 不变。

### ③ 构建任务环境

加载下方完整的 builder 参数并运行 bootstrap 构建。它创建任务树并固定共享的 AIME 镜像；不调用模型。在生成 campaign 配置之前先测量起始程序。

```bash
BUILD_ARGS=(
  --split-manifest "$SPLIT_MANIFEST"
  --output-dir "$CONFIG_ROOT"
  --runtime-root "$RUNTIME_ROOT"
  --trace-root "$TRACE_ROOT"
  --tasks-root "$TASKS_ROOT"
  --name-prefix "$NAME_PREFIX"
  --root-commit "$ROOT_COMMIT"
  --root-available-at "$ROOT_AVAILABLE_AT"
  --proposer-model "$AGENTPILOT_PROPOSER_MODEL"
  --proposer-max-output-tokens "$AGENTPILOT_PROPOSER_MAX_OUTPUT_TOKENS"
  "$AGENTPILOT_PROPOSER_REASONING_FLAG"
  --ranker-model "$AGENTPILOT_RANKER_MODEL"
  --ranker-max-output-tokens "$AGENTPILOT_RANKER_MAX_OUTPUT_TOKENS"
  --summarizer-model "$AGENTPILOT_SUMMARIZER_MODEL"
  --summarizer-max-output-tokens "$AGENTPILOT_SUMMARIZER_MAX_OUTPUT_TOKENS"
  --harness-model "$AGENTPILOT_HARNESS_MODEL"
  --program-model "$AGENTPILOT_PROGRAM_MODEL"
  --trusted-harbor-root "$TRUSTED_HARBOR_ROOT"
  --trusted-harbor-commit "$TRUSTED_HARBOR_COMMIT"
  --trusted-harbor-tree "$TRUSTED_HARBOR_TREE"
  --program-repository "$PROGRAM_REPOSITORY"
  --build-network-overlay "$BUILD_NETWORK_OVERLAY"
  --build-network-overlay-sha256 "$BUILD_NETWORK_OVERLAY_SHA256"
  --codex-executable "$CODEX_EXECUTABLE"
  --docker-executable "$DOCKER_EXECUTABLE"
  --docker-host "$AIME_DOCKER_HOST"
  --git-executable "$GIT_EXECUTABLE"
  --bwrap-path "$BWRAP_PATH"
  --diagnostic-python "$DIAGNOSTIC_PYTHON"
  --provider-key-env-name "$PROVIDER_KEY_ENV"
  --rounds "$AIME_ROUNDS"
  --directions "$AIME_DIRECTIONS"
  --planning-attempts "$AIME_PLANNING_ATTEMPTS"
  --processes "$AIME_PROCESSES"
  --planning-batches-per-process "$AIME_PLANNING_BATCHES_PER_PROCESS"
  --stalled-resumes "$AIME_STALLED_RESUMES"
  --worker-slots "$AIME_WORKER_SLOTS"
  --wave-size "$AIME_WAVE_SIZE"
  --replicates "$AIME_REPLICATES"
  --cell-concurrency "$AIME_CELL_CONCURRENCY"
  --invalid-cell-retries "$AIME_INVALID_CELL_RETRIES"
  --program-worker-timeout-seconds "$AIME_PROGRAM_WORKER_TIMEOUT_SECONDS"
  --cell-wall-timeout-seconds "$AIME_CELL_WALL_TIMEOUT_SECONDS"
  --cell-max-cost-usd "$AIME_CELL_MAX_COST_USD"
  --action-settled-cost-stop-usd "$AIME_ACTION_SETTLED_COST_STOP_USD"
  --codex-timeout-seconds "$AIME_CODEX_TIMEOUT_SECONDS"
  --diagnostic-timeout-seconds "$AIME_DIAGNOSTIC_TIMEOUT_SECONDS"
  --max-reworks "$AIME_MAX_REWORKS"
  "$VISIBLE_A_REJECTION_FLAG"
)

install -d -m 0700 "$CONFIG_ROOT" "$RUNTIME_ROOT"
git -C "$PROGRAM_REPOSITORY" worktree prune

"$INTEGRATION_PYTHON" -m agentpilot_arena.aime.build_experiment \
  "${BUILD_ARGS[@]}" \
  --method memory

"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$NAME_PREFIX-bootstrap.toml"
```

#### 测量起始程序

先运行一个任务，然后在同一个 checkpoint 上继续其余的 visible-A 任务。这些命令会调用任务 solver。

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.aime.measure_root \
  --config "$CONFIG_ROOT/$NAME_PREFIX-bootstrap.toml" \
  --split-manifest "$SPLIT_MANIFEST" \
  --output "$ROOT_BASELINE" \
  --env-file "$ENV_FILE" \
  --limit 1
```

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.aime.measure_root \
  --config "$CONFIG_ROOT/$NAME_PREFIX-bootstrap.toml" \
  --split-manifest "$SPLIT_MANIFEST" \
  --output "$ROOT_BASELINE" \
  --env-file "$ENV_FILE"
```

当摘要报告 `"complete": true` 且没有无效 cell 时继续。如果程序或测量设置发生变化，请收集新的 baseline。绝不要对同一个输出同时运行两个写入者。

#### 生成已测量的配置

生成已测量的 Textual 配置及其配套的 Arena 文件：

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.aime.build_experiment \
  "${BUILD_ARGS[@]}" \
  --method memory \
  --root-baseline "$ROOT_BASELINE"

"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$NAME_PREFIX-memory.toml"
```

#### 可选：同时生成 UCB

UCB 还需要一个已通过验收的 semantic calibration bundle，以及由 `MANAGEMENT_KEY_ENV` 指定的 OpenRouter 管理 key 变量。在 `build.env` 中填好这些字段后，重新生成两个配置：

```bash
: "${SEMANTIC_CALIBRATION_BUNDLE:?}"
: "${MANAGEMENT_KEY_ENV:?}"

UCB_ARGS=(
  --semantic-calibration-bundle "$SEMANTIC_CALIBRATION_BUNDLE"
  --management-key-env-name "$MANAGEMENT_KEY_ENV"
)

"$INTEGRATION_PYTHON" -m agentpilot_arena.aime.build_experiment \
  "${BUILD_ARGS[@]}" \
  "${UCB_ARGS[@]}" \
  --root-baseline "$ROOT_BASELINE"

for method in memory ucb; do
  "$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
    --config "$CONFIG_ROOT/$NAME_PREFIX-$method.toml"
done
```

#### 启动、恢复与收尾

在 `build.env` 中设置 `MEMORY_RUN_ID` 与 `MEMORY_ARENA_RUN_ROOT` 并重新加载其值。将生成的配置与其同主干的 `.arena.toml` 和 `.authority.json` 文件保存在一起。

```bash
install -d -m 0700 "$RUNTIME_ROOT"
git -C "$PROGRAM_REPOSITORY" worktree prune
```

```bash
"$INTEGRATION_CLI" launch \
  --config "$CONFIG_ROOT/$NAME_PREFIX-memory.toml" \
  --arena-run-root "$MEMORY_ARENA_RUN_ROOT" \
  --benchmark aime \
  --run-id "$MEMORY_RUN_ID" \
  --env-file "$ENV_FILE"
```

中断后，把 `launch` 换成 `resume` 并保持其余参数不变。不要再次向一个已存在的 run root 启动。对于 UCB，使用其生成的配置以及独立的 `UCB_RUN_ID` 与 `UCB_ARENA_RUN_ROOT` 值。

campaign 完成后，对其进行审计，并在 held-out C 上评估其选出的候选：

```bash
"$INTEGRATION_PYTHON" -m agentpilot.app audit-campaign \
  --config "$CONFIG_ROOT/$NAME_PREFIX-memory.toml" \
  --run-id "$MEMORY_RUN_ID"
```

```bash
"$INTEGRATION_CLI" finalize \
  --config "$CONFIG_ROOT/$NAME_PREFIX-memory.toml" \
  --arena-run-root "$MEMORY_ARENA_RUN_ROOT" \
  --benchmark aime \
  --run-id "$MEMORY_RUN_ID" \
  --env-file "$ENV_FILE"
```

在 `finalize` 中加入 `--retry-inconclusive` 可重试无法判定（inconclusive）的 C 任务。C 结果不会更新改进策略。

如果被杀死的进程留下了一个被认领（claimed）的 action，请先确认其租约（lease）已过期、其进程或容器已停止，然后使用 `agentpilot-arena-recover-action`，并传入原始 config、run ID、action ID 与父提交。恢复时将运行自身的数据库与工作区一起复用。

<a id="tb21"></a>

## Terminal-Bench 2.1

### ① 设置路径与模型

复制准备模板：

```bash
mkdir -p runs/tb21
cp agentpilot/integrations/arena/examples/tb21-build.env.example runs/tb21/build.env
chmod 600 runs/tb21/build.env
```

填写 `runs/tb21/build.env` 中的路径、修订、模型与限额。任务修订必须与 freeze 的 `source_reference` 一致。启动前填好 campaign 运行 ID；仅 UCB 需要的字段只在使用 UCB 时填写。将 `TRACE_ROOT` 设为一个为本运行预留的全新空目录；不要复用其他研究或旧版运行的 trace。API key 保存在仓库根目录的 `.env`；`PROVIDER_KEY_ENV` 指定包含该 key 的变量名。

```bash
set -a
. runs/tb21/build.env
set +a

ARENA_ROOT="$REPOSITORY_ROOT/arena"
INTEGRATION_ROOT="$REPOSITORY_ROOT/agentpilot/integrations/arena"
INTEGRATION_PYTHON="$INTEGRATION_ROOT/.venv/bin/python"
INTEGRATION_CLI="$INTEGRATION_ROOT/.venv/bin/agentpilot-arena"
CONFIG_ROOT="$EXPERIMENT_ROOT/config"
RUNTIME_ROOT="$EXPERIMENT_ROOT/state"
ROOT_BASELINE="$EXPERIMENT_ROOT/root-baseline.json"
```

### ② 准备任务与程序 checkout

受信任的 Harbor checkout 与待改进的程序保持分离。对于已有的 checkout，请核对其修订与 `TB2_REVISION`、`HARBOR_REVISION` 匹配，而不是重新克隆。

```bash
git clone "$TB2_REMOTE" "$TB2_REPOSITORY"
git -C "$TB2_REPOSITORY" checkout --detach "$TB2_REVISION"

git clone "$HARBOR_REMOTE" "$TRUSTED_HARBOR_ROOT"
git -C "$TRUSTED_HARBOR_ROOT" checkout --detach "$HARBOR_REVISION"
uv sync --project "$TRUSTED_HARBOR_ROOT" --locked --python 3.12

git clone "$HARBOR_REMOTE" "$PROGRAM_REPOSITORY"
git -C "$PROGRAM_REPOSITORY" checkout --detach "$HARBOR_REVISION"

"$DOCKER_EXECUTABLE" --host "$BENCHMARK_DOCKER_HOST" info
```

准备与执行全程使用同一个 `BENCHMARK_DOCKER_HOST`。其 Docker daemon 必须以与主机相同的绝对路径看到仓库与运行时目录。

### ③ 准备任务镜像

首次调用下载 verifier 依赖并构建固定（pinned）的镜像。后续调用复用或修复已准备好的环境。这一步不调用模型。

```bash
"$INTEGRATION_PYTHON" -m rsi_arena.benchmarks.tb21.closure_builder prepare \
  --task-repository "$TB2_REPOSITORY" \
  --cache-dir "$TB2_CLOSURE_CACHE" \
  --temp-dir "$TB2_PREPARE_TMPDIR" \
  --verifier-timeout-multiplier "$VERIFIER_TIMEOUT_MULTIPLIER" \
  --docker "$DOCKER_EXECUTABLE" \
  --docker-host "$BENCHMARK_DOCKER_HOST"
```

完整的 89 任务缓存可能很大。镜像分发与缓存细节参见[离线环境参考](../../../../arena/docs/tb21-offline-verifier.md)。

### ④ 构建 bootstrap 配置

加载下方的 builder 参数并运行 bootstrap 构建。它会准备 visible-A/adaptive-B 任务目录和一个 bootstrap TOML。在生成 campaign 配置之前先测量起始程序。

```bash
BUILD_ARGS=(
  --freeze "$FREEZE_PATH"
  --output-dir "$CONFIG_ROOT"
  --tb2-repository "$TB2_REPOSITORY"
  --trusted-harbor-root "$TRUSTED_HARBOR_ROOT"
  --program-repository "$PROGRAM_REPOSITORY"
  --runtime-root "$RUNTIME_ROOT"
  --trace-root "$TRACE_ROOT"
  --codex-executable "$CODEX_EXECUTABLE"
  --diagnostics-python "$INTEGRATION_PYTHON"
  --docker-executable "$DOCKER_EXECUTABLE"
  --docker-host "$BENCHMARK_DOCKER_HOST"
  --docker-inner-address-pool "$DOCKER_INNER_ADDRESS_POOL"
  --offline-verifier-authority "$OFFLINE_VERIFIER_AUTHORITY"
  --provider "$AGENTPILOT_PROVIDER"
  --proposer-model "$AGENTPILOT_PROPOSER_MODEL"
  --proposer-max-output-tokens "$AGENTPILOT_PROPOSER_MAX_OUTPUT_TOKENS"
  "$AGENTPILOT_PROPOSER_REASONING_FLAG"
  --ranker-model "$AGENTPILOT_RANKER_MODEL"
  --ranker-max-output-tokens "$AGENTPILOT_RANKER_MAX_OUTPUT_TOKENS"
  --summarizer-model "$AGENTPILOT_SUMMARIZER_MODEL"
  --summarizer-max-output-tokens "$AGENTPILOT_SUMMARIZER_MAX_OUTPUT_TOKENS"
  --action-model "$AGENTPILOT_ACTION_MODEL"
  --cell-max-cost-usd "$CELL_MAX_COST_USD"
  --action-settled-cost-stop-usd "$ACTION_SETTLED_COST_STOP_USD"
  --direction-slate-size "$AGENTPILOT_DIRECTION_SLATE_SIZE"
  --discover-quota "$AGENTPILOT_DISCOVER_QUOTA"
  --proposer-max-scope-refs "$AGENTPILOT_PROPOSER_MAX_SCOPE_REFS"
  --name-prefix "$CONFIG_NAME_PREFIX"
  --admission-uncertainty-multiplier "$ADMISSION_UNCERTAINTY_MULTIPLIER"
  "$SUMMARIZER_REASONING_FLAG"
  --provider-key-env "$PROVIDER_KEY_ENV"
)

install -d -m 0700 "$CONFIG_ROOT" "$RUNTIME_ROOT"
git -C "$PROGRAM_REPOSITORY" worktree prune
"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.build_experiment \
  "${BUILD_ARGS[@]}" \
  --method memory

"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory-bootstrap.toml"
```

#### 测量起始程序

在 `build.env` 中设置 `ROOT_CONCURRENCY`。先运行一个任务，然后在同一个 checkpoint 上继续其余的 visible-A 任务。这些命令会调用任务 solver。

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.measure_root \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory-bootstrap.toml" \
  --output "$ROOT_BASELINE" \
  --env-file "$REPOSITORY_ROOT/.env" \
  --concurrency 1 \
  --limit 1
```

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.measure_root \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory-bootstrap.toml" \
  --output "$ROOT_BASELINE" \
  --env-file "$REPOSITORY_ROOT/.env" \
  --concurrency "$ROOT_CONCURRENCY"
```

当摘要报告 `"complete": true` 时继续。重复执行该命令会重试未完成的测量。更改程序、任务镜像、模型或测量设置都需要新的 baseline。

#### 生成已测量的配置

生成已测量的 Textual 配置及其配套的 Arena 文件：

```bash
"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.build_experiment \
  "${BUILD_ARGS[@]}" \
  --method memory \
  --root-baseline "$ROOT_BASELINE"

"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml"
```

#### 可选：同时生成 UCB

UCB 还需要一个已通过验收的 semantic calibration bundle，以及由 `MANAGEMENT_KEY_ENV` 指定的 OpenRouter 管理 key 变量。在 `build.env` 中填好这些字段后，重新生成两个配置：

```bash
: "${SEMANTIC_CALIBRATION_BUNDLE:?}"
: "${MANAGEMENT_KEY_ENV:?}"

UCB_ARGS=(
  --semantic-calibration-bundle "$SEMANTIC_CALIBRATION_BUNDLE"
  --management-key-env "$MANAGEMENT_KEY_ENV"
)

"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.build_experiment \
  "${BUILD_ARGS[@]}" \
  "${UCB_ARGS[@]}" \
  --root-baseline "$ROOT_BASELINE"

"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml"
"$INTEGRATION_PYTHON" -m agentpilot.app validate-config \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-ucb.toml"
```

#### 启动、恢复与收尾

在 `build.env` 中设置 `MEMORY_RUN_ID` 与 `MEMORY_ARENA_RUN_ROOT` 并重新加载其值。将生成的配置与其同主干的 `.arena.toml` 和 `.authority.json` 文件保存在一起。

```bash
install -d -m 0700 "$RUNTIME_ROOT"
git -C "$PROGRAM_REPOSITORY" worktree prune

"$INTEGRATION_CLI" launch \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml" \
  --arena-run-root "$MEMORY_ARENA_RUN_ROOT" \
  --benchmark tb2 \
  --run-id "$MEMORY_RUN_ID" \
  --env-file "$REPOSITORY_ROOT/.env"
```

中断后，把 `launch` 换成 `resume` 并保持其余参数不变。对于 UCB，使用其生成的配置以及独立的 `UCB_RUN_ID` 与 `UCB_ARENA_RUN_ROOT` 值。恢复时将既有数据库与工作区一起保留。

campaign 完成后，对其进行审计，并在 held-out C 上评估其选出的候选：

```bash
"$INTEGRATION_PYTHON" -m agentpilot.app audit-campaign \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml" \
  --run-id "$MEMORY_RUN_ID"
```

```bash
"$INTEGRATION_CLI" finalize \
  --config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml" \
  --arena-run-root "$MEMORY_ARENA_RUN_ROOT" \
  --benchmark tb2 \
  --run-id "$MEMORY_RUN_ID" \
  --env-file "$REPOSITORY_ROOT/.env"
```

在 `finalize` 中加入 `--retry-inconclusive` 可重试无法判定（inconclusive）的 C 任务。C 结果不会更新改进策略。

要通过用户级 systemd 管理器同时监管两个生成的策略：

```bash
systemctl --user is-system-running

"$INTEGRATION_PYTHON" -m agentpilot_arena.tb2.launch_dual \
  --memory-config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-memory.toml" \
  --ucb-config "$CONFIG_ROOT/$CONFIG_NAME_PREFIX-ucb.toml" \
  --memory-run-id "$MEMORY_RUN_ID" \
  --ucb-run-id "$UCB_RUN_ID" \
  --memory-arena-run-root "$MEMORY_ARENA_RUN_ROOT" \
  --ucb-arena-run-root "$UCB_ARENA_RUN_ROOT" \
  --env-file "$REPOSITORY_ROOT/.env" \
  --python "$INTEGRATION_PYTHON" \
  --workdir "$ARENA_ROOT" \
  --output-root "$EXPERIMENT_ROOT/supervisor"
```

如果被杀死的进程留下了一个被认领（claimed）的 action，请先确认其租约（lease）已过期、其进程或容器已停止，然后使用 `agentpilot-arena-recover-action`，并传入原始 config、run ID、action ID 与父提交。

- 任务镜像缺失：重新运行镜像准备命令以恢复其固定镜像；避免拉取可变的替代 tag。
- 运行时 worktree 被移除：停止受影响的运行，并在全新运行前使用 `git -C "$PROGRAM_REPOSITORY" worktree prune`。
- SQLite 父目录缺失：重新创建 `RUNTIME_ROOT`；不要把全新的空运行时与旧数据库或旧 run ID 混用。
- 策略输出为空：选择支持所需结构化响应的模型路由，并重新生成配置。
