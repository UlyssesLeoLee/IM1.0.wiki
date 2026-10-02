# 系统架构

> **信息来源**：本文档由以下仓库文件综合整理 —— `Cargo.toml`（版本号唯一来源）、`docs/SRS.md` §1/§2/§8/§9/§26–§28/§38–§40、`docs/BasicDesign.md` §2/§3/§8/§9/§13/§14/§X–§Z、`docs/DetailedDesign.md` §1/§2/§6、`crates/*/src/lib.rs`（模块职责）、`deploy/k3s/dev/*.yaml`（部署清单）。版本号一律取自 `Cargo.toml` 与 K3s manifest 实际值，未在源文件中确认者标注 `待补充`。

IM1.0 是一套 **IM-First 的可嵌入式实时通信平台**：核心是独立部署、可靠、低延迟的 IM Core，游戏是首要垂直场景而非核心组成部分，AI 与工作场景通过 Extension Runtime 接入且其成败不得影响 Core 可用性。

**优先级铁律**（SRS §1）：IM 可靠性 > 消息正确性 > 安全 > 游戏集成体验 > 低延迟 > 可扩展性 > HUD 体验 > AI 能力 > 技术先进性。

---

## 技术栈

| 层次 | 选型 | 版本 / 约束 | 备注 |
|---|---|---|---|
| 主语言 | Rust | `edition 2021`，`rust-version 1.80`，workspace `version 0.1.0` | License `Apache-2.0`，`resolver = "2"` |
| 辅语言 | Python | 仅限 AI 扩展场景 | MVP 不启用 |
| Web 框架 | actix-web | `4`（actix-ws `0.3` / actix-web-httpauth `0.8` / actix-cors `0.7` / actix-rt `2`） | 统一不用 axum / tower / hyper |
| 异步运行时 | tokio | `1`（`features = ["full"]`） | 配合 `futures 0.3`、`async-trait 0.1` |
| 数据库 | PostgreSQL + sqlx | `sqlx 0.9`；镜像 `postgres:18.6` | features：`runtime-tokio, postgres, macros, migrate, uuid, chrono, json` |
| 消息总线 | NATS JetStream | `async-nats 0.50`；镜像 `nats:2.10-alpine` | 0.37.0 → 0.50.0 升级原因见 `Cargo.toml` 行内注释 |
| 缓存 / KV | Valkey（Redis 兼容） | 客户端 crate `redis 0.27`；镜像 `valkey/valkey:8` | MVP 不启用 TLS；Valkey vs KeyDB 为 ADR-015 |
| 媒体存储 | MinIO（S3 兼容） | `aws-sdk-s3 1` / `aws-config 1` / `aws-credential-types 1` | dev manifest 中无 MinIO 清单，见下方说明 |
| 内部 RPC | gRPC / Protobuf | `tonic 0.12` / `tonic-build 0.12` / `prost 0.13` | 契约由 `im-proto` 单点定义 |
| 认证 / 加密 | JWT + Argon2 | `jsonwebtoken 9` / `argon2 0.5` / `hmac 0.12` / `sha2 0.10` / `hex 0.4` | Refresh Token 用 Argon2 哈希 + pepper |
| 可观测性 | tracing + OTel + Prometheus | `tracing 0.1` / `tracing-subscriber 0.3` / `tracing-actix-web 0.7` / `prometheus 0.14`（`default-features = false`）/ `opentelemetry 0.24` / `opentelemetry-otlp 0.17` / `tracing-opentelemetry 0.25` | Prometheus 刻意关闭 protobuf feature |
| 配置 | figment + dotenvy | `figment 0.10` / `dotenvy 0.15` / `secrecy 0.8` | `IM_*` 前缀环境变量 + `config/{env}.toml` |
| 前端 | Next.js App Router | `web/dashboard` | 独立项目，仅经 REST 调 `im-gateway`，不直连数据库 |
| 仿真客户端 | Bevy ECS | `0.14` | v0.2 新增，Rust 原生 `.exe` / `.app`；版本待 DDD Review 拍板 |
| 部署 | K3s + Docker | 镜像托管 GHCR | dev 环境 `namespace: im1-dev`，`ingressClassName: nginx` |
| 测试 | testcontainers + proptest | `0.23` / `0.11` / `proptest 1` / `mockall 0.13` / `criterion 0.5` | 集成测试拉起真实 PG / Redis |
| 跨项目 emitter | aci-emitter | git dep，锁定 `rev = df28c56` | 守门「缺标比错标」实践 |

**发布构建**（`Cargo.toml` 共享 profile）：`lto = "thin"`、`codegen-units = 1`、`opt-level = 3`、`strip = "symbols"`、`debug = false`。

> MinIO 出现在 `docs/BasicDesign.md` §13 的 K3s 部署清单（MinIO Operator）中，但 `deploy/k3s/dev/` 目录下实际只有 `im-gateway / nats / postgres / valkey / migrate-job / ingress / namespace / secrets-template / kustomization` 九个 manifest，**没有 MinIO 清单**。dev 环境媒体链路的落地方式为 `待补充`。

---

## 系统上下文与组件拓扑

上游（游戏客户端 / 桌面应用 / Web）经 SDK 接入；外部系统为身份提供方（Steam / Xbox / PSN / Epic / 自定义 OIDC）、Work 事件源（GitHub / GitLab / Jira）、LLM Provider（AI 扩展，可选）。

```mermaid
graph TD
    Client["游戏客户端 / 桌面应用 / Web Dashboard<br/>Unity SDK · Bevy 0.14 客户端 · Next.js"]

    Client -->|"HTTPS / WSS"| GW

    subgraph Rust["Rust 服务（K3s Deployment）"]
        GW["im-gateway<br/>WS 终结 · HTTP 入口 · 鉴权前置 · 限流<br/>连接会话状态（本地 + Valkey）"]
        CORE["im-core<br/>Identity / Relationship / Conversation / Message<br/>事务边界 · PostgreSQL 主存"]
        PRES["im-presence<br/>在线状态（Valkey 主）"]
        MEDIA["im-media<br/>MinIO 预签名 URL（Security Boundary）"]
        EXT["extension-runtime<br/>Manifest · 事件订阅 · Command 分发<br/>MVP 仅骨架"]
    end

    GW -->|"gRPC tonic"| CORE
    GW <-->|"gRPC 内部推送"| FANOUT["Fan-out 逻辑<br/>MVP 内置于 gateway / core 侧车，不独立部署"]

    CORE -->|"发布领域事件"| NATS
    CORE --> PRES
    CORE --> MEDIA
    NATS -->|"JetStream Consumer<br/>按 Manifest 过滤订阅"| EXT
    EXT -.->|"仅事件订阅<br/>不直接调 CoreService"| NATS

    GW <--> PRES
    MEDIA --> MINIO["MinIO<br/>S3 兼容媒体存储"]
    CLIENT_DIRECT["客户端直传 / 直读<br/>不经过消息主路径"] --> MINIO
    MEDIA -.->|"签发 URL"| CLIENT_DIRECT

    CORE --> PG[("PostgreSQL 18.6<br/>事实存储")]
    GW <--> VALKEY[("Valkey 8<br/>缓存 / Presence / 路由元数据")]
    PRES --> VALKEY
    CORE <--> VALKEY
    NATS[("NATS JetStream<br/>事件总线 · 全组件共用")]
```

**外部不可见性**：`im-core` 与 `extension-runtime` 的内部 API 不通过 Ingress 暴露，Ingress 只指向 `im-gateway`（dev 环境 host `im-dev.example.com`，WS 代理读写超时均设为 3600s 以支撑长连接）。

### 组件职责边界与拆分依据

拆分依据严格限定为四类边界（SRS §38：Scaling / Failure / Security / Ownership），**禁止「为用 K3s 而拆分」**。

| 组件 | 职责 | 拆分依据 | 依赖方向 |
|---|---|---|---|
| `im-gateway` | WebSocket 长连接终结、HTTP API 入口、鉴权前置校验、Rate Limit、协议转换（WS 帧 ⇄ 内部 gRPC）、连接会话状态（本地 + Valkey） | **Scaling Boundary**：连接数与业务事务吞吐特征不同，网关横向扩展承接连接数，im-core 按事务吞吐扩展 | 依赖 `im-core`（gRPC）、`im-common`、`im-protocol`；**不反向依赖** |
| `im-core` | Identity / Relationship / Conversation / Message 四域的唯一事务边界，PostgreSQL 主存，发布领域事件 | 暂不拆分（ADR-011） | 依赖 `im-common`、`im-protocol`、`im-proto`；被 gateway 调用 |
| `im-presence` | 在线状态维护，Valkey 为主存 | **Scaling Boundary**（高频写、可容忍最终一致）+ **Failure Boundary**（Presence 抖动不得拖慢消息事务） | 独立进程；与 im-core 强一致事务边界解耦 |
| `im-media` | 媒体预签名 URL 签发（`MediaService::presign_upload`） | **Security Boundary**：上传流量不经过消息主路径 | 独立进程；不进入 Core 事务 |
| `extension-runtime` | Manifest 解析、事件订阅、Command 分发、隔离沙箱骨架 | **Failure Boundary**：SRS `EXT-FR-002` 红线，扩展故障不得影响 Core，进程级隔离的前提是独立部署单元 | 仅订阅 NATS 事件，**不直接调 `CoreService`** |

MVP 部署规模（`docs/BasicDesign.md` §13）：`im-gateway 2+`（HPA on connection count）、`im-core 2+`（HPA on CPU，无状态）、`im-presence 2+`、`im-media 1-2`、`extension-runtime 1`、`web-dashboard 2+`；`postgres` 建议 CloudNativePG Operator（ADR-012 待 PoC）。

---

## 仓库结构

```
/
├── Cargo.toml                    # workspace root，9 个成员 crate，版本号唯一来源
├── crates/
│   ├── im-common/                # 共享基座：error / ids / time / config / tracing_init
│   ├── im-proto/                 # 共享 protobuf 定义 + tonic-build 生成代码（proto/, src/）
│   ├── im-protocol/              # 线上协议结构：ws_frames / content / error_body
│   ├── im-core/                  # 事务核心：common conversation event identity
│   │                             #   message reaction relationship settings
│   ├── im-gateway/               # 接入层：http / ws
│   ├── im-presence/              # 在线状态（MVP 占位，V1+ 实装）
│   ├── im-media/                 # 媒体服务（MVP 占位 trait，V1+ 实装）
│   ├── extension-runtime/        # 扩展运行时（MVP 占位 Manifest schema，V1+ 实装）
│   └── im-testkit/               # 测试工具箱：mock_ws_frames / mock_grpc / mock_rest
│                                 #   fixtures / assertions / server（含 docs/ scripts/）
├── migrations/                   # sqlx migrate，7 个脚本（数据模型权威来源）
├── web/dashboard/                # Next.js App Router 项目
├── deploy/k3s/dev/               # K3s raw manifests
└── docs/                         # SRS / BasicDesign / DetailedDesign / ImplementationSpec
```

### 每个 crate 的一句话职责

| Crate | 职责 | 依据 |
|---|---|---|
| `im-common` | 统一错误类型 `AppError` / `ErrorCode`（21 个）、newtype ID、时间封装、tracing JSON 初始化、`AppConfig` 加载 | `crates/im-common/src/lib.rs` |
| `im-proto` | `im-gateway ⇄ im-core ⇄ extension-runtime` 内部通信的**唯一契约来源**，tonic 生成客户端与服务端 | `DetailedDesign.md` §1 |
| `im-protocol` | 对外 WebSocket 帧结构、消息 `content` schema、错误响应体 | `crates/im-protocol/src/lib.rs` |
| `im-core` | 四域事务核心与领域事件发布 | `crates/im-core/src/` |
| `im-gateway` | HTTP REST + WebSocket 接入终结 | `crates/im-gateway/src/{http,ws}` |
| `im-presence` | 在线状态与 typing、last seen（Valkey 为主存）；**MVP 为占位 crate** | `crates/im-presence/src/lib.rs` |
| `im-media` | MinIO 预签名 URL 签发与媒体元数据；**MVP 仅定义 `MediaService` trait** | `crates/im-media/src/lib.rs` |
| `extension-runtime` | 扩展 Manifest（Permission / Capability / 事件订阅 / Command）解析与隔离运行；**MVP 仅骨架** | `crates/extension-runtime/src/lib.rs` |
| `im-testkit` | 12 类 WS 帧 mock、4 个 gRPC RPC mock、7 个 REST endpoint mock、fixture builder、IM 断言、mock IM server | `crates/im-testkit/src/lib.rs` |

> `im-testkit` 使用约定：只作为 `dev-dependencies` 引入；不发布 crates.io；若 `im-core` 增删字段需同步 crate。

### im-core 内聚边界

`im-core` 在单进程内按域切分为 `identity / relationship / conversation / message / reaction / event / settings / common`（实际目录）。**模块间禁止跨模块直接访问对方的数据库表**，每个模块只通过自己的 Repository 接口访问自己拥有的表 —— 这是为未来按此边界拆分为独立服务预埋的接缝（SRS Ownership Boundary）。

---

## 关键技术决策

| 决策 | 内容与理由 | 来源 |
|---|---|---|
| **im-core 不进一步拆分** | MVP 暂不拆 identity/relationship/conversation/message 子服务：当前负载下无实测数据支持拆分，遵循「初期禁止过度微服务化」。触发阈值待第一轮压测后回填 | ADR-011，BasicDesign §2/§16 |
| **事件驱动 + 短消息主路径** | `im-core` 写库并提交事务后发布 `im.message.created`；投递态、Presence、推送等经 NATS 事件异步更新，不阻塞发送主路径 | BasicDesign §5/§8 |
| **幂等设计** | 客户端生成 `idempotency_key`，与 `(conversation_id, sender_id)` 组成 `UNIQUE NULLS NOT DISTINCT` 约束；重复提交返回已存在消息，语义为「幂等成功」（`IDEMPOTENCY_CONFLICT` 客户端视为成功） | BasicDesign §5，迁移 0005 |
| **强单调 Sequence** | 每会话序号由 `conversation_sequences` 行在事务内 `SELECT ... FOR UPDATE` 原子自增，保证会话内严格单调、无空洞、无重复。**MVP 选行锁**（正确性优先于极限吞吐），性能天花板待 POC-02 实测 | BasicDesign §5，迁移 0004 |
| **离线同步退化为客户端拉取** | 不做「服务端主动补发离线队列」这类有状态设计；客户端携带 `last_known_sequence` 走 `GET /v1/conversations/{id}/messages?after_sequence=` 增量拉取，实现更简单且天然幂等 | BasicDesign §7 |
| **WS 帧用 JSON 而非 Protobuf** | MVP 优先开发效率与可调试性；若压测显示序列化开销显著，可切换二进制（ADR-014 Candidate） | DetailedDesign §3 |
| **Fan-out 不新建独立服务** | MVP 阶段 Fan-out 可内置于 `im-gateway` 或作为 `im-core` 轻量 sidecar，避免过早拆分 | BasicDesign §9 |
| **连接路由元数据 TTL = 120s** | 路由键 `user_id → gateway_instance_id → connection_id` 写入 Valkey，TTL 为 2 倍心跳周期；客户端 `ping` 帧驱动 `EXPIRE` 续期。异常宕机时过期键自动失效，避免向死连接投递的悬空 gRPC 开销 | BasicDesign §9 |
| **心跳约定** | 客户端每 30s 发 `ping`，服务端 60s 未收到任何帧判定死连接并主动断开；心跳间隔为 BENCHMARK REQUIRED 待定项 | DetailedDesign §3，BasicDesign §11 |
| **配置四层分离** | 构建期（Cargo features）/ 启动期（`IM_*` 环境变量 + `config/{env}.toml`）/ 运行期（`environments.settings` JSONB，Valkey 缓存 + pub/sub 失效）/ 密钥（K3s Secret）。必填项缺失 → `process::exit(78)`（`EX_CONFIG`），交由 K3s CrashLoopBackOff 显形 | BasicDesign §14 |
| **密钥双密钥轮换** | JWT Key ID 嵌入 `kid` 头，应用层同时接受 v1/v2；观察期 7 天，v1 占比 < 1% 后下线；轮换过程写 `audit_logs`（`action=secret_rotation`）。密钥永不写日志、永不进 Git | BasicDesign §14.4 |
| **限流** | 按 `user_id` + `ip` 维度，基于 Valkey 令牌桶；MVP 覆盖发送消息、创建会话、Guest 注册三个高风险端点 | BasicDesign §9 |
| **运行期配置开关化** | 好友系统开关、限流阈值、撤回时间窗、消息保留天数、语音开关、审计详细级别共 9 项落在 `environments.settings`，关闭好友系统后 `/v1/friends/*` 全部 403 | BasicDesign §14.3 |
| **未决 ADR** | ADR-012 PostgreSQL Operator 选型（CloudNativePG 候选）、ADR-013 HUD 容器（Tauri 候选）、ADR-014 WS 帧格式、ADR-015 Valkey vs KeyDB | BasicDesign §16 |

---

## 扩展架构：Core 与 Extension 的边界

### 不可逾越的边界

1. **Core Schema 不得出现游戏专有字段**。`guild_id`、`match_id` 之类只能存在于 `Conversation.metadata` 的命名空间（`game.*` / `ai.*` / `work.*`）或 Extension 自有存储中；`im-core` 不解释这些键的语义。SRS §9 与 `IM-CONV-002` 为此设了红线，迁移 0004 的注释亦复述该约束。
2. **Extension 不得直接调用 `CoreService`**。`im-gateway` 是 `CoreService` 的唯一客户端调用方；`extension-runtime` 仅作为 NATS 事件订阅方，避免扩展绕过审计与权限层直接操纵核心数据（呼应 `EXT-FR-002`）。
3. **Extension 不得同步阻塞消息主路径**（`EXT-FR-003`，性能红线）：调用 Core 能力必须走异步事件或独立 API。
4. **扩展故障隔离**（`EXT-FR-002`，架构红线）：进程/资源配额级隔离，单个 Extension 崩溃不得影响 Core 或其他 Extension —— 这正是 `extension-runtime` 独立部署的原因。
5. **全部 Extension 调用需审计**（`EXT-FR-005`）：谁、何时、访问了什么数据，落 `audit_logs`。

### 挂载方式

```mermaid
graph LR
    subgraph Core["IM Core（不可被污染）"]
        C1["Core Schema<br/>14 张表，零游戏专有字段"]
        C2["领域事件<br/>im.message.created 等"]
    end

    subgraph Ext["Extension Runtime（独立进程）"]
        M["ExtensionManifest<br/>permissions / capabilities<br/>event_subscription"]
        M --> AI["AI Extension（Python，V1+）<br/>Bot / Assistant / Moderator / Translator / NPC"]
        M --> WORK["Work Extension（V1+）<br/>GitHub / GitLab / Jira / CI-CD / Webhook"]
        M --> GAME["Game Extension（V1+）<br/>Guild / Party 映射"]
    end

    C2 -->|"NATS JetStream<br/>按 Manifest 声明过滤"| M
    C1 -.->|"metadata 命名空间<br/>game.* / ai.* / work.*"| M
    M -.->|"标准 Webhook + Command<br/>不改基础消息协议字段（WORK-FR-002）"| C1
```

- **事件订阅**：`im.message.created / edited / recalled / reaction_added`、`im.conversation.created / member_joined / member_left`、`im.presence.changed`、`im.identity.state_changed`、`im.auth.token_rotated`。Extension 通过 Manifest 声明 `event_subscription` 过滤。MVP 阶段**无任何 Extension 实际消费这些事件**，仅验证订阅链路可用性与权限隔离。
- **AI 扩展约束**：`AI-FR-006`（P0 安全红线）不得跨 Conversation 权限边界读取消息，防 Context Pollution 与泄露；`AI-FR-004` 禁止整段聊天历史直塞 LLM，须按 Context Capsule（Recent + Relevant + Participants + References + Files + Game/Work Context + Memory + Permissions）动态组装；`AI-FR-007` 基础 Moderation（Flood/Spam/关键字）不依赖 LLM，AI Moderation 只是增强扩展。
- **Work 扩展约束**：`WORK-FR-002`（P0 架构约束）只能通过标准 Webhook + Command 接入，**不得扩展或改变基础消息协议字段**。
- **Vector / Graph 能力不是 Core 依赖**：`pgvector` 与 Graph DB 属 AI Extension 增强能力，IM Core 独立运行不依赖它们（`DATA-NFR-001`）。
- **MVP 现状**：`extension-runtime` 为占位 crate，仅定义 `ExtensionManifest`（`name` / `version` / `permissions` / `capabilities`，serde 默认空值），沙箱强度（进程级 / WASM）留待 ADR-005 决议后落地。

---

## 相关页面

- 表结构、约束与状态机详情 → [Data-Model](Data-Model)
- REST / WebSocket / gRPC 契约 → [API-Protocol](API-Protocol)
- 环境搭建与编译 → [Getting-Started](Getting-Started)
- K3s 部署与运维 → [Deployment](Deployment)
- 指标、Trace 与日志 → [Observability](Observability)
- 路线图与 ADR 状态 → [Roadmap-and-ADR](Roadmap-and-ADR)

上游设计文档位于仓库 `docs/SRS.md`、`docs/BasicDesign.md`、`docs/DetailedDesign.md`、`docs/ImplementationSpec.md`。
