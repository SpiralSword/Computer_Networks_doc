# 实验 18：DNS 缓存、覆盖与解析故障

**时间**：170 分钟　**难度**：进阶基础　**权限**：普通用户　**产出**：DNS 故障决策树

## 核心问题

“域名解析失败”可能发生在应用缓存、系统解析库、本地转发器、递归解析器或权威数据。还可能根本不是 DNS：名称已得到地址，但 TCP/TLS 随后失败。本实验练习隔离这些阶段。

## 1. 比较解析工具的职责

```bash
getent ahosts example.com
dig example.com A
python3 - <<'PY'
import socket
for item in socket.getaddrinfo('example.com', 443, type=socket.SOCK_STREAM):
    print(item)
PY
```

`getent` 和 Python 通常走系统名称服务配置，可能考虑 `/etc/hosts`；`dig` 直接发 DNS 查询，通常不读取 hosts。记录结果是否一致，并解释工具差异。

## 2. 观察 TTL 与缓存迹象

连续运行三次：

```bash
for i in 1 2 3; do dig +noall +answer +stats example.com A; sleep 1; done
```

观察 TTL 是否递减、查询时间是否变化。不同解析器可能刷新、轮换或隐藏缓存行为，不能仅凭“第二次更快”证明具体缓存层。写出你能证明的最窄结论。

列出可能缓存 DNS 的位置：应用进程、浏览器、操作系统/本地代理、递归解析器。说明修改权威记录后为什么不同用户可能短期看到不同结果。

## 3. 不修改系统的名称覆盖

终端 A：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

先请求一个不存在于公共 DNS 的实验名：

```bash
curl -v --connect-timeout 3 http://app.test:8000/
```

环境中的 HTTP 代理可能接管请求。为确保本地直连：

```bash
curl --noproxy '*' -v --connect-timeout 3 http://app.test:8000/
```

再做只对本次 curl 生效的覆盖：

```bash
curl --noproxy '*' --resolve app.test:8000:127.0.0.1 -v http://app.test:8000/
```

`--resolve` 同时保留 URL 中的主机名和指定连接地址，非常适合区分 DNS 问题与后续协议问题。验证 `dig app.test` 仍未改变。

## 4. 四类故障对照

分别保存错误文本与失败阶段：

```bash
# 名称不存在
curl --noproxy '*' -v --connect-timeout 2 http://does-not-exist.invalid/

# 名称被覆盖为本机，但端口错误
curl --noproxy '*' --resolve app.test:8999:127.0.0.1 -v --connect-timeout 2 http://app.test:8999/

# 名称和 TCP 正常，但路径不存在
curl --noproxy '*' --resolve app.test:8000:127.0.0.1 -v http://app.test:8000/missing

# 直接查询一个不响应的保留地址，模拟解析器超时
dig @192.0.2.1 example.com +time=1 +tries=1
```

最后一项只向文档保留地址发送单次普通 DNS 查询；如果本地网络立即返回不可达，也作为实际结果记录。

填表：

| 故障 | 是否得到 IP | TCP 是否建立 | 是否收到 HTTP | 最窄结论 |
|---|---|---|---|---|
| NXDOMAIN/解析失败 |  |  |  |  |
| 错端口 |  |  |  |  |
| 404 |  |  |  |  |
| DNS 超时 |  |  |  |  |

## 5. 建立 DNS 诊断树

决策树至少包含：

1. 应用实际查询了什么名称和记录类型？
2. 系统解析与 `dig` 是否一致？
3. DNS 状态是成功、NXDOMAIN、SERVFAIL 还是超时？
4. 返回地址是否符合预期，TTL 是多少？
5. 用 `--resolve` 绕过后，TCP/TLS/HTTP 是否正常？
6. 是否存在代理、hosts、容器 DNS 或 IPv4/IPv6 差异？

## 验收清单

- [ ] 能解释 `getent`、应用解析与 `dig` 的不同观察面；
- [ ] 使用 `--resolve` 隔离 DNS 与连接问题；
- [ ] 区分不存在、超时、错端口和 HTTP 404；
- [ ] 没有通过永久修改 `/etc/hosts` 或 `resolv.conf` 完成核心实验；
- [ ] 形成一棵可复用 DNS 诊断树。

<details>
<summary>完成后核对：最有价值的对照</summary>

如果正常域名请求失败，而 `curl --resolve name:port:expected_ip` 成功，证据把问题范围缩到了名称解析路径；如果覆盖后仍在 TLS 或 HTTP 阶段失败，就不能把全部责任归给 DNS。
</details>

[下一实验：手写 HTTP](../week-10/19-raw-http.md)

