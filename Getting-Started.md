# 快速上手

> 本文覆盖本地拉起、编译、测试三条路径。部署到 K3s 见 [Deployment](Deployment)。

## 1. 前置依赖

| 依赖 | 版本要求 | 说明 |
|---|---|---|
| Rust | stable 滚动版（仓库声明 `rust-version = 1.80`） | 建议用 `dtolnay/rust-toolchain@stable` 或 rustup 的 stable 通道 |
| PostgreSQL | **18.6**（锁 patch level） | 本地开发可用容器起 |
| Docker / K3s | K3s 单节点 或 k3d | 跑基础设施与迁移 |
| Node.js | Next.js 控制台需要 | MVP 阶段非必需 |

> Rust 用 `stable` 滚动 tag，`Cargo.lock` **必须入库**以保证可复现构建。

## 2. 拉取代码

```bash
git clone git@github.com:UlyssesLeoLee/IM1.0.git
cd IM1.0
git checkout main
```

仓库是多分支协作结构：`main` 为受保护主分支，日常工作分支为 `dev`。分支模型见 [Contributing](Contributing)。

## 3. 编译与测试

```bash
# 编译整个 workspace
cargo build --workspace

# 运行全部测试
cargo test --workspace

# Lint —— 这条是 CI 阻断门禁，-D warnings 下必须零告警
cargo clippy --workspace --all-targets -- -D warnings

# 格式化
cargo fmt --all
```

### 依赖版本踩坑记录

以下升级是实际踩坑后锁定的版本，**不要随意降级**，否则会在当前工具链上触发编译期崩溃：

| crate | 版本 | 原因 |
|---|---|---|
| `sqlx` | `0.9` | 0.8.6 在当前 rustc 上出现 E0220（`Output not found for F`）+ derive 宏 `Debug` 解析失败；0.9.0 已修复 |
| `async-nats` | `0.50` | 0.37.0 触发 `STATUS_STACK_BUFFER_OVERRUN` / 6 MB 内存分配失败 |
| `prometheus` | `0.14`，`default-features = false` | 0.13.4 拉入 protobuf 2.28.0，在 codegen 阶段触发 `STATUS_STACK_BUFFER_OVERRUN`，test target 必崩 |
| `tracing-opentelemetry` | `0.25` | 与 workspace 的 `opentelemetry 0.24` 对齐；升到 0.26 会把 OTel 推到 0.25 |
| `dashmap` | **已移除** | 新版工具链下 `Self::Output` 与 `IntoFuture::Output` / `AsyncFnOnce::Output` 等新增关联类型冲突，产生 5 × E0223；仓库内 0 处实际调用，故直接移除不替换 |

## 4. Workspace 结构

```
IM1.0/
├── Cargo.toml              # workspace 根，9 个 crate，锁依赖版本
├── Cargo.lock              # 必须入库
├── crates/
│   ├── im-common/          # 共享类型、ID、错误码
│   ├── im-proto/           # gRPC 契约（Protobuf）
│   ├── im-protocol/        # WebSocket 帧协议
│   ├── im-core/            # 领域逻辑
│   ├── im-gateway/         # 接入层：HTTP + WebSocket
│   ├── im-presence/        # 在线状态
│   ├── im-media/           # 媒体处理
│   ├── extension-runtime/  # 扩展运行时
│   └── im-testkit/         # 测试工具与 mock 集群
├── migrations/             # 7 个 SQL 迁移脚本（sqlx migrate）
├── deploy/k3s/dev/         # K3s manifests（kustomize）
├── docker/                 # im-core / im-gateway / im-migrate Dockerfile
├── scripts/                # CI / 回归测试脚本、文档模板生成器
├── tests/                  # 集成测试与 mock 测试资产
└── docs/                   # 权威设计文档（本 Wiki 的来源）
```

每个 crate 的一句话职责见 [Architecture](Architecture)。

## 5. 数据库迁移

迁移脚本在 `migrations/`，按文件名序号顺序执行，共 7 份：

| 脚本 | 内容 |
|---|---|
| `0001_create_tenants_games_environments.sql` | 租户 / 游戏 / 环境 |
| `0002_create_users_device_sessions.sql` | 用户 / 设备会话 |
| `0003_create_friend_requests_and_friendships.sql` | 好友申请与好友关系 |
| `0004_create_conversations_sequences_members_dm_pairs.sql` | 会话 / 序列号 / 成员 / 单聊配对 |
| `0005_create_messages_reactions.sql` | 消息与表情回应 |
| `0006_create_audit_logs.sql` | 审计日志 |
| `0007_add_users_username_password.sql` | 用户名与密码字段 |

在 K3s 环境中通过 `migrate-job` 一次性 Job 执行，配置见 [Deployment](Deployment)。字段级说明见 `docs/templates/04-detailed-design/auxiliary/aux-02-data-dictionary.md`，表关系见 [Data-Model](Data-Model)。

## 6. 本地起一个开发环境

最小路径：

```bash
# 1) 起依赖（PostgreSQL 18.6 + NATS + Valkey）
kubectl apply -k deploy/k3s/dev/

# 2) 确认迁移已执行
kubectl get jobs -n im1-dev

# 3) 起服务
kubectl rollout status deployment/im-gateway -n im1-dev --timeout=2m
```

详细的分步部署、Secret 配置、密钥轮换与排障见 [Deployment](Deployment)。

## 7. 测试分层

| 层 | 手段 | 说明 |
|---|---|---|
| 单元测试 | `cargo test --workspace` | 覆盖率目标 Line ≥ 60%（极简团队，相对完整流程的 80% 放宽） |
| 集成测试 | `tests/` + `scripts/` | 含 mock UT / IT / ST 回归测试脚本 |
| 系统测试 | 简化为 4 类 | 功能 / 性能 / 安全 / 部署 |
| 静态检查 | `cargo clippy -D warnings` | CI 阻断，Critical SAST 必须为 0 |

测试资产集中在 `crates/im-testkit/` 与 `tests/` 目录，便于回归复用。

## 8. 常见问题

| 现象 | 处理 |
|---|---|
| clippy 报大量 dead_code / unused | 占位模块当前带 `#![allow(...)]` 抑制，V1 实装时移除；不要为了过 lint 提前删这些属性 |
| sqlx 宏编译失败 | 确认 sqlx 为 `0.9`，并检查 `DATABASE_URL` 指向的库是否已跑迁移 |
| 迁移相关测试计数漂移 | 检查迁移脚本数量与测试中的硬编码断言是否一致（历史上出现过 `6 → 7` 的漂移） |
| 依赖编译期崩溃（`STATUS_STACK_BUFFER_OVERRUN` 等） | 对照上文「依赖版本踩坑记录」，按锁定的版本走 |

---

## 下一步

- 想理解系统怎么搭的 → [Architecture](Architecture)
- 要接客户端 → [API-Protocol](API-Protocol) / [Game-SDK-Integration](Game-SDK-Integration)
- 要部署上线 → [Deployment](Deployment)
- 要参与开发 → [Contributing](Contributing)
