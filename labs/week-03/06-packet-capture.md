# 实验 06：第一次抓包——把分层模型变成证据

**时间**：140 分钟　**难度**：基础　**权限**：抓包通常需要 sudo　**产出**：一次 HTTP 会话的逐包注释

## 核心问题

分层模型不是需要背诵的七个名词，而是不同职责和观察字段的组合。本实验抓取一次本地 HTTP 请求，在同一批数据中辨认链路、IP、TCP 与 HTTP 信息。

## 1. 建立基线

终端 A：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

终端 B 先确认：

```bash
curl -sS -o /dev/null -w 'status=%{http_code}\n' http://127.0.0.1:8000/
```

开始前画出你预计看到的顺序：建立 TCP、发送 HTTP 请求、返回 HTTP 响应、关闭 TCP。标出哪些是你的猜测。

## 2. 捕获有限范围的数据

终端 B：

```bash
sudo tcpdump -i lo -nn -s 0 -c 30 -w /tmp/netlab-http.pcap 'tcp port 8000'
```

终端 C 发起一次请求：

```bash
curl -sS http://127.0.0.1:8000/ -o /dev/null
```

等待抓包达到数量上限；若请求结束后命令仍等待，按 `Ctrl+C`。`/tmp` 文件是临时实验产物。

阅读摘要：

```bash
tcpdump -nn -tttt -r /tmp/netlab-http.pcap
```

阅读 ASCII 负载：

```bash
tcpdump -nn -A -r /tmp/netlab-http.pcap 'tcp port 8000'
```

无抓包权限时，用下面三种证据替代，并在记录中标注局限：

```bash
curl -v --trace-time http://127.0.0.1:8000/ -o /dev/null
ss -tnp '( sport = :8000 or dport = :8000 )'
journalctl --no-pager -n 5 2>/dev/null || true
```

## 3. 注释会话

从抓包中寻找并编号：

1. 客户端 SYN；
2. 服务端 SYN-ACK；
3. 客户端 ACK；
4. 包含 `GET /` 的数据；
5. 包含状态行的响应数据；
6. FIN/ACK 关闭过程。

实际中一个步骤可能跨多个包，ACK 也可能与数据合并。以实际字段为准，不强行套六行模板。

为一个数据包填写：

| 层次 | 可观察字段 | 本包的值 | 该层职责 |
|---|---|---|---|
| 链路/接口 | 捕获接口 |  | 本机交付媒介 |
| 网络 | 源/目的 IP |  | 跨网络寻址 |
| 传输 | 源/目的端口、flags、seq |  | 进程间传输 |
| 应用 | 方法、路径或状态码 |  | Web 请求语义 |

回环抓包可能显示一种特殊链路封装且没有普通以太网 MAC，这恰好说明“分层的具体封装取决于接口”。

## 4. 用过滤器回答问题

```bash
tcpdump -nn -r /tmp/netlab-http.pcap 'tcp[tcpflags] & tcp-syn != 0'
tcpdump -nn -r /tmp/netlab-http.pcap 'tcp[tcpflags] & tcp-fin != 0'
tcpdump -nn -A -r /tmp/netlab-http.pcap 'tcp[((tcp[12] & 0xf0) >> 2):4] = 0x47455420'
```

最后一条过滤器较复杂，不要求背诵；目标是理解抓包工具可以按字段和负载缩小证据范围。

## 故障挑战

请求未监听的 `8001`，同时抓取 `tcp port 8001`。比较正常会话与失败会话：失败路径中最晚出现在哪个协议阶段？是否出现 HTTP 字节？用包而不是错误文本回答。

## 验收清单

- [ ] 保存一次成功会话的有限范围 pcap 或完整替代证据；
- [ ] 标注握手、请求、响应和关闭；
- [ ] 能从一个包中区分 IP、端口与 HTTP 字段；
- [ ] 证明未监听端口的失败没有进入 HTTP 阶段；
- [ ] 删除或妥善处理可能包含敏感内容的抓包，并关闭服务。

<details>
<summary>完成后核对：未监听端口</summary>

本地内核通常对 SYN 立即返回 RST，`curl` 显示拒绝连接。抓包中没有成功三次握手，也没有 HTTP 请求字节。
</details>

[下一实验：路由路径](../week-04/07-routing-path.md)

