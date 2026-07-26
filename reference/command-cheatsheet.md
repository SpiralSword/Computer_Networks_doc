# 网络实验命令速查

速查表用于忘记语法时找观察工具，不替代“我想证明什么”的思考。命令中的 `<name>`、`<ip>`、`<port>`、`<interface>` 必须替换；高权限命令先确认范围和恢复方式。

## 环境、进程与时间

```bash
uname -a                         # 内核与 WSL 信息
ip -brief address                # 接口与地址摘要
ps -ef                           # 进程
ps -p <pid> -o pid,ppid,cmd      # 精确查看一个进程
date --iso-8601=seconds          # 带时区时间
command -v <tool>                # 工具是否存在
<tool> --help                    # 当前版本参数说明
```

结束实验进程优先在前台按 `Ctrl+C`，或只对确认过的 PID 执行 `kill <pid>`。

## 地址、路由与邻居

```bash
ip -4 -brief address
ip -6 -brief address
ip route                         # IPv4 路由表
ip -6 route                      # IPv6 路由表
ip route get <ip>                # 内核对目标的实际选路
ip neigh                         # ARP/IPv6 邻居缓存
ping -c 4 <ip-or-name>           # ICMP Echo；失败不等于业务不可达
traceroute -n <ip>               # 数字形式路径
traceroute -T -p 443 <ip>        # TCP/443 路径，可能需要权限
```

要回答“包从哪里出去”，优先看 `ip route get` 的 `via`、`dev`、`src`。

## 套接字、端口与连接

```bash
ss -lntp                         # TCP 监听
ss -lunp                         # UDP 端点
ss -ntp                          # TCP 非监听连接
ss -lntp '( sport = :8000 )'     # 精确监听端口
ss -nto '( sport = :8000 or dport = :8000 )'
ss -ti                           # TCP 内部统计/拥塞信息
nc -vz -w 2 <host> <port>        # 只探测 TCP 建连
nc <host> <port>                 # 原始 TCP 字节流
nc -u -w 1 <host> <port>         # UDP 数据报
```

`nc` 建连成功不证明端口背后的应用协议健康。

## DNS

```bash
cat /etc/resolv.conf
getent ahosts <name>              # 走系统名称服务配置
dig <name> A
dig <name> AAAA
dig +noall +answer <name>
dig +short <name>
dig @<resolver> <name> <type>
dig +trace <name>                 # 迭代委派路径
dig +tcp <name>                   # DNS over TCP 对照
dig <name> +time=1 +tries=1       # 有界超时
```

记录 DNS 状态码、QUESTION、ANSWER、TTL、SERVER。`dig` 与应用解析结果不一致时检查 hosts、代理、缓存与地址族。

## HTTP 与计时

```bash
curl -v http://<host>:<port>/<path>
curl -i <url>                     # 响应头 + 体
curl -I <url>                     # HEAD
curl -L <url>                     # 跟随重定向
curl --fail-with-body <url>       # 4xx/5xx 使用非零退出码
curl --connect-timeout 2 --max-time 5 <url>
curl --noproxy '*' <url>          # 本地实验绕过环境代理
curl --resolve <name>:<port>:<ip> <url>
curl -H 'X-Request-ID: demo-1' <url>
curl -X POST -H 'Content-Type: application/json' --data '{"x":1}' <url>
```

阶段计时：

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total}\n' \
  <url>
```

这些字段多数是从开始累计的时间点，阶段耗时需要相减。

## TLS 与证书

```bash
openssl s_client -connect <host>:<port> -servername <name> -showcerts </dev/null
openssl s_client -connect <host>:<port> -servername <name> \
  -verify_hostname <name> -verify_return_error </dev/null
openssl x509 -in <cert.pem> -noout -subject -issuer -dates
openssl x509 -in <cert.pem> -noout -ext subjectAltName
openssl x509 -in <cert.pem> -noout -fingerprint -sha256
openssl verify -CAfile <ca.crt> <server.crt>
curl --cacert <ca.crt> --resolve <name>:<port>:<ip> https://<name>:<port>/
```

`curl -k` 关闭身份验证，只能做诊断对照，不能作为修复。

## 抓包

先用 `-c`、接口和过滤器限制范围：

```bash
sudo tcpdump -D
sudo tcpdump -ni lo -c 30 'tcp port 8000'
sudo tcpdump -ni any -c 20 'host <ip> and port <port>'
sudo tcpdump -eni <interface> -c 20 'arp or icmp'
sudo tcpdump -ni any -s 0 -w /tmp/lab.pcap '<filter>'
tcpdump -nn -tttt -r /tmp/lab.pcap
tcpdump -nn -A -r /tmp/lab.pcap
tshark -r /tmp/lab.pcap -Y 'http.request'
```

常用过滤：

```text
host 127.0.0.1
src host <ip>
dst host <ip>
port 443
tcp port 8000
udp port 53
icmp or icmp6
tcp[tcpflags] & tcp-syn != 0
tcp[tcpflags] & tcp-rst != 0
```

分享 pcap 前检查令牌、Cookie、内部名称和明文数据。

## Docker 网络

```bash
docker version
docker ps
docker port <container>
docker logs <container>
docker exec <container> ss -lnt
docker inspect <container>
docker network ls
docker network inspect <network>
docker compose ps
docker compose logs <service>
docker compose exec <service> getent hosts <other-service>
```

故障定位四问：进程在容器里是否健康、绑定什么地址、服务名解析到什么、端口是否发布到宿主机。

## 性能与受控故障

```bash
ping -c 20 <target>
iperf3 -s
iperf3 -c <server> -t 10
ss -ti
tc qdisc show dev <interface>
```

`tc netem` 只在课程一次性容器中使用：

```bash
tc qdisc add dev eth0 root netem delay 100ms 20ms loss 1%
tc qdisc del dev eth0 root
```

不要在 WSL 主接口照抄。

## 错误处理习惯

```bash
printf 'exit=%s\n' "$?"           # 紧跟目标命令读取退出码
timeout 5s <command>              # 为可能永久等待的实验设置边界
```

保存完整错误首现位置。使用管道时要意识到 `$?` 默认是最后一个管道命令的退出码；诊断脚本可使用 `set -o pipefail`，但先理解它会改变脚本行为。

