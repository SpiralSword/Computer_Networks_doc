# 实验 34：在隔离容器中注入延迟、抖动与丢包

**时间**：220 分钟　**难度**：进阶　**权限**：Docker daemon 与容器内 NET_ADMIN　**产出**：可重复性能实验报告

## 安全边界

流量控制只应用于一次性客户端容器的 `eth0`，不修改 WSL 宿主机接口。先准备恢复命令：

```bash
docker rm -f perf-client perf-server
docker network rm netlab-perf
```

## 1. 建立隔离基线

```bash
docker network create netlab-perf
docker run -d --name perf-server --network netlab-perf \
  python:3.12-alpine python -m http.server 8000 --bind 0.0.0.0
docker run -d --name perf-client --network netlab-perf --cap-add NET_ADMIN alpine:3.20 sleep 1d
docker exec perf-client sh -c 'apk add --no-cache curl iproute2 iputils'
```

```bash
docker exec perf-client ping -c 10 perf-server
docker exec perf-client curl -sS -o /dev/null \
  -w 'connect=%{time_connect} first=%{time_starttransfer} total=%{time_total}\n' \
  http://perf-server:8000/
```

保存基线。先预测在客户端出站方向增加 100 ms 延迟后，ping RTT 和一次小 HTTP 请求分别增加多少。注意请求与响应经过的方向不同，netem 放置点会影响结果。

## 2. 注入固定延迟

```bash
docker exec perf-client tc qdisc add dev eth0 root netem delay 100ms
docker exec perf-client tc qdisc show dev eth0
docker exec perf-client ping -c 10 perf-server
docker exec perf-client curl -sS -o /dev/null \
  -w 'connect=%{time_connect} first=%{time_starttransfer} total=%{time_total}\n' \
  http://perf-server:8000/
```

不要只看总耗时，比较 connect 与 first byte。当前规则只控制客户端 eth0 的出站包，所以与“双向各延迟 100 ms”的结果不同。

## 3. 加入抖动与丢包

替换规则：

```bash
docker exec perf-client tc qdisc replace dev eth0 root netem delay 100ms 30ms distribution normal loss 2%
docker exec perf-client ping -c 50 perf-server
```

运行 30 次 HTTP 请求并把每次 total 保存到临时输出，再用 Python 计算 p50、p95、p99：

```bash
docker exec perf-client sh -c '
  for i in $(seq 1 30); do
    curl -sS -o /dev/null -w "%{time_total}\n" http://perf-server:8000/ || echo failure
  done
' > /tmp/netlab-times.txt

python3 - <<'PY'
from statistics import median

values = []
failures = 0
for line in open('/tmp/netlab-times.txt'):
    try:
        values.append(float(line))
    except ValueError:
        failures += 1
values.sort()
def percentile(p):
    if not values:
        return None
    return values[min(len(values) - 1, round((len(values) - 1) * p))]
print({'n': len(values), 'failures': failures,
       'p50': median(values) if values else None,
       'p95': percentile(.95), 'p99': percentile(.99)})
PY
```

30 个样本只能初步观察尾部，不能做高精度 P99 结论。重点是比较基线与故障条件，并报告样本量和失败数。

## 4. 观察 TCP 的应对

在有丢包时传输更大响应，使用以下观察面之一：

```bash
docker exec perf-client ss -ti
docker exec perf-client curl -v http://perf-server:8000/ -o /dev/null
```

可选在服务器容器或宿主机的对应 namespace 抓包，寻找重传与重复 ACK。说明 TCP 的可靠性可能把丢包表现为更高延迟，而应用未必看到数据缺失。

## 5. 恢复并验证

```bash
docker exec perf-client tc qdisc del dev eth0 root
docker exec perf-client tc qdisc show dev eth0
docker exec perf-client ping -c 5 perf-server
docker rm -f perf-client perf-server
docker network rm netlab-perf
```

## 无 Docker 路径

使用实验 22 的 delay 参数模拟服务端处理延迟，并明确它不能模拟网络丢包、TCP 重传或链路抖动。Docker 恢复后补做 netem 核心部分。

## 验收清单

- [ ] 基线与每个故障条件使用相同测量方法；
- [ ] netem 只作用于一次性容器；
- [ ] 报告 p50/p95/p99、样本数和失败数；
- [ ] 用 TCP 证据解释丢包为何可能表现为尾延迟；
- [ ] 删除规则和容器，并验证恢复后的基线。

<details>
<summary>一级提示：2% 丢包为何可能造成超过 2% 的慢请求？</summary>

一次请求包含多个包，任一关键包丢失都可能等待重传；丢包事件与请求不是一一对应关系。
</details>

[下一实验：可观测性证据](../week-18/35-observability-evidence.md)

