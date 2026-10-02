# 部署指南(Deployment)

> IM1.0 是一个「嵌入式即时通信平台」:以 IM 即时通信为核心,游戏为首要垂直场景,向 AI 与工作场景扩展。
> 技术栈:Rust(actix-web 4)+ PostgreSQL 18.6 + sqlx 0.9 + NATS JetStream + Valkey + MinIO + LiveKit,编排在 K3s,CI/CD 用 GitHub Actions。
>
> 相关页面:[Architecture](Architecture)、[Data-Model](Data-Model)、[API-Protocol](API-Protocol)、[Observability](Observability)

---

## 1. 架构前提

| 维度 | 开发环境(dev,当前实际落地) | 生产集群(设计目标,未落地) |
|---|---|---|
| 集群形态 | 单节点 K3s(`im1-dev` 命名空间) | 3 节点以上(`OPS-NFR-001`) |
| 编排方式 | Kustomize,入口 `deploy/k3s/dev/kustomization.yaml` | Helm Chart(`deploy/k3s/im-platform-chart`)+ `values-production.yaml` |
| 命名空间 | `im1-dev` | `im-platform` |
| PostgreSQL | 裸 `Deployment` + PVC 20Gi | CloudNativePG Operator(ADR-012,Candidate) |
| 服务规模 | 仅 `im-gateway` 一个业务服务 | `im-gateway` / `im-core` / `im-presence` / `im-media` / `extension-runtime` / `web-dashboard` |
| Ingress | nginx-ingress(K3s 默认),host `im-dev.example.com` | per-tenant 子域 `gateway.{tenant}.example.com` |
| TLS | 不配(dev 走 HTTP) | cert-manager + Let's Encrypt |

**当前阶段定位**:仓库中已提交的是 **dev 单节点** manifest,它是本页所有命令的权威来源。`docs/Deployment-Runbook.md` 描述的 Helm / `im-platform` 路径属于生产设计,**尚未在仓库中实现**——两处冲突时以 `deploy/k3s/dev/*.yaml` 为准。

> ⚠️ **环境变量名不一致(已确认的实现缺口)**:manifest 注入的是 `IM_DATABASE_URL` / `IM_VALKEY_URL` / `IM_NATS_URL`,而 `crates/im-gateway/src/main.rs` 的启动失败提示要求 `IM_POSTGRES_URL`。以 manifest 为准,代码侧适配待补。

---

## 2. 依赖组件拓扑

```mermaid
graph LR
    Client[游戏客户端 / SDK] -->|HTTPS / WSS| Ingress[Ingress: im-gateway]
    Ingress --> GW[im-gateway<br/>Deployment 8080/9000]
    GW -->|SQL| PG[(PostgreSQL 18.6<br/>5432 + PVC 20Gi)]
    GW -->|Valkey 协议| VK[(Valkey 8<br/>6379)]
    GW -->|NATS 协议| NATS[(NATS JetStream<br/>4222 / 8222)]
    GW -.->|S3 协议<br/>MVP 未部署| MINIO[MinIO<br/>9000]
    NATS -.->|JetStream /data| NATSDisk[(emptyDir)]
```

| 组件 | 作用 | 部署方式 | 端口 | 数据持久化 |
|---|---|---|---|---|
| K3s 本体 | 容器编排 + Service + Ingress | 宿主机安装 / k3d | API `6443`,Ingress `80/443` | 无 |
| `postgres` | 主数据库,事实存储 | Deployment `postgres:18.6` + Service | `5432` | PVC `postgres-data` 20Gi(`ReadWriteOnce`) |
| `nats` | 事件总线 / 消息路由 | Deployment `nats:2.10-alpine`,`--jetstream` | `4222` 客户端 / `6222` 集群 / `8222` 监控 | `emptyDir`(重启丢消息,dev 可接受) |
| `valkey` | 缓存 / 限流令牌桶 / Presence | Deployment `valkey/valkey:8` | `6379` | 无(emptyDir 语义,无卷) |
| `im-gateway` | HTTP + WebSocket 网关 | Deployment + Service | `8080` HTTP / `9000` gRPC | 无(无状态) |
| `im-migrate` | 数据库迁移 | Job `im-migrate`,`ttlSecondsAfterFinished: 86400` | — | 无 |
| MinIO | S3 兼容媒体存储 | **dev manifest 中未部署** | `9000` | 待补充 |

> MinIO 仅出现在 `secrets-template.yaml` 的 `minio-endpoint` / `minio-access-key` / `minio-secret-key` 三个 key 里,kustomization 未包含任何 MinIO manifest。`BasicDesign §13` 与 `SRS §40` 都把它列为 IM Core 基线组件——**该组件在 dev 环境尚未落地**。

---

## 3. 部署流程(从零到可用)

### 步骤 0:部署前检查(Pre-flight)

按 `docs/deploy/k3s-dev-preflight-checklist.md` 的 5 块逐项确认:Docker daemon → kubectl/K3s → 镜像可达 → Secret 注入 → PVC 绑定。最小验收:

```bash
docker info                       # 5 秒内返回 Client + Server 段
kubectl cluster-info              # 5 秒内返回 https://127.0.0.1:6443
kubectl get nodes                # 至少 1 个 Ready
kubectl config current-context    # 必须是 K3s,不是 Docker Desktop / EKS / GKE
kubectl get storageclass         # K3s 默认有 local-path
```

### 步骤 1:准备 K3s

```bash
# 单节点开发集群(k3d)
k3d cluster create im1 --servers 1 --agents 2
# 或宿主机直接安装 K3s(单节点)
curl -sfL https://get.k3s.io | sh -
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

### 步骤 2:创建 namespace

```bash
kubectl create namespace im1-dev --dry-run=client -o yaml | kubectl apply -f -
# 或随 kustomize 一起创建(kustomization.yaml 首项即 namespace.yaml)
kubectl label namespace im1-dev env=dev app.kubernetes.io/part-of=im1.0 --overwrite
```

### 步骤 3:部署依赖组件

遵循「有状态依赖先于无状态应用」的顺序,避免应用启动时 CrashLoopBackOff:

```bash
kubectl apply -f deploy/k3s/dev/postgres.yaml -n im1-dev
kubectl apply -f deploy/k3s/dev/valkey.yaml   -n im1-dev
kubectl apply -f deploy/k3s/dev/nats.yaml     -n im1-dev
kubectl rollout status deployment/postgres -n im1-dev --timeout=5m
kubectl rollout status deployment/valkey   -n im1-dev --timeout=2m
kubectl rollout status deployment/nats     -n im1-dev --timeout=2m
```

### 步骤 4:配置 Secret

`secrets-template.yaml` 里全是 `REPLACE_ME` 占位符,**不要直接 apply**。dev 用 `kubectl create secret` 直注:

```bash
# postgres 凭据
kubectl create secret generic postgres-credentials -n im1-dev \
  --from-literal=username=im \
  --from-literal=password="$(openssl rand -hex 32)" \
  --from-literal=database=im1

# 应用配置(3 个 URL + minio + 双密钥 + pepper)
kubectl create secret generic im-core-env -n im1-dev \
  --from-literal=database-url="postgres://im:<password>@postgres:5432/im1" \
  --from-literal=valkey-url="redis://valkey:6379/0" \
  --from-literal=nats-url="nats://nats:4222" \
  --from-literal=minio-endpoint="http://minio:9000" \
  --from-literal=minio-access-key="REPLACE_ME" \
  --from-literal=minio-secret-key="REPLACE_ME" \
  --from-literal=jwt-signing-keys='[{"kid":"v1","key":"'"$(openssl rand -hex 32)"'"}]' \
  --from-literal=refresh-token-pepper="$(openssl rand -hex 32)"

# 每个 environment 一份 server_secret(MVP 只有 1 个 env = production)
kubectl create secret generic im-env-production -n im1-dev \
  --from-literal=server_secret="$(openssl rand -hex 32)"
```

生产走 sealed-secrets:`kubeseal --format yaml < secret.yaml > sealed-secret.yaml` 后提交加密版本,controller 自动解密。

### 步骤 5:跑数据库迁移

```bash
kubectl apply -f deploy/k3s/dev/migrate-job.yaml -n im1-dev
kubectl wait --for=condition=complete job/im-migrate -n im1-dev --timeout=2m
kubectl logs -n im1-dev job/im-migrate
```

本地开发也可以直接跑:

```bash
sqlx migrate run --database-url "$IM_DATABASE_URL"
```

### 步骤 6:起 im-gateway

```bash
kubectl apply -f deploy/k3s/dev/im-gateway.yaml -n im1-dev
kubectl apply -f deploy/k3s/dev/ingress.yaml   -n im1-dev
kubectl rollout status deployment/im-gateway -n im1-dev --timeout=5m
```

`im-gateway.yaml` 自带两个 initContainer:先 `pg_isready` 轮询等数据库,再跑一次 `sqlx migrate run`,所以即使不单独跑第 5 步也能启动。

### 步骤 7:验证

```bash
kubectl get all -n im1-dev                       # 4 个 Pod Running + 1 Job Complete + 4 个 Service
kubectl get pvc -n im1-dev                       # postgres-data Bound
kubectl exec -n im1-dev deploy/postgres -- psql -U im -d im1 -c '\dt'   # 列出 14 张表

# 集群内探针(port-forward,与 deploy-dev.yml 的 smoke test 同法)
kubectl port-forward -n im1-dev svc/im-gateway 18080:8080 &
curl -sf http://localhost:18080/healthz | jq .
curl -sf http://localhost:18080/readyz  | jq .
kill %1
```

一键式(CI 用的就是这条):

```bash
kubectl apply -k deploy/k3s/dev/ -n im1-dev
```

---

## 4. 配置项与密钥

### 4.1 启动期环境变量

`DetailedDesign.md §10` 定义 23 个变量,`ImplementationSpec §1` 统计为 27 个(必填 9 + 可调 15 + 可观测 3)——**两处计数不一致,以 ImplementationSpec 的 27 为准**。下表为已验证存在的变量:

| 变量 | 必填 | 校验规则 | 来源 |
|---|---|---|---|
| `IM_DATABASE_URL` | ✅ | 启动时 ping 一次,失败则 exit | `ImplementationSpec §6.2` |
| `IM_JWT_SIGNING_KEYS` | ✅ | JSON 数组,每项 `{kid, key: hex(64)}`,≥1 项 | 同上 |
| `IM_SERVER_SECRETS` | ✅ | JSON map,key 为 UUID,value 为 hex(64) | 同上 |
| `IM_REFRESH_TOKEN_PEPPER` | ✅ | hex(64) | 同上 |
| `IM_HTTP_PORT` / `IM_GRPC_PORT` | ✅ | 1–65535(默认 8080 / 9000) | 同上 + manifest |
| `IM_ENV` | — | ∈ {`dev`, `staging`, `prod`},默认 `dev` | 同上 |
| `IM_LOG_LEVEL` | — | ∈ {trace, debug, info, warn, error} | 同上 |
| `IM_WS_HEARTBEAT_TIMEOUT_SECONDS` | — | 必须 > `IM_WS_PING_INTERVAL_SECONDS`(默认 60 > 30) | 同上 |
| `IM_RATE_LIMIT_*` | — | ≥ 1 | 同上 |
| `IM_MESSAGE_MAX_SIZE_BYTES` | — | 1024 ≤ x ≤ 1048576(默认 64KB) | 同上 |
| `IM_DB_POOL_MAX_CONNECTIONS` | — | 1 ≤ x ≤ 200 | 同上 |
| `IM_PROMETHEUS_BIND` | — | 默认关闭;设为 `0.0.0.0:9100` 启用 exporter | `ImplementationSpec §1299` |
| `IM_ACCESS_TOKEN_TTL_SECONDS` | — | 默认 15min(Candidate) | `BasicDesign §16` |

加载顺序:`IM_ENV` 选配置文件 → `.env`(仅 dev)→ 环境变量覆盖 → 校验必填 → 缺失则 `process::exit(78)`。

### 4.2 K3s Secret Key(10 个)

| Secret | Key | 注入变量 |
|---|---|---|
| `postgres-credentials` | `username` / `password` / `database` | PG 容器 `POSTGRES_*` |
| `im-core-env` | `database-url` | `IM_DATABASE_URL` |
| `im-core-env` | `valkey-url` | `IM_VALKEY_URL` |
| `im-core-env` | `nats-url` | `IM_NATS_URL` |
| `im-core-env` | `minio-endpoint` / `minio-access-key` / `minio-secret-key` | `IM_MINIO_*` |
| `im-core-env` | `jwt-signing-keys` | `IM_JWT_SIGNING_KEYS` |
| `im-core-env` | `refresh-token-pepper` | `IM_REFRESH_TOKEN_PEPPER` |
| `im-env-production` | `server_secret` | 加载入 `IM_SERVER_SECRETS` map(不直接注入) |

> ⚠️ `im-gateway.yaml` 的 migrate initContainer 从 `postgres-credentials` 取 `database-url` key,但该 Secret 只定义了 `username`/`password`/`database` —— **该 key 不存在,initContainer 会因缺 key 而失败**。`migrate-job.yaml` 用的才是正确的 `im-core-env` / `database-url`。以 `migrate-job.yaml` 为准。

### 4.3 密钥轮换流程(`BasicDesign §14.4.2`,呼应 `SEC-NFR-003`)

```bash
openssl rand -hex 32    # 生成新密钥,写入新 key,不覆盖旧的 v1
```

1. 生成新密钥 → 写入新 Secret Key(如 `jwt_signing_keys` 的第 2 项 `kid=v2`),不覆盖 v1;
2. 应用层支持双密钥校验(Key ID 嵌入 JWT `kid` 头);
3. 调 `POST /v1/internal/auth/rotate-start` 通知游戏服务器改用 v2 签发;
4. **观察期 7 天**:监控 Token 流量分布,v1 占比 < 1% 再继续;
5. 下线 v1,移除配置;
6. 归档审计:`audit_logs` 写入 `action=secret_rotation`。

密钥访问控制:`Dockerfile` 以 `USER 1000:1000` 非 root 运行;密钥永不写入日志、永不进 Git(`.gitignore` 含 `.env*`)。

---

## 5. 数据库迁移

机制:sqlx `migrate run`,迁移目录 `migrations/`,每个脚本一份 SQL,已应用版本记在 `_sqlx_migrations` 表。

| 序号 | 文件 |
|---|---|
| 0001 | `0001_create_tenants_games_environments.sql` |
| 0002 | `0002_create_users_device_sessions.sql` |
| 0003 | `0003_create_friend_requests_and_friendships.sql` |
| 0004 | `0004_create_conversations_sequences_members_dm_pairs.sql` |
| 0005 | `0005_create_messages_reactions.sql` |
| 0006 | `0006_create_audit_logs.sql` |
| 0007 | `0007_add_users_username_password.sql` |

共 **7 个脚本**,最终产出 14 张表。

> ⚠️ `k3s-dev-preflight-checklist.md §6` 与 `ImplementationSpec` 仍写「6 个 migration(0001-0006)」——`0007` 是后加的,两处文档未同步。以磁盘实际为准。

`migrate-job.yaml` 用法要点:`backoffLimit: 3`、`restartPolicy: OnFailure`、initContainer 轮询 `pg_isready` 等库、`ttlSecondsAfterFinished: 86400`(完成 24h 后自动清理日志查询窗口)。镜像 `docker/im-migrate.Dockerfile` 只装 `sqlx-cli` 并 `COPY migrations /migrations`,`WORKDIR /migrations`,`ENTRYPOINT ["sqlx"] CMD ["migrate", "run"]`。

---

## 6. CI/CD

| Workflow | 文件 | 触发条件 | Job 数 |
|---|---|---|---|
| CI | `.github/workflows/ci.yml` | `push` 到 main / 对 main 的 `pull_request` | 4 |
| Deploy Dev | `.github/workflows/deploy-dev.yml` | `push` 到 main / `workflow_dispatch`(带 `skip_smoke` 输入) | 1 |
| Release | `.github/workflows/release.yml` | `push` tag `v*.*.*` | 2 |

### 6.1 ci.yml(4 个 job)

全局 `RUSTFLAGS: "-D warnings"`、`RUST_BACKTRACE: 1`。

| Job | 关键步骤 |
|---|---|
| `lint` | `cargo fmt --all -- --check`;`cargo clippy --workspace --all-targets --locked -- -D warnings` |
| `test-unit` | 起 `postgres:18.6` service,`cargo test --workspace --lib --no-fail-fast` |
| `test-integration` | 装 `sqlx-cli --version '^0.8' --no-default-features --features rustls,postgres --locked`;`sqlx migrate run`;`cargo test --workspace --no-fail-fast` |
| `sast` | `cargo audit`;错误码一致性检查(占位,人工 review);semgrep(`p/rust`, `p/security-audit`, `p/secrets`, `p/owasp-top-ten`) |

> ⚠️ `ci.yml` 与 `im-migrate.Dockerfile` 都固定 `sqlx-cli '^0.8'`,而 workspace 依赖已升到 **sqlx 0.9**。该版本锁与升级记录不一致,需确认后再改(以 YAML 现状为准)。

### 6.2 deploy-dev.yml(1 个 job `deploy`)

`concurrency.group: deploy-dev`、`cancel-in-progress: false`(部署期间不取消)。`environment: dev`。

1. checkout → 2. 用 `secrets.KUBECONFIG_DEV` base64 解码写入 `~/.kube/config` → 3. 检查 secret 模板(发现占位符则跳过 apply 并提示用 sealed-secret)→ 4. `kubectl apply -k deploy/k3s/dev/` + 4 个 `kubectl rollout status`(postgres 5m / valkey 2m / nats 2m / im-gateway 5m)→ 5. 触发迁移 Job → 6. Smoke test(仅 `push` 且未勾 `skip_smoke`):等 Pod ready → port-forward 18080 → curl `/healthz` 与 `/readyz` → 7. Slack 通知(`secrets.SLACK_WEBHOOK`,`if: always()`)。

### 6.3 release.yml(2 个 job)

| Job | 内容 |
|---|---|
| `build-and-push` | matrix 3 镜像(`im-gateway` / `im-core` / `im-migrate`)→ `docker/login-action` 登录 GHCR → `docker/build-push-action@v5`,context=`.`,`cache-from: type=gha`,`cache-to: type=gha,mode=max`,`provenance: false`,`sbom: false`;打两个 tag:`im1.0-{name}:{ref_name}` 与 `:latest` |
| `release-notes` | 依赖 `build-and-push`,`needs` 阻塞;用 `git log` 生成变更写入 `$GITHUB_STEP_SUMMARY`,再 `softprops/action-gh-release@v1` 建 Release |

---

## 7. 扩缩容指引

| 服务 | 扩容触发信号 | 操作 |
|---|---|---|
| `im-gateway` | `active_connections` 接近单 Pod 上限(**阈值待压测确定**,`POC-01`) | `kubectl scale deploy/im-gateway -n im1-dev --replicas=N`;V1 上 HPA(按连接数) |
| `postgres` | 连接数 / QPS 接近上限 | 优先垂直扩容;水平读副本 V1+ 评估,MVP 不预设 |
| `nats` / `valkey` | 无状态,可直接 scale | `kubectl scale deploy/nats -n im1-dev --replicas=N` |

约束:`postgres` 是**有状态**的,`replicas: 1`;`valkey` 有明确资源上限(requests 128Mi/100m,limits 256Mi),`im-gateway` 为 requests 256Mi/200m、limits 512Mi/1000m。K3s 单节点下多副本不提供真正的节点级容灾。

---

## 8. 故障排查

| 现象 | 可能原因 | 排查命令 | 处置 |
|---|---|---|---|
| `ImagePullBackOff` | GHCR 不可达 / tag 不存在 / 无拉取凭据 | `kubectl describe pod -n im1-dev -l app=im-gateway \| grep -A5 Failed`;`docker pull <image>` | 确认 tag 存在;private GHCR 需在 ServiceAccount 挂 `imagePullSecrets` |
| Pod `Pending` + PVC `FailedBinding` | 无默认 StorageClass 或磁盘不足 | `kubectl get storageclass`;`kubectl describe pvc postgres-data -n im1-dev`;`df -h /var/lib/rancher/k3s/storage` | 指定 `storageClassName: local-path`;清理磁盘 |
| Pod `CreateContainerConfigError` | Secret 缺 key | `kubectl get secret -n im1-dev`;对比第 4.2 节 key 清单 | 补齐缺失 key |
| `im-migrate` Job 失败 | 连不上库 / Secret key 缺失 | `kubectl logs -n im1-dev job/im-migrate` | 确认 `im-core-env` 有 `database-url`;检查 `postgres` Pod Ready |
| `im-gateway` CrashLoopBackOff | 配置缺失 → `exit(78)`;或 DB 连不上 | `kubectl logs -n im1-dev deploy/im-gateway --previous`;`kubectl describe pod -n im1-dev -l app=im-gateway` | 按启动日志的 hint 补 `IM_DATABASE_URL` 等必填项 |
| WebSocket 连上就断 | Ingress 超时过短 | `kubectl logs -n im1-dev -l app=traefik` 或 ingress controller 日志 | manifest 已设 `proxy-read-timeout: 3600`,确认 ingress controller 为 nginx |
| 请求 404 / 503 | Ingress host 未解析 | `kubectl get ingress -n im1-dev`;本地用 port-forward 验证 | 配置 `/etc/hosts` 指向 `im-dev.example.com` |
| 消息延迟升高 | DB 写入变慢 / 资源瓶颈 | `kubectl top pods -n im1-dev`;DB 侧查 `pg_stat_activity` 慢查询与锁等待 | 先看是 CPU/内存饱和还是 SQL 慢 |
| `docker` CLI 全线超时 | Docker Desktop WSL2 bridge 损坏(`\\.\pipe\dockerDesktopLinuxEngine` 未生成) | `docker info`;`wsl -l -v`;诊断脚本 `scripts/diag-docker-bridge.ps1` | 见第 9 节已知问题 |

---

## 9. 灾难恢复演练清单(MVP 最小集,对应 `SRS §41`)

- [ ] **每周**:验证 PostgreSQL 备份可恢复性 —— 恢复到隔离环境并校验数据完整性(不是只确认备份文件存在)
- [ ] **每季度**:K3s 节点故障演练 —— 强制下线 1 个节点,验证 Pod 重调度与服务恢复(`POC-08`)
- [ ] **定期**:MinIO 多副本 / 纠删码配置检查(`mc admin info`)
- [ ] NATS / PostgreSQL 故障切换验证(`POC-09`),确认消息丢失数为 0

RPO / RTO 数值目前是 **Candidate**,需完成第一轮演练后回填 `SRS §49`。本手册不预先承诺未经验证的数字。

---

## 10. 已知问题

### 10.1 F-1 Docker Desktop Daemon Bridge(Blocker,影响 dev 部署链路)

现象:Windows 侧 `docker ps` 2 分钟超时,但 Docker Desktop 进程已启动、WSL `docker-desktop` distro 处于 Running。

根因:`com.docker.service`(Manual 启动、当前 Stopped)没起来 → named pipe `\\.\pipe\dockerDesktopLinuxEngine` 未生成 → Windows 端 CLI 无法与 WSL2 内的 daemon 通信。**WSL distro Running ≠ daemon pipe 就绪**。

已失败的自动化尝试(不再重试):`Start-Service com.docker.service`(权限/注册表问题)、直接拉起 Docker Desktop 等 90s、`wsl -d docker-desktop -- docker ps`(WSL2 后端禁止)、切 `DOCKER_HOST` 到 default context。

人工修复路径:退出全部 docker/Docker 进程 → 等 10s → 从开始菜单重启 Docker Desktop → 等托盘图标变绿(首次 1–2min,日常 30–60s)→ 跑 `pwsh scripts/diag-docker-bridge.ps1`,预期 `[OK] Docker daemon 已就绪`、exit code 0。

WBS 影响:F-1 阻塞 F-2(K3s dev namespace)→ 顺延 F-3(CI deploy-dev)与 F-4;**B-1 不受影响**,因 WSL Ubuntu 上 PostgreSQL 18.6 已在 `127.0.0.1:5432` 运行,`migrations/*.sql` 可在 WSL 内直接执行。

### 10.2 其他待办

- **Ingress 仍是 nginx**:manifest 用 `ingressClassName: nginx` + `nginx.ingress.kubernetes.io/*` 注解。已知计划改为 envoy 独立 Deployment(不用 istio sidecar),但当前 manifest 未改。
- **MinIO 未部署**:三个 secret key 已就位,缺对应 workload。
- **文档与实现漂移**:migration 数量(6 vs 7)、环境变量计数(23 vs 27)、sqlx-cli 版本锁(0.8 vs 0.9)、`IM_DATABASE_URL` vs 代码里的 `IM_POSTGRES_URL`。
- **Monitor / HPA / NetworkPolicy**:MVP 均未启用,`Platform-Specifics §7` 记录 MVP 阶段「监控: K8s 自带(无 metrics);日志: kubectl logs;Trace: 无;告警: 无」。
