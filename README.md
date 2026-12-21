# Poly-Consistency-Architecture

多态一致性架构（PCA）——业务无关的通用分布式状态与协调架构范式。

**纲领文档：[`docs/pca-paradigm.md`](docs/pca-paradigm.md)**

## 定位

本仓是上游规范性范式（宪法/RFC 层）：只定原则、不变量与契约，不绑定任何具体代码库，追求稳定慢变。下游应用仓（首个参考实现：[Mnesic](https://github.com/JoeKing08/Mnesic)）的文档是跟随代码的描述性实现总结——范式仓说"应该是什么"，下游仓说"现在是什么"，下游 CI 守"绝不能破什么"。

## 核心主张速览

- 不预设 AP/CP/Raft/CRDT 等既定答案，从分布式系统基本约束推导状态、操作、协调、故障、持久化与恢复
- 三层归属：`Pure Core`（业务与物理均无关的纯内核）← `Pluggable Profile`（物理配置档）← `Application`（业务应用）
- 通用性验收：`Pure Core` 零改动前提下至少三种异构应用通过同一套 Core DST 与 Profile Conformance 测试
- 微秒级紧耦合系统通过证明摊销共用 Core 语义；`ephemeral+deterministic` 低延迟状态与 `loss_tolerant` 域正交纳入（证据等级如实降档而非语义驱逐）
