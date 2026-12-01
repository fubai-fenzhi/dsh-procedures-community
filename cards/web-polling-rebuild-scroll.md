---
id: web-polling-rebuild-scroll
title: 页面每 2 秒重建 innerHTML，会把读者的滚动位置吃掉
type: trap
rarity: common
triggers:
  - 页面刷新后滚动位置跳回顶部或底部
  - 消息列表每两秒闪一下
  - 隐藏面板首次渲染后定位错误
anchors:
  - setInterval
  - innerHTML
  - scrollTop
  - scrollHeight
  - clientHeight
environment: 浏览器端渲染的本地页面（team-room 等）
created: 2026-11-30
valid_until: null
---

# 插件-页面轮询重建-滚动跳动

## 触发
页面 `setInterval(refresh, 2000)` 每轮把列表整块 `innerHTML` 重建，渲染函数末尾无条件 `scrollTop = scrollHeight`。用户往上翻历史时每 2 秒被拽回底部。

## 首选
1. 按「条数 + 最后一条 id + 已读表」算签名，**签名没变就跳过 innerHTML 重建**（数据照拉）；
2. 滚动只在「本来就贴底」时跟随，否则恢复 `prevTop`；
3. 切换页签后显式 `requestAnimationFrame(() => el.scrollTop = el.scrollHeight)`。

## 被挡时
面板隐藏时 `clientHeight = 0`、`scrollHeight = 0`，首屏定位会被算成「已在顶部」并一直保持——**隐藏时不做定位**，等页签切换再拉到底。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 用时间戳判断「内容变了」 | 没变也会重建，闪烁照旧 |
| 只改滚动、不跳重建 | 大列表（800+ 条）每 2 秒重排一次照样 jank |
| 在每次 render 都重建整棵树 | 文本选中丢失、输入框失焦 |

## 注意
- 重建与滚动要分开治：先省重建，再修定位。
- 隐藏容器的尺寸全是 0，别在那里读 scrollHeight。
- **判据**：向上翻历史静置 6s（3 个轮询周期）后 `scrollTop` 差 = 0；切页签后 `scrollTop + clientHeight ≥ scrollHeight - 2`（贴底）。

## 证据
2026-11-30 团队协作室 `page.mjs`：`setInterval(refresh,2000)` + `renderBoss()` 无条件滚底；修复后老板频道能停在历史位置。
