# 路线图与技术决策

> 来源：仓库 `docs/SRS.md` §45–§50、`docs/decisions/`、`docs/research/`。

## 1. MVP 范围与目标

MVP 的目的是**验证三个假设**，而不是铺开功能：

| 假设 | 内容 |
|---|---|
| **H1** | Rust + K3s 的 IM Core 能提供稳定实时聊天能力 |
| **H2** | 能以低成本嵌入既有产品（尤其是游戏） |
| **H3** | Laser HUD 的交互形态优于传统 Overlay |

**明确不纳入 MVP**：AI Extension、Work Extension。MVP 阶段只提供 Extension Runtime 骨架，不实现具体 AI / Work 功能。

### MVP 纳入的需求域（P0）

| 需求域 | ID 范围 |
|---|---|
| IM 功能需求 | `IM-FR-001` ~ `IM-FR-005` |
| 身份需求 | `IM-ID-001` ~ `IM-ID-004` |
| 会话需求 | `IM-CONV-001` / `IM-CONV-002` |
| 消息需求 | `IM-MSG-001` / `IM-MSG-002`（text / image / reply / mention / edit / delete / recall 子集） |
| 在线状态 | `IM-PRES-001` |
| 游戏集成 | `GAME-FR-001` / `002`（Unity 优先）/ `004` |
| 游戏身份 | `GAME-ID-001` ~ `GAME-ID-003` |
| HUD | `HUD-FR-001` ~ `005`、`HUD-IX-001` / `003` |
| 安全 | `SEC-NFR-001` ~ `006` |
| 扩展骨架 | `EXT-FR-001` / `002` / `003` |

### MVP 首个 PR 的范围（更小）

项目已决策：MVP 的第一个 PR 只做**消息收发最小闭环**。

**包含**：用户注册 / 登录、Token 签发校验、WebSocket 连接与鉴权、单聊消息发送与接收、消息历史查询、消息持久化。

**不包含**：群聊、文件、图片、表情、消息撤回 / 编辑 / 已读、离线消息与推送、端到端加密、多设备同步、后台管理与审计。

---

## 2. 版本路线图

| 版本 | 范围 |
|---|---|
| **MVP** | IM Core 闭环 + Unity 集成 + Laser HUD + Extension Runtime 骨架 + 基础安全与内容治理 |
| **V1** | 完善 Guild / Party 社交映射（`GAME-SOC-*`）、Overlay 兼容矩阵落地、Moderation 完整化、多租户计量、Unreal SDK |
| **V2** | AI Extension（Observer / Assistant）、Work Extension、Cross-game Identity、跨服 / 跨区聊天、Graph / Vector 增强检索 |
| **Future** | Region Storage 多区域部署、Autonomous AI Agent、大型 World Channel 优化 |

---

## 3. ADR 候选

> ⚠️ 下表全部是**候选决策**，状态栏如实反映未决程度。除 ADR-004 外均未经定案，引用时不要当作结论。

| ADR | 主题 | 状态 |
|---|---|---|
| ADR-001 | Event Bus 选型（NATS JetStream vs Kafka） | Candidate，倾向 NATS（运维成本低），Needs PoC |
| ADR-002 | Message 存储模型（单表 + 分区 vs 按会话分片） | Needs PoC |
| ADR-003 | Message Ordering 实现（Sequence 存 PG vs 分布式 ID + Redis 计数器） | Needs PoC |
| ADR-004 | WebSocket vs QUIC 默认协议 | **Confirmed**：WebSocket 为默认，QUIC 为可选增强 |
| ADR-005 | Extension 隔离方式（进程级 vs WASM 沙箱） | Needs PoC，安全权重高 |
| ADR-006 | 游戏身份联邦协议（自研 vs 标准 OIDC 扩展） | Candidate，倾向标准 OIDC + 自定义 Claim |
| ADR-007 | HUD 架构（独立进程 Overlay vs 引擎内渲染插件） | Needs PoC（POC-06 / POC-07） |
| ADR-008 | C ABI 必要性与范围 | Candidate，倾向「仅 Unity / Unreal / 原生游戏需要，Web / Godot 走原生协议」 |
| ADR-009 | Graph Database 是否引入 | Candidate，倾向 V2+ 按需，非 MVP |
| ADR-010 | 多区域部署模型 | Needs PoC，非 MVP 范围 |

### 已落库的产品 / 架构决策（Day 1 Kickoff）

| 决策 | 结论 |
|---|---|
| MVP 第一个 PR 范围 | 消息收发最小闭环 |
| 第一条产品线 | IM Core（语音与 SDK 待 IM Core 跑通后启动） |
| 仓库 + CI 平台 | GitHub + GitHub Actions，镜像托管 GHCR |
| 团队规模 | 2–3 人极简，流程裁剪但质量底座不省 |
| Web 框架 | actix-web 4.x 统一，不用 axum / tower / hyper |
| DB 驱动 | sqlx，不用 diesel |

---

## 4. 已执行的 PoC 与调研

仓库 `docs/decisions/` 与 `docs/research/` 保留了待决策事项的方案对比：

| 文件 | 主题 |
|---|---|
| `docs/decisions/H-1-deadline-options.md` | 截止日选项 |
| `docs/decisions/H-3-poc-scope-options.md` | PoC 范围选项 |
| `docs/decisions/H-6-observability-stack-options.md` | 可观测性技术栈选型 |
| `docs/decisions/B-3-friend-requests-unique-options.md` | 好友申请唯一性约束方案 |
| `docs/research/H-4-nfr-benchmarks.md` | 非功能需求基准 |
| `docs/research/H-5-regulatory-landscape.md` | 法规适配范围 |

SRS 中定义了 PoC 计划表（POC-01 ~ POC-10），涵盖消息延迟基准、SDK 集成、Gateway 10K+ 连接、Overlay 兼容性、NATS/PostgreSQL 故障恢复、重连风暴等场景。**具体执行状态以仓库内 PoC 记录为准。**

---

## 5. SLO 候选目标

> ⚠️ **以下全部为 Candidate Target，未经 Benchmark 验证，禁止当作已确认 SLA 使用。**

| 指标 | Candidate Target |
|---|---|
| Availability（IM Core） | 99.9% / 月 |
| Message Latency P50 / P95 / P99 | 50ms / 150ms / 400ms（同区域） |
| Connection Success Rate | ≥ 99.5% |
| Reconnect Time | < 2s（正常网络） |
| Message Loss Rate | 0（Core 路径） |
| Duplicate Rate | 0（幂等去重后） |
| Ordering Error Rate | 0 |
| Presence Latency | < 1s |
| SDK Memory Usage | < 20MB（移动端） |
| HUD CPU Usage | < 2%（Laser 态） |
| HUD GPU Usage | < 1%（Laser 态） |
| HUD Memory Usage | < 50MB |

如何把这些候选目标转成实际告警与追踪，见 [Observability](Observability)。

---

## 6. 风险登记

高关注度风险（完整 15 条见仓库 `docs/SRS.md` §51）：

| 风险 | 概率 / 影响 | 缓解 |
|---|---|---|
| RISK-01 反作弊系统误判 HUD / Overlay 为作弊 | 中 / 高 | 优先非侵入方案，避免 Hook（POC-07） |
| RISK-02 Overlay 在不同图形 API 下兼容性碎片化 | 高 / 中 | 分级支持策略，明确不支持清单（POC-06） |
| RISK-03 100K+ 连接下 Gateway 性能不达标 | 中 / 高 | 提前压测，水平扩展设计（POC-01） |
| RISK-04 高并发下消息乱序 / 重复 | 中 / 高 | Sequence + 幂等键强约束（POC-02） |
| RISK-05 重连风暴导致雪崩 | 中 / 高 | 限速 + 渐进式 Resume（POC-10） |
| RISK-06 游戏身份被伪造 | 中 / 高 | 强制 Server-to-Server Token Exchange |
| RISK-07 Extension 故障拖垮 Core | 低 / 极高 | 强制异步边界 + 资源配额 |
| RISK-08 多租户数据隔离失效 | 低 / 极高 | 行级安全 + 独立密钥 |
| RISK-11 跨平台 SDK 维护成本失控 | 高 / 中 | C ABI 核心 + 薄封装层（POC-03 / 04） |
| RISK-12 K3s 有状态负载（PG / NATS / MinIO）运维复杂度 | 中 / 中 | 优先 Operator 化管理（POC-08 / 09） |
| RISK-15 为技术先进性过度设计 | 高 / 中 | SRS 明确非目标 + MVP 边界（架构评审） |

---

## 7. 待决问题

SRS 中登记的 Open Issues 中，阻塞 MVP 范围的是：

| ID | 问题 | 阻塞? |
|---|---|---|
| ISS-001 | Extension 隔离用进程级还是 WASM 沙箱？ | 否（V1 前需定） |
| ISS-002 | MVP 是否即支持 Unreal，还是先用 Unity 验证 H2？ | **是**（影响 MVP 周期） |

其余 Open Issues 及项目侧待补项（里程碑日期、团队成员名单、PoC 验收标准、NFR 数值、法规适配范围、供应商选型等）见 [Project-Status](Project-Status)。

---

## 相关页面

- [Architecture](Architecture) —— 这些技术决策落到架构上是什么样
- [Data-Model](Data-Model) —— 幂等与 Sequence 的实现
- [Voice-Subsystem](Voice-Subsystem) —— 语音方案的选型与结论
- [Project-Status](Project-Status) —— 当前进展与待补项
