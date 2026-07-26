# 实验 32：防火墙、连接跟踪与最小暴露

**时间**：210 分钟　**难度**：进阶　**权限**：Docker daemon 与隔离容器内 NET_ADMIN　**产出**：访问控制规则与恢复证明

## 安全边界

本实验**不修改 WSL 或 Windows 宿主机防火墙**。所有规则仅应用于名为 `netlab-fw` 的一次性容器 network namespace。开始前准备清理命令：

```bash
docker rm -f netlab-fw
```

## 核心问题

监听地址决定进程接受哪些本地端点，防火墙根据包和连接状态决定流量是否允许经过，应用认证决定请求者能做什么。三者不能互相替代。

## 1. 创建隔离目标

```bash
docker run -d --name netlab-fw --cap-add NET_ADMIN \
  -p 127.0.0.1:8500:8000 \
  python:3.12-alpine python -m http.server 8000 --bind 0.0.0.0
docker exec netlab-fw sh -c 'apk add --no-cache iptables'
curl -sS -o /dev/null -w 'baseline=%{http_code}\n' http://127.0.0.1:8500/
```

保存容器网络与原始规则：

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} gw={{.Gateway}}{{end}}' netlab-fw
docker exec netlab-fw iptables-save
```

## 2. 阻止服务端口

```bash
docker exec netlab-fw iptables -I INPUT 1 -p tcp --dport 8000 -j DROP
docker exec netlab-fw iptables -nvL INPUT --line-numbers
curl -v --max-time 3 http://127.0.0.1:8500/
```

记录 curl 是立即拒绝还是超时，以及 DROP 规则包计数是否增加。`DROP` 通常不回复，`REJECT` 会明确拒绝；客户端现象因此不同。

容器内回环测试也可能被无接口限制的规则阻断：

```bash
docker exec netlab-fw python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000', timeout=2).status)"
```

这说明规则作用域必须包含来源接口/地址，而不是只写端口。

## 3. 恢复并设计最小规则

先精确删除刚插入的第一条规则：

```bash
docker exec netlab-fw iptables -D INPUT 1
curl -sS -o /dev/null -w 'restored=%{http_code}\n' http://127.0.0.1:8500/
```

不要在宿主机照抄。只在容器内设计一组状态化规则：允许回环、允许 `ESTABLISHED,RELATED`、只允许预期来源访问 8000、其余记录并丢弃。先从容器 `inspect` 与服务日志确定发布流量实际来源，再写源网段，不猜地址。

每加一条规则就运行 `iptables -C` 或列出计数，验证命中。保留一个容器外的恢复终端。

## 4. 连接跟踪推理

状态化防火墙允许已建立连接的返回流量，不需要为客户端临时端口逐个写入站规则。画出：客户端发往服务 8000 的新连接，以及服务从 8000 回到客户端临时端口的响应。

回答：为什么只允许“目的端口 8000 的入站包”不足以描述双向会话？`ESTABLISHED` 是 TCP 的 ESTAB 字符串吗，还是防火墙连接跟踪对流的分类？

## 5. 三道边界

| 控制 | 解决的问题 | 不能解决 |
|---|---|---|
| 绑定 127.0.0.1 | 限制本机入口地址 | 用户身份与请求权限 |
| 防火墙允许列表 | 限制网络来源/端口 | 合法来源的应用越权 |
| API 认证授权 | 限制调用者操作 | 未暴露端口的网络可达性 |

清理并证明宿主机规则未改变：

```bash
docker rm -f netlab-fw
```

然后完成[阶段项目四](../../projects/checkpoint-04-container-delivery.md)。

## 无 Docker 路径

不执行宿主机 sudo 规则。改为给 Python 服务增加来源地址日志和 API key 允许列表，完成三道边界对比；Docker 可用后再补做包过滤与计数实验。

## 验收清单

- [ ] 基线、阻断和恢复各有客户端与规则计数证据；
- [ ] 所有防火墙修改仅存在于一次性容器；
- [ ] 能比较 DROP 与 REJECT；
- [ ] 能解释连接跟踪为何允许返回流量；
- [ ] 已删除容器并确认服务端口 8500 不再监听。

<details>
<summary>一级提示：为什么规则需要计数器？</summary>

客户端超时只能说明没得到响应；规则计数增加才直接支持“这条防火墙规则处理了实验流量”。
</details>

[下一实验：延迟、带宽与吞吐](../week-17/33-latency-throughput.md)
