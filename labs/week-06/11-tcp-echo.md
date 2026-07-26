# 实验 11：TCP 回显——连接从哪里出现

**时间**：150 分钟　**难度**：基础编程　**权限**：普通用户　**产出**：TCP 监听与连接端点图

## 核心问题

TCP 服务端先创建监听套接字，`accept()` 后才得到一个代表具体客户端连接的新套接字。一个监听端点可以依次产生许多连接，每条连接由双方地址和端口区分。

## 1. 编写服务端

新建 `/tmp/tcp_echo_server.py`：

```python
import socket

address = ("127.0.0.1", 8601)

with socket.create_server(address) as listener:
    print(f"listening on {address}", flush=True)
    while True:
        connection, peer = listener.accept()
        with connection:
            print(f"accepted peer={peer} local={connection.getsockname()}", flush=True)
            while data := connection.recv(4096):
                print(f"received {len(data)} bytes: {data!r}", flush=True)
                connection.sendall(b"echo:" + data)
            print(f"closed peer={peer}", flush=True)
```

在代码旁写出 `bind/listen/accept/recv/send` 分别发生在哪一阶段。`socket.create_server()` 封装了 bind 与 listen，但没有跳过它们。

终端 A：

```bash
python3 /tmp/tcp_echo_server.py
```

## 2. 连接并观察四元组

终端 B：

```bash
nc 127.0.0.1 8601
```

输入一行但先不要退出。终端 C：

```bash
ss -lntp '( sport = :8601 )'
ss -ntp '( sport = :8601 or dport = :8601 )'
```

分别找到：

- 一条 LISTEN，通常只有本地端点；
- 一条服务端视角的 ESTAB；
- 一条客户端视角的 ESTAB。

把连接写成四元组：源 IP、源端口、目的 IP、目的端口。客户端源端口由系统临时分配。

## 3. 两个客户端

再开终端 D，运行第二个 `nc`。比较两个客户端的临时源端口。服务端监听端口仍只有一个，但存在两条独立连接。

当前示例服务端一次只处理一个连接，因此第二个连接可能已经由内核排队，却暂时收不到应用响应。关闭第一个 `nc` 后观察第二个是否开始工作。这是并发模型造成的应用行为，不是 TCP 不能有多个连接。

## 4. 对比 UDP

填表，不查答案先写：

| 行为 | UDP 实验 | TCP 实验 |
|---|---|---|
| 建立连接 |  |  |
| 服务端接收 API |  |  |
| 消息边界 |  | 下周验证 |
| 丢失/顺序承诺 |  |  |
| `ss` 典型状态 |  |  |

## 迁移挑战

让服务端为每个连接分配递增编号，并在响应中带上编号。验证两个客户端的数据不会被应用混到同一连接。暂不要求多线程；按顺序处理即可。

## 验收清单

- [ ] 运行 TCP 客户端与服务端；
- [ ] 从 `ss` 找到监听套接字和已建立连接；
- [ ] 记录两个不同客户端的四元组；
- [ ] 能解释监听套接字与 `accept()` 返回套接字的区别；
- [ ] 解释第二客户端等待是应用串行处理，而非端口只能有一个连接。

<details>
<summary>一级提示：一个端口怎样容纳多个连接？</summary>

不要只看服务端端口；比较两条连接的完整四元组，尤其是客户端临时源端口。
</details>

[下一实验：TCP 生命周期](12-tcp-lifecycle.md)

