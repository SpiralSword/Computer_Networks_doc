# 实验 36：把抓包、连接状态与日志串成证据链

**时间**：200 分钟　**难度**：进阶　**权限**：抓包通常需要 sudo　**产出**：一次请求的跨观察面时间线

## 核心问题

任何单一观察面都有盲区：客户端不知道服务端内部，应用日志看不到握手重传，加密抓包看不到 HTTP 字段。可靠诊断来自多个观察面的时间、端点和标识关联。

## 1. 明文请求的完整关联

启动实验 35 的服务。终端 B：

```bash
sudo tcpdump -ni lo -s 0 -w /tmp/lab36.pcap -c 40 'tcp port 8700'
```

终端 C：

```bash
RID="lab36-$(date +%s)"
curl -v --trace-time -H "X-Request-ID: $RID" \
  'http://127.0.0.1:8700/work?delay=0.4' -o /dev/null
printf 'request_id=%s\n' "$RID"
```

读取三个观察面：

```bash
tcpdump -nn -tttt -r /tmp/lab36.pcap
tshark -r /tmp/lab36.pcap -Y http.request -T fields \
  -e frame.time_iso -e ip.src -e tcp.srcport -e http.request.method -e http.request.uri -e http.request.line
grep -F "$RID" /tmp/observable-service.log | jq
```

若 tshark 不可用，使用 `tcpdump -A` 查明文 ID。创建时间线：SYN、连接完成、HTTP 请求到达、应用日志完成时间、响应首字节、FIN。

## 2. 用五元组关联连接

请求过程中运行：

```bash
ss -ntpo '( sport = :8700 or dport = :8700 )'
```

记录协议、两端 IP/端口。抓包与 `ss` 可以用端点关联；应用日志目前只有 peer，需要补充服务本地端点字段才能形成完整五元组。修改日志加入 `self.connection.getsockname()`。

## 3. 客户端提前超时

让服务端延迟 2 秒，客户端总时间 0.5 秒：

```bash
RID="timeout-$(date +%s)"
curl -v --max-time 0.5 -H "X-Request-ID: $RID" \
  'http://127.0.0.1:8700/work?delay=2' -o /dev/null
```

同时抓包。回答：

- TCP 是否成功建立？
- HTTP 请求是否到达应用？
- 客户端何时关闭或复位连接？
- 应用完成工作后写响应发生什么？
- 日志应把它记为 200、客户端取消还是写入失败？当前实现有什么盲区？

改进服务日志，使写入 `BrokenPipeError`/`ConnectionResetError` 被记录为独立 outcome，不要让线程堆栈成为唯一证据。

## 4. 加密后的边界

复用实验 24 的 HTTPS 服务或在可观测服务外加 TLS。捕获 8443 请求并比较：

- pcap 可见 IP、端口、包大小、时序、TLS 握手元数据；
- pcap 默认不可见 HTTP 路径和请求 ID；
- 代理/应用日志仍可见解密后的 HTTP 字段；
- 客户端日志可见证书验证与请求结果。

说明为什么生产排障通常需要安全的应用层追踪，而不能只依靠抓包解密。

## 5. 证据可信度

为每个结论注明来源和局限：客户端计时、服务端单调时钟、不同机器时钟偏差、抓包点、代理日志范围。多机时间线必须考虑时钟同步；不要把不同机器的纳秒级时间戳直接当作严格先后。

## 验收清单

- [ ] 一次明文请求至少关联 curl、pcap、ss、应用日志；
- [ ] 时间线标出每个协议阶段；
- [ ] 复现客户端超时但服务端已开始处理；
- [ ] 记录并改进客户端提前关闭的服务端 outcome；
- [ ] 能解释 TLS 抓包和应用日志的互补关系。

<details>
<summary>一级提示：请求 ID 不可见时怎么关联 TLS 流量？</summary>

使用时间窗口、协议、客户端/服务端端点和连接生命周期缩小范围，再用 TLS 终止点之后的代理日志连接到应用请求 ID。
</details>

[下一实验：分层排障](../week-19/37-layered-troubleshooting.md)

