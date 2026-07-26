# 实验 14：超时、缓冲区与背压

**时间**：170 分钟　**难度**：进阶基础　**权限**：普通用户　**产出**：超时预算与慢对端实验报告

## 核心问题

`sendall()` 返回并不表示远端应用已经处理，它通常只表示数据已被本地协议栈接受。接收方读取过慢时，内核缓冲区最终填满，压力会反向传到发送方，这就是背压的一种表现。

## 1. 接受但不读取的服务端

新建 `/tmp/tcp_slow_reader.py`：

```python
import socket
import time

with socket.create_server(("127.0.0.1", 8702)) as listener:
    connection, peer = listener.accept()
    with connection:
        print("accepted but not reading", peer, flush=True)
        time.sleep(15)
        print("now closing", flush=True)
```

终端 A 启动。开始前预测：客户端连接是否成功？前几个字节能否发送？什么时候会变慢或超时？

## 2. 有上限的发送实验

新建 `/tmp/tcp_sender.py`：

```python
import socket
import time

chunk = b"x" * 65536
limit = 64 * 1024 * 1024
sent = 0

with socket.create_connection(("127.0.0.1", 8702), timeout=2) as sock:
    sock.settimeout(1.0)
    started = time.monotonic()
    try:
        while sent < limit:
            sock.sendall(chunk)
            sent += len(chunk)
            if sent % (1024 * 1024) == 0:
                print(f"queued {sent // (1024 * 1024)} MiB", flush=True)
    except (TimeoutError, ConnectionError) as error:
        print(type(error).__name__, error)
    finally:
        print(f"stopped after {sent} bytes and {time.monotonic() - started:.2f} s")
```

运行客户端，并在第三个终端观察：

```bash
ss -tin '( sport = :8702 or dport = :8702 )'
```

记录发送了多少数据后停下。具体数值取决于内核缓冲区和自动调优，不与示例比大小，只解释趋势。

## 3. 让接收方慢慢读取

把服务端的 `sleep(15)` 改成循环：每 0.2 秒读取 4096 字节并累计。再次运行，记录客户端总发送时间和 `ss -ti` 中的发送队列变化。说明应用消费速率如何限制端到端吞吐。

## 4. 区分三类超时

为下列超时各写一个场景、计时起点与失败含义：

- 连接超时：等待 TCP 建连；
- 读取超时：连接已建立，等待响应字节；
- 总请求截止时间：从业务操作开始到必须结束。

使用下面的“沉默服务器”验证读取超时不是连接超时：服务器接受连接后等待 5 秒，客户端 `create_connection()` 成功，但 `recv()` 在 1 秒后超时。

## 5. 设计超时预算

假设 API 总预算 1200 ms：DNS、TCP、TLS、代理排队、上游处理、响应传输都消耗时间。给出一份预算表，并保留至少 100 ms 安全余量。解释为什么每一层都设 1200 ms 可能让总耗时远超 1200 ms。

## 验收清单

- [ ] 证明连接成功不等于远端应用正在读取；
- [ ] 观察慢接收方对发送方的反压；
- [ ] 程序有数据量上限和超时，不会无限运行；
- [ ] 能区分连接、读取和总截止时间；
- [ ] 完成一份总和不超过 1200 ms 的超时预算。

<details>
<summary>一级提示：为什么开始时发送很快？</summary>

先问数据被谁接受：远端应用，还是发送端/接收端内核缓冲区。查看 `ss -ti` 的队列与 TCP 状态。
</details>

[下一实验：设计应用层协议](../week-08/15-mini-application-protocol.md)

