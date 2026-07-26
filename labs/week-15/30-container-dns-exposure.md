# 实验 30：容器 DNS、监听地址与服务暴露

**时间**：210 分钟　**难度**：进阶　**权限**：Docker daemon　**产出**：一次“容器内正常、外部不通”诊断报告

## 核心问题

容器服务要可达，至少要同时满足：进程绑定容器可达地址、容器网络允许路径、调用方使用正确名称、宿主机需要时发布端口。少一个条件都会出现不同故障。

## 1. 创建网络与客户端

```bash
docker network create netlab30
docker run -d --name netlab-client --network netlab30 alpine:3.20 sleep 1d
```

## 2. 故意只监听容器回环

```bash
docker run -d --name loopback-api --network netlab30 \
  -p 127.0.0.1:8401:8000 \
  python:3.12-alpine python -m http.server 8000 --bind 127.0.0.1
```

三处测试：

```bash
# 容器自身回环：应能到进程
docker exec loopback-api python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000').status)"

# 同网络另一容器：目标是 loopback-api 的 eth0，不是它的回环
docker exec netlab-client wget -T 2 -qO- http://loopback-api:8000/

# 宿主机发布入口
curl -v --max-time 3 http://127.0.0.1:8401/
```

保存三种结果和 `docker logs loopback-api`。端口已发布仍可能失败，因为转发到容器 eth0:8000 后没有匹配监听。

## 3. 修复绑定范围

```bash
docker rm -f loopback-api
docker run -d --name loopback-api --network netlab30 \
  -p 127.0.0.1:8401:8000 \
  python:3.12-alpine python -m http.server 8000 --bind 0.0.0.0
```

重复三处测试并更新矩阵：

| 绑定 | 容器回环 | 同网络容器 | 宿主发布入口 |
|---|---|---|---|
| 127.0.0.1 |  |  |  |
| 0.0.0.0 |  |  |  |

## 4. 名称解析范围

```bash
docker exec netlab-client getent hosts loopback-api
getent hosts loopback-api || true
```

Docker 内置 DNS 的服务名通常只在关联网络的容器中有效，宿主机不会自动获得相同记录。宿主机应使用发布的地址/端口或显式配置的域名入口。

把客户端临时连接到另一个网络，或启动一个不在 `netlab30` 的一次性容器，验证它不能解析 `loopback-api`。网络作用域同时控制连接与服务发现范围。

## 5. EXPOSE 与 publish

检查镜像元数据：

```bash
docker image inspect python:3.12-alpine
docker port loopback-api
```

`EXPOSE` 是镜像端口意图/元数据，不会自动创建宿主机入口；`-p` 才建立发布映射。进程实际监听仍是第三件事。

清理：

```bash
docker rm -f loopback-api netlab-client
docker network rm netlab30
```

## 验收清单

- [ ] 复现并解释“容器内回环正常、其他位置不通”；
- [ ] 只改变绑定地址完成修复；
- [ ] 证明容器服务名具有网络作用域；
- [ ] 区分监听、EXPOSE、publish 和 DNS；
- [ ] 完成三位置两绑定矩阵并清理资源。

<details>
<summary>一级提示：发布端口为什么没救活回环绑定？</summary>

画出发布流量进入容器时的目的接口/地址。它不会神奇地变成从容器内部发往 `127.0.0.1` 的连接。
</details>

[下一实验：IPv6 与双栈](../week-16/31-ipv6-dual-stack.md)

