**简体中文** | [English](README.md)

# OpenSpace 前端

OpenSpace 的 dashboard（仪表盘）前端，提供 skill 浏览、lineage（谱系）可视化与 workflow（工作流）检查。

这是 [OpenSpace v2](../../README.md)（[AgentPilot](../../../README.md) 的 skill 进化组件）的**本地 dashboard**。托管的 [OpenSpace Cloud](https://open-space.cloud) 社区平台仍是一个独立网站。请在 `AgentPilot/openspace/` 目录下、激活其 Python 环境后执行以下命令。

## 前置要求

- **Node.js ≥ 20**

## 首次设置

1. **复制环境文件**

```bash
cd apps/dashboard
cp .env.example .env
```

如果后端运行在不同的 host/port 上，请编辑 `.env`：

```dotenv
VITE_HOST=127.0.0.1
VITE_PORT=3888
VITE_API_PROXY_TARGET=http://127.0.0.1:7788
VITE_API_BASE_URL=/api/v1
```

2. **安装依赖**

```bash
npm install
```

3. **启动后端**（在单独的终端中）

```bash
# option A – CLI entry point
openspace-dashboard --host 127.0.0.1 --port 7788

# option B – from the OpenSpace component directory (AgentPilot/openspace)
python -m openspace.entrypoints.dashboard.server --host 127.0.0.1 --port 7788
```

> 需要 Python ≥ 3.12 且已安装 `flask`。

对于在源码目录之外运行的任务，请添加 `--workspace /path/to/project`，或将 `OPENSPACE_WORKSPACE` 设置为与执行时相同的路径。dashboard 会读取该项目的默认 skill/evidence 数据库与 `logs/recordings`；前端资源仍从安装目录加载。显式的数据库/存储根目录覆盖设置仍然生效。若未选择 workspace，则源码目录的默认行为保持不变。

4. **启动前端**

```bash
npm run dev
```

开发服务器将在 `http://127.0.0.1:3888`（或你设置的任意 `VITE_PORT`）上可用。

## 后续启动

`.env` 配置完成且依赖安装好后，你只需要：

```bash
# terminal 1 – backend
openspace-dashboard --host 127.0.0.1 --port 7788

# terminal 2 – frontend
cd apps/dashboard
npm run dev
```

## 默认地址

| 服务                | URL                      |
| ------------------- | ------------------------ |
| 前端开发服务器       | `http://127.0.0.1:3888`  |
| Dashboard API       | `http://127.0.0.1:7788`  |

## 高级配置

### 绕过 Vite 代理

如果你更希望直接调用后端（例如用于调试），可以将 `VITE_API_BASE_URL` 设置为完整的后端 URL：

```bash
VITE_API_BASE_URL=http://127.0.0.1:7788/api/v1 npm run dev
```

## 生产构建

```bash
cd apps/dashboard
npm run build
```

构建完成后，启动后端即可自动将 `apps/dashboard/dist` 作为静态文件提供 —— 无需再运行开发服务器。

## 主要页面

- **Dashboard** – 整体健康状态、pipeline 阶段、Top skills、最近的 workflow
- **Skills** – 可搜索的 skill 列表与评分明细
- **Skill Detail** – 源码预览、lineage 图、评分指标、最近的分析
- **Workflows** – 来自 `logs/recordings` 与 `logs/trajectories` 的 workflow 会话记录
- **Workflow Detail** – 时间线、artifacts、元数据、选用的 skill、计划与决策
