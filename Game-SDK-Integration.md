# 游戏 SDK 集成指南（MVP / Unity）

面向：接入 IM1.0 的**游戏客户端**与**游戏服务端**工程师。

本页覆盖 **MVP 范围**：Unity 客户端、Guest/自定义 JWT 身份、基础文本消息收发。协议字段与错误码详见 [API-Protocol](API-Protocol)，架构背景见 [Architecture](Architecture)。

> **当前实现进度提示**：Unity SDK 目前仍是 **v0.1 Draft 设计文档**，`ImClient` / `ImConfig` 等 C# 类型**尚未在仓库中落地**。下文代码骨架为目标接口形态；接入前请先用 REST/WS 协议做一次手工联调，验证服务端能力（当前 `im-gateway` 的 WS 业务帧处理仍有缺口，见 [API-Protocol §9](API-Protocol)）。

---

## 1. 集成前置条件

- 一个 **Tenant / Game / Environment**（平台运营方或自助控制台创建），拿到 `environment_id`
- 一个 **Server Secret**（按 Environment 签发，32 字节 hex）
  - 🔴 **仅保存在你的游戏服务器，绝不下发到客户端**（`GAME-ID-003` 安全红线）
- 客户端可访问 `wss://gateway.{tenant}.example.com/v1/ws` 与 `https://api.{tenant}.example.com`（占位域名，实际以运营方提供为准）

---

## 2. 身份接入的两种路径

### 2.1 路径 A：Guest 直连（最快接入）

```
客户端 → POST /v1/auth/guest  { environment_id }
       ← { access_token, refresh_token, user_id }
```

客户端直接调用，**无需游戏服务器参与**。

### 2.2 路径 B：游戏账号绑定（正式接入推荐）

```
游戏客户端登录游戏账号（Steam / 自有账号体系，与 IM 平台无关）
        │
        ▼
游戏客户端请求游戏服务器下发 IM 访问凭证
        │
        ▼
游戏服务器 → POST /v1/auth/token/exchange
          { environment_id, external_provider, external_uid, display_name? }
          Header: X-IM-Server-Signature: hex(HMAC-SHA256(server_secret, body))
                   X-IM-Timestamp / X-IM-Nonce
        ← { access_token, refresh_token, user_id }
        │
        ▼
游戏服务器通过既有安全信道（如已加密的登录响应）把 access_token 下发给客户端
        │
        ▼
客户端用该 access_token 完成 SDK.Authenticate()
```

### 2.3 两条路径对照

| 维度 | Guest 直连 | 游戏账号绑定 |
|---|---|---|
| 服务端参与 | 不需要 | **必需**（签发 access_token） |
| 身份持久性 | 卸载重装即新身份（除非自行持久化 `refresh_token`） | 与游戏账号稳定绑定 |
| 权限提升 | 只能创建/加入 `dm` 会话 | 可创建 `group` / `channel` |
| 防伪造 | 弱（任何人可自注册） | 强（身份主张全部经游戏服务器 authoritative 签发） |
| 典型场景 | 快速原型、试玩、验证链路 | 正式发行、跨设备同步、反作弊要求高的场景 |
| 升级路径 | 可后续用 `POST /v1/auth/link` 升级为绑定身份 | — |

> **红线复述**：客户端拿到的是**已由服务器代为签发**的 `access_token`，客户端自身**无法伪造身份、无法自行签发 Token、无法提升权限**。

> **Guest 升级冲突**：若 Guest 调用 `/v1/auth/link` 时，目标外部身份已绑定其他 User，返回 `ACCOUNT_MERGE_CONFLICT`（HTTP 409）。MVP **不自动合并**，需由客户端提示用户手动处理。

---

## 3. Unity 五步接入

步骤名与 SDK 设计文档一致：**Initialize → Authenticate → Connect → Join → Send**。

```csharp
using ImPlatform;

// 1. Initialize —— 加载 environment_id / gateway endpoint 配置
var config = new ImConfig {
    GatewayUrl   = "wss://gateway.your-tenant.example.com/v1/ws",
    EnvironmentId = "env_xxx",
};
ImClient.Initialize(config);

// 2. Authenticate —— access_token 来自 §2.1 或 §2.2
await ImClient.Instance.AuthenticateAsync(accessToken);

// 3. Connect —— 建立 WebSocket，携带 access_token
await ImClient.Instance.ConnectAsync();
ImClient.Instance.OnMessageReceived += (msg) => {
    Debug.Log($"[{msg.ConversationId}] {msg.SenderId}: {msg.Content}");
};
ImClient.Instance.OnConnectionStateChanged += (state) => {
    Debug.Log($"connection state = {state}");
};

// 4. Join —— 加入/订阅一个会话（会话需已存在，或由服务端/Game Extension 创建）
await ImClient.Instance.JoinConversationAsync(conversationId);

// 5. Send —— 发送消息
await ImClient.Instance.SendMessageAsync(conversationId, new TextContent { Text = "hello" });
```

### 3.1 SDK 内部自动处理（应用层无需重复实现）

| 能力 | 行为 |
|---|---|
| **防重连风暴** | Full Jitter 指数退避：`sleep = min(30s, rand(0, 1s × 2^attempt))`，避免全服恢复时同时冲击网关 |
| **心跳保活** | 30s 周期发 `ping`；服务端 60s 无帧判定死连接并断开，触发重连与会话重建 |
| **去重与序列追踪** | 自动生成 `req_id` 与 `idempotency_key`，内存维护每会话 `last_known_sequence` 游标 |
| **错误分类** | 按 21 项错误码统一处理（refresh / 退避 / 视为成功 / 上报 Bug） |

> 这对应需求 `GAME-FR-004`：开发者**无需理解内部微服务拓扑**，重连/心跳/序列全部由 SDK 封装。

---

## 4. 离线同步行为

### 4.1 补拉流程

1. `ConnectAsync()` 成功后，SDK 对**每个本地已知的 `conversation_id`** 自动调用
   `GET /v1/conversations/{id}/messages?after_sequence={local_cursor}`
2. 拉取断线期间的新消息，按 `sequence` 升序合并进本地会话
3. 补拉完成后再切换到 WebSocket 实时推送

**服务端不做离线补发**——这是 MVP 的显式设计取舍：退化为客户端拉取模式，实现更简单且天然幂等（弱网环境下优先「简单且正确」）。

### 4.2 乱序处理

- 同一会话内 `sequence` 由服务端**行锁原子分配，严格单调递增且连续**
- 合并规则：按 `sequence` 排序落库；已存在的 `message_id` 直接跳过
- 收到 `sequence` 小于本地游标的消息（乱序/迟到）**不丢弃**，按 `message_id` 去重后按序插入
- 未读数 = `max(sequence) - last_read_sequence`

### 4.3 幂等保证

| 方向 | 机制 |
|---|---|
| 发送方向 | 每次用户操作生成**一个** `idempotency_key`，服务端以 `(conversation_id, sender_id, idempotency_key)` 唯一索引去重；命中返回原 `message_id` + `idempotent_replay=true`（**成功语义**） |
| 接收方向 | 客户端按 `message_id` 去重，避免补拉与实时推送重叠导致重复展示 |
| 🔴 常见错误 | **重试时不要重新生成 `idempotency_key`** —— 否则幂等失效，消息会重复入库 |

### 4.4 游标持久化

- SDK 默认**仅在内存**保存 `ConversationCursor`
- 若需应用重启后仍能续拉，应用层须自行把游标持久化到本地存储
- 这是有意为之：SDK 不强加存储方案，避免与游戏的存档系统冲突

---

## 5. 游戏社交概念 → IM 领域模型映射

**核心原则（`GAME-SOC-001` 架构约束）**：Guild / Party / Team / Match / Lobby / World / Alliance / Region / Server / Spectator **一律**映射为 `Conversation` + `metadata`，Core **不新增任何字段**。

| 游戏概念 | IM `conversations.kind` | `metadata` 键 | 创建方式 | 优先级 |
|---|---|---|---|---|
| 好友 | `dm`（双向各一条关系行） | — | `POST /v1/friends/requests` → respond | P0 |
| 私聊 | `dm` | — | `POST /v1/conversations` | P0 |
| Party / 小队 | `group` | `game.type = party` | Game Extension 监听游戏事件后自动创建 | P0 |
| Team | `group` | `game.type = team` | 同上 | P0 |
| Lobby | `group` | `game.type = lobby` | 同上 | P0 |
| Guild / Clan / 公会 | `group` | `game.type = guild`, `game.game_id`, `game.external_group_id` | 同上；解散走**级联归档**而非物理删除 | P0 |
| Match / 对局 | `broadcast`（临时只读） | `game.type = match` | 同上；需 TTL 回收 | P0 / TTL 为 P1 |
| World / 世界频道 | `channel`（单向广播、只读、不发已读回执） | `game.type = world` | 服务端创建 | P0 |
| 跨服 / 跨区 | `broadcast` + 区域网关聚合 | `game.type`, 区域键 | P2，不要求全局强一致 Presence | P2 |
| Alliance / Region / Server | `group` / `channel` | `game.type` 区分 | P2 | P2 |

### 5.1 性能约束

- **大型 Guild（> 5000 成员）与 World Channel 采用只读广播 + 摘要拉取**，不做全量 Fan-out（`GAME-SOC-004`）
- Party 自动加入/离开由 **Extension 监听游戏服务器事件**驱动；IM Core 只响应标准的「加入/离开会话」API，不感知游戏语义（`GAME-SOC-003`）

### 5.2 MVP 现状（重要）

**MVP 阶段的 Unity SDK 不提供 `Voice.JoinParty()` 这类社交/语音封装。** 需要「Party 文字频道」时，由你的游戏服务器在 Party 建立时自行调用：

```http
POST /v1/conversations
Authorization: Bearer <server-issued-token>
Content-Type: application/json

{
  "kind": "group",
  "member_user_ids": ["...", "..."],
  "metadata": { "game.type": "party", "game.game_id": "..." }
}
```

SDK 侧**仅按普通 Conversation 处理**，不识别 `game.type` 语义。

> 🔴 **红线复述**：Core 表（`users` / `conversations` / `messages`）中**严禁**出现 `guild_id` / `match_id` 等游戏专有字段。所有游戏语义只能存在于 `metadata` JSONB 扩展点中，由 Game Extension 解释。

---

## 6. HUD / Laser HUD

### 6.1 MVP 定位

MVP 阶段 HUD 采用 **Desktop 独立置顶窗口方案**（非游戏内渲染插件）：

```
HUD Runtime（Tauri 或等效轻量 webview 容器，技术选型待 ADR）
   │
   ├─ Rust Core（复用 SDK 的连接/状态管理逻辑）
   └─ Next.js 构建产物作为 WebView 内容（复用 Dashboard UI 组件库）
```

四层交互模型：**Laser → Peek → Chat → Full Client**，逐级展开。

| 层级 | MVP 范围 | 说明 |
|---|---|---|
| Laser（Level 0） | ✅ 交付 | 默认态仅显示 2~4px 左侧激光光轨；四态 Idle / NewMessage / Mention / Priority；**只用 pulse/glow/wave/intensity 表达，不做高饱和 RGB 灯效轮播** |
| Peek | ✅ 交付 | 数秒内完成信息浏览：最近消息 / @mention / AI 通知 / 游戏邀请 / 系统消息 |
| Chat | ✅ 交付 | 复用 Next.js 组件 |
| Full Client | ❌ 不在 MVP | 暂由 Web Dashboard 替代管理类功能 |

### 6.2 Desktop 端约束

- 依据 `HUD-OV-002`，**默认禁止 DLL Injection / API Hook 类实现**。方案优先级：① 引擎原生 Overlay/Widget 插件 ② 平台官方 Overlay API ③ 独立窗口置顶
- MVP 选 ③，跨引擎零集成成本、规避反作弊风险
- ⚠️ **已知限制**：独立窗口方案**无法在游戏独占全屏（exclusive fullscreen，非 borderless）模式下正确置顶**。此限制须在 MVP 发布说明中明确告知
- **Engine Plugin 方案是 V1 的追加能力**（覆盖独占全屏场景），不是对 MVP 方案的推翻
- 反作弊兼容性：独立窗口 Desktop HUD 对 EAC / BattlEye / Vanguard **侵入性最低**；DLL Injection/Hook 路线**默认不采用**

### 6.3 交互红线

- **HUD 是 Client Layer，服务器不感知、不依赖 HUD 状态**（`HUD-FR-005`）
- HUD 呼出**不得**导致游戏 Raw Input / Cursor Capture 状态错乱：呼出时短暂释放光标，收起后恢复
- 支持 Hold-to-Chat 与 Toggle 两种触发模式（可配置）；键鼠 P0，手柄/触屏 P1
- 多显示器与 Alt-Tab 场景下 HUD 状态需保持一致，不产生残留窗口

---

## 7. 常见接入错误排查

| 症状 | 可能原因 | 解决方案 |
|---|---|---|
| `AuthenticateAsync` 返回 `UNAUTHORIZED` | access_token 过期或签名错误 | 检查 Token TTL（默认 900s = 15min，Candidate）；确认游戏服务器 `token/exchange` 的 HMAC 签名与 `X-IM-Timestamp`/`X-IM-Nonce` 正确；确认 Server Secret 属于当前 Environment |
| WS 连接建立后立即断开 | 未发 `auth` 帧，或 token 无效 | 连接后**第一帧必须是 `auth`**；未鉴权时服务端拒绝业务帧；鉴权失败会主动关闭连接 |
| 连接后收不到消息 | 未调用 `JoinConversationAsync`，或该用户不是会话成员 | 检查 `conversation_members` 是否包含该 user；确认会话已由服务端创建 |
| 连接后一直收到 `error` 帧 | 网关 WS 业务帧处理未实装 | 当前 `im-gateway` 仅实现 `auth` 与 `ping`/`pong`；发消息请先用 REST `POST /v1/conversations/{id}/messages` 验证（见 [API-Protocol §9](API-Protocol)） |
| `SendMessageAsync` 一直超时 | 网络问题，或触发 `RATE_LIMITED` | 查看 SDK 日志中的 `error.code`；默认单用户每分钟 60 条；`RATE_LIMITED` 读 `Retry-After` 退避重试 |
| 重复收到同一条消息 | 客户端未按 `message_id` 去重，或应用层重复调用 SendMessage | 确认补拉与实时推送重叠处按 `message_id` 去重；确认每次用户操作只生成一个 `idempotency_key` |
| 消息重复入库 | **重试时重新生成了 `idempotency_key`** | 重试必须复用**同一个** key，否则幂等失效 |
| 好友申请 respond 返回 409 | 该申请已被处理过（`INVALID_STATE_TRANSITION`） | 刷新本地申请列表；注意 respond **不走**幂等成功语义，与发消息不同 |
| 发送消息返回 404 | 会话不存在或当前用户非成员 | 确认 `conversation_id` 正确且 user 在 `conversation_members` 中 |
| Guest 身份创建群聊失败 | Guest 受限 | `users.kind='guest'` 仅可创建/加入 `kind='dm'` 会话 |
| 媒体上传后消息发不出去 | `media_id` 为 nil 或 content 超限 | `MESSAGE_TOO_LARGE` 为 64KB 上限；确认 `media_id` 是合法非 nil UUID |
| 全服掉线后大量连接失败 | 重连未加抖动导致击穿 | SDK 应使用 Full Jitter 指数退避；自研客户端务必加随机抖动 |

---

## 8. Console / 其他引擎现状（如实说明，不夸大）

| 目标平台 | 当前支持程度 |
|---|---|
| **Unity** | MVP 唯一目标客户端。五步模型 + C# SDK 为设计目标形态，**SDK 代码尚未落地**（v0.1 Draft） |
| **Unreal** | ❌ MVP 不提供官方 SDK。需自建 Rust Core + C ABI Adapter，属非 MVP 交付物。纯文字 IM 场景可直接走 REST/WebSocket 协议自行封装，不强制等待官方 SDK |
| **Godot** | ❌ MVP 不提供官方 SDK。可直接走 WebSocket 协议自行封装（Godot 支持 WS 原生） |
| **C ABI** | SRS 标记为 **Candidate**，需 PoC 验证跨平台可行性（主要服务 Unity IL2CPP / Unreal C++ / 原生游戏） |
| **PlayStation / Xbox / Switch** | ⚠️ 状态 **Unknown / Requires Vendor Approval**，不在 MVP 承诺范围 |
| **Web / JS** | 可直接走 WebSocket，无需 C ABI |
| **语音（Party/Guild 语音）** | ❌ 不在 MVP 范围，单独设计，V1 交付 |

### 8.1 自研客户端最小实现建议

若不想等官方 SDK，最小可用客户端只需实现四件事：

1. `POST /v1/auth/guest` 或由你的服务器 `token/exchange` 换取 `access_token`
2. 连 `/v1/ws` → 首帧 `auth` → 30s 周期 `ping`
3. 记录每会话 `last_known_sequence`，断线重连后用 `after_sequence` 补拉
4. 业务写操作携带 `req_id` + `idempotency_key`，按 `ack.req_id` 匹配响应

---

## 9. 待补充 / 已知缺口

| # | 事项 | 现状 |
|---|---|---|
| 1 | Unity SDK 代码 | 仓库内**无** C# 实现，`ImClient` / `ImConfig` / `ImContent` 为设计目标接口 |
| 2 | WS 业务帧处理 | `im-gateway` 的 WS handler 未实装 `send_message` 等业务帧，当前返回错误帧 |
| 3 | `message_new` 帧 | 协议已定义但 `ServerFrame` 枚举缺 `MessageNew` 变体；实时消息推送需暂依赖 REST 补拉 |
| 4 | Headless Client 模式 | `SDK-FR-003`（无 UI，仅协议+状态机）尚未提供 |
| 5 | SDK 遥测 | `SDK-FR-004` 连接成功率/延迟上报为 P1，MVP 默认关闭 |
| 6 | Match/Lobby TTL 回收 | `GAME-SOC-002` 为 P1，MVP 未实现自动 TTL |
| 7 | GameGuard 兼容性 | 风险矩阵中 EAC / BattlEye / Vanguard 已列，**GameGuard 未覆盖**，需 PoC-07 验证 |
| 8 | HUD 技术选型 | Tauri 或等效 webview 容器**待 ADR** 拍板 |
| 9 | 独占全屏 HUD 置顶 | MVP 方案不支持，V1 Engine Plugin 补齐 |
