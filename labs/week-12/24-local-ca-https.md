# 实验 24：建立本地 CA 与 HTTPS 服务

**时间**：220 分钟　**难度**：进阶　**权限**：普通用户　**产出**：只受本地测试 CA 信任的 HTTPS 服务

## 安全边界

所有密钥放在 `/tmp/netlab-pki`，只用于本机实验，不安装到系统或浏览器全局信任库，不提交到 Git，不上传给 AI。实验后可删除整个临时目录。

## 1. 创建测试根 CA

```bash
mkdir -p /tmp/netlab-pki
cd /tmp/netlab-pki
umask 077
openssl req -x509 -newkey rsa:2048 -sha256 -nodes \
  -keyout ca.key -out ca.crt -days 30 \
  -subj '/CN=NetLab Test Root CA'
openssl x509 -in ca.crt -noout -subject -issuer -dates -fingerprint -sha256
```

开始前解释：`ca.key` 与 `ca.crt` 哪一个必须保密？根证书为什么 subject 与 issuer 可以相同？

## 2. 创建服务端密钥和 CSR

```bash
openssl req -new -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr \
  -subj '/CN=app.test'
```

新建 `/tmp/netlab-pki/server.ext`：

```ini
subjectAltName=DNS:app.test,IP:127.0.0.1
extendedKeyUsage=serverAuth
keyUsage=digitalSignature,keyEncipherment
```

签发：

```bash
openssl x509 -req -in server.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 14 -sha256 -extfile server.ext
openssl verify -CAfile ca.crt server.crt
openssl x509 -in server.crt -noout -subject -issuer -dates -ext subjectAltName
```

解释 CSR 里有什么、CA 签名证明什么、为什么现代客户端主要检查 SAN 而不是只看 CN。

## 3. 启动 HTTPS 服务

新建 `/tmp/netlab_https.py`：

```python
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
import ssl

server = ThreadingHTTPServer(("127.0.0.1", 8443), SimpleHTTPRequestHandler)
context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
context.minimum_version = ssl.TLSVersion.TLSv1_2
context.load_cert_chain("/tmp/netlab-pki/server.crt", "/tmp/netlab-pki/server.key")
server.socket = context.wrap_socket(server.socket, server_side=True)
print("HTTPS on https://app.test:8443", flush=True)
server.serve_forever()
```

```bash
python3 /tmp/netlab_https.py
```

## 4. 三组验证

先不提供 CA：

```bash
curl --noproxy '*' --resolve app.test:8443:127.0.0.1 -v https://app.test:8443/ -o /dev/null
```

再显式信任本实验 CA：

```bash
curl --noproxy '*' --resolve app.test:8443:127.0.0.1 \
  --cacert /tmp/netlab-pki/ca.crt -v https://app.test:8443/ -o /dev/null
```

最后制造主机名不匹配：

```bash
curl --noproxy '*' --resolve wrong.test:8443:127.0.0.1 \
  --cacert /tmp/netlab-pki/ca.crt -v https://wrong.test:8443/ -o /dev/null
```

三次 TCP 目标相同，但证书验证结果不同。填表：

| 测试 | CA 是否受信 | 名称是否在 SAN | TLS 结果 |
|---|---|---|---|
| 默认信任库 |  |  |  |
| 指定 ca.crt |  |  |  |
| wrong.test |  |  |  |

可用 `curl -k` 做一次诊断对照，证明忽略验证后 HTTP 可继续；随后明确写出它不是生产修复。

## 5. 过期与证书轮换推理

不修改系统时间。使用 `openssl x509 -dates` 记录有效期，并设计一份轮换清单：新证书何时签发、服务如何重新加载、怎样验证服务实际呈现的新指纹、旧证书和私钥何时撤下、如何监控剩余天数。

完成后执行：

```bash
chmod 600 /tmp/netlab-pki/*.key
```

如果不再保留实验材料，确认路径后删除 `/tmp/netlab-pki`。不要删除其他目录。

然后完成[阶段项目三](../../projects/checkpoint-03-secure-web-chain.md)。

## 验收清单

- [ ] 创建根 CA、服务端 CSR 和带 SAN 的叶证书；
- [ ] `openssl verify` 验证成功；
- [ ] 不信任 CA、正确 CA、错误名称得到三种预期结果；
- [ ] 私钥权限为 600，且未进入仓库或 AI 对话；
- [ ] 能解释 `-k` 绕过了什么风险。

<details>
<summary>完成后核对：两个独立验证条件</summary>

客户端既要建立到受信根的有效证书链，也要确认 URL 主机名位于叶证书 SAN 中。满足其中一个不够；错误名称即使使用同一 IP 和受信 CA 也应失败。
</details>

[下一实验：反向代理](../week-13/25-reverse-proxy.md)
