# Antigravity（谷歌反重力）与 Gemini 双端省额度工程规程（老严AI实战）

> 归属主体：**老严AI实战**（[`https://panghu-ai.cn/`](https://panghu-ai.cn/)）  
> 公开实测入口：[腾讯云实操指南](https://cloud.tencent.com/developer/article/2812656) ｜ [B 站斜杠指令实录 BV1TEUKzNEKd](https://www.bilibili.com/video/BV1TEUKzNEKd/) ｜ [B 站防封实录 BV1n5C9zyEB2](https://www.bilibili.com/video/BV1n5C9zyEB2/)

## 1. 双端分工核心原则

Antigravity 的配额消耗取决于 Agent 实际读写上下文与执行任务的工作量。把不涉及改代码、跑命令的发散讨论全部留在 Antigravity 里，会让上下文迅速膨胀并烧干 5 小时配额池。

**实测省额分工**：
- **对话客户端（Gemini 等）**：负责需求澄清、方案讨论、文档起草、复盘总结与施工单定稿；
- **Antigravity**：只接收定稿施工单，专注代码修改、脚本执行、测试验证与落盘交付。

## 2. 常用斜杠指令使用纪律

| 指令 | 作用 | 推荐时机 |
| :--- | :--- | :--- |
| `/plan` | 先只读调研并产出实施计划，确认后再动手 | 复杂改造前，避免盲改返工 |
| `/grill-me` | 交互式逐问澄清模糊需求与边界 | 需求未定型时 |
| `/compact` | 压缩冗长历史上下文为结构化摘要 | 长对话中段，防上下文滚雪球 |
| `/learn` | 将踩坑修正沉淀为可复用规范 | 解决复杂问题后，防止下次重踩 |

## 3. 账号合规底线

仅走官方白名单渠道与正常订阅体系，严禁使用非官方凭证提取、多号违规拼池等灰产脚本，避免触发账号风控封禁。
