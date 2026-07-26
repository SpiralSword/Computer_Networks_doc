# 实验 07：路由、TTL 与路径

**时间**：130 分钟　**难度**：基础　**权限**：普通用户　**产出**：WSL 到公网的数据路径草图

## 核心问题

路由器不会一次知道“完整旅程”，每一跳只根据自己的路由表决定下一跳。TTL 防止包在错误路由中永久循环，traceroute 利用 TTL 到期产生的 ICMP 消息逐步观察路径。

## 1. 比较三种目标的路由决策

```bash
ip route get 127.0.0.1
ip route get "$(hostname -I | awk '{print $1}')"
ip route get 1.1.1.1
```

对每个目标记录输出接口、源 IP、是否存在 `via`。开始前预测：哪一个完全不离开主机，哪一个走默认网关？

## 2. 运行路径探测

```bash
traceroute -n -w 2 -q 1 1.1.1.1
```

若 UDP traceroute 被过滤，再做对照：

```bash
traceroute -n -I -w 2 -q 1 1.1.1.1
traceroute -n -T -p 443 -w 2 -q 1 1.1.1.1
```

某些模式需要额外权限；只运行环境允许的模式。星号表示在等待时间内没有收到该跳的回复，不必然表示后续路径断开。

记录：第一跳是否为 WSL 默认网关、出现了多少私有地址、不同模式的路径是否完全相同。互联网路由可能动态变化，因此不追求固定跳数。

## 3. TTL 的可控实验

```bash
ping -c 1 -t 1 1.1.1.1
ping -c 1 -t 2 1.1.1.1
ping -c 1 -t 4 1.1.1.1
```

Linux `ping -t` 在这里设置 TTL。观察是否收到 `Time to live exceeded`，以及消息来自哪个地址。若策略屏蔽 ICMP，保存无回应结果，并用 traceroute 结果作补充。

解释：TTL 初始值为 1 的包为什么不能到达远端？中间路由器发回的 ICMP 消息与原目标的 Echo Reply 有什么不同？

## 4. 画出 WSL 特有路径

结合 `ip route`、traceroute 与环境信息画图：

```text
WSL 进程 → WSL 虚拟接口 → WSL 默认网关/Windows NAT → 家庭或组织网关 → ISP → 目标
```

只把有证据的节点画实线；推测节点用虚线并注明验证所需证据。你可能无法从 WSL 内观察 Windows 内部的全部转发步骤。

## 故障挑战

解释下面现象，不实际修改路由：

```text
ip route get 203.0.113.10 显示走默认网关；
ping 没有回应；
traceroute 前两跳有地址，之后全是 *。
```

写出至少三种假设，并为每一种设计下一项检查。禁止直接得出“默认路由坏了”。

## 验收清单

- [ ] 能从 `ip route get` 解释第一跳决策；
- [ ] 比较至少两种 traceroute 模式或说明权限限制；
- [ ] 能解释 TTL 与 ICMP Time Exceeded；
- [ ] 路径图明确区分证据与推测；
- [ ] 不把 traceroute 星号等同于目标不可达。

<details>
<summary>一级提示：为什么中间跳可能不回复但目标可达？</summary>

转发普通业务包和生成/返回诊断 ICMP 消息是两种不同工作，设备可以对后者过滤或限速。
</details>

[下一实验：NAT 与端口发布](08-nat-port-forwarding.md)

