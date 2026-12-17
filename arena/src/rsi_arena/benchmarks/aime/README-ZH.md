**简体中文** | [English](README.md)

# AIME benchmark extra

AIME adapter 的开发者参考。安装与使用请遵循 [Arena 设置](../../../../README.md)或 [AgentPilot 集成指南](../../../../../agentpilot/integrations/arena/README.md)。

该 extra 提供仓库支持的 AIME 2024+2025 benchmark adapter。它是具体的 benchmark 代码，不属于与 benchmark 无关的 Arena 内核。

已提交的 `data/aime_2024_2025.json` 快照包含 2024/2025 四场 AIME 竞赛的 60 道题。`tasks.py` 确定性地把选定题目渲染成 Harbor 任务目录。渲染出的 agent 环境只包含公开题面；答案保留在独立的受信任 verifier 材料中。

候选写入 `/app/answer.txt`。受信任的 Harbor bridge 在 `/logs/artifacts/rsi-arena-answer.txt` 发布一个有界整数 artifact，全新启动的 verifier 执行严格的精确匹配（exact-match）评分，不执行候选的任何字节。快照、渲染任务、材料、运行时与 verifier 身份都在 benchmark 身份中按内容绑定。

`adapter.py` 负责受信任的任务执行。`development.py` 只暴露冻结的开发材料与公开的开发结果/轨迹。`campaign.py` 评估 Arena 拥有的尝试槽位，而 `integration.py` 把两个接口连接到方法无关的组合边界。方法可以自行把开发集划分为自己的 A/B 策略；benchmark 本身不做划分。
