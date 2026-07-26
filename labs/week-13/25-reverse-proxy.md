# 实验 25：反向代理——把一条请求拆成两段连接

**时间**：200 分钟　**难度**：进阶　**权限**：普通用户；需 Nginx 或替代路径　**产出**：客户端—代理—上游请求图

## 核心问题

反向代理接受客户端连接，再作为客户端连接上游。它不是透明地把同一条 TCP 连接“延长”：两段连接拥有不同端点、超时和日志，代理还可能改写路径与头部。

## 1. 创建可观察上游

新建 `/tmp/upstream.py`：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = json.dumps({
            "path": self.path,
            "peer": self.client_address,
            "host": self.headers.get("Host"),
            "x_forwarded_for": self.headers.get("X-Forwarded-For"),
            "x_forwarded_proto": self.headers.get("X-Forwarded-Proto"),
            "x_request_id": self.headers.get("X-Request-ID"),
        }, indent=2).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

ThreadingHTTPServer(("127.0.0.1", 8201), Handler).serve_forever()
```

启动并直接验证：

```bash
python3 /tmp/upstream.py
curl -sS http://127.0.0.1:8201/direct | jq
```

## 2. 配置普通用户 Nginx

如未安装，在正常 WSL 终端按环境指南安装 `nginx`。新建 `/tmp/netlab-nginx.conf`：

```nginx
worker_processes 1;
pid /tmp/netlab-nginx.pid;
error_log /tmp/netlab-nginx-error.log info;

events { worker_connections 128; }

http {
    access_log /tmp/netlab-nginx-access.log combined;

    server {
        listen 127.0.0.1:8200;

        location /api/ {
            proxy_pass http://127.0.0.1:8201/;
            proxy_set_header Host $host;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Request-ID $request_id;
        }
    }
}
```

验证配置并前台运行：

```bash
nginx -t -c /tmp/netlab-nginx.conf
nginx -c /tmp/netlab-nginx.conf -g 'daemon off;'
```

如果系统 Nginx 编译时要求固定前缀，可加 `-p /tmp/`，并根据 `nginx -t` 的明确错误调整临时路径。

## 3. 对比直连与代理

```bash
curl -sS http://127.0.0.1:8201/api/demo | jq
curl -sS http://127.0.0.1:8200/api/demo | jq
ss -ntp | grep -E ':8200|:8201'
tail -n 5 /tmp/netlab-nginx-access.log
tail -n 10 /tmp/netlab-nginx-error.log
```

注意第二次上游看到的 path。`location /api/` 配合带尾斜线的 `proxy_pass .../` 会把匹配前缀替换掉，所以 `/api/demo` 到上游成为 `/demo`。

填表：

| 段 | 连接发起者 | 目标端点 | Host | 可用日志 |
|---|---|---|---|---|
| 客户端 → 代理 |  |  |  |  |
| 代理 → 上游 |  |  |  |  |

## 4. 请求 ID 串联证据

当前 `$request_id` 由 Nginx 生成并传给上游。修改 access log 格式，让代理日志也包含 `$request_id`：

```nginx
log_format with_id '$request_id $remote_addr "$request" $status upstream=$upstream_addr';
access_log /tmp/netlab-nginx-access.log with_id;
```

重载前先 `nginx -t`。前台进程可停止后重启，避免操作系统服务与实验进程混淆。发三个请求，用 ID 对齐代理日志和响应里的上游观察。

## 无 Nginx 替代路径

若暂时无法安装，使用 Python `http.server` + `http.client` 写一个只代理 GET 的用户态程序：监听 8200，向 8201 发起新请求，复制响应并添加请求 ID。必须在记录中注明它缺少 Nginx 的成熟解析、连接管理和安全能力；环境恢复后返回主路径验证配置。

## 验收清单

- [ ] 直接请求与代理请求都成功；
- [ ] 证明存在两段独立 TCP/HTTP 交换；
- [ ] 观察路径改写与转发头；
- [ ] 用请求 ID 对齐至少两个观察面；
- [ ] 能解释代理为什么看到客户端，而上游通常只看到代理连接。

<details>
<summary>一级提示：路径为什么少了 `/api/`？</summary>

同时比较 `location` 与 `proxy_pass` URI 是否带尾斜线。Nginx 会根据是否提供 URI 采用不同的转发规则。
</details>

[下一实验：代理故障](26-proxy-failures.md)

