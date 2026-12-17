**简体中文** | [English](tb21.md)

# 准备 Terminal-Bench 2.1 任务

在[② 程序与任务](../README.md#program)中完成程序与评估器的 checkout，然后从仓库根目录运行这些命令。这一步准备任务与镜像，不调用模型。

## 准备任务 checkout

```bash
mkdir -p runs/my-agent/tb21
git clone https://github.com/harbor-framework/terminal-bench-2-1.git runs/my-agent/tb21/tasks
git -C runs/my-agent/tb21/tasks checkout --detach 5c8eadf1f393183288fa08b8f73ca9a469cc5e00
```

对于已处于该修订的 checkout，请在下方命令中复用其路径。

## 准备任务镜像

```bash
uv run --project agentpilot/integrations/arena --no-sync python -m rsi_arena.benchmarks.tb21.closure_builder prepare \
  --task-repository runs/my-agent/tb21/tasks \
  --cache-dir runs/my-agent/tb21/cache \
  --temp-dir runs/my-agent/tb21/cache/tmp \
  --verifier-timeout-multiplier 2.0 \
  --docker-host unix:///var/run/docker.sock
```

首次运行会下载依赖并为 89 个任务构建镜像；后续调用复用缓存。为镜像与保留的依赖预留足够的磁盘空间。安装与执行期间使用同一个 Docker socket。

输出为 `runs/my-agent/tb21/cache/build/offline-verifier-authority.json`。继续[③ 策略与模型](../README.md#policy)，并使用其中的 Terminal-Bench 设置命令。

缓存修复或镜像迁移请参见[离线环境参考](../../../../arena/docs/tb21-offline-verifier.md)与[镜像 bundle 参考](../../../../arena/docs/tb21-exact-image-bundle.md)。它们的命令使用相对于 `arena/` 的路径；参照执行时请改用你现有缓存的绝对路径。
