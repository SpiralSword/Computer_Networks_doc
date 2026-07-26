# 协议与分层速查

## 实用 TCP/IP 分层

| 层 | 典型协议/对象 | 核心问题 | 常见观察字段 | 本课程工具 |
|---|---|---|---|---|
| 应用 | HTTP、DNS、自定义协议 | 字节代表什么业务语义 | 名称、方法、路径、状态、ID | curl、dig、日志 |
| 安全会话 | TLS | 对端是谁、如何加密 | SNI、SAN、链、版本、cipher | openssl、curl |
| 传输 | TCP、UDP | 哪两个进程通信、可靠性如何 | 端口、flags、seq、窗口 | ss、nc、tcpdump |
| 网络 | IPv4/IPv6、ICMP | 包去哪个地址、下一跳是谁 | IP、TTL/Hop Limit、路由 | ip、ping、traceroute |
| 链路/虚拟网络 | Ethernet、ARP、bridge | 本链路交给谁 | MAC、邻居、接口、VLAN | ip neigh、tcpdump、Docker |

TLS 常被视作应用与传输之间的会话/安全层；分层模型用于划分职责，不必争论唯一层号。

## 封装与作用域

```text
HTTP 消息
→ TLS records（HTTPS 时）
→ TCP segments / UDP datagrams
→ IP packets
→ link frames
```

| 标识 | 典型作用域 | 解决的问题 |
|---|---|---|
| 应用名称 | DNS/配置定义的范围 | 人和服务如何引用目标 |
| IP 地址 | 可路由网络 | 包送到哪台网络节点/接口 |
| 端口 | 一台主机的传输协议栈 | 数据交给哪个套接字 |
| MAC/邻居地址 | 单个链路 | 帧交给哪个下一跳接口 |
| 请求 ID | 应用/观测系统 | 同一逻辑请求如何关联 |

## TCP 最小模型

连接通常由协议与四元组区分：源 IP、源端口、目的 IP、目的端口。

### 建立

```text
client                         server
  SYN -------------------------->
      <-------------------- SYN,ACK
  ACK -------------------------->
```

### 常见 flags

| Flag | 含义 |
|---|---|
| SYN | 同步序号、请求建立连接 |
| ACK | 确认号有效 |
| FIN | 本方向不再发送数据，有序关闭 |
| RST | 拒绝或异常复位连接 |
| PSH | 提示尽快向应用交付，不能当消息边界 |

关键承诺：有序、可靠的字节流；不承诺应用消息边界、不承诺远端业务已处理。应用必须成帧、限制大小、设置超时并处理重复业务请求。

### 常见状态

| 状态 | 最窄解释 |
|---|---|
| LISTEN | 本地套接字等待新连接 |
| SYN-SENT | 已发 SYN，等待建连结果 |
| ESTAB | 双方 TCP 连接已建立 |
| CLOSE-WAIT | 收到对端 FIN，等待本地应用关闭 |
| FIN-WAIT | 本地主动关闭发送方向，等待对端过程 |
| TIME-WAIT | 主动关闭方暂存连接状态以处理迟到包 |

## UDP 最小模型

- 保留数据报边界；
- 无三次握手和 TCP 连接状态；
- 不承诺送达、顺序或去重；
- `sendto()` 成功不证明远端收到；
- 应用需要时自行增加请求 ID、超时、重试、去重和幂等语义。

## DNS 查询链

```text
应用/系统解析库
→ 本地 stub/转发器
→ 递归解析器（缓存）
→ 根委派 → TLD 委派 → 权威服务器
```

| 记录 | 主要含义 |
|---|---|
| A | 名称的 IPv4 地址 |
| AAAA | 名称的 IPv6 地址 |
| CNAME | 一个名称是另一规范名的别名 |
| NS | 区域权威名称服务器 |
| MX | 邮件交换目标及优先级 |
| TXT | 文本化验证/策略等 |
| PTR | 反向地址到名称 |

TTL 表示缓存可保留记录的时间上限语义；它不保证所有客户端同时更新。

## HTTP 请求与响应

```text
METHOD /path?query HTTP/1.1\r\n
Host: example.test\r\n
Header: value\r\n
\r\n
[body]
```

```text
HTTP/1.1 200 OK\r\n
Content-Type: application/json\r\n
Content-Length: 2\r\n
\r\n
{}
```

| 概念 | 注意点 |
|---|---|
| 安全方法 | GET/HEAD 等语义上只读，不代表实现绝不会写 |
| 幂等方法 | 重复同一请求的目标效果相同；POST 默认不保证 |
| Host | HTTP/1.1 虚拟主机目标；代理可能改写 |
| Content-Length | 消息体字节长度，不是字符数 |
| Cache-Control | 新鲜度与缓存策略，不保证客户端一定缓存 |
| Location | 重定向/创建资源位置，客户端决定后续动作 |

收到 HTTP 4xx/5xx 证明此前很多阶段已成功，不代表请求业务成功。

## TLS 信任链

```text
URL name
  ├─ SNI：客户端告诉服务端希望访问的名称
  └─ hostname verification：客户端将名称与叶证书 SAN 比较

leaf certificate → intermediate CA(s) → trusted root in client store
```

同时检查：证书链签名、信任根、有效期、SAN、用途、撤销策略（环境支持时）、TLS 版本。`-k` 跳过验证，不建立可靠身份。

## 代理与容器

```text
client socket → gateway listener
gateway client socket → upstream listener
```

两段连接可有不同协议、地址、超时和日志。502/504 是 gateway 生成的应用层结果，仍需上游连接和日志确定根因。

容器关键区分：

- container listen：进程在容器 namespace 的地址/端口；
- service name：Docker 网络内 DNS；
- bridge：连接同网络 namespace；
- publish：创建宿主机地址/端口入口；
- EXPOSE：镜像元数据，不等于 publish。

## 症状到阶段

| 症状 | 通常最晚成功 | 下一证据 |
|---|---|---|
| Could not resolve | 应用开始解析 | getent/dig/代理设置 |
| No route / unreachable | 地址已知，选路或返回错误 | ip route get |
| Connection refused | 目标栈可达并明确拒绝 | ss、目标地址/端口、RST |
| Connection timeout | 没收到明确建连结果 | 路由、过滤、SYN 抓包 |
| TLS unknown CA | TCP 与证书交换 | 链与客户端信任库 |
| TLS hostname mismatch | 证书已收到 | URL、SNI、SAN |
| HTTP 404 | HTTP 服务解析请求 | Host、路径、代理改写 |
| HTTP 502 | 客户端到代理正常 | upstream 地址与 error log |
| HTTP 504 | 代理等待上游超时 | connect/read 阶段与直连 |

“通常”不是唯一根因。状态和错误用于缩小范围，最终仍需对照证据。

