# 实验 35：日志、指标与请求 ID

**时间**：210 分钟　**难度**：进阶编程　**权限**：普通用户　**产出**：可关联的结构化请求证据

## 核心问题

可观测性不是“多打印几行”。日志解释离散事件，指标描述可聚合趋势，追踪描述一次请求跨组件的路径。请求 ID 把客户端、代理和应用证据连接起来，但它本身不提供真实性或安全边界。

## 1. 创建可观测服务

新建 `/tmp/observable_service.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs
from collections import Counter
from datetime import datetime, timezone
import json
import time
import uuid

metrics = Counter()

class Handler(BaseHTTPRequestHandler):
    def log_message(self, format, *args):
        pass

    def do_GET(self):
        started = time.monotonic()
        request_id = self.headers.get("X-Request-ID") or str(uuid.uuid4())
        parsed = urlparse(self.path)
        query = parse_qs(parsed.query)
        delay = min(float(query.get("delay", ["0"])[0]), 3.0)
        time.sleep(delay)

        if parsed.path == "/metrics":
            status = 200
            payload = {"requests_total": dict(metrics)}
        elif parsed.path == "/error":
            status = 503
            payload = {"error": "temporary", "request_id": request_id}
        else:
            status = 200
            payload = {"ok": True, "path": parsed.path, "request_id": request_id}

        body = json.dumps(payload).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("X-Request-ID", request_id)
        self.end_headers()
        try:
            self.wfile.write(body)
        finally:
            duration_ms = (time.monotonic() - started) * 1000
            metrics[f"{self.command} {parsed.path} {status}"] += 1
            event = {
                "ts": datetime.now(timezone.utc).isoformat(),
                "event": "request_complete",
                "request_id": request_id,
                "method": self.command,
                "path": parsed.path,
                "status": status,
                "duration_ms": round(duration_ms, 2),
                "peer_ip": self.client_address[0],
                "peer_port": self.client_address[1],
            }
            print(json.dumps(event, separators=(",", ":")), flush=True)

ThreadingHTTPServer(("127.0.0.1", 8700), Handler).serve_forever()
```

运行并将标准输出保存到临时日志：

```bash
python3 /tmp/observable_service.py | tee /tmp/observable-service.log
```

## 2. 从客户端到日志

```bash
RID="lab35-$(date +%s)"
curl -sS -D /tmp/lab35-headers.txt \
  -H "X-Request-ID: $RID" \
  -w 'status=%{http_code} total=%{time_total}\n' \
  'http://127.0.0.1:8700/work?delay=0.2'
grep -F "$RID" /tmp/observable-service.log | jq
grep -i '^X-Request-ID:' /tmp/lab35-headers.txt
```

证明同一个 ID 出现在请求、响应和服务日志。然后不提供 ID，让服务生成，并从响应头取回。

不要信任客户端 ID 作为身份凭证；恶意或错误客户端可以重复、伪造它。生产系统通常在可信入口验证或生成 trace/request 标识。

## 3. 日志字段设计

说明每个字段回答的问题：发生于何时、哪次请求、做了什么、结果如何、耗时多少、对端是谁。不要默认记录请求体、Cookie、Authorization 或个人数据。

把错误路径和慢路径各请求三次：

```bash
for i in 1 2 3; do curl -sS -o /dev/null http://127.0.0.1:8700/error; done
for i in 1 2 3; do curl -sS -o /dev/null 'http://127.0.0.1:8700/work?delay=0.3'; done
curl -sS http://127.0.0.1:8700/metrics | jq
```

指标适合回答错误率和请求量趋势；单条日志适合查某次失败细节。当前内存指标只是教学实现，进程重启会归零，也没有直方图或并发安全保证。

## 4. 加入代理

复用实验 25 的 Nginx，把上游改到 8700，入口改到 8699。代理应：

- 接受已有 `X-Request-ID` 或在可信入口生成；
- 将 ID 传给上游；
- 在响应中返回 ID；
- access log 记录 ID、客户端状态、上游地址、上游状态和总耗时。

连续发三个请求，用单个 ID 对齐 curl、代理 access log 与应用 JSON log。画出每一层能测到的耗时范围；代理总耗时与应用处理耗时不应被当成同一指标。

## 5. 异常日志质量检查

向 path 加 2000 个字符、发送非法头或客户端提前断开。日志必须：不泄露完整敏感负载、不因日志格式破坏而崩溃、保留错误类型和请求 ID、限制字段长度。

## 验收清单

- [ ] 日志为每行一个可被 jq 解析的 JSON 事件；
- [ ] 请求 ID 串联客户端、代理和应用；
- [ ] 区分日志、指标与追踪各自适用问题；
- [ ] 慢请求与 503 都可通过字段筛选；
- [ ] 日志未保存令牌、Cookie 或完整任意负载。

<details>
<summary>一级提示：为什么同时需要墙上时间和单调时间？</summary>

UTC 时间用于跨系统对齐事件；单调时钟不受系统校时跳变影响，更适合计算同一进程内的持续时间。
</details>

[下一实验：关联抓包与日志](36-pcap-logs-correlation.md)

