---
id: 登录-B站两套登录态互相顶
title: 网页登录或扫码后，B站 CLI 会话被顶 / cookies 结构被破坏
type: trap
rarity: common
triggers:
  - 豆包或浏览器登录 B 站后 CLI 报 61000
  - cookies.json 没改但 nav 返回 -101
  - biliup 报 missing field access_token
anchors:
  - -101
  - 61000
  - access_token
  - SESSDATA
requires: []
excludes: []
valid_until: null
environment: B站 CLI（biliup）
created: 2026-12-01
last_hit: null
hits: 0
---

# 登录-B站两套登录态互相顶

## 触发
一个 B 站账号同时被 CLI（`cookies.json`）和浏览器/豆包登录，出现 `-101 isLogin=false`、`61000`、或扫码后 `missing field access_token`。

## 首选
1. **先分「文件坏」还是「会话被顶」**：看 `cookies.json` mtime——没变却 -101 = 会话被顶，别改结构；
2. 被顶 → 重新扫码，恢复后核 `nav` 的 `isLogin` + `uname`/`mid` 是本人；
3. 扫码拿到的是**精简 cookie**：合回原结构、保留 `token_info`/`access_token` 再写回，**别整文件覆盖**；
4. 写前备份 `cookies.json.bak-<日期>`。

## 被挡时
- 报 **21601**（账号级冷却）立刻停，越试越久，等冷却到期。
- 扫不出码：停手报人，别硬登。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 文件没改就改 cookies 结构 | 会话被顶不是文件问题 |
| 扫码 cookie 直接覆盖 | `missing field access_token` |
| 浏览器与 CLI 同时在线 | 同条 SESSDATA 被顶，轮流掉线 |

## 注意
- 最贵：mtime 没变 → 人误判「文件坏了」，其实是同账号在别处登录。
- **判据**：`nav` isLogin=true + uname/mid 本人 + `biliup show` 能列稿件，三条都对才算恢复。
- 协调：浏览器操作前后让 CLI 侧重扫，两边不共用会话。

证据：2026-12-01 两次——豆包浏览器登录顶掉 CLI（-101/61000，cookies 未变）；扫码精简 cookie 覆盖致 `missing field access_token`，合回 `token_info` 恢复。
