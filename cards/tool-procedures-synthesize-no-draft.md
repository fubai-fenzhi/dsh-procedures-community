---
id: tool-procedures-synthesize-no-draft
title: procedures synthesize 报 no new draft：inbox 行缺时间
type: trap
rarity: common
triggers:
  - synthesize no new draft
  - inbox 行没被识别
  - 收件箱没生成草稿
anchors:
  - no new draft
  - _inbox.md
  - synthesize
requires: []
excludes: []
valid_until: null
environment: DSH / dsh-procedures
created: 2026-11-24
last_hit: null
hits: 0
---

# 工具-procedures-synthesize-无draft

## 触发
`procedures synthesize` 输出 `no new draft`，但 `_inbox.md` 里明明有行。

## 首选
把 inbox 行改成带时间的格式：`- YYYY-MM-DD HH:MM [tool] 现象 → 解法`，再跑 `procedures synthesize`。

## 被挡时
1. 检查行首是 `- `，时间是 `YYYY-MM-DD HH:MM`。
2. 确认 `_inbox.md` 在 `procedures/` 根目录，不在 `cards/` 下。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 只写 `- 2026-11-19 [tool] …` | readInbox 正则要求 HH:MM，缺了会被静默忽略 |
| 反复重跑 synthesize | 行不合法，重跑还是 no new draft |

## 注意
- 判据：输出 `draft: procedures/_drafts/draft-YYYYMMDD-NN.md`。

证据：2026-11-24 inbox 整理时踩到
