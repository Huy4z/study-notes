# 09 · 应用互操作：让应用与 QQ 互相操作

> 前六章讲“桥接内部怎么转”，本章讲“应用那一侧怎么接”：拓扑怎么摆、配置怎么填、事件怎么进框架、动作怎么发回去、出问题怎么定位。

---

## 1. 接入形态总览

应用与桥接之间只有一种协议：**OneBot v11**（或 Lagrange 的 Milky）。传输形态有五种：

| 形态 | 应用侧 | 桥接侧 | 适用 |
| --- | --- | --- | --- |
| 反向 WebSocket（**最常用**） | 起 WS server，如 `/onebot/v11/ws` | `websocket-client` 主动连应用 | 应用在容器/内网，桥接能访问到 |
| 正向 WebSocket | 起 WS client 连桥接 | `websocket-server` | 快速调试、单脚本 |
| HTTP | `POST http://<bridge>:<port>/<action>` | `http-server` | 无状态调用、定时任务 |
| HTTP 上报 + 反向调用 | 起 HTTP server 收事件 | `http-client` 上报 | 老式集成 |
| HTTP SSE | 订阅事件流 | `httpSseServers` | 只读事件、轻量 |

典型部署里，**反向 WS 用于事件+动作双向通道**，HTTP 仅用于健康检查/补发。原因：反向 WS 让应用掌握连接生命周期，且不需要暴露桥接端口给应用侧网络。

---

## 2. 三种部署拓扑

### 2.1 NapCat：QQ 客户端 + 注入壳 + OneBot 适配器（同一进程树）

```
┌────────────────────────── QQ 客户端进程 ──────────────────────────┐
│  Electron 主进程                                                  │
│   ├─ QQ 原生业务逻辑（登录、收发消息、群管理、富媒体）              │
│   └─ napcat-shell-loader/loadNapCat.js  ← 入口被 qqnt.json 覆盖    │
│         └─ napcat.mjs → NapCat Core（内核服务封装）                │
│               └─ NapCatOneBot11Adapter（事件/动作/网络适配器）      │
└───────────────────────────────┬───────────────────────────────────┘
                                │ WS client / WS server / HTTP
                                ▼
                        应用（AstrBot / NoneBot / 自研）
```

- QQ 必须**先正常登录**；NapCat 作为“壳”接管启动入口；
- 桥接与 QQ 同进程/同机器，无额外账号登录；
- 事件来自 QQ 内核监听器，动作调用内核服务。

### 2.2 SnowLuma：QQ 客户端 + 原生注入 + 独立 Node 运行时

```
┌──────────── QQ 进程 ────────────┐        ┌──────── SnowLuma 进程 ────────┐
│ QQ 原生逻辑                     │        │ core（入口/Bridge 编排）       │
│  └─ snowluma-<platform>-<arch>.node 注入 DLL/SO  │  ├─ bridge（发现/注入/管道） │
│        └─ Hook：截获收发包       │◄─命名管道─┤  ├─ protocol（解码/事件/身份） │
└─────────────────────────────────┘        │  └─ onebot（动作/事件/网络）    │
                                           └──────────────┬────────────────┘
                                                          │ OneBot WS/HTTP
                                                          ▼
                                                       应用
```

- SnowLuma 是**独立进程**，通过命名管道和注入的 Hook 通信（`PIPE_MAGIC=0x31504851`，`PipeOp` 见 `01`）；
- 需要“发现 QQ 进程”（Windows `QQ.exe`；Linux `qq`；macOS 用 `mojo.<pid>.control.sock`）并注入；
- 自带 WebUI、SDK、MCP，可直接被 agent/脚本调用。

### 2.3 LagrangeV2：纯协议实现（无 QQ 客户端）

```
应用 ◄── Milky(HTTP/WS/WebHook) 或 历史 OneBot ── Lagrange 进程
                                                      └─ Lagrange.Core（自实现协议/登录/收发）
```

- 不需要装 QQ 客户端，自己登录（二维码/密码/keystore）；
- 当前主线只带 **Milky** 适配器；OneBot 适配器在 2025-05 被移除（历史代码可用 `git show` 查看，见 `08`）；
- 优势：跨平台、可无头部署；劣势：协议跟进成本高、功能覆盖受实现进度限制。

---

## 3. 端到端配置清单（以 NapCat + 应用为例）

### 3.1 桥接侧（NapCat OneBot 配置）

关键字段（完整 schema 见 `06`；路径 `packages/napcat-onebot/config/config.ts`）：

```jsonc
{
  "network": {
    "websocketClients": [{
      "name": "app",
      "enable": true,
      "url": "ws://app:6199/onebot/v11/ws",
      "token": "<ACCESS_TOKEN>",
      "reconnectInterval": 5000,
      "heartInterval": 30000,
      "messagePostFormat": "array",
      "reportSelfMessage": false
    }]
  }
}
```

要点：

- `url` 指向应用侧 WS 端点；
- `token` 必须与应用侧一致（默认空字符串是**部署事故高发点**）；
- `heartInterval` 与 NapCat 的 30000ms 默认一致，应用侧超时要大于它；
- `messagePostFormat: "array"` 与框架期望一致（AstrBot/NoneBot 默认支持 array）。

### 3.2 应用侧（以 AstrBot 为例，真实部署证据）

工作区 `personal-ai-assistant` 的部署文档（`docs/astrbot-persona.md:69`、`design/08-qq-channel-design-v1.1.md`）给出的实际配置：

- 平台选择 **OneBot v11（`aiocqhttp`）**；
- 反向 WS host `0.0.0.0`，port `6199`（容器内），NapCat 连 `ws://astrbot:6199/ws`；
- AstrBot 里创建的机器人 ID 为 `napcat`，它成为 UMO 的 `platform_id`；
- Token 与 NapCat 端一致；
- 连接成功日志：`aiocqhttp(OneBot v11) 适配器已连接`；
- WebUI 端口 `6185` 只绑 `127.0.0.1`，通过 SSH 隧道访问；
- 只开启 OpenAPI 的 `im` scope 用于主动发送，关闭 AstrBot 自带的 AI 大脑/主动能力，只保留桥接插件。

**为什么这样摆**：AstrBot 作为长期运行的应用持有会话状态；NapCat 作为“QQ 适配器”只做协议转换；反向 WS 让 AstrBot 控制重连与限流。

### 3.3 应用框架的抽象差异

AstrBot 把 OneBot 事件包成自己的 envelope（`docs/v2.0-migration.md`）：

```json
{
  "event_id": "onebot:<message_id>",
  "platform": "aiocqhttp",
  "umo": "napcat:FriendMessage:<QQ号>",
  "chat_type": "private",
  "sender_id": 10001,
  "sender_name": "…",
  "group_id": null,
  "message_id": 1234,
  "is_at_me": false,
  "text": "…",
  "timestamp": 1700000000
}
```

其中 **UMO**（Unified Message Origin）格式为 `<platform_id>:<事件类型>:<会话id>`，用于在框架内统一寻址会话。这就是“应用视角”：它不直接消费 OneBot 原始 JSON，而是消费框架的抽象。**桥接文档里写的 `message_id`/`group_id`/`user_id`，到了框架里会变成 UMO 的一部分**——集成排障时要两边对照。

### 3.4 NoneBot 等其他框架

NoneBot2 + `nonebot-adapter-onebot` 的典型接法：

- 反向 WS 路径 `/onebot/v11/ws`；
- 配置 `ONEBOT_ACCESS_TOKEN` 与桥接 token 一致；
- 事件经适配器转成 NoneBot `Event`，`message` 转成 `Message` 段；
- 主动发送用 `bot.send(...)`，底层走 `send_msg`。

Koishi、自研脚本同理：任何“OneBot v11 客户端”都能接。

---

## 4. 事件与动作的对应关系

应用侧看到的“一次交互”通常是：

```
收到 message 事件
   → 应用处理（LLM/规则/插件）
   → 调 send_msg / send_group_msg 动作
   → QQ 发出
   → （可选）收到 message_sent / 发送结果回显
```

对应桥接内部：

| 应用动作 | 桥接内部 | 说明 |
| --- | --- | --- |
| 收到 `message` | 入站转换器（`03`） | 元素→段、身份补全 |
| 发 `send_msg` | 出站转换（`03` §3）+ 动作路由（`05`） | 段→元素、媒体上传、内核发送 |
| 收到 `notice`/`request` | 事件归一（`04`） | 灰条/监听器/推送包 |
| 调 `set_group_add_request` | 请求动作 | flag→原生请求上下文 |
| 调 `get_group_member_list` | 查询动作 | 可能触发一次 QQ 接口调用 |

---

## 5. 多账号与多实例

- **多账号**：OneBot 没有强制的账号隔离模型，实践靠“每账号一个连接/一份配置”。SnowLuma 按 UIN 分文件（`config/onebot_<uin>.json`，per-UIN authoritative），并为每账号生成独立 `accessToken`；NapCat 每 QQ 客户端一个进程。
- **应用侧**：AstrBot 用 `platform_id`（如 `napcat`）区分不同桥接实例；NoneBot 用多个 `Bot` 对象按 `self_id` 区分。
- **坑**：同一账号被两个桥接同时连接、或同一应用连了两个账号的 WS，会导致动作串号。配置里应显式绑定“连接 ↔ 账号”。

---

## 6. 可观测性与排障

### 6.1 桥接侧

| 手段 | 说明 |
| --- | --- |
| 日志级别 | NapCat 各适配器有 `debug` 开关；SnowLuma 有结构化日志与 debug 事件订阅 |
| 调试事件 | SnowLuma `OneBotInstance.subscribeDebugEvents` 可以看“收到什么动作/发出什么事件” |
| 动作观测 | SnowLuma `observeActions` 记录动作入参/耗时/结果 |
| 连接状态 | `getConnectionStatuses()`（SnowLuma）/ 适配器状态（NapCat） |
| 心跳 | 30s；应用侧应监控心跳超时 |

### 6.2 应用侧

- 日志打印原始 OneBot JSON（脱敏后）；
- 连接断开自动重连；
- 动作超时与重试；
- 事件积压监控（处理慢会导致 WS 缓冲增长）。

### 6.3 常见故障对照

| 现象 | 可能原因 | 排查 |
| --- | --- | --- |
| 连不上 | URL/端口/token 错；桥接未启用适配器；QQ 未登录 | 先看桥接日志，再看应用日志 |
| 连上但没事件 | 事件被过滤（`reportSelfMessage`/白名单）；QQ 账号无会话 | 用私聊测试消息触发 |
| 事件重复 | 重连重放/多源重复 | 看 `message_id` 是否相同，加去重 |
| 动作无响应 | `echo` 未匹配；WS 半开；动作超时 | 应用侧加 pending 超时，桥接侧看动作日志 |
| 发图失败 | `file` 路径/URL/base64 解析失败；图片被风控 | 换小图/本地路径重试 |
| @ 不对 | UID→UIN 失败 | 桥接日志看身份解析 |
| 撤回/禁言事件缺失 | QQ 版本未暴露对应监听器；灰条未解析 | 升级桥接/换实现 |

---

## 7. 安全与合规

1. **Token 必须设置**：NapCat 默认 `token: ''`，SnowLuma 会生成随机 token；反向 WS 两端 token 必须一致，且用环境变量注入（文档示例用 `<ACCESS_TOKEN>`）。
2. **网络边界**：桥接端口默认 `127.0.0.1`；容器部署时只暴露给应用所在网络，不要直接暴露公网。
3. **最小权限**：应用只开需要的动作（如只读用不到 `set_group_kick`）；AstrBot 的 OpenAPI scope 只勾 `im` 就是例子。
4. **账号安全**：注入/协议实现都可能触发 QQ 风控；不要在文档/日志里记录真实凭据；测试账号与生产账号隔离。
5. **合规**：使用第三方客户端修改/注入违反 QQ 用户协议，存在封号风险；文档应明确“仅用于学习/自有账号/合法场景”。

---

## 8. 从 OneBot 迁移到 Milky（Lagrange）

Lagrange 主线已移除 OneBot、转向 Milky（`Lagrange.Milky`，协议 <https://milky.ntqqrev.org/>）。迁移要点：

| 维度 | OneBot v11 | Milky |
| --- | --- | --- |
| 传输 | HTTP + WS（正/反） | HTTP + WebSocket + WebHook（SSE 明确不做） |
| 事件结构 | `post_type` 四类 | 自有 event 类型（`message_receive` 等） |
| 动作 | `action`+`params`/`echo` | 自有 api 名与参数 |
| 消息段 | `type`+`data` | 自有 segment 结构 |
| 生态 | 极广（AstrBot/NoneBot/Koishi…） | 新，适配器少 |

如果应用只支持 OneBot，选 Lagrange 需要额外的 Milky→OneBot 适配层；反之 NapCat/SnowLuma 直接说 OneBot。

---

## 9. 集成验收清单

- [ ] 桥接与 QQ 正常登录，WebUI/日志可见账号
- [ ] 应用反向 WS 连接成功，心跳正常，断线能重连
- [ ] 私聊发消息 → 应用收到 `message`（字段完整：`self_id`/`user_id`/`message`/`sender`）
- [ ] 群聊 @ 机器人 → `at` 段正确，`is_at_me` 正确
- [ ] 应用 `send_msg` → QQ 收到；图片/语音/文件各测一次
- [ ] 撤回/入群/禁言 → 应用收到对应 `notice`
- [ ] 好友申请/群邀请 → 应用收到 `request`，approve 生效
- [ ] 多账号场景不串号
- [ ] 危险动作有权限控制与审计
- [ ] token 来自环境变量，未入库

---

## 10. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| NapCat 网络适配器与配置 | `NapCatQQ/packages/napcat-onebot/network/*`、`config/config.ts`（`websocketClients`/`httpServers`…） |
| SnowLuma OneBot 网络与实例 | `SnowLuma/packages/onebot/src/instance.ts:49`、`network-*`、`config.ts`（`httpServers`/`wsServers`/`accessToken`） |
| SnowLuma 调试接口 | `packages/onebot/src/instance.ts`（`subscribeDebugEvents`、`observeActions`、`getConnectionStatuses`） |
| SnowLuma SDK / MCP | `SnowLuma/packages/sdk/{README,MESSAGING,REVERSE_WEBSOCKET,STREAMING}.md`、`packages/mcp/{README,AGENT_FEATURES}.md` |
| AstrBot 真实部署 | 工作区 `personal-ai-assistant/docs/astrbot-persona.md:69`、`design/08-qq-channel-design-v1.1.md`、`docs/v2.0-migration.md` |
| 插件元数据（provider 映射） | 工作区 `plugin/astrbot_plugin_paadm/README.md`（`aiocqhttp`→`qq`） |
| 历史 Lagrange OneBot 网络 | `Lagrange.OneBot/Network/LagrangeWebSvcProxy.cs`、`LagrangeWebSvcCollection.cs`（commit `1745bf2`） |
| Milky 协议 | `LagrangeV2/Lagrange.Milky/README.md`、<https://milky.ntqqrev.org/> |
