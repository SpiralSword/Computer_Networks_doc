# 实验 21：API、CORS、重试与幂等

**时间**：200 分钟　**难度**：进阶基础　**权限**：普通用户；浏览器可选　**产出**：一次跨源失败证据与幂等写操作

## 核心问题

浏览器的同源策略会限制脚本读取跨源响应，但请求可能已经到达服务端。另一方面，客户端在超时后重试写操作，第一次操作也可能已经生效。两者都要求区分“客户端看到了什么”和“服务端实际上做了什么”。

## 1. 两个源

源由 scheme、host、port 共同决定：

```text
前端：http://localhost:8100
API ：http://localhost:8101
```

即使主机相同，端口不同也是不同源。

先创建临时目录，再新建 `/tmp/netlab-frontend/index.html`：

```bash
mkdir -p /tmp/netlab-frontend
```

```html
<!doctype html>
<meta charset="utf-8">
<button id="load">Load API</button>
<pre id="output"></pre>
<script>
document.querySelector('#load').onclick = async () => {
  const output = document.querySelector('#output');
  try {
    const response = await fetch('http://localhost:8101/data');
    output.textContent = await response.text();
  } catch (error) {
    output.textContent = `${error.name}: ${error.message}`;
  }
};
</script>
```

在该目录启动：

```bash
python3 -m http.server 8100 --bind 127.0.0.1
```

## 2. 不允许跨源的 API

新建 `/tmp/cors_api.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = json.dumps({"source": "api", "path": self.path}).encode()
        print("API received", self.command, self.path, dict(self.headers), flush=True)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ThreadingHTTPServer(("127.0.0.1", 8101), Handler).serve_forever()
```

打开 `http://localhost:8100`，点击按钮并查看浏览器开发者工具 Network 与 Console。预测：API 是否收到请求？页面脚本能否读取响应？服务端日志与浏览器错误分别证明什么？

curl 不受浏览器同源策略限制：

```bash
curl -i -H 'Origin: http://localhost:8100' http://localhost:8101/data
```

## 3. 正确允许指定源

API 响应增加：

```python
self.send_header("Access-Control-Allow-Origin", "http://localhost:8100")
self.send_header("Vary", "Origin")
```

重启并验证页面。不要在携带凭据的真实 API 上随意使用 `*`。如果请求含非简单方法或自定义头，浏览器还可能先发 OPTIONS 预检；为其实现明确的方法、头和源允许列表。

用 curl 模拟预检：

```bash
curl -i -X OPTIONS \
  -H 'Origin: http://localhost:8100' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: Content-Type' \
  http://localhost:8101/items
```

## 4. 超时后的重复写入

设计 `/counter` POST：每次调用将内存计数加一。让服务端第一次完成加一后延迟 2 秒再返回，客户端读取超时设为 0.5 秒并自动重试一次。

先预测最终计数。用日志证明客户端第一次没看到响应，不等于服务端没执行。

然后实现 `Idempotency-Key`：

- 客户端为一次逻辑操作生成唯一键；
- 重试复用同一个键；
- 服务端保存键与完整响应；
- 重复键返回保存的响应，不重复加一；
- 同一键配不同请求体返回冲突。

这与实验 10 的 UDP 去重是同一知识节点在 HTTP API 中的迁移。

## 验收清单

- [ ] 证明跨源请求可能已到 API，但响应被浏览器脚本拦截；
- [ ] 能用 scheme/host/port 判断两个 URL 是否同源；
- [ ] 只允许指定源，并理解 `Vary: Origin`；
- [ ] 观察一次超时重试导致的重复副作用；
- [ ] 用幂等键消除同一逻辑操作的重复执行。

<details>
<summary>一级提示：CORS 是谁执行的？</summary>

比较浏览器、curl 与 API 日志。同源策略主要由浏览器约束页面脚本，不是 TCP 或服务端自动阻止请求到达。
</details>

[下一实验：HTTP 性能](22-http-performance.md)
