# 实验 03：IP、回环与绑定范围

**时间**：120 分钟　**难度**：入门　**权限**：普通用户　**产出**：本机地址可达性矩阵

## 核心问题

同一个服务绑定 `127.0.0.1` 或 `0.0.0.0`，代码没有变化，可访问范围却不同。本实验把“服务运行着”细化为“服务在哪些本地地址上接受连接”。

## 1. 盘点本机地址

```bash
ip -brief address
ip address show dev lo
hostname -I
```

画出至少两个逻辑位置：回环接口 `lo` 与 WSL 的主要网络接口。记录主要 WSL IPv4 地址：

```bash
WSL_IP=$(hostname -I | awk '{print $1}')
printf 'WSL_IP=%s\n' "$WSL_IP"
```

开始前预测下面矩阵，写“成功/失败/不确定”及理由：

| 服务绑定 | 访问 127.0.0.1 | 访问 `$WSL_IP` |
|---|---|---|
| 127.0.0.1 |  |  |
| 0.0.0.0 |  |  |

## 2. 只绑定回环

终端 A：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

终端 B：

```bash
ss -lntp '( sport = :8000 )'
curl -sS -o /dev/null -w 'loopback=%{http_code}\n' http://127.0.0.1:8000/
curl -sS --connect-timeout 2 -o /dev/null -w 'wsl-ip=%{http_code}\n' "http://$WSL_IP:8000/"
```

保存两次结果。通过 WSL 地址失败不代表机器不认识这个地址；检查 `ip address` 可以证明地址属于本机，失败原因是该地址上没有匹配的监听套接字。

## 3. 绑定所有 IPv4 本地地址

停止服务，改为：

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

重复 `ss` 与两个 `curl` 测试。注意：`0.0.0.0` 是监听配置中“所有本地 IPv4 地址”的通配表示，不是客户端通常应该访问的目标地址。

更新预测矩阵为实际结果，并写出唯一改变的变量。

## 4. WSL 与 Windows 的可选验证

在 Windows PowerShell 中尝试：

```powershell
curl.exe -v http://localhost:8000/
```

分别在服务绑定回环和 `0.0.0.0` 时测试。Windows 到 WSL 的 localhost 转发会受 WSL 版本和网络模式影响，因此只记录实际结果，不把它当作本实验核心验收。若失败，记录错误并画出多出的一层：Windows → WSL 虚拟网络 → 服务。

## 故障挑战

模拟“开发服务器在 WSL 内 curl 正常，但同事无法访问”：

1. 服务绑定 `127.0.0.1`；
2. 收集进程存活、回环访问成功、WSL 地址访问失败三类证据；
3. 在不改应用代码的情况下修复；
4. 说明绑定 `0.0.0.0` 为什么也扩大了暴露面。

## 验收清单

- [ ] 画出回环与 WSL 接口，标注各自地址；
- [ ] 完成 2×2 可达性矩阵；
- [ ] 能解释绑定地址与目标地址的区别；
- [ ] 用 `ss` 证明修复前后的监听范围；
- [ ] 说明为什么“监听所有地址”不是默认最安全选择。

<details>
<summary>一级提示：为什么 `$WSL_IP` 访问回环绑定会失败？</summary>

比较两个请求到达本机时使用的“目的 IP”，再与 `ss` 显示的 Local Address 对照。
</details>

[下一实验：子网与路由表](04-subnet-routing-table.md)

