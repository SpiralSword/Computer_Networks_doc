# 实验 10：给 UDP 补一小块可靠性

**时间**：160 分钟　**难度**：基础编程　**权限**：普通用户　**产出**：带请求 ID、超时和重试的 UDP 协议

## 核心问题

网络不会替 UDP 应用确认送达。应用可以增加超时与重试，但重试又会带来重复处理。本实验用服务端主动丢弃响应，稳定复现这些问题。

## 1. 定义最小消息格式

请求和响应都使用一行 JSON，经 UTF-8 编码后放在单个数据报中：

```json
{"id":"r-001","op":"upper","value":"network"}
```

成功响应：

```json
{"id":"r-001","ok":true,"result":"NETWORK"}
```

开始前回答：为什么请求 ID 比“收到任意响应就算成功”更可靠？如果上一次迟到的响应被下一次请求误收，会发生什么？

## 2. 可控丢响应服务端

新建 `/tmp/udp_reliable_server.py`：

```python
import json
import socket

address = ("127.0.0.1", 8502)
attempts = {}

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.bind(address)
    print(f"listening on {address}", flush=True)
    while True:
        raw, peer = sock.recvfrom(4096)
        request = json.loads(raw)
        request_id = request["id"]
        attempts[request_id] = attempts.get(request_id, 0) + 1
        result = str(request.get("value", "")).upper()
        print(request_id, "attempt", attempts[request_id], flush=True)

        # Deterministic fault: process the first copy but drop its response.
        if attempts[request_id] == 1:
            print(request_id, "response dropped", flush=True)
            continue

        response = {"id": request_id, "ok": True, "result": result}
        sock.sendto(json.dumps(response).encode(), peer)
```

终端 A 启动服务端。

## 3. 实现超时与有限重试

新建 `/tmp/udp_reliable_client.py`：

```python
import json
import socket
import sys
import time
import uuid

target = ("127.0.0.1", 8502)
request = {
    "id": str(uuid.uuid4()),
    "op": "upper",
    "value": sys.argv[1] if len(sys.argv) > 1 else "network",
}
payload = json.dumps(request).encode()

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.settimeout(0.5)
    for attempt in range(1, 4):
        started = time.monotonic()
        sock.sendto(payload, target)
        try:
            raw, peer = sock.recvfrom(4096)
            response = json.loads(raw)
            if response.get("id") != request["id"]:
                print("ignored response for another request")
                continue
            elapsed = (time.monotonic() - started) * 1000
            print(f"success on attempt {attempt} after {elapsed:.1f} ms: {response}")
            break
        except TimeoutError:
            print(f"attempt {attempt} timed out")
    else:
        raise SystemExit("failed after 3 attempts")
```

```bash
python3 /tmp/udp_reliable_client.py evidence
```

将客户端日志与服务端日志按请求 ID 对齐。事实应该显示：第一次请求已被服务端处理，只是响应被丢弃；客户端无法区分“请求丢了”和“响应丢了”。

## 4. 重试的副作用

把操作想象成 `charge` 或 `increment`。当前服务端若每次收到数据报都先执行副作用，响应丢失会导致重试再次执行。

改进服务端：

1. 用请求 ID 作为幂等键；
2. 第一次处理后缓存完整响应；
3. 重复 ID 不再执行操作，直接返回缓存响应；
4. 同一个 ID 携带不同内容时返回冲突错误。

测试时让日志明确显示 `processed` 或 `replayed`。缓存可以只保存在内存中，本实验不要求持久化。

## 5. 改变时间参数

分别将超时设为 `0.05`、`0.5` 和 `2.0` 秒，服务端在响应前用 `time.sleep(0.2)` 模拟延迟。记录每种设置的尝试次数、总耗时与重复请求数。

回答：超时越短是否永远越好？重试次数越多是否永远更可靠？重试间隔中为什么常加入退避和随机抖动？

## 验收清单

- [ ] 协议包含唯一请求 ID；
- [ ] 超时不会让客户端永久等待；
- [ ] 重试有明确上限；
- [ ] 服务端能识别重复请求并避免重复副作用；
- [ ] 用日志证明一次“处理成功但响应丢失”的情形。

<details>
<summary>完成后核对：可靠性边界</summary>

超时与重试提高成功概率，但无法凭空获得“恰好一次”语义。客户端看不到远端内部状态；要处理副作用，通常需要幂等键、去重存储、事务边界和明确的结果查询机制。
</details>

[下一实验：TCP 回显](../week-06/11-tcp-echo.md)

