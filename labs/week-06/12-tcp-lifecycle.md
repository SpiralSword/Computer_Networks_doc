# 实验 12：TCP 生命周期——握手、关闭与状态

**时间**：160 分钟　**难度**：基础　**权限**：抓包可选 sudo　**产出**：连接状态时间线

## 核心问题

应用只调用 `connect()`，抓包却能看到 SYN、SYN-ACK、ACK；应用关闭套接字后，内核还可能保留 TIME-WAIT。TCP 生命周期由协议栈执行，应用通过 API 触发并观察结果。

## 1. 捕获短连接

启动上一实验的服务端。终端 B：

```bash
sudo tcpdump -ni lo -tttt -c 20 'tcp port 8601'
```

终端 C：

```bash
printf 'one message\n' | nc -q 1 127.0.0.1 8601
```

标出：

- 三次握手的 flags 与方向；
- 携带应用字节的包；
- 哪一方先发送 FIN；
- ACK 与 FIN 是否独立或合并；
- 是否出现 RST。

无抓包权限时，用 `ss -nto` 高频观察，并保留客户端与服务端日志。

## 2. 放慢关闭过程

新建 `/tmp/tcp_lifecycle_server.py`：

```python
import socket
import time

with socket.create_server(("127.0.0.1", 8602)) as listener:
    connection, peer = listener.accept()
    with connection:
        print("accepted", peer, flush=True)
        while data := connection.recv(4096):
            print("data", data, flush=True)
        print("client sent EOF; waiting 10 seconds", flush=True)
        time.sleep(10)
        connection.sendall(b"final-response\n")
```

终端 A 启动它。终端 B 使用 Python 客户端执行“半关闭”：

```bash
python3 - <<'PY'
import socket

with socket.create_connection(('127.0.0.1', 8602)) as sock:
    sock.sendall(b'request-body')
    sock.shutdown(socket.SHUT_WR)
    print('write side closed; still waiting for response')
    print(sock.recv(4096))
PY
```

等待期间多次运行：

```bash
ss -nto '( sport = :8602 or dport = :8602 )'
```

观察 FIN-WAIT、CLOSE-WAIT 等状态是否出现。时间窗口和内核实现会影响你能捕捉到的状态，记录实际证据。

## 3. 观察 TIME-WAIT

连续创建多个短连接：

```bash
for i in $(seq 1 20); do printf 'x\n' | nc -q 0 127.0.0.1 8601 >/dev/null; done
ss -tan state time-wait | head
```

回答：应用进程已经退出，为什么内核还保留连接记录？TIME-WAIT 通常位于主动关闭方，用于处理迟到报文并避免旧连接片段污染同四元组的新连接。

## 4. 异常关闭对照

在客户端连接仍存在时强制结束自己的实验服务端进程，然后观察客户端错误和抓包中的 RST。只结束已确认 PID 的实验进程，不使用宽泛 `pkill`。

比较 FIN 与 RST：一个表示有序关闭方向，另一个表示连接被拒绝或异常终止。

## 验收清单

- [ ] 标注完整三次握手；
- [ ] 观察至少两个 TCP 生命周期状态；
- [ ] 用半关闭证明“停止发送”不等于“无法接收”；
- [ ] 能解释 TIME-WAIT 的目的；
- [ ] 比较 FIN 与 RST 的客户端现象和包级证据。

<details>
<summary>一级提示：为什么关闭常被描述为四次挥手？</summary>

TCP 是全双工字节流，两个发送方向可以分别关闭；每个方向的 FIN 都需要确认。实际 ACK 与 FIN 可能合并，所以抓包不保证恰好四个独立包。
</details>

[下一实验：流与消息帧](../week-07/13-tcp-stream-framing.md)

