# 05 · 动作模型：OneBot 动作 → QQ 操作

> 事件是 QQ → 应用的方向；动作（action/API）是应用 → QQ 的方向。本章讲：应用调用如何被接收、校验、路由到 QQ 能力，以及响应/错误如何回到应用。

---

## 1. OneBot v11 动作调用模型

应用通过 HTTP POST 或 WebSocket 发一条“动作请求”：

```json
{
  "action": "send_group_msg",
  "params": { "group_id": 123456, "message": [{ "type": "text", "data": { "text": "hi" } }] },
  "echo": "req-1"
}
```

桥接返回：

```json
{ "status": "ok", "retcode": 0, "data": { "message_id": 1234 }, "echo": "req-1" }
```

约定：

- `action`：动作名，如 `send_msg`、`get_group_list`；
- `params`：动作参数对象；
- `echo`：调用方自定义，响应必须原样带回（用于匹配请求/响应）；
- `status`：`ok` / `failed` / `async`；
- `retcode`：数字码，见 §3；
- `data`：动作结果（消息类通常含 `message_id`）；
- `message`/`wording`：错误描述（部分实现用 `message`，部分用 `wording`，建议两者都读）。

---

## 2. 两种传输形态

| 形态 | 应用角色 | 桥接角色 | 典型配置 |
| --- | --- | --- | --- |
| **HTTP** | 客户端，`POST /send_group_msg` | HTTP server（NapCat `http-server` 默认 `127.0.0.1:3000`；SnowLuma `http-default` 默认 `127.0.0.1:3000`） | URL + `Authorization: Bearer <token>` |
| **正向 WebSocket** | 客户端连桥接的 WS server（NapCat `websocket-server` 默认 `127.0.0.1:3001`；SnowLuma `ws-default` 默认 `127.0.0.1:3001`） | WS server | 连接后双向：事件下行、动作上行 |
| **反向 WebSocket** | 应用暴露 WS server（如 AstrBot `aiocqhttp` 的 `/ws`） | 桥接作为客户端连应用（NapCat `websocket-client`；SnowLuma `ws-clients`） | 应用侧地址 + token |
| **HTTP POST 上报（上报客户端）** | 应用暴露 HTTP 端点收事件 | 桥接作为 HTTP client 上报事件；动作仍由应用反向调用桥接 HTTP | NapCat `httpClients`（`url`） |
| **HTTP SSE** | 应用订阅 SSE 事件流 | 桥接 `httpSseServers` | NapCat 支持；SnowLuma 支持 `enableSse` |

动作的“入口”永远是桥接的一个 HTTP/WS 端点；区别只在于谁发起连接。这就是为什么 `09-app-interop.md` 里部署示例是“NapCat 反向 WS 连 AstrBot 6199”。

### 2.1 动作请求在 WS 里的形态

正向 WS 下，应用发送的就是上面的 JSON；反向 WS 下同样。部分实现支持“请求带 `X-Self-ID` 头/字段”，用于多账号场景区分。

### 2.2 响应匹配

- HTTP：靠请求-响应天然匹配，`echo` 可空；
- WS：靠 `echo` 匹配（应用必须为每个请求生成唯一 `echo`，收到响应后按 `echo` 找回 Promise）。

---

## 3. retcode 与错误语义

OneBot v11 常见 retcode：

| retcode | 含义 | 典型场景 |
| --- | --- | --- |
| `0` | 成功 | — |
| `1` | 异步/已受理（部分实现） | 流式上传 |
| `100` | 参数错误 / 请求失败 | `group_id` 类型不对、消息段非法 |
| `102` | 不支持的动作 / 未实现 | 动作存在但当前实现没做 |
| `103` | 无权限 / 未登录 | 账号掉线、无该群管理权限 |
| `104` | 凭据失效 | token 无效、rkey 过期 |
| `200` | 网络/内部错误 | QQ 侧超时 |

工程建议：

- 桥接应把 QQ 内核/协议层的错误**翻译**成上述语义，而不是把原始异常字符串塞进 `data`；
- `status: failed` 时 `retcode` 非 0，`message`/`wording` 给人类可读原因；
- 动作级超时要与 QQ 侧超时区分（NapCat 配置里有 `timeout{baseTimeout:10000, maxTimeout:1800000}`）。

SnowLuma 的动作层有统一的返回构造（`packages/onebot/src/action-kit.ts`）与错误类，保证每个动作返回同样的 envelope。

---

## 4. 动作路由与注册

### 4.1 NapCat：ActionName 常量表 + Router

`packages/napcat-onebot/action/router.ts` 定义了 `ActionName` 常量表，例如：

```ts
// NapCatQQ/packages/napcat-onebot/action/router.ts（节选）
SendGroupMsg: 'send_group_msg',   // :56
SendMsg: 'send_msg',              // :57
```

`ActionRouter` 负责：

1. 从 HTTP/WS 收到 `{action, params, echo}`；
2. 按名字查 CPU 表（同时支持标准名、别名、扩展名）；
3. 调用对应 `action` 类的 `handle(params)`；
4. 包一层响应（`retcode`/`data`/`echo`）；
5. 记录日志/调试事件。

NapCat 的动作按域分目录（`action/{msg,group,user,friend,system,file,extends,go-cqhttp}`），每个动作类声明自己的 `actionName`、参数校验与返回结构。

### 4.2 SnowLuma：分组注册 + 编译期校验

`packages/onebot/src/actions/index.ts`：

```ts
export const ACTION_GROUPS = [
  infoActions, messageActions, friendActions, groupInfoActions, groupAdminActions,
  groupFileActions, requestActions, extendedActions, groupAlbumActions,
  qzoneActions, qzonePublicActions, streamFileActions, streamDownloadActions,
  systemFaceActions,
];
export const ACTION_REGISTRY = compileActionRegistry(ACTION_GROUPS, RAW_ACTION_RESERVATIONS); // :313
```

`compileActionRegistry` 在**启动时**校验：

- canonical 名唯一；
- alias 不冲突；
- `_stream` 流式命名空间与普通动作不撞名；
- `raw` 命名空间保留给“直接透传内核/协议”的动作（`RAW_ACTION_RESERVATIONS`）；
- 每个动作的 schema/处理器完整。

运行期由 `packages/onebot/src/api-handler.ts` 接请求、查注册表、做参数校验、调 `ActionKit`。这种“注册表先行”的好处是：**能力面是静态可枚举的**，可以做 `/get_status`/文档自动生成/权限控制。

### 4.3 Lagrange 历史 OneBot 适配器：Action 实体 + Web 服务

`Lagrange.OneBot/Entity/Action/` 下有 `OneBotAction`、`OneBotMessageResponse`、`OneBotResult`、`OneBotQrCodeRequest`、`OneBotUploadPrivateFile` 等；`Lagrange.OneBot/Network/LagrangeWebSvcProxy.cs` 负责 HTTP/WS 传输。动作分发靠 `MessageService`/`BotService` 注册的处理器与 JSON 序列化上下文（`OneBotSerializerContext`）。

### 4.4 Lagrange.Milky：ApiAttribute 标记 + Handler

`Lagrange.Milky/Api/ApiAttribute.cs` 标记 API，`Api/Handler/` 下按域（system/message/friend/group/file）实现，`MilkyHttpApiService.cs` 暴露 HTTP，`Event/` 下是 WS/WebHook 事件推送。Milky 协议与 OneBot 是**不同的协议**（见 `10-comparison.md`），动作名/结构都不同。

---

## 5. 参数校验

动作参数校验是稳定性的第一道闸：

| 检查项 | 例子 |
| --- | --- |
| 必填字段 | `send_msg` 必须有 `message` + (`user_id` 或 `group_id`) |
| 类型/范围 | `group_id` 必须是正整数；`message` 必须是段数组或字符串 |
| 枚举 | `set_group_add_request` 的 `sub_type` ∈ {`add`,`invite`} |
| 长度 | 文本长度、段数量、合并转发节点数 |
| 互斥 | `send_msg` 的 `user_id` 与 `group_id` 不能同时给 |
| 引用有效性 | `reply.id` 必须能反查到原生消息 |
| 权限 | 群管理动作需要 bot 是该群管理员/群主 |

SnowLuma 用编译期注册的 schema 做校验（动作定义里带参数 schema）；NapCat 用 `@sinclair/typebox` 风格校验（配置层已见，动作层同样走 schema）；Lagrange 历史适配器依赖 C# 类型的 JSON 反序列化 + 手动检查。

校验失败直接返回 `retcode: 100`，不进入 QQ 调用。

---

## 6. 标准动作清单（按域）

| 域 | 动作 | 说明 |
| --- | --- | --- |
| **系统/信息** | `get_login_info`、`get_status`、`get_version_info`、`can_send_image`、`can_send_record`、`get_cookies`、`clean_cache`、`get_csrf_token`（部分） | 能力探测 |
| **消息** | `send_private_msg`、`send_group_msg`、`send_msg`、`delete_msg`、`get_msg`、`get_forward_msg`、`send_like`、`set_essence_msg`、`delete_essence_msg` | 发送/管理消息 |
| **好友** | `get_friend_list`、`get_friend_msg_history`、`set_friend_remark`（扩展）、`send_poke`（扩展） | 好友 |
| **群信息** | `get_group_list`、`get_group_info`、`get_group_member_list`、`get_group_member_info`、`get_group_msg_history`、`get_group_honor_info`、`get_group_system_msg` | 查询 |
| **群管理** | `set_group_kick`、`set_group_ban`、`set_group_whole_ban`、`set_group_admin`、`set_group_card`、`set_group_name`、`set_group_leave`、`set_group_special_title` | 管理 |
| **群文件** | `upload_group_file`、`delete_group_file`、`get_group_file_system_info`、`get_group_root_files`、`get_group_files_by_folder`、`get_group_file_url` | 文件 |
| **请求** | `set_friend_add_request`、`set_group_add_request` | 处理申请 |
| **扩展** | `get_image`、`get_record`、`get_file`、`get_rkey`、`send_group_forward_msg`、`send_private_forward_msg`、`set_group_remark`、`get_group_album_media_list`、`qzone` 系列 | 项目特有 |

具体覆盖度见各项目章节（`06`/`07`/`08`）。

---

## 7. 扩展动作与命名空间

三个实现都允许扩展，但风格不同：

| 项目 | 扩展方式 | 例子 |
| --- | --- | --- |
| NapCat | 直接加 `ActionName` + 动作类；`extends/` 目录放社区扩展 | `get_rkey`、`get_rkey_server`、`set_group_remark`、`get_group_album_media_list`、qzone 动作 |
| SnowLuma | 分组注册 + `compileActionRegistry` 校验；`raw` 命名空间给透传动作；`stream` 命名空间给流式动作 | 14 个 `ACTION_GROUPS`，含 `qzone`/`qzone-public`/`group-album`/`system-face` |
| Lagrange.Milky | `[Api]` 属性 + handler | Milky 协议自有 api 名 |

**命名冲突是扩展动作的头号问题**：`send_poke` 在 NapCat 是动作，在别的实现可能是 `notice`；`get_forward_msg` 的参数名（`id` vs `message_id`）也不统一。应用集成时应以目标实现的文档为准，并做好能力探测（`get_version_info`/`get_status`）。

---

## 8. 流式与文件类动作

### 8.1 `_stream` 流式动作

大文件上传/下载不适合“一次请求一次响应”，SnowLuma 提供流式命名空间（`stream-file`、`stream-download` 两组）：

- 动作名带 `_stream` 后缀；
- 请求/响应按块传输，返回句柄或进度；
- 失败可续传。

NapCat 也有类似扩展（`upload_file_stream`/`download_file_stream` 一类），协议/实现取决于版本。

### 8.2 文件上传

`upload_group_file` 等动作通常：

1. 应用给本地路径/URL；
2. 桥接先把文件上传到 QQ 富媒体/群文件服务；
3. 再调内核 `uploadGroupFile` 或等价接口；
4. 返回 `file_id`。

NapCat 配置里 `enableLocalFile2Url`、`timeout{uploadSpeedKBps:256}` 说明它有本地文件转 URL 与上传限速的工程处理。

### 8.3 媒体获取

`get_image`/`get_record`/`get_file` 用于“按消息 ID 取媒体 URL/本地路径”，是事件里不带 URL 时的补充手段。

---

## 9. 幂等、重试与限流

- **发送类动作不幂等**：重试可能重复发消息。应用侧应带业务幂等键，桥接不负责去重；
- **查询类动作可重试**：超时/网络错误可安全重试；
- **限流**：QQ 有发送频率限制（风控），桥接通常做本地限速（NapCat 有 `timeout`/上传限速配置；SnowLuma 有动作队列），应用侧也应退避；
- **长任务**：合并转发、大文件上传要设置合理超时，避免连接被平台断开。

---

## 10. 安全

| 风险 | 措施 |
| --- | --- |
| 未授权调用 | `accessToken`/`Authorization: Bearer`；NapCat/SnowLuma 默认生成随机 token |
| 监听地址暴露 | 默认 `127.0.0.1`；容器内绑 `0.0.0.0` 时用内网 + 防火墙 |
| 危险动作 | 踢人/禁言/退群等只对可信应用开放；可做动作白名单 |
| 凭据泄露 | token 用环境变量/密钥管理，不写进仓库；文档/示例用 `<ACCESS_TOKEN>` 占位 |
| 反向 WS 被冒充 | 应用侧校验 token，桥接侧校验 URL/证书（ws-client 有 `verifyCertificate`） |

SnowLuma 的 OneBot 配置会为每个 UIN 生成默认 `accessToken`（`DEFAULT_ACCESS_TOKEN_BYTES=32`，base64url），NapCat 默认 `token: ''` 需要用户自己设——这是部署时最容易漏的一步。

---

## 11. 常见坑与验收清单

| 坑 | 现象 | 处理 |
| --- | --- | --- |
| `echo` 丢失 | WS 调用方永远 pending | 响应原样回带 `echo`；应用侧超时兜底 |
| retcode 不统一 | 应用无法统一错误处理 | 桥接层翻译错误码 |
| 多账号串号 | 动作发到错误账号 | 请求显式带账号/连接绑定账号 |
| 参数名不一致 | 同一动作在不同实现参数不同 | 集成前查目标实现文档 + 能力探测 |
| 消息段解析失败 | `retcode:100` 但原因不明 | 错误信息里带哪个段/哪个字段非法 |
| 长连接被代理断开 | WS 静默掉线 | 心跳（30s）+ 重连 |
| 危险动作误调用 | 误踢人/误禁言 | 权限分层 + 审计日志 |
| 流式动作不兼容 | 上传大文件失败 | 按实现能力选择普通/流式 |

验收：对每个域挑 1–2 个动作做“应用调用 → QQ 侧观察 → 响应核对”；错误路径（不存在群、无权限、掉线）都要测；多账号场景单独测。

---

## 12. 本章证据索引

| 主题 | 位置 |
| --- | --- |
| NapCat 动作名表与路由 | `NapCatQQ/packages/napcat-onebot/action/router.ts`（`ActionName`，`send_group_msg:56`、`send_msg:57`）、`action/*` 目录 |
| NapCat 消息发送 | `NapCatQQ/packages/napcat-core/services/NodeIKernelMsgService.ts`（`sendMsg`/`forwardMsg`/`recallMsg`） |
| NapCat 网络适配与广播 | `NapCatQQ/packages/napcat-onebot/network/{index,adapter,http-server,http-client,websocket-server,websocket-client,http-server-sse}.ts` |
| NapCat OneBot 配置（端口/token/超时） | `NapCatQQ/packages/napcat-onebot/config/config.ts` |
| SnowLuma 动作注册 | `SnowLuma/packages/onebot/src/actions/index.ts`（`ACTION_GROUPS`、`ACTION_REGISTRY:313`）、`actions/{info,message,friend,group-*,request,extended,...}` |
| SnowLuma 请求处理 | `SnowLuma/packages/onebot/src/api-handler.ts`、`action-kit.ts` |
| SnowLuma OneBot 实例/网络 | `SnowLuma/packages/onebot/src/instance.ts:49`（`OneBotInstance`）、`network-*` |
| Lagrange 历史动作实体 | `Lagrange.OneBot/Entity/Action/*.cs`、`Network/LagrangeWebSvcProxy.cs`（commit `1745bf2`） |
| Lagrange.Milky API | `LagrangeV2/Lagrange.Milky/Api/{ApiAttribute.cs,Handler/,MilkyHttpApiService.cs}` |
