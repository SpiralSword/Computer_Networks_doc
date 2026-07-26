# 实验 09：UDP 回显——没有连接也能通信

**时间**：140 分钟　**难度**：基础编程　**权限**：普通用户　**产出**：UDP 客户端、服务端与数据报证据

## 核心问题

UDP 发送的是一份份数据报，不先建立连接，也不保证送达、顺序或只送一次。先不要把“不可靠”理解成“总会丢”；在本机上通常一次就成功，但 API 没有替应用提供可靠性承诺。

## 1. 创建服务端

新建临时文件 `/tmp/udp_server.py`：

```python
import socket

ADDRESS = ("127.0.0.1", 8501)

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.bind(ADDRESS)
    print(f"UDP listening on {ADDRESS}", flush=True)
    while True:
        data, peer = sock.recvfrom(2048)
        print(f"received {data!r} from {peer}", flush=True)
        sock.sendto(b"echo:" + data, peer)
```

开始前标注：哪里声明 UDP、哪里绑定本地端点、哪里获得对端地址、哪里返回数据。

终端 A：

```bash
python3 /tmp/udp_server.py
```

终端 B：

```bash
ss -lunp '( sport = :8501 )'
printf 'hello udp' | nc -u -w 1 127.0.0.1 8501
```

记录 `ss` 的状态。UDP 通常不会显示 TCP 的 LISTEN/ESTAB 状态，因为它没有同样的连接生命周期。

## 2. 创建带超时的客户端

新建 `/tmp/udp_client.py`：

```python
import socket
import sys
import time

target = ("127.0.0.1", int(sys.argv[1]) if len(sys.argv) > 1 else 8501)
message = (sys.argv[2] if len(sys.argv) > 2 else "hello").encode()

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.settimeout(1.0)
    started = time.monotonic()
    sock.sendto(message, target)
    print(f"sent {len(message)} bytes to {target}")
    try:
        data, peer = sock.recvfrom(2048)
        elapsed = (time.monotonic() - started) * 1000
        print(f"received {data!r} from {peer} in {elapsed:.1f} ms")
    except TimeoutError:
        print("timed out: no response observed within 1.0 s")
```

```bash
python3 /tmp/udp_client.py 8501 alpha
python3 /tmp/udp_client.py 8501 beta
```

服务端为什么能回复客户端一个未显式 `bind()` 的端口？运行客户端时另开终端快速观察：

```bash
ss -unap
```

操作系统会为发送端选择临时源端口。

## 3. 向无人监听的 UDP 端口发送

```bash
python3 /tmp/udp_client.py 8599 no-server
```

与 TCP 的 `Connection refused` 对比。你可能看到超时，也可能因本机 ICMP Port Unreachable 很快得到错误，具体取决于套接字行为和系统。关键事实是：`sendto()` 成功只表明数据已交给本机协议栈，不证明远端应用收到。

## 4. 抓取数据报（可选）

终端 C：

```bash
sudo tcpdump -ni lo -vv -X -c 4 'udp port 8501'
```

再运行一次客户端，辨认源/目的 IP、临时源端口、服务端端口、UDP 长度和明文负载。确认一次 `sendto()` 对应的数据报边界在接收端仍然存在。

## 迁移挑战

修改服务端，让消息为 `time` 时返回当前 Unix 时间，其他消息仍回显。要求：

- 协议行为写在记录里；
- 客户端能区分两种响应；
- 未知命令收到明确错误，而不是静默无响应。

## 验收清单

- [ ] 运行自己的 UDP 客户端和服务端；
- [ ] 观察服务端端口与客户端临时端口；
- [ ] 记录有服务与无服务两种结果；
- [ ] 能解释 `sendto()` 返回不等于对方收到；
- [ ] 用抓包或日志证明数据报边界。

<details>
<summary>一级提示：UDP 服务端怎样知道回给谁？</summary>

检查 `recvfrom()` 的第二个返回值；它包含这份数据报的源 IP 和源端口。
</details>

[下一实验：给 UDP 补可靠性](10-udp-reliability.md)

