# 10 · 对比与选型：三条路线怎么选

> 本章横向对比 SnowLuma、NapCatQQ、LagrangeV2（及它们的 OneBot/Milky 两种协议），给出按场景的选型建议、迁移路径与风险清单。

---

## 1. 三条技术路线的本质

| 路线 | 代表 | 一句话原理 | 凭什么工作 |
| --- | --- | --- | --- |
| **A. 客户端注入（JS 壳/劫持入口）** | NapCatQQ | 把 QQ 客户端的 Electron 入口替换成自己的 `loadNapCat.js`，在其中 `import` NapCat 并复用 QQ 已登录的内核服务 | QQ 自己完成登录/协议/风控，桥接只做模型转换 |
| **B. 客户端原生注入（Hook + 自解码）** | SnowLuma | 用原生 addon 把 DLL/SO 注入 QQ 进程，Hook 收发包与内部函数，通过命名管道把“包/事件”送到独立 Node 运行时自行解码 | 既能复用登录态，又能拿到 QQ 未在 JS 层暴露的包与事件 |
| **C. 协议独立实现** | LagrangeV2（Lagrange.Core） | 不依赖 QQ 客户端，自己实现 QQ NT 登录与收发协议 | 无客户端依赖、跨平台、可无头部署 |

三者对应 `01-architecture.md` 的三个“切入面”：**应用层入口**（A）、**进程内 Hook**（B）、**网络协议**（C）。

---

## 2. 横向对比矩阵

### 2.1 部署与依赖

| 维度 | NapCat | SnowLuma | Lagrange |
| --- | --- | --- | --- |
| 需要安装 QQ 客户端 | ✅ 必须 | ✅ 必须 | ❌ 不需要 |
| 运行形态 | 与 QQ 同进程树（壳） | 独立进程 + 注入到 QQ | 独立进程 |
| 登录方式 | 沿用 QQ 客户端登录 | 沿用 QQ 客户端登录 | 自己登录（二维码/密码/keystore） |
| 平台 | 主要是 Windows（`qqnt.json` 的 `platform: win32`、`NapCatWinBootHook.dll`） | Windows/Linux（macOS 走 DYLD_INSERT） | .NET，跨平台 |
| 运行时依赖 | Node/Electron（随 QQ） | Node 24+（安全基线 `^24.22.1 || >=26.12.1`）；`package.json` 实际 `pnpm@12.21.0`（README 写 11.25.0，属文档漂移，见 `07`） | .NET |
| 无头/服务器部署 | 难（要 QQ 桌面环境，或容器化 QQ） | 较难（要 QQ 进程） | ✅ 最适合 |

### 2.2 能力覆盖

| 维度 | NapCat | SnowLuma | Lagrange |
| --- | --- | --- | --- |
| 消息收发 | ✅ 全（文本/图/语音/视频/文件/表情/卡片/合并转发/按钮） | ✅ 全，且模型更类型化 | ✅ 基础消息模型，富媒体依赖实现 |
| 通知事件 | ✅ 广（撤回/禁言/入群/设精/文件/表情回复…） | ✅ 广（`CONVERTERS` 全量声明） | ✅（协议层事件齐全，适配器覆盖度另算） |
| 请求事件 | ✅ 好友申请/群邀请 | ✅ `friend_request`/`group_invite` | ✅ 事件存在 |
| 动作数量 | 极多（含 qzone/相册/rkey 等扩展） | 多（14 组，含 qzone/相册/流式） | Milky API 按清单，部分未实现 |
| 流式上传 | 有扩展 | ✅ `_stream` 命名空间 | 视 Milky 实现 |
| 网络适配器 | HTTP/HTTP-SSE/WS 正反/上报 client/plugin | HTTP/HTTP-SSE/WS 正反 | Milky: HTTP/WS/WebHook（SSE 不做） |
| 多账号 | 每客户端进程 | 按 UIN 隔离（配置/实例） | 每实例 |
| WebUI | 有（配套） | ✅ `packages/webui` | 无（Milky 侧简单） |
| SDK/MCP | 社区/配套 | ✅ `packages/sdk`、`packages/mcp`（面向 agent） | NativeAPI（C ABI）供其他语言调用 |

### 2.3 工程特征

| 维度 | NapCat | SnowLuma | Lagrange |
| --- | --- | --- | --- |
| 事件延迟 | 低（进程内回调） | 中（Hook→管道→解码→转换） | 取决于网络/协议实现 |
| 与 QQ 版本的耦合 | **高**（依赖内核 JS 接口/元素结构；QQ 更新易破） | 中（自己解码包，但包格式也会变；有版本适配层） | 低（协议相对稳定，但登录/风控要持续跟进） |
| 被 QQ 检测/封号风险 | 中（改客户端入口） | 中高（注入+Hook 行为更显眼） | 中（非官方客户端登录） |
| 代码可读性 | TS，目录清晰，但有大量内核类型 | TS monorepo，类型严谨（`StrictUnionMember`、编译期注册表） | C#，协议层代码量大 |
| 许可 | 见仓库 LICENSE | **源码可见但非 OSI**（非商业限制），私有仓库 | 见仓库许可 |
| 升级维护成本 | 跟进 QQ NT 内核接口 | 跟进包格式 + 平台注入 | 跟进协议/登录 |

### 2.4 当前维护状态（截至 2026-11）

| 项目 | HEAD | 状态说明 |
| --- | --- | --- |
| SnowLuma | `95fb1982`（2026-11-22，`ci: park workflows that need external credentials as .yml.disabled`），v2.4.2 | 私有仓库；外部 Releases/文档站/npm 链接失效；CI 中依赖外部凭据的工作流被停用 |
| NapCatQQ | `72912f29`（2026-11-10，`docs: ending`） | README 有 “## Ending”，项目告一段落，仅版本更新 |
| LagrangeV2 | `7011cdf`（2026-07-24） | README 指向 `LagrangeDev/Lagrange.Core`；主线只剩 Milky，OneBot 于 2025-05 移除 |

**结论**：三者都不是“持续高速迭代的公共 OneBot 生态项目”。选型时不能只按功能表，必须评估“谁维护、能拿到源码/构建、能否自行修”。

---

## 3. 协议层对比：OneBot v11 vs Milky

| 维度 | OneBot v11 | Milky（Lagrange） |
| --- | --- | --- |
| 定位 | 事实标准，生态最大 | 新一代 QQ 协议适配标准（<https://milky.ntqqrev.org/>） |
| 传输 | HTTP + WS（正/反）+ 上报 | HTTP + WS + WebHook（SSE 明确 wontimpl） |
| 事件模型 | `post_type` 四类 + `sub_type` | 自有事件类型（`message_receive`、`friend_request` 等） |
| 消息模型 | 段数组 `type`+`data` | 自有 segment 实体 |
| 动作 | `action`/`params`/`echo` | 自有 api 方法 |
| 鉴权 | `Authorization: Bearer` | Bearer token（Milky WS 已支持） |
| 生态 | AstrBot、NoneBot、Koishi、大量 SDK | 新，适配器少 |

**演进脉络**：Lagrange 项目先做 OneBot（`Lagrange.OneBot/`，2025-05 有实现提交，随后 `[OneBot] Depreciate OneBot` → `[Solution] Remove OneBot` → `[Core] No More OneBot`），最终收敛到 Milky。这说明“协议独立实现 + 自研协议”的组合在维护上是可行的，但**生态迁移是最大成本**。

---

## 4. 选型指南

### 4.1 按场景

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| Windows 桌面 + 想要功能最全、生态适配最好 | **NapCat** | 动作/事件覆盖最广，AstrBot/NoneBot 直接对接，调试资料多 |
| 需要更严谨的类型/事件模型、agent/SDK 集成、源码可定制 | **SnowLuma** | 类型化程度高、编译期注册表、自带 SDK/MCP/WebUI；但要接受许可与注入风险 |
| Linux 服务器、无桌面、可接受自己登录 | **Lagrange（Milky）** | 唯一真正无客户端的路线；但需自建 Milky↔OneBot 适配（若应用只支持 OneBot） |
| 已有 AstrBot/NoneBot 部署、只求稳定跑通 | **NapCat**（或 SnowLuma） | 反向 WS + `aiocqhttp` 路径成熟 |
| 研究/教学、要理解原理 | 三者对照读源码 | A/B/C 三条路线正好覆盖三种架构 |
| 合规敏感/生产账号 | 谨慎 | 三者都非官方；优先自有小号、隔离环境 |

### 4.2 按“你最怕什么”

| 担心 | 更合适 | 说明 |
| --- | --- | --- |
| QQ 更新把桥接搞挂 | Lagrange | 不依赖客户端，但协议/登录仍有风险 |
| 功能不够用 | NapCat | 动作/事件最多 |
| 代码质量/可维护性 | SnowLuma | 类型与注册表设计最工程化 |
| 部署在无 GUI 服务器 | Lagrange | 唯一无客户端 |
| 生态/文档/踩坑资料 | NapCat | 用户基数最大 |
| 许可风险 | Lagrange（C# 代码可读）/ 自研 | SnowLuma 是非 OSI 源码可见许可 |

---

## 5. 迁移与替换建议

### 5.1 从 OneBot 桥接换到另一个 OneBot 桥接（NapCat ↔ SnowLuma）

- 两者都讲 OneBot v11，应用侧**基本不用改**；
- 要迁移的是：token/端口、扩展动作（`get_rkey`/qzone 等只有一家有）、事件字段细节（`sender.card` 来源、`message_id` 语义）；
- 建议：先并行跑，对比同一消息的 `message_id`/事件字段差异，再切流量。

### 5.2 从 OneBot 换到 Milky（Lagrange）

- 需要 Milky→OneBot 适配层（或改应用）；
- 事件/动作/段结构全变，属于**协议迁移**而非配置迁移；
- 先验证应用依赖的动作是否在 Milky 已实现（`08` 的清单），再决定。

### 5.3 自研桥接的检查表

如果最终要自研，至少覆盖：注入/登录、包解码、事件归一、消息段双向转换、动作路由、网络适配、消息 ID 映射、媒体、多账号、去重、错误翻译。本套文档的 `01`–`05` 就是这条链路的拆解。

---

## 6. 风险清单

| 风险 | 说明 | 缓解 |
| --- | --- | --- |
| 合规/协议风险 | 修改/注入客户端违反用户协议，可能封号 | 只用自有账号/测试环境；不用于商业分发 |
| 供应链 | 仓库私有/外部链接失效，可能拿不到依赖或更新 | 自建镜像、锁定版本、保留源码快照 |
| 许可 | SnowLuma 非 OSI 许可 | 使用前读 LICENSE；避免商业分发 |
| 平台 | NapCat 偏 Windows；SnowLuma 注入依赖平台 | 按目标平台验证 |
| 维护停止 | NapCat 已 “Ending”，SnowLuma 私有 | 做好 fork/自维护准备；关注 Lagrange.Core 主线 |
| 安全 | token 泄露、端口暴露 | 默认本机、随机 token、网络隔离 |
| 数据 | 消息/媒体含隐私 | 日志脱敏、最小留存、文档用占位符 |

---

## 7. 未来观察点

1. **Milky 生态**是否起来：若 AstrBot/NoneBot 出现成熟 Milky 适配器，Lagrange 路线价值上升。
2. **QQ NT 版本演进**：元素结构、内核 JS 接口、包格式都在变，三条路线都要持续适配。
3. **官方能力**：QQ 官方机器人 API 与第三方桥接的边界（官方更合规但能力受限）。
4. **Agent 集成**：SnowLuma 的 MCP/SDK 方向说明“QQ 作为 agent 通道”是新增需求点（见 `packages/mcp/AGENT_FEATURES.md`）。

---

## 8. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| 三路线架构 | `01-architecture.md` §1–§6（各项目入口/注入/协议源码索引） |
| NapCat 入口劫持 | `NapCatQQ/packages/napcat-shell-loader/qqnt.json`、`loadNapCat.js` |
| SnowLuma 注入 | `SnowLuma/packages/bridge/src/injector.ts`、`qq-hook-client.ts`、`packages/core/src/bridge/manager.ts` |
| SnowLuma 许可/版本 | `SnowLuma/package.json`（`version: 2.4.2`、engines Node 24+）、仓库 LICENSE |
| NapCat 状态 | `NapCatQQ/README.md`（“## Ending”）、`package.json`（`0.0.1`） |
| Lagrange 迁移 | `LagrangeV2/README.md`；历史提交 `860bca1`/`f500ec8`/`32451b5`；`Lagrange.Milky/README.md` |
| Milky 协议 | <https://milky.ntqqrev.org/>、`LagrangeV2/Lagrange.Milky/README.md` |
| 能力清单（本项目内） | `06-napcat.md`、`07-snowluma.md`、`08-lagrangev2.md` |
