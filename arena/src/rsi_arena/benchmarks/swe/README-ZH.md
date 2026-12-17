**简体中文** | [English](README.md)

# SWE-bench Verified extra

SWE adapter 的开发者参考。安装与使用请从 [Arena 设置](../../../../README.md)开始，然后遵循 [SWE 准备指南](../../../../docs/swe-bench-verified.md)。AgentPilot 另有独立的[集成指南](../../../../../agentpilot/integrations/arena/README.md)。

该 extra 负责具体的 SWE-bench Verified 任务与执行代码。与 benchmark 无关的 Arena 生命周期不会导入它；只有当 `benchmark.name` 选中 SWE 时，内核组合根（composition root）才会构造它。

运行时路径刻意收窄：

1. `tasks.py` 派生不可变的 Harbor 任务包，并保持 held-out 材料仅评估器可见。
2. `campaign.py` 绑定 Arena 拥有的尝试槽位，并把受信任的 cell 结果映射为 `measured` 或 `inconclusive` 结果。
3. 共享的 `harbor_runtime/frozen_mini_agent.py` 负责原生 mini-swe-agent 循环；`harbor_backend.py` 提供 SWE 任务与 tree artifact 的权威来源。
4. `runtime.py` 冻结已停止的候选树并派生补丁。
5. `docker_runtime.py` 调用按内容固定的 SWE verifier。

产品提供一个 cell 级共享的内层 agent。`builtin:mini-swe-agent` 仅可用于 SWE 专属 cell 且不接受任何配置字段；`builtin:terminus-2` 与显式 Python agent 使用共享桥接。SWE 对任务工作目录、候选树导出、补丁收集以及独立的 verifier 边界拥有唯一权威。

`arena/tests/test_swe_*` 下的测试使用假的/无模型的子进程。运行真实模型、Docker 或 Harbor 路线始终是显式的操作者动作。
