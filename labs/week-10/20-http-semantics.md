# 实验 20：HTTP 方法、状态码与头部语义

**时间**：180 分钟　**难度**：基础编程　**权限**：普通用户　**产出**：HTTP 行为矩阵

## 核心问题

HTTP 不只是在 TCP 上传文本，它还定义方法、状态码、资源表示、缓存和重定向等语义。客户端必须区分“请求是否送达”“HTTP 是否成功”“业务结果是否符合预期”。

## 1. 创建语义实验服务器

新建 `/tmp/http_semantics.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json

BODY = json.dumps({"id": 1, "name": "network"}).encode()

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def send_bytes(self, status, body=b"", **headers):
        self.send_response(status)
        self.send_header("Content-Length", str(len(body)))
        for name, value in headers.items():
            self.send_header(name.replace("_", "-"), value)
        self.end_headers()
        if self.command != "HEAD":
            self.wfile.write(body)

    def do_GET(self):
        if self.path == "/resource":
            self.send_bytes(200, BODY, Content_Type="application/json", Cache_Control="max-age=30")
        elif self.path == "/old":
            self.send_bytes(302, Location="/resource")
        elif self.path == "/empty":
            self.send_bytes(204)
        elif self.path == "/error":
            self.send_bytes(503, b"temporarily unavailable\n", Retry_After="2")
        else:
            self.send_bytes(404, b"not found\n")

    def do_HEAD(self):
        self.do_GET()

    def do_POST(self):
        length = int(self.headers.get("Content-Length", "0"))
        body = self.rfile.read(length)
        self.send_bytes(201, body, Location="/resource/2", Content_Type="application/json")

ThreadingHTTPServer(("127.0.0.1", 8002), Handler).serve_forever()
```

启动后用 `ss` 和一次 `/resource` 请求建立基线。

## 2. 方法与状态矩阵

```bash
curl -i http://127.0.0.1:8002/resource
curl -I http://127.0.0.1:8002/resource
curl -i -X POST -H 'Content-Type: application/json' --data '{"name":"dns"}' http://127.0.0.1:8002/items
curl -i http://127.0.0.1:8002/empty
curl -i http://127.0.0.1:8002/missing
curl -i http://127.0.0.1:8002/error
```

填表：

| 请求 | 状态 | 响应体 | 关键头 | 语义 |
|---|---|---|---|---|
| GET resource |  |  |  | 读取表示 |
| HEAD resource |  |  |  | 只取元数据 |
| POST items |  |  |  | 创建结果 |
| GET empty |  |  |  | 成功但无体 |
| GET missing |  |  |  | 客户端目标不存在 |
| GET error |  |  |  | 服务暂不可用 |

## 3. 重定向由客户端决定是否跟随

```bash
curl -i http://127.0.0.1:8002/old
curl -i -L http://127.0.0.1:8002/old
curl -sS -L -o /dev/null -w 'redirects=%{num_redirects} final=%{url_effective} status=%{http_code}\n' http://127.0.0.1:8002/old
```

第一次响应本身不是 `/resource` 内容，而是告诉客户端去另一个位置。记录两次 HTTP 交换。

## 4. curl 进程成功与 HTTP 成功

```bash
curl -sS http://127.0.0.1:8002/error -o /dev/null
printf 'exit=%s\n' "$?"

curl --fail-with-body -sS http://127.0.0.1:8002/error -o /dev/null
printf 'exit=%s\n' "$?"
```

默认 curl 能成功完成 HTTP 交换，即使状态是 503，所以进程退出码可能为 0。调用方必须明确自己的成功标准。

## 5. 缓存语义推理

`Cache-Control: max-age=30` 允许缓存将响应视为新鲜 30 秒。curl 默认不实现浏览器式缓存，不能用它直接观察命中。写出浏览器/代理缓存需要保存的键与新鲜度信息，并回答：服务端已更新资源时，客户端为什么仍可能短暂看到旧内容？

## 验收清单

- [ ] 完成方法—状态行为矩阵；
- [ ] 区分 2xx、3xx、4xx、5xx 的责任范围；
- [ ] 证明重定向需要客户端跟随；
- [ ] 区分 curl 退出码与 HTTP 状态；
- [ ] 能解释 Content-Type、Content-Length、Location、Cache-Control、Retry-After。

<details>
<summary>完成后核对：HEAD 与 204</summary>

HEAD 的响应头应描述对应 GET 的表示，但不发送响应体；204 表示成功且没有响应体。这两者不是连接中断，客户端应通过状态与方法语义判断。
</details>

[下一实验：API、CORS 与重试](../week-11/21-api-cors-retry.md)

