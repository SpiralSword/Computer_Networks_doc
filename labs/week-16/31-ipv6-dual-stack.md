# 实验 31：IPv6、双栈与地址选择

**时间**：190 分钟　**难度**：进阶　**权限**：普通用户　**产出**：IPv4/IPv6 可达性矩阵

## 核心问题

一个名称可能同时返回 A 与 AAAA，服务也可能只监听 IPv4 或 IPv6。客户端地址选择、网络 IPv6 能力和监听范围共同决定结果。WSL2 是否有公网 IPv6 取决于网络模式，但回环 `::1` 足以完成核心实验。

## 1. 盘点 IPv6

```bash
ip -6 -brief address
ip -6 route
ping -6 -c 2 ::1
cat /proc/sys/net/ipv6/bindv6only
```

识别：`::1` 回环、`fe80::/10` 链路本地、可能存在的全局地址与默认路由。链路本地地址跨接口使用时通常需要接口 zone，例如 `%eth0`。

## 2. 只监听 IPv6 回环

终端 A：

```bash
python3 -m http.server 8600 --bind ::1
```

终端 B：

```bash
ss -lntp '( sport = :8600 )'
curl --noproxy '*' -g -v 'http://[::1]:8600/' -o /dev/null
curl --noproxy '*' -v --connect-timeout 2 http://127.0.0.1:8600/ -o /dev/null
```

URL 中 IPv6 字面量必须用方括号包围，避免与端口冒号混淆。完成实际矩阵，不假定 IPv6 套接字自动接受 IPv4。

## 3. 通配 IPv6 与系统差异

停止服务，改为：

```bash
python3 -m http.server 8600 --bind ::
```

再次测试 `::1` 与 `127.0.0.1`。Linux 的 `bindv6only` 和应用套接字选项会影响 `::` 是否同时接受 IPv4-mapped 连接。记录本机实际行为，并用 `ss` 的 `[::]:8600` 解释，不能把结果推广到所有操作系统。

随后分别运行两个服务：一个绑定 `127.0.0.1:8601`，一个绑定 `[::1]:8601`。验证同一数字端口在不同地址族上的共存情况。

## 4. DNS 双栈与客户端选择

```bash
dig +short example.com A
dig +short example.com AAAA
curl --noproxy '*' -4 -v https://example.com/ -o /dev/null
curl --noproxy '*' -6 -v --connect-timeout 5 https://example.com/ -o /dev/null
```

如果 `-6` 失败，结合 IPv6 默认路由判断是“站点无 AAAA”还是“本地没有 IPv6 路径”。普通客户端可能使用 Happy Eyeballs 类策略并行/快速切换候选地址，避免坏 IPv6 长时间拖慢 IPv4；具体行为以客户端实现为准。

## 5. 双栈故障场景

设计以下诊断：名称有 A/AAAA，服务只在 IPv4 监听，某客户端优先 IPv6 且没有快速回退。列出 DNS、路由、监听、连接四个观察面，并给出至少三种修复层次：服务监听双栈、修复 IPv6 路径、调整名称记录或改善客户端回退。说明各自影响范围。

## 验收清单

- [ ] 识别本机 IPv6 地址和路由能力；
- [ ] 成功访问 `[::1]` 上的 HTTP 服务；
- [ ] 完成 IPv4/IPv6 监听与访问矩阵；
- [ ] 用 A/AAAA、路由和连接证据解释 `curl -4/-6`；
- [ ] 不用“禁用 IPv6”作为未经诊断的默认修复。

<details>
<summary>一级提示：AAAA 存在意味着什么？</summary>

它只声明名称的 IPv6 地址候选，不证明客户端有 IPv6 默认路由、路径可达或服务在该地址监听。
</details>

[下一实验：防火墙与最小暴露](32-firewall-access-control.md)

