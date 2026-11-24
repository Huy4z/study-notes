# 04 · 动手：从零跑一个只会说“你好呀”的机器人

> 目标：**群里有人发“你好”，机器人 @ 他回“你好呀！”**。
> 全程不需要懂 QQ 协议，只需要会复制粘贴、会看日志、会用命令行。
> 代码用 Python（3.10+），总共约 60 行；桥接工具以 **NapCatQQ** 为例（其他桥接概念相同，字段名可能不同）。

---

## 0. 你需要准备什么

| 准备项 | 说明 | 小白提示 |
| --- | --- | --- |
| 一个**小号** | 机器人用的 QQ 号 | **绝不建议用主号**（原因见 03 篇 §6） |
| Windows 电脑（或有图形界面的机器） | 装 QQ + 桥接工具 | 注入型桥接需要能运行 QQ 客户端 |
| QQ NT 客户端 | 特定版本（NapCat 样本绑定 9.9.22） | 版本不对可能注入失败，装之前先看桥接的说明 |
| NapCatQQ 发布包 | 解压到某个目录（**路径不要有中文/空格**） | 里面通常有 `launcher.bat`、`napcat.mjs`、注入用的 dll |
| Python 3.10+ | 跑我们的机器人程序 | 本文命令以 Linux/WSL 为例；Windows 下换成 `python`/`pip` 即可 |
| 一个测试群 | 只有你和测试号的群最好 | 避免打扰真实群友 |

> 如果 QQ 和桥接装在 Windows 上、你的 Python 跑在 **WSL** 里：Windows 11 的“镜像网络模式”下 WSL 可直接访问 `127.0.0.1`；否则需要把桥接配置里的地址改成 WSL 能访问的 Windows 主机 IP。**最省事的做法：机器人也跑在 Windows 上，或者把桥接和机器人放同一台 Linux 机器。**

---

## 1. 启动桥接，看到它的“控制台”

1. 先正常登录 QQ（用你的小号）。
2. 运行 NapCat 的启动器（`launcher.bat` 之类）。它会重启 QQ 并把 NapCat 加载进去。
3. 打开浏览器访问 NapCat WebUI（样本默认 `http://127.0.0.1:6099`），用启动日志里给的 token 登录。
4. 在 WebUI 里找到 **“OneBot 网络配置”**，你会看到 HTTP 服务器、WebSocket 服务器、WebSocket 客户端几个区块——这正是 02 篇 §7 讲的东西。

建议先只开三项（本教程够用）：

| 配置项 | 建议值 | 作用 |
| --- | --- | --- |
| HTTP 服务器 | 启用，`127.0.0.1:3000`，token 设一个 | 方便 curl 手动发消息 |
| 正向 WS 服务器 | 启用，`127.0.0.1:3001`，token 同上 | 方案二用 |
| **反向 WS 客户端** | 启用，`ws://127.0.0.1:6199/ws`，token 同上 | **方案一（推荐）用** |

> token 自己生成一串随机字符，比如 `python -c "import secrets;print(secrets.token_urlsafe(32))"`。**别用 `123456`，别提交进 Git。**

配置保存后，桥接会重连网络（NapCat 一般需要触发一次重载/重启）。

---

## 2. 安装 Python 库

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "websockets>=12"
```

`websockets` 是 Python 最常用的 WebSocket 库；下文用它的新版接口（`websockets.asyncio`）。

---

## 3. 方案一（推荐）：反向 WebSocket —— 桥接来连你

**为什么推荐**：你的程序当服务器，桥接当客户端。桥接断线会自动重连（NapCat 默认 5 秒），你不用写重连逻辑。

新建 `toybot.py`：

```python
import asyncio
import json
import logging

from websockets.asyncio.server import serve

TOKEN = "换成你自己的token"          # 与桥接配置一致
PORT = 6199
WS_PATH = "/ws"                      # 与桥接里配置的 URL 路径一致
GROUP_IDS = {100200300}              # 只在这个群里工作（换成你的测试群号）

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("toybot")


def plain_text(segments):
    """把消息段数组里所有 text 段拼起来；兼容字符串格式。"""
    if isinstance(segments, str):
        return segments
    return "".join(
        seg.get("data", {}).get("text", "")
        for seg in segments
        if seg.get("type") == "text"
    )


async def send_group(ws, group_id, segments):
    payload = {
        "action": "send_group_msg",
        "params": {"group_id": group_id, "message": segments},
        "echo": "toybot",
    }
    await ws.send(json.dumps(payload, ensure_ascii=False))


async def handler(ws):
    # 1) 鉴权：从请求头或 URL 参数里取 token
    token = None
    req = getattr(ws, "request", None)
    if req is not None:
        auth = req.headers.get("Authorization", "")
        if auth.startswith("Bearer "):
            token = auth[7:]
        elif "access_token=" in req.path:
            token = req.path.split("access_token=", 1)[1].split("&")[0]
    if token != TOKEN:
        log.warning("鉴权失败，关闭连接")
        await ws.close(code=1008, reason="unauthorized")
        return

    log.info("桥接已连接")
    try:
        async for raw in ws:
            try:
                event = json.loads(raw)
            except json.JSONDecodeError:
                continue

            # 2) 只处理“群里有人发消息”
            if event.get("post_type") != "message":
                continue
            if event.get("message_type") != "group":
                continue
            if event.get("group_id") not in GROUP_IDS:
                continue

            text = plain_text(event.get("message", [])).strip()
            if not text:
                continue
            log.info("群 %s 的 %s 说：%s",
                     event.get("group_id"), event.get("user_id"), text)

            # 3) 命中关键词就回复
            if "你好" in text:
                await asyncio.sleep(0.5)  # 拟人延迟，别秒回
                await send_group(ws, event["group_id"], [
                    {"type": "at", "data": {"qq": str(event["user_id"])}},
                    {"type": "text", "data": {"text": " 你好呀！"}},
                ])
    except Exception as exc:                 # 单连接出错不拖垮整个程序
        log.exception("连接异常：%s", exc)


async def main():
    async with serve(handler, "0.0.0.0", PORT, ping_interval=30, ping_timeout=90):
        log.info("反向 WS 服务已启动：ws://0.0.0.0:%s%s", PORT, WS_PATH)
        await asyncio.Future()               # 永远运行


if __name__ == "__main__":
    asyncio.run(main())
```

运行：

```bash
python toybot.py
```

然后在测试群里发一句“你好”。期望：

```
INFO 反向 WS 服务已启动：ws://0.0.0.0:6199/ws
INFO 桥接已连接
INFO 群 100200300 的 10086 说：你好
```

群里收到 `@你 你好呀！`。**最小闭环完成。**

> ⚠️ 代码里没有判断路径 `WS_PATH`。`websockets` 的 `serve` 默认接受任何路径；如果你希望严格只接 `/ws`，在 `handler` 里判断 `req.path.split("?")[0] != WS_PATH` 后关闭即可。桥接配置的 URL 路径必须和这里一致（路径不一致是最常见的“连接成功但不工作”原因之一）。

---

## 4. 方案二：正向 WebSocket —— 你去连桥接

如果你更喜欢“自己控制连接”，把桥接的**正向 WS 服务器**开着，然后写客户端：

```python
import asyncio, json
from websockets.asyncio.client import connect

TOKEN = "换成你自己的token"

async def main():
    # websockets>=13：additional_headers；更老版本可能是 extra_headers
    async with connect("ws://127.0.0.1:3001",
                       additional_headers={"Authorization": f"Bearer {TOKEN}"}) as ws:
        # 主动发一条消息（动作）
        await ws.send(json.dumps({
            "action": "send_group_msg",
            "params": {"group_id": 100200300,
                       "message": [{"type": "text", "data": {"text": "机器人上线啦"}}]},
            "echo": "hello",
        }, ensure_ascii=False))

        # 持续收事件
        async for raw in ws:
            event = json.loads(raw)
            print(event.get("post_type"), event.get("message_type"))

asyncio.run(main())
```

**注意**：`message_sent`（机器人自己发的消息）也会作为事件推回来（如果桥接开了 `reportSelfMessage`）。如果你在“收到消息就回复”的逻辑里不区分“是不是自己发的”，就会**自己回自己、无限循环**。判据：`event.get("user_id") == event.get("self_id")` 或 `post_type == "message_sent"`。

---

## 5. 方案三：HTTP —— 最快速的手动验证

不需要写代码，先确认“桥接→QQ”通不通：

```bash
# 1) 查状态
curl -s -X POST http://127.0.0.1:3000/get_status \
  -H "Authorization: Bearer <ACCESS_TOKEN>" -H "Content-Type: application/json" -d '{}'

# 2) 发一条群消息
curl -s -X POST http://127.0.0.1:3000/send_group_msg \
  -H "Authorization: Bearer <ACCESS_TOKEN>" -H "Content-Type: application/json" \
  -d '{"group_id":100200300,"message":[{"type":"text","data":{"text":"HTTP 测试"}}]}'
```

看到 `{"status":"ok","retcode":0,"data":{"message_id":...}}`，说明发送链路没问题。
如果返回“未找到该群/无权限”，先确认测试号在群里、群号没写错。

---

## 6. 调试三件套

| 工具 | 用法 | 解决什么 |
| --- | --- | --- |
| **桥接日志/WebUI** | 看 NapCat 的日志页/控制台 | 注入是否成功、配置是否生效、报错原因 |
| **`wscat` / Postman** | `wscat -c ws://127.0.0.1:3001 -H "Authorization: Bearer ..."`，手动发动作 | 区分“桥接坏了”还是“我的程序坏了” |
| **`curl` + `get_status`** | 见 §5 | 检查 HTTP 通道和 token 是否对 |

另外两个 Linux 常用命令：

```bash
ss -ltnp | grep -E '3000|3001|6199'   # 端口有没有被占用
tail -f 你的桥接日志文件               # 实时看日志
```

---

## 7. 常见问题排查表

| 症状 | 最可能的原因 | 怎么办 |
| --- | --- | --- |
| 反向 WS 一直显示未连接 | 桥接的 URL/端口/路径写错；你的程序没启动；防火墙拦了 | 先用 `curl http://127.0.0.1:6199` 之类确认端口在监听；检查 URL 是否带 `/ws` |
| 连接被立刻关闭 / 1008 | token 不一致 | 两边 token 逐字符对比（注意首尾空格） |
| 401 / 403 | HTTP token 错或没带 | 加 `Authorization: Bearer <token>` 头 |
| 能收到事件，但回复没到群里 | 消息段格式错；群号错；机器人没权限 | 看回执 `retcode` 和桥接日志；先用 §5 的 curl 验证发送 |
| `message` 是字符串不是数组 | 桥接配置 `messagePostFormat` 是 `string` | 改成 `array`，或代码兼容两种（见 `plain_text`） |
| @ 不生效 | `qq` 传了数字而实现要求字符串（或反过来） | 两种都试；NapCat/OneBot v11 推荐字符串 |
| 图片发不出去 | 本地路径在桥接进程里不存在；未开启本地文件转 URL | 用公网 URL 或先测试 `enableLocalFile2Url`；容器场景注意路径映射 |
| 机器人回自己、无限循环 | 没过滤自己发的消息 | 跳过 `user_id == self_id` 或 `post_type == "message_sent"` |
| 过一阵就没反应 | 心跳断了/连接假死 | 检查心跳间隔配置；客户端加超时重连 |
| WSL 里连不上 Windows 上的桥接 | WSL2 与 Windows 网络隔离 | 用 Windows 主机 IP；或把机器人也放 Windows |

---

## 8. 从“玩具”到“能用”，还差这 8 件事

1. **配置与代码分离**：token、群号、端口放 `config.json` 或环境变量；把 `config.json` 加进 `.gitignore`。
2. **日志**：记录收到的每条消息（脱敏）、发出的动作、回执、异常堆栈；出问题第一时间能查。
3. **去重**：同一 `message_id` 只处理一次（桥接重连/网络抖动可能重复投递），用一个带时间窗的集合。
4. **限速**：每个群/每个用户设冷却（例如 3 秒），防止刷屏和被风控盯上。
5. **异常兜底**：单条消息处理失败不要崩掉整个连接；`try/except` 包住业务逻辑，记录后继续。
6. **优雅退出**：收到 `Ctrl+C` 时关闭连接、保存状态。
7. **权限**：管理类动作（禁言、踢人）要判断 `sender.role`，别让普通成员触发。
8. **健康检查**：记录最后一次事件时间；超过 90 秒没动静就告警/重连。

---

## 9. 安全清单（每条都打勾再上线）

- [ ] 机器人用小号，不是主号
- [ ] token 随机、够长，没写进 Git、没截图外传
- [ ] 桥接的 HTTP/WS 只监听 `127.0.0.1`，不暴露公网（除非你清楚后果并加了鉴权/反向代理）
- [ ] 只加入允许的测试群，进群先跟群主打招呼
- [ ] 回复有随机延迟，主动消息有频次上限
- [ ] 不做群发、批量加好友、自动拉群
- [ ] 代码里没有硬编码的密码/二维码/token
- [ ] 知道怎么一键停掉机器人（关进程/拔网线级别）

---

## 10. 不想写代码？两条捷径

- **用现成框架**：AstrBot、NoneBot2 等已经实现了连接、鉴权、心跳、重连、消息解析，你只写业务逻辑。它们通常就是“配一个反向 WS 地址 + token”，详见 `../09-app-interop.md`。
- **先用 HTTP 脚本**：如果只是偶尔发通知（比如服务器告警），一个 `curl`/`requests.post` 就够了，不用常驻进程。

---

## 11. 小练习

1. 把关键词从“你好”扩展成“你好 / hi / hello”三个。
2. 收到“撤回”通知（`notice_type == "group_recall"`）时，在群里发一句“有人撤回了消息”。
3. 给每个用户加 5 秒冷却，冷却期内不重复回复（提示：`dict[user_id] = last_time`）。

<details>
<summary>练习 3 的思路</summary>

用 `time.monotonic()` 记录每个 `user_id` 上次回复的时间，收到消息时比较差值；小于 5 秒就跳过。注意清理过期条目避免内存增长（例如定期删除超过 1 小时的记录）。

</details>
