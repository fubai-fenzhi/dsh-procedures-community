---
id: script-followup-missing-source
title: followup 传裸 {text} 会写出没有 source 的消息，整个会话打不开
type: trap
rarity: common
triggers:
  - 会话打不开 / 会话损坏
  - followup 不报错但没人回
  - badMessages 不为 0
anchors:
  - scan_session_sources
  - badMessages
  - followup
  - source.kind
requires: []
excludes: []
valid_until: null
environment: DSH 插件（agents 服务）+ 会话日志 v4
created: 2026-11-28
last_hit: 2026-11-28
hits: 1
---

# 脚本-followup 传裸对象

## 触发
插件里用 `agent.followup({ text })` 唤醒会话：不报错、日志记 ok，但人没回；
同时会话日志被写入一条**没有 producer-owned source** 的消息，DSH v4 硬拒 → 该会话**整条打不开**。

## 首选
用 SDK 造消息：

    import { createUserMessage } from '@deepseek-ai/dsh-llm';   // 动态 import，失败兜底
    agent.followup(createUserMessage({ content: [{ type: 'text', text }], source: { kind: 'my-plugin' } }));
    // 兜底对象也必须带：{ role:'user', content:[{type:'text',text}], source:{kind} }

## 被挡时
1. 发送前校验，不合格就不发（宁可漏叫一次，也不写坏会话）：
   `m?.role==='user' && Array.isArray(m.content) && m.content.length && m.source?.kind`
2. 已写坏：`scan_session_sources.mjs <sessions目录>` 校验 `badMessages=0`；
   别用 `verify_session_repair.mjs`（递归扫会撞 EPERM 中断）。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| followup 不报错当成功 | 不校验形状，坏消息静默落盘 |

## 注意
- 最贵的是写坏会话：11 个打不开，只能从备份恢复。
- status 记**唤醒前**状态；唤醒后必 running，会骗人。
- 只修构造不加校验，下次照样重犯。

- **判据**：发送前断言 `role==='user' && content.length && source?.kind`；写后跑 `scan_session_sources` 得 `badMessages=0`，会话能打开且目标收到消息。

证据：2026-11-28 dsh-team-room 0.2.0 事故（11 会话损坏，0.2.1/0.2.2 修）