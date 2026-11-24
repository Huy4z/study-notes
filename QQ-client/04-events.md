# 04 · 事件模型：QQ 原生事件 → OneBot 事件

> 本章回答：QQ 侧发生的事（新消息、撤回、入群、禁言、好友申请、机器人掉线……）如何被桥接发现、归一、去重，最后变成 OneBot 的 `post_type` 事件推给应用。

---

## 1. OneBot v11 事件模型速览

OneBot v11 的所有事件都是一个 JSON 对象，用 `post_type` 区分四类：

| post_type | 用途 | 典型事件 |
| --- | --- | --- |
| `message` | 收到消息 | `message`（含 `message_type`: `private`/`group`，`sub_type`: `friend`/`group`/`other`） |
| `message_sent` | 自己发出的消息（可选） | 同 message 结构，`post_type: message_sent` |
| `notice` | 通知 | `group_recall`、`friend_recall`、`group_increase`、`group_decrease`、`group_admin`、`group_ban`、`group_card`、`group_upload`、`group_msg_emoji_like`、`essence`、`notify`（poke/lucky_king/honor）、`friend_add`、`offline_file`、`client_status` |
| `request` | 请求 | `friend_request`、`group_request` |
| `meta_event` | 元事件 | `lifecycle`（`enable`/`connect`/`disable`）、`heartbeat` |

所有事件都带 `time`、`self_id`；消息类事件还带 `message_id`、`user_id`、`message`、`raw_message`、`font`、`sender` 等。

**桥接要做的事**：把 QQ 的各种“原生事件形态”映射到这张表，并补上 OneBot 需要的字段（`self_id`、`sender` 子对象、`target_id`、`operator_id` 等）。

---

## 2. 事件从哪来：三路来源与归一化

（来源细节见 `02-native-session-model.md` §6）

| 来源 | 形态 | 为什么需要它 |
| --- | --- | --- |
| **内核监听器** | QQ 主进程里注册的 `NodeIKernelMsgListener` 等回调 | 字段已解码，最省事；但 QQ 只暴露部分能力 |
| **SSO 推送包** | 服务器下发的 protobuf 包（`MsgPush`、`KickNT` 等） | 更接近真实事件流，能拿到监听器没暴露的事件 |
| **灰条/消息内事件** | 消息流里的 `NTMsgType=GRAYTIPS` 消息 | 撤回、禁言、入群、设精等大量通知“藏在消息里” |

**归一化**：同一种通知可能以多种形态出现（例：撤回 = `onMsgRecall` 回调 + 灰条消息 + `recallTime` 更新），成熟实现必须：

1. 为每种事件定义内部统一结构（SnowLuma 的 `QQEventVariant`）；
2. 多源监听，按事件键去重；
3. 以“权威源”为准（NapCat 注释：撤回灰条是权威来源，`onMsgRecall` 查询可能返回更新后的消息）。

---

## 3. 消息事件映射

### 3.1 三类会话 → `message_type` / `sub_type`

| QQ 会话 | `chatType` | OneBot |
| --- | --- | --- |
| 好友私聊 | `KCHATTYPEC2C = 1` | `message_type: private`, `sub_type: friend` |
| 群聊 | `KCHATTYPEGROUP = 2` | `message_type: group`, `sub_type: normal` |
| 临时会话（群内发起） | `KCHATTYPETEMPC2CFROMGROUP = 100` | `message_type: private`, `sub_type: group` |
| 陌生人/其他 | `99/101/102/103/…` | 多为 `private` + `sub_type: other` |

### 3.2 字段对照

| OneBot 字段 | QQ 原生字段（NapCat `RawMessage`） | SnowLuma `GroupMessage` 等 |
| --- | --- | --- |
| `self_id` | 登录账号 UIN | `QQEvent.selfUin` |
| `time` | `msgTime`（秒） | `QQEvent.time` |
| `message_id` | `MessageUnique.createUniqueMsgId(...)` 或映射后的 ID | `msgId`（经解析器） |
| `group_id` | `peerUin`/`peerUid`（群） | `groupId` |
| `user_id` | `senderUin` | `senderUin` |
| `message` | `elements` → 段数组 | `elements` → 段数组 |
| `raw_message` | string 格式下的 CQ 码 | — |
| `font` | 固定 0 | — |
| `sender.nickname` | `sendNickName` | `senderNick` |
| `sender.card` | `sendMemberName`（群名片） | `senderCard` |
| `sender.role` | 群角色 | `senderRole` |
| `sub_type` | `chatType` 决定 | 事件 kind 决定 |

SnowLuma 的类型化消息事件里还额外保留了“序号语义”，便于桥接做去重/排序与私聊撤回：

```ts
// SnowLuma/packages/protocol/src/events.ts（节选）
export interface FriendMessage extends QQEvent {
    kind: 'friend_message';
    senderUin: number;
    peerUin?: number;
    senderUid?: string;
    senderNick: string;
    msgSeq: number;              // 发送者本地序列
    ntMsgSeq?: number;           // 双向 C2C 序列
    clientSeq?: number;          // 私聊撤回用
    sequenceAuthoritative?: boolean;
    msgId: number;
    elements: MessageElement[];
}
```

`sequenceAuthoritative` 的作用：某些来源（如历史拉取）的 `msgSeq` 不只是一端序号，转换层需要知道“这个序号能不能直接当 message_seq 用”。

### 3.3 自己发的消息（`message_sent`）

OneBot 的 `message_sent` 是可选项。三项目的做法：

- **NapCat**：`onAddSendMsg` 里跟踪发送状态（`SendStatusType.KSEND_STATUS_SENDING`），成功后若有 `reportSelfMessage` 配置则 emit 消息事件；同时 `eventWrapper.registerListen('NodeIKernelMsgListener/onMsgInfoListUpdate', predicate, 1, 10*60*1000)` 跟踪发送结果；
- **SnowLuma**：`OneBotInstance.recentSelfSentEvents` + `SELF_SENT_ECHO_WINDOW_MS`，在“发送成功回显”和“事件流里自己的消息”之间去重；
- **Lagrange 历史适配器**：无单独 `message_sent`，自己发的消息通过事件流过滤后可选上报。

---

## 4. 通知事件（notice）映射

这是映射最复杂的部分。QQ 的通知来源是：**灰条子类型**（见 `02` §4.4）+ **专用监听器回调** + **独立推送包**。

### 4.1 完整映射表

| OneBot notice | `notice_type` | QQ 来源 | 关键字段 |
| --- | --- | --- | --- |
| 群撤回 | `group_recall` | `GrayTip(subType=REVOKE=1)` 或 `onMsgRecall` | `group_id`、`user_id`、`operator_id`、`message_id` |
| 好友撤回 | `friend_recall` | `GrayTip(REVOKE)` 或 `onMsgRecall` | `user_id`、`message_id` |
| 群成员增加 | `group_increase` | `GrayTip(subType=GROUP)` / 加群通知 | `group_id`、`user_id`、`operator_id`（邀请人）、`sub_type` |
| 群成员减少 | `group_decrease` | `GrayTip(GROUP)` / 退群/踢人通知 | `group_id`、`user_id`、`operator_id`、`sub_type`（leave/kick/kick_me） |
| 群管理变更 | `group_admin` | `GrayTip(GROUP)` 的 setAdmin 子类 | `group_id`、`user_id`、`sub_type`（set/unset） |
| 群禁言 | `group_ban` | `GrayTip(GROUP)` 的禁言子类 / 群通知 | `group_id`、`user_id`、`operator_id`、`duration` |
| 群名片变更 | `group_card` | `GrayTip(GROUP)` 改名片 | `group_id`、`user_id`、`card_new`、`card_old` |
| 群文件上传 | `group_upload` | `GrayTip(subType=FILE=10)` | `group_id`、`user_id`、`file{id,name,size,busid}` |
| 群表情回复/点赞 | `group_msg_emoji_like` | `GrayTip(subType=EMOJIREPLY=3)` | `group_id`、`message_id`、`likes` |
| 设精 | `essence` | `GrayTip(subType=ESSENCE=7)` | `group_id`、`message_id`、`operator_id`、`sub_type` |
| 好友添加 | `friend_add` | `GrayTip(subType=BUDDY=5)` / 好友列表变化 | `user_id` |
| 戳一戳 | `notify` + `sub_type: poke` | `GrayTip(aioOp)` / `FaceElement.pokeType` | `target_id`、`user_id`、`group_id?` |
| 群荣誉 | `notify` + `sub_type: honor` | 群荣誉通知 | 依赖 QQ 暴露情况 |
| 运气王 | `notify` + `sub_type: lucky_king` | 红包相关灰条 | 部分实现不支持 |
| 离线文件 | `offline_file` | 离线文件通知 | 部分实现不支持 |

### 4.2 三项目的事件清单对照

**SnowLuma** 的转换注册表（`packages/onebot/src/event-converter/index.ts:81` 的 `CONVERTERS`）直接列出了它支持的全部事件：

| 内部事件 kind | OneBot 侧 |
| --- | --- |
| `friend_message` / `group_message` / `temp_message` | `message` |
| `group_member_join` / `group_member_leave` | `notice.group_increase` / `group_decrease` |
| `group_mute` | `notice.group_ban` |
| `group_admin` | `notice.group_admin` |
| `group_recall` / `friend_recall` | `notice.group_recall` / `friend_recall` |
| `friend_add` | `notice.friend_add` |
| `group_card_change` | `notice.group_card` |
| `group_essence` | `notice.essence` |
| `group_file_upload` | `notice.group_upload` |
| `group_msg_emoji_like` | `notice.group_msg_emoji_like` |
| `group_name_change` / `group_title_change` | 群名/群头衔变更（扩展或 notice） |
| `group_poke` / `friend_poke` | `notice.notify.poke` |
| `friend_input_status` | 输入状态（扩展 notice） |
| `friend_profile_like` | 资料卡点赞（扩展 notice） |
| `bot_offline` | `meta_event.lifecycle` 或 notice |
| `friend_request` / `group_invite` | `request.friend_request` / `request.group_request` |

注意 `CONVERTERS` 是**按 kind 全量声明**的映射（值可为 `null` 表示该事件不产出 OneBot 事件），这样编译器能保证“新增内部事件必须显式决定如何转换”，避免默默丢事件。

**NapCat** 把事件按 OneBot 四类分目录：`packages/napcat-onebot/event/{message,notice,request,meta}/`，每个文件一个事件类，继承 `OneBotEvent` 基类；由 `NapCatOneBot11Adapter` 的监听器回调里 `emitEvent(new OB11GroupMessage(...))`。其通知事件的 QQ 来源主要是监听器 + 灰条解析（`onMsgInfoListUpdate` 里 `getRecallElement` 等）。

**Lagrange 历史 OneBot 适配器**：事件模型基于 `Lagrange.Core/Events/EventArgs/` 的强类型事件（`BotGroupRecallEvent`、`BotFriendRequestEvent`、`BotGroupMemberIncreaseEvent`…），在 `Lagrange.OneBot/Entity/Message/` 与事件处理器中直接转 `OneBotNoticeEvent` 等；`MessageService` 注册 `BotMessageEvent` 处理消息。事件种类取决于协议层暴露的 `Events/EventArgs` 清单。

### 4.3 撤回事件的工程细节

以 NapCat 为例（`packages/napcat-onebot/index.ts`）：

1. `onRecvMsg` 处理消息流里的灰条：从 `elements` 里找撤回灰条（`getRecallElement`），解析出被撤回的 `msgSeq`/操作者；
2. `onMsgRecall(chatType, uid, msgSeq)` 也注册回调，但只用 `queryMsgsWithFilterExWithSeq` 补查，因为“按 seq 查询可能返回更新后的消息”；
3. 两路都会产出 `group_recall`/`friend_recall`，因此有去重缓存：`RECALL_EVENT_DEDUP_MAX_SIZE=1000`、时钟偏移容忍 `CLOCK_SKEW=30s`；
4. 去重键通常是 `(chatType, peerUid, msgSeq/msgId)`。

SnowLuma 对应的是 `packages/protocol/src/msg-push/sysmsg-dedup.ts`（系统消息去重）与 `WARN_EVENT_KINDS`（对易缺上下文的 kind 打警告，见 `packet-pipeline.ts`）。

---

## 5. 请求事件（request）映射

| OneBot request | QQ 来源 | 关键字段 | 后续动作 |
| --- | --- | --- | --- |
| `friend_request` | 好友申请推送 / 好友列表变化 | `user_id`、`comment`、`flag` | `set_friend_add_request(flag, approve)` |
| `group_request`（加群邀请/申请） | 群通知：邀请入群 / 申请加群 | `group_id`、`user_id`、`comment`、`flag`、`sub_type`（add/invite） | `set_group_add_request(flag, sub_type, approve, reason)` |

工程要点：

- **`flag` 是桥接自造的句柄**：QQ 侧请求标识不是 OneBot 的 `flag`，桥接需维护 `flag → 原生请求上下文` 的映射（NapCat 用请求对象缓存；SnowLuma 有 `GROUP_REQUESTS.md` 语义文档，`resolveGroupJoinRequest` 依赖 `groupInvites`）；
- **请求会过期**：缓存要有 TTL，超时后 approve 会失败；
- **批准/拒绝是动作**：见 `05-actions.md` 的 `set_friend_add_request`/`set_group_add_request`；
- **群邀请与加群申请是两种 sub_type**，QQ 侧来源也不同（群通知灰条 vs 请求包）。

SnowLuma 的 `packet-pipeline.ts` 依赖 `resolveGroupJoinRequest(groupId, uid, subType, invitedUid?)`，说明请求事件的解析需要“群 + 用户 + 子类型 + 邀请人”四要素。

---

## 6. 元事件（meta_event）映射

| OneBot meta | 触发 | 说明 |
| --- | --- | --- |
| `lifecycle` + `sub_type: enable` | 桥接启动/账号上线 | 常伴随 `connect` |
| `lifecycle` + `sub_type: connect` | 应用（WS 客户端）连上 | 由网络层产生，不是 QQ 事件 |
| `lifecycle` + `sub_type: disable` | 桥接关闭/掉线 | `bot_offline` 的一个映射 |
| `heartbeat` | 周期心跳（默认 30s） | 携带 `status`（`online`/`good`）、`interval` |

注意区分**两个层面**：

- **QQ 登录态**：`BotOnlineEvent`/`BotOfflineEvent`/`KickNT`（被踢下线）——是 QQ 侧事实；
- **桥接连接态**：OneBot 网络适配器的连接/断开/心跳——是应用侧事实。

成熟实现会把两者都映射到 `meta_event`，但语义要写清楚。SnowLuma 的 `HEARTBEAT_INTERVAL=30000`（`onebot/src/instance.ts`）；NapCat 的 ws-server `heartInterval: 30000`。

---

## 7. 事件流水线的工程问题

### 7.1 转换注册表

SnowLuma 用**全量映射 + 编译期校验**：

```ts
// packages/onebot/src/event-converter/index.ts（概念示意）
export type ConverterRegistry = { [K in QQEventVariant['kind']]: ConverterFor<K> | null };
export const CONVERTERS: ConverterRegistry = {
  friend_message: convertFriendMessage,
  group_message: convertGroupMessage,
  temp_message: convertTempMessage,
  group_recall: toNotice,
  ...
};
```

好处：内部事件类型新增时，`ConverterRegistry` 编译失败，强迫作者决定“支持 / 显式不支持”。

### 7.2 上下文注入

转换器不是纯函数，需要 `ConverterContext`：

```ts
export interface ConverterContext {
  selfId: number;
  imageUrlResolver: ...;
  mediaUrlResolver: ...;
  messageIdResolver: ...;
  mediaSegmentSink: ...;
}
```

NapCat 的对应物是 adapter 上的 `core/apis`（`GroupApi`、`UserApi`、`MsgApi`…）与 `context`。

### 7.3 广播与过滤

事件最终要发给所有网络适配器（HTTP client、ws client、ws server 的反向连接）：

- NapCat：`OB11NetworkManager.emitEvent/emitEvents/emitEventByName`（`network/index.ts`），按配置把事件推给匹配的适配器；
- SnowLuma：`OneBotInstance.networkManager` + 每连接的状态；
- 过滤维度：适配器类型、是否 `reportSelfMessage`、`messagePostFormat`、事件白名单（部分实现支持 `enableForcePushEvent` 等）。

### 7.4 顺序与批量

- 一批推送包可能对应多条消息：应逐条转换、逐条推送，保持 `msgSeq` 顺序；
- 不要在转换层做长时间阻塞（例如同步等媒体 URL），否则会拖慢整个事件流；SnowLuma 的媒体解析是异步 resolver，NapCat 的 URL 换取也是异步的。

### 7.5 事件幂等

应用侧可能重连并收到重复事件（取决于推送策略）。桥接能做的是：

1. 事件级去重（撤回等易重复事件）；
2. 消息事件带稳定 `message_id`，让应用自己去重；
3. 不承诺 exactly-once，文档里写清楚“至少一次”。

---

## 8. 事件清单对照（三项目）

| 能力 | NapCat | SnowLuma | Lagrange（Milky/历史 OneBot） |
| --- | --- | --- | --- |
| 私聊消息 | ✅ `OB11PrivateMessage` | ✅ `friend_message` | ✅ `BotMessageEvent`→private |
| 群消息 | ✅ `OB11GroupMessage` | ✅ `group_message` | ✅ `BotMessageEvent`→group |
| 临时会话 | ✅ | ✅ `temp_message` | ✅ `BotStranger`→temp |
| 群撤回 | ✅ | ✅ | ✅ `BotGroupRecallEvent` |
| 好友撤回 | ✅ | ✅ | ✅ `BotFriendRecallEvent` |
| 入群/退群 | ✅ | ✅（join/leave） | ✅（increase/decrease） |
| 禁言 | ✅ | ✅ | 事件存在（Milky 部分未实现） |
| 管理员变更 | ✅ | ✅ | ✅（`BotGroupSetAdminNotification`） |
| 群名片变更 | ✅ | ✅ | ✅ |
| 戳一戳 | ✅ | ✅ | ✅ `BotGroupNudgeEvent` |
| 表情回复 | ✅ | ✅ | ✅ `BotGroupReactionEvent` |
| 好友申请 | ✅ | ✅ `friend_request` | ✅ `BotFriendRequestEvent` |
| 群邀请/加群申请 | ✅ | ✅ `group_invite` | ✅ `BotGroupInviteNotificationEvent` / `BotGroupJoinNotificationEvent` |
| 输入状态 | ✅ | ✅ `friend_input_status` | 部分 |
| 掉线 | ✅ `onKickedOffLine` | ✅ `bot_offline` | ✅ `BotOfflineEvent` / `KickNT` |
| 心跳 | ✅ | ✅ | 由 Milky/适配器实现 |

> “✅”表示该实现有对应事件源；具体 OneBot 字段完整度要按 `06/07/08` 三章核对。
>
> **Lagrange 列的读法**：该列指 `Lagrange.Core` 协议层/`Lagrange.Milky` 的事件能力。**已移除的历史 `Lagrange.OneBot` 适配器只推送 `message` 与 `meta_event`，没有 notice/request**（`08` §5 有 git 历史证据）——所以“Lagrange 有撤回事件”与“历史 OneBot 适配器会推 `group_recall`”不是一回事。

---

## 9. 常见坑与验收清单

| 坑 | 现象 | 处理 |
| --- | --- | --- |
| 灰条解析漏字段 | 撤回的 `operator_id` 缺失 | 从 `revokeElement.operatorUid` 转 UIN，失败时降级为 `user_id` |
| 撤回重复 | 应用收到两次 `group_recall` | 多源 + 去重缓存（键 + TTL） |
| 旧消息刷屏 | 启动后事件洪泛 | `bootTime` 过滤（NapCat） |
| 自己消息重复 | `message_sent` 与事件流重复 | `recentSelfSentEvents` 窗口去重 |
| 请求 flag 过期 | approve 失败 | flag TTL + 缓存清理 |
| 频道消息混入 | `guildId` 非空的群事件 | 过滤 guild 渠道或单独支持 |
| 事件顺序错乱 | 应用状态机错乱 | 按 `msgSeq` 排序、批量逐条发 |
| 元事件语义混淆 | 应用误判在线状态 | 区分 QQ 登录态与桥接连接态 |

验收：订阅全部事件类型跑一天，统计每类事件计数与去重命中；对撤回/入群/禁言做“原生触发 → OneBot 事件”对照测试。

---

## 10. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| SnowLuma 事件转换注册表 | `SnowLuma/packages/onebot/src/event-converter/index.ts:81`（`CONVERTERS`）、`ConverterContext`、`ConverterRegistry` |
| SnowLuma 内部事件类型 | `SnowLuma/packages/protocol/src/events.ts`（`QQEventVariant` 各 kind） |
| SnowLuma 事件管线 | `SnowLuma/packages/protocol/src/packet-pipeline.ts`（`CmdParser`、`WARN_EVENT_KINDS`、`IncomingPacketPipeline`） |
| SnowLuma 去重 | `SnowLuma/packages/protocol/src/msg-push/sysmsg-dedup.ts` |
| NapCat 事件目录 | `NapCatQQ/packages/napcat-onebot/event/{message,notice,request,meta}/`、`event/OneBotEvent` 基类 |
| NapCat 监听与去重 | `NapCatQQ/packages/napcat-onebot/index.ts`（`onRecvMsg:311`、`onMsgInfoListUpdate`、`onMsgRecall`、`onAddSendMsg`、`onKickedOffLine`） |
| NapCat 广播 | `NapCatQQ/packages/napcat-onebot/network/index.ts:22`（`emitEvent`）、`network/adapter` |
| NapCat 请求处理 | `NapCatQQ/packages/napcat-onebot/action/request/`、`action/user/`、`action/group/` |
| Lagrange 事件类型 | `LagrangeV2/Lagrange.Core/Events/EventArgs/*.cs`、`Events/EventInvoker.cs:23` |
| Lagrange 历史事件转换 | `Lagrange.OneBot/Entity/Message/*.cs`、`Lagrange.OneBot/Message/MessageService.cs`（commit `1745bf2`） |
| 心跳与连接 | `SnowLuma/packages/onebot/src/instance.ts`（`HEARTBEAT_INTERVAL=30000`）、`NapCatQQ/.../config/config.ts`（`heartInterval`） |
