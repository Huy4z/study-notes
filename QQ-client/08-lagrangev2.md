# 08 · LagrangeV2 深潜：纯 C# 协议实现与 Milky 服务

> 目标：看懂一条“不依赖 QQ 客户端”的实现路线——LagrangeV2 如何用纯 C# 重实现 NTQQ 协议、把网络包变成类型化事件，再把它们交给应用；同时用 git 历史还原 2025 年被废弃的 `Lagrange.OneBot` v11 适配器，作为“原生会话如何被翻译成 OneBot”的实证样本。
>
> 适用源码：LagrangeV2 @ `7011cdf`（2026-07-24，684 提交；含 2025-05 `Lagrange.OneBot` 历史）

---

## 1. 定位与演进

### 1.1 一句话定位

**LagrangeV2 是一个不需要 QQ 客户端的 QQ 协议端**：它自己实现登录、SSO 包收发、protobuf 消息编解码与富媒体上传，把服务器推来的包翻译成类型化事件，再交给上层协议服务（当前是 Milky，历史上是 OneBot v11）。

与 NapCat / SnowLuma 的差别首先不是实现质量，而是**事件从哪来**：

| 路线 | 事件来源 | 依赖 QQ 客户端 | 协议风险由谁承担 |
| --- | --- | --- | --- |
| 客户端注入（NapCat / SnowLuma） | 客户端进程内的 NodeIKernel 监听器 / 内部函数 Hook | 是，必须运行官方客户端 | QQ 客户端（反注入、版本升级、崩溃） |
| 协议重实现（LagrangeV2，本篇） | 自己与 QQ 服务器建连，解析 push 包 | 否，独立进程 | 实现方（设备信息、签名服务、风控） |

这个差别会贯穿全篇：注入路线的“原生会话”是客户端内存里的对象；Lagrange 的“原生会话”是**网络上的一串 SSO 帧**，必须先解码、再分发、再解析 protobuf，才能得到和客户端等价的消息模型。

### 1.2 家族谱系与关键时间线

| 时间 | 形态 / 事件 | 关键事实 | 证据 |
| --- | --- | --- | --- |
| — | Konata.Core | 早期 NTQQ 协议实现，Lagrange 的直系前身 | `README.md` 徽章自述 “Derived from Konata.Core” |
| — | Lagrange.Core（V1） | 命名空间、NuGet 包名沿用 `Lagrange.Core` | `Lagrange.Core/Lagrange.Core.csproj:10` |
| 2025 | LagrangeV2（本仓库） | 以 V2 名义重写，拆成 Core / Proto / Codec / Milky 多项目 | 仓库顶层项目列表 |
| 2025-04-09 | `Lagrange.OneBot` 首次出现 | `e5abb38 [OneBot] Add Lagrange.OneBot V2` | `git log --all -- 'Lagrange.OneBot*'` |
| 2025-05-13 | `Lagrange.Milky` 初始化 | `e804309 [Milky] Initialize Lagrange.Milky` | git 历史 |
| 2025-05-14 | OneBot 适配器被废弃 | `860bca1 [OneBot] Depreciate OneBot`，一次删除 80 个文件 | `git show 860bca1 --stat` |
| 2025-05-15 | OneBot 文档被删 | `f500ec8 [Solution] Remove OneBot.md`（删除前该文件已是 0 字节） | git 历史 |
| 2025-05-16 | 主库彻底倒向 Milky | `32451b5 [Core] No More OneBot`：`InternalsVisibleTo` 从 OneBot 改为 Milky | `git show 32451b5` |
| 2026-07-24 | 迁回 Core 主线 | README 置顶 IMPORTANT：项目已移到 `LagrangeDev/Lagrange.Core` 更新 | `README.md:9-10` |

**结论**：本仓库是 **V2 开发仓**，当前 `main` 只有 `Lagrange.Milky`；OneBot v11 适配器只存在于 2025-05 之前的 git 历史中。这一点决定了本篇必须写两条线：

1. **历史线**：`Lagrange.OneBot/`（最后完整版本 `1f46bc9`，2025-05-14）——它实现了什么、怎么翻译、为什么被放弃；
2. **现行线**：`Lagrange.Milky/`——OneBot 的“后继设计”，动作/事件命名变了，但底层翻译问题完全一样。

### 1.3 仓库组成（HEAD `7011cdf`）

| 项目 | 目标框架 | 角色 | 关键证据 |
| --- | --- | --- | --- |
| `Lagrange.Core` | `net8.0;net9.0` | 协议核心：登录、SSO、事件总线、消息模型、各种 Logic/Service | `Lagrange.Core/Lagrange.Core.csproj:3`，版本 `2.0.14-beta`（`:10`） |
| `Lagrange.Proto` | `net8.0;net9.0;net10.0` | 自定义 protobuf 序列化器（source generator + SIMD varint） | `Lagrange.Proto.csproj:4`，版本 `1.0.9`（`:10`） |
| `Lagrange.Proto.Generator` / `CodeGen` / `Runner` / `Benchmark` / `Test` | — | 生成器本体与配套工具 | 目录存在 |
| `Lagrange.Codec` | `net10.0` | **媒体**编解码（Silk 音频、视频首帧），不是协议编解码 | `Lagrange.Codec/AudioCodec.cs`、`VideoCodec.cs` |
| `Lagrange.Milky` | `net10.0` | 现行协议服务：HTTP API + WS / WebHook 事件 | `Lagrange.Milky.csproj:4` |
| `Lagrange.Milky.Implementation.Api.Generator` | — | 为每个 API handler 生成 keyed DI 注册与诊断 | `MilkyApiHandlerGenerator.cs` |
| `Lagrange.Core.NativeAPI` | `net10.0`（AOT） | C ABI 封装，供非 .NET 语言嵌入 | `SendMessageEntryPoint.cs` 的 `[UnmanagedCallersOnly]` |
| `Lagrange.Core.Runner` | `net10.0` | 73 行的独立运行器：二维码登录 + 一条发消息示例 | `Lagrange.Core.Runner/Program.cs:17-72` |

### 1.4 V2 的设计取向

从代码能直接读出的三条取向：

- **极致效率**：`Lagrange.Proto` 用 Roslyn 增量生成器在编译期生成序列化代码，运行期不做反射；`Proto.md` 自述目标是低分配、AOT 友好、x86-64 SIMD VarInt。Core 开 `IsAotCompatible`，Milky / NativeAPI / Codec 直接 `PublishAot`。
- **库化而非应用化**：`BotContext` 只剩上下文与日志（全文 95 行），登录/发消息全是扩展方法：`BotExt.Login/Logout`（`Lagrange.Core/Common/Interface/BotExt.cs:8-15`）、`MessageExt.SendGroupMessage` 等（`MessageExt.cs:8-63`）。
- **协议服务可替换**：Core 只负责“产生事件 / 接受调用”，OneBot 与 Milky 是并列的上层适配器。`AssemblyInfo` 里 `InternalsVisibleTo` 从 `Lagrange.OneBot` 换成 `Lagrange.Milky` 的那一刻（`32451b5`），就是这条边界的实证。

### 1.5 许可与运行环境

- 仓库根目录**没有** LICENSE 文件；`Lagrange.Proto` / `Lagrange.Proto.Generator` 的 csproj 明确声明 `GPL-3.0-or-later`（`Lagrange.Proto/Lagrange.Proto.csproj:17`）。主库许可本地副本无明示，选型时应以上游 NuGet 包页为准。
- Core 为 `net8.0;net9.0`、`LangVersion 13`；Milky 为 `net10.0`。也就是说 **Milky 端要求 .NET 10 运行时**，比 Core 库的门槛高。
- 部署侧提供 Dockerfile（`Lagrange.Milky/Resources/Dockerfile`，`mcr.microsoft.com/dotnet/sdk:10.0-alpine-aot` 构建、alpine 运行）。

---

## 2. 总体架构（协议侧路线）

### 2.1 全景

```mermaid
flowchart TB
    subgraph QQ["腾讯服务器"]
        LOGIN["wtlogin.* / trpc.login.*"]
        MSG["MessageSvc.PbSendMsg"]
        PUSH["trpc.msg.olpush.OlPushService.MsgPush"]
        HIGH["Highway / NTV2 富媒体"]
    end
    subgraph CORE["Lagrange.Core（进程内）"]
        SOCK["SocketContext / ClientListener<br/>4 字节长度前缀"]
        PACK["PacketContext<br/>ServicePacker + SsoPacker（TEA）"]
        SVC["ServiceContext<br/>[Service] 反射路由"]
        EVENT["EventContext / EventInvoker<br/>事件总线"]
        LOGIC["Logic 层<br/>WtExchange / Messaging / Push"]
        ENT["Message 模型<br/>IMessageEntity 双向解析"]
    end
    subgraph MILKY["Lagrange.Milky"]
        API["MilkyHttpApiService<br/>POST /api/{name}"]
        EVS["EventService<br/>序列化 + 广播"]
        WS["MilkyWebSocketEventService<br/>/event"]
        HOOK["MilkyWebHookEventService"]
    end
    APP["NoneBot 等应用"]
    QQ --> SOCK --> PACK --> SVC --> EVENT --> LOGIC --> ENT
    ENT --> EVS
    EVS --> WS --> APP
    EVS --> HOOK --> APP
    APP --> API --> ENT
    LOGIC --> PACK --> SOCK --> QQ
```

### 2.2 一次登录

| 步骤 | 发生什么 | 源码位置 |
| --- | --- | --- |
| 1 | Milky 启动，`CoreLoginService` 作为 hosted service 注册二维码/验证码/短信等回调 | `Lagrange.Milky/Core/CoreLoginService.cs:30-35` |
| 2 | 读取 `{uin}.keystore`；不存在则 `BotKeystore.CreateEmpty()`，写入 `DeviceName` | `Lagrange.Milky/Extension/HostApplicationBuilderExtension.cs:60-82` |
| 3 | `BotFactory.Create(config, keystore)` 建立 BotContext（8 个内部上下文） | `HostApplicationBuilderExtension.cs:84-90`；`BotContext.cs:11-26` |
| 4 | `WtExchangeLogic.Login`：keystore 内 A2/D2 齐全 → 直接 `Online()`（快速登录）；否则 `ManualLogin` | `Lagrange.Core/Internal/Logic/WtExchangeLogic.cs:52-77` |
| 5 | ManualLogin：Android 无密码直接报错；PC 有 A1 → KeyExchange + EasyLogin | `WtExchangeLogic.cs:100-120` |
| 6 | 无 A1 → 密码登录或二维码登录（`wtlogin.qrlogin`），成功后 PostEvent(`BotLoginEvent`) + (`BotRefreshKeystoreEvent`) | `Lagrange.Core/Internal/Logic/WtExchangeLogic.cs:100-120` |
| 7 | 登录成功后拉取好友/群/群成员缓存（`FetchFriendsService` / `FetchGroupsService` / `FetchGroupMembersService`） | `Lagrange.Core/Internal/Services/System/` |

二维码形态：无控制台交互的部署也能用——`CoreLoginService` 会把二维码写到 `qrcode.png` 并在终端打印 ASCII 图；`CompatibleQrCode` 配置项就是为终端兼容性准备的。

### 2.3 一条消息的往返

**收（QQ → 应用）**

```
QQ 服务器
  └─ push 包 ─► ClientListener（4 字节大端长度）─► SocketContext.OnRecvPacket
        └─► PacketContext.DispatchPacket
              ├─ ServicePacker.Parse：解帧头 / TEA 解密 / zlib（dataFlag=1）
              ├─ SsoPacker.Parse：解 command、seq、retCode、payload
              └─► EventContext.HandleServerPacket
                    └─► ServiceContext.Resolve → PushMessageService.Parse
                          └─► MsgPush → PostEvent(PushMessageEvent)
                                └─► PushLogic → 具体 Processor
                                      └─► BotMessageEvent 等 → Milky EventService → WS / WebHook
```

**发（应用 → QQ）**

```mermaid
sequenceDiagram
    participant App as 应用
    participant M as Lagrange.Milky
    participant C as Lagrange.Core
    participant Q as QQ 服务器
    App->>M: POST /api/send_group_message
    M->>M: EntityConvert.GroupSegmentsAsync（segment → IMessageEntity）
    M->>C: BotContext.SendGroupMessage(chain, groupId)
    C->>C: MessagingLogic.BuildMessage（Preprocess：媒体先上传）
    C->>Q: MessagePacker.Build → SendPacket("MessageSvc.PbSendMsg")
    Q-->>C: PbSendMsgResp（sequence / sendTime）
    C-->>M: 回填 message.Sequence / Time
    M-->>App: {"status":"ok","retcode":0,"data":{"message_seq":…,"time":…}}
```

关键点：**发送不是把 JSON 直接塞进包**。中间有三层转换——Milky segment → Core `IMessageEntity` → protobuf `Elem`——每层都可能失败（未实现的 segment 抛 `NotImplementedException`、回复需要消息缓存命中）。

### 2.4 与注入路线的本质区别

| 维度 | 注入（NapCat / SnowLuma） | 协议重实现（Lagrange） |
| --- | --- | --- |
| 输入数据 | 客户端已解析好的对象 / 内部函数入参 | 原始 SSO 帧 + protobuf |
| 解析责任 | QQ 客户端 | 自己（这就是 Lagrange.Proto 存在的原因） |
| 会话生命周期 | 跟随客户端进程 | 跟随自己进程，可无头运行 |
| 失败模式 | 客户端崩溃、注入被检测 | 登录被风控、签名服务不可用、协议字段变化 |
| 与 OneBot 的距离 | 近：字段基本现成 | 远：一切都要自己做映射 |

---

## 3. 原生会话的获取（协议层）

### 3.1 连接与帧

- 传输：TCP，连 `msfwifi.3g.qq.com`（IPv6 为 `msfwifiv6.3g.qq.com`）；开了 `GetOptimumServer` 会先 Ping 排序服务器（`Lagrange.Core/Internal/Context/SocketContext.cs:82-91`）。
- 分帧：`HeaderSize = 4`，长度为大端 uint32（`SocketContext.cs:14`、`:31`）；`OnRecvPacket` 直接交给 `PacketContext.DispatchPacket`（`SocketContext.cs:33`）。
- 两层封装：
  - `ServicePacker`：12 号协议（带 D2Key 的 TEA 加密）或 13 号协议；`Parse` 时读 authFlag 选择 TEA 解密（`Lagrange.Core/Internal/Packets/Struct/ServicePacker.cs:13-27`、`:55-88`）。
  - `SsoPacker`：在明文里组织 sequence / retCode / command / message_cookies / dataFlag / reserved，并生成 55 字符 `01-…` trace 写入 `SsoReserveFields`（`Lagrange.Core/Internal/Packets/Struct/SsoPacker.cs:43-68`）。
- 请求-响应配对：`ConcurrentDictionary<int, SsoPacketValueTaskSource>`，按 sequence 把回包 CompletableFuture 化；未命中的包视为服务器主动推送（`Lagrange.Core/Internal/Context/PacketContext.cs:38-100`、`:102-123`）。

### 3.2 服务注册：把“命令字符串”变成方法

`ServiceContext` 在构造期反射扫描所有 `IService`，按 `[Service("命令名")]` 建表，再按 `[EventSubscribe<T>(Protocols)]` 决定它响应哪个事件、适配哪些协议（`Lagrange.Core/Internal/Context/ServiceContext.cs:28-59`）。一个最小的服务长这样：

```csharp
// 节选自 Lagrange.Core/Internal/Services/Login/LoginService.cs:13-15
[EventSubscribe<LoginEventReq>(Protocols.PC)]
[Service("wtlogin.login", RequestType.D2Auth, EncryptType.EncryptEmpty)]
internal partial class LoginService : BaseService<LoginEventReq, LoginEventResp>
```

- 出站：`EventContext.SendEvent<T>(ProtocolEvent)` → `ServiceContext.Resolve(@event)` 得到 `(BotSsoPacket, ServiceAttribute)` → `PacketContext.SendPacket`（`EventContext.cs:55-79`）。
- 入站：`EventContext.HandleServerPacket(BotSsoPacket)` → `ServiceContext.Resolve(packet)` 找到 service → `Parse` 成强类型响应 → 投递事件；找不到服务时只记 Debug 日志（`EventContext.cs:135-150`）。
- 序列号：5000000–9900000 循环分配（`ServiceContext.cs:79-83`）。

登录相关类型共 13 个（`Lagrange.Core/Internal/Services/Login/`），其中 12 个是服务：`LoginService`（TGTGT/`wtlogin.login`）、`PasswordLoginService`（`trpc.login.ecdh.EcdhService.SsoNTLoginPasswordLogin`）、`QrLoginService`（`wtlogin.qrlogin`）、`EasyLoginService`、`KeyExchangeService`、`RefreshA2Service`、`RefreshTicketService`、`NewDeviceLoginService`、`UnusualEasyLoginService`、`TransEmpService`、`ExchangeEmpService`、`UinResolveService`，另有工具类 `NTLoginCommon`。

### 3.3 推送包 → 类型化事件（核心映射表）

服务器 push 走 `trpc.msg.olpush.OlPushService.MsgPush`：`PushMessageService` 把 payload 反序列化成 `MsgPush` 后投递 `PushMessageEvent`（`Lagrange.Core/Internal/Services/Message/PushMessageService.cs:9-17`）。`PushLogic` 用 `MsgPushProcessorAttribute(MsgType, SubType, RequireContent)` 建索引，先精确匹配 `(Type, SubType)`，再按 `SubType=-1` 兜底（`Lagrange.Core/Internal/Logic/PushLogic.cs:11-48`、`:50-75`）。

| `ContentHead.Type` | 值 | SubType | Processor | 产出的 Core 事件 |
| --- | --- | --- | --- | --- |
| `GroupMemberIncreaseNotice` | 33 | — | `GroupMemberIncreaseProcessor` | `BotGroupMemberIncreaseEvent` |
| `GroupMemberDecreaseNotice` | 34 | — | `GroupMemberDecreaseProcessor` | `BotGroupMemberDecreaseEvent` |
| `GroupMessage` | 82 | — | `RichTextMsgProcessor` | `BotMessageEvent` |
| `GroupJoinNotification` | 84 | — | `GroupJoinProcessor` | `BotGroupJoinNotificationEvent` |
| `TempMessage` | 141 | — | `RichTextMsgProcessor` | `BotMessageEvent`（Temp） |
| `PrivateMessage` | 166 | — | `RichTextMsgProcessor` | `BotMessageEvent` |
| `Event0x20D` | 525 | — | `GroupInviteProcessor` | `BotGroupInviteNotificationEvent` |
| `Event0x210` | 528 | 138 / 139 | `FriendRecallMessageProcessor` | `BotFriendRecallEvent` |
| `Event0x210` | 528 | 35 | `FriendRequestProcessor` | `BotFriendRequestEvent` |
| `Event0x2DC` | 732 | 20 | `GroupNudgeProcessor` | `BotGroupNudgeEvent` |
| `Event0x2DC` | 732 | 16 | `GroupReactionProcessor` | `BotGroupReactionEvent` |
| `Event0x2DC` | 732 | 17 | `GroupRecallMessageProcessor` | `BotGroupRecallEvent` |

（`MsgType` 枚举与 `MsgPushProcessorAttribute` 定义见 `PushLogic.cs:78-89`、`:99-111`；各 processor 的 `[MsgPushProcessor(...)]` 声明见 `Lagrange.Core/Internal/Logic/Processors/*.cs` 第 8–11 行。）

`Lagrange.Core` 共 **20** 个事件类型（`Lagrange.Core/Events/EventArgs/`）：

| 分类 | 事件 |
| --- | --- |
| 会话/登录（10） | `BotLoginEvent` `BotOnlineEvent` `BotOfflineEvent` `BotQrCodeEvent` `BotQrCodeQueryEvent` `BotCaptchaEvent` `BotSMSEvent` `BotNewDeviceVerifyEvent` `BotRefreshKeystoreEvent` `BotLogEvent` |
| 消息（1） | `BotMessageEvent`（群/好友/临时消息统一事件，靠 `BotMessage.Type` 区分） |
| 群通知（7） | `BotGroupMemberIncreaseEvent` `BotGroupMemberDecreaseEvent` `BotGroupJoinNotificationEvent` `BotGroupInviteNotificationEvent` `BotGroupRecallEvent` `BotGroupNudgeEvent` `BotGroupReactionEvent` |
| 好友（2） | `BotFriendRequestEvent` `BotFriendRecallEvent` |

### 3.4 消息元素还原

发送与接收共用同一组实体类。`IMessageEntity` 同时承担两种角色（`Lagrange.Core/Message/Entities/IMessageEntity.cs:5-16`）：

```csharp
internal Elem[] Build();                                  // 发送：实体 → protobuf Elem
internal IMessageEntity? Parse(List<Elem> elements, Elem target); // 接收：Elem → 实体
internal Task Preprocess(BotContext, BotMessage);         // 发送前：上传媒体等
internal Task Postprocess(BotContext, BotMessage);        // 接收后：补全 URL 等
```

`MessagePacker.Parse` 的做法是：先按 `ContentHead.Type` 解析出联系人与接收者，再遍历 `MessageBody.RichText.Elems`，对每个 elem 依次询问所有已注册实体工厂，**第一个返回非 null 的实体胜出**（`Lagrange.Core/Message/MessagePacker.cs:37-68`）。联系人解析规则（`:70-90`、`:92-118`）：

| Type | 场景 | 解析方式 |
| --- | --- | --- |
| 166 | 好友私聊 | 好友缓存 |
| 141 | 临时会话 | `ToUid` + `FromTinyId` |
| 82 | 群消息 | `Group.GroupCode` + `FromUin`；缓存缺失时构造 dummy group |

现有 **9 个具体实体**（`Lagrange.Core/Message/Entities/`，另有接口 `IMessageEntity` 与基类 `RichMediaEntityBase`）：`TextEntity` `MentionEntity` `ReplyEntity` `ImageEntity` `RecordEntity` `VideoEntity` `MultiMsgEntity` `GroupFileEntity` `LightAppEntity`。**没有 `FaceEntity`**——这直接导致 Milky 的 face 段只有声明、没有实现（见 4.6）。

### 3.5 缓存：为什么很多 API“要先登录一会儿”

`CacheContext` 负责好友/群/群成员的内存缓存；登录后由 system 服务族拉取。这解释了 Milky 的两个现象：

- `get_friend_list` / `get_group_list` 能秒回：读缓存，不发网络包；
- 发群消息前要用 `CacheContext.ResolveMember(groupUin, BotUin)` 拿到自己在群里的成员对象（`MessagingLogic.cs:59-72`），缓存没热时可能失败。

### 3.6 富媒体：Highway 与 FlashTransfer

`ImageEntity.Preprocess` 是“发送图片”的完整链路（`Lagrange.Core/Message/Entities/ImageEntity.cs:32-72`）：

1. 按群/私聊发 `ImageGroupUploadEventReq` / `ImageUploadEventReq` 申请上传槽位；
2. 若允许动态代码且非 macOS：`HighwayContext.UploadFile(stream, IsGroup ? 1004 : 1003, ProtoHelper.Serialize(result.Ext))`；
3. 否则走 FlashTransfer：`UploadFile(UKey, IsGroup ? 1407 : 1406)`；
4. 接收侧 `Postprocess` 再发下载事件，把 `FileUrl` 补进实体。

语音/视频的编解码不在协议层：录音发送前用 `Lagrange.Codec` 把 PCM 转 Silk V3（`AudioCodec.cs:8-40`），视频缩略图取首帧（`VideoCodec.cs:10-30`），底层是 P/Invoke 原生库。

### 3.7 一个必须纠正的说法

总 README 的路线图里写“`Lagrange.Codec`：TLV / 包编解码”——**不准确**。`Lagrange.Codec` 只做媒体转码（Silk/视频首帧）；TLV 帧结构与 SSO 包实际在：

- `Lagrange.Core/Internal/Packets/Struct/{SsoPacker,ServicePacker,SsoPacket,SsoReserveFields}.cs`
- `Lagrange.Core/Utility/Binary/{BinaryPacket,Prefix,SegmentBufferWriter}.cs`
- `Lagrange.Core/Utility/Cryptography/{TeaProvider,AesGcmProvider,EcdhProvider,...}.cs`

---

## 4. Milky 协议服务

### 4.1 为什么从 OneBot 迁到 Milky

Milky 不是 OneBot 的一个实现，而是**新协议**（`https://milky.ntqqrev.org`，实现声明版本 `1.2`，`Lagrange.Milky/Constants.cs:26`）。它在工程上解决了 OneBot v11 的几个历史包袱：

| 维度 | OneBot v11 | Milky |
| --- | --- | --- |
| 动作命名 | 缩写式：`send_group_msg` / `get_group_member_info` | 全词式：`send_group_message`（`msg` 展开为 `message`），其余如 `get_group_member_info` 同名 |
| 路由 | 裸动作名：`POST /send_group_msg` | 统一前缀：`POST /api/send_group_message` |
| 消息 ID | 实现自定义 32 位 `message_id` | 直接暴露 `message_seq`（服务器序列号），不造 ID |
| 回复 | `reply` 段引用 `message_id` | `reply` 段引用 `message_seq`，需要实现方缓存原消息 |
| 事件 | `post_type` 分四类 + 平铺字段 | `event_type` + 统一 `data` 对象（`EventBase.cs:5-17`） |
| 消息事件 | `message_type` + 平铺 sender | `peer_id` / `sender_id` / `message_scene` + `segments`（`MessageBase.cs:9-27`） |
| 推送通道 | HTTP POST / WS / SSE | WS / WebHook；SSE 明确标记 `wontimpl` |
| 媒体资源 | 直接给 `file` 路径/URL | 接收侧给 `resource_id` + `temp_url`，发送侧给 `uri`（由实现方解析） |

一句话：Milky 把“实现方要猜的语义”（message_id、sub_type、CQ 码转义、媒体本地路径）换成了**显式字段 + 服务器侧标识**。代价是生态不兼容——OneBot 应用不能直接接。

### 4.2 启动与依赖注入

`Program.cs` 只做三件事：UTF-8、应用信息、配置检查，然后走 host 构建（`Lagrange.Milky/Program.cs:10-27`）：

```csharp
Host.CreateApplicationBuilder(args)
    .ConfigureConfiguration(c => c.AddJsonFile(Path.GetFullPath(Constants.ConfigFileName), false, true))
    .ConfigureCore()
    .ConfigureMilky()
    .Build()
    .RunAsync();
```

- `ConfigureCore()`：绑 `Core.*` 配置 → `BotConfig`（**协议硬编码为 `Protocols.Linux`**，`HostApplicationBuilderExtension.cs:50`）→ 建 keystore → `BotFactory.Create` → 注册 `CoreLoggerService` / `CoreLoginService`。
- `ConfigureMilky()`：注册 `MessageCache`、`ResourceResolver`、`EntityConvert`、`AddApiHandlers(debug)`、`MilkyHttpApiService`；按开关注册 WS / WebHook 事件服务（`HostApplicationBuilderExtension.cs:109-151`）。

为什么协议是 Linux：默认签名服务只支持 Linux 客户端参数（`DefaultBotSignProvider` 对非 Linux 抛 `NotSupportedException`，`Lagrange.Core/Common/BotSignProvider.cs:24-34`），且 `BotAppInfo` 的 Linux 参数（`Qua="V1_LNX_NQ_3.2.26_46494_GW_B"`、`SsoVersion=19`、`AppId=1600001615`、`AppClientVersion=46494`）是这套实现唯一持续维护的（`Lagrange.Core/Common/BotAppInfo.cs:33-55`）。**这不是“可选优化”，而是当前可用的唯一形态。**

### 4.3 API 分发：源码生成 + keyed DI + 四步管线

每个 API 是一个 handler 类，声明 `[Api("名字")]` 即可，注册代码由 Roslyn 生成器产出（`Lagrange.Milky.Implementation.Api.Generator/MilkyApiHandlerGenerator.cs:120-133`）：

```csharp
// 生成结果示意（ServiceCollectionExtension.g.cs）
services.AddKeyedSingleton<IApiHandler, SendGroupMessageHandler>("send_group_message");
```

请求处理是一条固定管线（`Lagrange.Milky/Api/MilkyHttpApiService.cs`）：

| 步骤 | 行号 | 行为 |
| --- | --- | --- |
| 校验 | `:106-126` | 非 POST → 405；token 不匹配 → 401 |
| 取 token | `:127-136` | 空 token 直接放行；要求 `Bearer ` 前缀，且 `authorization.AsSpan(7).SequenceEqual(_token)` |
| 找 handler | `:137-145` | 取路径 `path[_prefix.Length+1..]` 作为 key，`GetKeyedService<IApiHandler>(key)`；找不到 → 404 |
| 反序列化参数 | `:146-170` | 读 body → `JsonUtility.Deserialize(type, body)`；失败 → `ApiFailedResult(-400, "parameter deserialize failed")` |
| 取结果 | `:172-200` | 成功包 `ApiOkResult`；`OperationException` → `(Result, ErrMsg)`；`ApiException` → `(Retcode, Error)`；其它 → `(-400, "Internal server error")` |
| 写响应 | `:202-250` | 状态码文本 + JSON body（`application/json; charset=utf-8`） |

`IApiHandler` 有两类泛型便于省略参数/结果（`Api/Handler/IApiHandler.cs`）：`IEmptyParameterApiHandler<TResult>`、`IEmptyResultApiHandler<TParameter>`。一个最小 handler（`Api/Handler/Message/SendGroupMessageHandler.cs:9-21`）：

```csharp
[Api("send_group_message")]
public class SendGroupMessageHandler(BotContext bot, EntityConvert convert)
    : IApiHandler<SendGroupMessageParameter, SendGroupMessageResult>
{
    public async Task<SendGroupMessageResult> HandleAsync(SendGroupMessageParameter input, CancellationToken ct)
    {
        var chain = await convert.GroupSegmentsAsync(input.Message, input.GroupId, ct);
        var result = await bot.SendGroupMessage(chain, input.GroupId);
        return new SendGroupMessageResult((long)result.Sequence, new DateTimeOffset(result.Time).ToUnixTimeSeconds());
    }
}
```

### 4.4 统一返回与错误映射

成功：`{"status":"ok","retcode":0,"data":{…}}`（`Api/Result/ApiOkResult.cs:5-14`）
失败：`{"status":"failed","retcode":N,"message":"…"}`（`Api/Result/ApiFailedResult.cs:5-14`）

这套 envelope 与 OneBot 的 `OneBotResult` 结构几乎一致（`status` / `retcode` / `data` / `message`），因为迁移时保留了“应用侧好写”的部分，只改了语义与命名。异常到 retcode 的映射是显式的：Core 的业务失败抛 `OperationException(result, errMsg)`（`Lagrange.Core/Exceptions/OperationException.cs`），Milky 自己的 API 级错误抛 `ApiException(retcode, error)`（`Lagrange.Milky/Api/Exception/ApiException.cs:3`）。

### 4.5 事件推送

`EventService` 是唯一的事件分发点：注册 **8 个 Core 事件**，转换成 Milky 事件后序列化广播（`Lagrange.Milky/Event/EventService.cs:29-36`）：

| Core 事件 | Milky `event_type` | 数据要点 |
| --- | --- | --- |
| `BotOfflineEvent` | `bot_offline` | reason + tips（`EntityConvert.Event.cs:9-13`） |
| `BotMessageEvent` | `message_receive` | 完整 `MessageBase`（`peer_id`/`message_seq`/`sender_id`/`segments`/`message_scene`，`:15-19`） |
| `BotGroupRecallEvent` / `BotFriendRecallEvent` | `message_recall` | scene=`group`/`friend` + seq + author/operator（`:59-82`） |
| `BotGroupNudgeEvent` | `group_nudge` | group/operator/target/action（`:21-25`） |
| `BotGroupMemberIncreaseEvent` | `group_member_increase` | group/member/operator/invitor（`:27-36`） |
| `BotGroupMemberDecreaseEvent` | `group_member_decrease` | group/user/operator（可为 null，`:38-46`） |
| `BotFriendRequestEvent` | `friend_request` | initiator uid/uin + message + source（`:48-57`） |

投递机制：序列化为 UTF-8 JSON（`JsonUtility.SerializeToUtf8Bytes(result.GetType(), result)`），在 `ReaderWriterLockSlim` 读锁下逐个调用订阅者（`EventService.cs:41-61`）。通道有两个：

- **WebSocket**：`MilkyWebSocketEventService` 监听 `{Prefix}event`（`:18`、`:31`），GET + `IsWebSocketRequest` 才升级；token 支持 `Authorization: Bearer` 或 query `?access_token=`（`:167-220`）。每连接一把发送锁，避免并发写同一 socket。
- **WebHook**：`MilkyWebHookEventService` 把同一份 JSON POST 到 `Milky.WebHook.Url`（`MilkyWebHookEventService.cs:10-15`、`:43`），非 2xx 只记日志。

### 4.6 实现状态（README 复选框为准）

`Lagrange.Milky/README.md` 的 Feature List 逐项打勾，全文 `[x]`=54、`[ ]`=67；按顶层条目统计：

| 分类 | 已实现 | 未实现 |
| --- | --- | --- |
| api/system | 10 | 5（`set_avatar` `set_nickname` `set_bio` `get_custom_face_url_list` `get_csrf_token`） |
| api/message | 7 | 2（`get_forwarded_messages` `mark_message_as_read`） |
| api/friend | 1 | 4（`send_profile_like` 与 friend request 的 get/accept/reject） |
| api/group | 7 | 14（成员管理、禁言、公告、精华、入群请求等） |
| api/file | 4 | 7（`get_group_files`、文件夹增删改、私有文件下载 URL 等） |
| event | 6 | 13（`group_admin_change`、`group_essence_message_change`、`group_file_upload` 等） |
| segment 接收 | 8 | 5（face / file / market_face / light_app / xml） |
| segment 发送 | 7 | 2（face / video） |
| forward 内部 | 仅 text | 其它类型 |

代码里已实现 **29 个 API handler**（`grep -rho '\[Api("' Lagrange.Milky/Api/Handler | wc -l`）。README 与代码有若干不同步，集成前应以代码为准：

- `group_member_increase` 在 `EventService.cs:32` 已注册、`EntityConvert.Event.cs:27-36` 已映射，但 README 事件清单未勾选；
- `group_invitation` 有实体类（`Entity/Event/GroupInvitationEvent.cs`）但**没有任何推送路径**；
- `face` 段在 `ISegment.cs` 里有类型声明，但发送方向 `FaceOutgoingSegment => throw new NotImplementedException()`（`EntityConvert.Segment.cs:106-107`，注释 `TODO: no FaceEntity`），因为 Core 根本没有 FaceEntity；
- 接收方向 `file` 段代码其实已实现（`EntityConvert.Segment.cs:73`，`GroupFileEntity → FileIncomingSegment`）、发送方向 `video` 也已实现（`:124-128`），但 README 仍标未勾选；
- 发送方向 `light_app` 只有类型声明，转换器没有对应分支，实际落到 `default => throw new NotSupportedException()`（`EntityConvert.Segment.cs:130`）。

结论：**Milky 的“能发文本/图片/语音/视频/合并转发，能收消息和少数群通知”，但群管理、好友管理、表情、文件体系都还不完整**。

---

## 5. 历史 OneBot v11 适配器（重点章节）

> 本章所有代码引用形如 `git show 1f46bc9:Lagrange.OneBot/<path>:<line>`，可用 `git show <sha>:<path> | cat -n` 复现。`1f46bc9` 是**最后一个包含完整 `Lagrange.OneBot/` 的提交**（2025-05-14，即 `860bca1^`）。

### 5.1 生命周期

| 日期 | 提交 | 变化 |
| --- | --- | --- |
| 2025-04-09 | `e5abb38` | 新建 `Lagrange.OneBot` 项目（V2 版 OneBot 适配器） |
| 2025-04-09 ~ 05-14 | `ff92120` `97dfb95` `ef6251e` `c897582` `b35b8f0` `895b13b` `c7d4eaf` `54513a2` `1745bf2` `1f46bc9` | 逐个动作实现：`can_send_image` / `close_qrcode` / `send_private_msg` / PbSendMsg / 富媒体 / `send_msg` / `upload_private_file` / Logout |
| 2025-05-13 | `e804309` | **Milky 初始化**（与 OneBot 同期存在） |
| 2025-05-14 | `1f46bc9` | OneBot 最后一个功能提交 |
| 2025-05-14 | `860bca1` | `[OneBot] Depreciate OneBot`：删除 `Lagrange.OneBot/` 全部 80 个文件，`Lagrange.Core.sln` 减 8 行 |
| 2025-05-15 | `f500ec8` | 删除 `OneBot.md`（删除前已是空文件） |
| 2025-05-16 | `32451b5` | `[Core] No More OneBot`：`InternalsVisibleTo("Lagrange.OneBot")` → `("Lagrange.Milky")` |
| 2025-05-21 | `d669f64` | `[Solution] NoneBot adapter has been completed`（生态侧转向） |

### 5.2 目录结构（80 个文件，按职责）

```
Lagrange.OneBot/
├── Program.cs / Constant.cs
├── Core/            AccountOption, BotService（登录、二维码、keystore）
├── Database/        MessageRecord, FileRecord, StorageService（SQLite）
├── Entity/
│   ├── Action/      OneBotAction, OneBotResult, OneBotMessage, OneBotMessageResponse,
│   │                OneBotQrCodeRequest, OneBotUploadPrivateFile
│   ├── Message/     OneBotGroupMessage, OneBotGroupSender, OneBotPrivateMessage,
│   │                OneBotSegment, OneBotSender
│   ├── Meta/        OneBotLifecycle, OneBotHeartBeat, OneBotMeta, OneBotStatus
│   └── OneBotEntityBase.cs, OneBotSerializerContext.cs（源生成 JSON）
├── Message/
│   ├── Entity/      AtSegment, ImageSegment, RecordSegment, TextSegment, VideoSegment
│   ├── Factory/     At/Image/Record/Text/VideoSegmentFactory + CommonResolver
│   └── MessageService, ISegment, ISegmentFactory, SegmentSubscriberAttribute
├── Network/
│   ├── Options/     ForwardWS / HttpPost / Http / ReverseWS / WS ServiceOptions
│   └── Service/     Http, HttpPost, ForwardWS, ReverseWS（+Factory）
├── Operation/       OperationService, OperationAttribute, IOperation,
│                    Ability/（can_send_image, can_send_record）,
│                    Generic/（fetch_qrcode_info, close_qrcode）,
│                    Message/（send_msg, send_group_msg, send_private_msg, upload_private_file）
├── Resources/       appsettings.json, Dockerfile, docker-entrypoint.sh
└── Utility/         CaptchaResolver, JsonHelper, QrCodeHelper, Extension/
```

启动入口：`Host.CreateApplicationBuilder(args).ConfigureCore().ConfigureSQLite().ConfigureServices().ConfigureOneBot().Build()`（`Program.cs:29-36`）。配置缺失时从嵌入资源解压 `appsettings.json` 并 `Console.ReadKey` 等用户确认（`Program.cs:14-27`）。

### 5.3 动作层：只有 8 个动作

`OperationService` 在构造期反射扫描带 `[Operation("api")]` 的类型建 `Dictionary<string, Type>`（`Operation/OperationService.cs:18-42`）；请求进来后反序列化 `OneBotAction`，按 `action.Action` 查表、`ActivatorUtilities` 注入依赖、调用 `IOperation.HandleOperation(bot, params)`，最后回填 `Echo`（`OperationService.cs:46-78`）。未知动作返回 `retcode=404`，异常返回 `retcode=200` + `status=failed`（用 HTTP 语义当错误码，是这套实现的一个粗糙点）。

`git grep -h -o 'Operation("[^"]*")' 1f46bc9 -- Lagrange.OneBot | sort -u` 的结果**只有 8 个**：

| 动作 | 参数 | 行为 | 证据 |
| --- | --- | --- | --- |
| `send_private_msg` | `user_id`, `message` | `ConvertToChain` → `SendFriendMessage` → 存库 → 返回 hash | `Operation/Message/SendPrivateMessageOperation.cs:12-26` |
| `send_group_msg` | `group_id`, `message` | `SendGroupMessage` → `CalcMessageHash` 作 `message_id` | `Operation/Message/SendGroupMessageOperation.cs:11-23` |
| `send_msg` | `message_type` + 上面二者之一 | 按类型分派到 group/private 两条路 | `Operation/Message/SendMessageOperation.cs:11-37` |
| `upload_private_file` | `user_id`, `file`, `name` | **打开本地文件路径** → `SendFriendFile` | `Operation/Message/SendPrivateFileOperation.cs:9-30` |
| `can_send_image` | — | `{"yes":true}` | `Operation/Ability/CanSendImage.cs:7-12` |
| `can_send_record` | — | `{"yes":true}` | `Operation/Ability/CanSendRecord.cs:7-12` |
| `fetch_qrcode_info` | `k`（base64 变体） | 解 base64（`*`→`+`、`-`→`/`）→ `FetchQrCodeInfo` | `Operation/Generic/FetchQrCodeInfoOperation.cs:9-25` |
| `close_qrcode` | `k`, `confirm` | `CloseQrCode(kCode, confirm)` | `Operation/Generic/CloseQrCodeInfoOperation.cs:9-30` |

**没有** `get_login_info`、`get_group_list`、`get_group_member_list`、`set_group_*`、`send_like`、`delete_msg` 等常见动作——`git log -S 'get_login_info' -- Lagrange.OneBot` 在历史中也无命中。

### 5.4 事件构造：只有 message 与 meta_event

事件实体都继承 `OneBotEntityBase`（`time` / `self_id` / `post_type`，`Entity/OneBotEntityBase.cs:5-18`）。实际会推送的只有：

| OneBot 事件 | 类 | 关键字段映射 |
| --- | --- | --- |
| `post_type=message`, `message_type=group` | `OneBotGroupMessage` | `group_id`=群号、`user_id`=发送者、`sender`=`OneBotGroupSender`（nickname/card/level/role…）、`message`=段数组、`raw_message`、`font=0`、`sub_type="normal"`（`Entity/Message/OneBotGroupMessage.cs:8-33`，字段行 `:12`、`:24`） |
| `post_type=message`, `message_type=private` | `OneBotPrivateMessage` | `user_id`、`sub_type="friend"`（好友）/`"group"`（临时会话）、`target_id`（`Entity/Message/OneBotPrivateMessage.cs:6-25`） |
| `post_type=meta_event`, `meta_event_type=lifecycle` | `OneBotLifecycle` | `sub_type="connect"`，连接建立后立刻发 |
| `post_type=meta_event`, `meta_event_type=heartbeat` | `OneBotHeartBeat` | `interval` + `status{online,good,app_good,...}` |

**没有 notice / request 事件**。`git log -S 'notice' -- Lagrange.OneBot` 空白；`MessageService` 只注册了 `BotMessageEvent`（`Message/MessageService.cs:45-50`）。也就是说：加群、退群、禁言、好友申请这些在 NapCat 里是 `notice` 的事件，在这套历史实现里**根本不会推送**。

另一个“不完整”的硬证据：`OneBotGroupMessage.RawMessage` 在构造时被显式传空串（`Message/MessageService.cs:85-129` 的 group 分支），而 `MessageOption.StringPost` 虽定义了却未见使用——所以 `raw_message` 对应用永远为空。

### 5.5 消息段：5 个类型 + 双向工厂（双重派发）

段实体（`Entity/Message/OneBotSegment.cs:7-12` 只有 `type` + `data`）由 5 个类承载：

| 段 | 字段 | Core 实体 | 发送实现 | 接收实现 |
| --- | --- | --- | --- | --- |
| `text` | `text` | `TextEntity` | ✅ | ✅ |
| `at` | `qq`（字符串）、`name` | `MentionEntity` | ❌ `throw new NotImplementedException()`（`Message/Factory/AtSegmentFactory.cs:14`） | ✅ |
| `image` | `file`/`filename`/`url`/`summary`/`subType` | `ImageEntity` | ✅ `CommonResolver.ResolveStream` 支持 `base64://` / `http(s)` / `file` | ✅ |
| `record` | `file`/`url` | `RecordEntity` | ✅ | ✅ |
| `video` | `file`/`url` | `VideoEntity` | ✅（`VideoCodec.FirstFrame` 取缩略图） | ❌ 工厂**没有** `[SegmentSubscriber]` 特性，不会接收 |

注册与双向派发靠 `MessageService` 构造期反射：读 `[SegmentSubscriber<TEntity>("type", "sendType")]`，建 `_entityToFactory` 与 `_segmentToFactory` 两个 `FrozenDictionary`（`Message/MessageService.cs:56-78`、`:161`）。发送时按 `type` 找工厂反序列化 `data` 再 `Build`，接收时按实体类型找 `Parse`（`MessageService.cs:131-153`、`:155-173`）。

这套设计的**优点**是加一个段类型只需加“实体 + 工厂 + 特性”三件套；**缺点**是它把“QQ 元素能力”当成了“OneBot 能力”，Core 缺什么，OneBot 就缺什么（`at` 发送、`video` 接收、`face`/`reply`/`forward` 整体缺失都是这个原因）。

### 5.6 网络层：4 种接入形态

`Network/` 同时支持 OneBot v11 的四种标准接法，配置在 `Implementations` 数组（可多连接）：

| 形态 | 类 | 方向 | 要点 |
| --- | --- | --- | --- |
| HTTP（服务端） | `HttpService` | 应用 → 实现 | `HttpListener`；`POST /{action}`；token 校验 `Authorization` 或 `?access_token=`；同步请求-响应（`HttpService.cs:34`、`:90-112`） |
| 正向 WS（服务端） | `ForwardWSService` | 应用连过来 | 同一端口区分 `/api` 与 `/event`；非 API 连接发 lifecycle + 心跳 |
| 反向 WS（客户端） | `ReverseWSService` | 实现连应用 | 连上后带 `X-Client-Role` / `X-Self-ID` / `Authorization: Bearer`（`ReverseWSService.cs:93-104`）；`UseUniversalClient` 决定单连接还是 api/event 双连接（`:138`、`:161-164`） |
| HTTP POST（上报） | `HttpPostService` | 实现 → 应用 | 只推事件；`Secret` 非空时加 `X-Signature: sha1=…`（`HttpPostService.cs:53`）；启动发 lifecycle，并按间隔发心跳（`:103`） |

`LagrangeWebSvcCollection` 负责读配置、为每个 `Implementation` 建 `IServiceScope` 和对应 web service，并把 `OnMessageReceived` 接到 `OperationService.HandleOperation`（`Network/LagrangeWebSvcCollection.cs:29-93`、`:114-140`）。

### 5.7 message_id：一个 32 位合成 ID

OneBot 要求 `message_id` 能用于回复/撤回，而 QQ 侧有 `MessageId`（`0x10000000ul<<32 | random`）与 `Sequence`（服务器序号）两个标识。历史实现的做法是**拼一个 32 位整数**（`Database/StorageService.cs:103`）：

```csharp
public static int CalcMessageHash(ulong msgId, int seq) => ((ushort)seq << 16) | (ushort)msgId;
```

- 高 16 位 = `Sequence`，低 16 位 = `MessageId` 截断；
- 同时把完整消息写进 SQLite（`MessageRecord`：SelfUin/MessageId/Sequence/ClientSequence/ContactUin/GroupUin/Random/Data，`StorageService.cs:31-49`），回复时再用 hash 查回来 `MessagingLogic.Parse` 还原 `BotMessage`；
- 代价：`message_id` 不是单调 ID，且**跨重启依赖本地库**；两个 16 位截断在极端情况下会撞。

### 5.8 为什么被废弃（只列证据，不臆测动机）

1. **官方信号**：`860bca1 [OneBot] Depreciate OneBot`（2025-05-14）一次删掉 80 个文件；两天后 `32451b5 [Core] No More OneBot` 把主库的 `InternalsVisibleTo` 从 OneBot 换成 Milky。提交信息的措辞（Depreciate / No More）已经说明这是有意的退场，而不是重写。
2. **时间重叠**：Milky 初始化（`e804309`，2025-05-13）恰好发生在 OneBot 被删的前一天。这不是“先废弃、后找替代”，而是**替代品就绪后立即切换**。
3. **代码成熟度不足**：只有 8 个动作、没有 notice/request、`at` 不能发、`video` 不能收、`raw_message` 永远为空、错误码用 200/404/521 混搭。它更像一个“证明可行”的样本，而不是可交付的 OneBot 实现。
4. **协议选型**：Milky 的设计（`message_seq`、显式 `scene`、`resource_id`）更适合协议端，而 OneBot v11 的字段语义需要大量猜测与兼容层——维护成本高、收益低。

### 5.9 作为样本的价值

即便被废弃，它仍是**“原生会话 → OneBot”最干净的实证**：动作=8 个、事件=2 类、段=5 种、网络=4 种，代码量小到可以完整读完。读它的顺序建议：

1. `Operation/OperationService.cs` —— 动作路由的骨架；
2. `Message/MessageService.cs` —— 事件与段的双向转换；
3. `Message/Factory/*` —— 段工厂如何绑定 Core 实体；
4. `Network/Service/*` —— 四种接入形态的差异。

它同时也解释了为什么今天的 OneBot 适配器大多长在客户端注入里：**协议端离 OneBot 太远**，越往下做（notice/request/群管理）成本越高；而客户端里字段现成，映射成本低一个数量级。

---

## 6. 消息段映射表

### 6.1 接收方向（QQ → 应用）

| Core 实体（`Lagrange.Core/Message/Entities/`） | Milky segment（现行） | 历史 OneBot segment（`1f46bc9`） | 备注 |
| --- | --- | --- | --- |
| `TextEntity` | `text{text}` | `text{text}` | 三列全通 |
| `MentionEntity`（Uin!=0） | `mention{user_id,name}` | `at{qq,name}` | 历史 `qq` 是字符串 |
| `MentionEntity`（Uin==0） | `mention_all` | ❌ | OneBot 侧无 @全体 |
| `ReplyEntity` | `reply{message_seq}` | ❌ | 历史实现没有 reply 段 |
| `ImageEntity` | `image{resource_id,temp_url,width,height,summary,sub_type}` | `image{file,url,summary,subType}` | `sub_type` 0=normal / 1=sticker |
| `RecordEntity` | `record{resource_id,temp_url,duration}` | `record{file,url}` | 历史无时长 |
| `VideoEntity` | `video{resource_id,temp_url,width,height,duration}` | ❌（工厂未注册） | 历史 `VideoSegmentFactory` 无 `[SegmentSubscriber]` |
| `MultiMsgEntity` | `forward{forward_id,title,preview,summary}` | ❌ | Milky 侧 title/preview/summary 仍是 TODO 空串 |
| `GroupFileEntity` | `file{file_id,file_name,file_size,file_hash}` | ❌ | 历史无 file 段 |
| `LightAppEntity` | `light_app{app_name,json_payload}` | ❌ | |
| （无 face 实体） | `face{face_id}`（仅声明） | ❌ | `EntityConvert.Segment.cs:51` 注释占位 |
| （无 market face 实体） | `market_face{url}`（仅声明） | ❌ | `EntityConvert.Segment.cs:81` 注释占位 |
| （无 xml 实体） | `xml{service_id,xml_payload}`（仅声明） | ❌ | `EntityConvert.Segment.cs:83` 注释占位 |

### 6.2 发送方向（应用 → QQ）

| Milky outgoing segment | Core 实体 | 实现状态 | 限制 |
| --- | --- | --- | --- |
| `text` | `TextEntity` | ✅ | — |
| `mention` | `MentionEntity(user_id, null)` | ✅ | 不带昵称 |
| `mention_all` | `MentionEntity(0, "@全体成员")` | ✅ | 固定文案 |
| `reply` | `ReplyEntity(message)` | ✅ | 必须先 `MessageCache.GetMessageAsync` 命中，否则抛 `message not found`（`EntityConvert.Segment.cs:133-148`） |
| `image` | `ImageEntity` | ✅ | `uri` 支持本地/HTTP/base64，按 `summary` + `normal/sticker` 映射 |
| `record` | `RecordEntity` | ✅ | 需要能转 Silk（`Lagrange.Codec`） |
| `video` | `VideoEntity` | ✅ | 可带 `thumb_uri` |
| `forward` | `MultiMsgEntity` | ✅（仅文本可嵌套） | 内部消息用 `BotMessage.CreateCustomFriend` 伪造，每条仅 text（`:150-161`） |
| `face` | — | ❌ `NotImplementedException` | Core 无 FaceEntity |
| `light_app` | `LightAppEntity` | ❌ | 有 outgoing 类型声明，但 `CommonSegmentAsync` 无对应分支，走 default 抛 `NotSupportedException`（`EntityConvert.Segment.cs:130`） |

### 6.3 差异与坑

- **图片/语音/视频的“资源”语义**：OneBot 历史实现接收给的是 `file`/`url`（用户可直接 GET），Milky 给的是 `resource_id` + `temp_url`（临时 URL，需要 `get_resource_temp_url` 续期或下载转存）。
- **@ 与回复**：OneBot 历史实现 `at` 只能收不能发，`reply` 完全没有；Milky 两者都有，但 `reply` 依赖消息缓存——缓存淘汰（LRU 1000）后回复会失败。
- **合并转发**：只有 Milky 有；且只有“接收能拿到 `forward_id`、发送能构造文本型合并”，历史实现完全没有。
- **表情**：三套模型全缺（Core 无实体 → Milky 只有声明 → OneBot 历史无段）。

---

## 7. ID 与路由

### 7.1 Milky 的 ID 体系

| 字段 | 含义 | 构造规则 | 证据 |
| --- | --- | --- | --- |
| `peer_id` | 会话语义的目标 | 群消息 = 群号；好友消息 = 对方 uin；临时会话 = 对方 uin | `EntityConvert.Message.cs:18-44` |
| `message_seq` | 消息序号 | 群 = `BotMessage.Sequence`；好友 = `ClientSequence`（本地随机 10000–99999）；临时 = `Sequence` | `EntityConvert.Message.cs:18-44`；`BotMessage.cs:5-45` |
| `sender_id` | 发送者 uin | `Contact.Uin` | 同上 |
| `message_scene` | 会话类型 | `friend` / `group` / `temp`（由消息子类决定） | `Entity/Message/MessageBase.cs:6-8` |

关键差异：**Milky 没有 `message_id`**。应用要“对某条消息操作”，只能用 `(peer_id, message_seq)` 或 `message_scene` + 序号；回复时这个序号会进 `ReplyEntity`，最终由 Core 在发送时还原成原生回复元素。

### 7.2 好友消息为什么用 `ClientSequence`

`BotMessage.Sequence` 是服务器在 `PbSendMsgResp` 里回填的；但好友消息接收时（`ContentHead` 166）没有可靠的服务器序号，因此 Milky 用本地生成的 `ClientSequence` 作为 `message_seq`（`EntityConvert.Message.cs:18-25`）。后果：

- 好友消息的 `message_seq` 只在**本实现进程内**有意义，换实现/重启后不可复用；
- 群消息的 `message_seq` 来自服务器，相对稳定，可用于回复、撤回。

### 7.3 群/私聊路由如何构造

- 发群消息：`peer_id`（群号）→ `CacheContext.ResolveMember(groupUin, BotUin)` 取自己 → `MessagePacker.Build` 写 `RoutingHead.Grp{GroupUin}`；
- 发好友消息：`peer_id`（uin）→ `ResolveFriend` 两次（对方 + 自己）→ `RoutingHead.C2C{PeerUin, PeerUid}`；
- 回复：`ReplyEntity` 里存的是原 `BotMessage`，发送时由 `ReplyEntity.Build()` 生成对应的 `SrcSequence`/`MsgUid` 元素；Milky 侧必须能查到原消息。

消息 ID 稳定性还有一个工程含义：**历史 OneBot 实现的 `message_id` 依赖本地 SQLite**（数据库文件默认为 `lagrange.db`，可用配置 `DatabasePath` 覆盖），删库/换机后旧 `message_id` 全部失效；Milky 改用服务器 `message_seq` 后，群消息的回复/撤回在重启后仍可用，这是迁移的一个实际收益。

---

## 8. 接入方式与部署

### 8.1 端点

| 能力 | 地址 | 方法 | 说明 |
| --- | --- | --- | --- |
| API | `http://{Host}:{Port}{Prefix}api/{api_name}` | POST | `Prefix` 默认 `/`，所以实际是 `/api/send_group_message`；只接受 POST，其它方法 405（`MilkyHttpApiService.cs:106-126`） |
| 事件 WS | `ws://{Host}:{Port}{Prefix}event` | GET + Upgrade | 路径必须精确匹配（`MilkyWebSocketEventService.cs:18`、`:174`） |
| 事件 WebHook | `Milky.WebHook.Url` | POST JSON | 由实现主动推给应用，非 2xx 只记日志 |

### 8.2 鉴权

- `Milky.AccessToken` 为空 → 不校验；
- HTTP：只认 `Authorization: Bearer <token>`（`MilkyHttpApiService.cs:127-136`）；
- WS：`Authorization: Bearer <token>` 或 `?access_token=<token>`（`MilkyWebSocketEventService.cs:201-220`）；
- 两者都是**明文比较**（大小写不敏感的 `Bearer ` 前缀 + span 逐字节相等），所以部署时务必套反向代理 / 内网 / TLS，别直接暴露公网。

### 8.3 最小配置（`appsettings.jsonc`）

```jsonc
{
  "Core": {
    "Signer": { "Url": "https://sign.lagrangecore.org" },
    "Login": { "Uin": 0, "Password": null, "DeviceName": "LGR-Milky" }
  },
  "Milky": {
    "Host": "127.0.0.1",
    "Port": 3000,
    "Prefix": "/",
    "AccessToken": "change-me",
    "EnabledWebSocket": true
  }
}
```

要点（`Lagrange.Milky/Resources/appsettings.jsonc:19-75`）：`Host`/`Port` 必填；`Password` 为 `null` 时走二维码；`AccessToken` 为 `null` 时不鉴权；`WebHook.Url` 为 `null` 时关闭 WebHook；`Message.Cache.Policy=LRU`、`Capacity=1000`；`Message.IgnoreBotMessage` 控制是否推送自己发的消息（`EventService.cs:87`）。

### 8.4 部署形态

| 形态 | 做法 | 适用 |
| --- | --- | --- |
| 独立进程 | `dotnet run --project Lagrange.Milky` 或 AOT publish | 长期运行、单账号 |
| 容器 | 仓库自带 Dockerfile（Alpine AOT 构建 + Alpine 运行） | 无头 Linux / 编排 |
| 库嵌入 | 引用 `Lagrange.Core` NuGet，自己写协议层 | 自定义协议、内部工具 |
| C ABI 嵌入 | `Lagrange.Core.NativeAPI` 提供 `CreateMessageBuilder` / `AddText` / `AddImage` 等 `[UnmanagedCallersOnly]` 入口 | 非 .NET 语言集成 |
| 最小样本 | `Lagrange.Core.Runner`（73 行，二维码登录 + 发一条消息） | 学习/验证账号 |

### 8.5 登录态与 keystore

- 文件：`{Uin}.keystore`（`HostApplicationBuilderExtension.cs:65`）；存在则反序列化复用，不存在则 `CreateEmpty()` 走完整登录。
- 登录成功/刷新时 `CoreLoginService` 写回 keystore（`CoreLoginService.cs:80-86`）。
- 无 Uin/密码：二维码登录，二维码写到 `qrcode.png` + ASCII 输出（`CoreLoginService.cs:100-106`）；`CompatibleQrCode` 为终端兼容模式。
- 新设备验证/验证码/短信：分别通过 `BotNewDeviceVerifyEvent`、`ICaptchaResolver`、控制台 `ReadLine` 处理（`CoreLoginService.cs:48-76`）。

---

## 9. 限制与风险

### 9.1 能力边界（Milky 未实现清单）

以 `Lagrange.Milky/README.md` 为准，尚未实现的高频能力：

- **群管理**：`set_group_avatar`、`set_group_member_admin`、`set_group_member_mute`、`set_group_whole_mute`、`kick_group_member`、`get_group_announcement_list`、`send_group_announcement`、`delete_group_announcement`、`get_group_essence_messages`、`set_group_essence_message`、入群/邀请的 accept/reject；
- **好友**：`send_profile_like`、好友申请的 get/accept/reject；
- **消息**：`get_forwarded_messages`、`mark_message_as_read`；`get_message` 不支持临时会话；`get_history_messages` 的 `start_message_seq` 与临时会话未实现；
- **文件**：`get_private_file_download_url`、`get_group_files`、文件夹的创建/重命名/删除/移动；
- **事件**：`group_admin_change`、`group_essence_message_change`、`group_file_upload`、`friend_nudge`、`group_mute` 等 13 项；
- **消息段**：README 标注未实现的有 `face`（Core 无实体，发送直接抛异常）、`video` 发送、接收方向的 `file`/`market_face`/`light_app`/`xml`——其中接收 `file`/`light_app` 代码其实已有分支（见 4.6），`market_face`/`xml` 只有类型声明。

### 9.2 协议逆向的账号风险

- 设备信息是**伪造**的固定客户端参数（`BotAppInfo.cs:33-55`），签名委托给第三方服务 `sign.lagrangecore.org`（`BotSignProvider.cs:34`）——服务不可用或策略变化时登录直接失败。
- 白名单命令约 500 条（`BotSignProvider.cs` 内置列表），未列入的命令拿不到签名，只能报错。
- 与注入路线一样，账号可能触发风控/封禁；不同点是**没有官方客户端做“掩护”**，所有特征都来自本实现。

### 9.3 维护状态

- README 置顶 IMPORTANT：本项目已迁到 `LagrangeDev/Lagrange.Core` 更新（`README.md:9-10`）。本仓库的 `main` 是 V2 开发线，历史上已经发生过一次“功能整套移除”（OneBot 适配器），**不能假设 API 稳定性**。
- Milky 仍在快速演进：版本 `1.2`（`Constants.cs:26`），API 命名与字段在 README/代码间已出现不同步（见 4.6）。
- 依赖 .NET 10（Milky）而 Core 库面向 net8/net9，升级链耦合度较高。

### 9.4 与 OneBot 生态的兼容性

- **Milky ≠ OneBot**：动作名、事件结构、消息段字段都不同，NoneBot 等需要专用 adapter；现有 OneBot 插件不能直接迁移。
- 历史 OneBot 适配器只覆盖 8 个动作 + 2 类事件，**即使从 git 历史恢复也不具备生产可用性**：没有 notice/request、没有群管理、没有 `raw_message`、`at` 不能发。
- 若目标是“跑现有 OneBot 生态”，Lagrange 这条线当前不是合适选择；若目标是“纯协议、可无头、可控”，它是最干净的样本。

### 9.5 其他工程约束

- HTTP API 只接受 POST，且没有内置 TLS/反向代理/限流；
- WS 事件按连接逐条发送，无背压丢弃策略，慢消费者会拖慢广播；
- 消息缓存 LRU 1000 条，回复/撤回超出窗口即失败；
- SSR/集群部署不友好：keystore、SQLite（历史实现）、消息缓存都是单机状态。

---

## 10. 源码索引与事实清单

### 10.1 源码索引（现行 HEAD `7011cdf`）

| 主题 | 路径 | 关键行 |
| --- | --- | --- |
| 项目定位/迁移提示 | `README.md` | `:9-10` |
| 协议核心上下文 | `Lagrange.Core/BotContext.cs` | `:11-26`、`:31-35` |
| 登录/登出扩展 | `Lagrange.Core/Common/Interface/BotExt.cs` | `:8-15` |
| 收发 API 全表 | `Lagrange.Core/Common/Interface/MessageExt.cs` | `:8-63` |
| 服务注册与分发 | `Lagrange.Core/Internal/Context/ServiceContext.cs` | `:28-59`、`:61-77` |
| 事件总线 | `Lagrange.Core/Events/EventInvoker.cs`、`Internal/Context/EventContext.cs` | `:57-82`、`:55-79` |
| 包收发与配对 | `Lagrange.Core/Internal/Context/PacketContext.cs`、`SocketContext.cs` | `:38-123`、`:14-33` |
| 帧编解码 | `Lagrange.Core/Internal/Packets/Struct/{ServicePacker,SsoPacker}.cs` | `ServicePacker:13-88`、`SsoPacker:43-68` |
| 推送路由 | `Lagrange.Core/Internal/Logic/PushLogic.cs` | `:11-48`、`:50-75`、`:78-89` |
| 消息打包/解析 | `Lagrange.Core/Message/MessagePacker.cs` | `:37-68`、`:70-118`、`:120-160` |
| 消息实体 | `Lagrange.Core/Message/Entities/*.cs` | `IMessageEntity.cs:5-16`、`ImageEntity.cs:32-72` |
| 发送逻辑 | `Lagrange.Core/Internal/Logic/MessagingLogic.cs` | `:43-57`、`:59-72`、`:95-110` |
| 协议参数（Linux） | `Lagrange.Core/Common/BotAppInfo.cs` | `:33-55` |
| 签名服务 | `Lagrange.Core/Common/BotSignProvider.cs` | `:24-34`、`:575-596` |
| Milky 启动/装配 | `Lagrange.Milky/Program.cs`、`Extension/HostApplicationBuilderExtension.cs` | `:10-27`、`:33-151` |
| Milky HTTP API | `Lagrange.Milky/Api/MilkyHttpApiService.cs` | `:106-250` |
| Milky API 注册生成器 | `Lagrange.Milky.Implementation.Api.Generator/MilkyApiHandlerGenerator.cs` | `:120-133` |
| Milky 事件分发 | `Lagrange.Milky/Event/EventService.cs` | `:29-36`、`:41-103` |
| Milky WS / WebHook | `Event/MilkyWebSocketEventService.cs`、`Event/MilkyWebHookEventService.cs` | `:18-31`、`:167-220`；`:10-43` |
| Milky 转换层 | `Utility/EntityConvert.{Message,Segment,Event}.cs` | `Message:10-44`、`Segment:46-161`、`Event:9-82` |
| Milky 配置 | `Resources/appsettings.jsonc`、`Configuration/*.cs` | `:19-75` |
| 历史 OneBot（项目根） | `git show 1f46bc9:Lagrange.OneBot/`（80 文件） | 见第 5 节 |
| 历史 OneBot 动作路由 | `git show 1f46bc9:Lagrange.OneBot/Operation/OperationService.cs` | `:18-42`、`:46-78` |
| 历史 OneBot 转换 | `git show 1f46bc9:Lagrange.OneBot/Message/MessageService.cs` | `:85-129`、`:131-173` |
| 历史 OneBot message_id | `git show 1f46bc9:Lagrange.OneBot/Database/StorageService.cs` | `:103` |
| 历史 OneBot 网络 | `git show 1f46bc9:Lagrange.OneBot/Network/Service/*.cs` | `HttpService:34-112`、`ReverseWSService:93-104` |

### 10.2 事实清单（≤60 行）

1. LagrangeV2 是纯 C# 重实现 NTQQ 协议的独立进程，不依赖 QQ 客户端；事件来自服务器 push 包，而非客户端内部回调。
2. 当前 `main`（HEAD `7011cdf`，2026-07-24，684 提交）只保留 `Lagrange.Milky`，`Lagrange.OneBot/` 已不存在。
3. OneBot v11 适配器生命周期：2025-04-09 `e5abb38` 出现 → 2025-05-14 `1f46bc9` 最后功能提交 → 同日 `860bca1 [OneBot] Depreciate OneBot` 删除 80 个文件 → 2025-05-16 `32451b5 [Core] No More OneBot` 把 `InternalsVisibleTo` 切到 Milky。
4. Milky 初始化于 2025-05-13（`e804309`），比 OneBot 被删早一天；迁移是“替代品就绪后切换”。
5. 现行 Milky 实现 29 个 API handler，声明协议版本 `1.2`（`Constants.cs:26`），服务名 `Lagrange.Milky`（`:19`）。
6. Milky README Feature List：`[x]`=54、`[ ]`=67（含嵌套项）。
7. Milky 事件服务注册 8 个 Core 事件，对外产出 7 类 `event_type`（`EventService.cs:29-36`、`EntityConvert.Event.cs`）。
8. Core 共 20 个事件类型（`Lagrange.Core/Events/EventArgs/`）。
9. Core 共 9 个具体消息实体（另有接口 `IMessageEntity`、基类 `RichMediaEntityBase`），**没有 FaceEntity**（`Lagrange.Core/Message/Entities/`）。
10. 历史 OneBot 只实现 8 个动作：`send_private_msg`、`send_group_msg`、`send_msg`、`upload_private_file`、`can_send_image`、`can_send_record`、`fetch_qrcode_info`、`close_qrcode`。
11. 历史 OneBot **没有** notice / request 事件，只有 `message` 与 `meta_event`（`MessageService.cs:45-50`）。
12. 历史 OneBot 只有 5 种消息段（text/at/image/record/video），`at` 不能发送（`AtSegmentFactory.cs:14`），`video` 不能接收（无 `[SegmentSubscriber]`）。
13. 历史 OneBot `raw_message` 永远为空串（`MessageService.cs:85-129` group 分支传 `""`）。
14. 历史 OneBot 的 `message_id` = `((ushort)seq << 16) | (ushort)msgId`（`StorageService.cs:103`），32 位合成值，依赖 SQLite 反查。
15. Milky 不用 `message_id`，直接用 `message_seq`；群消息取 `BotMessage.Sequence`，好友消息取本地 `ClientSequence`（`EntityConvert.Message.cs:18-25`）。
16. Milky `peer_id`：群消息=群号，好友/临时=对方 uin；`message_scene` 区分 friend/group/temp。
17. Milky `reply` 段必须命中消息缓存（LRU 1000），否则抛 `message not found`（`EntityConvert.Segment.cs:133-148`）。
18. Milky HTTP API 只有 `POST /{Prefix}api/{name}`，鉴权仅 `Authorization: Bearer`；WS 事件路径 `{Prefix}event`，token 支持 header 或 `?access_token=`。
19. Milky 协议硬编码 `Protocols.Linux`（`HostApplicationBuilderExtension.cs:50`），因为默认签名服务只支持 Linux 客户端参数。
20. 默认签名服务地址 `https://sign.lagrangecore.org`（`BotSignProvider.cs:34`），内置约 500 条白名单命令。
21. Linux 客户端参数：`Qua=V1_LNX_NQ_3.2.26_46494_GW_B`、`SsoVersion=19`、`AppId=1600001615`、`AppClientVersion=46494`（`BotAppInfo.cs:33-55`）。
22. 分帧：4 字节大端长度前缀（`SocketContext.cs:14`、`:31`）；SSO 帧由 `ServicePacker`（TEA）+ `SsoPacker` 两层组成。
23. `PacketContext` 用 `ConcurrentDictionary<int, SsoPacketValueTaskSource>` 按 seq 配对请求与响应（`PacketContext.cs:38-123`）。
24. 推送路由：`MsgPush` → `PushLogic` 按 `(MsgType, SubType)` 匹配 processor → 类型化事件；`GroupMessage=82`/`PrivateMessage=166`/`TempMessage=141`（`PushLogic.cs:78-89`）。
25. 群通知的 `MsgType`：33=成员增加、34=成员减少、84=入群通知、525=群邀请、528=好友事件（35=申请、138/139=撤回）、732=群事件（16=表情回应、17=撤回、20=戳一戳）。
26. `Lagrange.Codec` 是**媒体**编解码（Silk/视频首帧），不是 TLV 包编解码；TLV/SSO 在 `Lagrange.Core/Internal/Packets/Struct/`。
27. `Lagrange.Proto` 是 code-first protobuf 序列化器（source generator，AOT 友好，版本 `1.0.9`）。
28. 目标框架：Core `net8.0;net9.0`，Milky/Codec/NativeAPI `net10.0`；Core NuGet 版本 `2.0.14-beta`。
29. 许可：仓库根无 LICENSE；`Lagrange.Proto` 声明 `GPL-3.0-or-later`。
30. 部署形态：独立进程 / Alpine AOT Docker / NuGet 库 / NativeAPI C ABI / 73 行 Runner 样本。
31. 接入配置：`Core.Signer.Url`、`Core.Login.{Uin,Password,DeviceName}`、`Milky.{Host,Port,Prefix,AccessToken,EnabledWebSocket,WebHook,Message}`。
32. 风险：签名服务单点、设备信息伪造、协议逆向风控、README 明示的仓库迁移、Milky 未实现项较多、与 OneBot 生态不兼容。

### 10.3 存疑与未能核实

- `Milky README` 与代码存在不同步：`group_member_increase` 代码已推送但 README 未勾选；`group_invitation` 有实体类但无推送路径。本文以代码为准并标注。
- 历史 OneBot 的 `Implementations` 配置项是否需要显式 `Enabled=true`（示例配置未给该字段），未实际运行验证。
- `MessageOption.IgnoreSelf` 在历史实现中定义了但未见使用；`raw_message` 为空串是代码事实，是否另有填充路径未再深挖。
- 仓库根无 LICENSE 文件，Core 主库的具体许可需以上游发布页为准（本地副本只对 `Lagrange.Proto` 有明示）。
