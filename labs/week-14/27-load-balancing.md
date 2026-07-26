# 实验 27：负载均衡与被动失败转移

**时间**：200 分钟　**难度**：进阶　**权限**：普通用户；需 Nginx　**产出**：三后端分配与故障转移证据

## 核心问题

负载均衡器把多个上游视作一个服务入口。轮询只决定新请求交给谁；它不会自动保证实例有相同状态，也不等于完善的健康检查。

## 1. 创建三个可识别后端

新建 `/tmp/backend_instance.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json
import sys

port = int(sys.argv[1])
instance = sys.argv[2]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = json.dumps({"instance": instance, "port": port,
                           "path": self.path,
                           "request_id": self.headers.get("X-Request-ID")}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("X-Instance", instance)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ThreadingHTTPServer(("127.0.0.1", port), Handler).serve_forever()
```

在三个终端运行：

```bash
python3 /tmp/backend_instance.py 8301 A
python3 /tmp/backend_instance.py 8302 B
python3 /tmp/backend_instance.py 8303 C
```

先逐个直连确认实例身份。

## 2. 配置轮询池

新建 `/tmp/netlab-lb.conf`：

```nginx
worker_processes 1;
pid /tmp/netlab-lb.pid;
error_log /tmp/netlab-lb-error.log info;
events { worker_connections 128; }

http {
    log_format pool '$request_id status=$status upstream=$upstream_addr upstream_status=$upstream_status';
    access_log /tmp/netlab-lb-access.log pool;

    upstream app_pool {
        server 127.0.0.1:8301 max_fails=1 fail_timeout=5s;
        server 127.0.0.1:8302 max_fails=1 fail_timeout=5s;
        server 127.0.0.1:8303 max_fails=1 fail_timeout=5s;
    }

    server {
        listen 127.0.0.1:8300;
        location / {
            proxy_pass http://app_pool;
            proxy_set_header X-Request-ID $request_id;
            proxy_connect_timeout 500ms;
            proxy_read_timeout 2s;
        }
    }
}
```

验证并前台运行：

```bash
nginx -t -c /tmp/netlab-lb.conf
nginx -c /tmp/netlab-lb.conf -g 'daemon off;'
```

## 3. 观察分配

```bash
for i in $(seq 1 9); do
  curl -sS -D - http://127.0.0.1:8300/request/$i -o /dev/null | awk '/^X-Instance:/ {print}'
done
tail -n 9 /tmp/netlab-lb-access.log
```

记录每次请求的实例顺序。默认轮询的目标是近似依次分配，不承诺所有时间窗口内绝对均匀；连接复用、失败和 worker 状态都会影响观察。

## 4. 停掉一个实例

只停止实例 B，保留其配置。再次请求九次，记录是否有请求失败、Nginx 是否重试其他实例，以及 B 在 `fail_timeout` 内是否被暂时跳过。

观察 access log 中 `$upstream_addr` 可能包含多个地址，`$upstream_status` 可能包含多次尝试。恢复 B，等待超过 5 秒后验证它重新参与。

## 5. 加权分配

给 A 配置 `weight=2`，B/C 保持默认。恢复全部实例，运行至少 40 次请求并统计 `X-Instance`：

```bash
for i in $(seq 1 40); do
  curl -sS -D - http://127.0.0.1:8300/ -o /dev/null \
    | awk -F': ' 'tolower($1)=="x-instance" {gsub("\r", "", $2); print $2}'
done | sort | uniq -c
```

报告观察比例和样本量，不声称小样本必然精确等于权重。

## 验收清单

- [ ] 三个后端可通过响应头和日志区分；
- [ ] 观察默认轮询分配；
- [ ] 停止单实例后服务入口仍有可用响应；
- [ ] 用日志证明失败尝试和后续上游选择；
- [ ] 通过足够样本观察权重趋势。

<details>
<summary>一级提示：为什么一次客户端请求可能对应多个 upstream 地址？</summary>

代理可以在某个上游连接失败后尝试池中另一个成员；查看同一 access log 行里的地址和状态列表。
</details>

[下一实验：健康检查与会话](28-health-session.md)
