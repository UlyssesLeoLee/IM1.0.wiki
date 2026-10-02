# 项目状态

> 本页整理自仓库 `docs/Project-Status.md`、`docs/132-wbs.md` 与 Git 提交历史。
> ⚠️ **注意时效**：`docs/Project-Status.md` 的决策快照停留在 Day 1 / 2026-09-11 前后，而代码实现已明显推进。下文区分「文档快照」与「实际代码进展」两部分。

## 1. 已决策事项（Day 1 Kickoff 快照）

| 决策项 | 结论 |
|---|---|
| MVP 第一个 PR 范围 | 消息收发最小闭环（用户认证 + 单聊发送 + 实时接收） |
| 第一条产品线 | IM Core（语音与 SDK 待 IM Core 跑通后启动，不并行） |
| 仓库 + CI 平台 | GitHub + GitHub Actions，镜像托管 GHCR |
| 团队规模 | 2–3 人极简；Tech Lead 兼 PM，SRE / QA 由成员兼任 |
| 技术栈 | Rust stable + actix-web 4.x + PostgreSQL 18.6 + sqlx 0.9 + K3s |

### 极简团队的流程裁剪

**裁剪掉**：完整 BD Review / DD Review（改为自评 + Tech Lead 拍板）、UAT（改为内部 smoke）、ITa / ITb 两阶段合并、12 个 GATE 简化为 4 个。

**保留不裁剪**（质量底座）：

- CI 阻断：SAST Critical = 0、PR 需 1 人 review + 1 人 approve
- 错误码注册（aux-03）、命名规范（aux-01）、数据字典（aux-02）、状态机（aux-04）、协议冻结（aux-13）

**4 个关键 GATE**：PR 合入 / 单测通过 / Smoke 通过 / 部署成功。

单元测试覆盖率目标相应从 80% 放宽到 Line ≥ 60%。

### Day 1 必填文档完成情况

| 文档 | 状态 |
|---|---|
| `aux-01-naming-convention.md` | ✅ 已填实 v1.1.0 |
| `aux-03-error-code-registry.md` | ✅ 已填实 v1.1.0 |
| `aux-13-protocol-frame-samples.md` | ✅ 已填实 v1.1.0 |
| `aux-02-data-dictionary.md` | ✅ 已填实 v1.1.0（14 张表完整） |
| `05-project-charter.md` | 待填 |
| `131-project-plan.md` | 待填 |

---

## 2. 实际代码进展

以下来自 Git 提交历史与 WBS 记录（截至 2026-10-02），**已明显超出 Day 1 快照所描述的状态**：

### 后端核心（lane-backend-core）

| 里程碑 | 内容 |
|---|---|
| C-3 ~ C-7 | auth 系列 5 个 endpoint 实装 |
| C-11 | `WsSession` driver，actix-ws 0.3 收发循环 |
| C-9 | `POST/GET /v1/conversations/{id}/messages` 实装，走 `MessageService` + `ConversationRepository` + Bearer 鉴权 + member 校验 |
| C-6 | `IdentityService::link`（Guest → 正式）+ `link_account` UPDATE SQL 实装 |
| C-3/C-4 | `IdentityService::register` + `authenticate` 整合 |

**C 阶段完成度：12 / 12（100%）**，关键路径 PoC-01（双终端 DM 后端链路）打通。

### 配置与可观测性

| 里程碑 | 内容 |
|---|---|
| D-1 | `AppConfig::load()`（figment + dotenvy + 双密钥 JSON）+ `main.rs` wire-up：`PgPool` + Pg repositories + Service 实例化 + `AppState` 注入 |
| D-2 | `tracing_init` 真实化（JSON 格式 + `EnvFilter` + OTel exporter stub） |

### 测试与工具链

| 项目 | 内容 |
|---|---|
| im-gateway 测试 | 40 / 40 PASS（含 20 个新增） |
| migration_smoke | 3 / 3 PASS（曾修复 `6 → 7` 的迁移计数漂移） |
| mock 回归 | mock UT / IT / ST 脚本恢复落地 + 整体回归测试 |
| im-testkit | `module_switch` 集成（28 modules）+ mock-cluster 配置 |
| aci-emitter | v0.1 集成（跨项目 emitter，锁 `rev=df28c56`） |
| 格式化 | `cargo fmt --all` 全仓统一（46 文件） |

### 早期里程碑遗留工程债

| 项 | 说明 |
|---|---|
| aux-02 引用未达标 | 实施规范要求「im-core 各 service / repository 至少 3 处引用 aux-02 字段定义」，实际未达成 |
| 迁移未在真实 PG 实例验证 | 6 份 SQL 迁移曾在沙箱因 Docker Desktop ↔ WSL2 bridge 未就绪而未能执行验证；`postgres:18.6` tag 已锁定，K3s dev 就绪后可验证 |
| clippy 占位抑制 | 占位模块带 `#![allow(dead_code, unused_imports, unused_variables)]`，V1 实装时须移除 |

---

## 3. 待补决策项

### 阻塞项

**关键里程碑日期**仍未确定：

| 节点 | 状态 |
|---|---|
| IM Core MVP 上线 | TBD |
| 第一个客户 PoC | TBD |
| 第一个付费 / GA | TBD |
| 完整 Voice + SDK 集成 | TBD |

约束：若经营 / 投资人有截止日，必须给具体日期，不能「尽快」；MVP 必须先内部 demo 再对外。

### 非阻塞待补项

- [ ] 经营 / 投资人截止日
- [ ] 团队成员具体姓名 + 联系方式
- [ ] 第一个客户的 PoC 范围 + 验收标准
- [ ] NFR 具体数字（需从经营要求 / 竞品分析推导）
- [ ] 法规适配范围（中国 / 日本 / 北美）
- [ ] 监控 / 日志 / IM 沟通工具选型
- [ ] 实名认证 / 短信网关供应商

### 技术侧待决问题

见 [Roadmap-and-ADR](Roadmap-and-ADR) §7。MVP 范围阻塞项是 ISS-002（是否 MVP 即支持 Unreal）。

---

## 4. 风险登记（初始）

| 编号 | 风险 | 等级 | 缓解 |
|---|---|---|---|
| R-001 | 2–3 人团队关键路径单人离职即阻塞 | 高 | 文档优先 + 强制 CR（2 人均需 approve） |
| R-002 | 简化流程放过非功能问题（安全 / 性能） | 中 | aux-10 / aux-07 不省；关键路径加 SAST |
| R-003 | 极简 RACI 让「谁负责」模糊 | 中 | 维护 `Workflow-RACI.md`，有据可依 |
| R-004 | GitHub 在国内访问慢 | 低 | 镜像用 GHCR；CI 视情况选节点 |
| R-005 | K3s + Rust 技术栈学习曲线 | 中 | 优先招聘有 Rust 经验者 |

更完整的产品侧风险登记（RISK-01 ~ RISK-15）见 [Roadmap-and-ADR](Roadmap-and-ADR) §6。

---

## 5. 维护约定

本页是**决策快照**，不是实时看板。任何决策变更必须同步更新仓库 `docs/Project-Status.md` 并通知团队，建议每周 review 一次。

---

## 相关页面

- [Roadmap-and-ADR](Roadmap-and-ADR) —— MVP 边界、版本路线、ADR 候选
- [Architecture](Architecture) —— 代码现状对应的架构
- [Workflow-and-Process](Workflow-and-Process) —— 流程规范与 RACI
