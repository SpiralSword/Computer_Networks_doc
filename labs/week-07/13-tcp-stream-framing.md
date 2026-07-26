# 实验 13：TCP 是字节流，不是消息队列

**时间**：180 分钟　**难度**：基础编程　**权限**：普通用户　**产出**：带长度前缀的消息帧实现

## 核心问题

一次 `send()` 不保证对应接收端的一次 `recv()`。TCP 保证有序字节流，不保留应用消息边界。应用协议必须自己定义如何从连续字节中切出消息。

## 1. 让错误假设暴露

新建 `/tmp/tcp_naive_server.py`：

```python
import socket

with socket.create_server(("127.0.0.1", 8701)) as listener:
    connection, _ = listener.accept()
    with connection:
        while data := connection.recv(8):
            print(f"recv({len(data)}): {data!r}", flush=True)
```

终端 A 启动。终端 B：

```bash
python3 - <<'PY'
import socket

with socket.create_connection(('127.0.0.1', 8701)) as sock:
    sock.sendall(b'first-message|second-message|')
PY
```

记录服务端每次 `recv(8)` 的内容。消息会按固定接收缓冲上限被切开，分割位置与发送方的逻辑消息无关。

重新启动服务端，客户端改为两次 `sendall()`：

```python
sock.sendall(b'alpha|')
sock.sendall(b'beta|')
```

预测服务端是否一定收到两次。答案不能根据一次本机结果下结论；TCP API 不承诺这种对应关系。

## 2. 比较三种成帧方案

| 方案 | 示例 | 优点 | 必须处理的问题 |
|---|---|---|---|
| 固定长度 | 每条恰好 32 字节 | 解析简单 | 浪费空间、字段受限 |
| 分隔符 | `message\n` | 人类可读 | 转义、缺失分隔符、大小限制 |
| 长度前缀 | `4 字节长度 + 内容` | 可传任意内容 | 长度校验、读取不足 |

本实验实现长度前缀。协议规定：4 字节无符号大端整数表示随后 payload 的字节数，最大 1 MiB。

## 3. 实现精确读取

新建 `/tmp/tcp_framed.py`：

```python
import socket
import struct

MAX_FRAME = 1024 * 1024

def recv_exact(sock, size):
    chunks = []
    remaining = size
    while remaining:
        chunk = sock.recv(remaining)
        if not chunk:
            raise EOFError(f"stream ended with {remaining} bytes missing")
        chunks.append(chunk)
        remaining -= len(chunk)
    return b"".join(chunks)

def send_frame(sock, payload):
    if len(payload) > MAX_FRAME:
        raise ValueError("frame too large")
    sock.sendall(struct.pack("!I", len(payload)) + payload)

def recv_frame(sock):
    (size,) = struct.unpack("!I", recv_exact(sock, 4))
    if size > MAX_FRAME:
        raise ValueError(f"declared frame too large: {size}")
    return recv_exact(sock, size)
```

解释 `!I`、循环读取和最大长度检查各自解决什么问题。

## 4. 验证粘合与拆分都不影响协议

写一个服务端导入这三个函数，连续读取两帧并打印。客户端先把两帧拼成一个字节串一次发送；再改成每次只发送 1～3 个字节。两种情况下服务端都应还原相同两条消息。

可用以下方式生成编码后的帧：

```python
def encode(payload):
    return struct.pack("!I", len(payload)) + payload

wire = encode(b"alpha") + encode(b"beta-beta")
for offset in range(0, len(wire), 3):
    sock.sendall(wire[offset:offset + 3])
```

## 故障挑战

客户端声明长度 1000，却只发送 5 字节后关闭。服务端必须明确报“流提前结束”，不能把 5 字节当作完整消息，也不能无限等待。为连接增加合理读取超时。

## 验收清单

- [ ] 用实验推翻“一次 send 对应一次 recv”；
- [ ] 能比较三种成帧方案；
- [ ] `recv_exact()` 正确处理短读取和 EOF；
- [ ] 拆分发送与合并发送得到相同消息；
- [ ] 拒绝超大声明并处理不完整帧。

<details>
<summary>一级提示：为什么要先限制长度？</summary>

长度字段来自不可信对端。若直接按它分配内存或无限等待，错误或恶意客户端可以耗尽资源。
</details>

[下一实验：超时与背压](14-timeout-backpressure.md)

