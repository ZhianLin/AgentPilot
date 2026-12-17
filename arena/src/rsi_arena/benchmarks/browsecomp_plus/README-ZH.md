**简体中文** | [English](README.md)

# BrowseComp-Plus benchmark

BrowseComp adapter 的开发者参考。安装与使用请从 [Arena 设置](../../../../README.md)开始，然后遵循 [BrowseComp 准备指南](../../../../docs/browsecomp-plus.md)。AgentPilot 另有独立的[集成指南](../../../../../agentpilot/integrations/arena/README.md)。

该包负责 830 任务的 BrowseComp-Plus catalog 契约、确定性的 249 任务开发边界、仅评估器可见的 581 任务 held-out 边界、BM25 搜索服务、答案/引用解析器、judge 以及 Harbor Terminus-2 adapter。

生产构建是 fail-closed 的。在运行被冻结之前，它会校验完整的 catalog 与 corpus，通过 Pyserini 打开配置的 Lucene 索引，检查 Java 与 tiktoken，解析 judge 与 agent-runner 来源，并为每个资源记录内容摘要。恢复（resume）会重复这些检查并拒绝资源漂移。构建从不调用模型 provider。

候选只收到一条查询和一个任务本地的 Unix 搜索端点。搜索最多返回五条结果，各带 512 token 的摘要片段。答案、qrels、held-out ID、原始 judge 响应、corpus 路径与索引路径都保留在受信任的 benchmark owner 中。开发阶段可以选择性发布检索到的片段或原始 judge 文本；两者都是显式的策略选择。

cell 级共享的内层 agent 可以是 `builtin:terminus-2` 或 `python:<module>:<callable>` 选择。benchmark 配置单独绑定 solver 模型、受信任 runner、judge 模型、provider profile、任务总时限与检索并发度。provider 上报的 solver 与 judge token/成本会保留在任务溯源（provenance）中，并在可用时投射到 Arena 用量统计。

打包的 prompt 脚手架使用参考 runner 的 `python:browsecomp_agent:run` 选择。agent 按需搜索，然后发起唯一一次 `submit_answer` 工具调用。受信任 runner 校验其三个参数并渲染评估器的规范化带标签响应；格式错误、混杂、重复或自由文本式的终止都没有回退。该选择对受信任参考 runner 是一个不透明（opaque）身份；纯 prompt 候选不需要 Python 模块。
