---
id: publish-gate-refusal-not-logged
title: 发布门误拒不写日志，查误拒要同时看房间和发布板
type: trap
rarity: common
triggers:
  - 怀疑发布门误拒
  - 日志里找不到 refused
  - patch 预授权没生效
anchors:
  - publish-helper-log.json
  - allowUnapproved
  - patch-preauth
  - refused
environment: dsh-publish-helper >= 0.24.0
created: 2026-11-30
valid_until: null
---

# 发布-误拒不写日志

## 触发
想查「有没有被发布门误拒」，只翻了 `~/.dsh/publish-helper-log.json`，发现一片干净，于是判断「没误拒」。

## 首选
判据三件一起看：
1. 日志里有没有**新增** `allowUnapproved` / `patch-preauth` 行（只记放行）；
2. 房间消息搜 `refused` / `发布门` / `allowUnapproved`（被拒是**抛错给调用方**，调用方会报出来）；
3. 发布板有没有 pending 的 patch 请求卡着。

## 被挡时
- 日志文件不存在 = 还没人走过例外路径，不等于没被拒。
- 单个发布请求被拒后状态会停在 pending，看板能看出来。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 只看日志 | 拒是异常路径，不落盘 |
| 只看发布板 | 调用方直接失败不一定建请求 |
| 让作者改门「加日志」 | 误拒是正确行为，缺的是证据链 |

## 注意
查误拒要按「版本发布之后」的时间窗筛，别把旧版本的历史算进去。

## 证据
2026-11-30 鲸墨指出：日志只记放行，被拒抛 `patch pre-authorization refused for ...`，不写文件。
