# 环境准备：Ubuntu 24.04 on WSL2

本课程以你当前的 Ubuntu 24.04 / WSL2 为主环境。已检测到 Python、Node.js、curl、OpenSSL、`ip`、`ss`、`nc` 和 Docker 客户端；当前受限会话不能使用 sudo，Docker daemon socket 也不可访问。请在你自己的正常 WSL 终端执行本页检查，不要假设受限会话的权限状态等同于日常终端。

## 1. 建立环境快照

在课程目录执行，保存关键输出到第一次实验记录：

```bash
uname -a
sed -n '1,12p' /etc/os-release
python3 --version
curl --version | head -n 2
openssl version
ip -brief address
ip route
ss -lntup
```

你暂时不需要理解全部输出。标注三个问题：有几个接口、哪个接口是回环、默认路由指向哪里。第 2～4 周会回来解释。

## 2. 按需安装观察工具

如果正常 WSL 终端可使用 sudo：

```bash
sudo apt update
sudo apt install -y dnsutils iputils-ping traceroute tcpdump tshark netcat-openbsd jq
```

安装 tshark 时若询问普通用户能否抓包，初学阶段可选择 `No`，需要时使用 sudo。不要为了方便给抓包程序设置不理解的永久高权限。

逐项验证：

```bash
command -v dig ping traceroute tcpdump tshark nc jq
dig example.com
ping -c 2 127.0.0.1
```

后续按周安装，不需要现在全部安装：

```bash
# 第 13 周反向代理
sudo apt install -y nginx

# 第 17 周可选吞吐测试
sudo apt install -y iperf3
```

无 sudo 时仍可完成大部分核心实验：

- DNS 使用 Python `socket.getaddrinfo()` 或在线结果作对照；
- 抓包实验使用课程给出的替代观察面，如 `curl -v`、`openssl s_client`、`ss` 和应用日志；
- 网络隔离使用 Docker；Docker 也不可用时，在不同本地端口运行多个进程；
- 防火墙实验改为规则设计与应用层允许列表，不修改系统规则。

## 3. 检查 Docker

先区分“客户端已安装”和“daemon 可访问”：

```bash
docker version
docker info
docker run --rm hello-world
```

若在 WSL2 中出现 `permission denied ... /var/run/docker.sock`：

1. 如果使用 Docker Desktop，确认 Settings → Resources → WSL Integration 已为当前发行版开启，并重启 WSL 终端。
2. 查看 socket 与用户组：`ls -l /var/run/docker.sock`、`id`、`getent group docker`。
3. 若使用 Linux Docker Engine，按官方安装方式将当前用户加入 `docker` 组后重新登录：`sudo usermod -aG docker "$USER"`。
4. 再运行 `docker run --rm hello-world`，不要通过长期使用 `sudo docker` 掩盖权限配置问题。

加入 `docker` 组等价于给予主机级高权限。只在个人学习机中按明确理解执行。

## 4. WSL2 特有边界

WSL2 通常位于 Windows 宿主机后面的虚拟网络中，因此会出现多层地址和 NAT：

```text
浏览器/Windows → WSL 虚拟网卡 → WSL 进程
                     └→ Docker bridge → 容器进程
```

这会影响实验观察：

- WSL 重启后地址可能变化，不要把当前地址写死为永久配置。
- `localhost` 转发通常让 Windows 访问 WSL 服务，但行为取决于 WSL 设置和 Windows 版本。
- 在 WSL 接口抓到的包可能已经过宿主机的一层转换，和物理以太网抓包不同。
- 组播、二层广播和 IPv6 能力可能受 WSL 网络模式限制；相应实验会提供容器或概念替代路径。

这些不是“错误环境”，而是研究虚拟化与 NAT 的好材料。记录你看到的实际路径，不强求输出与示例逐字一致。

## 5. 端口与进程卫生

课程默认使用 `8000`～`8999` 的本地端口。启动服务前检查：

```bash
ss -lntup | grep ':8000' || true
```

前台服务用 `Ctrl+C` 关闭。若使用后台进程，记录 PID，并用温和信号结束：

```bash
kill <PID>
```

不要使用无范围的 `pkill python`，它可能关闭无关工作。每个实验结束后运行 `ss -lntup`，确认没有遗留服务。

## 6. 预检通过标准

开始实验 01 前，至少满足：

- `python3 -m http.server 8000 --bind 127.0.0.1` 能启动；
- 另一个终端执行 `curl http://127.0.0.1:8000/` 能收到响应；
- `ss -lnt` 能看到 `127.0.0.1:8000`；
- 知道如何用 `Ctrl+C` 关闭服务；
- 已记录 Docker、sudo、抓包工具分别是“可用”还是“使用替代路径”。

如果预检失败，按[排障法](04-troubleshooting.md)记录完整错误，不要跳过环境问题直接进入后续实验。
