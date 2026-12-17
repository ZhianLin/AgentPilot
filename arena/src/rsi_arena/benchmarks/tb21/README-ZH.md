**简体中文** | [English](README.md)

# Terminal-Bench 2.1 extra

TB2.1 adapter 的开发者参考。从 [Arena 设置](../../../../README.md)及其 [verifier 准备指南](../../../../docs/tb21-offline-verifier.md)开始，或使用 [AgentPilot 集成指南](../../../../../agentpilot/integrations/arena/README.md)。

该包负责 Terminal-Bench 2.1 adapter、冻结的官方任务身份、候选/结果绑定、开发发布、精确的 verifier authority，以及基于 Harbor 的执行映射。它消费共享的 `rsi_arena.benchmarks.harbor_runtime` 底座，不定义方法特定的 A/B 策略。

默认的 Arena 内核不导入该包。当 TB2.1 属于受支持的 benchmark 时，发布组合的所有者（release composition owner）可以显式地从这个包构造 adapter。

产品组合提供一个 cell 级共享的 inner-agent 选择。TB2.1 拥有自己的模型路由、任务镜像、超时权威与离线 verifier 闭包（closure）。方法的启动策略留在 benchmark 包之外。
