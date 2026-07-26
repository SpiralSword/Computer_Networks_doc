# 计算机网络知识地图

知识图不是术语列表。每条边必须写因果或数据关系，并能指向实验中的证据。先闭卷填写，再与下方骨架核对。

## 1. 一次请求主干

把占位内容替换为自己的结业系统实际值：

```mermaid
flowchart TD
    U[URL: scheme + host + port + path]
    D[名称解析: host -> A/AAAA]
    R[路由选择: dst -> interface/next hop/src]
    L[链路交付: neighbor/MAC or virtual bridge]
    T[TCP: four-tuple + handshake + byte stream]
    S[TLS: SNI + certificate chain + SAN + keys]
    H[HTTP: method + path + headers + status]
    G[Gateway: client connection + upstream connection]
    C[Container: publish + bridge + DNS + namespace]
    A[Application: handler + dependency + response]
    O[Observability: request ID + logs + metrics + pcap]

    U --> D --> R --> L --> T --> S --> H --> G --> C --> A --> O
```

在每个节点旁补充：正常证据、典型失败、第一项检查。

## 2. 封装关系

```text
应用消息（HTTP/DNS/自定义协议）
└── 传输层：TCP 字节流 / UDP 数据报
    └── 网络层：IP 源/目的与路由
        └── 链路/虚拟网络：下一跳与帧
```

补充解封装方向，并解释端口、IP、MAC/虚拟接口各自在哪个范围内起作用。

## 3. 故障树

```mermaid
flowchart TD
    F[请求失败]
    F --> N{得到预期地址?}
    N -- no --> DNS[DNS/hosts/代理/缓存]
    N -- yes --> C{TCP 建立?}
    C -- no --> NET[监听/端口/路由/过滤/NAT]
    C -- yes --> TLS{需要 TLS 且验证成功?}
    TLS -- no --> CERT[链/SAN/SNI/时间/版本]
    TLS -- yes --> HTTP{收到 HTTP 响应?}
    HTTP -- no --> TIME[超时/协议错误/连接中断]
    HTTP -- yes --> STATUS{状态和内容正确?}
    STATUS -- no --> APP[代理路径/上游/应用/业务]
    STATUS -- yes --> OK[成功]
```

为每个叶节点补一条最有信息增益的命令和它的局限。

## 4. 知识节点台账

| 主题 | 我的定义 | 与前置节点的关系 | 最佳证据 | 常见误解 | 等级 |
|---|---|---|---|---|---:|
| 地址与子网 |  |  |  |  |  |
| 路由与下一跳 |  |  |  |  |  |
| ARP/邻居 |  |  |  |  |  |
| NAT/端口发布 |  |  |  |  |  |
| UDP |  |  |  |  |  |
| TCP |  |  |  |  |  |
| DNS |  |  |  |  |  |
| HTTP |  |  |  |  |  |
| TLS/PKI |  |  |  |  |  |
| 反向代理 |  |  |  |  |  |
| 负载均衡 |  |  |  |  |  |
| 容器网络 |  |  |  |  |  |
| IPv6/双栈 |  |  |  |  |  |
| 防火墙 |  |  |  |  |  |
| 性能 |  |  |  |  |  |
| 可观测性 |  |  |  |  |  |

## 5. 错误模型博物馆

不要删除曾经的错误理解。它们是最有价值的复习入口。

| 我原来认为 | 哪个实验推翻 | 关键反例证据 | 现在的模型 |
|---|---|---|---|
| 例如：ping 不通就是网站不通 | 05 | HTTPS 成功而 ICMP 无回应 | ICMP 与 TCP/443 是不同协议和策略 |
|  |  |  |  |

