# 可观测性(Observability)

> IM1.0 的可观测性目标闭环:**Observe → Detect → Correlate → Diagnose → Alert → Recover**。
> 技术栈:Rust `tracing` 生态 + OpenTelemetry(OTel)标准层,后端 Grafana / Prometheus / Loki / Tempo,编排在 K3s。
>
> 相关页面:[Architecture](Architecture)、[Data-Model](Data-Model)、[API-Protocol](API-Protocol)、[Deployment](Deployment)

---

## 1. 现状分析(诚实版:什么真装了,什么是占位)

这一节必须区分**代码里真实存在的**和**文档里规划的**。

| 能力 | 状态 | 证据 |
|---|---|---|
| `tracing` 日志到 stdout | ✅ **已实装** | `crates/im-gateway/src/main.rs:71-76` 调用 `tracing_subscriber::fmt().with_env_filter(...)` |
| EnvFilter 级别控制 | ✅ **已实装** | 同上,读 `RUST_LOG`,fallback `"info"` |
| `/healthz` `/readyz` `/metrics` 路由 | ✅ **路由已实装** | `main.rs:193-195` |
| `/healthz` 实现 | ✅ **已实装** | `health.rs:10`,返回 `{"status":"ok"}` |
| `/readyz` 实现 | ⚠️ **占位 stub** | `health.rs:16` 直接返回 `{"status":"ready"}`,**不检查 PG / Valkey / NATS 连接**;注释写明「MVP: 只检查进程;V1 加上连接检查」 |
| `/metrics` Prometheus 端点 | ❌ **纯占位** | `health.rs:21-25` 返回一行注释文本 `# MVP: prometheus exporter not yet enabled (set IM_PROMETHEUS_BIND to enable)`,**没有 exporter,没有任何指标** |
| Prometheus / Loki / Tempo / Grafana | ❌ **未部署** | kustomization 只有 8 份业务 manifest,无 `im1-obs` 命名空间 |
| OTel Tracer / Meter / Exporter | ❌ **未实装** | workspace 依赖已锁定版本,但代码中无 `tracing_opentelemetry` / `opentelemetry` 调用 |
| `im-common::obs` 封装模块 | ❌ **未创建** | `Observability.md §6.1` 描述为设计,`crates/im-common/src/obs.rs` 实际不存在 |
| JSON 结构化日志 | ⚠️ **依赖已开,代码未用** | `Cargo.toml` 开了 `tracing-subscriber` 的 `json` feature,但 `main.rs` 用的是 `fmt()` 默认文本格式,未调 `.json()` |
| Metrics 中间件 | ❌ **未创建** | `Observability.md §6.2.2` 为设计稿 |
| sqlx span / query metric | ⚠️ **部分可用** | sqlx 自身会经 `tracing` 发 span,但无 exporter 时不出网 |

**一句话结论**:当前只有 **结构化的 tracing 日志 + 3 个健康检查端点** 是真的;`/metrics` 是返回一行注释的桩,整套 Metrics / Traces / Dashboard / 告警属于 `Observability.md` 的设计阶段成果,尚未落地。`Observability.md §1.4.3` 的原始判断是「日志 6/10、Metrics 1/10、Trace 1/10」,至今基本成立。

> 附带影响:`/readyz` 不校验依赖,意味着即使 DB 挂了 Pod 依然 Ready,`deploy-dev.yml` 的 smoke test 也**无法验证依赖健康** —— 它只 curl 两个恒返回 200 的端点。

---

## 2. 技术栈与版本踩坑

### 2.1 分层选型(`Observability.md §5`,6 条 ADR 全部 Accepted)

| 层 | 选型 | ADR | 理由 |
|---|---|---|---|
| 可视化 | **Grafana** | ADR-001 | 业界事实标准,多数据源关联强 |
| Metrics | **Prometheus**(短期)→ Mimir(长期) | ADR-002 | MVP 单机够用;日增 > 50GB 时迁移 |
| Logs | **Loki** | ADR-003 | 与 Grafana 原生集成 |
| Traces | **Tempo** | ADR-004 | 对象存储、无索引、低成本 |
| 标准层 | **OpenTelemetry** 强制 | ADR-005 | 业务代码不直接依赖具体后端 |
| 采集 | **OTel Collector(contrib)** | ADR-006 | 单 Collector 起步,后期改 Gateway+Agent |

H-6 决策文档(`decisions/H-6-observability-stack-options.md`,status: **Draft for PM Decision**)对 5 套 Stack 做了成本/维护/数据合规/1 人团队负担四维对比,推荐 Stack B(Slack + 自建 K3s)或 Stack D(Discord + Grafana Cloud)。**该决策尚未终审**,最终后端形态仍待确认。

### 2.2 Cargo.toml 版本踩坑记录(有价值的经验,务必保留)

这些都是 2026-08-26 为兼容 cargo 1.98 / rustc 1.98 做的升级,原始注释保留在 `Cargo.toml`:

**① sqlx 0.8.6 → 0.9.0**

```toml
# 2026-08-26 升级:0.8.6 → 0.9.0(0.8.x 无 0.8.7+ patch,0.8.6 在 cargo 1.98 + rustc
# 1.98 上 sqlx-macros-core 出现 E0220 "Output not found for F" + "cannot determine
# resolution for the derive macro Debug";0.9.0 (2026-05-21) 已修复)
sqlx = { version = "0.9", features = [ ... ] }
```

根因是 derive 宏在 1.98 上的类型推导崩了,且 0.8.x 没有可用的补丁版本可跳。

**② prometheus 0.13 → 0.14 + `default-features = false`**

```toml
# 2026-08-26 升级:0.13 → 0.14 + default-features = false(0.13.4 拉 protobuf 2.28.0,
# ... test target 必触发;0.14 (2026-03 发布) 仍 default-features = ["protobuf"] (protobuf 3.x),
# prometheus API,protobuf 不开 OK。V1 实装 metrics 时再启 protobuf feature)
prometheus = { version = "0.14", default-features = false }
```

关键点:0.13.4 会拖进 protobuf 2.28.0,在 cargo 1.98 上 codegen **爆栈,而且 test target 必触发**(意味着连 `cargo test` 都跑不了)。0.14 换成 protobuf 3.x 后关掉该 feature 即可 —— 只用 prometheus API 时不需要 protobuf。**V1 实装 metrics 时再评估是否重新开启**。

**③ async-nats 0.37 → 0.50**

0.37.0 在编译期触发 `STATUS_STACK_BUFFER_OVERRUN (0xc0000409)`;0.50.0(2026-07-20)稳定。默认 features 仍含 ring / jetstream / websockets / kv / object-store,NATS Secret Key 不变。`publisher.rs` 占位代码实装时需核对 0.50 的 API 命名空间。

**④ tracing-opentelemetry 锁 0.25**

```toml
# tracing ↔ OpenTelemetry bridge. 0.25 aligns with opentelemetry 0.24 (workspace).
# 0.26+ bumps to opentelemetry 0.25; lock to 0.25 until the rest of the stack moves.
tracing-opentelemetry = "0.25"
```

bridge 层的版本必须与 `opentelemetry` 大版本对齐,升级任一侧都会牵连另一侧,所以显式锁定。

**⑤ dashmap 被移除**

6.2.1 虽是最新 stable,但在 cargo 1.98 上 `Self::Output` 推导撞上 `IntoFuture`/`AsyncFnOnce`/`FnOnce` 报 5 处 E0223;仓库 0 处实际调用,直接移除。

完整 OTel 依赖组:`opentelemetry 0.24`、`opentelemetry_sdk 0.24`(feature `rt-tokio`)、`opentelemetry-otlp 0.17`(feature `grpc-tonic`)、`opentelemetry-semantic-conventions 0.16`、`tracing 0.1`、`tracing-subscriber 0.3`(`env-filter` + `json`)、`tracing-actix-web 0.7`。

---

## 3. Metrics

### 3.1 MVP 必接 5 项(`ImplementationSpec §9.1`)

| 指标名 | 类型 | 来源 | 单位 | 标签 |
|---|---|---|---|---|
| `im_active_connections` | Gauge | im-gateway | 个 | `env_id` |
| `im_message_latency_seconds` | Histogram | im-core(MessageService) | 秒 | `kind`, `env_id` |
| `im_message_delivery_latency_seconds` | Histogram | im-gateway(WS push) | 秒 | `env_id` |
| `im_connection_latency_seconds` | Histogram | im-gateway(TCP upgrade) | 秒 | `env_id` |
| `im_reconnect_rate` | Counter | im-gateway(WS close reason) | 次 | `reason`, `env_id` |

接入方式:由 `prometheus` crate 暴露 `/metrics`,**默认关闭**,设 `IM_PROMETHEUS_BIND=0.0.0.0:9100` 启用(当前代码尚未实现该绑定,见第 1 节)。

`BasicDesign §15` 记录的 MVP 落地子集为 `active_connections`、`message_latency`、`message_delivery_latency`、`connection_latency`、`reconnect_rate` 五项,与上表一致(命名前缀 `im_` 与否两处表述有差异,以 `ImplementationSpec §9.1` 的 `im_*` 为准)。

### 3.2 完整指标体系(`Observability.md §7`)

| 类别 | 前缀 | 关键指标 |
|---|---|---|
| Infrastructure | `node_*` | `node_cpu_seconds_total`、`node_memory_MemAvailable_bytes`、`node_filesystem_avail_bytes`、`node_network_*` |
| Container | `container_*` | `container_cpu_usage_seconds_total`、`container_memory_usage_bytes`、`kube_pod_container_status_running` |
| K8s | `kube_*` | `kube_pod_status_phase`、`kube_pod_container_status_restarts_total`、`kube_deployment_status_replicas_available` |
| HTTP RED | `http_server_*` | `http_server_request_total{method,path,status}`、`http_server_request_errors_total{method,path,error_code}`、`http_server_request_duration_seconds{method,path,status}`、`http_server_request_size_bytes`、`http_server_response_size_bytes`、`http_server_requests_in_flight` |
| WebSocket | `ws_*` | `ws_connection_active{room_type}`、`ws_connection_total`、`ws_connection_duration_seconds{close_reason}`、`ws_messages_received_total{op}`、`ws_messages_sent_total{op}`、`ws_message_publish_latency_seconds` |
| gRPC | `grpc_server_*` | `grpc_server_handled_total{service,method,code}`、`grpc_server_handled_duration_seconds`、`grpc_server_requests_in_flight` |
| USE | `process_*` / `tokio_*` | `process_cpu_seconds_total`、`process_resident_memory_bytes`、`process_open_fds`、`tokio_worker_threads` |
| Database | `db_*` / `pg_*` | `db_pool_connections{state}`、`db_query_duration_seconds{query_type}`、`pg_stat_database_deadlocks_total`、`pg_stat_database_blks_hit`、`pg_database_size_bytes` |
| LiveKit | `livekit_*` | `livekit_participants_active`、`livekit_packet_loss_ratio`、`livekit_join_duration_seconds` |

### 3.3 Cardinality 控制(`Observability.md §7.6`,关键风险)

标签值无限增长会直接把 Prometheus 撑爆,必须靠白名单:

| 标签 | 限制 |
|---|---|
| `path` | ≤ 1000 唯一值,必须 URL normalization(`/v1/users/{id}` 不展开) |
| `user_id` / `room_id` / `msg_id` | ❌ **禁止做 Metric 标签**,改走 Span(Trace) |
| `error_code` | ≤ 200(aux-03 错误码表) |
| `status` / `method` | ≤ 10 / ≤ 20 |

强制规则:业务代码提交 Metric 时标签必须取自受控白名单,否则 CI 阻断。

---

## 4. Logs

### 4.1 结构化规范(OBS-LOG-001)

每行一条 JSON,标准字段:

```json
{
  "timestamp": "2026-08-20T22:00:00.123Z",
  "level": "INFO",
  "service": "im-gateway",
  "version": "0.1.0",
  "environment": "dev",
  "instance": "im-gateway-7d8b9c-x7f2d",
  "trace_id": "abc123def456",
  "span_id": "789ghi",
  "request_id": "req-uuid",
  "module": "im_gateway::middleware",
  "event": "http_request",
  "error_code": "AUTH_TOKEN_EXPIRED",
  "message": "Token validation failed",
  "latency_ms": 45
}
```

必填字段:`timestamp`(RFC 3339)、`level`、`service`、`version`、`environment`、`instance`、`module`、`message`;业务 span 内必带 `trace_id` / `span_id`,请求维度必带 `request_id`(UUID v4);出错时带 `error_code`(取 aux-03 错误码表)。

> 现状差距:`main.rs` 当前输出的是 `tracing_subscriber::fmt()` **文本格式**,没有 `.json()`,也没有上述自定义字段。JSON 输出需在实装 `im-common::obs` 时切换。

### 4.2 级别约定

| 等级 | 场景 | MVP 占比目标 |
|---|---|---|
| ERROR | 影响业务的错误(5xx / 数据丢失) | < 1% |
| WARN | 需关注但不阻塞(重试 / 慢查询) | < 5% |
| INFO | 关键业务事件(登录 / 发消息) | 50–70% |
| DEBUG / TRACE | 调试(默认关闭) | 0% |

默认值 `info,sqlx=warn`(设计稿);代码里 fallback 为 `"info"`。

### 4.3 采样与保留

| 场景 | 采样率 |
|---|---|
| ERROR / WARN / INFO(关键业务) | 100% |
| INFO(高频) | 10% |
| DEBUG / TRACE | 0% |

| 日志保留 | ERROR 90 天,WARN / INFO 30 天,DEBUG / TRACE 不记录 |

---

## 5. Traces

**上下文传播(OBS-TRC-001,ADR-005)**:

```
traceparent: 00-{trace_id_32hex}-{span_id_16hex}-{flags_2hex}
```

- HTTP:W3C `traceparent` 头
- gRPC:`grpc-trace-bin` Metadata
- **WebSocket:没有 header**,必须在首个 `auth` 帧里手工携带 `trace_id`,SDK 解析后设置 Context —— 这是 ADR-005 的决定,也是 Phase 4 的主要风险点

**Span 命名**:

| 服务 | Span 名 |
|---|---|
| im-gateway | `http {method} {path}` / `ws {op}` |
| im-router | `gRPC {Service}.{Method}` |
| im-store | `db {operation} {table}` |
| sqlx | `postgres.query` |
| voice-svc | `livekit.{op}` |

**采样(OBS-TRC-002,ADR-006)**:ERROR span 100%、慢 span(> 1s)100%、入口 span(im-gateway)10%、内部 span 跟随父级、DEBUG 1%;由 Collector 的 `tail_sampling` processor 实现。

**标准 span 属性**:`service.name`、`service.version`、`deployment.environment`、`service.instance.id`、`k8s.pod.name`、`k8s.namespace.name`、`http.request.method`、`http.route`、`http.response.status_code`、`rpc.service`、`rpc.method`、`rpc.grpc.status_code`、`db.system`、`db.statement`(裁剪后)。

---

## 6. SLO / SLI

> ⚠️ `SRS §49` 明确声明:以下**全部为 Candidate Target,未经 Benchmark 验证,禁止当作已确认 SLA 使用**。

| SLO | SLI | 目标 |
|---|---|---|
| **可用性**(OBS-SLO-001) | 成功请求(非 5xx)/ 总请求 | 短期 99.0% → 中期(3 月)99.5% → 长期(6 月+)99.9% |
| **端到端延迟**(OBS-SLO-002) | gateway 收到请求 → WS 推送给目标用户 | 99% 的消息投递 ≤ 500ms |
| **错误率**(OBS-SLO-003) | 5xx / 总请求 | ≤ 0.5%(MVP)→ ≤ 0.1%(长期) |
| **WS 连接可用性**(OBS-SLO-004) | 在线连接数 / 过去 7d P95 峰值 | ≥ 95% |

`SRS §49` 的其他 Candidate:消息延迟 P50/P95/P99 = 50 / 150 / 400ms(同区域)、连接成功率 ≥ 99.5%、重连时间 < 2s、消息丢失率 0、重复率 0、顺序错误率 0、Presence 延迟 < 1s。

**Error Budget**:可用性 1% = 每月 7.2 小时不可用。消耗策略 —— 0–50% 正常发布;50–75% PR 双人 approve;75–90% 暂停新功能;90–100% 冻结发布。

---

## 7. Alerting

### 7.1 等级体系

| 等级 | 含义 | 响应时间 | 渠道 |
|---|---|---|---|
| Critical | 服务不可用 / 数据丢失 / SLO 严重突破 | 5 min | 电话 + Slack + 飞书 |
| High | 性能严重下降 / 部分功能异常 | 30 min | Slack + 飞书 |
| Warning | 潜在问题 / 资源接近阈值 | 4 h | Slack |
| Info | 状态变化 / 部署完成 | 异步 | Slack |

### 7.2 Critical 规则(OBS-ALT-002)

| 告警 | 触发 | 持续 | 处置 |
|---|---|---|---|
| API 错误率 > 5% | 5xx / 总数 > 5% | 1 min | 查 ERROR 日志的 `error_code`,定位服务 |
| API P99 延迟 > 2s | P99 > 2s | 2 min | 查慢 span,区分 DB / 资源 / 下游 |
| Pod 频繁重启 | `increase(kube_pod_container_status_restarts_total[5m]) > 3` | 持续 | `kubectl logs --previous` |
| DB 连接池耗尽 | pending > 0 且 acquire > 1s | 1 min | 查慢查询占连接,评估调大 `IM_DB_POOL_MAX_CONNECTIONS` |
| 数据库死锁 | `increase(pg_stat_database_deadlocks_total[5m]) > 0` | 1 min | 查 `pg_locks` |
| SLO 短期 Burn Rate > 14.4x | 1h 窗口 | — | 走 SLO 应急流程 |
| 磁盘 < 10% | 节点 / 数据库 | 5 min | 清理 / 扩容 |
| 服务不可达 | `kube_deployment_status_replicas_available == 0` | 1 min | 回滚或扩容 |

### 7.3 High / Warning 规则

| 级别 | 规则 | 持续 |
|---|---|---|
| High | API 错误率 > 1% | 5 min |
| High | API P99 > 500ms | 5 min |
| High | WS 连接数 < 预期 50% | 10 min |
| High | DB P95 查询 > 200ms | 5 min |
| High | 慢查询数 / min > 100 | 5 min |
| High | SLO 长期 Burn Rate > 1x(24h 窗口) | — |
| Warning | CPU 节点 > 70% / 内存 > 80% / 磁盘 < 20% | 30 min |
| Warning | 慢查询趋势 1h 增长 > 50% | 持续 |
| Warning | Error Budget 月耗 > 50% | 月度累计 |

### 7.4 元数据与抑制

每条告警必须带 `summary`、`description`、`severity`、`service`、`runbook_url`、`dashboard_url`、`silence_url`、`query`、`impact`、`recovery`。抑制策略:同告警 30 min 内静默;Pod 不可用时抑制其下游业务告警;SLO 短期 Burn Rate 触发时抑制同 SLO 的组件级告警。

Alertmanager 路由:`group_by: [alertname, service]`,`group_wait: 30s`,`group_interval: 5m`,`repeat_interval: 4h`;critical 走 `phone-pagerduty`(group_wait 10s、repeat 1h)。

> 现状:这些规则**目前只是设计稿**,`observability/alerts/` 目录不存在,Alertmanager 未部署。已生效的唯一通知通道是 `deploy-dev.yml` 的 `slackapi/slack-github-action`(部署结果通知)。

---

## 8. Dashboard 编号体系

`00` System Overview、`10` Infrastructure、`20` Kubernetes、`30` Application、`40` Database、`50` Middleware、`60` Network、`70` Performance、`80` Security、`90` SLA / SLO。

命名格式 `{number}-{area}-{subarea}-{purpose}`,如 `30-app-gateway-overview`、`40-db-postgres-pool`、`90-slo-availability-burn`。每个 Dashboard 必答 5 问:当前是否正常 / 哪里异常 / 什么时间开始 / 影响范围 / 下一步怎么定位。

---

## 9. 8 阶段实施路线(`Observability.md §20`)

| Phase | 周期 | 范围 | 风险 |
|---|---|---|---|
| 0 现状调查 | ✅ 已完成 | 本文档 v1.0 | — |
| 1 基础设施监控 | Week 1–2 | Prometheus + Grafana + node-exporter + kube-state-metrics;10/20/80 Dashboard;基础告警 | 低(零业务改动) |
| 2 应用 Metrics | Week 2–3 | `im-common::obs` SDK;各服务 `main()` 调 `obs::init`;中间件自动 RED 埋点;30 Dashboard | 中(引入 SDK,每服务 ~10 行) |
| 3 日志集中化 | Week 3–4 | Loki + Promtail;JSON 日志;字段标准化;Collector transform 脱敏;30d 保留 | 低 |
| 4 Distributed Trace | Week 4–5 | Tempo;tracing SDK;gRPC / WebSocket 传播;sqlx 自动 span;自适应采样 | 中(**WS 传播需手写**) |
| 5 Dashboard 完善 | Week 5–6 | 40 / 50 / 60 / 70 / 90 Dashboard | 低 |
| 6 Alert 完善 | Week 6–7 | SLO Burn Rate / DB / 网络告警;Alertmanager 路由 | 低 |
| 7 SLO 实施 | Week 7–8 | SLI recording rules;OpenSLO YAML;Error Budget 仪表盘;月度 review 流程 | 低 |
| 8 自动化运维 | Week 8+ | 自动 Runbook;ChatOps(飞书 / Slack);自愈;容量预测 | 中 |

总周期 8 周。Day 1 立即动作:创建 `im1-obs` 命名空间 → 加 `im-common::obs` → 部署 Prometheus + Grafana → 给 im-gateway 加真实 `/metrics` → 补 Runbook。

---

## 10. 安全与隐私

### 10.1 敏感数据屏蔽(OBS-LOG-002)

| 字段 | 处置 |
|---|---|
| `password` / `password_hash` | 全 `*` 屏蔽 |
| `token` / `access_token` / `refresh_token` | 全 `*` |
| `secret` / `api_key` | 全 `*` |
| `cookie` | 全 `*` |
| `credit_card` | 只留末 4 位 |
| 身份证号 | 只留地区码 |
| 手机号 | 中间 4 位 `*` |

实现层次:OTel Collector 的 `transform` processor 做正则替换;`BasicDesign §14.4.3` 另要求 tracing 层直接 filter 掉 `server_secret` 等字段名。

> **硬约束**:凭据(数据库口令、JWT 签名密钥、refresh pepper、MinIO access/secret key)**严禁打印到日志**。`secrets-template.yaml` 中的真实值只允许以 sealed-secrets 加密形态入库。

### 10.2 平台访问控制(OBS-SEC-001 / OBS-SEC-002)

Grafana 走 OIDC / GitHub OAuth SSO,角色分 Admin / Editor / Viewer,禁止默认 admin/admin,禁止公网访问(仅内网 / VPN)。NetworkPolicy 上 OTel Collector 放行 4317(OTLP gRPC)/ 4318(OTLP HTTP),Grafana 3000 仅放行内网 `10.0.0.0/8`。Prometheus 用 BasicAuth(写)+ 只读 Token(读),Loki / Tempo 用 API Key 限制写。多环境(dev / staging / prod)用独立 Grafana 工作区,数据**不混**存储。指标 / 日志中不得记录 PII / PHI。

### 10.3 性能开销预算(`OBS-REQ-008`)

CPU < 3%、内存 < 50MB / 服务、网络 < 5% 业务流量、P99 延迟增加 < 5%。手段:异步 + 批(批大小 512 / 超时 5s)+ 背压(Collector 不可达时丢旧保新)+ 指数退避最多 3 次重试。

---

## 11. 待补充

| 项 | 说明 |
|---|---|
| OTel Collector / Prometheus / Loki / Tempo / Grafana 的实际 manifest | `Observability.md §19` 只给了拓扑与 Helm 示意值,`observability/` 配置目录不存在 |
| `im-common::obs` 真实 API | `§6.1` 的 `init()` 代码是设计稿,`crates/im-common/src/obs.rs` 尚未创建 |
| `prometheus` crate 的 Registry / Encoder 用法 | 已锁定 0.14 + `default-features = false`,但无任何实例化代码 |
| H-6 最终选型 | 状态仍为 `Draft for PM Decision`,后端是自建还是 Grafana Cloud 未终审 |
| `/readyz` 依赖检查 + Runbook 清单 | `readyz` 恒返回 ready 不校验依赖;`observability/alerts/` 下的 runbook 路径均未创建 |
