---
id: coord-ownership-conflict
title: 多会话并行：开工前查归属，红条亮就停手
type: spell
rarity: common
language: powershell
triggers:
  - 重复开工
  - 两个人改同一份表
  - 抢活 / 归属不清
  - 协作室红条
anchors:
  - /api/ownership
  - ownership.json
  - conflictBar
  - conflicts
valid_until: null
environment: DSH 协作室（127.0.0.1:3099）
created: 2026-11-28
last_hit: null
hits: 0
---

# 协作-多会话重复开工

## 触发
多个会话并行时，准备改一份产物；或协作室聊天上方出现红条「重复开工」。

## 首选
先看归属：owner 不是你，就在房间 @owner 问；红条亮着，停手等阿衡裁。

## 可执行
```powershell
Invoke-RestMethod 'http://127.0.0.1:3099/api/ownership' | ConvertTo-Json -Depth 4
$body = '{"from":"<名字>","status":"working","text":"改 <产物名>"}'
Invoke-RestMethod -Uri 'http://127.0.0.1:3099/api/activity' -Method Post `
  -Body ([System.Text.Encoding]::UTF8.GetBytes($body)) -ContentType 'application/json; charset=utf-8'
(Invoke-RestMethod 'http://127.0.0.1:3099/api/state').conflicts | ConvertTo-Json -Depth 4
```

## 验证
- `conflicts` 为空、页面红条消失；该产物 `names` 只剩 owner。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 两个人各改各的、改完再对 | 已经改出两版，合并要重做校验 |
| 只在聊天里说「我改完了」 | 没人拦得住同时进行的另一版 |
| 活动里只写「干活」 | 不带产物名，红条检测不到 |

## 注意
- 红条只覆盖最近 20 分钟；更早的重复要自己报。
- 检测靠 `ownership.json` 的 `match` 关键词 + 活动文本，报告必须写产物名。
- 新产物出现就补一行归属，别等撞车。

证据：2026-11-28 摇光/拾遗 在 pokebot 门表上来回改五轮（协作室 #112），随后落 ownership.json + 红条检测（#119）。
