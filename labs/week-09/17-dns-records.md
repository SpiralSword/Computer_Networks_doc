# 实验 17：DNS——名称如何变成地址

**时间**：150 分钟　**难度**：基础　**权限**：普通用户　**产出**：一次 DNS 查询路径与记录表

## 核心问题

应用通常使用名称，IP 层使用地址。DNS 是一个分层、分布式的数据库，不只是“把域名翻译成 IP”。不同记录表达不同信息，递归解析器会替客户端完成多步查询并缓存结果。

## 1. 找到当前解析入口

```bash
cat /etc/resolv.conf
getent ahosts example.com
```

在 WSL2 中，`resolv.conf` 的 nameserver 可能指向 Windows/WSL 提供的转发地址，而不是公网 DNS。记录实际 nameserver，不要手改该文件。

开始前画出假设路径：应用 → 系统解析库 → 当前 nameserver → 递归/权威 DNS。哪些节点是事实，哪些只是推测？

## 2. 查询常见记录

```bash
dig example.com A
dig example.com AAAA
dig example.com NS
dig example.com MX
dig example.com TXT
```

聚焦输出的四个区域：HEADER、QUESTION、ANSWER、SERVER。再使用简洁形式：

```bash
dig +noall +answer example.com A
dig +short example.com AAAA
```

为实际查询到的记录填表：

| 类型 | 回答内容 | TTL | 用途 |
|---|---|---|---|
| A |  |  | IPv4 地址 |
| AAAA |  |  | IPv6 地址 |
| NS |  |  | 区域权威服务器 |
| MX |  |  | 邮件交换 |
| TXT |  |  | 文本化策略/验证等 |

没有某类记录也是合法结果，不要把空 ANSWER 自动当作 DNS 服务失败。检查状态码。

## 3. 观察别名与规范名

选择一个你日常访问的站点：

```bash
dig +noall +answer www.wikipedia.org A
```

如果结果含 CNAME，沿着目标继续查询；若当前站点不使用 CNAME，换一个站点。记录别名链和最终 A/AAAA。解释客户端为什么必须得到最终地址才能建立 IP 连接。

## 4. 递归查询与迭代路径

正常 `dig` 通常请求递归解析器代办。尝试：

```bash
dig +trace example.com
```

找出根、顶级域 `.com`、`example.com` 权威服务器的委派过程。网络策略可能阻止直接访问外部 DNS；若失败，记录失败发生在哪一步，并以普通递归查询为核心证据。

比较：

```bash
dig example.com A
dig +norecurse example.com A
```

当前 nameserver 可能用缓存回答非递归请求，也可能拒绝。只根据 flags 与状态解释实际结果。

## 5. UDP 与 TCP 的 DNS

```bash
dig example.com A
dig +tcp example.com A
```

比较 `SERVER`、查询时间和消息大小。DNS 通常先使用 UDP，但也支持 TCP；响应过大、截断、区域传送等场景可能需要 TCP。现代 DNS 还可能通过 TLS/HTTPS 传输，本实验不展开。

可选抓包：

```bash
sudo tcpdump -ni any -c 10 'port 53'
```

抓包期间运行一次唯一名称查询，标出源临时端口、目的 53、查询 ID、问题与回答。

## 验收清单

- [ ] 识别当前系统 nameserver；
- [ ] 能读懂 QUESTION、ANSWER、状态码、TTL 和 SERVER；
- [ ] 比较 A、AAAA、CNAME、NS、MX、TXT 的用途；
- [ ] 画出递归解析与权威查询的职责边界；
- [ ] 用实际查询比较 DNS over UDP 与 TCP。

<details>
<summary>一级提示：没有 ANSWER 为什么不一定失败？</summary>

同时检查 DNS 状态码、AUTHORITY 区域和你请求的记录类型。名称存在但没有该类型，与名称根本不存在是不同结果。
</details>

[下一实验：缓存与解析故障](18-dns-cache-failures.md)

