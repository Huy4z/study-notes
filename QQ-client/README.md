# QQ 客户端 ↔ OneBot 互操作技术文档

> 以 **NapCatQQ**、**SnowLuma**、**LagrangeV2** 三个实现为样本，讲清楚一件事情的完整链路：
> **QQ 客户端的原生会话、消息元素与推送事件，如何被翻译成 OneBot v11 的动作（action）与事件（event）；应用又如何反过来通过这些动作操控 QQ。**

这是一套“机制 + 对照 + 选型”的技术文档，不是安装教程。读完之后，你应该能回答：

1. 一个 QQ 账号发出的原生消息，在哪些层被截获、如何解码、如何变成 `message` 事件？
2. 应用发出的 `send_group_msg`，如何被校验、翻译成 QQ 原生元素并真正发送？
3. 三种主流实现路线（客户端注入、协议重实现、混合）各自的边界、代价与风险是什么？
4. 应用侧（AstrBot / NoneBot / 自研服务）如何连接、鉴权、收发消息，并处理多账号、媒体、消息 ID 等细节？

---

## 1. 三个样本项目

本套文档只以本地只读源码副本为准（三者在公网上的发布渠道均已失效或迁移）：

| 项目 | 本地副本 | 版本基准 | 一句话定位 |
| --- | --- | --- | --- |
| **NapCatQQ** | `~/Projects/backup/NapCatQQ` | HEAD `72912f29`（2026-11-10） | 把代码注入官方 QQ NT 客户端，复用 QQ 自身的 Node 侧 API，对外提供 OneBot v11 |
| **SnowLuma** | `~/Projects/backup/SnowLuma` | HEAD `95fb1982`，v2.4.2（2026-11-22） | 原生注入 + 自研协议解码的 TypeScript 互操作运行时，对外提供 OneBot v11、WebUI、SDK、MCP |
| **LagrangeV2** | `~/Projects/backup/LagrangeV2` | HEAD `7011cdf`（2026-07-24），684 提交 | 纯 C# 独立实现 NTQQ 协议，不依赖 QQ 客户端；当前对外协议为 **Milky**，OneBot 适配器已于 2025-05 移除（可从 git 历史还原） |

> 三者的维护状态差异本身就是重要信息：NapCatQQ 仓库带 `## Ending` 说明；SnowLuma 为私有仓库、公开渠道不可达；LagrangeV2 已迁回 `LagrangeDev/Lagrange.Core`，且 OneBot 适配器被正式废弃。**任何选型都必须把“上游是否还活着”算进去。**

---

## 2. 阅读路线

**A. 我是应用开发者 / 只想接一个 QQ 机器人** → 读 `01` 建立心智模型，然后直接读 `09`（接入与互操作），再按需读 `06`/`07`/`08` 中你所用实现的那一篇。

**B. 我要实现或改造一个 QQ ↔ OneBot 桥接** → `01 → 02 → 03 → 04 → 05` 顺序读，这是转换链路的五层：架构、原生模型、消息、事件、动作；然后用 `06`/`07`/`08` 看三个实现各自怎么落地。

**C. 我要做技术选型 / 写方案对比** → `01`（路线对比）+ `10`（选型决策树与迁移路径），需要细节时再回查专题章节。

**D. 我是零基础 / 只上过基础计算机课** → 先读 [`beginner/`](beginner/README.md)：五篇不带源码、多用类比、含可复制代码的入门文档，讲完同样这套链路，并手把手跑通一个机器人；之后再回来按 A/B/C 深入。

---

## 3. 目录

| 文件 | 主题 | 关键问题 |
| --- | --- | --- |
| [`01-architecture.md`](01-architecture.md) | 总体架构与三条实现路线 | QQ 客户端内部长什么样？注入 Hook、协议重实现分别卡在哪一层？数据怎么流动？ |
| [`02-native-session-model.md`](02-native-session-model.md) | QQ NT 原生会话模型 | Peer/ChatType/UIN/UID/msgId/msgSeq/elementType 到底是什么？本地库与富媒体在哪？ |
| [`03-message-conversion.md`](03-message-conversion.md) | 消息段转换 | 原生消息元素如何映射为 OneBot `message` 段？反方向怎么构造？媒体与消息 ID 怎么处理？ |
| [`04-events.md`](04-events.md) | 事件模型与映射 | 原生推送如何变成 `message`/`notice`/`request`/`meta_event`？去重、乱序、自己消息怎么处理？ |
| [`05-actions.md`](05-actions.md) | 动作模型与映射 | `send_group_msg` 从网络请求到 QQ 真正发出，中间经过哪些校验与转换？状态码/错误怎么表达？ |
| [`06-napcat.md`](06-napcat.md) | NapCatQQ 深潜 | 注入链、NodeIKernel 监听器、Action 路由、消息/事件转换、多路网络适配器 |
| [`07-snowluma.md`](07-snowluma.md) | SnowLuma 深潜 | 原生注入 + 管道协议、包解码管线、事件转换注册表、动作注册表、SDK/MCP |
| [`08-lagrangev2.md`](08-lagrangev2.md) | LagrangeV2 深潜 | 纯协议实现、登录/SSO/Highway、Milky 服务，以及历史 `Lagrange.OneBot` 的 OneBot 转换实现 |
| [`09-app-interop.md`](09-app-interop.md) | 应用接入与互操作 | 正向/反向 WS、HTTP 上报、SSE、鉴权、心跳、多账号、主动消息、SDK/MCP、部署示例 |
| [`10-comparison.md`](10-comparison.md) | 对比、选型与演进 | 三种路线横向对比、OneBot → Milky 的生态演进、迁移路径、风险与合规 |

### 零基础入门系列（`beginner/`）

面向“只学过基础计算机课程、没做过机器人/网络编程”的读者：不贴源码，用类比讲同一套链路，并手把手跑通第一个机器人。与上面 11 篇并存，二者不替代。

| 文件 | 主题 | 关键内容 |
| --- | --- | --- |
| [`beginner/README.md`](beginner/README.md) | 入门索引 | 前置知识自查、阅读顺序、与 11 篇的对应表 |
| [`beginner/01-big-picture.md`](beginner/01-big-picture.md) | 大局观 | 五个角色、一条消息的入站/出站旅行、为什么需要 OneBot |
| [`beginner/02-onebot-explained.md`](beginner/02-onebot-explained.md) | OneBot 是什么 | 事件/动作/消息段、四种连接方式、token/心跳、`message_id` |
| [`beginner/03-how-bridges-work.md`](beginner/03-how-bridges-work.md) | 三种桥接原理 | 注入 vs 协议重实现 vs 混合、封号风险、选型看维护状态 |
| [`beginner/04-build-a-toy-bot.md`](beginner/04-build-a-toy-bot.md) | 动手 | 配置 NapCat + 60 行 Python 跑通“你好呀”机器人、排错表、安全清单 |
| [`beginner/05-glossary-faq.md`](beginner/05-glossary-faq.md) | 速查 | 30+ 术语人话解释、20 个高频疑问、常见误解 |

---

## 4. 一页速览

### 4.1 三条实现路线

```
┌──────────────────────────────────────────────────────────────────────┐
│  路线 A：客户端注入（NapCatQQ、SnowLuma）                              │
│                                                                      │
│  官方 QQ NT 客户端（Electron）                                        │
│   ├─ 主进程：Node 环境 + QQ 自带 NodeIKernel* 服务对象                 │
│   │    ↑ NapCat：直接替换/劫持启动入口，在同一进程里调用这些服务        │
│   │    ↑ SnowLuma：原生 DLL/SO 注入，Hook 网络包与发送函数，走命名管道  │
│   └─ 原生层：nt_qq 动态库、SSO 协议、本地 SQLite                       │
│                          ↓ 事件/结果                                  │
│                    OneBot v11 适配层（HTTP/WS/SSE）                    │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  路线 B：协议重实现（LagrangeV2）                                     │
│                                                                      │
│  独立进程（C#/.NET）                                                  │
│   ├─ Lagrange.Codec：TLV / 包编解码                                   │
│   ├─ Lagrange.Proto：protobuf 序列化                                  │
│   ├─ 登录：二维码/密码、SSO、keystore                                 │
│   └─ 消息/事件：Lagrange.Core 事件总线                                 │
│                          ↓                                            │
│              Lagrange.Milky（WS / WebHook，Milky 协议）                │
│              （历史上曾有 Lagrange.OneBot，输出 OneBot v11）           │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.2 共同的分层心智模型

不论哪条路线，一个“QQ ↔ OneBot 桥接”都可以拆成五层，这也是本套文档的组织方式：

| 层 | 职责 | 对应文档 |
| --- | --- | --- |
| **接入层（transport）** | 从 QQ 客户端/协议栈拿到原始数据：Node 服务回调、原生网络包、SSO 响应 | 01 / 02 |
| **解码层（decode）** | 原始元素/包 → 内部类型化模型（`QQEvent`、`MessageElement`、`BotMessage`） | 02 |
| **会话层（session）** | 账号、Peer、群/好友、身份（UIN ↔ UID）、消息 ID ↔ 原生 ID | 02 / 03 |
| **协议层（protocol）** | 内部模型 ↔ OneBot（或 Milky）事件/动作的转换、校验、路由 | 03 / 04 / 05 |
| **互联层（network）** | WS/HTTP/SSE、鉴权、心跳、多适配器、重连 | 09 |

> 关键认知：**OneBot 不是 QQ 的协议，而是“机器人应用”与“QQ 桥接实现”之间的应用层协议。** 桥接实现负责把它翻译成 QQ 自己的东西；应用只应该看到 OneBot。

### 4.3 三项目能力对照（摘要，详见 10）

| 维度 | NapCatQQ | SnowLuma | LagrangeV2 |
| --- | --- | --- | --- |
| 需要安装官方 QQ 客户端 | 是（NTQQ 9.9.x） | 是（需匹配版本） | 否 |
| 接入方式 | 替换 Electron 入口 + Node 注入 | 原生 DLL/SO 注入 + 命名管道 | 独立进程，纯协议 |
| 事件来源 | QQ `NodeIKernel*Listener` | Hook 到的 SSO 推送包（如 `trpc.msg.olpush.OlPushService.MsgPush`） | 自建 SSO 连接 + 协议解析 |
| 对外协议 | OneBot v11（含扩展） | OneBot v11（含扩展）+ SDK + MCP | Milky（当前）；OneBot v11（历史） |
| 语言/生态 | TypeScript | TypeScript（pnpm monorepo） | C#/.NET |
| 版本敏感点 | QQ 客户端版本 + Node 服务接口 | QQ 客户端版本 + 原生二进制 ABI | QQ 协议版本 |
| 主要风险 | 客户端更新导致注入/接口失效；账号风控 | 注入被安全软件拦截；版本匹配 | 协议逆向与登录风控；Milky 覆盖不全 |
| 维护状态 | 仓库 `## Ending` | 私有仓库，公网不可达 | 迁回 Lagrange.Core，OneBot 已废弃 |

---

## 5. 术语表

| 术语 | 含义 |
| --- | --- |
| **NTQQ / QQ NT** | 腾讯基于 Electron 重写的新版 QQ 桌面客户端（Windows/Linux/macOS），内部使用原生 `nt_qq` 库与 SSO 协议 |
| **UIN** | QQ 号，数字账号（OneBot 里的 `user_id`/`group_id` 用它） |
| **UID** | NTQQ 内部的身份标识（字符串，如 `u_xxxx`），协议层大量使用；需要 UIN ↔ UID 映射 |
| **Peer** | 一个会话端点：`{ chatType, peerUid }`；私聊、群、临时会话用不同 `chatType` |
| **msgId** | 消息的全局唯一 ID（uint64，通常以字符串传输）；OneBot 的 `message_id` 需要做映射 |
| **msgSeq** | 会话内消息序号，用于排序、引用、拉取历史 |
| **clientSeq** | 客户端本地序号，发送/撤回等操作会用到 |
| **Element（消息元素）** | QQ 消息由一组元素组成：文本、图片、@、表情、回复、文件、语音、视频…… 对应 `ElementType` |
| **CQ 码** | OneBot 的字符串消息格式，如 `[CQ:face,id=1]`；`messagePostFormat: array` 时用消息段数组 |
| **action / event** | OneBot 的两个方向：应用 → 桥接 的调用（action），桥接 → 应用 的推送（event） |
| **echo** | 动作请求携带的关联字段，响应原样带回，用于并发请求配对 |
| **Milky** | Lagrange 生态当前主推的机器人应用协议（`milky.ntqqrev.org`），与 OneBot 平行的另一套事件/动作模型 |
| **Highway** | QQ 的富媒体上传/下载通道（图片、语音、视频、文件） |
| **SSO** | QQ 的登录/鉴权与包收发协议（tlv、trpc 命令等） |

---

## 6. 文档约定

- **版本基准**：所有结论以第 1 节列出的本地副本 commit 为准。源码引用格式为 `packages/xxx/src/yyy.ts:123`（相对项目根目录）；历史文件用 `commit:path` 标注。
- **占位符**：示例中的账号一律写作 `10001` / `<SELF_ID>` / `<USER_ID>` / `<GROUP_ID>`，Token 写作 `<ACCESS_TOKEN>`，绝不包含真实凭据或聊天记录。
- **代码块**：JSON 示例省略无关字段时用 `...` 标注；伪代码会明确写“伪代码”。
- **外部规范**：OneBot v11 规范见 <https://github.com/botuniverse/onebot-11>（事件/动作/消息段定义）；Milky 规范见 <https://milky.ntqqrev.org/>。本文档只引用规范语义，不复述全文。
- **不做的事**：不提供绕过风控、批量养号、骚扰性自动化的方法；示例全部面向“自有账号、自建应用、合法合规场景”。QQ 平台条款与当地法律优先于本文档任何技术建议。

---

## 7. 免责声明

本文档是技术研究性质的机制说明，基于公开可获取的客户端与开源/可见源码实现整理。使用第三方 QQ 客户端修改、协议实现或自动化工具可能违反腾讯服务条款，并带来账号封禁、数据泄露、法律风险。请自行评估并在合规范围内使用；文档作者不对任何使用后果负责。
