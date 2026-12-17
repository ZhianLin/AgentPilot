**简体中文** | [English](tb21-offline-verifier.md)

# 准备 Terminal-Bench 2.1 镜像

先完成 [Arena 安装](../../README.md#quick-start-arena)，然后在 Docker 可用的前提下从 `arena/` 运行这些命令。

## ① 检出任务

使用所提供 Terminal-Bench 配置固定的（pinned）修订。对于已有的 checkout，请核对其修订与干净状态，而不是重新克隆：

```bash
git clone https://github.com/harbor-framework/terminal-bench-2-1.git
git -C terminal-bench-2-1 checkout 5c8eadf1f393183288fa08b8f73ca9a469cc5e00
```

## ② 准备镜像

首次调用下载并锁定依赖，然后在无网络访问下构建并验证镜像。后续调用复用缓存或重建缺失的镜像：

```bash
uv run --no-sync python -m rsi_arena.benchmarks.tb21.closure_builder prepare \
  --task-repository terminal-bench-2-1 \
  --cache-dir tb21-closure-cache \
  --temp-dir tb21-closure-cache/tmp \
  --verifier-timeout-multiplier 2.0 \
  --docker-host unix:///var/run/docker.sock
```

这一步会产出 **`tb21-closure-cache/build/offline-verifier-authority.json`**。保留完整缓存，其中包括基础镜像归档、软件包与任务资产。全部 89 个任务可能需要可观的磁盘空间。准备与评估使用同一个 Docker socket；任务 checkout 发生变化则需要新的缓存。

## ③ 使用结果

编辑 Terminal-Bench 实验 TOML 时，设置这些已有字段：

```toml
[benchmarks.config.backend]
task_repository = "terminal-bench-2-1"
offline_verifier_authority_path = "tb21-closure-cache/build/offline-verifier-authority.json"
docker_host = "unix:///var/run/docker.sock"
```

保持 `verifier_settings.timeout_multiplier = 2.0` 与准备阶段一致；它会缩放每个任务各自的 verifier 时限。

继续[准备 Harbor 与初始候选](../README.md#prepare-harbor-and-the-initial-candidate)，然后配置并启动运行。要把准备好的镜像迁移到另一个 Docker daemon，请使用可选的[镜像 bundle 指南](tb21-exact-image-bundle.md)。

<details>
<summary>可选：查看各个构建阶段</summary>

对于小规模的单任务准备，可以分开运行各阶段：

```bash
uv run --no-sync python -m rsi_arena.benchmarks.tb21.closure_builder lock \
  --task-repository terminal-bench-2-1 \
  --task count-dataset-tokens \
  --output-dir closure-inputs

uv run --no-sync python -m rsi_arena.benchmarks.tb21.closure_builder build \
  --lock closure-inputs/closure-lock.json \
  --docker-host unix:///var/run/docker.sock \
  --output-dir closure-build

uv run --no-sync python -m rsi_arena.benchmarks.tb21.closure_builder verify \
  --authority closure-build/offline-verifier-authority.json \
  --verifier-timeout-multiplier 2.0 \
  --docker-host unix:///var/run/docker.sock
```

这种替代方式写出的 `closure-build/offline-verifier-authority.json` 与 `prepare` 的输出路径不同。单任务的 authority 无法运行所提供的完整 benchmark 配置。省略 `--task` 可包含全部任务。

只有 `lock` 会下载依赖。请连同 lock 文件完整保留其目录。`build` 与 `verify` 基于这些保留的输入离线运行。重复的 `--task` 或 `--family` 选择器支持更小的准备规模；更改已准备缓存的来源或任务选择会被拒绝。

</details>
