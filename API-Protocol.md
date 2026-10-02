# API 与协议参考

IM1.0 对外与对内一共暴露 **三套协议**：WebSocket（客户端实时通道）、REST（管理与外部集成）、gRPC（内部服务间）。本页是接入方对照实现的**权威参考**，所有字段名、错误码、端点均取自 `crates/im-protocol`、`crates/im-proto`、`crates/im-gateway` 的实际类型定义。

> **协议冻结状态**：三套协议已于 2026-08-26 标记 `[PROTOCOL-FROZEN]`。破坏性变更必须走「7 天公告 + RFC + Tech Lead + PM review + 6 个月兼容期」流程。版本标识：WS v1（帧 `type` 前缀暂省略）、REST v1（`/v1/` 前缀）、gRPC v1（package `im.core.v1`）。

相关页面：[Architecture](Architecture) · [Data-Model](Data-Model) · [Game-SDK-Integration](Game-SDK-Integration)

---

## 1. 三层协议总览

| 协议 | 传输 | 定位 | 典型使用场景 | 鉴权方式 |
|---|---|---|---|---|
| **WebSocket** | JSON over Text Frame | 客户端**实时**双向通道，长连接 | 游戏客户端收发消息、已读回执、在线状态、输入中指示 | 连接后首帧 `auth`（或握手 Header 带 Bearer） |
| **REST** | HTTP/1.1 + JSON | 无状态请求/响应；管理与外部集成面 | 身份换取、历史消息补拉、媒体预签名、会话创建、好友申请 | `Authorization: Bearer <access_token>` / Server Secret HMAC |
| **gRPC** | HTTP/2 + Protobuf | **内部**服务间契约，不对游戏客户端开放 | `im-gateway` → `im-core` 的领域调用 | 服务间网络隔离 + Token 校验元数据 |

**设计取向**：MVP 明确**不做**「服务端主动补发离线队列」这类有状态设计。断线期间的增量一律由客户端用 `after_sequence` 游标主动拉取（详见 §2.6），实现更简单且天然幂等。

`extension-runtime` 只作为 NATS 事件订阅方，**不直接调用** `CoreService`，以避免扩展绕过审计/权限层操纵核心数据。

---

## 2. WebSocket 帧协议

- 端点：代码注册路径为 **`/v1/ws`**（`http/mod.rs` 注册 `/v1` scope → `ws/router.rs` 注册 `/ws`）
- 编码：JSON，UTF-8，**仅支持 Text Frame**；MVP 不接受 Binary / Continuation 帧
- 帧判别：顶层 `type` 字段（serde `tag = "type"`，snake_case）

### 2.1 握手与鉴权流程

1. 客户端连接 `wss://gateway.{tenant}.example.com/v1/ws`，可在握手 Header 携带 `Authorization: Bearer <token>`
2. 连接建立后**第一帧必须是 `auth`**（否则服务端回错误帧并关闭）
3. 服务端校验 access_token（内部走 gRPC `ValidateAccessToken`），成功则回 `connected` 帧并下发 `session_id`
4. 鉴权通过后才接受业务帧；重复发送 `auth` 帧会被拒绝
5. 鉴权失败 → 回错误帧并主动关闭连接

`session_id` 即 `device_sessions.id`，可用于客户端日志关联。

### 2.2 客户端 → 服务端（8 类）

所有**写操作**必须携带 `req_id`（客户端生成 UUID），服务端回带同一 `req_id` 以匹配请求-响应。`ping` 除外。

#### `auth` — 鉴权（连接后首帧）

```json
{
  "type": "auth",
  "req_id": "11111111-1111-4111-8111-111111111111",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### `send_message` — 发消息

```json
{
  "type": "send_message",
  "req_id": "22222222-2222-4222-8222-222222222222",
  "conversation_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "idempotency_key": "33333333-3333-4333-8333-333333333333",
  "kind": "text",
  "content": { "text": "你好" },
  "reply_to": null
}
```

> `kind` 取值：`text` / `image` / `file` / `sticker` / `system` / `custom`。`idempotency_key` 由客户端生成且**重试时不得更换**，否则幂等失效。

#### `edit_message` — 编辑消息

```json
{ "type": "edit_message", "req_id": "4444...", "message_id": "8a7e...",
  "content": { "text": "你好(已编辑)" } }
```

> 仅 sender 可编辑，且须在撤回时间窗内。超时返回 `RECALL_WINDOW_EXPIRED`。

#### `recall_message` — 撤回消息

```json
{ "type": "recall_message", "req_id": "5555...", "message_id": "8a7e..." }
```

#### `react` — 添加 reaction

```json
{ "type": "react", "req_id": "6666...", "message_id": "8a7e...", "emoji": "👍" }
```

#### `mark_read` — 上报已读

```json
{ "type": "mark_read", "req_id": "7777...", "conversation_id": "7c9e...", "sequence": 42 }
```

> 语义为「已读到该 `sequence`」，服务端据此更新 `conversation_members.last_read_sequence`；未读数 = `max(sequence) - last_read_sequence`。

#### `typing` — 输入中指示

```json
{ "type": "typing", "req_id": "8888...", "conversation_id": "7c9e..." }
```

#### `ping` — 心跳

```json
{ "type": "ping", "ts": 1692528000000 }
```

> 客户端每 30s 发一次（`IM_WS_PING_INTERVAL_SECONDS`，默认 30）。服务端 60s 未收到任何帧视为死连接主动断开（`IM_WS_HEARTBEAT_TIMEOUT_SECONDS`，默认 60）。`ts` 为可选字段，仅用于 RTT 测量。

### 2.3 服务端 → 客户端（9 类已定义 + 1 类待实现）

#### `connected` — 握手成功

```json
{ "type": "connected", "session_id": "9b8e6679-7425-40de-944b-e07fc1f90ae7" }
```

#### `ack` — 请求响应

成功：

```json
{ "type": "ack", "req_id": "2222...", "ok": true,
  "data": { "message_id": "8a7e...", "sequence": 42 } }
```

幂等重放（**仍为成功语义**，`data` 额外带 `idempotent_replay: true`）：

```json
{ "type": "ack", "req_id": "2222...", "ok": true,
  "data": { "message_id": "8a7e...", "sequence": 42, "idempotent_replay": true } }
```

> `IDEMPOTENCY_CONFLICT` 在 WS 路径**以成功形式返回**（`ok=true` + `idempotent_replay=true`），客户端不需要分支处理，直接用返回的 `message_id`。

#### `message_edited` — 消息被编辑

```json
{
  "type": "message_edited",
  "message_id": "8a7e6679-7425-40de-944b-e07fc1f90ae7",
  "content": { "text": "你好(已编辑)" },
  "edited_at": "2026-08-23T00:01:00Z"
}
```

#### `message_recalled` — 消息被撤回

```json
{
  "type": "message_recalled",
  "message_id": "8a7e6679-7425-40de-944b-e07fc1f90ae7",
  "conversation_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
}
```

#### `reaction_added` — 新 reaction

```json
{
  "type": "reaction_added",
  "message_id": "8a7e6679-7425-40de-944b-e07fc1f90ae7",
  "user_id": "2b3e6679-7425-40de-944b-e07fc1f90ae7",
  "emoji": "👍"
}
```

#### `presence_update` — 在线状态变化

```json
{ "type": "presence_update", "user_id": "2b3e...", "status": "online" }
```

> `status` ∈ {`online`, `offline`, `away`, `busy`, `invisible`}

#### `typing` — 他人输入中

```json
{ "type": "typing", "conversation_id": "7c9e...", "user_id": "2b3e..." }
```

#### `pong` — 心跳响应

```json
{ "type": "pong", "ts": 1692528000000 }
```

#### `force_disconnect` — 强制下线

```json
{ "type": "force_disconnect", "reason": "token_revoked" }
```

> `reason` ∈ {`token_revoked`, `account_banned`, `account_deleted`, `admin_kick`}。客户端收到后应**停止重连**并跳登录页。

#### `error` — 错误帧（当前实现形态）

```json
{
  "type": "error",
  "code": "VALIDATION_ERROR",
  "message": "invalid frame json",
  "req_id": "22222222-2222-4222-8222-222222222222"
}
```

> ⚠️ **设计文档与当前实现的差异**：协议文档描述失败响应为 `ack` 携带 `ok=false` + `error` 对象；当前 `im-gateway` 实现改为独立的 `error` 帧（`WsErrorFrame`，字段 `type`/`code`/`message`/`req_id`，`req_id` 可省略）。`ServerFrame::Ack` 枚举目前**没有** `error` 字段。客户端建议同时兼容两种形态，详见 §8 待补充。

#### `message_new` — 广播新消息

```json
{
  "type": "message_new",
  "message": {
    "id": "8a7e6679-7425-40de-944b-e07fc1f90ae7",
    "conversation_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "sequence": 42,
    "sender_id": "1a2e6679-7425-40de-944b-e07fc1f90ae7",
    "kind": "text",
    "content": { "text": "你好" },
    "reply_to": null,
    "state": "sent",
    "created_at": "2026-08-23T00:00:00Z",
    "edited_at": null,
    "reactions": []
  }
}
```

> ⚠️ `WireMessage` 结构体（`im-protocol`）已定义完整的下行消息结构，但 `ServerFrame` 枚举中**尚无 `MessageNew` 变体**，属于已知缺口，详见 §8。

### 2.4 sequence 确认与 ack 机制

- **sequence 由服务端分配**：每个会话一条 `conversation_sequences` 计数器，行锁原子自增，会话内**单调递增且连续**
- **`ack` 是唯一的写操作确认通道**：客户端发 `req_id` → 服务端回带同一 `req_id` 的 `ack`，支持**多个请求并发在途**
- **`sequence` 在 `ack.data` 中即时返回**，客户端可立刻用本地游标推进，不必等 `message_new` 广播
- **幂等三要素**：`(conversation_id, sender_id, idempotency_key)` 唯一索引；命中即返回原 `message_id` + `idempotent_replay=true`
- **顺序保证**：同一会话内 sequence 严格单调；WS 帧按服务端发送顺序投递

### 2.5 在线路由与连接管理

- 一个 WebSocket 连接对应一个 `device_session`；同一 User 允许多端同时在线，Token 校验/续期各设备独立
- 路由元数据（`user_id → gateway_instance_id → connection_id`）写入 Valkey，`TTL = 120s`（2 倍心跳周期），由客户端 `ping` 驱动续期。客户端异常断电时键在 120s 内自动过期，避免向死连接投递

### 2.6 重连与离线补拉策略

1. 断线后 SDK 用 **Full Jitter 指数退避**重连：`sleep = min(30s, rand(0, 1s × 2^attempt))`，杜绝全服恢复时连接击穿
2. 重连成功后，对每个已知 `conversation_id` 用本地游标调 `GET /v1/conversations/{id}/messages?after_sequence={cursor}` 拉取增量
3. 补拉完成后再切到 WS 实时推送
4. **服务端不做离线补发**；幂等由「`after_sequence` 纯增量拉取 + `idempotency_key` 去重」双重保证
5. 收到 `force_disconnect` 时**不重连**，直接跳登录

---

## 3. REST API 清单

完整 MVP 清单共 19 个端点（`DetailedDesign §5`），下表逐个列出接入方最常用的 **7 个核心端点**。

| # | 方法 + 路径 | 用途 | 鉴权 | 关键请求字段 | 响应字段 |
|---|---|---|---|---|---|
| 1 | `POST /v1/auth/token/exchange` | 游戏服务器 Token 兑换 | **Server Secret HMAC**（非 Bearer） | `environment_id`, `external_provider`, `external_uid`, `display_name?` | `access_token`, `refresh_token`, `user_id`, `expires_in` |
| 2 | `POST /v1/auth/guest` | Guest 匿名注册 | 无（Rate Limit 保护，IP 每小时 10 次） | `environment_id` | 同 #1 |
| 3 | `POST /v1/conversations` | 创建会话 | Bearer | `kind`（`dm`/`group`/`channel`）, `member_user_ids[]`, `metadata` | 201：`id`, `environment_id`, `kind`, `metadata`, `created_at` |
| 4 | `GET /v1/conversations/{id}/messages` | 增量/历史拉取 | Bearer + **成员校验** | query：`after_sequence`（0=从头）, `limit`（默认 50 / 上限 200） | `messages[]`, `next_cursor`, `has_more` |
| 5 | `POST /v1/conversations/{id}/messages` | REST 发消息 | Bearer + 成员校验 | Header `X-IM-Idempotency-Key`；body `kind`, `content`, `reply_to?` | 200：消息体；幂等命中含 `idempotent_replay: true` |
| 6 | `POST /v1/media/presign` | 媒体预签名上传 | Bearer | `content_type`, `size_hint` | `upload_url`, `media_id`, `expires_at` |
| 7 | `POST /v1/friends/requests/{id}/respond` | 好友申请接受/拒绝 | Bearer（操作者须为 `recipient_id`） | `{ "accept": true\|false }`；限流 30 次/分钟 | 204，无 body |

### 3.1 身份换取与注册

```http
POST /v1/auth/token/exchange HTTP/1.1
Content-Type: application/json
X-IM-Server-Signature: hex(HMAC-SHA256(server_secret, body))
X-IM-Timestamp: 1692528000
X-IM-Nonce: random-32-bytes

{ "environment_id": "7c9e...", "external_provider": "steam",
  "external_uid": "76561198000000000", "display_name": "Player1" }
```

`external_provider` ∈ `steam` / `xbox` / `psn` / `epic` / `custom_jwt` 等。`server_secret` **绝不下发到客户端**。

### 3.2 会话与消息

```jsonc
// POST /v1/conversations
{ "kind": "group", "member_user_ids": ["2b3e..."],
  "metadata": { "game.type": "party", "game.game_id": "..." } }

// GET /v1/conversations/7c9e.../messages?after_sequence=42&limit=20
// POST /v1/conversations/7c9e.../messages  (Header: X-IM-Idempotency-Key)
{ "kind": "text", "content": { "text": "你好" }, "reply_to": null }
```

> 同一对用户的 DM 重复创建**幂等返回原会话**（由 `dm_pairs` 主键阻断）。Guest 身份仅可创建 `dm`。

### 3.3 媒体与好友

```jsonc
// POST /v1/media/presign
{ "content_type": "image/png", "size_hint": 102400 }

// POST /v1/friends/requests/7c9e.../respond
{ "accept": true }
```

- 客户端直接 PUT 到 MinIO 预签名 URL，**不经过** im-core/im-gateway；消息 `content` 只存 `media_id` 引用，展示时调 `GET /v1/media/{id}` 换短期可读 URL。MVP 不做病毒扫描/内容审核
- 好友申请接受时在同一事务内 `UPDATE friend_requests.state='accepted'` + 双向 INSERT `friendships`；拒绝时仅改 state。**重复 respond 返回 409 `INVALID_STATE_TRANSITION`（不走幂等成功语义）** —— 社交关系是不可重放副作用

### 3.4 通用错误响应格式

所有 REST 4xx/5xx 统一为：

```json
{
  "code": "VALIDATION_ERROR",
  "message": "request.validation.field_required",
  "trace_id": "tr_01HXY...",
  "ts": 1692528000000,
  "details": [{ "field": "content.text", "reason": "max_length" }]
}
```

`message` 是 i18n key，**非最终用户文案**；`details` 仅 `VALIDATION_ERROR` 出现。

**分页约定**：`?cursor=<opaque>&limit=<n>`，响应含 `next_cursor`（`""`/`null` = 无更多）。

---

## 4. gRPC 契约（`im.core.v1`）

proto 定义位于 `crates/im-proto/proto/core.proto`，由 `tonic-build` 生成。`CoreService` 共 **22 个 RPC**，按领域分组：Identity 6、Conversation 3、Message 6、Relationship 4、Media 1、User 资料 2。

### 4.1 四个核心 RPC

| RPC | 请求 → 响应 | 用途 |
|---|---|---|
| `SendMessage` | `SendMessageRequest` → `Message` | 发消息主路径；服务端内部分配 sequence 并发领域事件 |
| `ListMessages` | `ListMessagesRequest` → `ListMessagesResponse` | 增量拉取（离线同步核心）；`after_sequence=0` 表示从头 |
| `ValidateAccessToken` | `ValidateAccessTokenRequest` → `ValidateAccessTokenResponse` | WS 鉴权；返回 `valid`/`user_id`/`environment_id`/`tenant_id`/`expires_at_unix` |
| `MarkRead` | `MarkReadRequest` → `google.protobuf.Empty` | 上报已读，更新 `last_read_sequence` |

```protobuf
message SendMessageRequest {
  string conversation_id = 1;
  string sender_id = 2;          // 来自 im-gateway 校验后的 claims
  string idempotency_key = 3;
  MessageKind kind = 4;
  bytes content_json = 5;        // 序列化的 JSON content
  optional string reply_to = 6;
}

message ListMessagesRequest {
  string conversation_id = 1;
  string user_id = 2;            // 用于成员校验
  int64 after_sequence = 3;
  int32 limit = 4;               // default 50, max 200
}

message ListMessagesResponse {
  repeated Message messages = 1;
  bool has_more = 2;
  int64 latest_sequence = 3;     // 客户端更新本地游标
}
```

> `sender_id` / `user_id` 一律由 `im-gateway` 从校验后的 claims 填充，**不接受客户端直传**。

### 4.2 `MessageKind` 枚举

```protobuf
enum MessageKind {
  MESSAGE_KIND_UNSPECIFIED = 0;
  TEXT = 1;
  IMAGE = 2;
  FILE = 3;
  STICKER = 4;
  SYSTEM = 5;
  CUSTOM = 6;
}
```

> ⚠️ `DetailedDesign §2` 的节选把 `TEXT` 标为 0，**与代码不一致**。以 `core.proto` 为准（0 保留给 `UNSPECIFIED`，符合 proto3 规范）。

### 4.3 S2S 鉴权元数据

`ExchangeToken` 的服务端签名通过 gRPC metadata 传递：

```
im-server-signature: hex(HMAC-SHA256(server_secret, body))
im-server-timestamp: unix_seconds
im-server-nonce:     random
```

---

## 5. 消息 Schema（6 种 kind）

`MessageContent` 按 `kind` 做内部标签（serde `tag = "kind"`），即序列化后 content 自带 `kind` 字段。

| kind | 必填字段 | 可选字段 | 校验规则 |
|---|---|---|---|
| `text` | `text: string` | — | 长度 1..=4000 |
| `image` | `media_id: uuid` | `width: int`, `height: int`, `thumbnail_media_id: uuid` | `media_id` 非 nil UUID |
| `file` | `media_id: uuid`, `file_name: string`, `size_bytes: int` | `mime_type: string` | `file_name` 1..=255；`size_bytes > 0` |
| `sticker` | `sticker_id: string` | — | 长度 1..=64 |
| `system` | `event: string` | `actor_user_id: uuid`, `target_user_id: uuid` | `event` 非空（`join`/`leave`/`kicked`/`renamed`/…） |
| `custom` | `schema: string`, `data: object` | — | `schema` 长度 1..=64 |

```jsonc
{ "kind": "text",   "text": "你好" }
{ "kind": "image",  "media_id": "5c6e...", "width": 1920, "height": 1080 }
{ "kind": "file",   "media_id": "5c6e...", "file_name": "guide.pdf", "size_bytes": 204800, "mime_type": "application/pdf" }
{ "kind": "system", "event": "join", "actor_user_id": "2b3e..." }
{ "kind": "custom", "schema": "game.lobby_invite.v1", "data": { "lobby_id": "abc" } }
```

**大小限制**：content 序列化后 ≤ `IM_MESSAGE_MAX_SIZE_BYTES`（默认 65536 = 64KB），超限返回 `MESSAGE_TOO_LARGE`（HTTP 413）。

### 5.1 `Conversation.metadata` 命名空间约定

按 `IM-CONV-002`，扩展数据一律走 namespaced key，**Core 不解释语义**：

```json
{ "game.type": "guild|party|match|...", "game.game_id": "uuid",
  "game.external_group_id": "string", "ai.observer_enabled": true, "work.external_id": "string" }
```

> 🔴 **红线**：`users` / `conversations` / `messages` 等 Core 表**严禁**出现 `guild_id`、`match_id` 等专有字段，只允许此 JSONB 扩展点。

---

## 6. 错误码表（21 项 MVP 错误码）

格式为平铺 `UPPER_SNAKE_CASE`，由 `ErrorCode` 枚举（`im-common`）单向生成，CI 扫描保证与本表一致。

| 错误码 | HTTP | gRPC | 含义 | 客户端应对 |
|---|---|---|---|---|
| `UNAUTHORIZED` | 401 | `UNAUTHENTICATED` | Token 缺失/无效/过期 | 触发 refresh 或重新登录；不重试 |
| `FORBIDDEN` | 403 | `PERMISSION_DENIED` | 无权限访问资源（非会话成员等） | 提示无权限，UI 隐藏入口；不重试 |
| `NOT_FOUND` | 404 | `NOT_FOUND` | 资源不存在或已删除 | 刷新本地缓存；不重试 |
| `IDEMPOTENCY_CONFLICT` | **200** | `OK` | 幂等键已处理，返回已有结果 | **视为成功**，直接用 `message_id` |
| `RATE_LIMITED` | 429 | `RESOURCE_EXHAUSTED` | 触发令牌桶限流 | 读 `Retry-After` 指数退避重试 |
| `INVALID_STATE_TRANSITION` | 409 | `FAILED_PRECONDITION` | 状态机非法转换 | 刷新本地状态后再操作；不重试 |
| `RECALL_WINDOW_EXPIRED` | 409 | `FAILED_PRECONDITION` | 撤回时间窗已过 | 提示改用删除；不重试 |
| `ACCOUNT_BANNED` | 403 | `PERMISSION_DENIED` | 账号被封禁 | 展示封禁信息并登出 |
| `ACCOUNT_SUSPENDED` | 403 | `PERMISSION_DENIED` | 账号被风控暂停 | 展示暂停信息，等复核 |
| `ACCOUNT_MERGE_CONFLICT` | 409 | `FAILED_PRECONDITION` | Guest 升级目标身份已存在 | 提示用户选择处理方式（MVP 不自动合并） |
| `FRIEND_REQUEST_EXISTS` | 409 | `FAILED_PRECONDITION` | 已存在待处理好友申请 | UI 标记「等待中」 |
| `FRIEND_REQUEST_NOT_FOUND` | 404 | `NOT_FOUND` | 申请 ID 不存在或已被处理 | 刷新本地列表 |
| `USER_BLOCKED` | 403 | `PERMISSION_DENIED` | 对方在黑名单或已屏蔽你 | 提示无法发起操作 |
| `VALIDATION_ERROR` | 400 | `INVALID_ARGUMENT` | 请求体校验失败 | 展示 `details[].field` 字段级错误 |
| `MESSAGE_TOO_LARGE` | 413 | `INVALID_ARGUMENT` | content 序列化后 > 64KB | 提示拆分消息 |
| `INVALID_IDEMPOTENCY_KEY` | 400 | `INVALID_ARGUMENT` | 幂等键格式非法 | SDK 自动重新生成（一般仅调试出现） |
| `CONVERSATION_NOT_FOUND` | 404 | `NOT_FOUND` | 会话不存在或当前用户非成员 | 提示会话不存在 |
| `MESSAGE_NOT_FOUND` | 404 | `NOT_FOUND` | 消息不存在 | 提示消息不存在 |
| `INTERNAL_ERROR` | 500 | `INTERNAL` | 服务端兜底错误 | 幂等操作可重试，指数退避最多 3 次 |
| `SERVICE_UNAVAILABLE` | 503 | `UNAVAILABLE` | PG / NATS / Valkey 不可达 | 退避重试 2s/4s/8s，最多 5 次 |
| `ENVIRONMENT_DISABLED` | 403 | `PERMISSION_DENIED` | 租户/环境已停用 | 联系租户管理员 |

**关键特例**：`IDEMPOTENCY_CONFLICT` 是唯一返回 **HTTP 200** 的错误码。REST 返回 200 + 原 `message_id`，WS 返回 `ack.ok=true`。这是有意设计——客户端**不应**出现「成功但走了缓存」这类分支。未注册的字符串经 `ErrorCode::from_str` 兜底为 `INTERNAL_ERROR` 并告警，不 panic。

---

## 7. 状态机

### 7.1 Message 状态机（`messages.state`，5 态）

```mermaid
stateDiagram-v2
    [*] --> sent: send_message 事务提交
    sent --> delivered: 接收方 ack
    delivered --> read: 接收方 mark_read
    sent --> recalled: sender 撤回(时间窗内)
    delivered --> recalled: sender 撤回(时间窗内)
    read --> recalled: sender 撤回(V1+ 评估)
    sent --> deleted: sender/admin 删除
    delivered --> deleted: sender/admin 删除
    read --> deleted: sender/admin 删除
    recalled --> deleted: admin 删除
    recalled --> [*]: 保留 30 天后 ETL
    deleted --> [*]: 30 天后物理清理
```

- 状态只能「向前」或「旁路」，**不可回退**
- 撤回窗口由 `environments.settings.message.recall_window_seconds` 控制（默认 120s），**不可硬编码**
- 非法转换（如 `recalled` 再撤回）返回 `INVALID_STATE_TRANSITION`

### 7.2 User 状态机（`users.state`，4 态）

```mermaid
stateDiagram-v2
    [*] --> active: 用户创建(guest/token_exchange)
    active --> banned: 管理员封禁
    banned --> active: 管理员解封
    active --> suspended: 风控
    suspended --> active: 风控复核通过
    active --> deleted: 自助/管理员注销
    banned --> deleted: 直接注销
    suspended --> deleted: 直接注销
    deleted --> [*]: 终态
```

- `banned` / `suspended` / `deleted` 下拒绝该用户**所有写操作**，由 im-core 在写请求入口统一校验
- `deleted` 是终态，资源视为已不存在（返回 404）
- 状态转换必须经单一入口且与 `audit_logs` 同事务写入

### 7.3 DeviceSession 生命周期

```mermaid
stateDiagram-v2
    [*] --> created: 签发 access/refresh token
    created --> rotated: refresh(新 session_id,旧 refresh_token_hash 失效)
    rotated --> rotated: 再次 refresh
    created --> revoked: logout / 新登录挤占 / 管理员强制下线
    rotated --> revoked: logout / 管理员强制下线
    revoked --> [*]: 终态
```

- Refresh Token 与 `device_sessions.refresh_token_hash` 绑定并支持 **Rotation**（每次刷新旧 Token 立即失效）
- `revoked` 会话被撤销时触发 `im.auth.token_rotated` 事件，进而下发 `force_disconnect`
- Access Token 默认 900s（15min，Candidate，需压测确认），Refresh Token 默认 2592000s（30d，Candidate）

---

## 8. 调试方法

### 8.1 REST 调试（curl）

```bash
# 1. 取 access_token（Guest 登录）
TOKEN=$(curl -sX POST https://api.{tenant}.example.com/v1/auth/guest \
  -H "Content-Type: application/json" \
  -d '{"environment_id":"7c9e6679-7425-40de-944b-e07fc1f90ae7"}' | jq -r '.access_token')

# 2. 拉取增量消息
curl -X GET "https://api.{tenant}.example.com/v1/conversations/7c9e6679-.../messages?after_sequence=42&limit=20" \
  -H "Authorization: Bearer $TOKEN"

# 3. 发消息（必须带幂等键）
curl -X POST https://api.{tenant}.example.com/v1/conversations/7c9e6679-.../messages \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-IM-Idempotency-Key: $(uuidgen)" \
  -d '{"kind":"text","content":{"text":"hello"}}'
```

### 8.2 WebSocket 调试（wscat）

```bash
# 安装: npm i -g wscat
wscat -c wss://gateway.{tenant}.example.com/v1/ws \
  -H "Authorization: Bearer $TOKEN"

# 连接后第一帧必须是 auth
> { "type": "auth", "req_id": "11111111-...", "access_token": "..." }
< { "type": "connected", "session_id": "..." }

# 发消息
> { "type": "send_message", "req_id": "22222222-...", "conversation_id": "7c9e...", "idempotency_key": "33333333-...", "kind": "text", "content": {"text": "hi"} }
< { "type": "ack", "req_id": "22222222-...", "ok": true, "data": {"message_id": "8a7e...", "sequence": 42} }
```

### 8.3 gRPC 调试（grpcurl）

```bash
# 列出服务
grpcurl -plaintext localhost:9001 list

# 校验 token
grpcurl -plaintext -d '{"access_token":"eyJ..."}' \
  localhost:9001 im.core.v1.CoreService/ValidateAccessToken

# 好友申请响应
grpcurl -plaintext -d '{
  "request_id":   "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "responder_id": "2b3e6679-7425-40de-944b-e07fc1f90ae7",
  "accept":       true
}' localhost:9001 im.core.v1.CoreService/RespondFriendRequest
```

---

## 9. 待补充 / 已知缺口

| # | 事项 | 现状 |
|---|---|---|
| 1 | `ServerFrame::MessageNew` 变体 | `message_new` 在协议文档与 `WireMessage` 中已定义，但 `im-protocol` 的 `ServerFrame` 枚举**尚无该变体**，`im-testkit` 以 JSON Value 形式旁路实现 |
| 2 | 失败 `ack` 的 wire 形态 | 文档为 `ack.ok=false` + `error` 对象；当前网关实现发独立 `error` 帧。`ServerFrame::Ack` 无 `error` 字段，**两种形态需并存过渡** |
| 3 | WS 业务帧处理 | `im-gateway` 的 WS handler 当前仅实现 `auth` 与 `ping`/`pong`；`send_message` 等业务帧返回 `business frame handler not implemented in MVP` |
| 4 | `MessageKind` 数值 | `DetailedDesign §2` 节选（`TEXT = 0`）与 `core.proto`（`TEXT = 1`）冲突，**以 proto 为准** |
| 5 | 服务端帧数量 | `im-protocol` 文档注释写「服务端 11 类」，实际枚举为 **9 个变体**；协议文档 §1.2 按样例计 12 类（含 `ack` 的 3 种形态与 `message_new`） |
| 6 | 未注册的 REST 端点 | `/v1/friends/*`、`/v1/media/*`、`/v1/me` 已冻结定义但**未在 `http/mod.rs` 注册路由** |
| 7 | `device_session_id` JWT claim | 未实装，`POST /v1/auth/logout` 当前兜底返回 401（V1 补） |
| 8 | 语音 / Party 封装 | 不在 IM 协议范围内，单独设计（V1 交付） |
