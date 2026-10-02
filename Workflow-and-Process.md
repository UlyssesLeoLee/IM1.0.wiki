# 研发流程与规范（Workflow and Process）

> 整理自 `docs/Workflow.md`（v1.0.0，150 工程活动主流程）、`docs/Workflow-RACI.md`（v1.0.0）、`docs/Project-Status.md`（Day 1 Kickoff 决策快照）、`docs/Platform-Specifics.md`，以及 `.github/` 下的**实际配置**。
>
> ⚠️ 本页区分两层：**完整流程**（16 Phase / 150 活动 / 12 GATE）与**极简落地**（2–3 人团队实际执行）。两者不要混用。

---

## 1. SDLC 总览

IM1.0 遵循一套覆盖立项到终结的端到端 SDLC：**16 个 Phase、150 个工程活动、12 个 GATE**，适用于 IM Core、Voice Subsystem、Game SDK、Console、Mobile、激光 HUD、运营平台等所有子产品。

> **源文档明确要求**：新增 Voice / Console / Mobile 子系统时，150 个工程中与该子系统相关的项目**必须重新跑一遍，不可省略 Phase**。

### 1.1 阶段流转图

```mermaid
graph LR
  P01["01 超上流"] --> P02["02 要件定义"]
  P02 --> P03["03 基本设计"]
  P03 --> P04["04 详细设计"]
  P04 --> P05["05 实现"]
  P05 --> P06["06 单元测试"]
  P06 --> P07["07 集成测试"]
  P07 --> P08["08 系统测试"]
  P08 --> P09["09 验收测试"]
  P09 --> P10["10 迁移"]
  P10 --> P11["11 发布"]
  P11 --> P12["12 运维"]
  P12 --> P13["13 维护"]
  P13 --> P16["16 终结"]
  P11 -.贯穿并行带.-> P14["14 质量管理"]
  P11 -.贯穿并行带.-> P15["15 管理"]
  P16 --> P14
  P05 ==> G1{{"GATE 1 PR 合入"}}
  G1 ==> P06
  P06 ==> G2{{"GATE 2 单测通过"}}
  G2 ==> P07
  P11 ==> G3{{"GATE 3 Smoke 通过"}}
  G3 ==> G4{{"GATE 4 部署成功"}}
```

> **图示说明**：14（品质管理）与 15（管理）是**贯穿全生命周期的并行带**，与其他 Phase 并行执行，**不作为串行节点**。图中 4 个 GATE 是极简团队实际执行的关键闸门；完整流程的 12 个 GATE 见 §4.1。各 Phase 的目标 / 活动 / 产出物 / GATE 见 §2。

---

## 2. 16 Phase 逐阶段说明

每阶段按 **目标 / 主要工程活动 / 关键产出物 / GATE** 四要素说明；「活动范围」即 150 工程编号的区间。

| # | Phase | 中文 | 目的 | 活动范围 | 出口 GATE |
|---|---|---|---|---|---|
| 01 | 超上流 | 立项前期 | 把业务诉求转化为系统化企画 | 01–09 | PJ 立上げ |
| 02 | 要件定義 | 需求定义 | 明确 What，形成可追溯要件 | 10–21 | 要件 Baseline |
| 03 | 基本設計 | 基本设计 | 设计 How，确定架构 / 界面 / DB / 基建 | 22–41 | BD Review |
| 04 | 詳細設計 | 详细设计 | 把基本设计落到可编码粒度 | 42–52 | DD Review |
| 05 | 実装 | 实现 | 编码、构建、CI | 53–58 | ビルド成功 + CR Pass |
| 06 | 単体試験 | 单元测试 | 验证模块功能 | 59–65 | UT 完了承認 |
| 07 | 結合試験 | 集成测试 | 验证模块间协作 | 66–75 | IT Pass |
| 08 | システム試験 | 系统测试 | 验证非功能 / 端到端 | 76–89 | ST 完了承認 |
| 09 | 受入試験 | 验收测试 | 用户确认业务可用性 | 90–95 | 検収 |
| 10 | 移行 | 迁移 | 把数据 / 流量切到新系统 | 96–101 | 移行結果確認 |
| 11 | リリース | 发布 | 生产部署、上线护航 | 102–108 | Go-Live |
| 12 | 運用 | 运维 | SLA 达成、事件响应 | 109–117 | SLA 持续达成 |
| 13 | 保守 | 维护 | 变更、补丁、修补 | 118–126 | 变更クローズ |
| 14 | 品質管理 | 质量管理 | 全周期 QA（**并行带**） | 127–130 | 品质評価 |
| 15 | 管理 | 管理 | 进度 / 风险 / 成本 / 范围（**并行带**） | 131–144 | 持续 |
| 16 | 終結 | 终结 | 收尾、复盘、归档 | 145–150 | 完了判定 |

### 2.1 Phase 01 — 超上流（01–09）

**目标**：把「要做什么」转化为「要做一个什么样的系统」。**本阶段不写代码**。
**活动**：経営要求確認 → システム化構想 → システム化計画 → 企画 → **PJ立上げ** → 現行業務/システム調査（As-Is）→ 課題分析 → 新業務設計（To-Be）。
**产出物**：経営要求メモ、システム化構想書（複数案）、システム化計画書、企画書 / PRD、**プロジェクト憲章 / キックオフ**、As-Is 業務フロー / システム構成図、課題一覧、To-Be 業務フロー。
**GATE（要件定義入口）**：① 承认的企画書 ② As-Is / To-Be 双方齐全 ③ PJ 憲章署名。

### 2.2 Phase 02 — 要件定義（10–21）

**目标**：明确系统必须做什么。**所有要件可追溯到上游要求，所有下游设计可追溯到本阶段**。
**活动**：ユーザー要求定義（UR）→ 業務要件定義（BR）→ システム要件定義（SR）→ 機能要件定義（FR）→ 非機能要件定義（NFR）→ データ要件 → 外部インターフェース要件（IF）→ セキュリティ要件 → 運用要件 → 移行要件 → **要件レビュー（RD Review）** → **要件承認・ベースライン化**。
**产出物**：UR マトリクス、業務ルール一覧、システム / 機能要件一覧 + 受入基準、NFR マトリクス、データ要件 + 概念 ER、IF 要件一覧、セキュリティ / 運用 / 移行要件一覧、レビュー結果 + 是正、承認済要件書 / Baseline ID。
**GATE（基本設計入口）**：Baseline 化的要件书，**所有要件有唯一 ID 且可追溯**。

### 2.3 Phase 03 — 基本設計（22–41）

**目标**：确定 How。把要件映射为系统架构、模块、界面、数据库、基础设施的关键决策。
**活动**：システム方式設計（SA）→ ソフトウェア方式設計 → アーキテクチャ設計（Architecture）→ 機能設計 → 画面設計（UI）→ 帳票設計 → API 設計 → 外部インターフェース設計 → データベース基本設計（DB）→ データモデル設計（ER）→ バッチ設計 → 権限設計 → セキュリティ設計 → インフラ基本設計（Infra）→ ネットワーク基本設計（NW）→ 運用 / 監視 / バックアップ / 移行設計 → **基本設計レビュー（BD Review）**。
**产出物**：システム / SW 方式書、**アーキテクチャ図 + ADR**、機能設計書、画面遷移図 / ワイヤー、帳票定義書、**API 仕様書（OpenAPI / proto）**、IF 詳細設計書、DB 基本設計書、ER 図 / 概念スキーマ、権限マトリクス、セキュリティ設計書、Infra 構成図 / IaC 計画、NW 構成図。
**GATE（詳細設計入口）**：BD Review 通过、**所有 ADR 确定**、**API / DB Schema 冻结**。

### 2.4 Phase 04 — 詳細設計（42–52）

**目标**：把基本设计落到**代码可直接参照**的粒度。
**活动**：プログラム構造設計 → モジュール設計 → クラス設計 → ロジック設計 → API 詳細設計 → DB 詳細設計 → SQL 設計 → バッチ詳細設計 → エラー処理設計 → ログ設計 → **詳細設計レビュー（DD Review）**。
**产出物**：プログラム構造図、モジュール設計書、クラス図 / UML、ロジック仕様、API 詳細仕様（proto / OpenAPI）、DDL + ER 物理モデル、SQL レビュー記録、バッチ詳細仕様、エラー処理方針書、ログ設計書。
**GATE（実装入口）**：DD Review 通过、**API 契约冻结**、**DB Schema 冻结**。本 Phase 附带 **13 份 aux 辅助模板**（跨活动 / 跨切面的活文档，不在 150 编号内），见 §3.3。

### 2.5 Phase 05 — 実装（53–58）

**目标**：把详细设计变成**可执行、可构建、可静态检查**的代码。
**活动**：開発環境構築 → コーディング（PG）→ 静的解析（SAST）→ コードレビュー（CR）→ ビルド → CI。
**产出物**：dev 環境 / リポジトリ / CI-CD、ソースコード + ユニット、SAST レポート、承認 / 修正、成果物（バイナリ / Docker イメージ）、CI 结果 Green / Red。
**GATE（単体試験入口）**：**ビルド成功、SAST Critical 0 件、CR 承認、CI Green**。

### 2.6 Phase 06 — 単体試験（59–65）

**目标**：验证每个模块的功能正确性，覆盖**正常 / 异常 / 边界**路径。
**活动**：単体試験計画（UT Plan）→ 仕様書作成（UT）→ 単体試験レビュー → 単体試験実施 → 不具合修正（Bug Fix）→ 再試験（Retest）→ 単体試験完了承認。
**产出物**：UT 計画書 / 仕様書 / 是正後仕様書 / 結果報告書、修正コード + 再ビルド、Retest 結果、UT 完了承認書。
**GATE（結合試験入口）**：覆盖率目标达成、Critical Bug 0 件。**完整流程 Line ≥ 80% / Branch ≥ 70%；极简放宽为 Line ≥ 60%**（关键模块仍 ≥ 80%）。

### 2.7 Phase 07 — 結合試験（66–75）

**目标**：验证模块 / 服务 / 外部系统间的协作。含 ITa（内部）/ ITb（外部）切替。
**活动**：結合試験計画（IT Plan）→ 仕様書作成 → 結合試験環境構築 → 内部結合試験（ITa）→ 外部結合試験（ITb）→ API 結合試験 → DB 結合試験 → 外部システム連携試験 → 障害・不具合対応 → 回帰試験（Regression）。
**产出物**：IT 計画書 / 仕様書 / 環境、ITa / ITb / API / DB / 連携 各結果、修正 + 影響分析、Regression 結果。
**GATE（システム試験入口）**：ITa / ITb / API / DB 全部 Pass、Critical Bug 0、Regression Pass。**极简裁剪：ITa / ITb 合并为「API 集成」（活动 71）**。

### 2.8 Phase 08 — システム試験（76–89）

**目标**：验证**非功能需求 + 端到端**的系统整体。
**活动**：システム試験計画（ST Plan）→ 仕様書作成 → 機能 / シナリオ / 性能（PT）/ 負荷（Load）/ ストレス（Stress）/ セキュリティ（Security）試験 → 障害試験（Chaos 注入）→ 復旧（Recovery）→ バックアップ・リストア（B/R）→ 可用性 → 運用試験（OT）→ 完了承認。
**产出物**：ST 計画書 / 仕様書，以及功能 / 场景 / 性能 / 负载 / 压力 / 安全 / 故障 / 恢复 / B-R / 可用性 / OT 共 11 类试验结果 + ST 完了承認。
**GATE（受入試験入口）**：ST 完了承認、Critical Bug 0、NFR 达成。**极简裁剪：14 类简化为 4 类**（功能 / 性能 / 安全 / 部署），**安全试验不省，可外包**。

### 2.9 Phase 09 — 受入試験（90–95）

**目标**：用户（业务侧）在本番环境以业务场景验收，最终 GO / NO-GO 判断。
**活动**：受入試験計画（UAT Plan）→ 仕様書作成 → ユーザー受入試験 → 業務シナリオ試験 → 受入判定 → **検収（Acceptance）**。
**产出物**：UAT 計画書 / 仕様書 / 結果、業務シナリオ結果、受入判定書、**検収書**。
**GATE（移行入口）**：受入判定 OK、**検収书取得**。**极简裁剪：跳过 UAT**，改为内部 smoke + 团队 1 人扮用户，走 OT（活动 88）替代。

### 2.10 Phase 10 — 移行（96–101）

**目标**：把数据 / 流量 / 切替的风险控制住。**リハーサル（演练）必须**。
**活动**：移行計画（Migration Plan）→ 移行手順作成 → 移行リハーサル（Rehearsal）→ データ移行 → システム移行 → 移行結果確認。
**产出物**：移行計画書 / 手順書、リハ結果 + RTT / RTO 确认、数据移行結果 + 整合性検証、切替完了 + 起動確認、移行結果報告書。
**GATE（リリース入口）**：**リハで RTO / RPO 达成、数据整合性 100%、业务确认 OK**。

### 2.11 Phase 11 — リリース（102–108）

**目标**：本番环境投入与稼働确认。
**活动**：リリース計画（Release Plan）→ **リリース判定（Go/No-Go）** → 本番環境構築（Production）→ 本番デプロイ（Deploy）→ 稼働確認（Smoke Test）→ サービス開始（Go-Live）→ 初期流動対応（Hypercare）。
**产出物**：リリース計画書、**Go / No-Go 決定**、本番環境、デプロイ記録、疎通結果、**Go-Live 宣言**、Hypercare レポート。
**GATE（運用 / 保守入口）**：Hypercare 期间（通常 **1–2 周**）经过后转通常运用。**极简对应：GATE 3「Smoke 通过」与 GATE 4「部署成功」均落在本 Phase 出口**。

### 2.12 Phase 12 — 運用（109–117）

**目标**：服务稼働中的**持续**运维。**活动**：運用引継ぎ（Handover）→ システム監視（Monitoring）→ ジョブ管理（Job）→ バックアップ → キャパシティ管理（Capacity）→ インシデント管理（Incident）→ 障害管理 → 問題管理（Problem）→ 問い合わせ管理（Support）。
**产出物**：引継ぎチェックリスト、監視ダッシュボード / アラート、ジョブ実行ログ、バックアップ取得履歴、キャパシティ / インシデント / 障害 各レポート、**RCA + 恒久対策**、対応記録。**GATE**：SLA 持续达成（**持续性指标，非一次性闸门**）。

### 2.13 Phase 13 — 保守（118–126）

**目标**：稼働后的变更要求、缺陷修复、功能改修。**活动**：変更要求（CR）→ 影響分析（Impact Analysis）→ 変更管理（Change，CAB 承认）→ 構成管理（CM）→ パッチ適用 → 脆弱性対応 → 改修（Maintenance）→ 緊急改修（Hotfix）→ リグレッションテスト。
**产出物**：CR 票、影響分析書、変更承認、構成管理台帳、適用結果、修正 / 緩和策、改修 / Hotfix リリース、Regression 結果。
**GATE**：变更クローズ。**极简裁剪：CAB 简化为 1 人 PM 批即可，2 票 PM + TL；Hotfix 事后补流程**。

### 2.14 Phase 14 — 品質管理（127–130）

**目标**：贯穿整个生命周期的质量管理（**并行带**）。**活动 / 产出物**：品質計画（QA Plan）→ 品質計画書；品質レビュー（QA Review）→ レビュー結果；品質評価（QA）→ 品質評価レポート；品質監査（Audit）→ 監査結果 + 是正依頼。**GATE**：品质評価。

### 2.15 Phase 15 — 管理（131–144）

**目标**：PM / PMO 主导的项目整体管理活动，**全期间并走**。**活动**：プロジェクト計画（PJ Plan）→ WBS → 進捗 → 課題（Issue）→ リスク（Risk）→ 変更 → 構成管理（CM）→ 成果物（Deliverable）→ レビュー → 会議・報告 → 工数（Effort）→ コスト → スコープ → ベースライン。
**产出物**：PJ Plan、WBS、進捗レポート、課題 / リスク台帳、変更承認 / 拒否、構成管理台帳、成果物一覧、レビュー記録、議事録、工数 / コストレポート、スコープ変更記録、Baseline 差分記録。**GATE**：持续。

### 2.16 Phase 16 — 終結（145–150）

**目标**：项目的正式完了手续与知识积累。**活动 / 产出物**：完了判定 → 完了判定書；成果物引渡し（Handover）→ 引渡し完了書；完了報告（Closure）→ 完了報告書；振り返り（Retrospective）→ 振り返り記録 + 改善アクション；ナレッジ移管（KT）→ KT 資料 / ナレッジ DB；アーカイブ（Archive）→ アーカイブ完了。**GATE**：プロジェクト完了判定。

---

## 3. 150 套文档模板

### 3.1 编号与组织方式

`docs/templates/` 是 150 个工程活动的配套文档模板。**1 个 `.md` 文件 = 1 个工程活动的主输出文档模板**；**文件名格式** `{工程编号}-{英文短名}.md`，编号与 `Workflow.md` 的 Activity No. **严格一一对应**（如 `42-program-structure.md` 对应工程 42 プログラム構造設計）。模板**按 16 个 Phase 分子目录**，目录名 `{两位序号}-{英文 phase slug}`：`01-upstream`（01–09）、`02-requirements`（10–21）、`03-basic-design`（22–41）、`04-detailed-design`（42–52）、`05-implementation`（53–58）、`06-unit-test`（59–65）、`07-integration-test`（66–75）、`08-system-test`（76–89）、`09-uat`（90–95）、`10-migration`（96–101）、`11-release`（102–108）、`12-operations`（109–117）、`13-maintenance`（118–126）、`14-quality`（127–130）、`15-management`（131–144）、`16-closure`（145–150）。每个子目录内含一份 `README.md`（文档清单 + 责任方 + 使用建议）+ 该 Phase 的全部活动模板。

> **总索引**：`docs/templates/README.md` 是覆盖全部 150 条的索引表（编号 / 阶段 / 中文名 / 略称 / 文件链接）。本页不重复展开 150 行，请直接查阅该索引。

### 3.2 命名约定

| 对象 | 格式 | 示例 |
|---|---|---|
| **文档编号** | `{PRODUCT}-{PHASE}-{SEQ}-{TITLE}.md` | `IM-REQ-001-UR-Matrix.md`、`IM-BD-003-Architecture.md` |
| **分支** | `feature/{略称}/{ticket-id}-{short-desc}` | `feature/SR/IM-321-voice-channel-mvp` |
| **Commit** | `[{略称}] {type}: {desc}` | `[API] feat: add voice channel join endpoint` |
| **PR / MR 标题** | `[{略称} / Phase-No] {title}` | `[SA / 22] Add voice subsystem architecture diagram` |

**Issue 标签**：`phase:ur`、`phase:br`、`phase:sr`、`phase:bd`、`phase:dd`、`phase:ut`、`phase:it`、`phase:st`、`phase:uat`、`phase:release`、`gate:rd-review`、`gate:bd-review`、`gate:dd-review`、`gate:go-no-go` 等。**略称表**：`Workflow.md` 维护约 90 条速查（UR、BR、SR、FR、NFR、IF、SA、UI、API、DB、ER、Batch、Infra、NW、SAST、CR、CI、UT、IT、ITa、ITb、ST、PT、OT、UAT、RD/BD/DD Review、Regression、Smoke Test、Go-Live、Hypercare、Hotfix、Audit、WBS、Risk、KT、Archive 等），供 PR 标题 / Issue 标签 / Commit / MR 评论直接使用。

> ⚠️ **略称存在多义性**：`CR` 同指 Code Review（56）与 Change Request（118）；`Change` 同指保守阶段变更管理（120）与管理阶段范围变更（136）；`Baseline` 同指要件基线化（21）与基线管理（144）。使用时请带 Phase 号消歧。

### 3.3 aux 辅助模板（13 份，不在 150 编号内）

`docs/templates/04-detailed-design/auxiliary/` 下 13 份 aux 文档**不属于 150 个工程活动**，而是 DD 阶段跨活动 / 跨切面的支撑性文档，多数是**持续维护的活文档**：aux-01 命名规范｜aux-02 数据字典（字段级隐私 / 脱敏）｜aux-03 错误码注册中心｜aux-04 业务对象状态机｜aux-05 CRC 卡｜aux-06 关键算法复杂度 / 性能模型｜aux-07 SQL 优化 Checklist｜aux-08 批处理重试 / 死信队列｜aux-09 日志查询 Cookbook｜aux-10 DD Review 详细 Checklist｜aux-11 关键场景时序图集｜aux-12 配置项规格｜aux-13 协议帧样例集（WS / gRPC / REST）。

> **项目特别决策**：这 13 份 aux 在极简裁剪中**全部保留，不省** —— 它们是质量底座。

### 3.4 模板如何生成

模板由两个 Python 脚本生成，**不要手工编辑**（改模板应改生成脚本后重新生成）：`scripts/gen_workflow_templates.py` 产出 16 个 Phase 子目录 + 总索引 `README.md`（删除 `docs/templates/` 后运行 `python scripts\gen_workflow_templates.py`）；`scripts/gen_dd_aux.py` 产出 13 份 aux 辅助模板（删除 aux 目录后运行 `python scripts/gen_dd_aux.py`）。

> ⚠️ **两个脚本的输出路径都硬编码了本机 Windows 绝对路径**（`ROOT = Path("D:/...")`），跨机器使用前需先修改路径常量。
>
> ⚠️ **已知不一致**：`gen_dd_aux.py` 的 `ROOT` 指向 `04-detailed-design/aux`，而仓库中实际存在的目录名是 `04-detailed-design/**auxiliary**`。直接运行可能生成到另一目录，使用前需先核对路径。

### 3.5 填写规范

各 Phase README 的统一使用建议：① 进入本 Phase 前确认**上游 GATE 已通过**；② **按 No. 顺序逐项填写**，不必强求一次写满，**可迭代**；③ 完成全部文档后申请评审，通过后才能进入下一 Phase；④ **残留问题 / 范围变更**统一走 `15-management/136-scope-change-record.md`，不散落各 Phase；⑤ 每个 GATE 必须有**书面记录**（决议、签字 / 电子承认、决议日期），存入 `docs/gates/`。

**极简团队 Day 1 必填 5 份**（`Project-Status.md` §4）：`05-project-charter.md`（PM 兼，⚠️ 待填）、`131-project-plan.md`（PM，⚠️ 待填）、`aux-01-naming-convention.md`（✅ 已填实 v1.1.0）、`aux-03-error-code-registry.md`（✅ 已填实 v1.1.0）、`aux-13-protocol-frame-samples.md`（✅ 已填实 v1.1.0），后 3 份责任方均为 Tech Lead。选填 9 份中：`aux-02-data-dictionary.md` ✅ 已填实 v1.1.0（14 张表完整）、`aux-12-config-spec.md` 引用 `ImplementationSpec.md §6`（23 个变量已列）；`04-product-proposal.md`、`07-as-is-system-architecture.md`、`14-nfr-matrix.md` 仍待填。⚠️ 以上状态为 **2026-08-23 快照**，是否已补齐需查仓库现状。

---

## 4. GATE 与 RACI

### 4.1 完整流程的 12 个 GATE

超上流 → 要件：企画書承認、As-Is / To-Be 完了、PJ 憲章署名｜要件 → 基本設計：Baseline 化要件書、要件 ID 全部付与｜基本設計 → 詳細設計：BD Review 通過、ADR 確定、API / DB スキーマ凍結｜詳細設計 → 実装：DD Review 通過、CI / Dev 環境立上げ｜実装 → 単体：Build 成功、SAST Critical 0、CR 全 PR 承認｜単体 → 結合：カバレッジ目標、Critical バグ 0、UT 完了承認｜結合 → システム：ITa/ITb/API/DB Pass、Regression 通過｜システム → 受入：NFR 達成、ST 完了承認｜受入 → 移行：UAT 通過、検収書｜移行 → リリース：リハ合格、データ整合性 100%｜リリース → 運用：Hypercare 期間クリア、SLA 達成｜プロジェクト終結：完了判定、引渡し、振り返り、KT、アーカイブ完了。

### 4.2 极简团队的 4 个关键 GATE

| 极简 GATE | 覆盖的原始 GATE | 拍板人 | 触发条件 |
|---|---|---|---|
| **PR 合入** | UT + IT + ST + 性能 + 安全 + 部署 | **TL（必须 approve）** | 任何代码变更 |
| **单测通过** | UT 完了 + IT 完了 + ST 完了 | **TL** | PR 阶段 CI 跑完 |
| **Smoke 通过** | Smoke + 部署成功 + OT | **SRE + TL** | 部署后 |
| **部署成功** | 検収 + Go-Live | **SRE** | Smoke + 监控验证 |

> **源文档的硬约束**：即便简化，**CR + SAST + 单测 + Smoke 这 4 道闸门不省，否则必出事。**

### 4.3 角色定义（2–3 人下）

| 代号 | 角色 | 2–3 人下谁担任 |
|---|---|---|
| **PM** | 项目经理 / 企画 | Tech Lead 兼 |
| **TL** | Tech Lead / 架构师 | 主开发者（占 ~80% 时间） |
| **DEV-A** | 开发者 A | TL 兼 + 第 2 人 |
| **DEV-B** | 开发者 B（可选） | 第 3 人 |
| **SRE** | 运维 / SRE | DEV-A 兼（无独立 SRE） |
| **QA** | 测试 / 质量 | TL 兼（无独立 QA） |

> **关键原则**：**RACI 中 1 项只能有 1 个 A**；R / C / I 可多人或同人多角。极简团队下 R 和 A 常是同 1 人，这是合理的。⚠️ 全部角色的**真实姓名在源文档中标记为待填**。

### 4.4 16 Phase 的 RACI

> **R** = Responsible（执行）/ **A** = Accountable（拍板）/ **C** = Consulted / **I** = Informed

| Phase | 关键工程 | A | R | C | I |
|---|---|---|---|---|---|
| 01 超上流 | 01–09 | PM | PM | TL | DEV |
| 02 要件定义 | 10–21 | PM | PM | TL | DEV |
| 03 基本设计 | 22–41 | TL | TL | PM | DEV |
| 04 详细设计 | 42–52 | TL | TL | DEV | PM |
| 05 实现 | 53–58 | TL | DEV-A | TL | PM |
| 06 单元测试 | 59–65 | TL | DEV-A | TL | PM |
| 07 集成测试 | 66–75 | TL | DEV-A | PM | TL |
| 08 系统测试 | 76–89 | TL | DEV-A + DEV-B | TL | PM |
| 09 验收测试 | 90–95 | PM | PM | TL | DEV |
| 10 迁移 | 96–101 | TL | TL + SRE | PM | DEV |
| 11 发布 | 102–108 | TL | TL + SRE | PM | DEV |
| 12 运维 | 109–117 | SRE | SRE | TL | PM |
| 13 维护 | 118–126 | TL | DEV | PM | SRE |
| 14 质量管理 | 127–130 | PM | PM | TL | DEV |
| 15 管理 | 131–144 | PM | PM | TL | DEV |
| 16 终结 | 145–150 | PM | PM | TL | DEV |

> 完整 150 工程的逐条 RACI 见 `Workflow-RACI-Full.md`，源文档标注「**可按需生成**」，**当前未随仓库提供**。

### 4.5 极简落地要点

| 维度 | 裁剪 | 保留不裁剪 |
|---|---|---|
| 评审 | 跳过完整 BD / DD Review（改「自评 + TL 拍板」）；DD Review 走 aux-10 自评，**90 分通过** | CR 必须 1 人 review + 1 人 approve |
| 测试 | 跳过 UAT；ITa / ITb 合并；ST 14 类简化为 4 类 | **安全试验不省，可外包**；aux-07 / aux-10 不省 |
| 覆盖率 | UT Line ≥ 80% **放宽为 ≥ 60%** | 关键模块仍 ≥ 80% |
| GATE | 12 个 → 4 个 | CR + SAST + 单测 + Smoke |
| 变更管理 | CAB 简化为 1 人 PM 批，2 票 PM + TL | 决策日志必须留 1 行记录 |

**必须升级到 PM 拍板（TL 不能独断）**：跨产品线决策（Voice / SDK 启动）、数据库 / 部署架构变更、公开 API breaking change、性能 NFR 数字变更、关键依赖替换（Rust crate 重大变更）、任何涉及客户 / 经营的决策。**事件升级路径**：`P2/P3` SRE / DEV 直接处理 → 通知 TL（异步）；`P1` SRE 响应 → 5 分钟内通知 TL → TL 决定是否升级 PM → 处理后 30 分钟内发短报；`P0` 立刻电话 PM + TL → 30 分钟内给 Sponsor 短报 → 24h 内 Blameless Postmortem。

---

## 5. 分支与评审实践

### 5.1 main 分支保护设置

| 设置项 | 状态 |
|---|---|
| Require pull request before merging | ✅ |
| Require approvals | ✅ **1**（极简流程，1 个 approve） |
| Dismiss stale approvals on new commits | ✅ |
| Require status checks to pass | ✅ `lint` / `test-unit` / `test-integration` / `sast` |
| Require conversation resolution | ✅ |
| Require linear history | ❌ 不要求（允许 merge commit） |
| Require signed commits | ❌ 不要求（内部仓库） |
| Include administrators | ✅ **管理员也要走 PR** |
| Allow force pushes | ⚠️ **只允许**给 `main` 的特定维护者 |

> ⚠️ 上表来自 `Platform-Specifics.md` §2.1 的**配置说明**；GitHub 上仓库设置的实际生效状态需在仓库 Settings 中核对。

### 5.2 CODEOWNERS 自动指派 reviewer

| 路径 | Owner | 意图 |
|---|---|---|
| `*` | `@tech-lead` | 默认：所有文件需 TL 批准 |
| `/docs/` | `@pm @tech-lead` | 文档可由 PM 批准 |
| `/docs/templates/` | `@tech-lead` | Workflow 模板目录 |
| `/k8s/`、`/deploy/` | `@sre @tech-lead` | 部署 manifest 需 SRE 同意 |
| `/crates/im-protocol/`、`/crates/im-proto/`、`/crates/im-gateway/src/api/` | `@tech-lead @dev-b` | **协议 / API 改动需要 2 人** |
| `/migrations/` | `@tech-lead` | DB 迁移（改动历史敏感） |
| `/.github/` | `@sre @tech-lead` | **CI 改动需要 SRE 同意** |

> ⚠️ `@tech-lead` / `@pm` / `@sre` / `@dev-b` 是 **GitHub 用户名占位符**，需替换为真实成员的 handle。项目成员姓名与联系方式在源文档中标记为**待填**。

### 5.3 PR 模板要点

- **类型**：Bug fix / New feature / **Breaking change** / Documentation / Refactor / Performance / Test
- **关联（必勾）**：关联 Issue、**SRS 需求 ID**（如 `IM-FR-003`）、**ADR**（如 `ADR-014`）、**Workflow 活动**（如「42 程序结构 / 46 API 详细」）
- **协议冻结（Protocol Freeze）**：二选一 —— 未变更 wire format，或已变更且已同步 `DetailedDesign.md` + `aux-13-protocol-frame-samples.md` + `ImplementationSpec.md §3` + `crates/im-proto/proto/*.proto`（重新生成）
- **Checklist（aux-10 简化版）**：**命名（aux-01）** Core Schema 无游戏专有字段（`guild_id` / `match_id` / `party_id`）、用 `conversation` 而非 `room` / `chat`、用 `delivery_state` 而非 `status`；**错误码（aux-03）** 所有 `ErrorCode::Xxx` 已在 §B 注册、HTTP 状态码一致、`IDEMPOTENCY_CONFLICT` 走成功语义；**数据字典（aux-02）** 新表字段在 §F 有对应子表、隐私级别标注正确、索引策略在索引检查表内；**协议帧（aux-13）** WS 帧样例与 `crates/im-protocol/src/ws_frames.rs` 一致、REST 错误响应含 `code` / `message` / `trace_id` / `ts`；**Rust 代码** trait 签名与 ImplementationSpec §7.4–§7.6 一致、`AppError` ⇄ `ErrorCode` 单一来源未破坏、模块间不反向依赖
- **测试**：单测已加（行覆盖 ≥ 60%，关键模块 ≥ 80%）；涉及 DB / API 时加 IT；本地 `cargo test --workspace` 全绿；SAST 通过
- **部署**：不需新增 K8s Secret / 不需改 K3s manifests / 不需改 Dockerfile

### 5.4 Issue 模板

实际存在 2 份（`Platform-Specifics.md` 提及的 `question.md` **当前不在仓库中**）：**`bug.md`**（`[BUG] ` / label `bug`）要求复现步骤、预期 / 实际、环境（OS / Rust version / Crate-Service / **错误码（aux-03 §B 名称）** / **trace_id**）、tracing JSON 日志、截图；**`feature.md`**（`[FEAT] ` / label `enhancement`）要求概述、**用户故事**（As a [persona] / I want / So that）、验收标准、关联 SRS 需求 ID / Use Case / ADR、**工作量估计**（<1 / 1–3 / >3 人·天 / 需 ADR）、替代方案 + 取舍。

> **特色设计**：bug 模板强制收集 `错误码` 与 `trace_id`，与 aux-03 错误码注册中心、tracing 日志体系直接打通。

**依赖与漏洞管理**：Dependabot 检查 `cargo` 与 `github-actions` 两个生态，每周一次，cargo 的 minor + patch 归为一个 group，单次最多 10 个 PR。SECURITY.md 响应 SLA Critical 24h / High 7d / Medium 30d，补丁发布前不公开细节 —— ⚠️ 报告邮箱 `security@example.com` 为**占位值待替换**。

---

## 6. CI 门禁

`.github/workflows/` 下 **3 个 workflow** 构成质量门禁。

### 6.1 `ci.yml` — 主质量门禁（PR 触发）

**触发**：`pull_request` → `main` + `push` → `main`。**全局**：`RUST_BACKTRACE=1`、**`RUSTFLAGS="-D warnings"`**（警告即错误）。

| Job | 检查内容 | 依赖 |
|---|---|---|
| **lint** | `cargo fmt --all -- --check`；`cargo clippy --workspace --all-targets --locked -- -D warnings` | — |
| **test-unit** | `cargo test --workspace --lib --no-fail-fast`（PostgreSQL 18.6 service，`pg_isready` 健康检查） | `lint` |
| **test-integration** | 装 `sqlx-cli` → `sqlx migrate run` → `cargo test --workspace --no-fail-fast` | `test-unit` |
| **sast** | `cargo audit`（cargo-audit）；semgrep（`p/rust`、`p/security-audit`、`p/secrets`、`p/owasp-top-ten`） | — |

**Job 存在串行依赖**：`lint → test-unit → test-integration`。这 4 个 job 名与 §5.1 分支保护要求的 status checks 完全对应。

> ⚠️ **两个 job 当前是占位实现**（YAML 注释已标明）：`lint` 的「aux-01 naming check」仅 `echo`，注释写「clippy 已含命名检查；后续加 sqlfluff / buf lint」；`sast` 的「check error codes consistency (aux-03)」仅 `echo`，指向 `scripts/check_error_codes.sh`，标注「**MVP 后续 PR 补充**」，该脚本**当前不存在**。即：命名规范与错误码一致性的**自动化门禁尚未落地**，目前依赖人工 review。

### 6.2 `deploy-dev.yml` — 部署门禁（push to main）

**触发**：`push` → `main` + `workflow_dispatch`（支持 `skip_smoke` 输入）。**并发**：`group: deploy-dev`，**`cancel-in-progress: false`（部署排队不取消）**；环境 `dev`。步骤链：Setup kubeconfig（base64 解密 `KUBECONFIG_DEV`）→ Apply secrets（检测到 `secrets-template.yaml` 仅为占位则跳过并 WARN）→ `kubectl apply -k deploy/k3s/dev/ -n im1-dev` → 依次 `rollout status` 等待 postgres / valkey / nats / im-gateway → 跑 migration Job → **Smoke test**（轮询 Pod ready，port-forward 后 curl `/healthz` 与 `/readyz`）→ Slack 通知（`if: always()`）。

> **这是 GATE 3「Smoke 通过」与 GATE 4「部署成功」的自动化实现。** Smoke test 仅在 `push` 事件（非 `workflow_dispatch`）且未勾选 `skip_smoke` 时执行。

### 6.3 `release.yml` — 发布门禁（tag 触发）

**触发**：`push` tag `v*.*.*`；权限 `contents: read` + `packages: write`。**build-and-push**：3 个镜像 matrix（`im-gateway` / `im-core` / `im-migrate`），各对应 `docker/<name>.Dockerfile`；登录 GHCR；构建推送**双 tag**（`{tag}` + `latest`），GHA 缓存（`mode=max`）。当前 `provenance: false` / `sbom: false`（注释标注 MVP 跳过 SLSA provenance，**V1 启用**）。**release-notes**：生成镜像清单 + 变更 commit 列表到 Step Summary，再由 `softprops/action-gh-release@v1` 创建 GitHub Release。

### 6.4 门禁链条

```
PR ──→ ci.yml 4 jobs（lint → test-unit → test-integration ‖ sast）
        ↓ 全部 Green
   分支保护：1 approve + CI required checks + conversation resolved
        ↓ 合入 main
   deploy-dev.yml ──→ K3s dev ──→ Smoke（/healthz + /readyz）
        ↓
tag v*.*.* ──→ release.yml ──→ 3 镜像推 GHCR + GitHub Release
```

---

## 7. Day 1 启动包

### 7.1 Kickoff 决议与 GATE

| 决策项 | 结论 |
|---|---|
| **MVP 第一个 PR 范围** | 消息收发最小闭环：用户认证 + 单聊发消息 + 实时接收推送 + 消息持久化可查历史。排除群聊、文件、表情、撤回、跨房间、推送通知。工期 ~2 周 |
| **第一个产品线** | **IM Core（P0）**。Voice Subsystem 与 Game SDK **等 IM Core 跑通后再启动，不并行** |
| **仓库 + CI 平台** | GitHub + GitHub Actions，镜像 GHCR，Issue / Project 用 GitHub 原生能力 |
| **团队规模** | 2–3 人极简。TL = 主开发者（~80% 时间），PM = TL 兼，SRE / QA 由成员兼任 |

**技术栈**：Rust 最新 stable + actix-web 4.x + actix-ws 0.3 + tokio + PostgreSQL **18.6（锁 patch level）** + sqlx **0.9** + K3s + Docker。**明确不引入**：axum / tower / hyper（统一 actix）、diesel、Redis（MVP 不需要）、**LiveKit（留给 Voice 阶段）**、任何云服务。

**Day 1 GATE**（三项）：① 仓库能 clone ② CI 触发一次（空 build 跑通）③ **aux-01 / aux-03 / aux-13 已 commit**。**Day 2 GATE**（四项）：① aux-02 初版 commit ② `im-protocol` crate 编译通过 ③ DB migration 可在本地跑通 ④ **协议冻结 PR 已合并**（标 `[PROTOCOL-FROZEN]`，任何变更需 PM 同意）。

### 7.2 Day 1 交付结果（2026-08-24）

**状态：Day 1 GATE 通过。** 仓库从「只有设计文档」升级为「可编译 + 可迁移 + 可跑测试 + 可部署 K3s」。

| GATE | 原始要求 | Day 1 实际 | 状态 |
|---|---|---|---|
| PR 合入 | 任何代码变更需 1 approve + CI 绿 | ci.yml 4 job + CODEOWNERS 已配 | ✅ |
| 单测通过 | ≥ 60% 行覆盖，关键模块 ≥ 80% | 27 tests pass | ✅ |
| Smoke 通过 | 部署后 healthz / readyz 200 | im-gateway 路由已配 | ⚠️ **需真 K8s 验证** |
| 部署成功 | `git push` → K3s dev 跑通 | deploy-dev.yml + 8 manifests | ⚠️ **需真 K8s 验证** |

**Day 1 关键设计决策**（8 项）：协议冻结选 `auth` 帧（非 query token）；ErrorCode 单一来源（21 项枚举 + AppError 自动映射 HTTP/gRPC）；多租户隔离走 Token `environment_id` claims；Sequence 强单调（行锁 `SELECT FOR UPDATE`）；幂等去重 `(conv, sender, idem_key) UNIQUE NULLS NOT DISTINCT`；Server-to-Server Auth 用游戏服务器 HMAC + timestamp + nonce；**Core Schema 纯净**（无 `guild_id` / `match_id` 等游戏字段）；**业务术语单源**（用 `conversation` 而非 `room` / `chat`）。

### 7.3 14 天任务节奏

| 阶段 | 天数 | 任务 | 里程碑 |
|---|---|---|---|
| **Phase A：启动** | Day 1–2 | 仓库 / CI / 文档 / 命名 | 仓库可 clone + CI 跑通 |
| **Phase B：数据 + 协议** | Day 3–5 | DB schema + WS 协议 + API spec | **接口冻结** |
| **Phase C：实现** | Day 6–9 | im-gateway 实现 | 单测通过 |
| **Phase D：联调** | Day 10–11 | 端到端 smoke | 能发能收 |
| **Phase E：部署** | Day 12–13 | K3s dev namespace 跑通 | dev 演示 |
| **Phase F：复盘** | Day 14 | 团队 blameless retro + 下一步 | 复盘报告 |

> WBS 全量索引（41 项，token 单位，含完整 predecessor / successor / lag）见 `docs/132-wbs.md`（Phase A–H）；本页任务清单只覆盖 Day 1–14 的 MVP（Phase A–F）。**Day 14 验收标准**：2 个终端可演示消息收发；所有任务完成或显式放弃 + 记录；单测覆盖率 ≥ 60%；CI 全绿；K3s dev namespace 跑通 + 可监控；团队 retro 完成并记录。

---

## 8. 本页的未决事项汇总

源文档中**明确标记为待补 / 未决**的条目，本页不作定案表述：

- **团队成员真实姓名、联系方式、GitHub handle** —— RACI 表与 CODEOWNERS 中的 `@tech-lead` / `@pm` / `@sre` / `@dev-b` 均为占位符，**待填**。
- **关键里程碑日期**（IM Core MVP 上线 / 第一个客户 PoC / 第一个付费 GA / 完整 Voice + SDK 集成）—— 全部 **TBD**，此项**阻塞 Day 1 启动**。
- **GitHub 组织名** —— 标记为**待确认**。**SECURITY.md 报告邮箱** `security@example.com` 为**占位值待替换**。
- **`05-project-charter.md` 与 `131-project-plan.md`** —— Day 1 必填但**待填**。**`ISSUE_TEMPLATE/question.md`** —— 配置文档提及但仓库中**实际不存在**。
- **两个自动化门禁仍是占位** —— aux-01 命名检查与 aux-03 错误码一致性检查在 `ci.yml` 中仅 `echo`，`scripts/check_error_codes.sh` **未提供**。
- **生成脚本路径问题** —— 两个脚本均硬编码本机绝对路径；且 `gen_dd_aux.py` 的输出目录名（`aux`）与仓库实际目录名（`auxiliary`）**不一致**。
- **`Workflow-RACI-Full.md`（150 工程逐条 RACI）** —— 源文档标注「**可按需生成**」，当前**未随仓库提供**。
- **业务术语单源问题** —— 协议冻结时统一选 `conversation` 而非 `room` / `chat`，但语音侧 LiveKit 的 `Room` 概念仍存在，两套术语的映射边界**待明确**。
- **分支保护实际生效状态** —— §5.1 是配置说明文档，仓库 Settings 的实际状态需另行核对。

---

## 相关页面

[Project-Status](Project-Status) —— 决策快照与待决事项｜[Architecture](Architecture) —— 系统架构与代码现状｜[API-Protocol](API-Protocol) —— 协议冻结与帧定义｜[Data-Model](Data-Model) —— aux-02 数据字典的落地｜[Deployment](Deployment) —— K3s 部署与 deploy-dev 门禁｜[Observability](Observability) —— 监控指标｜[Voice-Subsystem](Voice-Subsystem) —— 语音子系统的 Phase 追溯｜[Roadmap-and-ADR](Roadmap-and-ADR) —— ADR 候选与版本路线｜[Contributing](Contributing) —— 贡献指南
