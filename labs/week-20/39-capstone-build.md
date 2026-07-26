# 实验 39：搭建可观测多服务 Web 系统

**时间**：6～10 小时，可分两天　**难度**：结业　**权限**：Docker Compose、Nginx、OpenSSL　**产出**：可重复部署的结业系统

## 目标架构

```text
curl/浏览器
   │ https://app.test:8843（本地 CA 严格验证）
   ▼
gateway：TLS 终止、请求 ID、超时、访问日志
   │ HTTP，按请求分配
   ├──────────────┐
   ▼              ▼
api-a:8000      api-b:8000
   │ 结构化日志、健康、指标、可控延迟
   └──────────┬──────────┘
              ▼
         redis:6379（共享计数与幂等结果）
```

使用 Docker Compose 自定义网络。宿主机只发布 gateway 的 `127.0.0.1:8843` → 容器 `8443`；两个 API 都在各自容器的 `0.0.0.0:8000` 监听，Redis 使用 `redis:7-alpine` 且仅在 Compose 网络提供 6379。API 和 Redis 不直接发布。若 Docker 仍不可用，可先用本地多端口完成同一逻辑架构，但结业前必须补做容器版本。

## 1. 决策冻结

开始编码前写一页设计，固定以下接口：

| 接口 | 行为 | 验收 |
|---|---|---|
| `GET /health/live` | 进程存活 | 快速返回 200 |
| `GET /health/ready` | 能否接新流量 | 正常 200，依赖不可用时按设计返回 503 |
| `GET /api/echo?value=x` | 返回 value、instance、request_id | 两实例响应可区分 |
| `GET /api/work?delay_ms=n` | 0～3000 ms 可控延迟 | 非法值 400，有最大值 |
| `POST /api/counter` | 全局计数加一，必需 `Idempotency-Key` | 重试返回首次结果，不重复加一 |
| `GET /metrics` | 请求数、状态数、时延摘要 | 供实验观察，不暴露敏感数据 |

所有 JSON 错误统一包含 `code`、`message`、`request_id`。客户端提供的请求 ID 只用于关联，不能作为认证。

## 2. 目录与配置

在你自己的结业项目工作区建立：

```text
capstone/
├── compose.yaml
├── gateway/nginx.conf
├── api/app.py
├── api/Dockerfile
├── api/requirements.txt
├── pki/               # 仅测试证书；私钥不提交
├── tests/smoke.sh
└── README.md
```

Compose 必须定义 `gateway`、`api-a`、`api-b` 和 `redis`；专用网络；健康检查；停止宽限期；显式端口发布；服务名 DNS。镜像版本使用明确 tag，不使用隐式 `latest`。两个 API 使用同一镜像，通过环境变量区分 instance ID。

`POST /api/counter` 不接收业务请求体。API 使用一段 Redis Lua 脚本原子执行“若 `idem:<key>` 已存在则返回保存结果，否则 `INCR counter:global` 并保存本次结果（TTL 24 小时）”。这样两个 API 实例共享计数和幂等结果，也不会在检查与写入之间产生竞态。

## 3. 分层搭建顺序

每完成一层就保存基线，不跨层同时调试：

1. 单个 API 进程在容器内通过回环测试；
2. 同网络诊断容器通过服务名访问 API；
3. 两个 API 都能返回不同 instance，且都能访问 Redis；
4. gateway 通过 HTTP 转发并轮询；
5. 本地 CA 签发 `app.test` 证书，gateway 启用 TLS；
6. 宿主机用 `--resolve` 与 `--cacert` 严格访问；
7. 接入请求 ID、JSON 日志和指标；
8. 配置连接、读取和总超时；
9. 实现幂等写操作；
10. 写 smoke test 和操作文档。

每一层都记录端点、监听、名称解析与两侧日志。禁止用 `curl -k` 作为完成条件。

## 4. 可观测性契约

gateway access log 至少包含：UTC 时间、request_id、方法、路径、状态、总耗时、上游地址、上游状态、上游响应时间。

API 每行 JSON 日志至少包含：UTC 时间、request_id、instance、方法、规范化路径、状态、duration_ms、outcome。不得记录私钥、Authorization、Cookie 或任意完整请求体。

对一次请求，必须能从响应头取 ID，并在 gateway 与具体 API 实例日志中找到同一 ID。

## 5. 可靠性与安全基线

- gateway 仅绑定宿主回环；API 只在容器网络暴露；
- Redis 只在容器网络暴露，`/health/ready` 在 Redis 不可用时返回 503，而 `/health/live` 仍反映进程存活；
- TLS 最低版本 1.2，证书含正确 SAN；
- 容器以非 root 用户运行 API，文件系统权限最小化；
- 所有输入有类型、范围、大小和超时限制；
- 自动重试只用于安全/幂等请求，写操作依赖幂等键；
- 单个 API 停止后健康请求仍成功；全部 API 停止时 gateway 返回明确 502/503/504，而非永久挂起；
- README 包含启动、预检、验证、日志查看、停止和彻底清理命令。

## 6. 自动 smoke test

脚本必须以非零退出码报告失败，并至少验证：

1. TLS 链和 `app.test` 主机名；
2. live/ready 为 200；
3. echo JSON 字段与请求 ID；
4. 20 次请求能观察两个实例；
5. 非法 delay 为 400；
6. 慢请求受到超时约束；
7. 相同幂等键重试不重复计数；
8. 不存在路径为 404；
9. API 端口没有发布到宿主机；
10. 日志可以按响应 ID 查询。

## 验收清单

- [ ] `docker compose up --build` 可从干净状态启动；
- [ ] 架构、接口和日志契约全部实现；
- [ ] 严格 TLS 验证通过；
- [ ] smoke test 可重复运行且当前全绿；
- [ ] 单实例故障不影响核心读请求；
- [ ] README 足以让另一位学习者独立启动和验证。

完成构建后进入[实验 40](40-capstone-chaos-review.md)，不要提前阅读故障选择结果。
