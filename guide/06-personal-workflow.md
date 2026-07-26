# 将网络课程接入通用学习工作流

完整工作流已经独立到 [workflow/](../workflow/README.md)，它适用于算法、操作系统、数据库、编译原理、软件项目及其他实践型学习，不以计算机网络为默认前提。

本文件只说明当前网络课程如何作为一个实践来源接入。个人目录不会由课程仓库自动创建，需要时按通用规范自行建立：

```text
课程实验 labs/
→ 02-Practice/ 保存你的操作与证据
→ 04-Problems/ 保存值得复用的故障和错误模型
→ 03-Knowledge/ 保存跨多个实验成立的概念
→ 05-Projects/ 保存阶段项目与结业项目
→ 90-Reviews/ 保存周、月和阶段复盘
```

对应关系：

| 网络课程内容 | 通用工作流记录 |
|---|---|
| 一个核心实验 | 一份 Practice Log |
| 一次端口、DNS、TLS 等故障 | 一份 Problem Log，只有值得复用时单独创建 |
| TCP 字节流、分层、幂等等稳定原理 | 一份 Knowledge Note，至少链接两次实践 |
| 阶段关卡或结业系统 | 一个 Project 目录 |
| 每周闭卷回忆与未知变体 | 一份 Review Note |

网络专用的实验记录、事故报告和知识地图模板继续保留在 `notes/`，但它们不是通用工作流的强制组成。学习其他课程时，直接使用通用的[每日会话模板](../notes/daily-session-template.md)、[任务卡](../notes/task-card-template.md)和[刻意练习台账](../notes/expertise-ledger.md)。

通用说明：

- [工作流总览](../workflow/README.md)
- [Obsidian 目录与链接规范](../workflow/01-obsidian-structure.md)
- [Notion 最小看板](../workflow/02-notion-dashboard.md)
- [实践节奏](../workflow/03-practice-rhythm.md)
- [工作流演进规则](../workflow/04-evolution.md)
