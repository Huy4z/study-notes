# 07 · SnowLuma 深潜：QQ 客户端的 TypeScript 互操作运行时

> 一句话定位：SnowLuma 不自己实现 QQ 登录协议，而是发现并注入官方 QQ NT 客户端进程、接管其 SSO 收发包通道，把原始协议包解码成类型化 QQ 事件，再以 OneBot v11（HTTP/WS/SSE）、WebUI、TypeScript SDK 与 MCP 四种界面向外暴露的"客户端互操作运行时"。
>
> 适用源码：SnowLuma @ 95fb1982

> 口径：所有 `文件:行号` 相对仓库根、基于 HEAD `95fb1982` 核对，`dist`/`node_modules` 不作依据；动作数取自 `packages/mcp/src/generated/catalog.json`（由 `packages/mcp/scripts/gen-catalog.test.ts` 反射生成，手工数 `defineAction` 会漏掉 shared factory 批量生成的项）；示例账号 `10001`、群号 `200001`、token `<token>`、地址仅 `127.0.0.1`。本篇只讲"TypeScript 运行时 + 客户端 Hook"路线，OneBot 规范与字段语义见系列 03/04/05。

## 目录

1. 项目定位与版本
2. 总体架构（含包边界与多账号模型）
3. 原生会话接入（进程发现 / 注入 / 管道 / 账号识别）
4. 协议包 → 类型化 QQ 事件
5. OneBot 事件转换
6. 动作处理
7. 消息段映射
8. message_id 策略
9. 网络与接入
10. SDK、MCP 与 WebUI
11. 限制与风险
12. 与 NapCat / LagrangeV2 的差异
13. 源码索引
14. 事实清单（速查）

---

## 1. 项目定位与版本
**结论**：SnowLuma 是"QQ 客户端的 TypeScript 互操作运行时"（`README.md:5`），产品形态"OneBot v11 · WebUI · SDK · MCP"（`README.md:7`）。架构前提是 **QQ 客户端必须先运行、先登录**——它不实现登录，也不承诺协议完整性边界，这是它与"独立协议端"最本质的区别。

| 项目 | 值 | 证据 |
| --- | --- | --- |
| 产品版本 | `2.4.2` | `package.json:4` |
| Node 引擎 | `^24.22.1 \|\| >=26.12.1`（更老 24.x / 25.x / 未修补 26.x 不支持） | `package.json:53-54`、`AGENTS.md:60` |
| 包管理器 | `pnpm@12.21.0` | `package.json:52` |
| README 声称 | Node.js 24+、pnpm **11.25.0** | `README.md:85-87` |
| 发行平台 | Windows x64、Linux x64 / arm64 | `README.md:27` |
| 应用入口 | `main()` → `BridgeManager` + `OneBotManager` + `HookManager` + WebUI | `packages/core/src/index.ts:52`、`:70`、`:72`、`:80` |
| WebUI 端口 | 默认 `5099` | `packages/core/src/index.ts:109` |
| 许可 | 源码可见、**非 OSI**：商业使用与公开发布修改版/衍生版需书面授权；二进制另受 EULA/PRIVACY；原生附加组件专有 | `README.md:94-99` |

> 两处文档漂移：`README.md:85` 写 pnpm 11.25.0，工程实际 `package.json:52` 为 `12.21.0`（CI 以 package.json 为准）；`packages/bridge/src/injector.ts` 有 darwin 分支（`listSnowlumaPipePidsSync` / `mojo.<pid>.control.sock`），但 `README.md:27` 发行平台未列 macOS——本文视其为"代码预留、未承诺"。

**三条路线中的位置**：

| 路线 | 代表 | 登录从哪来 | 协议兼容性来源 |
| --- | --- | --- | --- |
| 独立实现 NTQQ 协议 | LagrangeV2 一类 | 自己实现登录/签名 | 自己维护协议定义 |
| 注入官方客户端 | NapCat、**SnowLuma** | 借用已登录客户端会话 | 拦截客户端自身收发通道 |
| 外部模拟 | 早期 go-cqhttp 系 | 独立协议 | 独立协议 |

判据（缺 QQ 客户端即不成立）：枚举 QQ 主进程（`packages/bridge/src/injector.ts:81`）、`loadModuleManual` 注入原生库（`:112`）、账号身份来自登录库与 `nt_msg.db` 文件持有者（`packages/bridge/src/qq-account/detect.ts:42-45`）。

**与 NapCat / LagrangeV2 的可证关系**：`README.md:109` 原话"参考了 LagrangeV2 的协议定义与 NapCatQQ 的实现思路"。源码可见的只是**兼容痕迹**，非代码谱系：`streaming.ts:19` 的 `stream-action` 注释写为 NapCat-compatible；`to-notice.ts:199`、`:211` 的 `group_card`/`bot_offline` 注释写 "mirrors NapCat OB11*Event"；`msg-push/enums.ts:12-16` 注释写 "Ported from `lagrange-python`"。

---

## 2. 总体架构
**结论**：进程内四段流水线 + 两条控制旁路；边界刻意做硬（`AGENTS.md:103` 要求 "Keep parsing separate from effects"，`README.md:49-52` 强调"多个 QQ 账号可并行运行"）。

```mermaid
flowchart LR
    Q1["QQ NT 进程(每账号一个)"] --> H1["hook dll/so<br/>manual map"]
    H1 --> B2["pipe-watcher<br/>named pipe"]
    B1["injector"] --> H1
    B4["qq-account<br/>login.db + nt_msg.db"] --> B3["HookSession<br/>登录/心跳/健康"]
    B2 --> B3 --> C1["per-account Bridge<br/>connections + identity"]
    C1 --> P1["IncomingPacketPipeline<br/>cmd → parser"]
    P2["IdentityService"] --> P1
    P1 --> P3["QQEventVariant(26)"]
    P3 --> O1["CONVERTERS<br/>事件转换"]
    O1 --> O3["MessageStore(SQLite)"]
    O1 --> O4["OneBotNetworkManager"]
    O2["ACTION_REGISTRY<br/>动作编译/分发"] --> C1
    O4 --> N["WS 服务端 / WS 客户端(反向)<br/>HTTP 服务端(+SSE) / HTTP 上报"]
    N --> APP["应用 / SDK / MCP / WebUI"]
```

| 包 | 职责 | 边界要点 |
| --- | --- | --- |
| `packages/core` | 应用入口、per-account Bridge 编排、WebUI 后端、通知、发行装配 | `AGENTS.md:33`：bridge 管进程连通性，账号级 Bridge 在 core |
| `packages/bridge` | QQ 进程发现、本地账号/登录检测、Hook 会话、原生传输生命周期 | 不认识 OneBot |
| `packages/protocol` | 包解码、类型化 QQ 事件、身份解析、协议请求与媒体传输 | 不产生 OneBot JSON |
| `packages/onebot` | 动作校验分发、事件转换、消息存储、HTTP/WS 适配 | 不感知 QQ 包格式 |
| `packages/common` / `sqlite` / `proto-defs` / `proton` | 日志配置版本、异步 SQLite、类型化 schema、编译期 protobuf codec | 底层设施 |
| `packages/websocket` / `runtime` | 自研 WS 实现与原生绑定、发行清单与 launchers | 传输与打包 |
| `packages/webui` / `ui` / `sdk` / `mcp` | 管理台、发布组件、TS 客户端、MCP server 与生成的 action catalog | 消费 OneBot 能力 |

**多账号模型**：不是"一个运行时跑所有号"，而是每账号一条独立实例链——Bridge 层 `packages/core/src/bridge/manager.ts:14` 是 `Map<string, Bridge>`（键为 uin，另有 `pidToUin_` 反查）；OneBot 层 `packages/onebot/src/manager.ts:126` 的 `OneBotManager` 持 `instances = new Map<string, OneBotInstance>()`（`:127`）。每账号有独立消息库（`message-store.ts:968`）、身份库（`identity-service.ts:216`，`<dataRoot>/<uin>/snowluma_identity.db`）与配置 `config/onebot_<uin>.json`（`config.ts:106`、`:226`；缺省回落 `config/onebot.json`，`:24`）。因此"连接 ↔ 账号"是 1:N：一个 WebUI 管多个 Bridge，每个 Bridge 可挂多个 adapter，但 adapter 只归属一个账号实例。

**入站往返**：

| 步骤 | 动作 | 证据 |
| --- | --- | --- |
| 1 | 原生 Hook 经 named pipe 把客户端 SSO 包送到宿主进程 | `packages/bridge/src/qq-hook-client.ts:17-28` |
| 2 | 账号级 Bridge 交给 `IncomingPacketPipeline.process` | `packet-pipeline.ts:100` |
| 3 | 按 `serviceCmd` 找 `CmdParser` 数组，解析成 `QQEventVariant[]` | `packet-pipeline.ts:31`、`:77` |
| 4 | 需要身份前提的事件先刷新群成员/群列表 | `packet-pipeline.ts:472` |
| 5 | 群邀请额外富化申请信息 | `packet-pipeline.ts:501` |
| 6 | converter 翻成 OneBot JSON | `event-pipeline.ts:210` |
| 7 | 落库并分发给所有 adapter | `instance.ts:413`、`:463` |

**出站往返**：HTTP/WS 收到动作（含 `echo`，`http-server-adapter.ts:601`）→ `ApiHandler.handle` 进 trace 上下文（`api-handler.ts:262`）→ 未知动作 `1404`（`:317`）→ handler 解析消息段（`message-parser.ts:671`）→ 经 `bridge.apis.*` 发协议请求 → 封成 `{status, retcode, data, echo}`（`types.ts:176`、`:183`）。

**失败隔离**：`packet-pipeline.ts:108` 的 `processWithHandlers` 统计 `parserErrors`/`dispatchErrors`/`enrichmentFailures`，以 `packet_branch`/`packet_terminal` 结构化日志输出而不抛；`ApiHandler.handleInContext`（`api-handler.ts:295` 起）把所有异常收敛为 `BAD_REQUEST`/`ACTION_FAILED`；`network-manager.ts:67` 用 `operationTail` 把配置 reconcile FIFO 串行化，避免热重载中新旧 adapter 互相踩踏。

---

## 3. 原生会话接入
**结论**：四步——枚举 QQ 进程、manual-map 注入原生 hook 库、named pipe 收发序列化包、用本地数据库反推"进程 ↔ 账号"。不需要用户输密码，也不读内存 token。

**进程枚举**：`packages/bridge/src/injector.ts:81 listHookProcesses()` 是唯一入口，能力来自原生 addon：`getAllMainProcessAsync()`（枚举可注入主进程）、`loadModuleManualAsync(pid, dylibPath)`（manual map 加载）、`unloadModuleManualAsync(handle)`（卸载回收）、`getFileHoldersAsync(path)`（查文件持有者）、`getRuntimeIntegrityAsync()`（完整性自检）。非 darwin 走 `getAllMainProcessAsync()` 去重排序，darwin 走 `listSnowlumaPipePidsSync`。上层 `process-enumerator.ts` 的 `enumerate()` 返回 `HookProcessBaseInfo[] | null`，**null 表示本轮探测失败、保留旧集合**，避免一次抖动把所有会话判死。

**注入方式**：`injectHookProcess(pid)`（`injector.ts:112`）返回 `{ method:'loadModuleManual', handle }`，把 `snowluma-<platform>-<arch>.{dll|so}` 以 manual map（手工映射 PE/ELF，不落地、不走 `LoadLibrary`）注入目标进程。两个后果：注入物不产生磁盘文件，降低按路径被自检/杀软命中；卸载必须由 addon 用 handle 主动 unmap（`:129`），不能依赖引用计数。

**Named pipe 协议**（`packages/bridge/src/qq-hook-client.ts`）：

| 常量 | 值 | 行号 |
| --- | --- | --- |
| `PIPE_MAGIC` | `0x31504851`（"QHP1"） | `:17` |
| `PIPE_VERSION` | `1` | `:18` |
| `HEADER_SIZE` | 40 字节 | `:19` |
| `MAX_PIPE_BODY_BYTES` | 16 MiB | `:25` |
| `DEFAULT_ACK_TIMEOUT_MS` / `DEFAULT_REPLY_TIMEOUT_MS` | 5000 / 30000 | `:26`、`:27` |
| `PIPE_STATUS_CONNECTION_UNAVAILABLE` | `-39` | `:28` |

帧 = 40 字节固定头 + body；`PipeOp` 覆盖 `hello / sendRequest / sendAck / sendReply / error / recvPacket / loginState`。发送侧 `:408-410` 写 magic/version，接收侧 `:477` 校验，不匹配即断开，防止版本错配两端互发垃圾帧。对上层暴露的是 `hook-packet-client.ts:19 sendPacket`，前置门禁在 `:24`：`if (!this.client.isLoggedIn)` 直接报错——**所有出站请求依赖会话 logged-in 状态**，不靠超时兜底。

**账号识别（最有辨识度的设计）**：

| 步骤 | 做法 | 证据 |
| --- | --- | --- |
| 1 | 解密 `login.db` 的 `login_table`，读出 `uin`/`uid`/`nickname` | `qq-account/sqlcipher.ts:77`、`:107` |
| 2 | 换算数据库路径（覆盖两平台布局） | `qq-account/paths.ts:74`、`:85` |
| 3 | 查 `nt_msg.db` 持有者进程，且进程名过 `isQqProcessName` | `qq-account/detect.ts:42-45` |
| 4 | 产出 `{uin, uid, nickname, pid}` | 同上 |

Windows 为 `root/nt_qq/global/nt_db/login.db` 与 `root/<uin>/nt_qq/nt_db/nt_msg.db`；Linux 认 `root/global/nt_db/login.db` 与 `root/nt_qq/global/nt_db/login.db` 两种，账号目录名 `accountDirName(uid) = 'nt_qq_' + md5(hex(md5(uid)) + 'nt_kernel')`（`paths.ts:93`）。**为什么用 `nt_msg.db` 判 pid**：`login.db` 全局共享、所有 QQ 进程都会打开，`nt_msg.db` 每账号一份，持有者唯一对应该账号的登录进程。

**事件驱动而非周期探测**：`README.md:66` 明确承诺不做周期探测。`qq-account/watch.ts:7 watchAccountChangesForPids` 用 `fs.watch` 盯 `login.db` **所在目录**（250ms debounce），注释解释原因："Watch directories so replacing login.db or recreating its WAL keeps working"（SQLite 换文件/重建 WAL 时 inode 会变，盯文件会失效）。未载入进程不会被反复喂给 `getFileHoldersAsync`（Restart Manager 是重操作），重查由 WebUI `/api/processes/:pid/refresh`（`core/src/webui/server.ts:1937`）显式触发。

**会话健康状态机**（`hook-session.ts`）：`LOGIN_RECONCILE_INTERVAL_MS=3000`（`:21`）、`INITIAL_CONNECTION_TIMEOUT_MS=60000`（`:27`）、`QQ_RECV_HEARTBEAT_CMD='trpc.qq_new_tech.status_svc.StatusService.SsoHeartBeat'`（`:38`）、`RECEIVE_STALE_AFTER_MS=90000`（`:39`）、`RECEIVE_STALE_CONFIRM_MS=15000`（`:40`）。陈旧判定只对**非心跳包**计数（`:1275`），客户端空闲但心跳正常不会误判掉线。`PipeWatcher` 1.5s 轮询（`pipe-watcher.ts:7-8`，下限 250ms）发现 pipe 出现/消失/进程退出，向 `HookManager`（`:101`）发增量事件，auto-load 决策见 `:672 shouldAutoLoadPid`（最多 3 次）。

**取舍**：打包协议包（SnowLuma 选择）能覆盖客户端收发的全部包含旁路通知，但需跟随协议变更（`PkgType`/`QQEventVariant` 就是漂移面）、实现成本高；调客户端内部 API 接口相对稳定但能力受限。SnowLuma 选全量包 + 类型化解码，代价是必须自维护一份字段映射与版本适配。

---

## 4. 协议包 → 类型化 QQ 事件
**结论**："cmd → parser 注册表 + 联合类型事件"：每个服务命令可挂多个 parser，parser 是纯函数，把包翻成 `QQEventVariant[]`；pipeline 负责身份前提、富化、分发与失败计数。

```ts
// packages/protocol/src/packet-pipeline.ts:31
export type CmdParser = (pkt: PacketInfo, identity: IdentityService) => QQEventVariant[];

// packages/core/src/bridge/bridge.ts:80,83
registerCmd(MSG_PUSH_CMD, parseMsgPushOrThrow);   // trpc.msg.olpush.OlPushService.MsgPush
registerCmd(KICK_NT_CMD, parseKickNT);            // 被踢下线
```

`IncomingPacketPipeline` 内部是 `cmdHandlers_: Map<string, CmdParser[]>`（`packet-pipeline.ts:64`），允许一 cmd 多 parser。`MSG_PUSH_CMD` 定义在 `packages/protocol/src/msg-push/index.ts:40`，是绝大多数消息/通知的唯一入口，再按 `subCmd` 二次分派（decoder 目录 `packages/protocol/src/msg-push/decoders/`）。

```ts
// packages/protocol/src/msg-push/enums.ts:1-10
export enum PkgType {
    ForwardFakePrivateMessage = 9,  PrivateMessage = 166,
    GroupMessage = 82,              TempMessage = 141,
    Event0x210 = 528,               Event0x2DC = 732,
    PrivateRecordMessage = 208,     PrivateFileMessage = 529,
    GroupRequestInvitationNotice = 525, GroupRequestJoinNotice = 84,
}
```

群消息、私聊、临时会话、私聊文件/语音、群申请/邀请从这张表分流；`Event0x210`/`Event0x2DC` 是两条通用事件通道，承载成员变动、禁言、撤回等旁路通知。

**事件联合类型**：`packages/protocol/src/events.ts:614` 的 `QQEventVariant` 是协议层对外契约，共 26 个 kind：

| 类别 | kind（`events.ts` 行号） |
| --- | --- |
| 消息 | `friend_message`(:287)、`group_message`(:315)、`temp_message`(:331) |
| 成员/群 | `group_member_join`(:345)、`group_member_leave`(:363)、`group_mute`(:378)、`group_admin`(:386)、`group_card_change`(:526)、`group_title_change`(:538)、`group_name_change`(:549) |
| 撤回/戳/精华 | `friend_recall`(:393)、`group_recall`(:404)、`friend_poke`(:435)、`group_poke`(:447)、`group_essence`(:457)、`group_msg_emoji_like`(:482) |
| 申请/社交 | `friend_request`(:412)、`group_invite`(:420)、`friend_add`(:477)、`friend_profile_like`(:561) |
| 文件/其他 | `group_file_upload`(:467)、`ptt_trans_result`(:504)、`bot_offline`(:515)、`friend_input_status`(:573) |
| 内部同步 | `online_devices_changed`(:598)、`friend_remark_changed`(:608) |

最后两种没有 OneBot 对应物，只服务 Bridge 内部缓存与身份同步。

**身份解析**：协议里同时有 `uin`（数字账号）与 `uid`（字符串 ID，群内成员场景还会与成员卡片组合）。`identity-service.ts:129` 的 `IdentityService` 双向解析并**持久化缓存**：构造 `constructor(uin, dbPath, beforeOpen?)`（`:173`）、默认库 `<dataRoot>/<uin>/snowluma_identity.db`（`:216`）、`resolveUid(uin, groupId?)`（`:525`）、`resolveUin(uid, groupId?)`（`:572`）。持久化的意义：QQ 重启后 uid↔uin 不漂移，`message_id` 哈希与发送者字段才能稳定。

**富化**：两类事件需前置异步处理——① 依赖群成员信息的事件走 `dispatchAfterIdentityRefresh`（`packet-pipeline.ts:472`），先 `fetchGroupMemberList`/`fetchGroupList` 再以 `'enriched'` 来源分发（`:495`），操作者昵称、群名片等字段依赖这次刷新；② 群申请/邀请走 `dispatchGroupInvite`（`:501`），调 `resolveGroupJoinRequest(groupId, uid, subType, invitedUid)` 补齐理由、邀请人、flag——这是 `GROUP_REQUESTS.md` 中 `invitor_id`/`operator_uin` 等字段的来源。富化任务挂在 `enrichmentTasks`，全部 settle 后才结束该包处理。`WARN_EVENT_KINDS`（`packet-pipeline.ts:17`）列出"丢失会明显影响用户感知"的事件（撤回/退群/禁言/好友申请/群邀请），parser 返回空时额外告警（`:901`）。

---

## 5. OneBot 事件转换
**结论**：一张**编译期穷尽**的注册表 `CONVERTERS`——`QQEventVariant['kind']` 每一种都必须在表里，要么 converter、要么显式 `null`（内部事件）；新增 QQ 事件忘配 converter 直接编译失败。

```ts
// packages/onebot/src/event-converter/index.ts:57-63
export interface ConverterContext {
    selfId: number;
    imageUrlResolver: ... | null;
    mediaUrlResolver: ... | null;
    messageIdResolver: ... | null;
    mediaSegmentSink: ... | null;
}

// packages/onebot/src/event-converter/index.ts:79
export type ConverterRegistry = { [K in QQEventVariant['kind']]: ConverterFor<K> | null };
```

映射类型把 kind 与 converter 参数类型绑死（注释原文：total over union）；`convertEvent`（`:117-135`）只做一次 localized cast 恢复关联，不让 `any` 扩散。`ConverterContext` 的依赖各有分工：`selfId` 判断是否自己发出（决定 `message_sent`，`instance.ts:54` 的 `converterCtx`）；`imageUrlResolver`/`mediaUrlResolver` 产出可访问 URL；`messageIdResolver` 生成/反查 `message_id`（`instance.ts:156`）；`mediaSegmentSink` 是媒体段的副作用出口（下载/缓存），让纯转换不直接写盘（`to-segment.ts:95`）。

**CONVERTERS 分布**（`index.ts:81-115` 共 26 项，23 有 converter、3 显式 `null`）：

| 类别 | 数量 | 覆盖 |
| --- | --- | --- |
| 消息 | 3 | `friend_message`、`group_message`、`temp_message` |
| 通知 | 18 | 成员/禁言/管理员/撤回/戳/精华/文件/好友/名片/标题/群名/输入状态/表情回应/离线等 |
| 请求 | 2 | `friend_request`、`group_invite` |
| 内部（null） | 3 | `ptt_trans_result`（由 `fetch_ptt_text` 等待器关联）、`online_devices_changed`（Bridge 缓存）、`friend_remark_changed`（身份同步） |

**消息事件字段映射**（`to-message.ts`：`convertPrivateMessage`:28、`convertFriendMessage`:103、`convertTempMessage`:110、`convertGroupMessage`:114）：

| OneBot 字段 | 来源 | 备注 |
| --- | --- | --- |
| `post_type` | 私聊自己发出 → `message_sent`；否则 `message` | `to-message.ts:28` |
| `message_type` / `sub_type` | 私聊 `private`（`friend`/`group`）；群 `group`（`normal`） | — |
| `message_id` | `applyMessageIdResolver(...)` 结果 | 第 8 节 |
| `message_seq` | 私聊优先 `ntMsgSeq`，群用 `msgSeq` | `:40-42` 注释：私聊两方向都是 conversation-wide 的 ntMsgSeq |
| `user_id` / `sender` | `senderUin`；`{user_id, nickname, sex:'unknown', age:0}`（`:66`） | 群消息额外带名片字段 |
| `message` / `raw_message` | `elementsToOneBotSegments(...)`；`segmentsToRawMessage(segments)` | 数组/字符串由 `messageFormat` 决定 |
| `font` / `target_id` / `auto_reply` | `0`；自己发出的私聊带目标；`autoReply` | 便于应用区分 |

**通知映射**（`to-notice.ts` 共 300 行、18 种通知；`notice_type` 去重 13 个值）：

| QQ 事件 | `notice_type` | `sub_type` | 行号 |
| --- | --- | --- | --- |
| `group_member_join` | `group_increase` | `approve`/`invite` | `:27` |
| `group_member_leave` | `group_decrease` | `leave`/`kick` | `:43` |
| `group_mute` | `group_ban` | `duration>0 ? ban : lift_ban` | `:69` |
| `group_admin` | `group_admin` | `set`/`unset` | `:80` |
| `friend_poke` / `group_poke` | `notify` | `poke` | `:128`/`:141` |
| `group_file_upload` | `group_upload` | — | `:178` |
| `friend_add` | `friend_add` | — | `:192` |
| `group_card_change` | `group_card` | — | `:199` |
| `bot_offline` | `bot_offline` | — | `:211` |
| `friend_profile_like` | `notify` | `profile_like` | `:222` |
| `group_title_change` | `notify` | `title` | `:237` |
| `group_name_change` | `notify` | `group_name` | `:252` |
| `friend_input_status` | `notify` | `input_status` | `:264` |
| `friend_recall` / `group_recall` | 同名 | — | — |
| `group_essence` | `essence` | `add`/`delete` | — |
| `group_msg_emoji_like` | `group_msg_emoji_like` | `add`/`remove` | — |

`group_card`、`bot_offline`、`group_msg_emoji_like` 与 `notify` 下的 `profile_like`/`title`/`group_name`/`input_status` **不是 OneBot v11 原版**，而是对齐 NapCat 生态的扩展（注释直接写 `mirrors NapCat ...`）。

**请求映射**（`to-request.ts` 仅 29 行）：`friend_request` → `request_type:'friend'`（`:9`）；`group_invite` → `request_type:'group'`，`sub_type = event.subType || 'invite'`（`:18`）。

**事件管线的额外处理**（`event-pipeline.ts`）：① 26 kind 全订阅（`EVENT_PIPELINE`，`:483-517`），消息三类、撤回、表情回应、语音转写走专用 handler，其余 `convertOnly`，`online_devices_changed`/`friend_remark_changed` 标 `drop:true`；② 撤回墓碑过滤——`friend_message` 到达先查 `isFriendMessageRecalled`；③ 引用目标回填 `backfillReplyTarget`（失败不阻断）；④ 自发送 echo 去重——`self-sent-event.ts:3` 的 `SELF_SENT_ECHO_WINDOW_MS=120_000`，`:10 sameSelfSentMessage` 用 `message_id + message_seq + 会话 + 时间窗` 比对（注释提示哈希是 signed int32 可能碰撞），`instance.ts:424` 再抑制一次；⑤ 自消息投递开关——`event-filter.ts:38 pickDispatchJson` 在"自消息且未开 `reportSelfMessage`"时返回 null，该 adapter 完全不投递。

**元事件**：`meta_event/lifecycle`（`connect`/`enable`/`disable`，`instance.ts:794`）、`meta_event/heartbeat`（30s 定时器并 `unref()`，`:804-820`、`:91`）、`notice/bot_status`（`instance.ts:827`）。`lifecycle.status` 不是写死的：`good: online && bridge.receiveHealthy`（`:794`）——"连接在 + 最近还在收包"才算 good。

---

## 6. 动作处理
**结论**：三段式——声明式 spec（`ACTION_GROUPS`）→ 编译注册表（`ACTION_REGISTRY`）→ 按账号上下文绑定 handler（`registry.bind`）。运行期 `ApiHandler` 只做查表、校验、分发；错误统一收敛，未知动作统一 `1404`。

```ts
// packages/onebot/src/actions/index.ts:148
export function compileActionRegistry(groups: readonly ActionGroup[], rawReservations: ...): CompiledActionRegistry

// packages/onebot/src/actions/index.ts:289
export const ACTION_GROUPS: readonly ActionGroup[] = [...]

// packages/onebot/src/actions/index.ts:307-313
export const RAW_ACTION_RESERVATIONS = [...];
export const ACTION_REGISTRY = compileActionRegistry(ACTION_GROUPS, RAW_ACTION_RESERVATIONS);
```

编译期三件校验：canonical 名非空；`describe()` 暴露的 `name/aliases/stream` 与 spec 一致（`validateSpecProjection`）；用 `claim()` 在 `canonical`/`alias`/`raw` 三命名空间查冲突。**模块被 import 那一刻注册表就编译完成**（`:313`），没有运行期动态注册，动作名冲突在启动期暴露。

**动作规模**（口径 catalog.json）：声明式动作 222、可执行名 227（含 5 个动作的别名，另 `.handle_quick_operation_async` 与 `.handle_quick_operation` 同 canonical）、流式动作 5、只读 91。按分类：扩展 115、空间 29、群管理 24、群文件 12、群相册 9、群信息 7、消息 6、流式接口 6、信息 5、系统表情 4、好友 3、请求 2。别名：`fetch_ptt_text`→`get_ptt_text`/`get_record_text`、`get_rkey`→`nc_get_rkey`、`ocr_image`→`.ocr_image`、`send_packet`→`.send_packet`、`set_group_sign`→`send_group_sign`。

**action-kit：动作即数据**——`f.*` 字段构造器（`action-kit.ts:304`）类型安全地写 `JsonSchema`；`defineAction`（`:764`）普通动作；`defineStreamAction`（`:883`）多帧流式；`groupAction`/`groupUserAction`（`:942`/`:953`）群/用户参数模板；`CrossFieldRule` 校验"二选一/互斥"。数据化带来三个收益：`action-docs.ts:19 collectActionDocs` 反射出文档、`packages/mcp` 用同一份 spec 生成 catalog、WebUI `/api/debug/actions` 列出清单。

**分发链**：

```mermaid
sequenceDiagram
    participant App as 应用(HTTP/WS)
    participant Api as ApiHandler
    participant Reg as BoundAction
    participant Bridge as Bridge.apis
    App->>Api: handle(action, params, echo)
    Api->>Api: handleInContext(trace)
    alt 动作不存在
        Api-->>App: {status:'failed', retcode:1404}
    else 已注册
        Api->>Reg: run(params, sink?)
        Reg->>Bridge: bridge.apis.<area>.<method>()
        Bridge-->>Reg: 结果
        Reg-->>Api: ApiResponse
        Api-->>App: {status, retcode, data, echo}
    end
```

| 环节 | 行为 | 行号（`api-handler.ts`） |
| --- | --- | --- |
| 构造 | `new ApiHandler(context, uin?, registry = ACTION_REGISTRY)` | `:201` |
| 绑定 | `registry.bind(context, this, rawFactories)` | `:228` |
| 关闸 | `quiesce()` 后 `acceptingActions=false`，新动作 `ACTION_FAILED` + "OneBot instance is shutting down" | `:186`、`:253` |
| 入口 | `handle() = runWithTraceRequest(handleInContext)` | `:262` |
| 未知动作 | `RETCODE.UNKNOWN_ACTION`（1404） | `:317` |
| 错误缝 | `MessageElementValidationError→BAD_REQUEST(1400)`；其余 `ACTION_FAILED(100)`；流式中断 cancelled | `:295` 起 |
| 观测 | `setObserver` 每次动作后通知 WebUI debug stream | `:194` |

响应统一 `{status, retcode, data, message, wording, echo}`；retcode 常量在 `types.ts:176`：`ACTION_FAILED=100`、`INTERNAL_ERROR=1200`、`BAD_REQUEST=1400`、`UNKNOWN_ACTION=1404`；成功响应由 `okResponse`（`:183`）构造。

**流式动作**不是"多次 HTTP 调用"，而是**一条请求 + 多帧响应**：标记 `STREAM_MARK='stream-action'`（`streaming.ts:19`）；状态枚举 `Stream/Response/Reset/Error`；中间帧 `{status:'ok', retcode:0, data, message:'', wording:'', stream:'stream-action', echo?}`（`:62 wrapStreamFrame`）；终止帧 `wrapStreamTerminal`，失败时 `data={type:'error', data_type:'error'}`（`:88`）；分类 `isStreamAction = handlers.get(action)?.kind === 'stream'`（`api-handler.ts:233`）；提交 `processStreamRequest(rawRequest, emit, isAlive)`（`:449`）；非流式兜底只 emit 一帧（`:473`）；双帧 `:490`、`:494`；传输侧据 `isStreamAction` 切 chunked（`http-server-adapter.ts:590`）。5 个流式动作：`upload_file_stream`、`download_file_stream`、`download_file_image_stream`、`download_file_record_stream`、`test_download_stream`。

**扩展/非标动作**：`actions/extended.ts` 的 `send_like`(:560)、`friend_poke`(:587)、`group_poke`(:614)、`send_poke`(:636)、`set_essence_msg`(:669)、`set_group_reaction`(:801)、`add_custom_face`(:885)、`upload_forward_msg`(:1402)；`actions/qzone.ts` 的 `get_qzone_profile`(:40)、`send_qzone_msg`(:357)、`like_qzone`(:521)、`comment_qzone`(:590)；`actions/group-album.ts` 的 `get_group_album_list`(:103)、`upload_image_to_qun_album`(:226)、`do_group_album_comment`(:336)；另有 `actions/system-face.ts`（系统表情目录）、`actions/group-file.ts`（群文件）。`upload_forward_msg` 与 `upload_foward_msg`（拼写错误被保留为历史名，`extended.ts:1480`）并存，是扩展动作演进留下兼容名的典型样本。

**Quick Operation（raw 动作）**：`RAW_ACTION_RESERVATIONS`（`actions/index.ts:307`）放"运行时才能确定参数形状"的动作，如 `.handle_quick_operation`（`:305`）。factory 不提前绑定，而在 `ApiHandler` 构造时动态 `import('./network/quick-operation')` 后执行 `executeQuickOperation(opContext, operation, api)`（`api-handler.ts:216-228`）；构造期硬校验 raw reservation 的 canonical 必须是 `HANDLE_QUICK_OPERATION_ACTION`，否则抛错——防止未来新增 raw 动作却没写 factory。

---

## 7. 消息段映射
**结论**：一张**双向 codec 表** `ELEMENT_CODECS`——键同时是接收方向的 `element.type` 与发送方向的段 `type`，每个 codec 提供收发两个方向；收/发共享同一份类型认知，避免两套映射漂移。

**接收方向**（`element-codecs.ts`）：

| QQ 元素 | OneBot 段 | 备注 | 行号 |
| --- | --- | --- | --- |
| `text` | `text` | — | `:175` |
| `face` / `mface` | `face` / `mface` | 小黄脸 / 市场表情 | `:189`/`:119` |
| `at` | `at` | `targetUin=0` 或 `qq='all'` → `@全体成员` | `:257` |
| `reply` | `reply` | `data.id` 为字符串化 `message_id` | `:314` |
| `image`/`record`/`video` | 同名 | URL 由 resolver 提供 | `:411`/`:448`/`:479` |
| `json` / `xml` | `json` / `xml` | 内容放 `data.data`（字符串）/ 卡片 XML | `:498`/`:526` |
| `file` / `poke` / `flash_file` | 同名 | 文件 / 戳一戳 / 闪照 | `:551`/`:655`/`:679` |
| `forward` | `forward` | 合并转发 | `:693` |
| `markdown` | `markdown`（可降级 `text`） | 见下文 | `:708` |
| `inline_keyboard` | `inline_keyboard` | 按钮卡片 | `:723` |

> 关于 `ark` / `share`：`ELEMENT_CODECS` 键集合里**没有**独立 `ark`/`share` 段；QQ 分享卡片以 `json`/`xml`/`markdown` 三类元素出现，接收侧统一落到这三种段，集成时不要假设存在 `ark` 段。

`to-segment.ts:12 elementsToOneBotSegments(ctx, elements, isGroup, sessionId, opts?)` 在 codec 之外多做三件事：`reply` 段特殊处理（`:45`、`:63`，可回调 resolver 与引用预览）、媒体段走 `mediaSegmentSink`（`:95`）、`markdown` 有纯文本时降级 `text`（`:106`）。未知元素不丢弃：查不到 codec 时 fallback `{type: element.type, data: {}}` 并 warn，事件仍能到应用。

**发送方向**入口 `message-parser.ts:671`：

```ts
export async function parseMessage(
    message: unknown, autoEscape: boolean, options?: ParseMessageOptions,
): Promise<MessageElement[]>
```

输入三种合法形态：CQ 码字符串（`autoEscape=false`，正则 `:57`）、普通字符串（`autoEscape=true` → 单 text）、消息段数组（每项必须是"有非空 `type` 字符串的对象"）。空格段被当"显式空 text 占位符"忽略，空数组报错；单段转换在 `:405 segmentToElement(type, data, options)`，失败抛 `MessageElementValidationError`，最终翻成 `BAD_REQUEST`。收发差异：接收元素含客户端内部结构（`uid`、`elements` 等）而段是精简字段；发送段只允许 OneBot 语义字段（`reply` 需 `message_id`、媒体段需可上传源）；`parseForwardReply`（`:353`）构造 `replyElements` 做内联预览。

**JSON 段兼容规则**（`README.md:82`）：`{type:'json', data:{data:'{...}'}}` 标准写法、`{type:'json', data:{data:{...}}}`（对象非数组）、`{type:'json', data:'{...}'}` 段简写均接受；`data` 必填且最终内容必须是 JSON **对象**。接收方向 codec（`element-codecs.ts:498`）把 QQ 元素 `text` 原样放进 `data.data` 字符串，不二次序列化。

**引用（reply）**：`REPLIES.md` 规则——`reply` 段用**非零 signed `message_id`**（负值合法）；私聊引用可能只带 sender-local seq，需按"会话 + 方向 + 时间 + 引用文本"核对；群引用用 group-seq；**未解析时不猜 id**，省略 reply 段并 warn。`reply-preview.ts:36 elementsToReplyPreview` 把被引消息压成纯展示元素（labels 表 `:4`：`image '[图片]'`、`record '[语音]'`、`video '[视频]'`、`file '[文件]'`、`forward '[聊天记录]'`、`json/xml '[卡片]'`、`markdown '[Markdown]'`），注释说明设计意图：quote 只携带展示文本，**媒体不为了预览再上传一次**。`private-quote.ts:6-7` 给私聊引用容差：`PRIVATE_QUOTE_MAX_DRIFT_SECONDS=30`，时间窗 `[0,5,30]` 秒逐级放宽（两侧时钟/seq 不完全一致）。发送侧 `parseForwardReply`（`message-parser.ts:353`）给 `reply` 段的 `qq/time/seq` 提供默认值，注释提示 synthetic quote 需正数 `origSeqs` 才有内联预览。

**合并转发、Markdown 与媒体**：forward 走 `element-codecs.ts:693`，`to-segment.ts:66` 对节点内元素递归调用自身（节点可再套 forward）；节点结构见 `events.ts:239 ForwardNodePayload`（`userUin`、`nickname`、`elements`、`time`、`msgId`、`msgSeq`、`groupId`、`senderCard`、`messageType`，注释提到嵌套 forward 需 `uploadForwardNodes`），应用也可先调 `upload_forward_msg`（`extended.ts:1402`）上传后再发。markdown 在 `element-codecs.ts:708` 与 `to-segment.ts:106` 两处都"有纯文本就降级 text"，因为很多 OneBot 客户端不认识 `markdown` 段，直传会变空白。媒体发送先上传再发消息：HIGHWAY 覆盖图片/语音/视频/文件，视频并发 `videoUploadConcurrency`（`config/snowluma.json`，1/2/3/4，默认 1；≤2MiB 单连接），超时由 `SNOWLUMA_HIGHWAY_UPLOAD_IDLE_TIMEOUT_MS`（默认 30000）与 `SNOWLUMA_HIGHWAY_UPLOAD_TIMEOUT_MS`（默认 1800000）控制（`protocol/HIGHWAY_UPLOADS.md`）；群文件默认永久空间，仅容量/数量到上限才降级临时存储，且临时路径只允许纯文件或图片段（`GROUP_FILES.md`）。

---

## 8. message_id 策略
**结论**：`message_id` **不是 QQ 原始 seq**，而是由 `(seq, 会话, 事件命名空间)` 哈希出的 signed int32，同时用 SQLite 建反查索引。好处是重启后可复算同一值；代价是**可能碰撞**，关键路径都留了"seq + 会话"的二次校验。

```ts
// packages/onebot/src/message-id.ts:18
// hashMessageIdInt32(sequence, sessionId, eventName)
sha1(`${sequence}:${sessionId}:${eventName}`).readInt32BE(0)  // 为 0 时改成 1
```

命名空间（`message-id.ts:3-8`）：`GROUP_MESSAGE_EVENT='group_message'`、`PRIVATE_MESSAGE_EVENT='private_message'`（回显，非 authoritative seq）、`PRIVATE_SENT_MESSAGE_EVENT='private_message_sent'`、`PRIVATE_NT_MESSAGE_EVENT='private_message_nt'`（私聊 canonical nt seq）。`privateMessageEventName(sentBySelf, hasNtSequence)`（`:10`）在四者中选一；`message-id-resolver.ts` 生成前把 `sent` 名归一为 `PRIVATE_NT_MESSAGE_EVENT`，保证同一条消息无论走哪条路径都得到同一 id。**必须带命名空间**：QQ 的 seq 是每会话一条计数器，群 `msgSeq` 与私聊 `ntMsgSeq` 不在同一空间；再加"是否自己发出"的区分可避免撞号。负数结果合法——`AGENTS.md` 明确 `message_id` 是"非零 signed int32"。

**私聊引用的特殊路径**：`message-id-resolver.ts:11 createMessageIdResolver(store)` 的顺序是——① 私聊 + 有 timestamp + eventName 属 `private_message`/`private_message_sent` 时先查库 `store.resolvePrivateReplyMessageId(sessionId, sequence, isSent, timestamp, replyElements, excludedMessage)`（`message-store.ts:654`）；② 命中返回库里的 id；③ **未命中返回 0**，由 live pipeline 拉历史再补，而不是临时编一个 id。"宁可返回 0 也不猜"与 `REPLIES.md` 一致。

**存储 schema**（`message-store.ts:968`）：`message_hash INTEGER PRIMARY KEY`（哈希后的 id）、`is_group`/`session_id`、`sequence`/`sequence_authoritative`（QQ 原始 seq；是否可回传客户端，默认 1）、`event_name`（命名空间，参与复算）、`client_sequence`/`private_direction`/`random`（私聊引用核对）、`timestamp`（引用时间窗）、`data TEXT`（OneBot JSON 快照）、`classification_version`（迁移版本）。另有 `private_recall_tombstones(session_id, client_sequence, private_direction, recalled_at)` 记录私聊撤回（`recordPrivateRecall:834`、`isPrivateMessageRecalled:894`），因为撤回后历史接口未必查得到。`sequence_authoritative` 的意义在 `types.ts:168 hasAuthoritativeSequence`：只有 `true` 且正整数才允许把 seq 回传 QQ（如撤回），非权威 seq 不参与协议请求。schema 变更走独立 worker：`message-store-migration.ts:320` 建目标表、`:462` 建状态表，`message-store-migration-worker.ts:10` 定义 `MESSAGE_STORE_WORKER_KIND='snowluma-message-store-migration'`、`:40` 通过 `worker_threads` 的 `port.postMessage` 上报进度，不阻塞主线程。

**反查与稳定性**：`get_msg` 走 `message_id → findEvent` 取 `data` 快照、未命中告警（`actions/message.ts:205`、`message-store.ts:514`）；私聊 id 反查 `findPrivateMessageId`（`:617`）；引用反查 `resolvePrivateReplyMessageId`（`:654`）；撤回写墓碑（`:834`）；`delete_msg` 先查 meta 拿 seq/peer 再走协议（`actions/message.ts:251`）；历史列表 `listSessionEvents`（`:716`）。稳定性：同消息重启后再收到 ✅（哈希输入可复算）；同消息经不同路径 ✅（eventName 归一 + `self-sent-event.ts` 窗口比对）；私聊引用 ⚠️ 依赖库（未命中返回 0，需历史补齐）；极端哈希碰撞 ⚠️ 已知风险（signed int32 空间有限，`self-sent-event.ts:10` 注释明确提示，故用多字段比对）。

**临时会话**：`temp-session-store.ts:10` 定义 `TEMP_SESSION_TTL_MS = 7 * 24 * 60 * 60 * 1000`（7 天），键 `${userUin}:${groupUin}`；记录只在**接收路径**写入、在**发送路径**读取，用于把群临时会话发出的消息正确归类；`groupUin <= 0` 时 no-op，并有 sweep 防无界增长。

---

## 9. 网络与接入
**结论**：一个账号实例可同时挂四类 adapter；配置是"期望态声明 + FIFO reconcile"，热更新不会出现两套 adapter 同时对外服务。

| 类型 | 配置键 | 方向 | 关键事实 |
| --- | --- | --- | --- |
| WS 服务端 | `wsServers` | 应用连入 | `role: Api/Event/Universal`；帧上限默认 100 MiB（`types.ts:46`） |
| WS 客户端 | `wsClients` | 出站反连 | `reconnectIntervalMs`；`Authorization: Bearer <token>`（`ws-client-adapter.ts:169`） |
| HTTP 服务端 | `httpServers` | 应用 POST | `POST <path>/<action>`；`enableWebSocket`/`enableSse` 可选 |
| HTTP 上报 | `httpClients` | 出站上报 | 超时默认 5000ms；可选 `X-Signature` HMAC-SHA1 |

嵌套结构见 `types.ts:91-94` 的 `OneBotNetworks{httpServers, httpClients, wsServers, wsClients}`。

**鉴权**：`network/utils.ts:12 isAuthorized` 是统一入口，三条规则——无 token 直接放行；`Authorization: Bearer <token>` 或裸 `Authorization: <token>`（裸 token 需 `allowRawToken`，为 Stapxs QQ Lite 这类客户端保留）；URL 查询参数 `access_token`。WS 升级前先鉴权，失败 `1008 invalid access token`（`ws-server-connections.ts:135`、`:153`）；token 变化主动断开全部连接（`:106`，`1008 access token changed`）。WebUI 侧另有 `onebot-token-policy.ts` 的 `OneBotAccessTokenPolicyError`，禁止入站 adapter 在"绑定非 loopback"或"身份变化"时复用旧 token——CHANGELOG 里"反向代理认证"修复的落点。

**SSE**（`packages/onebot/HTTP_SSE.md`）：`httpServers[].enableSse === true`（默认 false）后 `GET <path>/_events?access_token=<token>`；帧是普通未命名 `data:`（内容即 OneBot JSON）；每 15s 发 `: ping` 注释行（不是事件）；浏览器重连 3s，服务端支持 `Last-Event-ID` 重放其后事件；每 adapter 内存保留最多 256 事件 / 8 MiB，每客户端待发上限 8 MiB，过慢读取者被断开；无效游标 400，过期/未来/外来游标 409 并附说明、**不静默降级**；重启、关闭、轮换 token、改 report 策略、禁用 SSE 都会作废事件 id；响应头 `text/event-stream`、`Cache-Control: no-cache, no-transform`、`X-Accel-Buffering: no`；不添加 CORS。入口 `http-server-adapter.ts:416`（`action === '_events'`）、`:421`（未开启 SSE 时拒绝）。

**心跳**三套各管一段：WS 连接级 `HEARTBEAT_INTERVAL_MS=30_000`、`HEARTBEAT_MAX_MISSED=2`、判死 `(30s×3)=90s`（`ws-server-connections.ts:28-30`）；OneBot 事件级 `meta_event/heartbeat` 30s（`instance.ts:804-820`）；Hook 层 `RECEIVE_STALE_AFTER_MS=90s`（`hook-session.ts:39`）。

**配置管理**：`network-manager.ts:67` 的 `OneBotNetworkManager` 持 adapter `Map`，用 `operationTail` 串行应用变更、`register` 拒绝重名；配置校验在 `config.ts:668 assertValidOneBotConfig`，导入/恢复还有字段白名单（`config.ts:380-420`）防止备份文件灌入陌生键；WebUI `/api/config/:uin`（`server.ts:1941`、`:1955`）是主要入口，保存响应含 `config / saved / applied / online / errors / message`，前端据此区分"写盘成功"与"生效成功"；`/api/connections`（`:1761`）与 `/api/state/stream`（`:1783`）提供连接/账号状态实时视图。出站上报签名（`http-post-adapter.ts:101`）：`headers['X-Signature'] = computeHmacSha1(config.accessToken, payload)`；`:79` 注释解释坑——reconcile 可能替换 config，签名必须基于**事件发送时的 config epoch**，否则"旧 token 签新 URL"。

---

## 10. SDK、MCP 与 WebUI
**结论**：三者是同一套 OneBot 能力的三种消费界面（SDK 给 TS 程序、MCP 给 Agent、WebUI 给人），都不绕过 OneBot 层。

**SDK**（`packages/sdk/README.md:1` 定位为"OneBot HTTP / WebSocket 客户端、事件中间件、命令匹配和消息链式构造器"）：

| 子模块 | 能力 | 文档 |
| --- | --- | --- |
| HTTP Client | `SnowLumaHttpClient({baseUrl, accessToken, requestTimeoutMs})`，`getLoginInfo`/`sendGroupMessage`/`sendPrivateMessage` | `:54` |
| WS Client | `SnowLumaWebSocketClient({url, accessToken, reconnect})`，用 `echo` 关联响应、无 `echo` 视作事件 | `:75` |
| 中间件/命令 | `bot.use`、`bot.command('echo')`、`bot.when`、`ctx.reply`/`ctx.approve` | `:106` |
| 消息构造器 | `message`/`text`/`at`/`quote` | `:294` |
| 媒体 | `sendGroupImage/Record/Video/File`，支持 Buffer/Blob/ReadableStream/AsyncIterable | `sdk/MESSAGING.md` |
| 流式 | `uploadFileStream`/`downloadFileStream`，默认 chunk 64 KiB | `sdk/STREAMING.md` |
| 反向 WS | `createReverseWebSocketServer(...)`（`@snowluma/sdk/node`） | `sdk/REVERSE_WEBSOCKET.md` |

```ts
import { SnowLumaWebSocketClient } from '@snowluma/sdk';

const bot = new SnowLumaWebSocketClient({
    url: 'ws://127.0.0.1:3001', accessToken: '<token>', reconnect: true,
});
bot.onGroupMessage(async (ctx) => {
    if (ctx.message.raw_message.includes('ping')) await ctx.reply('pong');
});
```

反向 WS 用法是把 SDK 当服务端、让 SnowLuma 的 `networks.wsClients` 连进来：`createReverseWebSocketServer({host, port, path, accessToken, selfIds})`，连接对象给 `{selfId, canCallActions, canReceiveEvents}`；认证接受 Bearer 或 `access_token` query，空 token 不校验，但**账号与 role 头必填**，默认只绑 loopback。

**MCP**：`packages/mcp` 把 222 个动作变成 Agent 可检索、可调用的工具。`docs` 模式（默认只读）：`list_actions`/`get_action`/`search_actions`/`list_categories`，资源 `snowluma://onebot/actions`；`execution` 模式（opt-in）：`query_action`（只读）与 `invoke_action`（任意动作，仅 write 模式）。关键 env：`SNOWLUMA_MCP_ENDPOINT`（默认空=docs-only）、`SNOWLUMA_MCP_MODE`（给 endpoint 时默认 `read`，可 `docs|read|write`）、`SNOWLUMA_MCP_TIMEOUT_MS`（30000）、`SNOWLUMA_MCP_MAX_STREAM_BYTES`（4 GiB）。安全设计：`invoke_action` 标 `destructiveHint + openWorldHint`；用 `query_action` 调写操作会被明确拒绝并提示改用 `invoke_action`（`mcp/src/tools.ts:290`）；`execution:{input_file}` 只对 `upload_file_stream` 生效且不转发下游。目录同步：`mcp/scripts/gen-catalog.test.ts` 在 vitest 里调用 `packages/onebot/src/action-docs.ts:19 collectActionDocs` 与 `:30 collectCategories` 反射生成 `src/generated/catalog.ts`+`catalog.json`——**任何动作增删都会让测试失败并强制重新生成**，这就是"目录永不漂移"的机制。

**WebUI**（默认 5099，`core/src/index.ts:109`，Vite + React）：对集成者有用的端点——`/api/status`、`/api/system`（`:1286`、`:1338`）、`/api/config/:uin`（`:1941`、`:1955`）、`/api/connections`（`:1761`）、`/api/state/stream` 与 `/api/logs/stream`（`:1783`、`:1875`）、`/api/debug/actions`/`invoke`/`invoke-stream`（`:1611`、`:1617`、`:1660`）、`/api/processes/:pid/load`/`unload`（`:1929`、`:1933`）。安全面：密码策略（`webui/auth.ts:57`）、TOTP（`:978` 起）、备份恢复（`:1537`/`:1564`，版本 1、解码上限 32MiB）、可信代理（`client-ip.ts:4` 的 `none/loopback/all/ip-list`），以及"JSON 端点必须返回对象"的前端契约。

---

## 11. 限制与风险

| 风险 | 具体表现 | 依据 |
| --- | --- | --- |
| 客户端版本耦合 | `PkgType`/`QQEventVariant`/元素类型随 QQ NT 版本变化，升级可能让 parser 静默产出空事件 | `msg-push/enums.ts`、`protocol/events.ts:614` |
| 注入风险 | manual-map 注入是最大不确定性；失败处理主要靠 60s 连接超时与最多 3 次自动重载 | `injector.ts:112`、`hook-manager.ts:672` |
| 许可限制 | 非商业使用；商业与公开发布衍生版需书面授权；二进制另受 EULA/PRIVACY | `README.md:94-99` |
| 文档链接失效 | README 的 Releases/Issues/文档站/Docker/npm 链接全部失效，本地源码是唯一可靠来源 | `README.md:9` |
| 在线更新默认关闭 | 仓库私有，`gate.ts` 唯一开关，仅 `SNOWLUMA_UPDATE_CHECK=1` 开启 | `AGENTS.md:39`、`core/src/update/gate.ts:23` |
| 文档漂移 | README 写 pnpm 11.25.0 vs 实际 12.21.0；平台表未列 darwin 但代码有 darwin 分支 | `README.md:85`、`package.json:52`、`injector.ts` |
| 哈希碰撞 | message_id 是 signed int32，理论上会碰撞，靠 seq/会话二次校验兜底 | `message-id.ts:18`、`self-sent-event.ts:10` |
| 非标扩展不可移植 | `group_card`/`bot_offline`/`qzone`/`group-album` 不属于 OneBot v11 | `to-notice.ts:199`、`actions/qzone.ts` |

---

## 12. 与 NapCat / LagrangeV2 的差异（源码事实）

| 维度 | SnowLuma | NapCat | LagrangeV2 |
| --- | --- | --- | --- |
| 路线 | 注入官方客户端 + 包级解码 | 注入官方客户端 | 独立实现 NTQQ 协议 |
| 运行时 | TypeScript 运行时 + 原生 hook 库（manual map） | 以 TypeScript 为主（运行在 QQ 自带 Electron 内） | C#/.NET（`Lagrange.Core`，见 08 篇） |
| 登录来源 | 复用客户端登录态（login.db 识别，不存 token） | 复用客户端登录态 | 自己登录 |
| 动作规模 | 222 个声明式动作 / 12 分类，含 qzone、群相册、系统表情 | 以社区插件生态扩展 | 标准 + 少量扩展 |
| 事件模型 | `QQEventVariant` 26 kind → `CONVERTERS` 穷尽映射 | 自有模型 → OB11 | 自有模型 → OB11 |
| message_id | `sha1(seq:session:event).readInt32BE` 的 signed int32 + SQLite 反查 | 自有策略 | 自有策略 |
| 流式动作 | 5 个，帧带 `stream-action`（显式对齐 NapCat） | 有同类约定 | 以标准动作为主 |
| 管理面 | 内置 WebUI（配置/日志/进程/调试/备份/TOTP） | 有 WebUI | 一般无内置 WebUI |

边界说明：NapCat/LagrangeV2 两列只写**与本仓库源码可对照的差异点**（`streaming.ts:19` 的兼容标记、`msg-push/enums.ts` 的 lagrange-python 移植注释、`README.md:109` 的鸣谢），不推断对方内部实现。

---

## 13. 源码索引

| 主题 | 文件:行号 | 说明 |
| --- | --- | --- |
| 应用入口 | `packages/core/src/index.ts:52` | 编排 Bridge/OneBot/Hook/WebUI |
| 账号级 Bridge | `packages/core/src/bridge/bridge.ts:80` | cmd 注册、apis hub、events |
| 多账号管理 | `packages/core/src/bridge/manager.ts:14` | `Map<string, Bridge>` |
| 进程枚举/注入 | `packages/bridge/src/injector.ts:81`、`:112` | listHookProcesses / injectHookProcess |
| 管道协议 | `packages/bridge/src/qq-hook-client.ts:17` | 帧常量、PipeOp |
| 账号识别 | `packages/bridge/src/qq-account/detect.ts:42` | login.db + nt_msg.db holder |
| 路径换算/监听 | `packages/bridge/src/qq-account/paths.ts:74`、`watch.ts:7` | 两平台布局 + fs.watch |
| 会话状态机 | `packages/bridge/src/hook-session.ts:21` | 超时/心跳/陈旧判定 |
| 包管线 | `packages/protocol/src/packet-pipeline.ts:31`、`:77`、`:472`、`:501` | parser 类型/注册/富化 |
| 事件联合 | `packages/protocol/src/events.ts:614` | 26 kind |
| 包类型 | `packages/protocol/src/msg-push/enums.ts:1` | PkgType |
| 身份服务 | `packages/protocol/src/identity-service.ts:129`、`:525`、`:572` | uid/uin 双向解析 |
| 事件转换表 | `packages/onebot/src/event-converter/index.ts:57`、`:79`、`:81` | Context/Registry/CONVERTERS |
| 三类事件转换 | `.../to-message.ts:28`、`.../to-notice.ts:27`、`.../to-request.ts:9` | 消息/通知/请求 |
| 段编解码/出站解析 | `.../element-codecs.ts:755`、`packages/onebot/src/message-parser.ts:671` | getElementCodec / parseMessage |
| 事件管线 | `packages/onebot/src/event-pipeline.ts:210`、`:483` | 转换/订阅表 |
| 动作注册表 | `packages/onebot/src/actions/index.ts:148`、`:289`、`:313` | 编译/声明/实例化 |
| 动作工具 | `packages/onebot/src/action-kit.ts:764`、`:883` | defineAction / defineStreamAction |
| API 分发 | `packages/onebot/src/api-handler.ts:201`、`:295`、`:449` | 构造/上下文/流式 |
| 流式帧 | `packages/onebot/src/streaming.ts:19`、`:62` | stream-action |
| message_id | `packages/onebot/src/message-id.ts:18`、`message-id-resolver.ts:11` | 哈希与引用回查 |
| 消息存储 | `packages/onebot/src/message-store.ts:968`、`:654`、`:834` | schema/引用/墓碑 |
| 迁移 worker | `packages/onebot/src/message-store-migration-worker.ts:10` | worker_threads |
| 临时会话 | `packages/onebot/src/temp-session-store.ts:10` | 7 天 TTL |
| 网络管理/鉴权 | `.../network/network-manager.ts:67`、`network/utils.ts:12` | FIFO reconcile / 鉴权 |
| HTTP 服务端/上报 | `.../network/http-server-adapter.ts:416`、`http-post-adapter.ts:101` | SSE / HMAC 签名 |
| WS 连接 | `.../network/ws-server-connections.ts:28`、`:140` | 心跳/鉴权 |
| SDK / MCP | `packages/sdk/README.md:1`、`packages/mcp/src/tools.ts:57` | 客户端 / 工具定义 |
| MCP 目录生成 | `packages/mcp/scripts/gen-catalog.test.ts` | 反射生成 catalog |
| WebUI 路由 | `packages/core/src/webui/server.ts:1941` | 配置/调试/状态 |

---

## 14. 事实清单（速查）

1. 版本 `2.4.2`（`package.json:4`）；Node `^24.22.1 || >=26.12.1`（`:53-54`）；pnpm `12.21.0`（`:52`）。
2. 发行平台 Windows x64、Linux x64/arm64（`README.md:27`）；WebUI 默认 5099（`packages/core/src/index.ts:109`）。
3. 许可：源码可见非商业，商业/公开发布衍生版需书面授权（`README.md:94-99`）。
4. 架构四段：Bridge → Protocol → OneBot → 网络层；WebUI/SDK/MCP 为旁路（`README.md:49-52`、`AGENTS.md:15-31`）。
5. 多账号：`Map<string, Bridge>`（`core/src/bridge/manager.ts:14`）+ `Map<string, OneBotInstance>`（`onebot/src/manager.ts:127`）。
6. 每账号配置 `config/onebot_<uin>.json`（`onebot/src/config.ts:106`）。
7. 进程枚举 `listHookProcesses`（`bridge/src/injector.ts:81`）；注入为 manual map（`:112`）。
8. 管道帧：magic `0x31504851`、40 字节头、16 MiB body、ACK 5s、REPLY 30s（`bridge/src/qq-hook-client.ts:17-28`）。
9. 发包依赖会话已登录（`bridge/src/hook-packet-client.ts:24`）。
10. 账号识别 = 解密 `login.db` + `nt_msg.db` 文件持有者 pid（`bridge/src/qq-account/detect.ts:42-45`）。
11. 账号监听走目录 `fs.watch` + 250ms debounce，不周期探测（`qq-account/watch.ts:7`、`README.md:66`）。
12. 初始连接超时 60s、登录对账 3s、收包陈旧 90s（`hook-session.ts:21`、`:27`、`:39`）。
13. QQ 事件 26 种 kind（`protocol/src/events.ts:614`）。
14. `CmdParser=(pkt, identity)=>QQEventVariant[]`，一 cmd 可挂多 parser（`packet-pipeline.ts:31`、`:64`）。
15. 群邀请/成员事件富化后再分发（`packet-pipeline.ts:472`、`:501`）。
16. `CONVERTERS` 对 union 穷尽：23 converter + 3 `null`（`event-converter/index.ts:79`、`:81-115`）。
17. 消息事件：`message_type=private/group`、`post_type=message_sent`（`to-message.ts:28`）。
18. 通知 `notice_type` 13 个值，含 NapCat 风格 `group_card`/`bot_offline`（`to-notice.ts:199`、`:211`）。
19. 请求：`request_type=friend/group`（`to-request.ts:9`、`:18`）。
20. 元素 codec 16 类：text/face/mface/at/reply/image/record/video/json/xml/file/poke/flash_file/forward/markdown/inline_keyboard。
21. 出站入口 `parseMessage(message, autoEscape, options)`（`message-parser.ts:671`）。
22. JSON 段接受 `data.data` 字符串/对象与段简写（`README.md:82`）。
23. 引用未解析不猜 id、省略段并 warn（`REPLIES.md`）；引用预览不复用媒体（`reply-preview.ts:4`）。
24. markdown 有纯文本时降级 text（`element-codecs.ts:708`、`to-segment.ts:106`）。
25. 动作 222 个声明式 / 12 分类 / 5 别名 / 5 流式 / 91 只读（`mcp/src/generated/catalog.json`）。
26. 注册表模块导入即编译（`actions/index.ts:313`），冲突在启动期暴露（`:148`）。
27. `isStreamAction` = handler 的 `kind === 'stream'`（`api-handler.ts:233`）。
28. 流式帧带 `stream:'stream-action'`（`streaming.ts:19`、`:62`）。
29. 未知动作 → `retcode 1404`（`api-handler.ts:317`、`types.ts:176`）。
30. message_id = `sha1(seq:session:event).readInt32BE(0)`，0 改 1，signed int32（`message-id.ts:18`）。
31. 私聊引用未命中返回 0，不猜 id（`message-id-resolver.ts:11`、`message-store.ts:654`）。
32. 消息表主键 `message_hash`，含 `sequence_authoritative`（`message-store.ts:968`）。
33. 私聊撤回写墓碑表 `private_recall_tombstones`（`message-store.ts:834`）。
34. 自发送 echo 去重窗口 120s（`self-sent-event.ts:3`、`:10`）。
35. 临时会话 TTL 7 天（`temp-session-store.ts:10`）。
36. 网络四类 adapter：`wsServers`/`wsClients`/`httpServers`/`httpClients`（`types.ts:91-94`）。
37. 鉴权接受 Bearer、裸 token、`access_token` query（`network/utils.ts:12`）。
38. WS 心跳 30s、最大漏 2 次、90s 判死（`ws-server-connections.ts:28-30`）。
39. SSE 每 15s `: ping`，`Last-Event-ID` 重放，256 事件/8MiB 缓冲（`onebot/HTTP_SSE.md`）。
40. HTTP 上报可选 `X-Signature = HMAC-SHA1(token, payload)`（`http-post-adapter.ts:101`）。
41. MCP 默认 docs-only，execution 需 endpoint+token（`mcp/README.md:12`、`:33`）。
42. MCP 目录由 `gen-catalog.test.ts` 反射生成，动作增删会让测试失败（`mcp/scripts/gen-catalog.test.ts`）。
43. 更新检查默认禁用，仅 `SNOWLUMA_UPDATE_CHECK=1` 开启（`core/src/update/gate.ts:23`）。
44. WebUI 配置端点 `/api/config/:uin`（`core/src/webui/server.ts:1941`）；动作调试 `/api/debug/invoke(-stream)`（`:1617`、`:1660`）。
45. 群文件默认永久空间，超限降级临时存储且拒收混合消息（`onebot/GROUP_FILES.md`）。
46. 视频上传并发 `videoUploadConcurrency` 默认 1（`protocol/HIGHWAY_UPLOADS.md`）。
47. `README.md:109` 鸣谢 LagrangeV2 协议定义与 NapCatQQ 实现思路。

---

*本文基于 SnowLuma `95fb1982` 的只读源码撰写；若上游已前进，请以对应版本的 `AGENTS.md` Repository map 与 `packages/*/src` 为准。*

---

## 15. 实测：无头服务器部署（2026-11-26，京东云 2c4g / Ubuntu 24.04）

本节记录在本仓库生产机上的实际落地方式，用来替代「无头部署很难」的旧结论——结论是**可行且已长期跑通**，代价是必须自带图形环境。

### 15.1 前提

| 组件 | 做法 |
| --- | --- |
| QQ 客户端 | 官方 deb `linuxqq_3.2.35-54395_amd64.deb` 装到 `/opt/QQ`（**别用改过 `main` 的 NapCat 镜像版**；若拿到的是抽取版，把 `/opt/QQ/resources/app/package.json` 的 `main` 还原成 `./app_launcher/index.js`） |
| 图形环境 | `Xvfb :99 -screen 0 1280x800x24 -ac` + `openbox`（QQ 是 Electron 应用，无 X 会直接崩） |
| 远程看屏 | `x11vnc -display :99 -localhost -rfbport 5900 -nopw` + `websockify --web /usr/share/novnc 127.0.0.1:6080 127.0.0.1:5900` |
| 运行参数 | `/opt/QQ/qq --no-sandbox --disable-gpu --disable-dev-shm-usage`（云主机无 GPU、`/dev/shm` 偏小） |
| SnowLuma | `dist/` 解包到 `/opt/snowluma`，Node `^24.22.1`（实测 v24.22.3），`launcher.sh` 或 `node index.mjs` |

### 15.2 登录态

- QQ 登录态保存在 `$HOME/.config/QQ`（我们 rsync 过 175 MB 到新机，账号、头像、上次登录都保留了）。
- 有登录态时 QQ 停在「账号 + 登录按钮」页，**不需要重新扫码**：
  `DISPLAY=:99 xdotool mousemove 639 494 click 1` 点一下即可，然后 SnowLuma 日志出现
  `[Hook] login detected: UIN=3074737998`。
- 没有登录态才需要扫码：noVNC 里打开 QQ 窗口，手机 QQ 扫。二维码会过期（「二维码已过期」+ 刷新按钮）。
- 掉线/重启后若回到扫码页，说明 `~/.config/QQ` 被清或 QQ 判了异地，重新扫一次即可。

### 15.3 注入与接线

- `SNOWLUMA_HOOK_AUTOLOAD=1`（或 `SNOWLUMA_HOOK_AUTOLOAD_ALL=1`）让 SnowLuma 自动发现 QQ 主进程并注入；
  需要 root + `ptrace`。日志顺序：`[Hook] auto-load skip … Electron child`（跳过渲染子进程）→ `[Hook] pipe connected: PID=…` → `[Hook] awaiting login` → `[Hook] login detected`。
- 注入成功的前提是 **QQ 已经在跑**；顺序应为「先起 X → 起 QQ → 起 SnowLuma」，或让 SnowLuma 常驻并等 QQ 出现。
- 与 AstrBot 的接线：AstrBot 的 `aiocqhttp` 平台是**反向 WS 服务端**，所以 SnowLuma 是客户端：
  `config/onebot_<uin>.json` 的 `networks.wsClients = [{ name: "astrbot-main", url: "ws://127.0.0.1:6199/ws", role: "Universal", messageFormat: "array", reconnectIntervalMs: 5000 }]`
  （AstrBot 侧 `ws_reverse_port: 6199` 在容器内，compose 里映射成宿主 `6198`）。
- WebUI 首次启动会在日志里打印初始密码（`takeInitialPassword`），登录后先记录 EULA/PRIVACY 同意、再改密；改密强度要求 ≥10 位且含大小写与特殊符号。
- WebUI 自动化接口：`POST /api/login {"password"}` → token；`POST /api/agreements/record-consent {"version"}`；`POST /api/auth/change-password {"oldPassword","newPassword"}`；`GET /api/connections` 看在线适配器；`POST /api/config/<uin>`（body 是完整 OneBotConfig 本体）。

### 15.4 资源与运维坑

| 现象 | 原因 / 处理 |
| --- | --- |
| 2 GiB 机器整机假死 | QQ(350–450 MB) + SnowLuma(100–150 MB) + AstrBot(370 MB) 再加一个容器就超了；**加上大 swap 反而抖动更凶**。建议 ≥4 GiB |
| 注入后窗口白屏 | QQ 渲染进程还在启动，等 10–20 s；持续白屏就重启 `qq-client` |
| 重启后 `qq-client` failed | 检查 `DISPLAY` 是否还没起来（`qq-xvfb` 要先 active），unit 里加 `After=qq-xvfb.service` |
| SnowLuma 起来但 `awaiting login` 不动 | QQ 还没登录（停在登录页），去 noVNC 点登录/扫码 |
| WebUI 面板打不开 | 默认只监听 `127.0.0.1:5099`，用 SSH 隧道（本仓库 `scripts/paa-tunnel.sh` 已含 15099→5099） |
