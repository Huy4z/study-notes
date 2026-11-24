# 02 · QQ NT 原生会话模型

> 目标：在看转换规则之前，先把 QQ 这一侧的“数据模型”讲清楚。**OneBot 的所有别扭之处，几乎都源于 QQ 原生模型与 OneBot 模型的错位**：UIN vs UID、msgId vs msgSeq、元素数组 vs 消息段、灰条 vs 通知。

本章以三个实现共同面对的 QQ NT 数据面为准，并给出它们在各自代码里的落地位置：

- **NapCatQQ**：直接拿 QQ 已解码的 `RawMessage` / `MessageElement`（`packages/napcat-core/types/`）。
- **SnowLuma**：自己 hook 包并解码成 `QQEventVariant` / `MessageElement`（`packages/protocol/src/events.ts`）。
- **LagrangeV2**：自己实现协议，内部模型是 `BotMessage` / `MessageChain` / `IMessageEntity`。

---

## 1. 账号与身份：UIN、UID、self

QQ NT 内部有两套身份标识，这是所有桥接的第一个坑：

| 标识 | 形态 | 用途 | OneBot 侧 |
| --- | --- | --- | --- |
| **UIN** | 数字 QQ 号，如 `10001` | 用户可见账号；OneBot 的 `user_id`/`group_id` | OneBot 只用 UIN |
| **UID** | 字符串，如 `u_xxxxxxxx` | NT 协议内部的身份标识；消息、Peer、@ 大量使用 | 应用不可见，桥接必须翻译 |
| **self UIN / self UID** | 当前登录账号的两个标识 | 判断“是不是我自己发的”、发送时填 sender | `self_id` |

三者的差异导致：

- **@ 人**：OneBot 用 UIN，QQ 元素里往往带 UID（有时同时带 UIN/`atTinyId`）。
- **私聊对象**：`Peer.peerUid` 是对方的 **UID**（NapCat 注释写“群号 / 用户 UID”，群会话里则是群号）。
- **发送者**：`RawMessage` 同时给 `senderUid` 和 `senderUin`（见 §4.1），但某些推送只带 UID，UIN 要靠缓存反查。

NapCat 为此提供了 `NodeIKernelUixConvertService`（`packages/napcat-core/services/NodeIKernelUixConvertService.ts`），并在 `UserApi.getUinByUidV2` 中做转换（如 `onInputStatusPush` 里 `await this.core.apis.UserApi.getUinByUidV2(data.fromUin)`）。

SnowLuma 有专门的 `IdentityService`（`packages/protocol/src/identity-service.ts:129`），维护双向映射与持久化：

```ts
// packages/protocol/src/identity-service.ts（节选）
private readonly uinByUid = new Map<string, number>();
private readonly uidByUin = new Map<number, string>();
private readonly persistedUinByUid = new Map<string, number>();
private readonly persistedUidByUin = new Map<number, string>();
...
async resolveUin(uid: string, groupId?: number): Promise<number | null> { ... }
```

以及“自己的 UID”单一入口 `packages/protocol/src/self-uid.ts` 的 `resolveSelfUid(ctx)`（注释明确：空 uid 会导致发出去的包坏掉，所以禁止各模块各自兜底 `?? ''`）。

Lagrange 的内部模型直接以 `BotContact` 体系表达联系人（`Lagrange.Core/Common/Entity/`）：`BotFriend`、`BotGroupMember`、`BotStranger`、`BotGroup`…它们带 `Uin`，所以 OneBot 转换几乎不需要 UID 反查（这是协议实现的优势之一）。

> **桥接的第一条铁律**：内部所有层以 UID 为准，只在 OneBot 边界转成 UIN；缓存要持久化，否则重启后历史消息/离线事件里的 UID 无法翻译。

---

## 2. 会话模型：Peer 与 ChatType

### 2.1 Peer

NT 用 `Peer` 定位一个会话端点：

```ts
// NapCatQQ/packages/napcat-core/types/msg.ts（节选）
export interface Peer {
  chatType: ChatType;
  peerUid: string;  // 对等方的唯一标识符
  guildId?: string; // 可选的频道ID
}
```

含义取决于 `chatType`：

| 会话类型 | `chatType` | `peerUid` 是 | OneBot 对应 |
| --- | --- | --- | --- |
| 好友私聊 | `KCHATTYPEC2C = 1` | 对方 UID | `message_type=private`, `sub_type=friend` |
| 群聊 | `KCHATTYPEGROUP = 2` | 群号（或群 UID，视上下文） | `message_type=group` |
| 临时会话（来自群） | `KCHATTYPETEMPC2CFROMGROUP = 100` | 对方 UID；来源群另给 | `message_type=private`, `sub_type=group` |
| 陌生人/临时 | `99/101/102/103/…` | 对方 UID | 多数映射为 private |

完整 `ChatType` 枚举很长（NapCat `types/msg.ts` 里从 `KCHATTYPEUNKNOWN=0` 到 `KCHATTYPESERVICEASSISTANTSUB=201`），桥接只需要认识上表这几类，其余按 `unknown` 降级。

### 2.2 消息、会话、群成员的关系

一次群消息推送里，一条消息同时携带：

- **会话**：`chatType=KCHATTYPEGROUP`、`peerUid=<群号>`、`guildId=''`；
- **发送者**：`senderUid`（+ `senderUin`）、`sendNickName`、`sendMemberName`（群名片）、群角色；
- **消息本身**：`msgId`、`msgSeq`、`msgTime`、`msgType`、`elements[]`。

这正好对应 OneBot `message` 事件的字段结构（`group_id`、`user_id`、`sender`、`message_id`、`time`、`message`），所以转换层的工作主要是**字段重命名 + 身份/元素翻译**，而不是语义重构。

---

## 3. 消息标识：四种序号/ID

QQ 的消息标识不是一个 ID，而是一组：

| 字段 | 类型 | 含义 | 用途 |
| --- | --- | --- | --- |
| `msgId` | uint64（字符串传输，NapCat 注释“雪花ID”） | 消息全局 ID | 删除、拉取、引用、去重 |
| `msgSeq` | uint32（字符串） | **会话内**消息序号 | 排序、按序号拉历史、引用定位、撤回定位 |
| `clientSeq` | 字符串（可选） | 客户端本地序号 | 撤回/编辑等本端操作 |
| `msgRandom` | 字符串 | 发送时随机数，参与某些操作定位（如临时会话/引用） | 发送/查询补充标识 |
| `msgTime` | 秒级时间戳（字符串） | 消息时间 | OneBot `time` |

NapCat 的 `RawMessage` 全字段：

```ts
// NapCatQQ/packages/napcat-core/types/msg.ts:507（节选）
export interface RawMessage {
  parentMsgPeer: Peer;
  parentMsgIdList: string[];
  id?: number;            // 扩展字段，与 OB11 msg ID 有关
  guildId: string;
  msgRandom: string;
  msgId: string;          // 雪花ID
  msgTime: string;
  msgSeq: string;
  msgType: NTMsgType;
  subMsgType: number;
  senderUid: string;
  senderUin: string;
  peerUid: string;
  peerUin: string;
  remark?: string;
  peerName: string;
  sendNickName: string;
  sendRemarkName: string;
  sendMemberName?: string; // 群名片
  chatType: ChatType;
  sendStatus?: SendStatusType;
  recallTime: string;
  records: RawMessage[];
  emojiLikesList?: Array<{ emojiId: string; emojiType: string; likesCnt: string; isClicked: string; }>;
  elements: MessageElement[];
  sourceType: MsgSourceType;
  isOnlineMsg: boolean;
  clientSeq?: string;
}
```

SnowLuma 的类型化事件里，序号语义被显式区分（`packages/protocol/src/events.ts`）：

```ts
export interface FriendMessage extends QQEvent {
    kind: 'friend_message';
    senderUin: number;
    peerUin?: number;
    senderUid?: string;
    senderNick: string;
    msgSeq: number;              // 发送者本地序列，暴露为 OneBot message_seq
    ntMsgSeq?: number;           // 双向 C2C 序列，用于历史/操作与规范 ID
    clientSeq?: number;          // 私聊撤回用的本端序列
    sequenceAuthoritative?: boolean;
    msgId: number;
    elements: MessageElement[];
    ...
}
```

**为什么这很重要**：

- `msgSeq` 是**按会话**递增的，不同会话的 `msgSeq` 可以相同；所以“用 msgSeq 当消息 ID”会串号。
- 拉历史接口有两种：按 `msgId + count`（`getMsgsIncludeSelf`）或按 `msgSeq + count`（`getMsgsBySeqAndCount`），语义不同，翻页要注意边界。
- 引用（reply）元素里存的可能是 `replyMsgSeq` + `replyMsgId` + `time` 的组合，OneBot `reply` 段只接受一个 `id`，桥接必须能“用一个数反查三元组”。

Lagrange 的 `BotMessage` 对应字段：

```csharp
// LagrangeV2/Lagrange.Core/Message/BotMessage.cs（节选）
public BotContact Contact { get; }
public BotContact Receiver { get; }
public MessageType Type => Contact switch {
    BotGroupMember _ => MessageType.Group,
    BotFriend _ => MessageType.Private,
    BotStranger _ => MessageType.Temp,
    _ => throw ...
};
public DateTime Time { get; set; }
internal ulong MessageId { get; set; }
internal uint Random { get; init; }
public ulong Sequence { get; set; }
public ulong ClientSequence { get; init; } = (ulong)new Random().NextInt64(10000, 99999);
```

历史 OneBot 适配器用 `StorageService.CalcMessageHash(message.MessageId, message.Sequence)` 把 `(MessageId, Sequence)` 压成 OneBot 的 int `message_id`——因为它同时需要两个值才能唯一定位一条消息。

---

## 4. 消息类型与消息元素

### 4.1 两层结构：`NTMsgType` 与 `ElementType`

一条 QQ 消息有两个“类型”维度：

1. **`NTMsgType`**：整条消息的语义类型（文本、图片、语音、视频、文件、混合、灰条、合并转发、回复……）；
2. **`ElementType`**：消息体内每个元素的类型（文本、@、图片、表情、回复、ARK、文件……）。

一条混合消息（`KMSGTYPEMIX = 2`）可以包含多个不同 `elementType` 的元素，这正是 OneBot 的“消息段数组”。

NapCat 的枚举（`packages/napcat-core/types/msg.ts:45` 起）：

```ts
export enum ElementType {
  UNKNOWN = 0, TEXT = 1, PIC = 2, FILE = 3, PTT = 4, VIDEO = 5, FACE = 6, REPLY = 7,
  GreyTip = 8, WALLET = 9, ARK = 10, MFACE = 11, LIVEGIFT = 12, STRUCTLONGMSG = 13,
  MARKDOWN = 14, GIPHY = 15, MULTIFORWARD = 16, INLINEKEYBOARD = 17, INTEXTGIFT = 18,
  CALENDAR = 19, YOLOGAMERESULT = 20, AVRECORD = 21, FEED = 22, TOFURECORD = 23,
  ACEBUBBLE = 24, ACTIVITY = 25, TOFU = 26, FACEBUBBLE = 27, SHARELOCATION = 28,
  TASKTOPMSG = 29, ONLINEFOLDER = 30, RECOMMENDEDMSG = 43, ACTIONBAR = 44,
}

export enum NTMsgType {
  KMSGTYPEUNKNOWN = 0, KMSGTYPENULL = 1, KMSGTYPEMIX = 2, KMSGTYPEFILE = 3,
  KMSGTYPESTRUCT = 4, KMSGTYPEGRAYTIPS = 5, KMSGTYPEPTT = 6, KMSGTYPEVIDEO = 7,
  KMSGTYPEMULTIMSGFORWARD = 8, KMSGTYPEREPLY = 9, KMSGTYPEWALLET = 10,
  KMSGTYPEARKSTRUCT = 11, KMSGTYPESTRUCTLONGMSG = 12, KMSGTYPEGIPHY = 13,
  KMSGTYPEGIFT = 14, KMSGTYPETEXTGIFT = 15, KMSGTYPEONLINEFILE = 21,
  KMSGTYPEFACEBUBBLE = 24, KMSGTYPESHARELOCATION = 25, KMSGTYPEONLINEFOLDER = 27,
  KMSGTYPEPROLOGUE = 29,
}
```

### 4.2 元素结构：`MessageElement`

`MessageElement` 是“标签 + 一个可选的负载字段”的结构（NapCat 声明）：

```ts
export interface MessageElement {
  elementType: ElementType;
  elementId: string;
  extBufForUI?: string;
  textElement?: TextElement;
  faceElement?: FaceElement;
  marketFaceElement?: MarketFaceElement;
  replyElement?: ReplyElement;
  picElement?: PicElement;
  pttElement?: PttElement;
  videoElement?: VideoElement;
  grayTipElement?: GrayTipElement;
  arkElement?: ArkElement;
  fileElement?: FileElement;
  markdownElement?: MarkdownElement;
  structLongMsgElement?: StructLongMsgElement;
  multiForwardMsgElement?: MultiForwardMsgElement;
  giphyElement?: GiphyElement;
  inlineKeyboardElement?: InlineKeyboardElement;
  calendarElement?: CalendarElement;
  shareLocationElement?: ShareLocationElement;
  ...
}
```

规律：**`elementType` 决定后面哪个 `xxxElement` 字段有效**，其余为 undefined。桥接的入站转换就是一个 `switch (elementType)`。

### 4.3 关键元素字段（桥接必读）

| 元素 | 关键字段（NapCat 声明） | 对 OneBot 的意义 |
| --- | --- | --- |
| `TextElement` (TEXT) | `content`、`atType`、`atUid`、`atNtUid` | 纯文本；**@ 在 QQ 里常是“文本元素 + atType/atUid”而不是独立 AT 元素**，转换时要拆 |
| `FaceElement` (FACE) | `faceIndex`、`faceType`、`faceText`、`packId/stickerId/resultId` | `face` 段（系统表情）或 `mface`（商城表情）的区分依据 |
| `PicElement` (PIC) | `fileUuid`、`fileSubId`、`fileName`、`fileSize`、`md5HexStr`、`picWidth/picHeight`、`picType`、`picSubType`、`summary`、`originImageUrl?`、`thumbPath` | `image` 段；URL 要现取、会过期 |
| `PttElement` (PTT) | `fileUuid`、`fileName`、`fileSize`、`duration`、`md5HexStr`、`voiceType`、`storeID`、`text`（语音转文字） | `record` 段；`duration` 单位秒、`text` 可做附加信息 |
| `VideoElement` (VIDEO) | `filePath`、`fileName`、`videoMd5`、`thumbMd5`、`fileUuid`、`fileSize`、`fileTime`、`fileFormat`、宽高 | `video` 段；缩略图/时长 |
| `FileElement` (FILE) | `fileName`、`filePath`、`fileSize`、`fileMd5`、`file10MMd5`、`fileSha`、`fileUuid`、`folderId` | `file` 段（非标准扩展） |
| `ReplyElement` (REPLY) | `replayMsgSeq`、`replayMsgId`、`senderUin/senderUidStr`、`replyMsgTime`、`replyMsgClientSeq`、`_replyMsgPeer` | `reply` 段的唯一来源；需映射到 OneBot `message_id` |
| `MarketFaceElement` (MFACE) | `emojiId`、`emojiPackageId`、`key`、`faceName` | `mface` 段（扩展）；`emojiId` 是十六进制 GUID |
| `ArkElement` (ARK) | `bytesData`（通常是 JSON 字符串） | `json` 段或 light_app 扩展；含小程序卡片 |
| `MultiForwardMsgElement` (MULTIFORWARD) | 转发记录（`resId`/记录内容） | `forward` 段（`id` = resId）；发送侧用 `node` 段 |
| `GrayTipElement` (GreyTip) | `subElementType` + `revokeElement` / `groupElement` / `xmlElement` / `jsonGrayTipElement` | 撤回、拍一拍、群操作等“小灰条”，是 `notice` 事件的重要来源 |
| `StructLongMsgElement` (STRUCTLONGMSG) | `xmlContent`、`resId` | 长消息/卡片，通常给 `xml` 段或转发预览 |
| `MarkdownElement` (MARKDOWN) | `text` | `markdown` 段（扩展） |
| `InlineKeyboardElement` (INLINEKEYBOARD) | `botAppid`、`rows[].buttons[]` | `keyboard` 段（扩展，机器人按钮） |
| `ShareLocationElement` (SHARELOCATION) | `text`、`ext` | `location`/`share` 扩展 |

> 出站侧的元素叫 `SendMessageElement`（NapCat 的 `types/element.ts:389`），它是上面部分元素的子集，且字段被裁剪成“发送所需”：`TEXT/PIC/PTT/FILE/VIDEO/FACE/MFACE/REPLY/ARK/MARKDOWN/SHARELOCATION/MULTIFORWARD`。**能收到不等于能发出**，这是桥接动作覆盖度的来源。

### 4.4 灰条（GrayTip）：通知的“藏身之处”

很多 OneBot `notice` 事件在 QQ 里不是独立事件，而是消息流里的一条 `NTMsgType=KMSGTYPEGRAYTIPS` 消息，`elementType=GreyTip`，再用 `subElementType` 细分（NapCat `NTGrayTipElementSubTypeV2`）：

| 子类型 | 值 | 常见含义 | OneBot 侧 |
| --- | --- | --- | --- |
| `GRAYTIP_ELEMENT_SUBTYPE_REVOKE` | 1 | 撤回 | `group_recall` / `friend_recall` |
| `GRAYTIP_ELEMENT_SUBTYPE_PROCLAMATION` | 2 | 群公告 | 常映射为 notice 或忽略 |
| `GRAYTIP_ELEMENT_SUBTYPE_EMOJIREPLY` | 3 | 表情回复/点赞 | `group_msg_emoji_like` |
| `GRAYTIP_ELEMENT_SUBTYPE_GROUP` | 4 | 群操作（踢人、禁言、加群、退群、设管理、改名片…） | `group_decrease`/`group_increase`/`group_admin`/`group_ban`/`group_card` |
| `GRAYTIP_ELEMENT_SUBTYPE_BUDDY` | 5 | 好友操作（添加好友等） | `friend_add` |
| `GRAYTIP_ELEMENT_SUBTYPE_ESSENCE` | 7 | 设精 | `essence` |
| `GRAYTIP_ELEMENT_SUBTYPE_GROUPNOTIFY` | 8 | 群通知（含邀请等） | request/notice |
| `GRAYTIP_ELEMENT_SUBTYPE_FILE` | 10 | 群文件上传等 | `group_upload` |

这意味着：**同一类通知，在不同 QQ 版本/场景下可能以“监听器回调”、“灰条消息”、“独立推送包”三种形态出现**。成熟实现必须做形态归一 + 去重（NapCat 有 recall 去重缓存：`RECALL_EVENT_DEDUP_MAX_SIZE=1000`、`CLOCK_SKEW=30s`；SnowLuma 有 `sysmsg-dedup.ts`）。

### 4.5 撤回：一个事件，三条证据链

QQ 的撤回至少有三种可观测证据：

1. `NodeIKernelMsgListener.onMsgRecall(chatType, uid, msgSeq)`（NapCat `index.ts` 注册）；
2. 消息列表更新里一条 `GreyTip` 撤回元素（`onMsgInfoListUpdate`）；
3. 本地消息记录里 `recallTime != "0"` 或 `recallTime` 被更新。

NapCat 的注释说明得很清楚（`packages/napcat-onebot/index.ts` 内）：灰条更新是权威来源，因为撤回回调按 seq 查询时可能返回更新的消息。所以它两路都监听并做去重。这是“事件去重”的典型工程案例，详见 `04-events.md` §5。

---

## 5. 富媒体：文件不是 URL，而是“可换取 URL 的元数据”

QQ 消息里的图片/语音/视频/文件，元素里给的是元数据而非稳定直链：

- 图片：`fileUuid`、`fileSubId`、`md5HexStr`、`fileName`、`fileSize`、`picWidth/picHeight`、`picType/picSubType`、`thumbPath`；
- 语音：`fileUuid`、`md5HexStr`、`duration`、`voiceType`、`storeID`；
- 视频：`fileUuid`、`videoMd5`、`thumbMd5`、`fileTime`、`fileFormat`；
- 文件：`fileUuid`、`fileMd5`/`file10MMd5`/`fileSha`、`fileName`、`fileSize`。

SnowLuma 把这些元数据统一定义为 `MediaNode`（`packages/protocol/src/events.ts` 开头）：

```ts
export interface MediaNode {
    fileUuid?: string;
    storeId?: number;
    uploadTime?: number;
    ttl?: number;
    subType?: number;
    info?: {
        fileSize?: number;
        fileHash?: string;
        fileSha1?: string;
        fileName?: string;
        width?: number;
        height?: number;
        time?: number;
        original?: number;
        type?: { type?: number; picFormat?: number; videoFormat?: number; voiceFormat?: number };
    };
}
```

`ttl` 与 `uploadTime` 直接说明：**下载 URL 是有生命周期的**。桥接通常这样处理：

1. 收到消息时解析出元数据；
2. 应用通过 OneBot `get_image`/`get_record`/`get_file` 或事件里的 `url` 字段取到 URL（桥接现取，可能带 rkey/签名）；
3. 应用尽快下载；URL 失效后重试或走本地缓存。

NapCat 走 `NodeIKernelRichMediaService` 下载/换取；SnowLuma 走 Highway（`packages/protocol/HIGHWAY_UPLOADS.md`）并有 `RKeyCache`；Lagrange 在 `Lagrange.Core` 内有自己的 Highway 实现。

---

## 6. 事件从哪里来：三种数据源

| 数据源 | 形态 | 谁用 | 特点 |
| --- | --- | --- | --- |
| **内核监听器回调** | QQ 主进程里注册的 `NodeIKernelMsgListener` 等对象 | NapCat | 已解码、字段全；依赖 QQ JS 接口；覆盖取决于 QQ 暴露了哪些 listener |
| **SSO 推送包** | QQ 服务器主动下发的包，如 `trpc.msg.olpush.OlPushService.MsgPush` | SnowLuma | 最接近真实事件流；需要自己解 protobuf；可覆盖 listener 未暴露的事件 |
| **请求响应 / 拉取** | 主动调用接口拿数据（历史消息、群成员、群列表） | 三者都有 | 用于补齐事件中缺失的上下文（群名、名片、角色、好友备注），不是事件源本身 |

### 6.1 消息推送包的形态

SnowLuma 的 `MSG_PUSH_CMD`（`packages/protocol/src/msg-push/index.ts:40`）指向的包，body 里通常是**一批**消息（`msgList`），每条带 `ResponseHead`（消息头：msgId/msgSeq/时间/会话/发送者）与 `ContentHead` + `MessageBody`（元素数组）。此外还有：

- 撤回/编辑等系统消息（`sysmsg`）：NapCat 通过灰条或 recall 回调拿到；SnowLuma 有 `sysmsg-dedup.ts`；
- 登录态变更：`trpc.qq_new_tech.status_svc.StatusService.KickNT`（`packages/protocol/src/kick-nt.ts`）→ `bot_offline`；
- 输入状态：`friend_input_status`（SnowLuma `event-0x210.ts`）；NapCat 的 `onInputStatusPush`；
- 已读回执/多端同步：SnowLuma 有 `clientMessageReceipt=21` / `clientMessageState=22` 管道操作与 `client-message-receipt.ts`。

### 6.2 在线消息 vs 离线消息 vs 历史消息

- `isOnlineMsg`（NapCat `RawMessage` 字段）区分实时推送与补发；
- 登录后 QQ 会补发离线消息，桥接需要避免把“刚启动前的旧消息”当新消息刷给应用（NapCat 用启动时间 `bootTime` 过滤：`if (this.bootTime > parseInt(m.msgTime)) continue;`）；
- 历史漫游（`SsoGetRoamMsg` 等）用于实现 OneBot 的 `get_group_msg_history`/`get_friend_msg_history` 扩展动作。

---

## 7. 本地数据与登录态

桥接需要知道“当前登录的是哪个账号、数据在哪”，三者的做法：

| 项目 | 账号/登录态来源 | 本地数据 |
| --- | --- | --- |
| NapCat | QQ 客户端自身登录态；通过内核 `LoginService`/`selfInfo` 获取 | QQ 的 `nt_msg.db` 等由客户端管理；NapCat 另有自己的配置/缓存 |
| SnowLuma | 读 QQ 数据目录的 `login.db` 得到本地账号，再用 `nt_msg.db` 持有者 PID 匹配 QQ 进程 | `nt_qq/global/nt_db/login.db`（Win）/`global/nt_db/login.db`（Linux）；`nt_msg.db` 用于定位进程 |
| Lagrange | 自己登录（二维码/密码/keystore），登录态在 `Lagrange.Core` 内部 | 自有 keystore/数据库，与 QQ 客户端无关 |

SnowLuma 的路径解析（`packages/bridge/src/qq-account/paths.ts`）：

```ts
// Windows
path.join(root, 'nt_qq', 'global', 'nt_db', 'login.db')
// Linux
path.join(root, 'global', 'nt_db', 'login.db')
```

Linux 下还要通过 `/proc/<pid>/environ` 读取进程的 `HOME`/`XDG_CONFIG_HOME`，因为同一台机器可能有多个 QQ 实例、各自不同的数据目录（`qqDataRootsForPid`）。这解释了多账号场景下“为什么不能简单用当前用户的 `~/.config/QQ`”。

---

## 8. 身份解析与上下文补全

拿到一条原生消息后，要变成“应用友好”的 OneBot 事件，还需要补：

| 需要的上下文 | 数据来源 | 说明 |
| --- | --- | --- |
| 发送者昵称 | 消息本身 `sendNickName` | 通常直接可用 |
| 群名片 | 消息本身 `sendMemberName`；缺失时查群成员 | SnowLuma 有 `group-member-card.ts`；NapCat 会调 `GroupApi` |
| 群名 | 消息头里的群字段；缺失时查群列表 | SnowLuma 注释：消息自带字段更准（刚改名也对） |
| 群角色（owner/admin/member） | 群成员信息 | OneBot `sender.role` |
| 好友备注 | 消息字段 `sendRemarkName` 或好友列表 | OneBot `sender.card` 通常用群名片，不用备注 |
| UIN ↔ UID | 转换服务/缓存 | §1 |
| 消息 ID → 原生 ID | 映射表/哈希/编码 | §3、`03` §7 |

SnowLuma 的 `packet-pipeline.ts` 依赖里明确列出这些补全动作（`fetchGroupList`、`fetchGroupMemberList`、`resolveGroupJoinRequest`），说明转换不是纯函数，而是“带上下文查询的流水线”。

---

## 9. 时序、去重与多端同步

这是桥接稳定性的核心，也是最容易被忽视的部分：

### 9.1 顺序

- 推送包可能批量到达，包内顺序不一定等于 `msgSeq` 顺序；
- 同一会话内应按 `msgSeq` 排序；跨会话不保证；
- 应用侧（OneBot）不保证事件顺序，桥接应尽量按到达顺序推送，但不要为了排序而无限缓冲。

### 9.2 重复

重复来源：

1. 同一事件的多条证据链（如撤回：recall 回调 + 灰条更新）；
2. 断线重连后的补发；
3. 多端同步（手机端操作、电脑端同步）；
4. 应用侧重复消费（反向 WS 重连时事件重放，取决于实现）。

对策：按 `(chatType, peerUid, msgId)` 或 `(chatType, peerUid, msgSeq)` 做短期去重缓存（NapCat recall 去重 1000 条/30s 时钟偏移；SnowLuma `sysmsg-dedup`）；持久化“已处理游标”只用于历史同步，不用于实时事件。

### 9.3 自己发的消息

OneBot 默认只上报“别人发的消息”，但很多实现支持 `reportSelfMessage`（配置项见 `06`/`07`）：

- NapCat：`onAddSendMsg` 跟踪发送状态，成功后可选上报；
- SnowLuma：`self_sent_event` + `SELF_SENT_ECHO_WINDOW_MS`，避免“发送成功回显”和“事件流里的自己消息”重复。

### 9.4 多端/多账号

- 多端：QQ 允许多设备在线，事件流里会看到其他端的已读、输入状态、消息同步；桥接应按需过滤（如只处理本账号相关）；
- 多账号：每个账号一套事件/动作/消息 ID 空间；配置、缓存、网络适配器都要隔离（SnowLuma 的 `OneBotInstance` 按 UIN 划分；NapCat 每客户端一进程）。

---

## 10. 版本差异与常见坑

| 坑 | 表现 | 应对 |
| --- | --- | --- |
| UE4/版本更新改元素结构 | 某字段从 `string` 变 `number`，或新元素类型出现 | 解析时容错+类型收窄；未知元素降级为文本占位 |
| UID 体系变化 | 老代码用 UIN 的地方拿到 UID/空串 | 集中式 `resolveSelfUid`/`IdentityService`，禁止就地兜底 |
| `msgId` 精度 | JS Number 装不下 uint64 | 全程用 `string`/BigInt（SnowLuma `isRealUin`、`bigint` 处理） |
| 时间单位 | 秒 vs 毫秒 | `time` 统一为秒；`uploadTime`/`ttl` 注意单位 |
| 撤回证据链不一致 | 同一撤回出现两次或漏一次 | 多源监听 + 去重 + 以灰条为权威 |
| 离线消息刷屏 | 启动后收到大量旧消息 | 启动时间过滤（NapCat `bootTime`） |
| 群名/名片过期 | 事件里的群名是旧值 | 消息自带字段优先，缓存兜底 |
| 媒体 URL 过期 | 应用下载 403/404 | 现取现用、重试、本地缓存、base64 上传 |

---

## 11. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| NapCat `Peer` / `ChatType` / `ElementType` / `NTMsgType` / `RawMessage` | `NapCatQQ/packages/napcat-core/types/msg.ts`（`ElementType:45`、`NTMsgType:84`、`ChatType:201`、`RawMessage:507`） |
| NapCat 元素字段与 `SendMessageElement` | `NapCatQQ/packages/napcat-core/types/element.ts`（`PttElement:310`、`SendMessageElement:389`） |
| NapCat 内核服务声明 | `NapCatQQ/packages/napcat-core/services/NodeIKernelMsgService.ts`、`.../NodeIKernelUixConvertService.ts` |
| NapCat 消息接收/发送状态跟踪 | `NapCatQQ/packages/napcat-onebot/index.ts:311`（`onRecvMsg`）、`:372` 起（`onMsgInfoListUpdate`）、`onAddSendMsg` |
| SnowLuma 类型化事件与 `MediaNode` | `SnowLuma/packages/protocol/src/events.ts` |
| SnowLuma 身份服务 | `SnowLuma/packages/protocol/src/identity-service.ts:129`、`self-uid.ts` |
| SnowLuma 推送命令 | `SnowLuma/packages/protocol/src/msg-push/index.ts:40` |
| SnowLuma 数据路径 | `SnowLuma/packages/bridge/src/qq-account/paths.ts` |
| SnowLuma 撤回/系统消息去重 | `SnowLuma/packages/protocol/src/msg-push/sysmsg-dedup.ts`、`client-message-receipt.ts` |
| Lagrange 消息模型 | `LagrangeV2/Lagrange.Core/Message/BotMessage.cs`、`MessageChain.cs`、`Message/Entities/*.cs` |
| Lagrange 联系人模型 | `LagrangeV2/Lagrange.Core/Common/Entity/` |
