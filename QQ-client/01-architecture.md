# 01 · 总体架构与三条实现路线

> 目标：先建立一个正确的整体模型——QQ 客户端内部有哪些“可切入面”，三类工具各自切在哪一层，数据如何从 QQ 流到应用、再从应用流回 QQ。

---

## 1. 为什么需要“桥接”

QQ 官方没有面向普通开发者的机器人开放接口（QQ 机器人开放平台面向企业/认证主体，且能力、审核、场景均受限）。而机器人应用生态（NoneBot、AstrBot、Koishi、自研服务……）事实上的通用接口是 **OneBot v11**：

- 应用只认 OneBot：`send_group_msg`、`message` 事件、`message_id`、CQ 码/消息段；
- OneBot 不规定怎么连 QQ：它只规定“应用 ↔ 实现”的 JSON over WS/HTTP。

于是中间缺了一层：**把 QQ 客户端的原生会话/事件/动作翻译成 OneBot 的实现**。本文的三个样本就是三种不同的翻译方式。

```
       ┌──────────────┐   OneBot v11（JSON）   ┌──────────────────┐   QQ 私有协议/客户端内部 API   ┌──────────────┐
       │  机器人应用   │ ◄───────────────────► │  QQ ↔ OneBot 桥接 │ ◄───────────────────────────► │ QQ 客户端/服务器 │
       │ NoneBot 等   │  WS / HTTP / SSE      │  NapCat/SnowLuma │  注入 / 协议实现               │  NTQQ        │
       └──────────────┘                       │  / Lagrange      │                               └──────────────┘
```

桥接实现要解决四个核心问题，后文各章分别展开：

| 问题 | 说明 | 对应章节 |
| --- | --- | --- |
| 数据从哪来 | 事件/消息是客户端回调、原生推送包，还是自己连服务器收？ | 01 / 02 |
| 怎么理解 | 原始 element / protobuf 包 → 类型化模型；UIN/UID/msgId 映射 | 02 |
| 怎么翻译 | 消息段 ↔ 元素、事件 ↔ 通知、动作 ↔ API 调用 | 03 / 04 / 05 |
| 怎么给应用 | WS/HTTP/SSE、鉴权、心跳、多账号、重连 | 09 |

---

## 2. QQ NT 客户端的内部结构（概念模型）

QQ NT 桌面端是 Electron 应用。理解它的分层，才能理解三类工具为什么长成现在这样：

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 渲染进程（UI，Chromium）                                                     │
│  聊天窗口、联系人列表……通过 IPC 调主进程                                     │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ Electron IPC
┌───────────────────────────────▼────────────────────────────────────────────┐
│ 主进程（Node.js 环境）                                                       │
│                                                                             │
│   QQ 自身业务 JS：会话管理、消息渲染数据、设置……                              │
│                                                                             │
│   ┌──────────────────────────────────────────────────────────────────┐      │
│   │ NodeIKernel* 服务对象（QQ 暴露给 JS 的“内核 API”）                  │      │
│   │  NodeIKernelMsgService    发送/撤回/转发/拉历史/建唯一 ID            │      │
│   │  NodeIKernelGroupService  群信息/成员/管理/禁言/退群                 │      │
│   │  NodeIKernelBuddyService  好友列表/申请/备注                         │      │
│   │  NodeIKernelProfileService / RichMediaService / LoginService ……     │      │
│   │  监听器：NodeIKernelMsgListener.onRecvMsg / onMsgInfoListUpdate …    │      │
│   └──────────────────────────────┬───────────────────────────────────┘      │
└──────────────────────────────────┼──────────────────────────────────────────┘
                                   │ N-API / C++ 绑定
┌──────────────────────────────────▼──────────────────────────────────────────┐
│ 原生层（nt_qq 动态库等）                                                      │
│  · SSO 登录与包收发（tlv、trpc 命令）                                         │
│  · 消息编解码（protobuf）                                                     │
│  · Highway 富媒体上传/下载                                                    │
│  · 本地 SQLite（nt_msg.db、login.db 等）                                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

由此得到三个可切入面，正好对应三条路线：

| 可切入面 | 能拿到什么 | 典型做法 | 代表 |
| --- | --- | --- | --- |
| **主进程 JS 服务层** | QQ 自己的 `NodeIKernel*` 对象、监听器回调、已解码的 `RawMessage`/`MessageElement` | 让代码在 QQ 主进程里执行，直接调用这些对象 | NapCatQQ |
| **原生层（包/函数）** | SSO 原始包、收发函数、native 内存中的对象 | 注入 DLL/SO，Hook 发包/收包与关键函数，自己解码 | SnowLuma |
| **网络协议层（服务器侧）** | QQ 服务器的 SSO 连接、tlv/protobuf 数据流 | 完全自己实现协议栈并登录，不装客户端 | LagrangeV2 |

> 这三层是“从高到低”的：越往上越依赖官方客户端的 JS 接口（开发简单、易失效）；越往下越接近协议（控制力强、实现成本高）。

---

## 3. 路线 A1：进程内注入，复用 QQ 的 Node 内核 API（NapCatQQ）

### 3.1 注入点

NapCat 的 `packages/napcat-shell-loader/` 是一套“启动壳”：它提供覆盖用的 `qqnt.json`，把 QQ Electron 应用的入口从官方入口改为 `./loadNapCat.js`：

```json
// packages/napcat-shell-loader/qqnt.json（节选）
{
  "name": "qq-chat",
  "version": "9.9.22-40990",
  "main": "./loadNapCat.js",
  "isPureShell": true,
  "isByteCodeShell": true
}
```

```js
// packages/napcat-shell-loader/loadNapCat.js（全文）
const path = require('path');
const { pathToFileURL } = require('url');
const mainPath = process.env.NAPCAT_MAIN_PATH || path.join(__dirname, 'napcat.mjs');
(async () => {
  await import(pathToFileURL(mainPath).href);
})();
```

同目录还带 `NapCatWinBootHook.dll`、启动脚本等：Windows 上由启动器把这份壳挂到 QQ 的启动流程里，效果是 **QQ 主进程启动时先执行 `loadNapCat.js`，进入 `napcat.mjs`，再由 `napcat-shell` 拉起 `napcat-onebot`**。

> 这意味着 NapCat 的代码和 QQ 业务 JS 跑在同一个 Node 主进程里，因此能直接拿到 QQ 的 `NodeIKernel*` 服务对象——这是它能“零协议逆向”实现大量动作的根本原因。

### 3.2 拿到 QQ 服务

`packages/napcat-core/wrapper.ts` 通过 QQ 注入的全局对象包装出大量服务：`NodeIKernelMsgService`、`NodeIKernelGroupService`、`NodeIKernelBuddyService`、`NodeIKernelProfileService`、`NodeIKernelRichMediaService`、`NodeIKernelLoginService`……`packages/napcat-core/services/NodeIKernelMsgService.ts` 即是这些内核方法的 TypeScript 声明（如 `sendMsg(msgId, peer, msgElements, map)`、`recallMsg(peer, msgIds)`、`forwardMsg(...)`）。

### 3.3 事件从监听器来

NapCat 的 OneBot 适配器在 `packages/napcat-onebot/index.ts:73`（`export class NapCatOneBot11Adapter`）里注册 QQ 的监听器，把回调转成 OneBot 事件：

```ts
// packages/napcat-onebot/index.ts:311（节选，已简化）
msgListener.onRecvMsg = async (msg) => {
  ...
  for (const m of msg) {
    m.id = MessageUnique.createUniqueMsgId({ chatType: m.chatType, peerUid: m.peerUid, guildId: '' }, m.msgId);
    await this.emitMsg(m);
  }
};
```

除了 `onRecvMsg`，还有 `onMsgInfoListUpdate`（撤回灰条、发送状态更新）、`onMsgRecall`、`onInputStatusPush`（输入状态）、`onAddSendMsg`（自己的消息发送完成）、`onKickedOffLine` 等。事件最后由 `packages/napcat-onebot/network/index.ts:22` 的 `OB11NetworkManager.emitEvent` 分发到各网络适配器。

### 3.4 特征与代价

- **优点**：不需要理解 SSO 协议；登录、风控、媒体上传下载、本地库全由 QQ 客户端完成；事件字段丰富（因为有 `RawMessage`）。
- **缺点**：QQ 客户端一更新，入口劫持方式、内核接口签名、模块加载方式都可能变；注入本身可能被安全软件/完整性校验拦截。
- **版本敏感点**：QQ 客户端版本、`NodeIKernel*` 接口、Electron 启动参数。

---

## 4. 路线 A2：原生注入 + 自解码 + 进程间管道（SnowLuma）

SnowLuma 不在 QQ 的 JS 层工作，而是把原生模块注入 QQ 进程，Hook 网络层与关键函数，再把结果通过命名管道送回自己的 Node 进程解码。核心证据：

```ts
// packages/bridge/src/injector.ts（节选）
interface NativeHookAddon {
    getRuntimeIntegrityAsync(): Promise<unknown>;
    getAllMainProcessAsync(): Promise<number[]>;
    getFileHoldersAsync(path: string): Promise<{ pid: number; name: string }[]>;
    loadModuleManualAsync(pid: number, dylibPath: string): Promise<ManualMapHandle>;
    unloadModuleManualAsync(pid: number, handle: ManualMapHandle): Promise<void>;
}
```

- 原生扩展文件名为 `snowluma-<platform>-<arch>.node`（内部加载对应 DLL/SO），Windows/Linux 走 **manual map** 手动映射注入；macOS 改用 `DYLD_INSERT_LIBRARIES`，以 `mojo.<pid>.control.sock` 作为进程发现信号（见 `injector.ts` 中 `listHookProcesses` 的注释）。
- 注入后，Hook 侧与 Node 侧通过**命名管道**通信，协议常量在 `packages/bridge/src/qq-hook-client.ts`：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `PIPE_MAGIC` | `0x31504851` | 帧魔数（"QHP1"） |
| `PIPE_VERSION` | `1` | 协议版本 |
| `HEADER_SIZE` | `40` | 帧头长度 |
| `MAX_PIPE_CMD_BYTES` | `4096` | cmd 字段上限 |
| `MAX_PIPE_MSG_BYTES` | `65536` | 消息字段上限 |
| `MAX_PIPE_BODY_BYTES` | `16 MiB` | body 上限 |
| `DEFAULT_ACK_TIMEOUT_MS` / `DEFAULT_REPLY_TIMEOUT_MS` | `5000` / `30000` | 确认/回复超时 |

管道操作码 `PipeOp`：`hello=1`、`sendRequest=2`、`sendAck=3`、`sendReply=4`、`error=5`、`recvPacket=6`、`loginState=7`、`loginIdentityHint=17`、`clientMessageReceipt=21`、`clientMessageState=22`。帧结构为 `{ seq, error, cmd, uin, body }`。

方向是双向的：

- **入站**：Hook 在 QQ 进程内截获服务器推送包 → `PipeOp.recvPacket` → SnowLuma 的 `IncomingPacketPipeline` 解码；
- **出站**：SnowLuma 发 `PipeOp.sendRequest`（带 cmd + body）→ Hook 调原生发送 → `sendAck`/`sendReply` 回传结果。

解码在 SnowLuma 自己的进程里完成，而不是在 QQ 进程里：`packages/protocol/src/msg-push/index.ts:40` 定义了消息推送命令：

```ts
export const MSG_PUSH_CMD = 'trpc.msg.olpush.OlPushService.MsgPush';
```

其余如 `SsoGetGroupMsg`、`SsoGetC2cMsg`、`SsoGetRoamMsg` 用于拉历史（见 `packages/protocol/src/msg-push/fetch-*.ts`）。解码后的类型化事件由 `IncomingPacketPipeline` 的 `CmdParser` 产出：

```ts
// packages/protocol/src/packet-pipeline.ts（节选）
export type CmdParser = (pkt: PacketInfo, identity: IdentityService) => QQEventVariant[];
```

之后交给 OneBot 层：`packages/onebot/src/event-converter/index.ts:81` 的 `CONVERTERS` 注册表把 `QQEventVariant` 转成 OneBot 事件；`packages/onebot/src/actions/index.ts:313` 的 `ACTION_REGISTRY` 编译出动作表；每个 QQ 账号对应一个 `packages/onebot/src/instance.ts:49` 的 `OneBotInstance`（负责事件流水线、心跳、网络适配器协调）。

### 4.1 特征与代价

- **优点**：不完全依赖 QQ 的 JS 服务接口，能拿到更底层的包；事件源是协议包，字段可控；有多账号、WebUI、SDK、MCP 等完整运行时。
- **缺点**：需要为每个平台维护原生注入器（DLL/SO、manual map、macOS 的 DYLD）；需要自己维护大量 protobuf 定义与包解析；QQ 协议/客户端一变就要跟着改；注入极易被杀软拦截。
- **版本敏感点**：QQ 客户端版本、原生 ABI、包结构、登录态与 UID 体系。

---

## 5. 路线 B：纯协议重实现（LagrangeV2）

Lagrange 完全不碰 QQ 客户端：它用 C# 重新实现了 NTQQ 的协议栈，自己登录、自己收发。

```
Lagrange.Core/BotContext.cs              ← 会话与事件总线入口（class BotContext : IDisposable）
Lagrange.Core/Events/EventInvoker.cs     ← RegisterEvent<TEvent>，事件注册/分发
Lagrange.Core/Message/MessagePacker.cs   ← 内部 Message 与协议 Elem/protobuf 的互转
Lagrange.Codec/                          ← TLV / 包编解码
Lagrange.Proto/                          ← protobuf 序列化与 Source Generator
Lagrange.Milky/                          ← 对外服务：Milky 协议的 API/Event/Entity
```

- 登录：二维码/密码/keystore 流程在 `Lagrange.Core/Internal/Services/Login/`，事件如 `BotQrCodeEvent`、`BotLoginEvent`、`BotOnlineEvent`（见 `Lagrange.Core/Events/EventArgs/`）。
- 消息：核心模型是 `BotMessage`（`Lagrange.Core/Message/BotMessage.cs`）+ `MessageChain`（`List<IMessageEntity>`），实体在 `Lagrange.Core/Message/Entities/`：`TextEntity`、`ImageEntity`、`RecordEntity`、`VideoEntity`、`MentionEntity`、`ReplyEntity`、`MultiMsgEntity`、`LightAppEntity`、`GroupFileEntity`。
- 事件：`BotMessageEvent`、`BotGroupMemberIncreaseEvent`、`BotGroupRecallEvent`、`BotFriendRequestEvent`…（`Lagrange.Core/Events/EventArgs/`）。
- 对外：`Lagrange.Milky` 把核心事件翻译成 Milky 事件，把 Milky API 调用翻译成 `BotContext` 操作（`Lagrange.Milky/Program.cs:8` 为入口）。

历史补充：`Lagrange.OneBot/` 曾在 2025-05 提供 OneBot v11 适配器，包含完整的 `Entity/Message/*`、`Message/Factory/*SegmentFactory.cs`、`Network/Service/*`（正向/反向 WS、HTTP、HTTP POST），后于 `860bca1 [OneBot] Depreciate OneBot`、`32451b5 [Core] No More OneBot` 等提交被移除。其结构是理解“协议实现型桥接如何做 OneBot 转换”的最佳样本，详见 `08-lagrangev2.md`。

### 5.1 特征与代价

- **优点**：不需要安装/更新 QQ 客户端；可跨平台、可容器化；行为完全可控；适合服务端长期运行。
- **缺点**：登录风控（设备验证、短信、扫码）与协议变更全部自己扛；协议覆盖度决定功能上限；富媒体、群管理、新业务（如某些小程序/卡片）支持往往滞后。
- **版本敏感点**：QQ 协议版本（协议号、tlv、加密参数），以及登录风控策略。

---

## 6. 混合与其他形态（了解即可）

| 形态 | 做法 | 说明 |
| --- | --- | --- |
| Xposed/LSPosed 注入 | Hook QQ Android 客户端方法 | 如 OpenShamrock（OneBot 实现）；仅 Android，依赖 Root/框架 |
| Electron 注入 + 自有协议 | 注入客户端 JS，但对外输出 Satori 等 | 如 Chronocat（Satori）；思路与 NapCat 接近，协议不同 |
| 客户端 + 协议混合 | 用客户端拿登录态，自己发部分包 | 工程复杂度高，少见 |
| 官方机器人平台 | QQ 开放平台官方 API | 合规但需要资质、能力受限、与个人号生态隔离 |

本文只深入前面三条路线；混合形态仅在 `10-comparison.md` 中作为选型备选项提及。

---

## 7. 通用架构：五层模型与两条数据流

把三条路线抽象掉实现细节，任何桥接都是同一个五层结构：

```
                     ┌──────────────────────────────────────────────┐
  应用侧（OneBot）    │ ⑤ 互联层 network                              │
                     │   HTTP server / WS server / WS client / SSE  │
                     │   鉴权、心跳、多适配器、重连、事件广播          │
                     └───────────────▲──────────────┬───────────────┘
                                     │ 事件 JSON     │ action JSON
                     ┌───────────────┴──────────────▼───────────────┐
                     │ ④ 协议层 protocol                             │
                     │   事件转换（原生事件 → OneBot event）          │
                     │   动作路由/校验（OneBot action → 原生调用）     │
                     │   消息段编解码、message_id 映射                │
                     └───────────────▲──────────────┬───────────────┘
                                     │ 类型化模型     │ 请求参数
                     ┌───────────────┴──────────────▼───────────────┐
                     │ ③ 会话层 session                              │
                     │   账号/登录态、Peer/群/好友、UIN↔UID、消息存储  │
                     └───────────────▲──────────────┬───────────────┘
                                     │ 原始数据       │ 原生调用
                     ┌───────────────┴──────────────▼───────────────┐
                     │ ② 解码层 decode                               │
                     │   protobuf/元素 → 类型化事件；元素 → 段        │
                     └───────────────▲──────────────┬───────────────┘
                                     │ 原始包/回调    │ 发包/服务调用
                     ┌───────────────┴──────────────▼───────────────┐
                     │ ① 接入层 transport                            │
                     │   Node 监听器 / 原生 Hook / SSO 连接            │
                     └──────────────────────────────────────────────┘
```

### 7.1 入站：一条群消息如何变成 `message` 事件

以“群里有人发了一条带图片和 @ 的消息”为例，三条路线的入站链路：

| 步骤 | NapCatQQ（A1） | SnowLuma（A2） | LagrangeV2（B） |
| --- | --- | --- | --- |
| ① 接入 | QQ `NodeIKernelMsgListener.onRecvMsg(RawMessage[])` | Hook 截获 `trpc.msg.olpush.OlPushService.MsgPush` 推送包，经命名管道 `PipeOp.recvPacket` 送达 | 自建 SSO 连接收到推送，交给协议服务解析 |
| ② 解码 | QQ 已解码为 `RawMessage`/`MessageElement`；NapCat 读取字段 | SnowLuma 用 `proto-defs`/`proton` 解析 protobuf，产出 `QQEventVariant` | `MessagePacker`/协议服务解析为 `BotMessage` + `MessageChain` |
| ③ 会话 | 用 `chatType + peerUid + msgId` 生成 OneBot 的 `message_id`（`MessageUnique`）；UIN/UID 映射 | `IdentityService` + `message-id-resolver`；消息写入 SQLite | `BotMessage.Contact/Receiver`（`BotGroupMember`/`BotFriend`/`BotStranger`）；`StorageService.CalcMessageHash` 生成 OneBot message_id |
| ④ 协议 | `emitMsg` → `OB11GroupMessage` 等事件对象 | `CONVERTERS.group_message` → OneBot 事件；`elementsToOneBotSegments` 转段 | 历史 `Lagrange.OneBot`：`MessageService.ConvertToOneBotMessage`；当前 Milky：`EventService` 转 Milky 事件 |
| ⑤ 互联 | `OB11NetworkManager.emitEvent` 广播到 WS/HTTP/SSE 适配器 | `OneBotNetworkManager` 广播；`OneBotInstance` 维护心跳与事件流水线 | `MilkyWebSocketEventService`/`MilkyWebHookEventService` 推送 |

### 7.2 出站：`send_group_msg` 如何真正发出

| 步骤 | NapCatQQ | SnowLuma | LagrangeV2（历史 OneBot / 当前 Milky） |
| --- | --- | --- | --- |
| ⑤ 接收 | HTTP/WS 适配器收到 action JSON | 同左 | Milky WS/WebHook 收到 API 请求 |
| ④ 路由/校验 | `action/router.ts` 的 ActionName 表匹配，校验参数，转 `SendGroupMsg` | `actions/index.ts` 注册表匹配，`action-kit` 校验参数 | OneBot：`Entity/Action` 反序列化 + handler；Milky：`Api/Handler` |
| ③ 会话 | 取 `MessageUnique` 反查原生 `msgId`；群成员信息 | 反查消息 ID、解析 UID、rkey 缓存 | `BotContext` 构造 `BotMessage` 的 Contact/Receiver |
| ② 组装 | 构造 `SendMessageElement[]`（文本/图片/@…） | 内部 `MessageElement` 模型 | `MessageBuilder` + `MessageChain` + 实体（`TextEntity` 等） |
| ① 发送 | `NodeIKernelMsgService.sendMsg(msgId, peer, elements, map)` | `PipeOp.sendRequest` → Hook 调原生发送 → `sendAck/sendReply` | `MessagePacker` 打包 → SSO 发包 |
| 返回 | `GeneralCallResult` → OneBot 响应 | 结果经管道回传 → OneBot 响应 | `OneBotResult`/Milky 结果 → 响应 |

> 注意：出站往往比入站更“危险”——入站出错只是事件字段不完整，出站出错可能发错人、重复发送或触发风控。因此成熟实现都会做参数校验、消息 ID 解析、发送状态跟踪（NapCat 用 `onAddSendMsg` + `onMsgInfoListUpdate` 跟踪 `SendStatusType`）。

---

## 8. 架构层面的关键设计问题

### 8.1 进程模型与多账号

| 项目 | 进程模型 |
| --- | --- |
| NapCatQQ | 每个 QQ 客户端一个进程；`napcat-shell` 支持 worker 多进程（`NAPCAT_WORKER_PROCESS`、多进程开关），并有崩溃保护（10s 窗口内最多重启 3 次） |
| SnowLuma | 独立运行时进程 + 多个 QQ 进程注入；`HookManager` 管理进程发现/管道；每个 UIN 一个 `OneBotInstance`，配置按账号隔离（`config/onebot_<uin>.json`） |
| LagrangeV2 | 独立进程，一个 `BotContext` 对应一个账号（可多实例部署） |

多账号的关键不是“能启动几个”，而是：**身份隔离**（事件/动作绑定到正确 UIN）、**消息 ID 空间隔离**（不同账号的 msgId 不能混）、**配置隔离**（端口/Token/上报目标）。

### 8.2 消息 ID 映射：OneBot 的最大隐藏复杂度

OneBot 的 `message_id` 是一个“应用可见的整数”，而 QQ 的原生 ID 是 uint64（甚至多套：`msgId`、`msgSeq`、`clientSeq`）。桥接必须维护双向映射，因为：

- `get_msg` / `delete_msg` / `get_forward_msg` / 回复引用都需要**反查**原生 ID；
- 应用可能持久化 message_id，重启后仍要能用（所以很多实现用确定性哈希，而不是自增表）。

三种做法：

| 做法 | 代表 | 特点 |
| --- | --- | --- |
| 确定性哈希 | Lagrange 历史 OneBot `StorageService.CalcMessageHash(messageId, sequence)`；SnowLuma `message-id-resolver` | 重启可复现，但可能碰撞；需要额外的消息存储兜底 |
| 唯一 ID 编码 | NapCat `MessageUnique.createUniqueMsgId(peer, msgId)` | 把会话信息编码进 int，反解快；同会话内稳定 |
| 内存/持久化表 | 多数实现都有 | 最稳，但重启/清理会失效，需配合哈希 |

> 对应用开发者：**不要把 `message_id` 当永久主键**，它只保证“在本桥接实例的合理时间窗口内可反查”。详见 `03-message-conversion.md` §7。

### 8.3 媒体与富媒体通道

QQ 的图片/语音/视频/文件不是“URL 直链”模型，而是：

1. 消息元素里带 `fileUuid`、`storeId`、`ttl`、`fileSize`、`md5/sha1` 等元数据；
2. 需要经 QQ 的富媒体服务（NapCat：`NodeIKernelRichMediaService`；SnowLuma：Highway 上传/下载，见 `packages/protocol/HIGHWAY_UPLOADS.md`；Lagrange：Highway 实现）换取下载 URL 或上传；
3. URL 通常**有时效**（`ttl` 相关），应用拿到后要尽快下载或转存。

因此“桥接给出图片 URL”永远是一个尽力而为的契约：可能过期、可能需要 rkey（SnowLuma 有 `RKeyCache`）、可能对同一图片每次不同。应用必须容错（下载失败重试 / 用 base64 上传 / 本地缓存）。详见 `03-message-conversion.md` §5。

### 8.4 版本适配策略

| 策略 | 说明 | 代表 |
| --- | --- | --- |
| 版本白名单 | 只支持特定 QQ 版本，启动时校验 | NapCat 的启动器/壳 |
| 特征探测 | 运行时探测接口是否存在、地址/签名是否匹配 | SnowLuma 的原生 addon（`getRuntimeIntegrityAsync`） |
| 协议自适 | 按协议号/字段可选解析，缺字段降级 | Lagrange 的 protobuf 可选字段 |
| 不保证 | 上游随缘 | 已停止维护的项目 |

### 8.5 安全与合规

- **网络面**：桥接的 HTTP/WS 端口是“无鉴权的 QQ 遥控器”。默认应绑定 `127.0.0.1`，必须设置 `access_token`，不要把端口暴露到公网（详见 `09-app-interop.md` §6）。
- **注入面**：DLL/SO 注入、替换客户端入口都可能被杀毒软件/游戏安全组件/QQ 自身完整性校验拦截；这是路线 A 的固有风险。
- **账号面**：高频自动发送、批量加群、异常设备登录都可能触发风控。协议实现（路线 B）尤其要注意设备指纹与登录环境。
- **条款面**：使用非官方客户端/协议实现通常违反平台条款，存在封号与法律风险；本文档只做机制说明。

---

## 9. 三条路线对比（架构视角）

| 维度 | A1 进程内注入（NapCat） | A2 原生注入 + 自解码（SnowLuma） | B 协议重实现（Lagrange） |
| --- | --- | --- | --- |
| 是否依赖官方客户端 | 是，强依赖 | 是，强依赖 | 否 |
| 代码运行位置 | QQ 主进程内 | 独立进程 + QQ 进程内 Hook 模块 | 独立进程 |
| 依赖的 QQ 内部面 | JS 服务对象/监听器 | 原生包与函数 | 服务器协议 |
| 登录态来源 | QQ 客户端登录 | QQ 客户端登录 | 自己登录 |
| 事件保真度 | 高（QQ 已解码） | 高（自己解码，字段可控） | 中高（取决于协议覆盖） |
| 功能覆盖速度 | 快（QQ 新增接口可直接用） | 中（要跟协议） | 慢（要逆向新协议） |
| 版本脆弱性 | 高（JS 接口/入口） | 高（ABI/包结构） | 中（协议/风控） |
| 部署复杂度 | 中（装 QQ + 壳） | 高（原生注入 + 平台适配） | 低（单进程/容器） |
| 典型风险 | 注入失败、接口变更 | 注入被拦截、解码失配 | 登录风控、功能缺失 |
| 适合场景 | 个人/小规模、追求功能全 | 需要底层可控、愿意维护 | 服务端长期运行、可接受功能取舍 |

---

## 10. 对应用开发者的四条结论

1. **只依赖 OneBot 标准面**：`send_*`、`get_*`、`message`/`notice`/`request`/`meta_event`。扩展动作（如 NapCat 的 qzone、SnowLuma 的 stream 系列）只在你确定部署了对应实现时使用。
2. **把连接当成会断的**：处理反向 WS 重连、心跳超时、`lifecycle` 事件；动作请求要带 `echo` 并能超时重试（详见 `09`）。
3. **对 `message_id`、媒体 URL、群成员缓存都做防御**：它们都可能失效或变化。
4. **明确你的部署形态**：客户端注入类方案需要一台“挂着 QQ 的机器”（通常是 Windows 或带图形环境的 Linux）；协议实现类方案可以进容器。这决定了你的运维成本与可用性上限。

---

## 11. 源码入口索引（本章引用）

| 主题 | 位置 |
| --- | --- |
| NapCat 启动壳覆盖配置 | `NapCatQQ/packages/napcat-shell-loader/qqnt.json` |
| NapCat 动态入口 | `NapCatQQ/packages/napcat-shell-loader/loadNapCat.js` |
| NapCat OneBot 适配器 | `NapCatQQ/packages/napcat-onebot/index.ts:73` |
| NapCat 消息接收监听 | `NapCatQQ/packages/napcat-onebot/index.ts:311` |
| NapCat 事件广播 | `NapCatQQ/packages/napcat-onebot/network/index.ts:22` |
| NapCat 动作名表 | `NapCatQQ/packages/napcat-onebot/action/router.ts:56`（`send_group_msg`/`send_msg`） |
| NapCat 内核服务声明 | `NapCatQQ/packages/napcat-core/services/NodeIKernelMsgService.ts` |
| SnowLuma 注入器 | `SnowLuma/packages/bridge/src/injector.ts` |
| SnowLuma 管道协议 | `SnowLuma/packages/bridge/src/qq-hook-client.ts`（`PIPE_MAGIC`、`PipeOp`） |
| SnowLuma 包解码入口 | `SnowLuma/packages/protocol/src/packet-pipeline.ts` |
| SnowLuma 消息推送命令 | `SnowLuma/packages/protocol/src/msg-push/index.ts:40` |
| SnowLuma 事件转换表 | `SnowLuma/packages/onebot/src/event-converter/index.ts:81` |
| SnowLuma 动作注册表 | `SnowLuma/packages/onebot/src/actions/index.ts:313` |
| SnowLuma OneBot 实例 | `SnowLuma/packages/onebot/src/instance.ts:49` |
| Lagrange 核心入口 | `LagrangeV2/Lagrange.Core/BotContext.cs:9` |
| Lagrange 事件总线 | `LagrangeV2/Lagrange.Core/Events/EventInvoker.cs:23` |
| Lagrange 消息打包 | `LagrangeV2/Lagrange.Core/Message/MessagePacker.cs:14` |
| Lagrange Milky 入口 | `LagrangeV2/Lagrange.Milky/Program.cs:8` |
| Lagrange 历史 OneBot | `LagrangeV2` 提交 `1745bf2:Lagrange.OneBot/`（见 `08-lagrangev2.md`） |
