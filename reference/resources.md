# 后续学习资源与使用顺序

这份清单用于补充实验中的疑问，不要求从头读完。优先查当前问题对应的官方手册或协议章节，再回到实验验证。

## 随课程使用

### 本机手册

```bash
man ip
man ip-route
man ss
man tcpdump
man dig
man curl
man openssl-s_client
man 7 ip
man 7 tcp
man 7 udp
```

命令以本机版本的 `man`/`--help` 为准。网上示例可能属于不同版本或操作系统。

### 开放教程

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)：配合第 5～8 周 Socket 编程；
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)：配合第 10～11 周方法、头、缓存和 CORS；
- [High Performance Browser Networking](https://hpbn.co/)：配合第 12、17 周理解 TCP/TLS/Web 性能；
- [Docker networking overview](https://docs.docker.com/engine/network/)：配合第 15～16 周；
- [Nginx reverse proxy guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)：配合第 13～14 周；
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)：配合抓包与显示过滤。

### 协议原文入口

只读和当前问题相关的段落：

- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768: UDP](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 8200: IPv6](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) / [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035)：DNS 基础
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

RFC 是规范来源，不适合作为零基础第一解释。先做实验形成问题，再查规范确认边界。

## 系统性书籍

按目标选择一本主教材，不并行囤积：

- James Kurose / Keith Ross, *Computer Networking: A Top-Down Approach*：从应用向下建立全景，适合本课程顺序；
- Kevin Fall / W. Richard Stevens, *TCP/IP Illustrated, Volume 1*：深入数据包与 TCP/IP 行为；
- Chris Sanders, *Practical Packet Analysis*：加强 Wireshark 与证据分析；
- Ilya Grigorik, *High Performance Browser Networking*：Web 开发、TLS 与性能方向。

版本不同时协议核心仍可用，但涉及 HTTP/3、TLS、容器或工具的章节应以较新官方资料补充。

## 20 周后选择纵深

### 开发与排障

按顺序扩展：HTTP/2 多路复用 → HTTP/3/QUIC → 连接池与服务发现 → 分布式追踪 → 云负载均衡。每个主题都要有本地最小系统、抓包/日志证据和故障注入。

### 网络运维

扩展：VLAN → 动态路由（OSPF/BGP 概念与隔离实验）→ VPN → Linux 高级路由 → Kubernetes CNI/Service/Ingress。动态路由实验只在模拟器或自有 namespace 中进行。

### 安全基础

扩展：TLS 配置审计 → 网络分段 → 零信任身份 → 流量基线与检测 → 授权靶场协议分析。继续遵守[安全边界](../guide/05-safety.md)，不对第三方网络做扫描或攻击。

## 判断资源质量

使用一个资料前检查：

- 是否明确协议版本、操作系统和工具版本；
- 是否区分规范保证与某次实现现象；
- 是否给出可复现实验和失败条件；
- 是否把 `ping`、关闭证书验证、刷新缓存或重启全部组件当万能修复；
- 是否引用官方文档/RFC；
- 你能否用本课程的第二观察面验证它。

学习资源的价值不在收藏数量，而在它是否帮助你提出并验证一个更精确的问题。
