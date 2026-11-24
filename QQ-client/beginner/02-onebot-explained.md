# 02 · OneBot 是什么：事件、动作、消息段与四种连接方式

> 这一篇讲“翻译官和客户之间的表格格式”。看完你应该能：
> ① 读懂任何一条 OneBot 事件 JSON；② 手写一个合法的 `send_group_msg`；
> ③ 看懂桥接工具的配置页（端口、token、反向 WS 地址）；④ 知道 `message_id` 为什么不能当数据库主键。

---

## 1. 先用一个类比：点菜与广播

- **动作（action）** = 你递菜单：“来一份 `send_group_msg`，群号 100200300，内容是‘吃火锅’。” 桥接回你一张回执。
- **事件（event）** = 店里广播：“3 号桌点了一份火锅。” 你不需要问，店里发生的事会自动播给你。

所以 OneBot 世界里的通信只有两个方向：

```
你的程序  ──动作（请求）──►  桥接工具  ──►  QQ
你的程序  ◄──事件（推送）──  桥接工具  ◄──  QQ
```

动作是**你主动发起、有回执**；事件是**QQ 主动发生、没有回执**。

---

## 2. 先决条件：10 分钟看懂 JSON

OneBot 用 JSON 传数据。JSON 只有六种东西，你只需要认识前五种：

| 你看到的 | 名字 | 例子 |
| --- | --- | --- |
| `{ "键": 值, ... }` | 对象（object） | `{"group_id": 100200300, "message": "hi"}` |
| `[ 值, 值, ... ]` | 数组（array） | `[{"type":"text","data":{"text":"hi"}}]` |
| `"双引号里的字"` | 字符串（string） | `"晚上吃啥？"` |
| `123` / `-5` / `3.14` | 数字（number） | `message_id": 987654321` |
| `true` / `false` / `null` | 布尔/空值 | `"anonymous": null` |
| 对象套对象 | 嵌套 | `"sender": {"nickname": "小明"}` |

规则就三条：**键必须用双引号包起来；键值对之间用逗号分隔；最后一个键值对后面不能再加逗号。** 中文、emoji 都可以直接放在字符串里。

如果这段已经懂了，后面全是“填表”。

---

## 3. 事件：QQ 里发生的事长什么样

每条事件都是一个 JSON 对象，靠 `post_type` 区分大类：

| `post_type` | 含义 | 典型场景 |
| --- | --- | --- |
| `message` | 有人发了消息 | 聊天、命令触发 |
| `notice` | 通知类（撤回、入群、禁言、戳一戳……） | 审计、欢迎语、管理 |
| `request` | 请求类（加好友、加群） | 自动审批 |
| `meta_event` | 元事件（上线、心跳） | 健康检查、重连 |
| `message_sent` | 机器人**自己**发出的消息（部分实现支持） | 需要知道自己说了什么时 |

### 3.1 一条群消息事件（逐字段解释）

```json
{
  "time": 1710000000,
  "self_id": 10001,
  "post_type": "message",
  "message_type": "group",
  "sub_type": "normal",
  "message_id": 123456789,
  "group_id": 100200300,
  "user_id": 10086,
  "anonymous": null,
  "sender": {
    "user_id": 10086,
    "nickname": "小明",
    "card": "小明同学",
    "role": "member"
  },
  "message": [
    {"type": "text", "data": {"text": "晚上吃啥？"}}
  ],
  "raw_message": "晚上吃啥？",
  "font": 0
}
```

| 字段 | 含义 | 小白提示 |
| --- | --- | --- |
| `self_id` | 机器人自己的 QQ 号 | 多账号时靠它区分 |
| `post_type` | 事件大类 | `message` 就是“有人说话” |
| `message_type` | `group` 群聊 / `private` 私聊 | 决定有没有 `group_id` |
| `sub_type` | 细分类型 | 群消息一般是 `normal` |
| `message_id` | 这条消息的编号（桥接生成） | 撤回、引用时要用 |
| `group_id` | 群号 | 只群聊有 |
| `user_id` | 发送者 QQ 号 | 不是昵称！ |
| `sender.nickname` | 昵称 | 可变 |
| `sender.card` | 群名片 | 可变，可能为空 |
| `sender.role` | `owner`/`admin`/`member` | 判断权限用 |
| `message` | 消息内容，由**消息段**数组组成 | 见 §6 |
| `raw_message` | 用 CQ 码表示的原始文本 | 老式写法，见 §6.3 |
| `time` | 秒级时间戳 | 不是毫秒 |

**私聊消息**几乎一样，只是 `message_type` 为 `private`、`sub_type` 为 `friend`/`group`/`other`，并且没有 `group_id`。

### 3.2 一条撤回通知

```json
{
  "time": 1710000100,
  "self_id": 10001,
  "post_type": "notice",
  "notice_type": "group_recall",
  "group_id": 100200300,
  "user_id": 10086,
  "operator_id": 10086,
  "message_id": 123456789
}
```

`user_id` 是被撤回消息的原作者，`operator_id` 是执行撤回的人（群管理撤回别人的消息时两者不同）。

### 3.3 一条加好友请求

```json
{
  "time": 1710000200,
  "self_id": 10001,
  "post_type": "request",
  "request_type": "friend",
  "user_id": 20001,
  "comment": "我是小明",
  "flag": "abc123"
}
```

要处理它，就是发一个 `set_friend_add_request` 动作，把 `flag` 原样传回去，`approve` 设 `true`。

### 3.4 心跳（证明桥接还活着）

```json
{
  "time": 1710000300,
  "self_id": 10001,
  "post_type": "meta_event",
  "meta_event_type": "heartbeat",
  "status": {"online": true, "good": true},
  "interval": 30000
}
```

很多实现每 30 秒发一次。**超过 2 个心跳周期没收到，就该认为连接假死**，主动重连。

---

## 4. 动作：你想让 QQ 做的事

动作有统一的信封：

```json
{
  "action": "send_group_msg",
  "params": { "...动作自己的参数..." },
  "echo": "随便一个字符串，用来对号入座"
}
```

- `action`：动作名，比如 `send_group_msg`、`send_private_msg`、`delete_msg`、`get_group_member_list`。
- `params`：参数，每个动作不同。
- `echo`：可选的“请求编号”。你发多个动作时，回执里会带回同一个 `echo`，方便你知道哪个回执对应哪个请求。

回执（响应）长得一样：

```json
{
  "status": "ok",
  "retcode": 0,
  "data": {"message_id": 987654321},
  "echo": "随便一个字符串，用来对号入座"
}
```

| 字段 | 含义 |
| --- | --- |
| `status` | `ok` 成功 / `failed` 失败 |
| `retcode` | 返回码：`0` 成功；非 0 表示失败或“已提交但异步”（不同实现略有扩展，细节见 `../05-actions.md`） |
| `data` | 动作自己的返回数据；发消息通常给 `message_id` |

### 4.1 一个完整的“发群消息”往返

请求：

```json
{
  "action": "send_group_msg",
  "params": {
    "group_id": 100200300,
    "message": [
      {"type": "at", "data": {"qq": 10086}},
      {"type": "text", "data": {"text": " 吃火锅！"}}
    ]
  },
  "echo": "req-1"
}
```

回执：

```json
{"status": "ok", "retcode": 0, "data": {"message_id": 987654321}, "echo": "req-1"}
```

对方群里看到的就是：**@小明 吃火锅！**

### 4.2 常用的 10 个动作（记住这些就够写一个机器人）

| 动作 | 作用 | 关键参数 |
| --- | --- | --- |
| `send_private_msg` | 发私聊 | `user_id`、`message` |
| `send_group_msg` | 发群聊 | `group_id`、`message` |
| `send_msg` | 通用发送（自动判断） | `message_type` + 对应 ID |
| `delete_msg` | 撤回消息 | `message_id` |
| `get_msg` | 查消息详情 | `message_id` |
| `get_group_member_list` | 群成员列表 | `group_id` |
| `get_group_info` / `get_stranger_info` | 群/用户资料 | `group_id` / `user_id` |
| `set_group_ban` | 禁言 | `group_id`、`user_id`、`duration`（秒） |
| `set_friend_add_request` / `set_group_add_request` | 处理加好友/加群 | `flag`、`approve` |
| `get_status` | 查机器人状态 | 无 |

各家实现还会加很多扩展动作（QQ 空间、群相册、戳一戳、表情回应等）。**标准动作是“通用的”，扩展动作是“这家独有的”**，换桥接工具时要检查。

---

## 5. 消息段：一条消息是“拼”出来的

一条消息不是纯文本，而是**消息段（segment）的数组**。每个段长这样：

```json
{"type": "段的类型", "data": {"该段自己的字段": "值"}}
```

| 段类型 `type` | 作用 | `data` 里常见字段 | 例子 |
| --- | --- | --- | --- |
| `text` | 文字 | `text` | `{"type":"text","data":{"text":"你好"}}` |
| `at` | @某人 / @全体 | `qq`（`"all"` 表示全体） | `{"type":"at","data":{"qq":10086}}` |
| `image` | 图片 | `file`（文件名/路径/URL）、`url`、`sub_type` | `{"type":"image","data":{"file":"a.jpg"}}` |
| `face` | QQ 表情 | `id`（表情编号） | `{"type":"face","data":{"id":1}}` |
| `reply` | 引用回复 | `id`（被引用消息的 `message_id`） | `{"type":"reply","data":{"id":123456789}}` |
| `record` | 语音 | `file` | `{"type":"record","data":{"file":"a.amr"}}` |
| `video` | 视频 | `file` | `{"type":"video","data":{"file":"a.mp4"}}` |
| `file` | 文件 | `file`、`name` | `{"type":"file","data":{"file":"/tmp/a.zip"}}` |

### 5.1 组合规则

- **文字和 @ 可以随便混排**：`[at(小明), text(" 晚上吃啥？")]`。
- **`reply` 必须放第一个段**（QQ 的规则），表示“引用某条消息”。
- 图片/语音/视频的 `file` 可以是：本地路径、文件名、URL、或 `base64://` 数据。**不同实现支持范围不同**（常见坑：本地文件路径在容器里不存在 → 发不出去）。

### 5.2 数组格式 vs CQ 码字符串

同一条消息有两种写法：

```json
// 数组格式（推荐）：结构清晰，程序好生成
[{"type":"at","data":{"qq":10086}},{"type":"text","data":{"text":" 你好"}}]
```

```
// CQ 码格式：一整串字符串，老式但人读着直观
[CQ:at,qq=10086] 你好
```

桥接配置里常有一个 `messagePostFormat` / `messageFormat` 选项：`array` 表示发数组，`string` 表示发 CQ 码。**新项目一律用 `array`**，CQ 码还要处理转义（`&`→`&amp;`、`[`→`&#91;`、`]`→`&#93;`、`,`→`&#44;`），容易出错。

### 5.3 收到消息时怎么取文字

`message` 是数组，文字可能被拆成好几段（尤其夹着 @ 或表情时）。所以取纯文本要**遍历所有段、累加 `text` 段**，不能直接读 `raw_message`（`raw_message` 是 CQ 码字符串，还带转义）。伪代码：

```python
def to_text(segments):
    return "".join(seg.get("data", {}).get("text", "")
                   for seg in segments if seg.get("type") == "text")
```

---

## 6. 四种连接方式：谁连谁？

桥接工具和你的程序之间需要一条网络通道。OneBot 允许四种，名字容易绕晕，记住**“谁主动发起连接”**就不乱：

| 方式 | 谁主动连？ | 谁监听端口？ | 典型地址 | 适合 |
| --- | --- | --- | --- | --- |
| **正向 WebSocket** | 你的程序 → 桥接 | 桥接（如 3001） | `ws://127.0.0.1:3001` | 本机调试、自己控制重连 |
| **反向 WebSocket** | 桥接 → 你的程序 | 你的程序（如 6199） | 应用监听 `0.0.0.0:6199`，桥接配 `ws://应用:6199/ws` | **生产首选**，桥接断线自动重连 |
| **HTTP API** | 你的程序 → 桥接 | 桥接（如 3000） | `POST http://127.0.0.1:3000/send_group_msg` | 偶尔发消息、运维脚本 |
| **HTTP 上报** | 桥接 → 你的程序 | 你的程序 | 应用监听 `http://0.0.0.0:8080`，桥接 POST 事件 | 无 WS 环境、事件驱动 |

> 名词来历：站在**桥接工具**的视角，“反向”指“本该我当服务器，现在反过来我当客户端去连你”。所以“反向 WS”= 桥接主动连应用。

```
正向 WS：   [桥接:3001 监听] ◄──你的程序主动连
反向 WS：   [你的程序:6199 监听] ◄──桥接主动连
HTTP API：  [桥接:3000 监听] ◄──你的程序 POST 动作
HTTP 上报： [你的程序:8080 监听] ◄──桥接 POST 事件
```

### 6.1 鉴权（token）

几乎所有实现都用一个 **token**（一串随机字符）做简单认证：

- WebSocket：连接时带 `Authorization: Bearer <ACCESS_TOKEN>` 头，或 URL 里加 `?access_token=<ACCESS_TOKEN>`。
- HTTP：请求头 `Authorization: Bearer <ACCESS_TOKEN>`。
- token 对不上：HTTP 返回 401/403；WS 直接握手失败或被关闭（常见关闭码 1008，具体看实现）。

token 就是密码：**别写进 Git、别贴群里**。配置文件权限设成只有自己能读。

### 6.2 心跳与断线

WS 连接上后，桥接通常每 30 秒发一条 `meta_event` 心跳。你的程序应该：

1. 记录“最后一次收到心跳/事件的时间”；
2. 超过 ~90 秒没有任何数据 → 认为假死，主动断开重连；
3. 重连要有退避（1s、2s、4s…上限 30~60s），不要死循环猛连。

反向 WS 的好处是**重连逻辑在桥接那边**，你的程序只要当个稳定服务器。

---

## 7. 完整配置长什么样（看懂字段就够）

不同桥接字段名不同，但概念一一对应。以 NapCat 为例（字段名来自其配置 schema）：

```jsonc
{
  "network": {
    "httpServers": [
      { "name": "http-server", "enable": true,  "host": "127.0.0.1", "port": 3000,
        "messagePostFormat": "array", "token": "<ACCESS_TOKEN>" }
    ],
    "websocketServers": [
      { "name": "websocket-server", "enable": true, "host": "127.0.0.1", "port": 3001,
        "messagePostFormat": "array", "token": "<ACCESS_TOKEN>", "heartInterval": 30000 }
    ],
    "websocketClients": [   // 反向 WS：桥接主动连你的程序
      { "name": "reverse-ws", "enable": true, "url": "ws://127.0.0.1:6199/ws",
        "token": "<ACCESS_TOKEN>", "reconnectInterval": 5000, "heartInterval": 30000 }
    ]
  }
}
```

对照理解：

- `httpServers[].port: 3000` → 你的程序可以 `POST http://127.0.0.1:3000/send_group_msg`。
- `websocketServers[].port: 3001` → 你的程序可以连 `ws://127.0.0.1:3001`（正向 WS）。
- `websocketClients[].url: ws://127.0.0.1:6199/ws` → 桥接会来连你监听在 6199 的 `/ws`（反向 WS）。
- `reportSelfMessage`：是否把机器人自己发的消息也作为事件推给你（调试时有用，默认常关，避免自问自答循环）。

> SnowLuma 的配置字段叫 `httpServers` / `wsServers` / `httpClients` / `wsClients`，概念相同；`role: "Universal"` 表示这条 WS 连接既能收事件也能发动作。详见 `../07-snowluma.md`。

---

## 8. `message_id`：收据编号，不是身份证

`message_id` 是桥接工具生成的一个整数，用来指代“某条消息”。你要用它：

- 撤回：`delete_msg` + `message_id`
- 引用：消息段 `{"type":"reply","data":{"id": message_id}}`
- 查详情：`get_msg` + `message_id`

**但它不是稳定的身份证。** 三种常见生成策略（细节见 `../03-message-conversion.md` §7）：

| 策略 | 例子 | 特点 |
| --- | --- | --- |
| 确定哈希 | NapCat：`md5(msgId\|chatType\|peerUid)` 取正 int32；SnowLuma：`sha1(...)` 取 signed int32 | 同一会话内稳定，但可能碰撞、可能为负、重启后不保证 |
| 位拼接 | Lagrange 历史实现：`(seq << 16) \| msgId` | 简单，但依赖两个字段都在 |
| 自增/查表 | 桥接自己维护一张映射表 | 重启后表丢了就失效 |

所以：**别把 `message_id` 存进数据库当主键**，也别指望跨重启还能用它撤回。要引用消息，就当场用、尽快用。

---

## 9. 版本与生态（知道名字就行）

- **OneBot v11**：目前兼容性最好的标准，本文讲的就是它。很多框架（AstrBot、NoneBot2 的 `onebot` 适配器）都支持。
- **OneBot v12**：结构更现代的新版本，与 v11 不兼容，生态还在迁移中。
- **Milky**：Lagrange 现在对外提供的协议（不是 OneBot）。如果你用 Lagrange 又需要 OneBot，需要在中间再加一个“Milky → OneBot”的适配层（详见 `../08-lagrangev2.md` 与 `../10-comparison.md`）。

---

## 10. 自测题（答案在文末）

1. 一条事件里，怎么快速判断它是“有人发消息”还是“有人撤回”？
2. 你想 @ 小明（QQ 号 10086）并说“你好”，`message` 数组应该怎么写？
3. 正向 WS 和反向 WS，分别是谁监听端口？
4. 为什么“把 `message` 数组里所有段拼起来”不能用 `raw_message` 代替？
5. 为什么说 `message_id` 不能当数据库主键？

<details>
<summary>点击查看答案</summary>

1. 看 `post_type`：`message` 是消息，`notice` 是通知；再看 `message_type`/`notice_type` 细分。撤回的 `notice_type` 是 `group_recall`（私聊是 `friend_recall`）。
2. `[{"type":"at","data":{"qq":10086}},{"type":"text","data":{"text":" 你好"}}]`（注意文字前留空格，否则预览可能挤在一起）。
3. 正向 WS：桥接工具监听（应用主动连）；反向 WS：应用监听（桥接主动连）。
4. `raw_message` 是 CQ 码字符串，含转义与标记（`[CQ:at,...]`），不是纯文本；而且表情、图片等非文字段在里面是标记，不是人读的文本。
5. 它由桥接生成，不同实现算法不同（哈希/位拼接/自增），可能为负、可能碰撞、桥接重启后可能失效，不保证跨实例稳定。

</details>
