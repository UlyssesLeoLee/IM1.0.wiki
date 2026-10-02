# 贡献指南

## 1. 仓库信息

| 项 | 值 |
|---|---|
| 仓库 | <https://github.com/UlyssesLeoLee/IM1.0> |
| 主分支 | `main`（受保护） |
| 开发分支 | `dev` |
| License | Apache-2.0 |
| Issue / PR | GitHub Issues + GitHub Projects |

> 本文档化阶段的仓库位置在设计文档中仍写作占位符 `github.com/{org}/im1.0`，实际已落在 `UlyssesLeoLee/IM1.0`。以实际远端为准。

## 2. 分支模型

| 分支 | 用途 | 保护 |
|---|---|---|
| `main` | 受保护主分支，触发 dev 部署 | 开启保护，禁止随意 force push |
| `dev` | 日常集成分支 | 相对宽松 |
| `wt/<lane>-<topic>` | 特性 / 任务分支 | 从 `main` 或 `dev` 切出，完成后合回 |

实践要点：

- 一个任务一个分支，完成即合入，避免长命分支堆积。
- 合并前必须有至少 1 个 approve（Tech Lead）。
- 迁移脚本、协议 crate、CI 配置属于敏感路径，需要额外评审（见下）。

## 3. CODEOWNERS 与评审要求

仓库配置了 `.github/CODEOWNERS`，关键路径要求指定角色共同评审：

| 路径 | 要求 |
|---|---|
| `*` | `@tech-lead` |
| `/docs/` | `@pm` + `@tech-lead` |
| `/docs/templates/` | `@tech-lead` |
| `/deploy/` | `@sre` + `@tech-lead` |
| `/crates/im-protocol/`、`/crates/im-proto/` | `@tech-lead` + `@dev-b` |
| `/crates/im-gateway/src/api/` | `@tech-lead` + `@dev-b` |
| `/migrations/` | `@tech-lead` |
| `/.github/` | `@sre` + `@tech-lead` |

**改动范围提示**：协议 crate（`im-protocol` / `im-proto`）、DB 迁移（`migrations/`）、部署清单（`deploy/`）与 CI 配置（`.github/`）属于评审成本高、返工代价大的区域。动这几处之前，先确认：

1. 是否触及已冻结的协议契约（见 [API-Protocol](API-Protocol)）
2. 是否需要同步更新数据字典 / 错误码注册 / 配置项清单
3. 是否影响既有迁移脚本（**不要修改已合并的迁移**，应新增）

> ⚠️ CODEOWNERS 中存在 `/k8s/` 条目，而当前部署清单实际位于 `deploy/k3s/dev/`，两者路径不一致。修改部署清单时请确认 CODEOWNERS 是否已同步，以仓库实际配置为准。

## 4. PR 约定

仓库提供 `.github/PULL_REQUEST_TEMPLATE.md`，提 PR 前请按模板填写。要点：

- 关联的 Issue / WBS 编号
- 变更范围（是否触及协议、迁移、部署、CI）
- 验证方式（跑了哪些测试 / 命令）
- 已知遗留问题

Issue 模板：

- `.github/ISSUE_TEMPLATE/bug.md` —— 缺陷报告
- `.github/ISSUE_TEMPLATE/feature.md` —— 需求 / 特性

## 5. 本地提交前检查

以下命令在 CI 中是**阻断门禁**，提交前本地先跑通能省一轮往返：

```bash
# 格式化
cargo fmt --all

# Lint（-D warnings，必须零告警）
cargo clippy --workspace --all-targets -- -D warnings

# 测试
cargo test --workspace
```

依赖版本有踩坑锁定记录，**不要随意降级**，否则可能在当前工具链上触发编译期崩溃。详见 [Getting-Started](Getting-Started) 的「依赖版本踩坑记录」。

## 6. 变更纪律

| 规则 | 原因 |
|---|---|
| 不修改已合并的迁移脚本 | 保证各环境 schema 可重现；变更一律新增编号脚本 |
| 协议变更需同步 aux-13 与实现 | WS 12 类帧 / gRPC RPC / REST 端点是冻结契约 |
| 新增错误码需同步 aux-03 | 21 项错误码有编译期 `error_code_count_is_21` 测试校验 |
| Core Schema 不放游戏专有字段 | 保持 IM Core 与游戏场景解耦，见 [Data-Model](Data-Model) |
| 日志严禁打印凭据 | 安全红线；含 Token / 密钥 / 密码的字段不得入日志 |
| 文档与代码冲突以代码为准 | 代码是权威源，文档需随后修订 |

命名规范、业务术语单源见仓库 `docs/templates/04-detailed-design/auxiliary/aux-01-naming-convention.md`。

## 7. 研发流程

项目采用 150 个工程活动的完整 SDLC，并针对 2–3 人极简团队做了裁剪（12 个 GATE → 4 个关键 GATE）。

完整的阶段划分、RACI 分配、文档模板体系见 [Workflow-and-Process](Workflow-and-Process)。

## 8. 提交信息约定

仓库历史使用较结构化的前缀，如：

```
feat(im-gateway): ...
fix(im-gateway): ...
test(im-testkit): ...
docs(138): ...
merge(<lane>): ...
chore(style): ...
```

建议沿用 `<type>(<scope>): <简明中文或英文描述>` 的形式，scope 用 crate 名或 WBS 编号，便于按模块追溯。

---

## 相关页面

- [Workflow-and-Process](Workflow-and-Process) —— 流程规范与角色分工
- [Getting-Started](Getting-Started) —— 本地开发环境
- [Project-Status](Project-Status) —— 当前进展与遗留工程债
