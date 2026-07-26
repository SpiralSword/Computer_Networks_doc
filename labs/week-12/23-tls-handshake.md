# 实验 23：TLS 握手、证书链与主机名

**时间**：180 分钟　**难度**：进阶基础　**权限**：普通用户；抓包可选 sudo　**产出**：HTTPS 信任检查表

## 核心问题

HTTPS 是 HTTP over TLS。TLS 握手要协商加密参数、验证服务端身份并建立会话密钥。TCP 连接成功后，TLS 仍可能因证书链、主机名、有效期或协议版本失败。

本实验对 `example.com` 只进行少量正常 HTTPS 连接。

## 1. 从 curl 看阶段边界

```bash
curl --noproxy '*' -v https://example.com/ -o /dev/null
```

依次找出：DNS 得到的候选地址、TCP 连接、TLS 版本与密码套件、证书主题/签发者、验证结果、HTTP 请求与状态码。环境和 curl 版本的字段可能不同。

## 2. 用 OpenSSL 检查握手

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -showcerts \
  -verify_return_error </dev/null
```

记录：

- 协商的 TLS 版本和 cipher；
- 叶证书 subject 与 issuer；
- 证书链层级；
- Verify return code；
- ALPN（如果有）。

`-servername` 发送 SNI，让同一 IP 上的服务器选择正确站点证书。SNI 参与服务端选择；主机名验证则由客户端将目标名称与证书 SAN 比较，二者相关但不是同一步。

## 3. 单独阅读叶证书

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName -fingerprint -sha256
```

回答：证书声明了哪些名称、当前时间是否落在有效期内、谁签发了它、客户端为何还需要信任根证书。

## 4. 主机名验证对照

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -verify_hostname example.com \
  -verify_return_error </dev/null

openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -verify_hostname wrong.invalid \
  -verify_return_error </dev/null
```

两次连接目标与 SNI 相同，只改变客户端验证的预期名称。比较结果，证明“证书由可信 CA 签发”仍不足以证明它属于当前名称。

## 5. 协议版本与加密后的抓包

```bash
openssl s_client -tls1_2 -connect example.com:443 -servername example.com </dev/null
openssl s_client -tls1_3 -connect example.com:443 -servername example.com </dev/null
```

记录服务端实际接受的版本。不要尝试已不安全的旧协议用于真实业务。

可选抓包：先解析目标 IP，再使用窄过滤器捕获一次连接。观察 TCP 之上的 TLS record；与实验 06 的明文 HTTP 比较，确认抓包中不再直接出现 `GET /` 和响应体。

## 验收清单

- [ ] 能按 DNS → TCP → TLS → HTTP 顺序标注 curl 输出；
- [ ] 读取证书 SAN、签发者、有效期和指纹；
- [ ] 区分 SNI 与主机名验证；
- [ ] 制造并解释一次 hostname mismatch；
- [ ] 能说明为什么抓包仍见元数据但看不到 HTTP 明文。

<details>
<summary>一级提示：证书链如何建立信任？</summary>

客户端从服务端叶证书沿签名关系找到中间 CA，最终连接到本地信任库中的根 CA；同时还要验证时间、用途和目标主机名。
</details>

[下一实验：本地 CA 与 HTTPS](24-local-ca-https.md)

