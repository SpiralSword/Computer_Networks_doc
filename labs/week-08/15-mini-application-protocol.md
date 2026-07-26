# 实验 15：设计一个可演进的应用层协议

**时间**：190 分钟　**难度**：进阶基础　**权限**：普通用户　**产出**：NetLab/1 协议说明与实现

## 场景

你要给本地诊断服务设计一个简单 TCP 协议。协议必须能区分请求、关联响应、表达错误并为未来演进留出版本字段。这里采用“每行一个 JSON 对象”，重点是协议设计，不重复实现二进制成帧。

## 1. 先写协议，再写代码

协议名：`NetLab/1`。每帧为一行 UTF-8 JSON，以 `\n` 结束，单帧最大 4096 字节。

请求公共字段：

| 字段 | 类型 | 必需 | 含义 |
|---|---|---|---|
| `version` | integer | 是 | 固定为 1 |
| `id` | string | 是 | 客户端生成的请求 ID |
| `op` | string | 是 | `ping`、`echo` 或 `add` |
| `args` | object | 是 | 操作参数 |

响应公共字段：`version`、`id`、`ok`；成功时包含 `result`，失败时包含 `error.code` 与 `error.message`。

示例：

```json
{"version":1,"id":"q1","op":"add","args":{"a":2,"b":3}}
{"version":1,"id":"q1","ok":true,"result":5}
```

开始前写出未知操作、缺字段、错误类型、版本不支持时的响应，不允许用断开连接作为所有错误的唯一表达。

## 2. 实现服务端

新建 `/tmp/netlab_protocol_server.py`：

```python
import json
import socket

MAX_LINE = 4096

def response(request):
    request_id = request.get("id")
    if request.get("version") != 1:
        return {"version": 1, "id": request_id, "ok": False,
                "error": {"code": "BAD_VERSION", "message": "version 1 required"}}
    op = request.get("op")
    args = request.get("args")
    if not isinstance(request_id, str) or not isinstance(args, dict):
        return {"version": 1, "id": request_id, "ok": False,
                "error": {"code": "BAD_REQUEST", "message": "id and args are required"}}
    if op == "ping":
        result = "pong"
    elif op == "echo":
        result = args.get("value")
    elif op == "add" and all(isinstance(args.get(k), (int, float)) for k in ("a", "b")):
        result = args["a"] + args["b"]
    else:
        return {"version": 1, "id": request_id, "ok": False,
                "error": {"code": "UNKNOWN_OPERATION", "message": "unsupported operation or arguments"}}
    return {"version": 1, "id": request_id, "ok": True, "result": result}

with socket.create_server(("127.0.0.1", 8801)) as listener:
    print("NetLab/1 on 127.0.0.1:8801", flush=True)
    while True:
        connection, peer = listener.accept()
        with connection, connection.makefile("rwb") as stream:
            connection.settimeout(10)
            for raw in stream:
                if len(raw) > MAX_LINE:
                    break
                try:
                    request = json.loads(raw)
                    reply = response(request)
                except (json.JSONDecodeError, TypeError) as error:
                    reply = {"version": 1, "id": None, "ok": False,
                             "error": {"code": "INVALID_JSON", "message": str(error)}}
                stream.write(json.dumps(reply, separators=(",", ":")).encode() + b"\n")
                stream.flush()
```

先逐段说明，再运行。标出传输层边界、应用成帧、语法解析、语义验证和业务处理五个位置。

## 3. 使用通用客户端测试

```bash
printf '%s\n' \
  '{"version":1,"id":"q1","op":"ping","args":{}}' \
  '{"version":1,"id":"q2","op":"echo","args":{"value":"hello"}}' \
  '{"version":1,"id":"q3","op":"add","args":{"a":2,"b":3}}' \
  | nc 127.0.0.1 8801
```

一条 TCP 连接发送三个请求。通过 ID 对齐响应，验证顺序。然后发送未知操作和错误参数。

## 4. 写正式客户端

客户端至少做到：自动生成 ID、设置连接和读取超时、验证响应版本与 ID、将远端错误与网络错误分开显示。可以复用 `json`、`socket.makefile()` 与 `uuid` 标准库。

禁止把所有异常捕获成一句 `failed`；至少区分：连接失败、超时、响应不是 JSON、响应 ID 不匹配、协议错误响应。

## 迁移挑战

增加 `stats` 操作，返回服务启动以来处理的成功、协议错误和连接数。先更新协议说明，再更新服务端。说明新增字段对旧客户端是否兼容。

## 验收清单

- [ ] 协议说明先于实现且与实现一致；
- [ ] 请求和响应可用 ID 关联；
- [ ] 语法错误、语义错误和网络错误可区分；
- [ ] 帧有大小上限，连接有超时；
- [ ] 一个连接能处理多个请求。

<details>
<summary>一级提示：为什么错误也要有结构？</summary>

客户端需要稳定区分可重试网络失败、请求本身错误和服务端业务错误。只返回自然语言会迫使客户端解析文本。
</details>

[下一实验：协议故障诊断](16-protocol-debugging.md)

