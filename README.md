# 个人学习笔记与技术文档

> 这里是我自己整理的学习笔记和技术文档合集，用来记录学习过程中的理解、源码阅读笔记与踩坑记录。
> **这不是官方文档**，内容会随学习进度更新，可能存在错误、过时或片面之处；发现问题欢迎交流指正。

## 目录

### AstrBot 人格设计与写作

围绕 AstrBot 4.29.x / 4.30.x 的人格（Persona）系统整理的设计与写作资料。

| 文件 | 内容 |
|---|---|
| [`astrbot-persona-guide.md`](./astrbot-persona-guide.md) | 人格系统机制、提示词写作方法、可复用模板、原创人格配方、群聊场景与调试手册 |
| [`astrbot-persona.md`](./astrbot-persona.md) | 实战案例「芋圆」：简短、朋友聊天风的私人小助手（含 System Prompt、Few-Shot、落地验证） |

### QQ 客户端 ↔ OneBot 互操作

以 NapCatQQ、SnowLuma、LagrangeV2 三个实现为样本，整理“QQ 客户端原生会话如何被翻译成 OneBot 动作/事件、应用又如何与 QQ 互相操作”的学习笔记，含源码阅读笔记与可运行示例。

| 入口 | 内容 |
|---|---|
| [`QQ-client/README.md`](./QQ-client/README.md) | 总索引：阅读路线、一页速览、术语表、11 篇机制文档目录 |
| [`QQ-client/01-architecture.md`](./QQ-client/01-architecture.md) | 总体架构与三条实现路线（客户端注入 / 协议重实现 / 混合） |
| [`QQ-client/02-native-session-model.md`](./QQ-client/02-native-session-model.md) | QQ NT 原生会话模型、消息元素、本地库与富媒体 |
| [`QQ-client/03-message-conversion.md`](./QQ-client/03-message-conversion.md) | 原生消息元素 ↔ OneBot 消息段双向映射 |
| [`QQ-client/04-events.md`](./QQ-client/04-events.md) | 事件模型与映射、去重/乱序/自身消息处理 |
| [`QQ-client/05-actions.md`](./QQ-client/05-actions.md) | 动作模型、参数校验与路由、返回码、流式动作 |
| [`QQ-client/06-napcat.md`](./QQ-client/06-napcat.md) | NapCatQQ 深潜：注入链、监听器、动作路由、网络适配器 |
| [`QQ-client/07-snowluma.md`](./QQ-client/07-snowluma.md) | SnowLuma 深潜：原生注入、管道协议、包解码、动作注册表 |
| [`QQ-client/08-lagrangev2.md`](./QQ-client/08-lagrangev2.md) | LagrangeV2 深潜：纯协议实现、Milky 服务、历史 OneBot 适配器 |
| [`QQ-client/09-app-interop.md`](./QQ-client/09-app-interop.md) | 应用接入：WS/HTTP/SSE、鉴权、心跳、SDK/MCP、部署示例 |
| [`QQ-client/10-comparison.md`](./QQ-client/10-comparison.md) | 三种路线对比、OneBot → Milky 演进、选型与迁移 |
| [`QQ-client/beginner/`](./QQ-client/beginner/README.md) | 零基础入门系列（6 篇）：不用源码、多用类比，含手把手跑通第一个机器人 |

## 说明

- **性质**：本仓库是个人学习笔记与技术文档的集合，用于记录自己“怎么理解的”，不构成任何官方说明或权威规范。文中观点、结论与代码示例都可能随认识更新而变化。
- **来源**：内容基于公开资料、公开可获取的客户端行为，以及对本地源码副本（NapCatQQ / SnowLuma / LagrangeV2）的静态阅读；未包含任何真实账号、凭据或他人聊天记录，示例中的账号/群号/Token 均为占位符。
- **第三方项目**：AstrBot、NapCatQQ、SnowLuma、LagrangeV2、OneBot 等项目的版权归各自作者所有；本仓库仅做学习记录与机制说明，与上述项目官方无关。
- **合规提示**：修改 QQ 客户端、使用非官方协议实现或自动化工具，可能违反腾讯服务条款并带来账号封禁、数据泄露或法律风险；请自行评估并在合规范围内使用，本仓库作者不对任何使用后果负责。
- **转载**：内容仅供学习参考；如需转载，请注明出处。

## 更新记录

- **2026-11**：新增「QQ 客户端 ↔ OneBot 互操作」系列（11 篇机制文档 + 6 篇零基础入门），整理学习笔记与源码阅读笔记。
- **2026-11**：整理 AstrBot 人格设计与写作指南及实战案例。
