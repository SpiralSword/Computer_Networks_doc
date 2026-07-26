# 实验 22：HTTP 性能——把“慢”拆成阶段

**时间**：180 分钟　**难度**：进阶基础　**权限**：普通用户　**产出**：顺序与并发请求计时报告

## 核心问题

总耗时可能来自 DNS、建连、TLS、服务器排队、应用处理或响应传输。只说“网络慢”无法指导优化。本实验用可控延迟服务器和 curl 计时字段拆分过程。

## 1. 可控延迟服务器

新建 `/tmp/delay_server.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs
import json
import time

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    def do_GET(self):
        query = parse_qs(urlparse(self.path).query)
        delay = min(float(query.get("delay", ["0"])[0]), 3.0)
        time.sleep(delay)
        body = json.dumps({"path": self.path, "delay": delay,
                           "client_port": self.client_address[1]}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ThreadingHTTPServer(("127.0.0.1", 8102), Handler).serve_forever()
```

## 2. 分阶段计时

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup}s connect=%{time_connect}s first_byte=%{time_starttransfer}s total=%{time_total}s\n' \
  'http://localhost:8102/data?delay=0.4'
```

这些时间是从请求开始累计的时间点，不是各阶段独立耗时。计算：

- DNS 阶段约为 `time_namelookup`；
- 连接阶段约为 `time_connect - time_namelookup`；
- 建连后到首字节约为 `time_starttransfer - time_connect`；
- 下载阶段约为 `time_total - time_starttransfer`。

分别使用 delay `0`、`0.1`、`0.5`，每种运行五次，报告中位数而非只挑一次结果。

## 3. 顺序与并发

顺序执行五个 0.5 秒请求：

```bash
time sh -c 'for i in 1 2 3 4 5; do curl -sS -o /dev/null "http://127.0.0.1:8102/item/$i?delay=0.5"; done'
```

并发执行：

```bash
time curl --parallel --parallel-max 5 -sS -o /dev/null \
  'http://127.0.0.1:8102/item/1?delay=0.5' \
  'http://127.0.0.1:8102/item/2?delay=0.5' \
  'http://127.0.0.1:8102/item/3?delay=0.5' \
  'http://127.0.0.1:8102/item/4?delay=0.5' \
  'http://127.0.0.1:8102/item/5?delay=0.5'
```

比较总时间、服务端并发和客户端连接数。并发降低等待总时长，但增加同时占用的连接和服务器资源，不是无限放大越好。

## 4. 连接复用

让同一个 curl 进程请求两个 URL：

```bash
curl -v -o /dev/null \
  'http://127.0.0.1:8102/one' \
  'http://127.0.0.1:8102/two'
```

寻找 `Re-using existing http: connection`，并比较服务端返回的 `client_port`。解释复用为什么减少重复建连成本。若实现或 curl 版本没有复用，以 verbose 输出为准排查 `Connection` 与响应长度。

## 5. 不做错误归因

对下面现象分别提出下一项证据：

- DNS 时间高；
- connect 时间高；
- 首字节时间高；
- 首字节快但 total 很高；
- P50 正常但 P99 很高。

不要把本地服务器实验的绝对数字推广到公网；本实验训练的是分解方法。

## 验收清单

- [ ] 正确把累计时间点换算为阶段耗时；
- [ ] 每个条件至少采样五次并使用中位数；
- [ ] 比较顺序与并发的收益和成本；
- [ ] 用 verbose 输出证明连接是否复用；
- [ ] 为五类慢现象设计对应的下一项观察。

<details>
<summary>一级提示：首字节时间包含什么？</summary>

它是从请求开始到第一个响应字节的累计时间，可能包含 DNS、建连、发送请求、排队和服务端处理，不能直接叫“服务器耗时”。
</details>

[下一实验：TLS 握手](../week-12/23-tls-handshake.md)

