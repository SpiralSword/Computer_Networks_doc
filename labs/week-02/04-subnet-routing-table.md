# 实验 04：子网与路由表

**时间**：140 分钟　**难度**：基础　**权限**：普通用户　**产出**：五个目标地址的路由决策表

## 核心问题

主机发送 IP 包前，需要决定目标是否在直连网络，以及应该交给哪个接口或下一跳。子网掩码不是一道孤立的二进制算术题，它直接参与这个决定。

## 1. 读自己的地址与前缀

```bash
ip -4 -brief address
ip -4 route
```

找到类似 `172.x.y.z/20` 的地址。斜线后的数字是网络前缀长度。不要假定你的实际值与示例相同。

用 Python 标准库计算当前接口所在网络，将占位值替换为你的 CIDR：

```bash
python3 - <<'PY'
import ipaddress

iface = ipaddress.ip_interface('172.20.10.5/20')  # 改成你的值
print('host       =', iface.ip)
print('netmask    =', iface.netmask)
print('network    =', iface.network.network_address)
print('broadcast  =', iface.network.broadcast_address)
print('hosts      =', iface.network.num_addresses - 2)
PY
```

再用纸笔完成一次：把 IP 和掩码转成二进制，执行按位 AND，确认得到相同网络地址。工具负责校验，不代替第一次推导。

## 2. 让内核展示路由选择

选择以下目标，逐个运行：

```bash
ip route get 127.0.0.1
ip route get "$WSL_IP"
ip route get 1.1.1.1
ip route get 192.0.2.1
```

若新终端没有 `$WSL_IP`，重新执行：

```bash
WSL_IP=$(hostname -I | awk '{print $1}')
```

填表：

| 目标 | 匹配路由 | 输出接口 | 下一跳 `via` | 源地址 `src` |
|---|---|---|---|---|
| 127.0.0.1 |  |  |  |  |
| WSL 自身地址 |  |  |  |  |
| 默认网关 |  |  |  |  |
| 1.1.1.1 |  |  |  |  |
| 192.0.2.1 |  |  |  |  |

`ip route get` 展示内核会采用的决策，不会真正向目标发送应用数据。

## 3. 验证最长前缀匹配

阅读 `ip route`，通常会同时存在直连网络和 `default`。对一个位于直连前缀内的地址，内核应选择更具体的直连路由；对公网地址则选择默认路由。

用 Python 比较三个重叠网络：

```bash
python3 - <<'PY'
import ipaddress

target = ipaddress.ip_address('10.1.2.99')
routes = [
    ipaddress.ip_network('0.0.0.0/0'),
    ipaddress.ip_network('10.0.0.0/8'),
    ipaddress.ip_network('10.1.2.0/24'),
]
matches = [r for r in routes if target in r]
print('matches:', matches)
print('chosen :', max(matches, key=lambda r: r.prefixlen))
PY
```

改变目标为 `10.9.0.1` 和 `203.0.113.7`，预测并验证选择。

## 4. 子网规划小任务

你需要为前端、API、数据库各安排至少 30 个 IPv4 地址，且网络不能重叠。以 `10.20.0.0/24` 为总范围：

1. 选择合适的子网前缀；
2. 写出每个子网的网络地址、可用主机范围和广播地址；
3. 用 `ipaddress.ip_network(...).subnets()` 校验；
4. 解释为什么不能把网络地址和广播地址分给普通主机。

## 故障挑战

一份配置把主机写成 `10.20.0.70/26`，网关写成 `10.20.0.1`。不用实际修改网络，判断网关是否与主机处于同一 `/26` 子网，并给出计算证据和一个可行修复。

## 验收清单

- [ ] 能从 CIDR 计算网络地址和地址范围；
- [ ] 完成五个目标的路由决策表；
- [ ] 能解释直连路由、下一跳、默认路由和源地址；
- [ ] 能用最长前缀匹配解释路由选择；
- [ ] 子网规划无重叠并通过 Python 校验。

<details>
<summary>完成后核对：规划题</summary>

每组至少 30 个可用地址需要 `/27`（32 个总地址、通常 30 个主机地址）。例如 `10.20.0.0/27`、`10.20.0.32/27`、`10.20.0.64/27`。`10.20.0.70/26` 属于 `10.20.0.64/26`，而 `10.20.0.1` 属于 `10.20.0.0/26`，不在同一子网。
</details>

[下一实验：ARP 与 ICMP](../week-03/05-arp-icmp.md)

