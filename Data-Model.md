# 数据模型

> **信息来源**：`migrations/0001_*.sql` ~ `migrations/0007_*.sql`（**唯一权威来源**）、`docs/BasicDesign.md` §4/§5/§14.3、`docs/DetailedDesign.md` §6/§8、`docs/templates/04-detailed-design/auxiliary/aux-02-data-dictionary.md`。本文档的字段、约束、索引一律以 SQL 实际内容为准；上游文档与 SQL 冲突时**以 SQL 为准**。

IM1.0 的数据落在 PostgreSQL（事实存储），共 **14 张表**，由 7 个 `sqlx migrate` 脚本自下而上建立。所有主键为 `UUID DEFAULT gen_random_uuid()`（迁移 0001 启用 `pgcrypto` 扩展），时间戳一律 `TIMESTAMPTZ DEFAULT now()`。

---

## 迁移分层演进

| 脚本 | 层次 | 引入的表 | 关键内容 |
|---|---|---|---|
| `0001_create_tenants_games_environments.sql` | 租户骨架 | `tenants`、`games`、`environments` | 启用 `pgcrypto`；建立三级租户层次；定义共享触发器函数 `set_updated_at()` 并挂到 `environments` |
| `0002_create_users_device_sessions.sql` | 身份 | `users`、`device_sessions` | 环境级用户；`(environment_id, external_identity)` 唯一以支撑身份桥接；Refresh Token 哈希绑定 |
| `0003_create_friend_requests_and_friendships.sql` | 关系链 | `friend_requests`、`friendships` | 好友申请单与好友/拉黑关系；复用 0001 的 `set_updated_at()` 触发器 |
| `0004_create_conversations_sequences_members_dm_pairs.sql` | 会话 | `conversations`、`conversation_sequences`、`dm_pairs`、`conversation_members` | 会话主表 + 序号分配器 + DM 去重对 + 成员与已读游标 |
| `0005_create_messages_reactions.sql` | 消息 | `messages`、`message_reactions` | 消息主体（Sequence、幂等键、自引用回复、状态机）；表情回应 |
| `0006_create_audit_logs.sql` | 审计 | `audit_logs` | append-only 审计流水；预留按时间 RANGE 分区（MVP 不分区） |
| `0007_add_users_username_password.sql` | 身份增补 | *（无新表）* | `ALTER TABLE users` 增 `username` / `password_hash`，含 DB 层字符集正则与 partial 唯一索引 |

演进路径是**先立租户与身份骨架，再叠加关系链、会话、消息，最后补审计与账号体系**：每层只依赖已存在的下层表，不做前向引用。

---

## 14 张表总览

14 张表按迁移引入顺序分组：0001 租户骨架（`tenants` / `games` / `environments`）→ 0002 身份（`users` / `device_sessions`）→ 0003 关系链（`friend_requests` / `friendships`）→ 0004 会话（`conversations` / `conversation_sequences` / `dm_pairs` / `conversation_members`）→ 0005 消息（`messages` / `message_reactions`）→ 0006 审计（`audit_logs`）→ 0007 身份增补（无新表）。

---

## 逐表详解

### 1. `tenants` — 平台客户

租户是最外层隔离单元，SRS UC-08 要求租户 A 与租户 B 的数据、配额、密钥完全独立。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 业务字段 | `name TEXT NOT NULL CHECK (length(name) <= 128)` |
| 时间 | `created_at TIMESTAMPTZ NOT NULL DEFAULT now()` |
| 外键 | 无（根节点） |
| 索引 | 无 |

### 2. `games` — 租户下的游戏

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 外键 | `tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT` |
| 业务字段 | `name TEXT NOT NULL CHECK (length(name) <= 128)` |
| 唯一 / 索引 | `UNIQUE (tenant_id, name)`（同租户下游戏名不重复）；`idx_games_tenant_id (tenant_id)` |

`ON DELETE RESTRICT` 意味着租户下存在游戏时不允许删除租户，把删除风险挡在应用层之外。

### 3. `environments` — 运行环境与运行期配置

`settings JSONB` 是整个平台的**运行期配置中枢**，承载 `docs/BasicDesign.md` §14.3 定义的 9 项参数（`friend_system_enabled`、`rate_limit.send_message.per_min`、`rate_limit.guest_register.per_hour`、`message.recall_window_seconds`、`message.retention_days.dm|group|channel`、`voice.enabled`、`audit.detailed`）。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 外键 | `game_id UUID NOT NULL REFERENCES games(id) ON DELETE RESTRICT` |
| 业务字段 | `name TEXT NOT NULL CHECK (name IN ('production', 'staging', 'test'))`；`settings JSONB NOT NULL DEFAULT '{}'` |
| 唯一约束 | `UNIQUE (game_id, name)` |
| 结构约束 | `chk_environments_settings_is_object CHECK (jsonb_typeof(settings) = 'object')` |
| 索引 | `idx_environments_game_id (game_id)` |
| 触发器 | `trg_environments_before_update` → `set_updated_at()` 自动维护 `updated_at` |

枚举值限定为三档环境，是**用数据库约束代替应用层分支**的写法。

### 4. `users` — IM 身份

一张表同时承载正式用户（`kind='user'`，有 `external_identity`）与 Guest（`kind='guest'`，`external_identity` 必为 NULL），实现游戏身份桥接。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 外键 | `environment_id UUID NOT NULL REFERENCES environments(id) ON DELETE RESTRICT` |
| 业务字段 | `kind TEXT NOT NULL CHECK (kind IN ('user','guest'))`；`external_identity JSONB`；`state TEXT NOT NULL DEFAULT 'active' CHECK (state IN ('active','banned','suspended','deleted'))`；`display_name TEXT CHECK (length(display_name) <= 64)` |
| 唯一约束 | `uniq_users_env_extid UNIQUE (environment_id, external_identity)` |
| 账号字段（0007） | `username TEXT CHECK (username IS NULL OR (length(username) BETWEEN 3 AND 64 AND username ~ '^[a-zA-Z0-9_-]+$'))`；`password_hash TEXT CHECK (password_hash IS NULL OR length(password_hash) <= 256)` |
| 索引 | `idx_users_environment_id (environment_id)`；`idx_users_state (state) WHERE state != 'active'`（partial，只索引非正常态）；`uniq_users_env_username UNIQUE (environment_id, username) WHERE username IS NOT NULL`；`idx_users_username (username) WHERE username IS NOT NULL` |

**关键取舍一**：`external_identity` 的唯一约束**刻意不用** `NULLS NOT DISTINCT`——若使用，PG 15+ 会把所有 Guest 的 NULL 视为相等，从而阻断多个 Guest 共存。0002 迁移注释明确记录了这条自审修复。

**关键取舍二**：`username` 唯一性做成 **partial 索引**（`WHERE username IS NOT NULL`）而非表级 UNIQUE，与 `uniq_users_env_extid` 保持同一套「NULL 视为 distinct」的风格，允许 Guest 与外部身份用户共存。字符集 `[a-zA-Z0-9_-]` 与长度 3–64 由 **DB 层正则强制**（不是应用层），理由是「DB 是真理之源，防止应用层漏掉」；64 的上限是为 V1+ 企业 SSO UPN/DN 预留的空间。

### 5. `device_sessions` — 设备会话

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`；`user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE` |
| 业务字段 | `device_fingerprint TEXT CHECK (length(device_fingerprint) <= 256)`；`refresh_token_hash TEXT NOT NULL`（argon2 hash + pepper）；`revoked_at TIMESTAMPTZ` |
| 唯一约束 | `uniq_device_sessions_active_refresh UNIQUE (user_id, refresh_token_hash)` |
| 索引 | `idx_device_sessions_user_id (user_id)`；`idx_device_sessions_revoked_at (revoked_at) WHERE revoked_at IS NULL`（partial，只索引活跃会话） |

同一 `device_fingerprint` 不做唯一约束 —— 允许多端同时在线，Token 校验与续期彼此独立。

### 6. `friend_requests` — 好友申请单

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 外键 | `environment_id → environments(id) ON DELETE RESTRICT`；`sender_id` / `recipient_id` → `users(id) ON DELETE CASCADE` |
| 业务字段 | `state TEXT NOT NULL DEFAULT 'pending' CHECK (state IN ('pending','accepted','rejected','expired'))` |
| 唯一约束 | `UNIQUE (environment_id, sender_id, recipient_id)` |
| 自检约束 | `CHECK (sender_id <> recipient_id)` —— 禁止自己加自己 |
| 索引 | `idx_friend_requests_recipient (recipient_id, state) WHERE state = 'pending'`（partial，服务「我的申请」收件箱）；`idx_friend_requests_sender (sender_id, state)` |
| 触发器 | `trg_friend_requests_before_update` → `set_updated_at()` |

**已知局限（迁移注释自记）**：该 UNIQUE 跨所有 `state` 生效，意味着**同一对用户只能发一次申请**，被拒后无法重发。若产品要求「被拒可重发」，需改为 `partial UNIQUE WHERE state='pending'`。0003 注释标注为「编码前向 PM 确认」，**该确认结果为 `待补充`**。

### 7. `friendships` — 好友与拉黑

采用**复合自然主键**，没有代理主键 `id`，以数据库层面直接保证关系不重复。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `PRIMARY KEY (environment_id, user_id, friend_id)` |
| 外键 | `environment_id → environments(id) ON DELETE RESTRICT`；`user_id` / `friend_id` → `users(id) ON DELETE CASCADE` |
| 业务字段 | `state TEXT NOT NULL CHECK (state IN ('accepted','blocked'))`；`created_at` |
| 自检约束 | `CHECK (user_id <> friend_id)` |
| 索引 | `idx_friendships_user (user_id, state)` |

`blocked` 与 `accepted` 复用同一张表，**拉黑是好友关系的一种状态而非独立表**。`user_id` / `friend_id` 是有向的：拉黑与被拉黑各存一行，语义由 `state` 区分。

### 8. `conversations` — 会话主表

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`；`environment_id UUID NOT NULL REFERENCES environments(id) ON DELETE RESTRICT` |
| 业务字段 | `kind TEXT NOT NULL CHECK (kind IN ('dm','group','channel','system','broadcast'))`；`metadata JSONB NOT NULL DEFAULT '{}'` |
| 唯一 / 索引 | `UNIQUE` 之外靠 `chk_conversations_metadata_is_object CHECK (jsonb_typeof(metadata) = 'object')` 保证结构；`idx_conversations_environment_id (environment_id, created_at DESC)` |

`metadata` 是**唯一的扩展点**，命名空间约定为 `game.*` / `ai.*` / `work.*`。Core **不解释**这些键的语义，Game Extension 写入 `game.type` / `game.game_id` / `game.external_group_id` 等。迁移 0004 注释与 SRS §9 同时强调：`conversations` 与 `messages` 表中**严禁出现游戏专有字段**。

### 9. `conversation_sequences` — 序号分配器

整个数据模型中最轻量的一张表，一行对应一个会话。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `conversation_id UUID PRIMARY KEY REFERENCES conversations(id) ON DELETE CASCADE` |
| 业务字段 | `next_sequence BIGINT NOT NULL DEFAULT 1 CHECK (next_sequence >= 1)` |

会话删除时序号分配器随之级联删除。它是**纯运行期计数器**，无业务语义独立价值。

### 10. `dm_pairs` — 私聊唯一对

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `PRIMARY KEY (environment_id, user_a, user_b)`；`user_a` / `user_b` → `users(id) ON DELETE CASCADE`；`environment_id` → `environments(id) ON DELETE RESTRICT`；`conversation_id → conversations(id) ON DELETE CASCADE` |
| 唯一约束 | `UNIQUE (conversation_id)` —— 一个会话最多对应一个 DM 对 |
| 规范化约束 | `CHECK (user_a < user_b)` —— 强制 UUID 字典序排序 |
| 索引 | `idx_dm_pairs_conversation (conversation_id)` |

`CHECK (user_a < user_b)` 是**在数据库层消除 (A,B) 与 (B,A) 两种写法**，配合主键即可在并发下彻底杜绝重复私聊会话。

### 11. `conversation_members` — 会话成员与已读游标

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `PRIMARY KEY (conversation_id, user_id)`；两者均 `ON DELETE CASCADE`（指向 `conversations` / `users`） |
| 业务字段 | `role TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('owner','admin','member'))`；`joined_at`；`last_read_sequence BIGINT NOT NULL DEFAULT 0 CHECK (last_read_sequence >= 0)` |
| 索引 | `idx_conversation_members_user_id (user_id)` —— 专门服务「我的会话列表」查询 |

`last_read_sequence` 初始为 `0`（早于任何合法消息序号 `>= 1`），是客户端增量同步的锚点。

### 12. `messages` — 消息主体

数据模型的核心表，承载顺序性、幂等性、状态机三项关键语义。

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 外键 | `conversation_id → conversations(id) ON DELETE CASCADE`；`sender_id → users(id) ON DELETE SET NULL`；`reply_to → messages(id) ON DELETE SET NULL`（自引用） |
| 业务字段 | `sequence BIGINT NOT NULL CHECK (sequence >= 1)`；`kind TEXT NOT NULL CHECK (kind IN ('text','image','file','sticker','system','custom'))`；`content JSONB NOT NULL`；`idempotency_key TEXT NOT NULL CHECK (length(idempotency_key) <= 128)`；`state TEXT NOT NULL DEFAULT 'sent' CHECK (state IN ('sent','delivered','read','recalled','deleted'))`；`created_at`；`edited_at` |
| 唯一约束 | `UNIQUE (conversation_id, sequence)`；`uniq_messages_idem UNIQUE NULLS NOT DISTINCT (conversation_id, sender_id, idempotency_key)` |
| 索引 / 结构 | `idx_messages_conversation_seq (conversation_id, sequence)`（核心查询路径）；`chk_messages_content_is_object CHECK (jsonb_typeof(content) = 'object')` |

- `sender_id` 允许 NULL（系统消息），且 `ON DELETE SET NULL` 保证用户注销后历史消息不被连带删除。
- `reply_to` 自引用且 `ON DELETE SET NULL`，被回复消息删除后引用置空而非悬空。
- 全文搜索 GIN 索引（`to_tsvector('simple', content::text)`）以注释形式**预留未启用**，归属 V1+ 需求 IM-SEARCH-001。
- `content` 的按 `kind` 结构校验不在 DB 层，而在 `aux-13` §4.1 定义的 JSON Schema（应用层校验）。

### 13. `message_reactions` — 表情回应

| 类别 | 字段 / 约束 |
|---|---|
| 主键 / 外键 | `PRIMARY KEY (message_id, user_id, emoji)`；`message_id → messages(id) ON DELETE CASCADE`；`user_id → users(id) ON DELETE CASCADE` |
| 业务字段 | `emoji TEXT NOT NULL CHECK (length(emoji) <= 32)`；`created_at` |
| 索引 | `idx_message_reactions_message (message_id)` |

复合主键天然实现「同一用户对同一消息的同一表情只能加一次」，再次点赞即 upsert。

### 14. `audit_logs` — 审计流水

| 类别 | 字段 / 约束 |
|---|---|
| 主键 | `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` |
| 业务字段 | `tenant_id UUID NOT NULL`；`actor_id UUID`；`action TEXT NOT NULL`；`target_type TEXT NOT NULL CHECK (target_type IN ('user','conversation','environment','extension','secret','system'))`；`target_id UUID`；`detail JSONB`；`created_at` |
| 索引 | `idx_audit_logs_tenant_created (tenant_id, created_at DESC)`；`idx_audit_logs_action (action)` |

三点特殊处理：

1. **`tenant_id` 与 `actor_id` 均无外键约束**——`actor_id` 允许 NULL（系统或匿名操作，用户注销后由应用层置 NULL），`tenant_id` 无 `REFERENCES` 指向 `tenants`。后者是刻意选择还是遗漏，SQL 中**未加注释说明，记为 `待补充`**；好处是审计写入不依赖外键查找、不受主表删除影响。
2. **`detail` JSONB 由应用层写入前脱敏**，过滤 `password` / `token` / `secret`（迁移注释明确要求），DB 层不做强制。
3. **按 `created_at` RANGE 分区**以注释预留（V1+ 启用，MVP 单表）。开启详细审计会显著增加写入量，由 `environments.settings` 的 `audit.detailed` 开关控制。

---

## 核心关系

```mermaid
graph TD
    T["tenants"] -->|"1:N"| G["games"]
    G -->|"1:N"| E["environments"]
    E -->|"1:N"| U["users"]
    U -->|"1:N"| DS["device_sessions"]
    U -->|"sender"| FR["friend_requests"]
    U -->|"recipient"| FR
    U -->|"user_id / friend_id"| FS["friendships"]
    E -->|"1:N"| CV["conversations"]
    CV -->|"1:1"| CS["conversation_sequences"]
    CV -->|"1:N"| CM["conversation_members"]
    U --> CM
    U -.->|"user_a / user_b"| DP["dm_pairs"]
    CV -.->|"conversation_id"| DP
    CV -->|"1:N"| M["messages"]
    U -.->|"sender_id（可 NULL）"| M
    M -->|"reply_to 自引用"| M
    M -->|"1:N"| MR["message_reactions"]
    U --> MR
    T -.->|"tenant_id（无 FK）"| AL["audit_logs"]
    U -.->|"actor_id（无 FK，可 NULL）"| AL
```

关系要点：

- **租户链是所有业务数据的根**：`tenants → games → environments → users`，只有 `audit_logs` 旁挂到租户层。
- **两条级联删除策略并存**：指向 `environments` / `tenants` / `games` 的外键用 `ON DELETE RESTRICT`（禁止误删上层）；指向 `users` / `conversations` 的用 `ON DELETE CASCADE`（用户与会话是聚合根，删除即带走其下数据）。
- **消息的历史保全**：`messages.sender_id` 用 `SET NULL` 而非 `CASCADE`，是「用户注销不等于抹除对话」的落地方式。
- **双向关系成对存储**：`friendships`（`user_id` ↔ `friend_id`）与 `dm_pairs`（`user_a` < `user_b`）都用约束规范化方向，避免出现两行表达同一关系。
- **DM 会话去重**：`conversations` 本身允许同一对用户建出多个 `kind='dm'` 会话，唯一的防线是 `dm_pairs` 的复合主键 + `CHECK (user_a < user_b)`。

---

## Message Sequence 与幂等设计

### Sequence 语义

`sequence` 是**会话内局部序号**，不是全局 ID。消息的全局唯一标识由 `messages.id`（UUID）承担；`sequence` 只在 `(conversation_id, sequence)` 唯一约束下保证会话内严格单调。

- 分配方式：事务内 `SELECT next_sequence FROM conversation_sequences WHERE conversation_id = $1 FOR UPDATE` 取得当前值，在同一事务内递增并写入 `messages`。
- 不变量：同一会话内**严格单调、无空洞、无重复**（SRS `IM-FR-002` 的验收标准是并发发送 1000 条消息序号无重复、无回退）。
- 方案取舍：**MVP 选行锁**（实现简单，正确性优先于极限吞吐）；若压测显示为瓶颈再评估分布式 ID 方案。该方案的**性能天花板与切换阈值均为 `待补充`**（依赖 POC-02 实测）。
- 客户端消费：每会话携带 `last_known_sequence`，走 `GET /v1/conversations/{id}/messages?after_sequence=&limit=` 增量拉取。离线同步**不采用服务端主动补发队列**，退化为客户端拉取，天然幂等。

### 幂等设计

- **去重键**：客户端生成 `idempotency_key`（服务端约束长度 ≤ 128），与 `(conversation_id, sender_id)` 组成 `uniq_messages_idem` 联合唯一约束。
- **`NULLS NOT DISTINCT` 的用意**：`sender_id` 对系统消息为 NULL。默认 PG 语义下 NULL 互不相等，**无法阻止两条同 key 的系统消息重复入库**；加 `NULLS NOT DISTINCT` 后，NULL 参与唯一性判定，系统消息同样受去重保护。0005 迁移注释记录这是 2026-08-23 自审的保留决定。
- **幂等语义**：重复提交不报错，而是返回已存在的消息，语义为「幂等成功」。错误码 `IDEMPOTENCY_CONFLICT` 对客户端而言应**视为成功**（详见 `docs/DetailedDesign.md` §7 错误码表）。

### 与事件总线的配合

`im-core` 提交事务后发布 `im.message.created` 等领域事件到 NATS JetStream；投递态、Presence、推送等异步推进，不阻塞发送主路径。领域事件与 `messages` 表状态之间是**最终一致**关系，不是同事务写入。

---

## 状态机

### `messages.state`

```
sent ──(投递成功)──▶ delivered ──(读取)──▶ read
 │
 ├──(作者操作, 撤回时间窗内)──▶ recalled
 └──(作者/管理员操作)────────▶ deleted
```

撤回时间窗由 `environments.settings` 的 `message.recall_window_seconds`（默认 120 秒）控制，超窗后只能 `delete`。非法转换（如 `recalled → sent`）由 `im-core` 以 Rust `enum` + `match` 穷尽校验拦截，返回 `INVALID_STATE_TRANSITION`（HTTP 409）。**注意：状态机的合法转换在 Rust 代码层校验，DB 的 CHECK 约束只负责枚举取值合法性。**

### `users.state`

```
active ──(封禁)───────▶ banned ──(解封)───────▶ active
active ──(账号删除请求)─▶ deleted（终态，不可逆）
active ──(风控)─────────▶ suspended ──(复核通过)─▶ active
```

`banned` / `suspended` / `deleted` 状态下拒绝该用户的全部写操作（发消息、加好友等），由 `im-core` 在每个写请求入口**统一集中校验**，避免检查逻辑散落各处。`deleted` 为终态，不可逆。

### `device_sessions` 生命周期

```
created ──(refresh)──▶ rotated（新 session_id，旧 refresh_token_hash 失效）
created / rotated ──(logout | 新登录挤占 | 管理员强制下线)──▶ revoked
```

撤销通过写入 `revoked_at` 实现（无独立 `state` 列），活跃会话查询走 `idx_device_sessions_revoked_at` 这个 partial 索引。Token 轮换会发布 `im.auth.token_rotated` 事件，驱动网关对相关连接执行 `force_disconnect`（`reason = token_revoked`）。

---

## 数据分类

下表按各表在 SQL 中的写入模式与生命周期特征归类。**SQL 脚本本身未声明分类**，此归类为基于约束、索引与触发器的设计分析。

| 分类 | 定义 | 归属表 | 判据 |
|---|---|---|---|
| **Master**（参考数据） | 慢变、被业务持续引用、变更频率以「天 / 配置变更」计 | `tenants`、`games`、`environments` | 无时间序列表；`environments` 靠 `set_updated_at()` 触发器与 `updated_at` 追踪变更，是典型的 SCD 形态；`settings` JSONB 承载运行期配置，DB UPDATE 后经 Valkey pub/sub 失效广播重载 |
| **Transaction**（事件流水） | 追加为主、只增不删、按时间切片、可归档 | `audit_logs`、`messages`、`message_reactions` | `audit_logs` 完全 append-only，预留 `created_at` RANGE 分区；`messages` 有 `(conversation_id, created_at)` 序，可按会话或时间分片；但 `messages` 与 `message_reactions` 存在状态更新与级联删除，**并非纯 append-only**，属 Transaction 与 Master 的混合体 |
| **Work**（作业中临时） | 进程 / 作业期临时状态，丢失后可通过其它真源重建 | `conversation_sequences`、`device_sessions`、`friend_requests`、`conversation_members` | `conversation_sequences` 是纯计数器，删会话即失效；`device_sessions` 是一次登录作业，Token 轮换即换代；`friend_requests` 是进行中的申请单，终态后即失效；`conversation_members.last_read_sequence` 是**读取游标**，本质是每个用户每会话的作业态进度标记 |

分类的实用含义：`Transaction` 类决定归档与分区策略，`Master` 类决定缓存与配置刷新策略（`environments` 因此才需要 Valkey 缓存 + 失效广播），`Work` 类不应作为数据资产对待——`conversation_sequences` 丢失只会导致序号不连续，而**序号唯一性真正的保障是 `messages` 表的 `UNIQUE (conversation_id, sequence)` 约束**。

---

## 关键设计取舍与已知取舍

| # | 取舍 | 内容 | 来源 |
|---|---|---|---|
| 1 | **Core Schema 零游戏专有字段** | `guild_id` / `match_id` 之类只能进 `conversations.metadata` 的 `game.*` 命名空间或 Extension 自有存储。代价是扩展侧需自行做键管理，收益是 Core 永久不被游戏污染，可独立演进、独立部署 | SRS §9 / `IM-CONV-002`，迁移 0004 注释 |
| 2 | **JSONB 的 DB 层结构约束** | 三张表（`environments.settings`、`conversations.metadata`、`messages.content`）都用 `CHECK (jsonb_typeof(...) = 'object')` 挡住标量/数组，只保证「是对象」，不校验内部键值。逐 kind 的 `content` 校验放在应用层 JSON Schema | 迁移 0001/0004/0005 |
| 3 | **`external_identity` 不用 `NULLS NOT DISTINCT`** | 刻意采用 PG 默认 NULL 语义以允许多 Guest 共存；代价是无法阻止两条「同环境同 extid 但都想是 NULL」以外的边界情况 | 迁移 0002 自审修复注释 |
| 4 | **`messages` 幂等键用 `NULLS NOT DISTINCT`** | 与第 3 条相反的取舍：为让 `sender_id IS NULL` 的系统消息也受去重保护，必须采用更强的 NULL 语义 | 迁移 0005 注释 |
| 5 | **`username` 唯一性用 partial 索引** | `WHERE username IS NOT NULL` 而非表级 UNIQUE，与 `uniq_users_env_extid` 风格统一，允许多 Guest / 外部身份用户共存；字符集与长度由 DB 正则强制，不依赖应用层 | 迁移 0007 注释 |
| 6 | **好友申请不可重发** | `UNIQUE (environment_id, sender_id, recipient_id)` 跨所有 `state` 生效，被拒后无法重发。迁移注释已自记为 P2-1 局限，并给出改法（`partial UNIQUE WHERE state='pending'`），但**是否改取决于产品确认，结果 `待补充`** | 迁移 0003 注释 |
| 7 | **`audit_logs.tenant_id` 无外键** | SQL 中未声明 `REFERENCES tenants(id)`，也无注释说明取舍。可能是为了审计写入不受主表删除/锁影响，**原因为 `待补充`** | 迁移 0006 |
| 8 | **用户删除保留消息** | `messages.sender_id ON DELETE SET NULL`，消息转为「无发送者的系统级记录」而非一并删除；`conversation_members` / `dm_pairs` / `device_sessions` 则用 `CASCADE` 一并带走。**隐私场景下的数据可删除要求（SRS 合规诉求）与此策略的张力需产品确认，为 `待补充`** | 迁移 0005 + 0002/0004 对比 |
| 9 | **`device_sessions` 唯一约束未做 partial** | 约束名 `uniq_device_sessions_active_refresh` 与注释暗示「仅活跃会话唯一」，但 SQL 是全表 `UNIQUE (user_id, refresh_token_hash)`。实际不成问题——轮换每次生成新 Token 哈希必不相同，**无实际冲突** | 迁移 0002 |
| 10 | **状态机合法转换不在 DB 层** | CHECK 约束只管枚举取值，转换规则由 Rust 侧 `enum` + `match` 强制。保证单一实现点，但绕过应用层直连 DB 的写入不受约束 | `docs/DetailedDesign.md` §6 |
| 11 | **预留未启用的两项** | 全文搜索 GIN 索引（V1+，IM-SEARCH-001）与 `audit_logs` 时间分区（V1+）均以注释形式保留，MVP 走普通表 | 迁移 0005 / 0006 |
| 12 | **未决的容量策略** | `messages` 的分区策略（按 `conversation_id` hash 或按时间）在 `docs/BasicDesign.md` §4 被标为 **ADR REQUIRED**，非 MVP 阻塞项，**具体方案 `待补充`** | `docs/BasicDesign.md` §4 |

---

## 相关页面

- 组件拓扑与服务边界 → [Architecture](Architecture)
- REST / WebSocket / gRPC 契约 → [API-Protocol](API-Protocol)
- 部署与迁移执行 → [Deployment](Deployment)
- 遗留决策与 ADR 状态 → [Roadmap-and-ADR](Roadmap-and-ADR)

上游文档：仓库 `docs/BasicDesign.md` §4/§5、`docs/DetailedDesign.md` §6/§8、`docs/templates/04-detailed-design/auxiliary/aux-02-data-dictionary.md`（14 张表字段字典，§F.1–§F.14）。

---
*本文档以 `migrations/*.sql` 为数据模型的唯一权威来源；本文档与 SQL 脚本冲突时，一律以 SQL 脚本为准。*
