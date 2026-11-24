# 03 · 消息转换：QQ 原生元素 ↔ OneBot 消息段

> 本章回答两个方向的问题：**QQ 里的一条消息元素数组，怎么变成 OneBot 的 `message` 消息段数组**；以及反过来，**应用发来的消息段数组，怎么变成 QQ 能发出去的元素**。

前置概念（见 `02-native-session-model.md`）：QQ 消息 = `MessageElement[]`，每个元素有 `elementType` + 负载字段；OneBot 消息 = `segment[]`，每个段有 `type` + `data`。

---

## 1. OneBot v11 消息段模型速览

### 1.1 两种序列化格式

OneBot v11 允许消息以两种格式上报/接收：

| 格式 | 形态 | 配置项（NapCat / SnowLuma） |
| --- | --- | --- |
| **array** | `[{ "type": "text", "data": { "text": "hi" } }, ...]` | `messagePostFormat: 'array'` / `messageFormat: 'array'` |
| **string** | CQ 码字符串，如 `hi[CQ:face,id=1]` | `messagePostFormat: 'string'` / `messageFormat: 'string'` |

现代实现默认 **array**（NapCat 的 `http-server` 默认 `messagePostFormat: 'array'`；SnowLuma 的 `makeDefaultOneBotConfig()` 默认 `messageFormat: 'array'`）。string 格式（CQ 码）更多用于兼容老应用。

### 1.2 标准消息段类型

| type | data 关键字段 | 对应 QQ 元素 |
| --- | --- | --- |
| `text` | `text` | 文本 |
| `face` | `id`（系统表情序号） | 系统表情（`FaceElement.faceIndex`） |
| `image` | `file`、`url`、`summary`、`sub_type` | 图片（`PicElement`） |
| `record` | `file`、`url`、`magic` | 语音（`PttElement`） |
| `video` | `file`、`url`、`thumb` | 视频（`VideoElement`） |
| `at` | `qq`（`all` 表示全体） | 文本元素里的 @ 或独立 Mention |
| `reply` | `id`（消息 ID） | 回复（`ReplyElement`） |
| `json` | `data`（JSON 字符串） | 卡片/ARK（`ArkElement.bytesData`） |
| `xml` | `data` | XML 消息 |
| `forward` | `id`（转发记录 ID） | 合并转发（`MultiForwardMsgElement`） |
| `node` | 合并转发节点（仅发送侧） | 发送合并转发 `forwardMsg` |
| `markdown` | `content` | Markdown 消息（NapCat/SnowLuma 扩展） |
| `mface` | `emoji_id`、`summary` 等 | 商城表情（`MarketFaceElement`） |
| `poke` | `type` | 拍一拍（扩展） |
| `file` | `file`/`name`/`size` | 文件（扩展） |
| `keyboard` | `bot_appid`、`rows` | 机器人按钮（扩展） |

其他标准段还有 `rps`、`dice`、`shake`、`anonymous`、`share`、`contact`、`location`、`music`、`tts` 等，桥接按能力支持。

### 1.3 CQ 码转义

string 格式下，文本中这四个字符必须转义：

| 原字符 | 转义 |
| --- | --- |
| `&` | `&amp;` |
| `[` | `&#91;` |
| `]` | `&#93;` |
| `,` | `&#44;` |

入站把 CQ 码还原成段时，还要处理“文本里的 CQ 码”与“真段”的边界——这是 string 格式的经典 bug 源。

---

## 2. 入站转换：QQ → OneBot 段

### 2.1 三阶段流水线

三个实现的结构惊人地一致（尽管语言/机制不同）：

```
原生消息元素数组
   │ ① 元素识别/归一化：elementType（NapCat） / kind（SnowLuma） / IMessageEntity（Lagrange）
   ▼
内部统一元素模型（带 UID、文件名、mediaNode 等中间字段）
   │ ② 上下文补全：UID→UIN、媒体 URL、消息 ID 映射、群名片/角色
   ▼
OneBot 消息段数组（array）或 CQ 码（string）
```

对应代码：

- **NapCat**：`packages/napcat-onebot/event/message/` 的事件构造（`OB11GroupMessage`/`OB11PrivateMessage`）+ `utils/message.ts` 一类工具把 `MessageElement[]` 转段；
- **SnowLuma**：`packages/onebot/src/event-converter/index.ts` 导出 `elementsToOneBotSegments`，由 `CONVERTERS` 里各消息转换器调用；
- **Lagrange 历史 OneBot 适配器**：`Lagrange.OneBot/Message/MessageService.cs` 的 `ConvertSegments(message)` + `Message/Factory/*SegmentFactory.cs`（工厂模式把 `IMessageEntity` 转 `ISegment`）。

### 2.2 完整映射表（入站）

| QQ 原生元素 | NapCat `ElementType` | SnowLuma `MessageElement.kind` | Lagrange `IMessageEntity` | OneBot 段 |
| --- | --- | --- | --- | --- |
| 文本 | `TEXT=1` | `text` | `TextEntity` | `text` |
| @（文本内） | `TEXT` + `TextElement.atType/atUid/atNtUid` | `at` | `MentionEntity` | `at`（拆出来单独成段） |
| 系统表情 | `FACE=6` | `face` | （无，历史适配器未支持 face） | `face` |
| 商城表情 | `MFACE=11` | `mface` | — | `mface` |
| 图片 | `PIC=2` | `image` | `ImageEntity` | `image` |
| 语音 | `PTT=4` | `record` | `RecordEntity` | `record` |
| 视频 | `VIDEO=5` | `video` | `VideoEntity` | `video` |
| 文件 | `FILE=3` | `file` | `GroupFileEntity` | `file` |
| 回复 | `REPLY=7` | `reply` | `ReplyEntity` | `reply`（+ 独立 reply 段在最前） |
| 合并转发 | `MULTIFORWARD=16` | `forward` | `MultiMsgEntity` | `forward` |
| 卡片/小程序 | `ARK=10` | `json` | `LightAppEntity` | `json` |
| 长消息/XML | `STRUCTLONGMSG=13` | `xml` | — | `xml` |
| Markdown | `MARKDOWN=14` | `markdown` | — | `markdown`（扩展） |
| 按钮 | `INLINEKEYBOARD=17` | `inline_keyboard` | — | `keyboard`（扩展） |
| 拍一拍 | `GrayTip`(aioOp) 或 `FaceElement.pokeType` | `poke` | （事件级 nudge） | `poke`（扩展） |
| 闪照 | `PIC` + `picSubType` | `flash_file` | — | `image`/扩展 |
| 位置分享 | `SHARELOCATION=28` | — | — | `location`（扩展） |
| 未识别 | 其余 | 其余 | 其余 | 降级为 `text` 占位 |

> 注意入站映射表不是“1:1 全覆盖”：**QQ 元素比 OneBot 段多得多**（礼物、日历、游戏结果、TOFU、推荐消息、在线文件夹…），桥接必须在“丢信息”与“发明扩展段”之间取舍。

### 2.3 @ 的拆解（最容易被忽略的一步）

QQ 在最常见的 @ 场景下，**没有独立 AT 元素**，而是文本元素带 at 属性：

```ts
// NapCatQQ/packages/napcat-core/types/element.ts
export interface TextElement {
  content: string;
  atType: number;   // NTMsgAtType：1=@全体, 2=@我, 4=@某人, ...
  atUid: string;
  atTinyId: number;
  atNtUid: string;
}
```

所以：

- `content = "@小明 "` + `atType = 4` + `atUid = <UID>` → 应该转成 `at` 段 + `text` 段（若 `content` 里还含后续文本）；
- `atType = 1`（`NTMsgAtType.ALL`）→ `at` 段 `qq: "all"`（OneBot 约定：`data.qq = "all"`）；
- `atType` 的其他位（`ME=4`、`ROLE=8`、`CHANNEL=16`、`SUMMON=32`、`ONLINE=64`、`SUMMONONLINE=128`、`SUMMONROLE=256`、`CATEGORY=512`）多为特殊场景（群待办、频道、在线状态），普通群聊可逐位判断后降级。

SnowLuma 在解码层就把 @ 拆成独立元素，并规定 `targetUin = 0` 表示 @全体：

```ts
// SnowLuma/packages/protocol/src/events.ts
export interface AtElement {
    type: 'at';
    targetUin: number;   // 0 表示 @全体
    uid?: string;
    text?: string;       // @ 的原始显示文本（昵称）
}
```

Lagrange 的 `MentionEntity` 保存 UIN 数组，转换时直接生成 `at` 段。

**关键难点是 UID→UIN**：文本元素只给 UID 时，必须查 `IdentityService`/`UixConvertService`，查不到就不能硬编一个 QQ 号（会 @ 错人）。

### 2.4 reply 段：消息 ID 的反查

QQ `ReplyElement` 给的是三元组：

```ts
// NapCatQQ/packages/napcat-core/types/element.ts
export interface ReplyElement {
  sourceMsgIdInRecords?: string;
  replayMsgSeq: string;
  replayMsgId: string;
  senderUin: string;
  senderUidStr?: string;
  replyMsgTime?: string;
  replyMsgClientSeq?: string;
}
```

OneBot `reply` 段只接受一个 `id`（即 OneBot 的 `message_id`）。桥接需要：

1. 维护“OneBot message_id ↔ 原生 (msgId, msgSeq)”的映射；
2. 入站时用 `(peer, replyMsgId)` 或 `(peer, replyMsgSeq)` 反查，找不到就退化用 `replyMsgId` 的哈希；
3. 出站时把 `reply.id` 还原成原生三元组去构造回复元素。

三种做法（详见 §5）：

- **NapCat**：`MessageUnique.createUniqueMsgId(chatInfo, msgId)` 用 `md5(msgId|chatType|peerUid)` 取 32 位正整数作为 shortId，未持久化（重启后靠消息流重建）；`get_msg`/`delete_msg` 用它反查 peer + 原生 msgId（`06` §7）；
- **SnowLuma**：`hashMessageIdInt32(sequence, sessionId, eventName)` 对三元组做 sha1 后取 signed int32（可能为负，0 特判为 1），私聊另有 SQLite 引用反查（`07` §8）；
- **Lagrange 历史适配器**：`((ushort)seq << 16) | (ushort)msgId` 拼成 int，跨重启依赖本地 SQLite `MessageRecord` 表反查（`08` §5）。

### 2.5 image 段

```ts
// OneBot image data 常见字段
{ "type": "image", "data": { "file": "...", "url": "https://...", "summary": "[图片]", "sub_type": 0 } }
```

QQ 侧的 `PicElement`（NapCat）字段最全：

```ts
export interface PicElement {
  md5HexStr?: string; fileName: string; fileSize: number;
  picWidth: number; picHeight: number; original: boolean;
  picType: number; picSubType?: number;
  fileUuid: string; fileSubId: string;
  thumbFileSize: number; summary: string; thumbPath: string;
  originImageMd5?: string; originImageUrl?: string;
  filePath?: string; sourcePath?: string;
}
```

转换要点：

- `file`：通常填 `fileUuid` 或文件名（桥接内部可据此换取 URL 或从缓存读文件）；
- `url`：**现取**（QQ 的图片 URL 带签名/时间戳，会过期），NapCat/SnowLuma 都有“收到消息时换取可用直链”的逻辑；SnowLuma 的 `ImageElement` 还带 `mediaNode`/`FingerprintFields`（`md5Hex`/`sha1Hex`），用于本地缓存命中；
- `summary`：`PicElement.summary`（如 `[图片]`/`[动画表情]`）；
- `sub_type`：0 普通图，1 表情/贴图等（依实现约定）；
- 原图：`original`/`originImageUrl` 是原图线索，`fileSize`/宽高可用于渲染。

### 2.6 record / video / file

| 段 | QQ 元素关键字段 | 转换注意 |
| --- | --- | --- |
| `record` | `PttElement.fileUuid/fileName/fileSize/duration/md5HexStr/voiceType` | `duration` 是秒；`voiceType` 对应 silk/amr；NapCat 会把 `duration` 填进 OneBot `record` 的扩展字段；SnowLuma 的 `RecordElement` 带 `isNtv2`/`mediaNode` |
| `video` | `VideoElement.fileUuid/fileName/fileSize/videoMd5/thumbMd5/fileFormat/fileTime` | 缩略图另取；`fileTime` 是时长（秒级） |
| `file` | `FileElement.fileUuid/fileName/fileSize/fileMd5/fileSha` | 群文件还要 `folderId`；私聊文件是独立能力 |

### 2.7 json / xml / markdown / keyboard / forward

- **json（ARK/卡片）**：`ArkElement.bytesData` 通常是 JSON 字符串，直接作为 `json` 段 `data`；小程序卡片、链接分享都走这条。若 JSON 里含媒体（图片/视频），应用需要自己解析。
- **xml**：`StructLongMsgElement.xmlContent` 或 `XmlElement.text`，作为 `xml` 段。
- **markdown**：`MarkdownElement.text` → `markdown` 段（NapCat/SnowLuma 扩展）。
- **keyboard**：`InlineKeyboardElement.botAppid`（十进制字符串）+ `rows[].buttons[]`（`id/label/visited_label/data/style/type/click_limit/...`）→ `keyboard` 段。发送侧元素叫 `InlineKeyboardElement`，是机器人交互能力的核心扩展。
- **forward**：`MultiForwardMsgElement` 只给 `resId`，内容要另外拉取（NapCat 的 `get_forward_msg`，SnowLuma 的 `get_forward_msg` 动作）；`forward` 段 `id` = `resId`。NapCat 的 `RawMessage.records` 有时直接内联了转发内容（节省一次请求）。

### 2.8 未知/不支持元素的降级

推荐策略（按优先级）：

1. 映射为最接近的扩展段（保留原始字段在 `data.raw` 里，便于应用自行处理）；
2. 映射为 `text` 占位，如 `[不支持的消息类型: LIVEGIFT]`；
3. 完全丢弃并记 debug 日志（避免把内部结构泄给应用）。

SnowLuma 的做法：`MessageElement` 是**闭合联合**（`StrictUnionMember` 防止多余字段），解码层遇到未知类型直接不产出元素 / 产出带 `raw` 的兜底，保证转换器不会崩。

---

## 3. 出站转换：OneBot → QQ

### 3.1 流水线

```
应用 action (send_msg 等)
   │ ① action 参数校验（schema/白名单/长度）
   │ ② 段解析：string → CQ 码解析；array → 直接用
   │ ③ 段 → QQ 元素（SendMessageElement）
   │ ④ 媒体预上传（图片/文件先传 Highway/富媒体）
   │ ⑤ 组装 Peer + msgElements + 发送上下文 → 调用内核/协议发送
   ▼
QQ 消息（发送中 → 成功/失败 → 可选回显事件）
```

### 3.2 段 → 元素映射表（出站）

| OneBot 段 | QQ 发送元素 | 关键转换 |
| --- | --- | --- |
| `text` | `SendTextElement` | 直接填 `content`；CQ 码已还原 |
| `at` | `SendTextElement` + `atType`/`atUid`（或 `MentionEntity`） | `qq:"all"` → `atType=1`；`qq:<UIN>` → 先 UIN→UID |
| `face` | `SendFaceElement` | `id` → `faceIndex` |
| `mface` | `SendMarketFaceElement` | `emoji_id`/`emoji_package_id`/`key` |
| `image` | `SendPicElement` | `file` 支持本地路径/URL/base64；先上传拿到 `fileUuid` |
| `record` | `SendPttElement` | 需 silk 编码（部分实现要求预转码） |
| `video` | `SendVideoElement` | 先上传 |
| `file` | `SendFileElement` | 先上传 |
| `reply` | `SendReplyElement` | `id` → 原生 (msgId,msgSeq,time) |
| `json` | `SendArkElement` | `data` 字符串 → `bytesData` |
| `markdown` | `SendMarkdownElement` | 需要 bot 权限 |
| `forward`/`node` | 组装 `forwardMsg` / `buildMultiForwardMsg` | 见 §6 |
| `poke` | 动作 `send_poke` | 不是消息段，发送侧走独立动作 |

NapCat 出站元素类型（`types/element.ts:389`）：

```ts
export type SendMessageElement =
  | SendTextElement | SendPttElement | SendPicElement | SendReplyElement
  | SendFaceElement | SendMarketFaceElement | SendFileElement | SendVideoElement
  | SendArkElement | SendMarkdownElement | SendShareLocationElement;
```

**“能收到但不能发”是常态**：例如收到 `LIVEGIFT`、`CALENDAR`、`MULTIFORWARD`（发送需 node 段），发送侧没有对应元素。动作覆盖度要以“发送元素类型 + 内核接口能力”为准，不能照抄入站映射。

### 3.3 发送调用的形态

NapCat 通过内核服务：

```ts
// NapCatQQ/packages/napcat-core/services/NodeIKernelMsgService.ts（节选）
sendMsg(msgId: string, peer: Peer, msgElements: SendMessageElement[], map: Map<string, string>): Promise<...>
```

- `msgId` 常由 `generateMsgUniqueId(chatType, time)` 生成（`time` 为当前秒）；
- `peer` 由目标（群号/用户 UID）+ `chatType` 构造；
- `map` 承载“元素 ID → 本地文件路径”等辅助信息。

SnowLuma 由 `ActionKit`/`api-handler` 组装请求包（`send_msg` 等），经 Hook 管道发给注入的 DLL，再由 DLL 调用 QQ 内部发送；Lagrange 则在 `BotContext.SendMessage` 系方法里自己组包走 SSO。

### 3.4 失败与错误码

段转换阶段的失败通常**不报网络错误**，而是：

| 情况 | 返回 |
| --- | --- |
| 段类型不支持 | `retcode: 1400`/`100`（参数错误/不支持） |
| 图片下载失败 | 上传阶段失败，`retcode: 1200` 或扩展错误 |
| @ 的 UIN→UID 查不到 | 转换失败或降级为纯文本 @ |
| 合并转发节点超限 | 参数错误 |
| 消息被风控/频率限制 | `retcode: 100` + 具体 `wording`（NapCat 会把内核错误映射成 OneBot retcode/message） |

应用侧应该把 retcode 统一处理，不要只看 HTTP 200。

---

## 4. 字符串格式（CQ 码）转换

若配置为 string 格式：

**入站**：段数组 → CQ 码字符串：

- `text` 段先做转义；
- 其他段序列化成 `[CQ:type,key=value,...]`；
- 注意参数值里的特殊字符（`,` `]`）要转义。

**出站**：CQ 码 → 段数组，正则 `\[CQ:([a-zA-Z0-9_.-]+)((?:,[^\]]*)?)\]`；处理：

- 未闭合的 `[CQ:` 当普通文本；
- 参数解析要支持转义后的值；
- 未知 `type` 视实现决定丢弃或报错。

多数新部署直接用 array 格式，建议文档/集成优先 array。

---

## 5. 消息 ID 的三种桥接实现

| 维度 | NapCat `MessageUnique` | SnowLuma `MessageIdResolver` + `message-store` | Lagrange 历史 `StorageService.CalcMessageHash` |
| --- | --- | --- | --- |
| 算法 | `md5(msgId|chatType|peerUid)` → 正 INT32（shortId） | `hashMessageIdInt32(sequence, sessionId, eventName)`：sha1 → signed int32（0 → 1） | `((ushort)seq << 16) \| (ushort)msgId` |
| 是否持久化 | 否（内存表，容量 5000，重启靠消息流重建） | 有消息存储（SQLite），可跨重启 | 有 `MessageRecord` 表 |
| 反查能力 | 内存 Map（shortId → peer + 原生 msgId） | 存储查询 + 引用反查 | 数据库查询 |
| 优点 | 确定性、无额外状态、可跨重启重建 | 稳定、支持历史消息回复/删除、碰撞极低 | 唯一性由 msgId/seq 两值保证 |
| 缺点 | 重启后旧 ID 可能对不上、容量有限 | 状态更多、要清理；int32 可能为负 | 依赖存储服务初始化；只保留 16 位 msgId |

**文档建议**：桥接内部一律保留 `(chatType, peerUid, nativeMsgId, msgSeq, time)` 五元组，OneBot `message_id` 只是对外句柄；任何需要“按 ID 操作”的动作（`delete_msg`、`get_msg`、`reply`）都走反查，而不是把 int 当唯一真相。

---

## 6. 合并转发（forward / node）双向

### 6.1 入站

QQ 合并转发消息元素只给 `resId`（SnowLuma `ForwardElement{resId, forwardSummary, forwardNews, forwardTSum, forwardUuid}`）。桥接两种选择：

1. **懒加载**：`forward` 段只放 `id`，应用调 `get_forward_msg` 拿 `node[]`；
2. **预解析**：收到时直接拉取并内联成 `node[]`（NapCat 的 `RawMessage.records` 有时已内联，SnowLuma 有嵌套 `ForwardNodePayload.innerForward`）。

### 6.2 出站（发合并转发）

OneBot 发 `node[]`，桥接要：

1. 校验节点数（QQ 限制，通常 ≤ 99/100 条）；
2. 每个节点构造 `sender`（uin/nickname/time）+ 元素数组（`node.content` 里的段再走 §3.2 转换）；
3. 调 `forwardMsg(msgIds, peer, dstPeers, commentElements)`（NapCat 直接转发已有消息）或 `buildMultiForwardMsg({srcMsgIds,srcContact})`（由已存在消息构建）；
4. 返回 `forward_id`/`message_id`。

Lagrange 历史适配器有 `OneBotUploadPrivateFile` 等动作，但合并转发的支持程度取决于当时的实现阶段。

---

## 7. 富媒体在转换中的特殊性

1. **URL 有生命周期**：QQ 直链带签名，几分钟到几小时过期。转换时应尽量**现取现用**，并把 `fileUuid`/`md5` 存起来以便重新换取。
2. **本地路径 vs 远端 URL**：应用发图时 `file` 可能是 `file:///path`、`base64://`、`http(s)://`、或本地相对路径；NapCat 的 `enableLocalFile2Url` 决定本地文件是否转 URL。
3. **预上传**：出站图片/视频/文件通常要先把本地文件上传到 QQ 富媒体服务（NapCat 的 `NodeIKernelRichMediaService`；SnowLuma 走 Highway，见 `packages/protocol/HIGHWAY_UPLOADS.md`），拿到 `fileUuid` 再发消息。
4. **大小/格式限制**：图片编码、语音 silk、视频格式都可能被 QQ 拒绝；转换层应提前校验并返回明确错误。

---

## 8. 常见坑与验收清单

| 坑 | 现象 | 处理 |
| --- | --- | --- |
| @ 丢失/错位 | 应用侧看不到 @ 或 @ 到错人 | 拆 `TextElement.atType/atUid`；UID→UIN 查不到时降级 |
| reply id 不匹配 | 回复失败或引用了别的消息 | 五元组反查；ID 映射持久化 |
| 图片 URL 过期 | 应用下载 403 | 现取、缓存、重试 |
| CQ 码注入 | 文本里的 `[CQ:` 被当段 | 严格转义 + 解析器边界测试 |
| 表情 id 语义 | `face` 的 `id` 与 QQ 表情表不一致 | 以 `faceIndex` 为准；扩展字段带 `raw` |
| 合并转发层级 | 嵌套转发内容拿不到 | 懒加载 + 递归限制 |
| 未知元素导致崩溃 | 新版本 QQ 加元素 | 闭合联合 + 降级 |
| 文本长度限制 | 长消息被拒 | 分片/长消息元素（`STRUCTLONGMSG`） |

验收建议：给每个入站元素造一条真实消息样本（或构造 `RawMessage` JSON），跑“元素→段→元素”往返，检查幂等性；对 `at`、`reply`、`image`、`forward` 做专项用例。

---

## 9. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| 入站段转换（元素→段） | `SnowLuma/packages/onebot/src/event-converter/index.ts`（`elementsToOneBotSegments`、`CONVERTERS:81`） |
| SnowLuma 元素模型 | `SnowLuma/packages/protocol/src/events.ts`（`MessageElement` 联合、`MediaNode`、`ForwardNodePayload`） |
| NapCat 元素模型与发送元素 | `NapCatQQ/packages/napcat-core/types/element.ts`（`TextElement`、`PicElement`、`PttElement`、`ReplyElement`、`SendMessageElement:389`） |
| NapCat 元素类型枚举 | `NapCatQQ/packages/napcat-core/types/msg.ts:45`（`ElementType`）、`:84`（`NTMsgType`）、`NTMsgAtType` |
| NapCat 消息 ID 唯一化 | `NapCatQQ/packages/napcat-onebot/index.ts`（`MessageUnique.createUniqueMsgId` 调用处）、`NapCatQQ/packages/napcat-core/.../MessageUnique.ts` |
| NapCat 发送接口 | `NapCatQQ/packages/napcat-core/services/NodeIKernelMsgService.ts`（`sendMsg`/`forwardMsg`/`buildMultiForwardMsg`） |
| Lagrange 历史段/工厂 | `Lagrange.OneBot/Message/{ISegment,ISegmentFactory,MessageService}.cs`、`Message/Factory/*SegmentFactory.cs`（commit `1745bf2`） |
| Lagrange 实体模型 | `LagrangeV2/Lagrange.Core/Message/Entities/*.cs` |
| SnowLuma 动作注册（发送侧入口） | `SnowLuma/packages/onebot/src/actions/index.ts:313`、`packages/onebot/src/actions/message*` |
| 富媒体上传 | `SnowLuma/packages/protocol/HIGHWAY_UPLOADS.md` |
