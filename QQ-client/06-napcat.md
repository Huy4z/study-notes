# 06 · NapCatQQ 深潜：把官方 QQ 客户端改造成 OneBot v11 协议端

> **一句话定位**：NapCatQQ 不是一个"独立协议端"，而是**注入到官方 QQ NT 客户端主进程里的运行时**——它复用 QQ 自己已经建立好的登录态和 `NodeIKernel*` 接口，把客户端内部收到的消息/回调翻译成 OneBot v11 事件，把 OneBot 动作翻译回客户端 API 调用。
>
> 本章不重复 OneBot v11 规范，也不重复 01–05 章的抽象模型，只讲 **"客户端注入"这条路线落地时的工程细节**：注入链、进程模型、监听器注册点、事件/动作/消息段的真实代码路径、网络适配器与扩展机制。
>
> 适用源码：本地只读副本 `~/Projects/backup/NapCatQQ` @ `72912f29`（末次提交 2026-11-10，主题 "docs: ending"）

---

## 1. 项目定位、版本与运行环境

**结论**：NapCat 的核心资产不是协议实现，而是**"壳"**——一个被 QQ 主进程加载的 Node/Electron 运行时（`napcat-shell`）、一层对 QQ 内部 `NodeIKernel*` 服务的类型化封装（`napcat-core`），以及一个把内核回调翻译成 OneBot v11 的适配器（`napcat-onebot`）。

| 维度 | 事实 | 证据 |
| --- | --- | --- |
| 自我定位 | "Modern protocol-side framework implemented based on NTQQ" | `README.md:6` |
| 实现路线 | 客户端注入（hook Electron 主进程）而非重实现 QQ 协议 | `packages/napcat-shell-loader/qqnt.json`、`launcher-user.bat:32` |
| 许可证 | "Limited Redistribution License for NapCat"（限制再分发） | `LICENSE:1`、`README.md:77` |
| 宿主绑定 | 注入包面向 **QQ 9.9.22 build 40990**（win32 / x64） | `packages/napcat-shell-loader/qqnt.json` |
| 平台 | 启动器/注入器为 Windows（注册表定位 QQ.exe、`NapCatWinBootHook.dll`）；命名管道在非 win32 直接降级 | `launcher-user.bat:11-24`、`packages/napcat-shell/pipe.ts:14-17` |
| Node 要求 | 各包 `engines.node >= 18`；但实际运行时是 **QQ 自带的 Electron 主进程**，Node 版本由 QQ 决定 | 各 `packages/*/package.json` |
| 版本号 | 工作区 version 均为占位 `0.0.1`（`private: true`）；对外版本由构建期 `VITE_NAPCAT_VERSION` 注入，源码回退 `1.0.0-dev`；HTTP 根路径回显 `NapCat4 Is Running` | `package.json`、`packages/napcat-common/src/version.ts:2`、`packages/napcat-onebot/network/http-server.ts:260-263` |
| 依赖形态 | pnpm workspace（`packages/*`，25 个包），express 5 + ws 8 + typebox + json5 | 根 `package.json`、`pnpm-workspace.yaml` |
| 维护状态 | README 有 `## Ending` 声明："不再提供除版本更新以外内容，直到失效，如果追求稳定性更推荐官方 Bot" | `README.md:74` |

> **版本号存疑点**：仓库内没有任何一处硬编码"v4.x.y"发布号（`version.ts` 回退值 `1.0.0-dev`、根 `package.json` 为 `0.0.1`）。真实发布版本只能由 CI 构建变量注入，本仓库副本无法核实具体数字；唯一线索是 HTTP 根路径的 `NapCat4` 字样。

包的分层关系（这决定了后文所有代码路径的归属）：

| 层 | 包 | 职责 |
| --- | --- | --- |
| 注入/启动 | `napcat-shell-loader` | 覆盖 QQ 主入口、加载 DLL、拉起 QQ、注入后 `import` shell 入口 |
| 进程壳 | `napcat-shell` | 读配置、登录、初始化 wrapper/session、master/worker 崩溃守护、命名管道 |
| 内核封装 | `napcat-core` | `NodeIKernel*` 服务/监听器封装、`RawMessage`/`ElementType` 类型、各业务 API（msg/group/file…） |
| 协议适配 | `napcat-onebot` | OneBot v11：事件类、动作路由、路由到 core API、5 类网络适配器 |
| 协议适配（第二套） | `napcat-protocol` | NapCat 私有协议（非 OneBot v11 语义），默认关闭 |
| 管理面 | `napcat-webui-backend` / `-frontend` | WebUI、二维码登录、配置编辑、动作调试、插件商店 |
| 公共 | `napcat-common` / `napcat-types` / `napcat-schema` | 日志、版本、`MessageUnique`、类型与 schema |

---

## 2. 总体架构

**结论**：一条消息的生命周期跨越 **4 个进程内层次**（QQ 主进程 → 注入的 Shell → Core → OneBot Adapter）和 **1 个外部网络层**；NapCat 自己再把 Shell 拆成 master/worker 两个进程，用 IPC + 命名管道做守护与日志。

### 2.1 全景流程

```mermaid
flowchart LR
  subgraph QQ["QQ NT 客户端（Electron 主进程）"]
    Q1["渲染进程/UI"] --> Q2["主进程 Node 环境"]
  end
  Q2 -->|"qqnt.json 覆写 main"| L["napcat-shell-loader/loadNapCat.js"]
  L -->|"import napcat.mjs"| M["Shell master（napcat.ts）"]
  M -->|"fork + stdio ipc"| W["Shell worker"]
  W --> C["NapCatCore（napcat-core）"]
  C -->|"NodeIKernelMsg/Buddy/Group/ProfileListener 回调"| A["NapCatOneBot11Adapter"]
  A --> E["OB11 事件对象"]
  A --> R["Action 路由（206 个动作名）"]
  E --> N["OB11NetworkManager"]
  R --> N
  N --> T1["WS Server"]
  N --> T2["WS Client"]
  N --> T3["HTTP Server / SSE"]
  N --> T4["HTTP POST 上报"]
  N --> T5["插件适配器"]
  T1 & T2 & T3 & T4 & T5 --> APP["应用（NoneBot/AstrBot/自研）"]
  R -->|"core.apis.*"| C
```

### 2.2 注入链：三步把 QQ 的入口换掉

| 步骤 | 做了什么 | 证据 |
| --- | --- | --- |
| ① 覆写包描述 | 用 `qqnt.json` 冒充 QQ 的 package 描述，把 `main` 指向 `./loadNapCat.js`，并固定版本 `9.9.22-40990`、`isPureShell/isByteCodeShell` | `packages/napcat-shell-loader/qqnt.json` |
| ② 拉起并注入 | 启动器从注册表 `...\Uninstall\QQ` 的 `UninstallString` 反推 `QQ.exe` 路径，设置 `NAPCAT_PATCH_PACKAGE / NAPCAT_LOAD_PATH / NAPCAT_INJECT_PATH / NAPCAT_LAUNCHER_PATH / NAPCAT_MAIN_PATH` 五个环境变量，再执行 `NapCatWinBootMain.exe "<QQPath>" "NapCatWinBootHook.dll"` | `launcher-user.bat:5-9`、`:11-24`、`:32` |
| ③ 加载壳入口 | DLL 注入成功后，QQ 主进程按覆写后的 `main` 执行 `loadNapCat.js`：读 `NAPCAT_MAIN_PATH`（默认同目录 `napcat.mjs`）并 `await import()` | `packages/napcat-shell-loader/loadNapCat.js:1-6` |

`loadNapCat.js` 全文 6 行，是整条注入链唯一的"胶水"：

```js
// packages/napcat-shell-loader/loadNapCat.js:1-6
const path = require('path');
const { pathToFileURL } = require('url');
const mainPath = process.env.NAPCAT_MAIN_PATH || path.join(__dirname, 'napcat.mjs');
await import(pathToFileURL(mainPath).href);
```

### 2.3 Shell 的 master/worker 进程模型（崩溃保护的核心）

`packages/napcat-shell/napcat.ts`（448 行）把运行模式做成三档，由环境变量决定：

| 开关 | 含义 | 证据 |
| --- | --- | --- |
| `NAPCAT_WORKER_PROCESS=1` | 当前进程是 worker（真正跑 Core 的那个） | `napcat.ts:37-41` |
| `NAPCAT_DISABLE_MULTI_PROCESS` / `NAPCAT_DISABLE_MULTIPROCESSING=1` | 关闭多进程，单进程直跑 | `napcat.ts:37-41`、`:424-442` |
| `NAPCAT_DISABLE_PIPE=1` | 关闭命名管道日志 | `napcat.ts:37-41` |

master 只做三件事：**拉起 worker、转发日志、崩溃时决定"重启"还是"放弃"**：

- 崩溃窗口策略：`CRASH_TIME_WINDOW = 10000`、`MAX_CRASHES_IN_WINDOW = 3`。10 秒内崩 3 次 → master `process.exit(1)`（不再无脑重启）；否则 `startWorker(true)` 重新拉起（`napcat.ts:64-65`、`:284-311`）。
- 重启协议：master 向 worker `postMessage('restart-prepare')` → 等 exit 最多 5s → 发 `shutdown` 再等 2s → `kill()` → `isProcessAlive` 二次确认 → Windows 回退 `taskkill /F /PID` → 等 3s → 重新 fork（`napcat.ts:154-212`、`:98-113`）。
- 首次启动传 `-q/--qq` 快速登录参数；worker 通过 IPC 上报 `{type:'login-success'}` 后，master 切换崩溃重试策略（`napcat.ts:228-240`、`:268-281`）。
- 日志通道：worker 的 `process.stdout.write` 在 Windows 上被替换为写命名管道 `\\.\pipe\NapCat_<pid>`，带 64KB 水位与背压处理；失败/关闭时回退原 stdout（`packages/napcat-shell/pipe.ts:14-20`、`:28-94`）。

> 为什么需要 worker？因为注入进 QQ 主进程的代码一旦抛未捕获异常，整个 QQ 会崩。把 Core 放进子进程，master 才能在"客户端还活着"的前提下重启机器人逻辑；而登录态、wrapper、session 由 worker 重新 attach（`NodeIQQNTWrapperSession.getNTWrapperSession('nt_1')`，失败回退 `create()`，见 `packages/napcat-shell/base.ts:687-702`）。

### 2.4 启动主线与适配器装配

`NCoreInitShell()`（`base.ts:625-782`）是 shell 的唯一入口，顺序可概括为：

1. 全局异常钩子、待应用更新、预初始化 `QQBasicInfoWrapper`/`NativePacketHandler`/`Napi2NativeLoader`、FFmpeg（`:632-641`）。
2. 连命名管道（非 worker 且未禁用）、加载 QQ wrapper、读 `napcat.config`（`:643-649`）。
3. **登录前**挂 `OidbSvcTrpcTcp.0xcde_2` 包解析，取 `dbPassphrase` 供数据库辅助能力（`:651-668`）。
4. 原生 bypass 开关 `enableAllBypasses()`（可被 `NAPCAT_DISABLE_BYPASS` 关闭）（`:673-679`）、初始化 WebUI（`:686`）。
5. 拿 wrapper/session，初始化 engine、login service、proxy/session 配置（`:687-712`）。
6. `handleLogin()`：二维码登录 + 快速登录 + 断线重连取码，成功后 resolve `SelfInfo`（`:110-222`）。
7. `new NapCatShell(context).InitNapCat()`：`core.initCore()` → 注册适配器 → `NapCatAdapterManager.initAdapters()`（`:812-876`）。

适配器装配由 `packages/napcat-adapter/index.ts` 统一管理：

```ts
// packages/napcat-adapter/index.ts:7-15
export type ProtocolAdapterType = 'onebot11' | 'napcat-protocol';
export interface IProtocolAdapter {
  name: string;
  enabled: boolean;
  init(): Promise<void>;
  close(): Promise<void>;
}
```

`initAdapters()` 先建 OneBot11（默认启用，`init()` → `adapter.InitOneBot()`），再建 NapCat Protocol（默认关闭，需配置 enable）（`napcat-adapter/index.ts:89-120`）。OneBot 的网络全部由 `NapCatOneBot11Adapter` 内部的 `OB11NetworkManager` 持有，关闭时 `closeAllAdapters()`（`:18-41`）。

### 2.5 WebUI：管理面也复用同一个进程

- WebUI 默认端口 `6099`，端口冲突时 `tryUsePort` 回退（`packages/napcat-webui-backend/index.ts:49`、`:73-91`）。
- 登录成功后，WebUI 的初始 token 会**以私聊消息发给自己**（`pendingTokenToSend` → `napcat-onebot/index.ts:129-155`），这是"注入式"架构特有的引导方式：没有独立进程可读控制台。
- WebUI 的 `DebugAdapter` 直接把任意动作名映射到已注册 handler：`actions.get(actionName)` 缺失抛 `不支持的 API: xxx`，否则 `action.handle(params, this.name, this.config)`（`packages/napcat-webui-backend/src/api/Debug.ts:148-157`），并有一组接口遍历 `ActionName` 导出 schema/示例（`:36-47`，跳过 `Unknown`）。这等价于"用 WebUI 当 OneBot 客户端"。

---

## 3. 原生会话是如何被"感知"的

**结论**：NapCat 不解析任何 QQ 网络包。它注册 QQ 客户端内部已有的 listener，拿到 QQ 已经解析好的 `RawMessage`/通知对象；因此**事件的质量与时效完全取决于 QQ 客户端自身**，NapCat 只负责筛选与翻译。

### 3.1 监听器注册点

`packages/napcat-core/listeners/` 提供 14 个 `NodeIKernel*Listener` 包装（Msg/Buddy/Group/Profile/Login/FileAssistant/RecentContact/Robot/Search/Session/StorageClean/Ticket/O3Misc）。OneBot 事件实际只订阅其中 4 类 + 登录 1 类：

| Listener | 注册位置 | 触发回调 | 映射到的 OneBot 事件 |
| --- | --- | --- | --- |
| `NodeIKernelMsgListener` | `napcat-core/index.ts:275`、`napcat-onebot/index.ts:432` | `onRecvMsg`、`onRecvSysMsg`、`onInputStatusPush`、`onAddSendMsg`、`onMsgInfoListUpdate`、`onMsgRecall`、`onRecvOnlineFileMsg`、`onKickedOffLine` | `message` / `message_sent`、`notice.notify.input_status`、各类 notice、`meta_event` 下线 |
| `NodeIKernelBuddyListener` | `napcat-onebot/index.ts:461-463` | `onBuddyReqChange` | `request.friend` |
| `NodeIKernelGroupListener` | `napcat-onebot/index.ts:554-556` | `onGroupNotifiesUpdated` | `request.group` |
| `NodeIKernelProfileListener` | `napcat-core/index.ts:299-301` | `onSelfStatusChanged`（status 20 = 静默离线） | `meta_event`/离线恢复链路 |
| `NodeIKernelLoginListener` | `napcat-shell/base.ts:124` | 二维码、登录成功、断线 | 不产生 OneBot 事件，只驱动 WebUI 与 `SelfInfo` |

注意：core 层自己也注册了一份 Msg/Profile listener（`napcat-core/index.ts:254-302`），但只做日志与 `KickedOffLine`/`SelfOffline` 内部事件；**OneBot 事件的组装在 `napcat-onebot/index.ts` 的 `initMsgListener/initBuddyListener/initGroupListener` 中完成**（`napcat-onebot/index.ts:286-557`）。两处都通过 `proxiedListenerOf(listener, logger)` 包一层：QQ 的回调是同步调用，任何异常都不能冒泡回 QQ 主进程。

### 3.2 为什么是"客户端侧"而不是"协议侧"

| 维度 | 客户端注入（NapCat） | 协议重实现（Lagrange 类） |
| --- | --- | --- |
| 登录 | 完全交给 QQ 客户端（扫码/快速登录），NapCat 只是观察登录服务 | 自己实现 SSO/登录协议 |
| 消息来源 | QQ 已解析好的 `RawMessage.elements` | 自己解包、解密、反序列化 |
| 媒体/文件 | 直接复用 QQ 的下载、图片 URL、`rkey` 等能力 | 需自建 HighWay/媒体上传下载 |
| 能力上限 | 受 QQ 客户端具备的能力约束（但也因此"看起来像真客户端"） | 只受协议理解程度约束 |
| 稳定性 | 强绑定客户端版本；注入失败即全盘不可用 | 强绑定协议变更 |
| 部署 | 一台机器一个 QQ 客户端 + 一个账号进程 | 可无客户端、多账号、容器化 |

这也是 NapCat 大量扩展动作（`get_rkey`、`nc_get_packet_status`、`get_clientkey`、群相册、QQ 空间）存在的原因：**QQ 客户端内部本来就有这些接口**，包一层就能暴露给应用（见 `packages/napcat-onebot/action/extends/`，85 个扩展动作声明）。

### 3.3 消息接收主链路（`onRecvMsg`）

```mermaid
sequenceDiagram
  participant QQ as QQ 客户端
  participant L as NodeIKernelMsgListener
  participant A as NapCatOneBot11Adapter
  participant U as MessageUnique
  participant M as OB11NetworkManager
  QQ->>L: onRecvMsg(RawMessage[])
  L->>A: 回调（已包 proxiedListenerOf）
  A->>A: hasActiveAdapters()? 无则直接 return
  A->>A: 过滤 msgTime 早于 bootTime（启动前历史）
  A->>U: createUniqueMsgId(peer, msgId) → shortId
  A->>A: parseMessageV2：补 senderUin/peerUin、分派群/私聊/临时会话
  A->>A: parseMessageSegments：elements → OneBot 段
  A->>M: emitEventByNames（按适配器名 → 事件）
  M->>M: 逐适配器检查 isActive / reportSelfMessage / messagePostFormat
```

关键细节（`napcat-onebot/index.ts:311-332`）：

- **没有活跃适配器就丢弃**：`if (!networkManager.hasActiveAdapters()) return;`——事件不是先缓存再补发，没连上就没了。
- **启动前的历史消息不上报**：`bootTime > parseInt(m.msgTime)` 直接跳过（`:316-319`），避免登录瞬间刷出历史记录。
- **shortId 注入**：`m.id = MessageUnique.createUniqueMsgId({chatType, peerUid, guildId: ''}, m.msgId)`（`:320-327`），后续所有事件/动作都用这个 32 位有符号整数当 `message_id`。
- **自己发送的消息**走 `onAddSendMsg`：`SENDING` 状态时注册一次性监听等待 `onMsgInfoListUpdate`，最多等 10 分钟，成功后补发 `message_sent`（`:365-394`）。

### 3.4 与本地数据库（`nt_msg.db`）的关系

**明确结论：主链路不读本地库。** 消息与事件全部来自 listener 回调；数据库只是可选"辅助能力"：

- `packages/napcat-core/apis/database.ts` 提供 `NTQQDatabaseApi`（`:19`）、`isSqliteAvailable()`（`:29`）、`decryptAndOpen/readSingleDatabase/scanAllDatabases/decryptDatabaseFile`（`:84-201`），注释里的示例库名是 `'nt_msg.db'`（`:72`）。
- 打开库需要 SQLCipher passphrase：`base.ts` 在登录前通过 `OidbSvcTrpcTcp.0xcde_2` 响应取 `body.inner.value`（`base.ts:651-668`）。
- `NapCatShell.InitNapCat()` 里那段"读 `nt_msg.db` 拿历史消息"的示例代码**整段被注释掉**（`base.ts:815-829`）。说明这条路径存在但不在生产主链路。

### 3.5 去重与还原

| 场景 | 机制 | 证据 |
| --- | --- | --- |
| 撤回事件重复（灰条 + recall 回调双通道） | `recallEventCache` 按 `chatType/peerUid/msgId` 记录，`processingRecallEvents` 做在途合并；LRU 上限 `RECALL_EVENT_DEDUP_MAX_SIZE = 1000` | `napcat-onebot/index.ts:69-70`、`:705-760` |
| 撤回回调回来的时间戳异常 | `isCurrentRecallUpdate` 同时接受秒/毫秒级 `recallTime`，并允许 `bootTime - 30s` 的时钟偏差 | `napcat-onebot/index.ts:678-685`、`RECALL_UPDATE_CLOCK_SKEW_SECONDS = 30` |
| 历史消息/重放 | `bootTime` 过滤 | `napcat-onebot/index.ts:316-319` |
| 自己消息重复上报 | 群/私聊分支分别走 `handleMsg`，`reportSelfMessage` 配置决定是否上报 | `napcat-onebot/index.ts:589` |
| id 不稳 | 全部经 `MessageUnique` 转确定性 shortId | 见第 7 节 |

---

## 4. 事件转换：从 listener 回调到 OB11 事件对象

**结论**：事件是**普通 TS 类**（不是 protobuf、不是 schema 驱动），继承 4 个一级基类，构造时把 `core.selfInfo.uin` 塞进 `self_id`；消息事件不是类，而是 `OB11Message` 对象（`post_type` 由是否自己发出决定）。

### 4.1 事件基类与事件总数

```ts
// packages/napcat-onebot/event/OneBotEvent.ts:3-19（节选）
export enum EventType { META='meta_event', REQUEST='request', NOTICE='notice', MESSAGE='message', MESSAGE_SENT='message_sent' }
export abstract class OneBotEvent {
  time = Math.floor(Date.now() / 1000);
  self_id: number;
  abstract post_type: EventType;
  constructor (core: NapCatCore) { this.self_id = parseInt(core.selfInfo.uin); }
}
```

| 一级基类 | 文件 | 追加字段 |
| --- | --- | --- |
| `OB11BaseMessageEvent` | `event/message/OB11BaseMessageEvent.ts:3-5` | `post_type = MESSAGE` |
| `OB11BaseMetaEvent` | `event/meta/OB11BaseMetaEvent.ts:3-6` | `post_type = META` + `abstract meta_event_type` |
| `OB11BaseNoticeEvent` | `event/notice/OB11BaseNoticeEvent.ts:3-6` | `post_type = NOTICE` + `abstract notice_type`（群通知再抽一层 `OB11GroupNoticeEvent`，带 `group_id/user_id`，`event/notice/OB11GroupNoticeEvent.ts:4-13`） |
| `OB11BaseRequestEvent` | `event/request/OB11BaseRequestEvent.ts:3-6` | `post_type = REQUEST` + `abstract request_type` |

**事件面统计口径**（`grep -rn 'export class' packages/napcat-onebot/event | wc -l`）：

| 类别 | 数量 | 明细 |
| --- | --- | --- |
| `meta_event` | 2 | `OB11HeartbeatEvent`、`OB11LifeCycleEvent` |
| `notice` | 21 | 群通知 12 + 好友/戳一戳/点赞/输入状态/在线文件等 9（含 NapCat 扩展） |
| `request` | 2 | `OB11FriendRequest`、`OB11GroupRequest` |
| `message` / `message_sent` | 1 类事件体裁 | 无独立类，`OB11Message` 对象由 `initializeMessage` 决定 `post_type` |
| 合计导出事件类 | **25** | 另有 3 个抽象基类（`OB11PokeEvent` 为未导出的中间类） |

### 4.2 消息事件字段从哪来

`api/msg.ts:1140-1162` 的 `initializeMessage()` 是唯一构造点：

| 字段 | 来源 | 说明 |
| --- | --- | --- |
| `self_id` | `parseInt(core.selfInfo.uin)` | 机器人账号 |
| `user_id` | `parseInt(msg.senderUin)` | 发送者（`parseMessageV2` 已通过 `getUinByUidV2` 把 uid 补成 uin，`:1095-1138`） |
| `time` | `parseInt(msg.msgTime)`，空则 `Date.now()` | QQ 服务端时间戳 |
| `message_id` / `message_seq` / `real_id` | 都是 `msg.id`（= `MessageUnique` shortId） | 见第 7 节 |
| `real_seq` | `msg.msgSeq` | QQ 原生序号 |
| `message_type` | `chatType === KCHATTYPEGROUP ? 'group' : 'private'` | `ChatType` 定义见 `napcat-core/types/msg.ts:201-215` |
| `sub_type` | 群 `normal` / 私聊 `friend` / 临时会话 `group` | `:1164-1205` |
| `post_type` | `selfInfo.uin === msg.senderUin ? MESSAGE_SENT : MESSAGE` | 自己的消息 |
| `target_id` | 非群消息或自发消息时补 `parseInt(message.peerUin)` | `napcat-onebot/index.ts:577-581` |
| `raw_message` | `validSegments.map(encodeCQCode).join('').trim()` | `api/msg.ts:1134` |

### 4.3 notice / request：NapCat 与 OneBot 的差异面

标准 OneBot v11 的 notice 只有群文件、群管理、群成员增减、撤回、戳一戳等；NapCat 通过**新增 notice_type/sub_type 与字段**扩展：

| 事件类 | `notice_type` / `sub_type` | 扩展点 | 证据 |
| --- | --- | --- | --- |
| `OB11GroupUploadNoticeEvent` | `group_upload` | 群文件上传 | `event/notice/OB11GroupUploadNoticeEvent.ts` |
| `OB11GroupAdminNoticeEvent` | `group_admin` (`set`/`unset`) | 群管理变更 | 同目录 |
| `OB11GroupBanEvent` | `group_ban` (`ban`/`lift_ban`) | 带 `operator_id`、`duration` | `event/notice/OB11GroupBanEvent.ts:4-18` |
| `OB11FriendRecallNoticeEvent` / `OB11GroupRecallNoticeEvent` | `friend_recall` / `group_recall` | 群撤回带 `operator_id` | `event/notice/` |
| `OB11FriendPokeEvent` / `OB11GroupPokeEvent` | `notify` / `poke` | `raw_info`、`sender_id`、`target_id` | `event/notice/OB11PokeEvent.ts:4-36` |
| `OB11InputStatusEvent` | `notify` / `input_status` | "正在输入"（QQ 私有） | `event/notice/OB11InputStatusEvent.ts`，触发点 `napcat-onebot/index.ts:303-309` |
| `OB11MsgEmojiLikeEvent` | `notify` / `msg_emoji_like` | 表情回应 | `event/notice/` |
| `OB11ProfileLikeEvent` | `notify` / `profile_like` | 资料卡点赞 | NapCat 扩展 |
| `OB11OnlineFileReceiveEvent` / `SendEvent` | `notify` / `online_file_*` | 在线文件收发 | 触发点 `napcat-onebot/index.ts:337-363` |
| `BotOfflineEvent` | `notice` 系 | 被踢下线，带 `tipsTitle/tipsDesc` | `napcat-onebot/index.ts:425-431` |

request 侧只有两类，字段与 OneBot 一致：

- 好友：`request_type='friend'`，`user_id/comment/flag`（`event/request/OB11FriendRequest.ts:4-17`）。触发点做了三重过滤：`isInitiator` 排除自己发起、`isDecide` 排除已处理、`!isUnread` 排除已读（`napcat-onebot/index.ts:435-464`）。
- 群：`request_type='group'`，`group_id/user_id/comment/flag/sub_type`（`event/request/OB11GroupRequest.ts:4-21`）。`sub_type` 由 QQ 的 `GroupNotifyMsgType` 推导：管理员审批入群/邀请 → `add`，成员邀请 → `invite`；`flag` 用通知 `seq`（`napcat-onebot/index.ts:466-557`）。同时会先 `clearGroupNotifiesUnreadCount(false)` 清未读。

### 4.4 meta_event：心跳与生命周期

| 事件 | 谁发 | 频率/时机 | 证据 |
| --- | --- | --- | --- |
| `lifecycle(connect)` | 每个 WS 适配器在连接建立时发 | 每次连接 | `network/websocket-server.ts:85-91`、`websocket-client.ts:97-103` |
| `lifecycle(enable/disable)` | 枚举已定义 | 代码内未见发送点（保留语义） | `event/meta/OB11LifeCycleEvent.ts:4-17` |
| `heartbeat` | WS Server / WS Client | `heartInterval`（默认 30000ms，`<=0` 关闭） | `websocket-server.ts:133-142`、`websocket-client.ts:26-43` |
| 心跳内容 | `{status:{online, good:true}, interval}` | `online` 取 `core.selfInfo.online` | `event/meta/OB11HeartbeatEvent.ts:9-22` |

注意：**HTTP 上报/POST 模式没有心跳**（它只是单向上报 + 响应式快速操作）；HTTP 服务端若开启 `enableWebsocket`，其内置 WS 心跳是**硬编码 30000ms**，不读配置（`network/http-server.ts:184-193`）——这是与独立 WS 适配器的一个不一致点。

---

## 5. 动作处理：从网络请求到内核调用

**结论**：NapCat 的动作体系是"**一个常量表 + 手写注册数组 + 每动作一个类**"。路由只做查表，真正的参数校验用 TypeBox 编译后的校验器完成，业务逻辑全部落在 `_handle()` 里，通过 `core.apis.*` 调内核。

### 5.1 完整链路

```mermaid
sequenceDiagram
  participant APP as 应用
  participant NET as WS/HTTP 适配器
  participant MAP as ActionMap
  participant ACT as OneBotAction 子类
  participant CORE as coreAPIs
  participant K as NodeIKernel*
  APP->>NET: action=send_group_msg + params + echo
  NET->>NET: token 校验 / json5 解析
  NET->>MAP: actions.get(action)
  alt 未注册
    MAP-->>APP: retcode 1404 "不支持的API xxx"
  else 命中
    NET->>ACT: websocketHandle(params, echo, adapter, config) / handle(...)
    ACT->>ACT: check()：TypeCompiler + Value.Parse（默认值回写）
    alt 校验失败
      ACT-->>APP: status=failed, retcode=400（WS 为 1400）
    else 校验通过
      ACT->>CORE: _handle(payload, adapter, config)
      CORE->>K: 例如 MsgApi.sendMsg(peer, elements)
      K-->>CORE: RawMessage
      CORE-->>ACT: data
      ACT-->>APP: status=ok, retcode=0, data, echo, stream=normal-action
    end
  end
```

### 5.2 响应结构与 retcode

`OB11Response.createResponse` 固定返回 7 个字段（`action/OneBotAction.ts:19-43`）：

```ts
{ status, retcode, data, message, wording, echo, stream: useStream ? 'stream-action' : 'normal-action' }
```

| 通道 | HTTP 服务端 | WebSocket |
| --- | --- | --- |
| 成功 | `status='ok'`, `retcode=0` | 同左 |
| 参数校验失败 | `status='failed'`, `retcode=400` | `retcode=1400` |
| 业务异常 | `status='failed'`, `retcode=200`（异常被兜底，不区分错误类型） | `retcode=1200` |
| token 失败 | HTTP 403 `{message:'token verify failed!'}` | `retcode=1403, message='token验证失败'` 后断开 |
| 未知动作 | — | `retcode=1404, message='不支持的API xxx'` |
| JSON 解析失败 | — | `retcode=1400, message='json解析失败,请检查数据格式'` |

`handle()` 与 `websocketHandle()` 是两条入口：HTTP 用前者，WS 用后者，差别只在失败 retcode 与是否支持流式回包（`action/OneBotAction.ts:90-116`）。

### 5.3 注册机制与"动作总数"统计口径

这是本篇最容易引错的地方，先把口径钉死：

| 口径 | 数字 | 怎么数的 |
| --- | --- | --- |
| `ActionName` 常量表键数 | **208** | `action/router.ts:12-253`，`export const ActionName = { ... } as const`，含 `Unknown`、`GoCQHTTP_GetWordSlices`、2 个 Test 动作 |
| 实际注册的动作名（去重） | **206** | 跨目录 `override actionName = ActionName.X` 去重 = 206，其中生产 204 + 测试 2 |
| `getAllHandlers()` 实例化条数 | **206** | `action/index.ts:200-412`，数组 `:202-410`，每个 `new Xxx(obContext, core)` 一条；重复实例化 `GoCQHTTPCheckUrlSafely` 两次（`:324`、`:361`），故唯一类名 205 |
| `ActionMap` 键数 | **≈618** | 每个动作名注册 3 个 key：原名、`_async`、`_rate_limited`（`action/index.ts:427-438`） |
| 未被注册的常量 | 2 | `Unknown`（`router.ts:134`）、`GoCQHTTP_GetWordSlices`（`router.ts:130`） |

```ts
// packages/napcat-onebot/action/index.ts:427-431
actionHandlers.forEach(h => {
  _map.set(h.actionName as keyof MapType, h);
  _map.set(`${h.actionName}_async` as keyof MapType, h);
  _map.set(`${h.actionName}_rate_limited` as keyof MapType, h);
});
```

"自动注册"其实只服务于测试：`action/auto-register.ts:2-6` 定义一个空数组与 `@ActionHandler` 装饰器，全仓库仅 `action/test/TestAutoRegister01.ts:6`、`TestAutoRegister02.ts:6` 使用。**生产动作全部是 `getAllHandlers()` 里手工 `new` 的**——这让动作清单可审计，但也意味着新增动作要改两处（常量表 + 注册数组）。

### 5.4 动作分类与代表动作

| 分类 | 声明数 | 代表动作（action 名） | 证据 |
| --- | --- | --- | --- |
| OneBot v11 标准 | 12（msg）+ 26（group）+ 6（user）+ 10（system） | `send_msg`、`send_private_msg`、`send_group_msg`、`delete_msg`、`get_msg`、`send_like`、群管理全组 | `action/msg/`、`action/group/`、`router.ts:55-94` |
| go-cqhttp 兼容 | 27 | `send_forward_msg`、`get_group_msg_history`、`upload_group_file`、`.handle_quick_operation`、`.get_word_slices` | `action/go-cqhttp/`、`router.ts:95-131` |
| 文件/流式 | 19 | `upload_group_file`、`upload_file_stream`、`download_file_stream`、`clean_stream_temp_file` | `action/file/`、`action/stream/`、`router.ts:16-20` |
| NapCat 扩展 | 85（`extends/`） | `get_rkey`、`get_group_info_ex`、`set_diy_online_status`、`send_poke`、`nc_get_packet_status`、`get_clientkey`、群相册/QQ 空间全组 | `action/extends/`、`router.ts:25-46`、`:133-252` |
| packet/调试 | 9 | 内核包状态查询类 | `action/packet/`、`router.ts:177-179` |
| guild/new/guild 等 | 2 + 2 + 2 | 频道与较新接口 | `action/guild/`、`action/new/` |
| 测试 | 3 | `test_auto_register_01/02` | `action/test/` |

**扩展动作的密度说明了一条路线特征**：`extends/` 下 50 个文件、85 个动作名，其中 QQ 空间（qzone/qzone-public）占 32 个文件——这类能力在"协议重实现"路线里几乎不可能短期补齐，因为它们依赖客户端内部接口而非公开协议。

### 5.5 一个动作的解剖：`send_group_msg`

`SendGroupMsg` 继承 `SendMsg`，只覆盖 `actionName`（`action/msg/SendGroupMsg.ts:8`）；真正的逻辑在父类：

| 阶段 | 代码 | 说明 |
| --- | --- | --- |
| 参数 schema | `SendMsgPayloadSchema`（`SendMsg.ts:22-34`） | `message_type/user_id/group_id/message/auto_escape` + `news/summary/prompt/timeout` 扩展 |
| 字符串→段 | `normalize(message, autoEscape)`（`:53-61`） | `auto_escape=true` 整串当 text；否则 `decodeCQCode` |
| 群/私聊上下文 | `createContext()`（`:63-`） | 群优先；私聊用 `getUidByUinV2` 把 uin 换 uid |
| 段→元素 | `createSendElements()`（`api/msg.ts:1258-1292`） | 逐段查 `ob11ToRawConverters`，空元素过滤 |
| 发送+ID | `sendMsgWithOb11UniqueId()`（`api/msg.ts:1294-1345`） | 估算超时 → `MsgApi.sendMsg` → `MessageUnique.createUniqueMsgId` 回填 `message_id` |
| 临时文件清理 | 同函数 `finally` | 图片/语音落地文件在发送后删除 |

---

## 6. 消息段映射：QQ 元素 ↔ OneBot 段

**结论**：映射是**两张硬编码表**，接收方向按"`MessageElement` 的字段名"分派（11 个转换器），发送方向按"OneBot 段 `type`"分派（23 个段类型，其中 4 个明确不支持发送）。没有中间 IR，也没有插件化注册。

### 6.1 接收方向（QQ → OneBot）

入口：`parseMessageSegments()`（`api/msg.ts:1207-1242`）对 `msg.elements` 逐个元素遍历其字段，命中表项即调用；单个元素解析失败只 `logError('消息段解析失败')` 并丢弃该段，不影响整条消息。

| QQ 元素（`ElementType`） | OneBot 段 | 关键字段 | 源码位置 |
| --- | --- | --- | --- |
| `textElement`（TEXT=1，`atType=ATTYPEUNKNOWN`） | `text` | `text`（`\r`→`\n` 兼容 9.7.x） | `api/msg.ts:96-107` |
| `textElement`（AT） | `at` | `qq`（`all`/uin）、`name` | `api/msg.ts:107-120` |
| `picElement`（PIC=2） | `image` | `file`、`summary`、`sub_type`、`url`、`file_size` | `api/msg.ts:123-151` |
| `fileElement`（FILE=3，type 23/30 时） | `onlinefile` | `msgId/elementId/fileName/fileSize/isDir` | `api/msg.ts:153-175` |
| `fileElement`（普通） | `file` | `file`、`file_id`、`file_size`、`url`（带 rkey 健康检查） | `api/msg.ts:176-217` |
| `faceElement`（FACE=6） | `face` | `id`、`resultId`、`chainCount` | `api/msg.ts:219-257` |
| `marketFaceElement`（MFACE=11） | `mface` | `emoji_package_id/emoji_id/key/summary` | `api/msg.ts:258-281` |
| `replyElement`（REPLY=7） | `reply` | `id`（被回复消息 shortId） | `api/msg.ts:282-433` |
| `videoElement`（VIDEO=5） | `video` | `file`、`url`、`file_size` | `api/msg.ts:434-514` |
| `pttElement`（PTT=4） | `record`（`voice`） | `file`、`url`、`file_size` | `api/msg.ts:515-567` |
| `multiForwardMsgElement`（MULTIFORWARD=16） | `forward` | `id`（msgId）；`parseMultMsg=true` 时补 `content` 数组 | `api/msg.ts:568-596` |
| `arkElement`（ARK=10） | `json` | `data`（原始 bytesData） | `api/msg.ts:598-605` |
| `markdownElement`（MARKDOWN=14） | `markdown` | `content` | `api/msg.ts:607-624` |
| 同上但带 `flashTransferInfo` | `flashtransfer` | `fileSetId` | `api/msg.ts:607-624` |
| `shareLocationElement`（SHARELOCATION=28） | `location` | `lat/lon/title/content` | 发送侧见 `:948-955` |
| `grayTipElement`（GreyTip=8） | 不产生消息段 | 由 `handleGroupEvent/handlePrivateMsgEvent` 转成 notice（撤回、拍一拍等） | `napcat-onebot/index.ts:621-669` |

**没有 `share` 段**：QQ 的分享内容统一走 `arkElement`→`json`；联系人推荐（`contact`）在发送方向才反推出 ARK。

### 6.2 发送方向（OneBot → QQ）

入口：`createSendElements()`（`api/msg.ts:1258-1292`）逐段查 `ob11ToRawConverters`；`undefined` 的段被静默丢弃。

| OneBot 段 | 构造出的 QQ 元素 | 关键处理 | 源码位置 |
| --- | --- | --- | --- |
| `text` | TEXT | 直接构造 `TextElement` | `api/msg.ts:628-639` |
| `at` | TEXT + at 信息 | `qq=all` → `ATTYPEALL`；uin 需 `getUidByUinV2` 转 uid | `api/msg.ts:640-666` |
| `reply` | REPLY | `id`/`seq` 二选一 | `api/msg.ts:667-708` |
| `face` / `dice` / `rps` | FACE | 骰子/猜拳是 FACE 的特定 id | `api/msg.ts:709-746`、`:810-842` |
| `mface` | MFACE | 市场表情 | `api/msg.ts:747-762` |
| `image` | PIC | `handleOb11FileLikeMessage` 处理本地/URL/文件 | `api/msg.ts:763-773` |
| `file` / `video` / `voice` | FILE / VIDEO / PTT | 统一走文件类处理 | `api/msg.ts:774-799` |
| `json` | ARK | `data` 原样 | `api/msg.ts:800-809` |
| `markdown` | MARKDOWN | — | `api/msg.ts:843-847` |
| `music` | ARK | 先校验平台并 POST 到 `musicSignUrl` 签名（内置默认地址，此处不回显），再复用 json 构造 | `api/msg.ts:849-919` |
| `forward` | ARK | `ForwardMsgBuilder.fromResId(data.id)` 生成合并转发 JSON | `api/msg.ts:923-942` |
| `contact` | ARK | 好友/群名片推荐（`UserApi/GroupApi.getRecommendContactArkJson`） | `api/msg.ts:959-974` |
| `location` | SHARELOCATION | — | `api/msg.ts:948-955` |
| `node` / `xml` / `poke` / `miniapp` | —（返回 `undefined`，被丢弃） | 需改用合并转发/QAR 或扩展动作 | `api/msg.ts:921`、`:944`、`:946`、`:957` |
| `onlinefile` / `flashtransfer` | — | 源码注释"不需要支持发送" | `api/msg.ts:975-978` |

### 6.3 字符串格式与 CQ 码

- 段格式是**主格式**：`messagePostFormat: 'array'` 时事件 `message` 是段数组（配置 schema 默认 `'array'`，`config/config.ts:4-14`）。
- `'string'` 模式不是另一种线格式，而是把段数组**在服务端预先 CQ 码化**：`raw_message = encodeCQCode(段).join('')`，`message` 直接放该字符串（`api/msg.ts:1134`、`:1244-1249`）。
- 入站字符串动作（`send_*` 的 `message` 为 string）默认按 CQ 码解析，`auto_escape=true` 时整串当纯文本（`action/msg/SendMsg.ts:53-61`）。
- CQ 码实现集中在 `helper/cqcode.ts`：匹配 `\[CQ:(\w+)((,\w+=[^,\]]*)*)]`、反转义 `&#91; &#93; &#44; &amp;`、`decodeCQCode()` / `encodeCQCode()`（`:3`、`:34`、`:64`）。

---

## 7. message_id 映射：为什么要造一个 shortId

**结论**：QQ 的原生 `msgId` 是**字符串且很长**（典型为 `"7xxxxxxxxxxxxxxxxx"`），而 OneBot 生态（NoneBot/AstrBot 的缓存、`reply.id`、`delete_msg`）普遍期望 **32 位整数**。NapCat 用 `MessageUnique` 在内存里做双向映射，shortId 是**确定性 MD5 截断**，不是随机数。

### 7.1 算法与容量

```ts
// packages/napcat-common/src/message-unique.ts:97-109（节选）
const key = `${msgId}|${peer.chatType}|${peer.peerUid}`;
const hash = crypto.createHash('md5').update(key).digest();
hash[0] &= 0x7f;                       // 保证正数
const shortId = hash.readInt32BE(0);
this.msgIdMap.set(msgId, shortId);
this.msgDataMap.set(key, shortId);
return shortId;
```

| 属性 | 事实 | 证据 |
| --- | --- | --- |
| 输入 | `msgId + chatType + peerUid`（含 peer，避免不同会话同 msgId 冲突） | `message-unique.ts:97-109` |
| 输出 | 正 32 位整数（`hash[0] &= 0x7f`） | 同上 |
| 稳定性 | 同输入永远同输出 → **跨进程/重启可重建**，不依赖持久化 | 同上 |
| 容量 | 默认 5000 条 | `message-unique.ts:82-85` |
| 吊销 | `LimitedHashTable` 超限按插入序淘汰；两个方向 Map 尺寸不等时**整体清空**（简化实现，非严格 LRU） | `message-unique.ts:16-30` |
| 反向查询 | `getMsgIdAndPeerByShortId` 从 key 用 `split('|')` 还原 Peer | `message-unique.ts:111-123` |
| 判定 | `isShortId()` 仅检查 INT32 范围 | `message-unique.ts:140-144` |

### 7.2 反查路径

| 场景 | 步骤 | 证据 |
| --- | --- | --- |
| `get_msg` | `message_id` 先 `getShortIdByMsgId` → 再 `getMsgIdAndPeerByShortId` → 拿 peer+原生 msgId → `MsgApi.getMsgsByMsgId(peer, [原生msgId])` → 重新解析后把返回对象的 `message_id/message_seq/real_id` 改回 shortId | `action/msg/GetMsg.ts:34`、`:47-55`、`:76-78` |
| `delete_msg` | `getMsgIdAndPeerByShortId(Number(message_id))` 得 peer+msgId 再删 | `action/msg/DeleteMsg.ts:17`、`:30` |
| 撤回通知 | `MessageUnique.getShortIdByMsgId(message.msgId) ?? createUniqueMsgId(...)` 保证 `ori_message_id` 与消息事件里的一致 | `napcat-onebot/index.ts:751-760` |
| `reply` 段 | 接收侧 `id` 即 shortId；发送侧直接用 shortId 构造 REPLY | `api/msg.ts:282-433`、`:667-708` |

**跨重启行为**：进程重启后 `MessageUnique` 的两个 Map 是空的，但 shortId 是哈希，**旧 ID 仍可被 `get_msg` 使用**（只要 QQ 侧还能查到该消息），因为 `isShortId` + 哈希逆映射能重建；不过 5000 条窗口之外的旧消息在本地已无法反查 peer。

---

## 8. 网络与接入

**结论**：一个 `NapCatOneBot11Adapter` 里并行跑 **5 类适配器 + 1 个插件适配器**，每个实例都有独立配置、独立 `isActive` 判定；事件由 `OB11NetworkManager` 广播给"活跃"适配器，消息还会按适配器定制（`messagePostFormat/reportSelfMessage/debug`）。

### 8.1 传输矩阵

| 类型 | 实现文件 | 方向 | 默认值（schema） | 鉴权 | 心跳 |
| --- | --- | --- | --- | --- | --- |
| 正向 WS 服务端 | `network/websocket-server.ts` | 应用连 NapCat | port 3001, host 127.0.0.1, token '', heartInterval 30000 | URL `access_token` 或 `Authorization: Bearer` | 按 `heartInterval` 发 heartbeat |
| 反向 WS 客户端 | `network/websocket-client.ts` | NapCat 连应用 | url `ws://localhost:8082`, reconnectInterval 5000, verifyCertificate true | 握手头 `Authorization: Bearer` | 按 `heartInterval` |
| HTTP 服务端 | `network/http-server.ts` | 应用调 NapCat | port 3000, host 127.0.0.1, enableCors true, messagePostFormat 'array' | header/query token，失败 403 | 无（可选挂 WS，硬编码 30s） |
| HTTP SSE 服务端 | `network/http-server-sse.ts` | 应用订阅 | 继承 HTTP 服务端 + `/_events` | 同 HTTP | SSE 无心跳事件，靠 keep-alive |
| HTTP POST 上报 | `network/http-client.ts` | NapCat 推给应用 | url `http://localhost:8080`, token | `x-signature: sha1=<HMAC(token,body)>` | 无 |
| 插件适配器 | `network/plugin-manger.ts` | 进程内插件 | `<configPath>/plugins.json` | 进程内信任 | 无 |

关键实现点：

- **正向 WS 与 HTTP 共用一套 token 语义**，但失败表现不同：WS 先回 `OB11Response.res(null,'failed',1403,'token验证失败')` 再 close（`websocket-server.ts:151-163`）；HTTP 直接 403 `{message:'token verify failed!'}`（`http-server.ts:119-129`）。
- **`/api` 路径是纯 API 连接**：连上后不推事件，只用于同步调用（`websocket-server.ts:49-53`），避免调试客户端被事件刷屏。
- **HTTP 上报的签名是 go-cqhttp 风格**：用 token 对 JSON body 做 HMAC-SHA1，放 `x-signature: sha1=<hex>`（`http-client.ts:16-26`），而非标准 OneBot 的 `Authorization` 头。应用侧必须按这个头验签。
- **HTTP 上报的回包被当作"快速操作"**：`RequestUtil.HttpGetText(...)` 的响应体 `json5.parse` 后交 `QuickActionApi.handleQuickOperation(event, resJson)`（`http-client.ts:28-31`）；这条路径实现了 go-cqhttp 的"上报响应里带 reply/approve"能力。
- **WS 客户端握手带 `X-Self-ID`、`x-client-role: Universal`、`User-Agent: OneBot/11`**（`websocket-client.ts:76-92`），其中 `x-client-role` 注释写明是给 koishi adapter 兼容用的。
- **HTTP 的流式动作**：`useStream` 的动作边算边写，响应体是多段 `JSON\r\n\r\n`（`http-server.ts:285-295`），配合 `upload_file_stream/download_file_stream` 使用。

### 8.2 多适配器并行与按适配器定制消息

`OB11NetworkManager`（`network/index.ts:15-108`）只做三件事：登记、开闭、广播。

| 方法 | 行为 | 证据 |
| --- | --- | --- |
| `emitEvent` | 遍历所有 `adapter.isActive` 为真的适配器调 `onEvent` | `network/index.ts:22-28` |
| `emitEventByName(names, event)` | 按适配器名筛选（未命中/未激活跳过） | `:34-41` |
| `emitEventByNames(Map<name,event>)` | 每个适配器发**不同内容**的事件 | `:43-50` |
| `hasActiveAdapters()` | 无活跃适配器时消息直接丢弃 | `:102-104` |
| `OB11NetworkReloadType` | `Normal/ConfigChange/NetWorkReload/NetWorkClose/NetWorkOpen` 五态，供 `reload()` 上报"需要重启还是仅重载" | `:7-13` |

消息为什么要按适配器定制？因为 `messagePostFormat`（array/string）、`reportSelfMessage`（是否上报自己发的）、`debug`（是否附 `raw`）都是**每个适配器自己的配置**。`handleMsg()` 因此为每个适配器单独构造消息体：

```ts
// packages/napcat-onebot/index.ts:589-603（节选）
if (isSelfMessage && !config.reportSelfMessage) continue;
const msgData = config.messagePostFormat === 'string' ? ob11Msg.stringMsg : ob11Msg.arrayMsg;
if (config.debug) { msgData.raw = structuredClone(message); }
msgMap.set(adapter.name, msgData);
...
await this.networkManager.emitEventByNames(msgMap);
```

### 8.3 配置文件、加载与"热重载"

| 项 | 事实 | 证据 |
| --- | --- | --- |
| 文件名 | `onebot11.json`，优先按账号分文件 `onebot11_<uin>.json` | `napcat-core/helper/config-base.ts:27-30` |
| 读取顺序 | 先读 `onebot11_<uin>.json`，缺失则读共享 `onebot11.json` 并立即 `save()` 出账号文件 | `config-base.ts:32-43` |
| 解析 | `json5.parse` + TypeBox `Value.Parse` + `validate.Check`，失败回退默认值 | `config-base.ts:45-60`、`config/config.ts:109-119` |
| 保存 | 缩进 2 的 JSON | `config-base.ts:62-75` |
| 热重载 | **没有 `fs.watch`**。改配置只有两条路：WebUI 保存（`setOnOB11ConfigChanged` → 保存 + `reloadNetwork()`）或重启进程 | `napcat-onebot/index.ts:226-234`、`:240-284` |
| reload 粒度 | 逐类适配器按 `name` 对比：已存在且配置变更 → `reload()`（可能返回 NetWorkReload/Close/Open）；不存在且 enable → 新建并 `registerAdapterAndOpen` | `napcat-onebot/index.ts:240-284` |

顶层配置还包含：`musicSignUrl`、`enableLocalFile2Url`、`parseMultMsg`（合并转发是否展开）、`imageDownloadProxy`、`timeout`（`baseTimeout 10000`、`uploadSpeedKBps/downloadSpeedKBps 256`、`maxTimeout 1800000`），见 `config/config.ts:89-137`。超时不是静态值，而是按文件大小与速率估算后 `calculateTimeout/capTimeout`（`:121-137`）。

---

## 9. 扩展机制

**结论**：NapCat 的扩展面非常宽——非标动作 85 个 + go-cqhttp 兼容 27 个 + 流式 6 个 + 进程内插件 SDK + WebUI 调试。扩展能力主要来自"客户端内部有什么，就包一层暴露出去"。

### 9.1 非标动作（extends/）

| 主题 | 代表动作 | 动作名 |
| --- | --- | --- |
| 内核直通 | `GetClientkey`、`GetPacketStatus`、`nc_get_rkey` | `get_clientkey`、`nc_get_packet_status`、`nc_get_rkey` |
| 资料/状态 | `SetDiyOnlineStatus`、`SetQQProfile`、`SetGroupPortrait` | `set_diy_online_status` 等 |
| 群相册 | `GetQunAlbumList`、`UploadImageToQunAlbum`、`DelGroupAlbumMedia`、`DoGroupAlbumComment` | `get_qun_album_list` 等（`router.ts:25-37`） |
| QQ 空间 | `GetQzoneFeeds`、`GetQzoneMsgList`、`CommentQzone`、`GetQzonePublicFeeds`、`ForwardQzonePublicFeed` | `get_qzone_feeds` 等（`router.ts:224-252`） |
| 互动 | `GetProfileLike`、`FetchEmojiLike`、`GetEmojiLikes` | 点赞/表情回应 |
| 自定义表情 | `AddCustomFace`、`DeleteCustomFace`、`FetchCustomFaceDetail` | — |
| 收藏/分享 | `CreateCollection`、`GetCollectionList`、`GetGroupShareLink`、`GetMiniAppArk` | — |

### 9.2 go-cqhttp 兼容层

`action/go-cqhttp/` 下 27 个声明，目标是"让只认 go-cqhttp 扩展 API 的旧应用能直接跑"：

- 转发消息：`GoCQHTTP_SendForwardMsg` / `SendGroupForwardMsg` / `SendPrivateForwardMsg`。
- 历史消息：`GetFriendMsgHistory`、`GoCQHTTP_GetGroupMsgHistory`。
- 群文件体系：`GoCQHTTP_GetGroupRootFiles`、`GetGroupFilesByFolder`、`CreateGroupFileFolder`、`DeleteGroupFileFolder`、`UploadGroupFile`、`UploadPrivateFile`、`DownloadFile`。
- 杂项：`GoCQHTTP_GetStrangerInfo`、`GetGroupHonorInfo`、`GetGroupAtAllRemain`、`GetModelShow`、`SetModelShow`、`SendGroupNotice`、`DeleteFriend`、`CheckUrlSafely`。
- 快速操作：`GoCQHTTP_HandleQuickAction`（`.handle_quick_operation`，`router.ts:131`），与 HTTP 上报的回包机制配套。

### 9.3 插件（网络适配器即插件运行时）

`network/plugin-manger.ts` 把"插件"实现成第 6 种网络适配器：

| 项 | 事实 | 证据 |
| --- | --- | --- |
| 插件目录 | `core.context.pathWrapper.pluginPath`，配置 `<configPath>/plugins.json` | `plugin-manger.ts:65-67` |
| 激活条件 | `isEnable && getLoadedPlugins().length > 0` | `:47-49` |
| 生命周期 | `plugin_init(context)` / `plugin_cleanup(context)`，失败置 `status:'error'` | `:113-154`、`:159-193` |
| 事件回调 | 优先 `plugin_onevent(context, event)`；消息事件额外调 `plugin_onmessage(context, event)` | `:490-500` |
| 数据目录 | `<configPath>/plugins/<id>`，插件配置 `<dataPath>/config.json` | `:198-200`、`:447-456` |
| 管理 | `scanAndLoadPlugins/loadPlugin/unloadPlugin/reloadPlugin/uninstallPlugin` | `:85-442` |

插件拿到的是**已经翻译好的 OB11 事件**（不是 QQ 原生对象），因此插件开发者不需要理解 `RawMessage`；代价是插件无法在消息翻译阶段插入自定义段（那需要改 `api/msg.ts` 的转换表）。

### 9.4 与 AstrBot 等框架的对接

README 明确写 "AstrBot ... 是完美适配本项目的 LLM Bot 框架"（`README.md:65`）。从协议面看，对接只需要标准 OneBot v11 客户端能力：

1. 选一种传输：反向 WS（NapCat 主动连框架）最省 NAT/端口配置；或正向 WS + token。
2. 订阅 `message`（`message_type/sub_type` 区分群/私聊/临时会话）。
3. 发送用 `send_msg` / `send_group_msg`；消息体优先用 array 段格式（string 模式会丢 `mface/flashtransfer` 等新段）。
4. 媒体：认真实 `file`/`url` 字段；NapCat 的 `file` 往往是 `fileUuid`，下载要配合 `get_file`/`get_image` 类动作。

---

## 10. 限制与风险

**结论**：NapCat 的能力上限很高，但**可用性上限由 QQ 客户端决定**。工程上要把它当作"依附于特定 QQ 版本的宿主插件"，而不是可长期免维护的服务端。

| 风险 | 具体表现 | 证据/说明 |
| --- | --- | --- |
| 客户端版本强绑定 | 注入包固定 `9.9.22-40990`；QQ 自动更新后注入点/包名/main 覆写都可能失效 | `napcat-shell-loader/qqnt.json` |
| 注入检测与封号 | 修改客户端、hook 内部接口、复用登录态，均属非官方行为；风控与客户端完整性检查随时可能升级 | 架构本身决定（`qqnt.json` 覆写 + DLL 注入） |
| 项目已进入 Ending | 只做版本更新维护，"直到失效"；上游不再演进 | `README.md:74` |
| 许可证限制 | Limited Redistribution License；README 额外声明禁止未授权基于 NapCat 代码开发 | `LICENSE:1`、`README.md:77` |
| 单客户端单账号 | 每个 Shell worker 依附一个 QQ 进程/一个登录态；多账号要起多份客户端 | `base.ts:687-702` 的 session 复用逻辑 |
| 进程稳定性 | 依赖 master/worker 守护；10s 崩 3 次即放弃重启 | `napcat-shell/napcat.ts:64-65`、`:284-311` |
| 事件丢失窗口 | 没有活跃适配器时消息直接丢；启动前历史消息不上报 | `napcat-onebot/index.ts:313-319` |
| 本地库/DPAPI 合规 | 数据库辅助能力需要从 OIDB 响应提取 SQLCipher passphrase，涉及解密本地库 | `base.ts:651-668`、`napcat-core/apis/database.ts:84-201` |
| 内存窗口 | `MessageUnique` 仅 5000 条、撤回去重 1000 条 | `message-unique.ts:82-85`、`napcat-onebot/index.ts:69-70` |
| HTTP 上报无重试 | `emitEventAsync(event).catch(...)` 失败只记日志，不排队重发 | `http-client.ts:10-12` |
| 平台 | 注入器/启动器为 Windows；非 Windows 下命名管道直接降级，仓库未提供 Linux 注入器证据 | `launcher-user.bat`、`pipe.ts:14-17` |

**部署清单（经验性建议，均能从上述源码推出）**：

1. 固定 QQ 版本并关闭自动更新；升级前先在测试机验证注入与登录。
2. 优先反向 WS（由 NapCat 主动连应用）以减少暴露面；必须开放正向端口时绑 `127.0.0.1` 并设 token。
3. 生产环境设 `token` 与 `heartInterval`；HTTP 上报的应用侧必须验 `x-signature`。
4. 关闭 `debug`（否则事件附带完整 `raw`，体积与信息暴露都上升）。
5. 用独立账号/独立机器，不与其他 QQ 客户端共用数据目录。

---

## 11. 与 SnowLuma / LagrangeV2 的差异

**结论**：三者解决同一个"QQ↔OneBot"问题，但**切入层不同**，因此工程属性完全不同。NapCat 是"最贴近官方客户端、能力最全、但最脆"的一条。下表只做定位级对比，SnowLuma / LagrangeV2 的实现细节与证据见 07、08 篇。

| 维度 | NapCatQQ（本篇） | SnowLuma | LagrangeV2 |
| --- | --- | --- | --- |
| 路线 | 客户端注入 + 复用 `NodeIKernel*` | 原生注入 + 自研管道/包解码 | 纯协议重实现（C#），不依赖客户端 |
| 事件来源 | QQ 已解析好的 listener 回调 | 自己解码客户端内部包 + 注入 | 自己连服务器、解包 |
| OneBot 支持 | OneBot v11 完整 + 大量非标扩展 | OneBot v11 + WebUI/SDK/MCP | 当前对外为 **Milky**；OneBot 适配器已于 2025-05 移除（可从 git 历史还原） |
| 扩展动作量 | 206 个注册动作名（204 生产 + 2 测试），85 个 extends | 自有注册表（见 07 篇） | 协议能力驱动，非客户端能力驱动 |
| 版本耦合 | 强（绑定 QQ 9.9.22 注入包） | 强（注入 + 自研解码，绑定包结构） | 中（绑定协议变更） |
| 部署 | Windows + 官方客户端 | Windows/Linux（macOS 走 DYLD_INSERT）+ 官方客户端 | 跨平台、可无客户端、可容器化 |
| 稳定性风险 | 注入失效、客户端更新、风控 | 同类 + 自研解码维护成本 | 协议变更、登录风控 |
| 维护状态 | README `## Ending` | 私有仓库、公开渠道不可达 | 迁移回主仓，OneBot 适配器废弃 |

一句话选型：**要"能力全、改动小、跑在已有 QQ 上"→ NapCat；要"更可控的解码链路/自研空间"→ SnowLuma；要"无客户端、跨平台、可容器化"→ LagrangeV2（但需接受 OneBot 语义已不在主线）。**

---

## 12. 源码索引

| 模块 | 路径 | 职责 | 关键符号 / 行号 |
| --- | --- | --- | --- |
| 注入描述 | `packages/napcat-shell-loader/qqnt.json` | 覆写 QQ main 入口，固定 9.9.22-40990 | `main: "./loadNapCat.js"` |
| 注入胶水 | `packages/napcat-shell-loader/loadNapCat.js` | 加载 `napcat.mjs` | `:1-6` |
| 启动器 | `packages/napcat-shell-loader/launcher-user.bat` | 定位 QQ.exe、设 5 个环境变量、调 DLL 注入器 | `:5-9`、`:11-24`、`:32` |
| 进程壳 | `packages/napcat-shell/napcat.ts` | master/worker、崩溃守护、restart 协议 | `:37-41`、`:64-65`、`:154-212`、`:284-311` |
| 日志管道 | `packages/napcat-shell/pipe.ts` | Windows 命名管道接管 stdout | `:14-20`、`:28-94` |
| 启动主线 | `packages/napcat-shell/base.ts` | 登录、wrapper/session、WebUI、适配器装配 | `:110-222`、`:625-782`、`:812-876` |
| 协议适配管理 | `packages/napcat-adapter/index.ts` | onebot11 / napcat-protocol 两套适配器 | `:7-15`、`:70-173` |
| 内核入口 | `packages/napcat-core/index.ts` | `initCore`、core 级 listener、数据路径 | `:191-228`、`:254-302` |
| NT 类型 | `packages/napcat-core/types/msg.ts` | `ElementType`/`NTMsgType`/`NTMsgAtType`/`ChatType` | `:45-79`、`:84-106`、`:137-149`、`:201-215` |
| OneBot 主适配器 | `packages/napcat-onebot/index.ts` | listener 注册、消息/群/好友事件、撤回、reload | `:286-557`、`:559-669`、`:705-783` |
| 事件基类 | `packages/napcat-onebot/event/OneBotEvent.ts` | `EventType`、`time/self_id/post_type` | `:3-19` |
| 事件实现 | `packages/napcat-onebot/event/{notice,request,meta,message}/` | 25 个事件类 + 3 抽象基类 | 见 4.1 |
| 动作常量 | `packages/napcat-onebot/action/router.ts` | 208 个 `ActionName` | `:12-253` |
| 动作注册 | `packages/napcat-onebot/action/index.ts` | `getAllHandlers()` 206 条、`createActionMap` 三 key | `:200-412`、`:414-470` |
| 动作基类 | `packages/napcat-onebot/action/OneBotAction.ts` | 校验、`handle/websocketHandle`、`OB11Response` | `:19-43`、`:47-118` |
| 消息映射 | `packages/napcat-onebot/api/msg.ts` | 双向转换表、`parseMessageV2`、发送 | `:56-72`、`:95-625`、`:627-979`、`:1095-1345` |
| 段类型 | `packages/napcat-onebot/types/message.ts` | `OB11MessageDataType` 23 段 + schema | `:3-27`、`:31-241` |
| CQ 码 | `packages/napcat-onebot/helper/cqcode.ts` | `decodeCQCode`/`encodeCQCode` | `:3`、`:34`、`:64` |
| ID 映射 | `packages/napcat-common/src/message-unique.ts` | shortId 双向映射、5000 容量 | `:82-123`、`:147` |
| 配置 schema | `packages/napcat-onebot/config/config.ts` | 5 类网络配置 + 超时 | `:4-96`、`:109-137` |
| 配置加载 | `packages/napcat-onebot/config/index.ts` + `napcat-core/helper/config-base.ts` | `OB11ConfigLoader`、账号分文件 | `config/index.ts:8-11`、`config-base.ts:27-75` |
| 网络管理 | `packages/napcat-onebot/network/index.ts` | 广播、按名发、reload 枚举 | `:6-50`、`:102-104` |
| 适配器基类 | `packages/napcat-onebot/network/adapter.ts` | `IOB11NetworkAdapter`、`isActive` | `:8-36` |
| WS 服务端 | `packages/napcat-onebot/network/websocket-server.ts` | 鉴权、心跳、`/api`、动作分发 | `:26-53`、`:133-142`、`:151-201` |
| WS 客户端 | `packages/napcat-onebot/network/websocket-client.ts` | 握手头、重连 | `:76-92`、`:107-125` |
| HTTP 服务端 | `packages/napcat-onebot/network/http-server.ts` | express 路由、流式响应 | `:119-129`、`:253-303` |
| SSE | `packages/napcat-onebot/network/http-server-sse.ts` | `/_events` 推送 | `:8-47` |
| HTTP 上报 | `packages/napcat-onebot/network/http-client.ts` | HMAC-SHA1 签名、快速操作 | `:10-31` |
| 插件运行时 | `packages/napcat-onebot/network/plugin-manger.ts` | 扫描/加载/卸载、事件回调 | `:33-67`、`:460-500` |
| WebUI | `packages/napcat-webui-backend/index.ts`、`src/api/Debug.ts` | 端口 6099、token、动作调试 | `index.ts:49-91`、`Debug.ts:148-157` |
| 私有协议 | `packages/napcat-protocol/index.ts` | 第二套协议（默认关闭） | `:25-104` |
| 版本/许可 | `packages/napcat-common/src/version.ts`、`LICENSE` | `1.0.0-dev` 回退、限制许可 | `version.ts:2`、`LICENSE:1` |

---

## 13. 事实清单（供主笔汇总）

- 项目定位句："Modern protocol-side framework implemented based on NTQQ"（`README.md:6`）；实现路线是客户端注入，末次提交 `72912f29`，主题 "docs: ending"。
- 注入三步：`qqnt.json` 覆写 `main` → `NapCatWinBootMain.exe QQ.exe NapCatWinBootHook.dll` → `loadNapCat.js` 动态 `import(napcat.mjs)`（`qqnt.json`、`launcher-user.bat:32`、`loadNapCat.js:1-6`）。
- 注入包绑定 QQ **9.9.22 build 40990**，平台 win32/x64（`qqnt.json`）。
- 许可证：Limited Redistribution License（`LICENSE:1`）；README 额外禁止未授权二次开发（`README.md:77`）。
- 源码版本回退 `1.0.0-dev`，构建期由 `VITE_NAPCAT_VERSION` 注入；真实发布号无法从仓库核实（`version.ts:2`）。
- 进程模型：master 守护 + worker 跑 Core；崩溃窗口 10s/3 次；restart 经 `restart-prepare`→`shutdown`→kill→重 fork（`napcat-shell/napcat.ts:64-65`、`:154-212`、`:284-311`）。
- 日志经命名管道 `\\.\pipe\NapCat_<pid>` 交给外部（`pipe.ts:14-20`）。
- OneBot 事件订阅 4 类 listener：Msg（`napcat-onebot/index.ts:432`）、Buddy（`:461-463`）、Group（`:554-556`）、Profile（`napcat-core/index.ts:299-301`）。
- 消息接收过滤：无活跃适配器丢弃 + `msgTime < bootTime` 跳过历史（`napcat-onebot/index.ts:313-319`）。
- 自己消息经 `onAddSendMsg` + `onMsgInfoListUpdate` 最长等 10 分钟补发 `message_sent`（`napcat-onebot/index.ts:365-394`）。
- 事件类共 **25** 个导出类：meta 2、notice 21、request 2；message 由 `OB11Message` 对象承载（`event/` 目录，`api/msg.ts:1140-1162`）。
- 事件基类 4 个：message/notice/meta/request；`self_id = parseInt(core.selfInfo.uin)`，`time = 秒级`（`event/OneBotEvent.ts:3-19`）。
- `message_id`/`message_seq`/`real_id` 初值均等于 `msg.id`（shortId），`real_seq = msg.msgSeq`（`api/msg.ts:1140-1162`）。
- ActionName 常量 **208** 个；实际注册动作名 **206**（生产 204 + 测试 2）；`AutoRegister` 仅测试使用（`action/router.ts:12-253`、`action/index.ts:200-412`、`action/auto-register.ts:2-6`）。
- 每个动作注册 3 个 Map key → 约 **618** 个键（`action/index.ts:427-438`）。
- 动作分类声明数：msg 12、group 26、user 6、system 10、file 19、extends 85、go-cqhttp 27、stream 6、packet 9、guild 2、new 2、test 3（共 207，跨目录去重 206）。
- 响应结构 `{status, retcode, data, message, wording, echo, stream}`；HTTP 校验失败 400、WS 1400、WS 未知 API 1404、WS token 1403（`action/OneBotAction.ts:19-43`、`:90-116`、`websocket-server.ts:151-201`）。
- 接收方向 11 个元素转换器；发送方向 23 个段类型，其中 `node/xml/poke/miniapp/onlinefile/flashtransfer` 不支持发送（`api/msg.ts:95-625`、`:627-979`）。
- 接收 `textElement` 同时产出 `text` 与 `at`（`atType` 判定），`qq='all'` 对应 `ATTYPEALL`（`api/msg.ts:96-120`）。
- `flashtransfer` / `onlinefile` 是 NapCat 在标准段之外新增的两类段（`api/msg.ts:153-175`、`:607-624`）。
- 合并转发 `forward` 段：`{id}` 恒有；`parseMultMsg=true` 时额外拉 `content`，失败回退 `FetchForwardMsg(resId)`（`api/msg.ts:568-596`）。
- `music` 段需要外部签名服务（`musicSignUrl`），平台白名单 qq/163/kugou/kuwo/migu（`api/msg.ts:849-919`）。
- CQ 码只在字符串模式/字符串入参使用；`auto_escape=true` 时不做 CQ 解析（`helper/cqcode.ts:3-64`、`action/msg/SendMsg.ts:53-61`）。
- `MessageUnique`：md5(`msgId|chatType|peerUid`) → 正 INT32；容量 5000；确定性、可跨重启重建、未持久化（`message-unique.ts:82-123`、`:147`）。
- `get_msg`/`delete_msg` 都用 shortId 反查 peer+原生 msgId（`action/msg/GetMsg.ts:47-55`、`DeleteMsg.ts:30`）。
- 网络传输 5 类 + 插件：HTTP Server(3000)、HTTP SSE、HTTP 上报(client)、WS Server(3001)、WS Client(8082)、Plugin（`config/config.ts:4-71`）。
- WS 鉴权：query `access_token` 或 `Authorization: Bearer`；HTTP 鉴权：header Bearer 或 query token，失败 403（`websocket-server.ts:151-163`、`http-server.ts:119-129`）。
- HTTP 上报签名是 HMAC-SHA1，头为 `x-signature: sha1=<hex>`（go-cqhttp 风格），非标准 OneBot（`http-client.ts:16-26`）。
- HTTP 上报的响应被当作快速操作交给 `QuickActionApi.handleQuickOperation`（`http-client.ts:28-31`）。
- WS Server 心跳按 `heartInterval`（默认 30000）；HTTP Server 内置 WS 心跳硬编码 30000，不读配置（`websocket-server.ts:133-142`、`http-server.ts:184-193`）。
- 多适配器：`emitEvent` 广播活跃适配器；`emitEventByNames` 按名发不同事件；消息按适配器 `messagePostFormat/reportSelfMessage/debug` 定制（`network/index.ts:22-50`、`napcat-onebot/index.ts:589-603`）。
- 配置 `onebot11.json`（或按账号 `onebot11_<uin>.json`），无 fs.watch，热重载由 WebUI 触发 `reloadNetwork()`（`config-base.ts:27-75`、`napcat-onebot/index.ts:226-284`）。
- WebUI 默认端口 6099；初始 token 通过私聊发给自己；`DebugAdapter.callApi` 可调任意动作（`webui-backend/index.ts:49-91`、`api/Debug.ts:148-157`）。
- 主链路不读 `nt_msg.db`；数据库辅助需 SQLCipher passphrase（OIDB `0xcde_2` 获取），示例代码被注释（`base.ts:651-668`、`:815-829`、`napcat-core/apis/database.ts:84-201`）。
- 扩展动作 85 个（`extends/`，含 qzone 32 文件、群相册、收藏、自定义表情），go-cqhttp 兼容 27 个（`action/extends/`、`action/go-cqhttp/`）。
- 插件即第 6 类网络适配器：`plugin_init/plugin_cleanup/plugin_onevent/plugin_onmessage`（`plugin-manger.ts:33-67`、`:460-500`）。
- 第二套协议 `napcat-protocol` 默认关闭，需配置 `enable`（`napcat-protocol/index.ts:25-104`）。
- README 有 `## Ending`，只做版本更新、"直到失效"（`README.md:74`）；README 称 AstrBot 为"完美适配"框架（`README.md:65`）。
