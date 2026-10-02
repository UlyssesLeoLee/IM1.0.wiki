# 语音子系统（Voice Subsystem）

> 整理自仓库 `docs/LiveKit-Voice-Subsystem.md`（v0.1 Draft，主调查文档）与 `docs/SRS.md` §17。
>
> ⚠️ **来源文档的证据纪律**：源文档对「公开资料无法确认」「涉及法律判断」「未经压测」分别标记 **LEGAL-REVIEW**、**BENCHMARK REQUIRED**、**ADR REQUIRED**。本页**原样保留**这些标注，不把「待验证 / 未决」写成已定案。

---

## 1. 为什么需要语音子系统

游戏中「队伍协作」天然要求语音，文字聊天在战斗节奏下不可用。语音是**高带宽、高实时性**的服务，与 IM Core 的可靠性诉求不同，需要独立的失败域。

### 1.1 与文字 IM 的关系：一条不可破的红线

> **任何语音相关组件（LiveKit / TURN / Voice Control Service）故障，文本 IM（消息 / 好友 / Presence / 历史）必须保持完全可用。**

验证方式为**混沌测试**：故意关闭 Voice 相关全部组件，回归 IM Core 全部 P0 用例应 100% 通过。

| 组件故障 | 对进行中的通话 | 对新通话 | 对文字 IM |
|---|---|---|---|
| Media Node Pod / K3s 节点 Down | 该节点承载的通话中断 | 路由到其他节点 | ✅ 不受影响 |
| TURN（内置）不可用 | 依赖 TURN 的连接可能中断 | 直连仍可能成功 | ✅ 不受影响 |
| **Voice Control Service Down** | **进行中通话不受影响**（已签发 Token 仍有效） | 无法签发新 Token | ✅ 不受影响 |

> Voice Control Service 宕机时**存量通话继续可用**，这是 Token 一次性签发 + LiveKit 独立运作的直接结果。

### 1.2 优雅降级路径

空间语音计算失败 / 超时 → 降级为 **Party Voice**（放弃精细空间订阅）→ 若 Party Voice 也不可用 → **Text Chat**（IM Core 独立可用）。AI Voice（NPC / 翻译）故障 → 不影响 Human Voice。TURN 不可用 → 优先尝试常规 ICE 直连路径，而非直接判定语音整体不可用。

> 源文档要求：以上路径均需在 PoC 中**实测验证**触发条件与实际表现，不能仅停留在设计意图（见 §7）。

---

## 2. LiveKit 选型调查

### 2.1 架构形态

LiveKit 是**可自托管的 WebRTC SFU 实时媒体基础设施**，含 Server、多语言 Client/Server SDK、Egress / Ingress / Agents 等周边组件。源文档的关键判断：

> LiveKit **不理解** IM、好友、Guild、Party、Match 等业务概念，也不提供空间语音的兴趣管理能力。

因此架构上**严格限定 LiveKit 为 Media Plane**：

```
IM / Game Platform → Voice Control Plane（Rust，自建）
   → LiveKit (Media Plane) ── coturn（可选/按需） → RTP/RTCP over UDP（客户端 ⇄ Media Node）
```

**边界铁律**：LiveKit 不持有 IM User、Conversation、Guild、Tenant 等业务实体；这些实体只存在于 IM Core / Game Extension / Voice Control Service 中，LiveKit 仅接收「已授权的 Room + Participant + Grant」指令。

### 2.2 License 结论（如实转述，含未决项）

**已确认部分**：LiveKit Server 与主流 Server/Client SDK 仓库采用 **Apache License 2.0** —— 允许商业使用、修改、私有部署、闭源产品集成，**无需公开己方源码，无 SaaS Clause**（非 AGPL/SSPL/BUSL 类限制型许可）。**自托管无授权费、无按分钟计费、无参与人数上限**，仅承担自有服务器成本。

**LEGAL-REVIEW 未决项（源文档原样保留）**：
**01** 需逐一确认本项目实际使用的**每个 SDK 仓库**的 License 头是否一致为 Apache-2.0，不能仅以 Server 仓库许可证代表全部子仓库，需在详细设计阶段由法务/合规复核每个被引入仓库的 LICENSE 文件原文；**02** LiveKit Cloud（SaaS 托管服务）本身**不是开源软件**，若未来使用而非自托管需重新评估其服务条款，本项目结论**基于自托管路径**；**03** 修改 LiveKit 源码用于内部商业产品在 Apache-2.0 下允许，但若计划对外分发修改版二进制/源码，需保留原始版权声明与 NOTICE 文件，建议法务出具**一次性合规清单**。

源文档的**非法律意见**结论（供工程决策参考，非最终定论）：

> 现有公开信息支持「作为内部组件用于闭源商业 IM，无需开源本项目代码」的使用方式；**最终以法务复核为准**。

### 2.3 为什么选它 / 为什么不选其他方案

| 维度 | LiveKit | mediasoup | Janus | 自研 SFU |
|---|---|---|---|---|
| License | Apache-2.0，商用友好 | ISC，同样宽松 | **GPLv3（默认），商业闭源需另购商业授权（LEGAL-REVIEW）** | 自主，但需自行承担全部合规设计 |
| Rust 集成 | ✅ 官方 `rust-sdks`，契合度最高 | ❌ 无原生 SDK | ❌ 无原生 SDK | 完全自主 |
| 游戏 SDK | Unity 官方成熟 | ❌ 无游戏引擎官方 SDK | ❌ 无游戏引擎官方 SDK | 需完全自研 |
| K3s | 官方 Helm Chart，hostNetwork 约束明确 | 需自行设计 | 需自行设计 | 完全自主 |
| 空间语音 | 无原生支持，需自建 | 无原生支持 | 无原生支持 | 需自建 |
| 开发成本 | 低（开箱即用最完整） | 中高 | 中高 | 最高 |

**选型结论（源文档原文）**：LiveKit 在「Rust 生态契合度 + Unity SDK 成熟度 + License 商用友好 + 开箱即用运维成熟度」上优于 mediasoup 和 Janus，是当前**综合成本最低的起点**。mediasoup 是「若未来需更深度定制媒体路由逻辑」时的合理候补；Janus 因默认 GPLv3 与本项目「全开源可商用无限制」约束存在摩擦，**不推荐**。自研 SFU 在 MVP/V1 投入产出比最差。

> ⚠️ 源文档风险登记（RISK-VOICE-011）同时标注：上述结论**随 mediasoup / Janus 版本演进可能过时**，需纳入定期技术雷达复审。

---

## 3. Voice Control Plane 设计

### 3.1 职责划分

| 职责 | Control Plane（自建 Rust） | Media Plane（LiveKit） |
|---|---|---|
| 用户/租户/Guild/Party 身份与权限 | ✓ | ✗ |
| VoiceScope → Room 映射决策 | ✓ | ✗ |
| Token 签发（grants：canPublish/canSubscribe） | ✓（调用 LiveKit Server API 生成） | 校验并执行 |
| Room 生命周期（创建/销毁/TTL） | ✓ 发起 | 执行 |
| 订阅关系动态调整（如空间语音 unsubscribe） | ✓ 决策 | 执行 |
| RTP 转发、Opus 编解码、ICE/TURN | ✗ | ✓ |
| Mute/Kick/Ban 的**业务判定** | ✓ 判定 | 执行（Server API） |
| 审计日志、Rate Limit、Tenant 隔离 | ✓ | ✗ |

### 3.2 与 IM Core 的关系

身份映射链路：`IM User (UUID) + Device Session` → `Voice Identity = f(tenant_id, game_id, im_user_id, session_id)` → `LiveKit Participant Identity`（string，Room 内全局唯一）。

**Core 数据模型零污染原则**：`Room.name` / `Room.metadata` 可携带 `voice_scope`、`tenant_id`、`game_id` 等**引用字段**，但 **IM Core 数据库 Schema 不新增语音专有字段**（呼应 SRS 约束 `IM-CONV-002`）。

### 3.3 谁负责鉴权与授权

**Voice Control Service 是唯一的鉴权与授权决策方**，LiveKit 只做校验与执行。Token 由 Control Service 私钥签名，内嵌 Room 名 + grants + 过期时间；**生命周期短期**（建议 ≤ 10 分钟，**BENCHMARK REQUIRED** 确认对高频重连的影响），**单 Room 单次有效、不可跨 Room 复用**。多设备强制**单一活跃 Voice Session**（新设备加入时先使旧 Participant 断开）；断线重连时 Voice Identity 嵌入的 Session 版本号使旧 Token **立即失效**（服务端主动 Revoke）；Guest 沿用 IM Core 的 Guest Identity，派生规则一致。客户端 SDK **不暴露**「请求更高权限」的 API，也不持有 LiveKit Server API 密钥。

---

## 4. VoiceScope

`VoiceScope` 是 Control Service 的**内部枚举，不直接写入 LiveKit**，由 Control Plane 映射为 `(Room Name, Room Metadata, Grants)`。

> ⚠️ 源文档明确：同一 Scope 可能对应一个 Room（Party），也可能对应「逻辑分组 + 动态订阅子集」（Proximity）。**映射策略按 Scope 类型独立决策，禁止用单一固定公式处理所有 Scope。**

### 4.1 枚举定义（源文档原始枚举，共 11 种）

| VoiceScope | 载荷 | 适用游戏场景 | 成员可见性规则 | 文档深度 |
|---|---|---|---|---|
| `Direct` | `user_a, user_b` | 一对一私聊语音 | 仅双方互相可听 | ⚠️ 仅有枚举，**规则待补充** |
| `Party` | `party_id` | 队伍 / 组队开黑 | 队内互通；Owner 具 Mute/Kick 业务权限 | ✅ 专章 §5.1 |
| `Team` | `match_id, team_id` | 对战中的单个队伍 | 仅本队互通，**严禁跨队偷听** | ✅ 见 §5.2 矩阵 |
| `Guild` | `guild_id, channel_id` | 公会 / 战盟频道 | 按子频道划分，非全员互通 | ✅ 专章 §5.3（三模型） |
| `Clan` | `clan_id` | 家族 / 血盟 | — | ❌ **未展开，待补充** |
| `Match` | `match_id` | 单局比赛 | 通过 Team / Spectator 分 Room 实现 | ✅ 见 §5.2 |
| `Lobby` | `lobby_id` | 大厅 / 匹配前等待 | — | ❌ **未展开，待补充** |
| `Proximity` | `world_id, region_id` | 开放世界空间语音 | 按距离动态计算 Audible Set | ✅ 专章 §5.4 |
| `Spectator` | `match_id` | 观战席 | 只读订阅，经服务端策略处理 | ✅ 见 §5.2 矩阵 |
| `WorldEvent` | `world_id, event_id` | 世界事件 / 限时活动 | — | ❌ **未展开，待补充** |
| `Custom` | `extension_id, scope_key` | 扩展自定义作用域 | — | ❌ **未展开，待补充** |

> **诚实标注**：源文档对 `Direct` / `Clan` / `Lobby` / `WorldEvent` / `Custom` **仅给出枚举定义，未展开成员可见性规则**。本页如实标注「待补充」，不做推测。

### 4.2 核心约束

**Game Server 始终是游戏世界事实的 Authoritative Source**：玩家位置数据（Proximity 输入）、Party/Guild/Match/Team 成员关系的权威状态、加入/离开语音的业务触发事件，均由 Game Server 提供。Voice Control Service **只是消费者，不重复维护**。此外，**LiveKit 原生不提供基于三维坐标的兴趣管理 / 空间音频能力**，其 Room/Track/Subscription 模型是通用的，不理解「距离」。

---

## 5. 四类核心场景的可见性设计

### 5.1 Party Voice

链路：`Party State (Game Server, authoritative)` →（member_joined / member_left / party_disbanded 事件）→ `Game Extension` → `Voice Control Service`（create/reuse Room `party:{party_id}`、issue Token、on member_left → RemoveParticipant）→ `LiveKit Room`。

- 自动 Join/Leave **完全由 Game Server 权威事件驱动**，客户端不能自行「加入语音」绕开 Party 状态校验。
- Party Owner 的 Mute/Kick 是**业务权限**，由 Control Service 校验 Owner 身份后代为调用 LiveKit API。
- **Self Mute 与 Server Mute 分离实现**：前者仅客户端本地停止发布 Track，后者服务端强制 Mute，二者状态需在 UI 区分显示。
- Party 解散 → Room **立即销毁**（不保留空 Room，避免资源泄漏）。

### 5.2 Match Voice：发布/订阅权限矩阵

一局 5v5 对战 + 观战 + GM（源文档原表）：

| Publisher \ Subscriber | Team A | Team B | Spectator | GM |
|---|---|---|---|---|
| **Team A** | ✓ | ✗ | ✓（延迟/受限，防作弊） | ✓ |
| **Team B** | ✗ | ✓ | ✓ | ✓ |
| **Spectator** | ✗ | ✗ | ✓ | ✓ |
| **GM** | ✓ | ✓ | ✓ | ✓ |

实现：每个 Team 独立 Room（`match:{id}:teamA`）；Spectator 加入只读 Room（聚合双方经服务端策略处理后的流，或仅订阅公共播报）；GM 通过多 Room 加入拥有全局订阅。

> **安全基线**：Grants 由 Control Service 在 Token 签发时**静态确定**，客户端无法通过改 SDK 自行订阅未授权 Track。LiveKit Server 端强制校验 grants，**天然阻止偷听对方 Team**。

### 5.3 Guild Voice：三种模型比较

**Guild Members ≠ Simultaneous Voice Participants**。一个 Guild 可能有 1000+ 成员，但同时在线语音的通常是几十人，因此**不能默认 1 Guild = 1 Room**。

| 模型 | 说明 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| **A. 单 Room 直映射** | 1 Guild = 1 Room | 实现简单 | 大 Guild 时 Participant 过多，**Egress 带宽爆炸** | 小型 Guild（< 100 人） |
| **B. 多子频道 Room** | Guild → 多个 Voice Channel，每个独立 Room | 贴近真实习惯，天然限制单 Room 规模 | 需频道管理 UI/权限 | **推荐**：中大型 Guild |
| **C. 动态临时 Room** | 有人发起才创建，空闲自动销毁 | 资源利用率最高 | 增加生命周期管理复杂度 | Raid / 临时小队，可与 B 组合 |

**推荐（ADR-VOICE-005，Candidate）**：模型 B 为默认，模型 C 用于 Raid 等临时场景，二者组合。**状态为 Candidate，需 PoC 验证后才可定案。**

### 5.4 Proximity Voice（空间语音）

链路：`PlayerPosition { player_id, world_id, x, y, z, orientation }` → `Spatial Interest（AOI）` → `Audible Set: { B: full, C: attenuated, D: weak, E: unsubscribe }` → `Voice Control Service 调整该玩家在 Room 内的 Subscription 集合`。

**关键设计**：Audible Set 变化频率远高于 Party/Guild 场景，**订阅调整必须走轻量增量 API（`UpdateSubscriptions`），不得每次重新签发 Token 或重建 Room**。

**空间计算归属**：**优先复用游戏服务器已有的 AOI / Interest Management**（Grid/Quadtree/Octree/BVH/Spatial Hash 等，游戏后端通常已为战斗/同步实现过）；仅当游戏方无此能力时，才自建轻量 **Grid-based AOI**（语音兴趣半径远大于位置同步精度需求）。**不要在 MVP/V1 自建 Quadtree/Octree/BVH 等复杂空间数据库** —— 源文档五轮自我审查中明确列为**过度工程（Overengineering）删除项**。责任切分上，Network Interest（谁能听见谁）是**服务端**职责，Audio Spatialization（听起来从哪个方向、多远）是**客户端**职责 —— LiveKit 传输标准 Opus 流（**无方向信息**），方向感由客户端引擎音频系统渲染。

> ⚠️ **ADR REQUIRED**：接入 FMOD/Wwise 等第三方音频中间件时，需验证 LiveKit Unity/Unreal SDK 是否暴露原始 PCM buffer 供其接管。

---

## 6. K3s 部署约束

### 6.1 部署形态与硬约束

Control Plane 与 IM Core 共存于同一命名空间（`voice-control-service` 为标准 Deployment，**无需 hostNetwork**；nats / postgres / valkey 共用；语音元数据可共库不同 Schema）。Media Plane 位于**专用节点池**（taint 隔离，**不与其他工作负载混布**），以 `hostNetwork: true` 运行且**每节点单 Pod**。

| 约束 | 内容 |
|---|---|
| **必须 hostNetwork** | rtc.udp/tcp 端口由节点直接处理，**Kubernetes Service 无法代理大范围 UDP 端口** |
| **每节点单 Pod** | 因此**每节点仅能运行一个 LiveKit Pod** |
| **仅 Signaling 可走 LB** | 仅 **7880 端口** Signaling 可走常规 LoadBalancer / Ingress；**Media 流量直连节点公网 IP** |
| **不支持完全私有集群** | **不支持 Serverless / 完全私有集群部署**（无公网出口的集群无法承载 Media Node）。纯内网 K3s 需额外设计 TURN-only 出口方案或放弃跑 Media Node。**标记 `ISS-VOICE-01`（Open Issue）** |
| **不承诺无感知迁移** | Media Node 活跃 Room 状态与 Pod/进程强绑定，节点故障导致该节点通话中断（**无法无缝迁移进行中的媒体会话**）。客户端需 ICE Restart + 重新协商 Room —— 这是**预期行为而非 bug**，需在 Failure Model 与 SLO 中明确声明 |
| **Session Affinity** | Signaling 需与其后续 Media 连接保持一致路由认知。Helm Chart 已处理，**自定义部署需谨慎复刻** |
| **Graceful Shutdown** | 需预留 **Draining 时间**（通知 Control Service 触发客户端迁移，或至少给出「语音即将重连」的用户可感知提示），**不能依赖 K8s 默认 terminationGracePeriod** |

**资源需求** ⚠️ **待补充**：源文档的 K3s 部署章节列出了组件构成与网络端口约束，但**未给出 Media Node 的具体 CPU / Memory requests/limits 数值**，需在 PoC-012 实测后确定。

### 6.2 带宽模型

**Ingress**（进入 SFU）= `Σ(Publisher_i bitrate)`，与订阅者数无关。**Egress**（转发出去，通常是真正瓶颈）= `Σ_room Σ_track (track bitrate × 该 track 的订阅者数)`。

**为什么 100 人 World Voice 不能无脑全互听**（源文档算例）：10 人同时说话、每路 24kbps、每路被其余 99 人全订阅 → `Egress ≈ 10 × 24kbps × 99 ≈ 23.76 Mbps`（单 Room）。这只是**一个** Room 的持续 Egress；若干个这样的 Room 并存，SFU 出口带宽将迅速成为瓶颈，且绝大多数订阅是「玩家根本听不到/不需要听到」的无效转发。

> 这正是 **Interest Management / Subscription Control 存在的核心理由**：将全互听的 O(N²) 转发压力，通过业务规则（Party / Guild 子频道 / 空间兴趣）收敛为远小于 N² 的实际订阅关系。

### 6.3 部署形态与 TURN 选型

**部署形态（ADR-VOICE-004，Candidate）**：比较 K3s 内 hostNetwork（A）、专用节点池强隔离（B）、脱离 K3s 的独立 VM（C）、非 K8s 编排（D）、混合（E）五种。**推荐 MVP/V1 采用 A**；当出现明确多区域/超大规模需求且 A 暴露编排开销大于收益的实证问题时向 E 演进。**不预先采用 C/D**，避免过早引入第二套运维体系。

**TURN（ADR-VOICE-003，Candidate）**：MVP/V1 使用 **LiveKit 内置 TURN**（降低运维复杂度，呼应 SRS「初期禁止过度微服务化」）；当 TURN 流量占比与成本超阈值、或需比 Media Node 更细粒度的地理分布时，再引入独立 coturn。**状态为 Candidate，Needs PoC / 运营数据，当前未定案。**

---

## 7. 安全威胁建模与验证计划

### 7.1 威胁清单

源文档第 35 章（原表含 Attack Path 与 Verification 两列，此处节选三列）：

| Threat | Impact | Mitigation |
|---|---|---|
| **Fake Participant** | 冒充身份说话 / 监听 | Token 由 Control Service 签发并绑定 Identity+Room+grants，客户端无法自签 |
| **Token Theft** | 短窗口内冒用 | 短生命周期 Token + 单 Room 单次有效 |
| **Token Replay** | 重复加入 / 绕过限制 | 服务端记录已消费 Token（或 Room+Identity 唯一性约束），过期强制失效 |
| **Room Enumeration** | 信息泄露、未授权尝试加入 | Room 名含不可预测部分（如 UUID），加入仍需有效 Token 而非仅知道 Room 名 |
| **Unauthorized Subscription** | 偷听（如 Match 偷听对方 Team） | Grants **服务端强制校验**，SFU 层拒绝未授权订阅，不依赖客户端自律 |
| **Unauthorized Publish** | 语音注入 / 骚扰 | `canPublish` grant 校验 |
| **Voice Spam / Audio Flood** | 骚扰其他玩家 | Server Mute/Kick + 举报机制 + 速率限制（异常发布模式检测） |
| **Bot / DoS** | 服务不可用 | Rate Limit（IM Core 统一网关层）+ Token 前置鉴权，**未鉴权请求不触达 LiveKit** |
| **TURN Abuse** | 带宽被盗用、合规风险 | TURN 凭证短期化且与 Voice Session 绑定，**禁止匿名 TURN 使用** |

> 贯穿全文的**统一安全基线**：Grants 由服务端强制执行，而非依赖客户端自律 —— 在 Party / Guild / Match / Proximity 四类场景中一致适用。

**隐私默认：不录音。** LiveKit Egress 具备录制能力但**默认不启用**，仅当租户/游戏显式开启且完成告知同意流程时启用。STT / AI 处理同理，仅在明确 Opt-in 路径才将语音流转交 AI，**默认关闭**。临时音频（Jitter Buffer / 中转缓冲）不构成「留存」。

### 7.2 PoC 清单（共 15 项）与判定标准

001 2 人语音基础可用性 → 建连 < 2s，双向音频正常｜002 10 人 Party 语音 → 全员互通无明显延迟｜003 100 人 Room 容量 → 达到带宽模型预测范围内｜**004 Unity 各平台集成 → 产出各平台确定状态**｜005 Unreal Adapter 可行性 → 延迟增量可接受（**基线待定**）｜006 Proximity 语音 → 调整延迟 < 候选目标（**待定**）｜007 丢包场景（5–20%）→ 20% 丢包内仍可理解对话｜008 高延迟（200–400ms RTT）→ 达到候选延迟目标（**待定**）｜009 TURN 路径验证（强制 relay）→ 成功率 ≥ 99%｜010 节点故障恢复 → 客户端可重连恢复到新节点｜**011 重连（Wi-Fi↔4G 切换）→ 无需完整重新鉴权**｜012 K3s 部署验证 → 外部客户端可成功建连｜013 HUD + 语音联动 → 符合低干扰设计约束｜014 键鼠 Push-to-Talk → 达到候选目标（**基线待定**）｜015 手柄 PTT → 与游戏输入 0 次冲突。

**基准测试（VOICE-BENCH-001）**：测量 100 / 500 / 1K / 5K / 10K+ 并发下的 CPU、Memory、Network、端到端延迟、Packet Loss、Jitter、重连成功率、Publisher/Subscriber 数量的影响。

**方法论要求（源文档强调）**：**单 Room 规模测试**（一个 100 人 Room 能承受多少同时说话者）与 **Cluster 整体并发规模测试**（整个集群同时存在 10000 个独立 2 人通话）**必须分开进行**，二者压力特征完全不同，不得混淆结论。

> ⚠️ **所有具体数字在测试完成前均为 BENCHMARK REQUIRED，不得提前写入 SLO 承诺。**

---

## 8. 引擎 SDK 现状（如实标注）

| 引擎 | 状态 | 说明 |
|---|---|---|
| **Unity** | 官方 SDK 活跃开发 | 官方维护；`client-sdk-unity-web` 覆盖 WebGL。各原生平台（Windows/macOS/Android/iOS）的逐一 GA 状态 **Unknown，需 PoC-004 实测确认**（含麦克风权限/音频路由/后台音频策略） |
| **Unreal** | **Requires Custom Port** | 截至调查时点**未提供正式发布的官方 Unreal SDK**；`rust-sdks` 有相关讨论（Issue，2024-09），显示有意向但**尚无稳定交付物**。方案：Rust Core → C ABI → Unreal C++ Plugin（ADR-VOICE-007，**Needs PoC**） |
| **Godot** | **ADR REQUIRED** | 公开资料未见成熟 SDK。方案为同一 Rust Core → C ABI → GDExtension。是否值得投入需**产品侧确认优先级**，不预先承诺交付时间 |
| **Console**（PS/Xbox/Switch） | **Requires Vendor Approval** | WebRTC 类中间件在主机平台通常需平台方（Sony/Microsoft/Nintendo）审核与专用网络栈适配。公开资料未提供官方主机支持声明，**不得假设可用** |

**跨引擎决策（ADR-VOICE-008，Candidate）**：Rust Voice Core + C ABI 仅供 **Unreal/Godot** 使用；**Unity 继续使用官方 SDK**（成熟度更高、社区更好），不强行统一到自建 Rust Core —— 避免「为了 Rust 而 Rust」。源文档自我审查特别说明：Unreal 状态**如实标注为 Requires Custom Port**，Console 状态**如实标注为 Requires Vendor Approval，不臆测**。

---

## 9. MVP 范围与最终采纳结论

**MVP 验证目标：Party Voice 在 Unity + K3s 上稳定可用，且不影响 IM Core。**

**P0 范围**：Party Voice + Push-to-Talk（Hold/Toggle，键鼠）；Unity 官方 SDK 集成（Windows 优先）；基础 HUD 集成；K3s hostNetwork Media Node（选项 A）+ LiveKit 内置 TURN；Control Service 骨架（Identity Mapping、Token 签发、Party Room 生命周期、Server Mute/Kick）；基础安全（Token 短生命周期 + 签名校验、Grants 强制服务端校验）。**明确不包含**（均为 V1/V2/Future）：AI Voice / 实时翻译、Voice Recording（Egress）、大规模 Guild Voice、Proximity 空间语音、Multi-region、Unreal/Godot SDK。

### 9.1 最终结论：**ADOPT WITH CONDITIONS**

源文档第 48 章最终判断（转述）：**是否适合** —— 适合，作为 **Media Plane** 组件在明确架构边界约束下采用；**架构边界** —— 严格限定为 Media Plane，位于 Control Service 之下，**只处理「已授权的媒体收发」**，不接触 IM Core 数据模型、不参与业务权限判定、不持有游戏社交语义；**LiveKit 已解决** —— SFU 媒体转发、ICE/STUN/TURN 穿透、Opus 编解码传输、Room/Track/Subscription 基础模型、Token 化权限校验、Egress/Ingress 基础设施、Unity 客户端 SDK；**必须自建** —— VoiceScope 业务语义映射、Guild/Party/Match/Proximity 具体规则、空间兴趣管理（Audible Set 计算）、Voice Control Service、Unreal/Godot Adapter、Game Voice SDK 上层封装、HUD 集成、AI Voice 编排；**AI 编排边界** —— **不使用 LiveKit Agents 框架**（与本项目 AI Extension 定位重叠，AI Voice 由 AI Extension 自行编排，仅将 LiveKit 当作媒体收发端点）。

**最大的 5 个风险**：① Unreal/Console SDK 不成熟；② hostNetwork 单 Pod 约束与「不支持私有/Serverless 集群」限制；③ 大规模 Room 的 Egress 带宽/成本失控；④ Media Node 故障导致通话中断（依赖重连而非无缝迁移）；⑤ 空间语音/Guild 映射完全需自建。

**放弃 LiveKit、迁移 mediasoup 或自研的触发信号**（任一出现且经 ADR 复审确认则启动迁移评估，而非直接自研）：① hostNetwork 约束长期无法达成可接受运维成本；② 深度定制媒体路由超出高层 API 边界、需频繁维护私有分支；③ 版本升级持续破坏自建 Adapter，维护成本超过自建 SFU 边际成本；④ 出现更契合 Rust 生态且同样商用友好、社区活跃度反超的替代方案。

> **结论原文**：**ADOPT WITH CONDITIONS**（采纳，附带条件：严格的 Media Plane 边界约束、MVP 范围收紧、Unreal/Console/Multi-region 等自建工作量需提前纳入路线图与资源规划、**License 复核事项需法务闭环**）。

### 9.2 ADR 状态一览

**Confirmed**：VOICE-001 LiveKit Adoption、VOICE-002 Voice Control Plane。**Candidate**：VOICE-003 TURN 架构（Needs PoC/运营数据）、VOICE-004 K3s Media Deployment（推荐 A，Needs PoC-012）、VOICE-005 VoiceScope Mapping（推荐 B+C，Needs PoC-002/003）、VOICE-006 Spatial Voice Architecture（默认复用游戏 AOI，Needs PoC-006）、VOICE-008 Rust Shared Voice Core、VOICE-010 Voice Recording（默认关闭，Needs 法务复核）。**Needs PoC**：VOICE-007 Game SDK Architecture（Unreal/Godot，POC-005）、VOICE-009 Multi-region Media（非 MVP 范围）。

---

## 10. 本页的未决事项汇总

源文档中**明确标记为未验证 / 未决**的条目，本页不作定案表述：

- **LEGAL-REVIEW-01/02/03**：逐 SDK License 复核、LiveKit Cloud 条款、Apache-2.0 对外分发合规清单 —— **待法务闭环**。
- **ISS-VOICE-01**：不支持完全私有 / Serverless 集群 —— **Open Issue**。
- **BENCHMARK REQUIRED**：所有性能数字（Opus Profile 参数粒度、Token ≤ 10 分钟对高频重连的影响、TURN Ratio、APM 开关粒度、LiveKit 自带指标与 Prometheus Exporter 支持范围）—— **测试完成前不得写入 SLO**。
- **ADR REQUIRED**：第三方音频中间件能否接管 PCM buffer；Godot 是否值得投入独立 GDExtension。
- **待补充**：`Direct` / `Clan` / `Lobby` / `WorldEvent` / `Custom` 五种 VoiceScope 的成员可见性规则；Media Node 具体资源 requests/limits。
- **Requires Vendor Approval**：Console 平台 SDK 现状。
- 源文档本身版本为 **v0.1 Draft**，且若干处章节交叉引用编号存在前后不一致。

---

## 相关页面

[Architecture](Architecture) —— IM Core 架构与语音子系统的关系｜[Data-Model](Data-Model) —— Core Schema 零污染原则的落地｜[Deployment](Deployment) —— K3s 部署与运维｜[Observability](Observability) —— 语音指标链路｜[Project-Status](Project-Status) —— IM Core 优先、Voice 后续的产品线顺序｜[Roadmap-and-ADR](Roadmap-and-ADR) —— ADR 候选与版本路线｜[Workflow-and-Process](Workflow-and-Process) —— 研发流程与 RACI
