# 实验 29：容器网络、namespace 与 bridge

**时间**：210 分钟　**难度**：进阶　**权限**：Docker daemon　**产出**：宿主机与容器网络边界图

## 核心问题

容器共享宿主机内核，但通常拥有自己的 network namespace：接口、地址、路由和端口视图相互隔离。Docker bridge 把容器接到一个虚拟二层/三层网络，端口发布再把宿主机入口连进来。

## 0. 预检

```bash
docker version
docker run --rm hello-world
```

如果 daemon 不可用，回到[环境准备](../../guide/02-environment.md)修复。仍无法使用时，先完成本页的预测、命令阅读和非 Docker 对照，待权限恢复后补做核心证据。

## 1. 创建专用网络

```bash
docker network create netlab15
docker network inspect netlab15
```

记录网络驱动、子网、网关。不要假定地址段与示例相同。

## 2. 运行两个容器

```bash
docker run -d --name web-a --network netlab15 nginx:alpine
docker run -d --name web-b --network netlab15 nginx:alpine
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}} gw={{.Gateway}}{{end}}' web-a web-b
```

对比宿主机与容器视图：

```bash
ip -brief address
ip route
docker exec web-a ip address
docker exec web-a ip route
docker exec web-a cat /etc/resolv.conf
```

Alpine 镜像若缺少 `ip`，用 `docker inspect` 取得地址，或在一次性容器中按需安装 `iproute2`。不要因此误判容器没有接口。

## 3. 容器间名称与连接

```bash
docker exec web-b wget -qO- http://web-a/ | head
docker exec web-b getent hosts web-a
```

用户自定义网络提供容器名称解析。记录 `web-a` 得到的地址，并从 web-a access log 观察来源：

```bash
docker logs web-a
```

## 4. 宿主机不能凭空访问未发布端口

开始前预测：

```bash
curl -v --connect-timeout 2 http://127.0.0.1:8400/
```

web-a 在自己的 namespace 监听 80，但宿主机 8400 没有入口。证明：

```bash
ss -lnt '( sport = :8400 )'
docker port web-a
```

重建 web-a 并发布：

```bash
docker rm -f web-a
docker run -d --name web-a --network netlab15 -p 127.0.0.1:8400:80 nginx:alpine
docker port web-a
curl -sS -D - http://127.0.0.1:8400/ -o /dev/null
```

## 5. 画四个网络视图

至少画：宿主机进程、宿主机回环入口 8400、bridge/网关、web-a eth0:80、web-b eth0 与 Docker DNS。每个地址从 `inspect` 或命令取实际值。

清理：

```bash
docker rm -f web-a web-b
docker network rm netlab15
```

## 验收清单

- [ ] 宿主机和容器的接口/路由视图有明确对照；
- [ ] 容器能通过服务名访问另一容器；
- [ ] 证明容器监听不等于宿主机端口发布；
- [ ] 标出 bridge、容器 IP、网关和发布端口；
- [ ] 只清理自己创建的容器和网络。

<details>
<summary>一级提示：容器里的 localhost 指向哪里？</summary>

回环接口属于当前 network namespace。容器里的 `127.0.0.1` 指向该容器自身，不是 WSL 宿主机，也不是旁边的容器。
</details>

[下一实验：容器 DNS 与暴露](30-container-dns-exposure.md)

