# 计算机网络：从一次请求到可观测 Web 系统

这是一套为**有基础编程能力、但没有计算机网络基础**的学习者设计的 20 周实验课程。你不会先背完一整本教材再开始操作，而是从一个真实现象出发，亲手搭服务、观察证据、制造故障，再把现象还原成原理。

> 学习主线：**搭建 → 预测 → 观察 → 解释 → 破坏 → 修复 → 迁移**

每周建议投入 5～8 小时：两个核心实验、一次复盘和一张局部知识图。完整课程约 100～140 小时。

## 从这里开始

1. 阅读[学习方法](guide/01-learning-method.md)，理解每个实验为什么要先预测、后操作。
2. 按[通用学习工作流](workflow/README.md)设置 Obsidian 主库与 Notion 看板，明确当天的最小交付；当前课程的对应关系见[网络课程接入说明](guide/06-personal-workflow.md)。
3. 按[环境准备](guide/02-environment.md)完成预检。先不要一次性安装所有软件，用到哪一组再安装哪一组。
4. 阅读[AI 教练协议](guide/03-ai-coach.md)，把 AI 当作提问者和审稿人，而不是答案生成器。
5. 使用[每日会话模板](notes/daily-session-template.md)或[实验记录模板](notes/lab-report-template.md)保存自己的证据。
6. 从[实验 01](labs/week-01/01-request-journey.md)开始，并在[进度表](notes/progress.md)中记录证据。

遇到问题时，不要立刻重装或更换命令。先使用[七层证据排障法](guide/04-troubleshooting.md)，并遵守[实验安全边界](guide/05-safety.md)。

## 课程地图

| 周 | 核心问题 | 实验 A | 实验 B | 阶段成果 |
|---|---|---|---|---|
| 01 | 一个请求到底去了哪里？ | [01 第一次请求](labs/week-01/01-request-journey.md) | [02 端口与进程](labs/week-01/02-listening-ports.md) | 请求旅程图 |
| 02 | 地址如何决定服务可见范围？ | [03 IP、回环与绑定](labs/week-02/03-ip-loopback-binding.md) | [04 子网与路由表](labs/week-02/04-subnet-routing-table.md) | 本机地址地图 |
| 03 | 同一网络里的机器如何找到彼此？ | [05 ARP 与 ICMP](labs/week-03/05-arp-icmp.md) | [06 第一次抓包](labs/week-03/06-packet-capture.md) | 分层数据证据 |
| 04 | 数据如何跨网络并穿过 NAT？ | [07 路由路径](labs/week-04/07-routing-path.md) | [08 NAT 与端口发布](labs/week-04/08-nat-port-forwarding.md) | [阶段项目一](projects/checkpoint-01-layered-observation.md) |
| 05 | UDP 为什么简单又麻烦？ | [09 UDP 回显](labs/week-05/09-udp-echo.md) | [10 给 UDP 补可靠性](labs/week-05/10-udp-reliability.md) | 可测量的 UDP 程序 |
| 06 | TCP 连接如何出生和结束？ | [11 TCP 回显](labs/week-06/11-tcp-echo.md) | [12 TCP 生命周期](labs/week-06/12-tcp-lifecycle.md) | TCP 状态时间线 |
| 07 | TCP 为什么没有“消息”边界？ | [13 流与消息帧](labs/week-07/13-tcp-stream-framing.md) | [14 超时与背压](labs/week-07/14-timeout-backpressure.md) | 稳健的消息协议 |
| 08 | 怎样设计并调试一个小协议？ | [15 应用层协议](labs/week-08/15-mini-application-protocol.md) | [16 协议故障诊断](labs/week-08/16-protocol-debugging.md) | [阶段项目二](projects/checkpoint-02-socket-protocol.md) |
| 09 | 名称怎样变成地址？ | [17 DNS 记录与查询](labs/week-09/17-dns-records.md) | [18 缓存与解析故障](labs/week-09/18-dns-cache-failures.md) | DNS 诊断树 |
| 10 | HTTP 在连接上说了什么？ | [19 手写 HTTP](labs/week-10/19-raw-http.md) | [20 HTTP 语义](labs/week-10/20-http-semantics.md) | HTTP 会话注释稿 |
| 11 | API 为什么会重复、超时或被浏览器拦截？ | [21 API、CORS 与重试](labs/week-11/21-api-cors-retry.md) | [22 HTTP 性能](labs/week-11/22-http-performance.md) | 可诊断 API |
| 12 | HTTPS 如何建立信任？ | [23 TLS 握手](labs/week-12/23-tls-handshake.md) | [24 本地 CA 与 HTTPS](labs/week-12/24-local-ca-https.md) | [阶段项目三](projects/checkpoint-03-secure-web-chain.md) |
| 13 | 反向代理改变了什么？ | [25 反向代理](labs/week-13/25-reverse-proxy.md) | [26 代理故障](labs/week-13/26-proxy-failures.md) | 双跳请求图 |
| 14 | 多个后端如何协作？ | [27 负载均衡](labs/week-14/27-load-balancing.md) | [28 健康检查与会话](labs/week-14/28-health-session.md) | 弹性服务原型 |
| 15 | 容器网络隔离了什么？ | [29 容器网络](labs/week-15/29-container-network.md) | [30 容器 DNS 与暴露](labs/week-15/30-container-dns-exposure.md) | 容器数据路径图 |
| 16 | 双栈和访问控制如何影响可达性？ | [31 IPv6 与双栈](labs/week-16/31-ipv6-dual-stack.md) | [32 防火墙与最小暴露](labs/week-16/32-firewall-access-control.md) | [阶段项目四](projects/checkpoint-04-container-delivery.md) |
| 17 | “网络慢”到底是哪一种慢？ | [33 延迟、带宽与吞吐](labs/week-17/33-latency-throughput.md) | [34 性能实验](labs/week-17/34-performance-experiment.md) | 性能实验报告 |
| 18 | 怎样把日志、连接和包串成证据链？ | [35 可观测性](labs/week-18/35-observability-evidence.md) | [36 关联日志与抓包](labs/week-18/36-pcap-logs-correlation.md) | 请求证据链 |
| 19 | 怎样稳定处理复合故障？ | [37 分层排障](labs/week-19/37-layered-troubleshooting.md) | [38 复合事故演练](labs/week-19/38-composite-incident.md) | 独立事故报告 |
| 20 | 能否独立设计、部署和解释？ | [39 结业系统搭建](labs/week-20/39-capstone-build.md) | [40 故障注入与答辩](labs/week-20/40-capstone-chaos-review.md) | [结业项目](projects/capstone.md) |

## 何时算“学会”

完成命令不等于完成实验。每个实验至少留下五类证据：

- 一条操作前的预测；
- 一段能复现现象的命令与关键输出；
- 一份抓包、日志、连接状态或计时结果；
- 一段不用术语堆砌的因果解释；
- 一个你主动改变条件后得到的新结果。

结业时，你应能从“网页打不开、请求很慢、证书报错、偶发 502”等症状出发，判断问题更可能位于名称解析、连接、TLS、HTTP、代理、容器或应用中的哪一层，并用证据排除错误假设。

## 快速索引

- [通用学习工作流](workflow/README.md) · [Obsidian 结构](workflow/01-obsidian-structure.md) · [Notion 看板](workflow/02-notion-dashboard.md) · [演进规则](workflow/04-evolution.md)
- [每日会话模板](notes/daily-session-template.md) · [学习任务卡](notes/task-card-template.md)
- [进度表](notes/progress.md) · [刻意练习台账](notes/expertise-ledger.md) · [每周复盘模板](notes/weekly-review-template.md) · [知识地图](notes/knowledge-map.md)
- [事故报告模板](notes/incident-report-template.md) · [故障卡片](projects/fault-cards.md)
- [命令速查](reference/command-cheatsheet.md) · [协议速查](reference/protocol-cheatsheet.md) · [术语索引](reference/glossary.md) · [端口与状态码](reference/ports-status-codes.md)
- [后续资源](reference/resources.md)
