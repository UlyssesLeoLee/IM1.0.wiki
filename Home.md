# IM1.0 Wiki

> **IM1.0** —— 以 IM 即时通信为核心、游戏为首要垂直场景的可嵌入式实时通信平台。

IM1.0 面向游戏与 AI/工作场景，提供一套可以嵌入其他产品的实时通信内核：以 Rust 为主干语言，提供 IM Core（消息、会话、关系链、在线状态）、游戏身份桥接、实时语音子系统，以及一套完整的可观测性与工程流程体系。全部依赖开源且可商用，部署基于 K3s。

- 源码仓库：<https://github.com/UlyssesLeoLee/IM1.0>
- License：Apache-2.0
- 主分支：`main`（开发主干为 `dev`）

---

## 一分钟了解

| 维度 | 结论 |
|---|---|
| 定位 | 嵌入式实时通信平台，游戏优先，向 AI / 工作场景扩展 |
| 主力语言 | Rust（`edition 2021`，`rust-version 1.80`）；Python 仅限 AI 扩展场景 |
| Web 框架 | actix-web 4.x（**统一不用 axum / tower / hyper**） |
| 存储 | PostgreSQL 18.6 + sqlx 0.9（迁移脚本 7 份） |
| 消息总线 | NATS JetStream（async-nats 0.50） |
| 缓存 / KV | Redis 兼容（仓库部署用 Valkey） |
| 媒体存储 | MinIO（S3 兼容） |
| 实时语音 | LiveKit（详见 [Voice-Subsystem](Voice-Subsystem)） |
| 客户端 | Unity SDK（Unreal 列入 V1）、Next.js 控制台 |
| 部署 | K3s + Docker，镜像托管 GHCR |
| CI/CD | GitHub Actions（`ci.yml` / `deploy-dev.yml` / `release.yml`） |
| 团队规模 | 2–3 人极简，流程做了裁剪但质量底座不省 |

---

## 从这里开始

| 你想做的事 | 去哪一页 |
|---|---|
| 把项目跑起来、编译、跑测试 | [Getting-Started](Getting-Started) |
| 了解整体架构与组件划分 | [Architecture](Architecture) |
| 搞懂表结构、数据模型、幂等设计 | [Data-Model](Data-Model) |
| 接客户端 / 服务端接口 | [API-Protocol](API-Protocol) |
| 在 Unity 游戏里接入 | [Game-SDK-Integration](Game-SDK-Integration) |
| 部署到 K3s、运维排障 | [Deployment](Deployment) |
| 指标 / 日志 / 链路 / SLO | [Observability](Observability) |
| 了解实时语音方案 | [Voice-Subsystem](Voice-Subsystem) |
| 了解研发流程与规范 | [Workflow-and-Process](Workflow-and-Process) |
| 了解 MVP 边界、版本路线、技术决策 | [Roadmap-and-ADR](Roadmap-and-ADR) |
| 了解当前进展与遗留工程债 | [Project-Status](Project-Status) |
| 提 PR、参与贡献 | [Contributing](Contributing) |

---

## 架构速览

```mermaid
graph TD
    Client["游戏客户端<br/>Unity SDK"] -->|"WebSocket 帧协议"| GW["im-gateway<br/>接入层 + REST"]
    Client -.->|"gRPC"| PROTO["im-proto"]
    GW --> Core["im-core<br/>领域逻辑"]
    Core --> PG[("PostgreSQL 18.6<br/>主数据")]
    Core --> NATS["NATS JetStream<br/>事件总线"]
    Core --> VALKEY[("Valkey<br/>缓存 / KV")]
    Core --> MINIO[("MinIO<br/>媒体对象")]
    Core --> Pres["im-presence<br/>在线状态"]
    Core --> Media["im-media<br/>媒体处理"]
    Ext["extension-runtime<br/>扩展运行时"] --> Core
    Proto["im-proto<br/>gRPC 契约"] --> GW
```

> 组件职责、数据模型与设计取舍详见 [Architecture](Architecture) 与 [Data-Model](Data-Model)。

---

## 协议速览

| 层 | 承载 | 用途 |
|---|---|---|
| gRPC | 服务间 | `im-proto` 定义的内部契约 |
| WebSocket | 客户端 ↔ 服务端 | `im-protocol` 帧协议，实时消息收发 |
| REST | 客户端 / 外部集成 | 管理面、历史查询、健康检查 |

完整帧定义、端点清单、21 项错误码映射与状态机见 [API-Protocol](API-Protocol)。

---

## 重要约定

本 Wiki 有几条纪律性约定，读之前请先知道：

1. **Candidate ≠ Confirmed。** SLO 表、ADR 候选表里的数值与结论，未经 Benchmark / PoC 验证的一律标注为 Candidate，不得当作已确认结论引用。
2. **文档不是唯一事实源。** 数据模型以 `migrations/*.sql` 为准，协议以 `crates/im-protocol` / `crates/im-proto` 的类型定义为准，部署与 CI 以 `deploy/k3s/dev/*.yaml` 和 `.github/workflows/*.yml` 为准。文档与代码冲突时以代码为准。
3. **待验证项保持原样。** Wiki 不会把「未决 / 待验证」的内容改写成定案，这是刻意的。
4. **缺失信息标 `待补充`，不猜测。** 宁可留白，不填充编造内容。

---

## 文档来源

本 Wiki 由仓库内 `docs/` 目录的设计文档体系整理而成。原始权威文档仍保留在仓库中，Wiki 是面向读者的重组视图：

| 仓库文档 | 对应 Wiki 页 |
|---|---|
| `docs/SRS.md` | [Architecture](Architecture)、[Roadmap-and-ADR](Roadmap-and-ADR) |
| `docs/BasicDesign.md` | [Architecture](Architecture)、[Data-Model](Data-Model) |
| `docs/DetailedDesign.md` | [API-Protocol](API-Protocol)、[Data-Model](Data-Model) |
| `docs/ImplementationSpec.md` | [API-Protocol](API-Protocol)、[Deployment](Deployment) |
| `docs/SDK-Integration-Guide.md` | [Game-SDK-Integration](Game-SDK-Integration) |
| `docs/Deployment-Runbook.md`、`docs/Platform-Specifics.md` | [Deployment](Deployment) |
| `docs/Observability.md` | [Observability](Observability) |
| `docs/LiveKit-Voice-Subsystem.md` | [Voice-Subsystem](Voice-Subsystem) |
| `docs/Workflow.md`、`docs/Workflow-RACI.md` | [Workflow-and-Process](Workflow-and-Process) |
| `docs/Project-Status.md`、`docs/132-wbs.md` | [Project-Status](Project-Status) |

---

## 快速链接

- [Getting-Started](Getting-Started) — 5 分钟跑起来
- [Architecture](Architecture) — 组件拓扑与职责边界
- [API-Protocol](API-Protocol) — WS / gRPC / REST 全量契约
- [Deployment](Deployment) — K3s 部署与排障
- [Contributing](Contributing) — 参与方式
