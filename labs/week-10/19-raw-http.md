# 实验 19：手写 HTTP/1.1 请求

**时间**：150 分钟　**难度**：基础　**权限**：普通用户　**产出**：逐字节 HTTP 请求注释

## 核心问题

HTTP/1.1 是在可靠字节流上交换有格式的文本消息。浏览器和 curl 帮你生成请求，本实验用 `nc` 手写，观察请求行、头部和空行如何决定消息结构。

## 1. 启动本地 HTTP 服务

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

另一个终端先建立 curl 基线：

```bash
curl -v http://127.0.0.1:8000/ -o /dev/null
```

从输出复制 curl 发送的请求行和请求头到记录中。

## 2. 用 nc 手写请求

```bash
printf 'GET / HTTP/1.1\r\nHost: localhost:8000\r\nConnection: close\r\n\r\n' \
  | nc -q 2 127.0.0.1 8000
```

逐个标注：

- `GET / HTTP/1.1`：方法、请求目标、版本；
- `Host`：同一地址上区分目标站点；
- `Connection: close`：请求完成后关闭连接；
- 最后的 `\r\n\r\n`：头部结束。

响应中找出状态行、响应头、空行和响应体。

## 3. 改坏消息边界

先预测再逐项测试：

```bash
# 缺少结束头部的空行；用超时避免永久等待
printf 'GET / HTTP/1.1\r\nHost: localhost:8000\r\n' \
  | nc -w 3 127.0.0.1 8000

# 缺少 HTTP/1.1 必需的 Host
printf 'GET / HTTP/1.1\r\nConnection: close\r\n\r\n' \
  | nc -q 2 127.0.0.1 8000

# 不支持的方法
printf 'FLY / HTTP/1.1\r\nHost: localhost:8000\r\nConnection: close\r\n\r\n' \
  | nc -q 2 127.0.0.1 8000
```

Python 简易服务器对 Host 的严格程度可能有限。记录实际实现行为，并区分“规范要求”和“这个服务器如何处理”。

## 4. 证明 HTTP 位于 TCP 之上

可选抓包：

```bash
sudo tcpdump -ni lo -A -c 20 'tcp port 8000'
```

发一次手写请求，标出三次握手发生在 HTTP 字节之前。请求格式错误时，TCP 仍可能完全正常。把实验 01 的 `404`、实验 06 的 RST、现在的错误方法放到同一分层图中。

## 5. 请求体与长度

简易服务器不一定实现 POST，但仍可观察解析：

```bash
printf 'POST / HTTP/1.1\r\nHost: localhost:8000\r\nContent-Length: 5\r\nConnection: close\r\n\r\nhello' \
  | nc -q 2 127.0.0.1 8000
```

回答：接收方为什么需要 `Content-Length` 或分块编码？如果声明 100 字节却只发送 5 字节并保持连接，会出现怎样的等待？这与实验 13 的成帧问题有什么共同点？

## 验收清单

- [ ] 不用 curl 手写一次有效 HTTP/1.1 请求；
- [ ] 标出请求行、头、空行和消息体；
- [ ] 观察缺少空行、Host 或错误方法的实际结果；
- [ ] 能解释 TCP 成功不代表 HTTP 有效；
- [ ] 把 Content-Length 与应用层成帧联系起来。

<details>
<summary>一级提示：缺少空行时服务端为何等待？</summary>

接收方还没有看到头部结束标记，无法判断下一字节属于新头部还是消息体/后续内容。
</details>

[下一实验：HTTP 语义](20-http-semantics.md)

