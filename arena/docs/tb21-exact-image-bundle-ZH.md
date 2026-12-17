**简体中文** | [English](tb21-exact-image-bundle.md)

# 迁移 Terminal-Bench 2.1 镜像

在[verifier 准备](tb21-offline-verifier.md)完成后，在 `arena/` 下运行这些可选的迁移命令。

使用准备阶段产出的已验证 `offline-verifier-authority.json`。该 bundle 保留其确切的 base 与 verifier 镜像 ID；它不会重新构建或拉取替代镜像。把下方的路径与 Docker socket 替换为你的源位置和目标位置。

## ① 审计与导出

```bash
uv run --no-sync rsi-arena-tb21-image-bundle \
  --docker-host unix:///path/to/docker.sock \
  --authority /path/to/offline-verifier-authority.json \
  audit
```

```bash
uv run --no-sync rsi-arena-tb21-image-bundle \
  --docker-host unix:///path/to/source-docker.sock \
  --authority /path/to/offline-verifier-authority.json \
  export \
  --output /path/to/tb21-images.tar \
  --manifest /path/to/tb21-images.json
```

源 authority 必须已完全通过验证，并且每个镜像都必须存在。将 authority 文件、bundle 与 manifest 复制到目标位置。

## ② 导入

```bash
uv run --no-sync rsi-arena-tb21-image-bundle \
  --docker-host unix:///path/to/destination-docker.sock \
  --authority /path/to/offline-verifier-authority.json \
  import \
  --bundle /path/to/tb21-images.tar \
  --manifest /path/to/tb21-images.json
```

导入会检查 bundle 摘要、authority 以及重建出的镜像 ID。随后配置实验使用目标位置的 authority 路径与 Docker socket。
