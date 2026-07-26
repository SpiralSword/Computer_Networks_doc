# 实验 08：NAT 与端口发布

**时间**：150 分钟　**难度**：基础　**权限**：Docker 路径需要 daemon 权限　**产出**：容器端口转换证据表

## 核心问题

容器里的服务监听 `80`，客户端却访问宿主机 `8080`。端口发布在中间建立了一条转换路径。NAT 改写地址或端口，但不会让未发布的服务自动可达。

## 路径 A：Docker 可用

先确认：

```bash
docker run --rm hello-world
```

### 1. 只有容器内部监听

```bash
docker run -d --name netlab-unpublished nginx:alpine
docker ps
docker port netlab-unpublished
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' netlab-unpublished
```

开始前预测：`curl http://127.0.0.1:8080/` 是否成功？`docker port` 会显示什么？验证：

```bash
curl -v --connect-timeout 2 http://127.0.0.1:8080/
docker exec netlab-unpublished ss -lnt
```

容器内的 `ss` 若不存在，可使用：

```bash
docker exec netlab-unpublished wget -qO- http://127.0.0.1/
```

证明“应用在容器内正常”与“宿主机端口已发布”是两个不同结论。

### 2. 发布到宿主机回环

```bash
docker rm -f netlab-unpublished
docker run -d --name netlab-web -p 127.0.0.1:8080:80 nginx:alpine
docker port netlab-web
ss -lnt '( sport = :8080 )'
curl -sS -D - http://127.0.0.1:8080/ -o /dev/null
```

记录两侧端点：

| 连接段 | 客户端看到的目标 | 服务监听端点 | 转换/转发者 |
|---|---|---|---|
| 宿主机侧 | 127.0.0.1:8080 |  |  |
| 容器侧 |  | 容器:80 |  |

查看容器网络：

```bash
docker inspect netlab-web
docker network inspect bridge
```

只摘录网络模式、容器 IP、端口绑定和网关，不把整份 JSON 塞进记录。

### 3. 制造映射错误

```bash
docker rm -f netlab-web
docker run -d --name netlab-web -p 127.0.0.1:8080:81 nginx:alpine
curl -v --max-time 3 http://127.0.0.1:8080/
docker logs netlab-web
```

宿主机端口可能处于监听状态，但转发目标 `81` 没有应用。比较它与“宿主机 8080 完全未监听”的错误和证据。

恢复并清理：

```bash
docker rm -f netlab-web
```

## 路径 B：Docker 暂不可用

不要跳过概念。运行两个本地端点模拟“外部端口”和“内部服务”，并明确这只是**用户态转发类比，不是真正的内核 NAT**。

终端 A：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

终端 B 新建临时转发器：

```bash
python3 - <<'PY'
import socket
import threading

def relay(src, dst):
    try:
        while data := src.recv(65536):
            dst.sendall(data)
    finally:
        try: dst.shutdown(socket.SHUT_WR)
        except OSError: pass

listener = socket.create_server(('127.0.0.1', 8080))
print('forward 127.0.0.1:8080 -> 127.0.0.1:8000')
while True:
    client, _ = listener.accept()
    upstream = socket.create_connection(('127.0.0.1', 8000))
    threading.Thread(target=relay, args=(client, upstream), daemon=True).start()
    threading.Thread(target=relay, args=(upstream, client), daemon=True).start()
PY
```

终端 C：

```bash
ss -lnt | grep -E ':8000|:8080'
curl -v http://127.0.0.1:8080/
```

停止 8000 后再次访问 8080，观察“入口仍在、上游失败”。记录两段连接。Docker 修复后应返回完成路径 A。

## 阶段收束

用自己的话区分：服务监听、路由、转发/NAT、应用响应。然后完成[阶段项目一](../../projects/checkpoint-01-layered-observation.md)。

## 验收清单

- [ ] 证明容器内服务健康不等于宿主机可访问；
- [ ] 记录宿主机端口与容器端口的映射；
- [ ] 制造并诊断一次错误目标端口；
- [ ] 能说明 `-p 127.0.0.1:8080:80` 三部分含义；
- [ ] 清理自己创建的容器或临时进程。

<details>
<summary>完成后核对：发布表达式</summary>

`127.0.0.1:8080:80` 表示在宿主机回环地址的 8080 端口接收连接，并把流量转发到容器的 80 端口。绑定回环限制了入口范围，但不替代应用自身的认证和安全配置。
</details>

[下一实验：UDP 回显](../week-05/09-udp-echo.md)
