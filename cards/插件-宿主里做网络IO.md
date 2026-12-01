---
id: 插件-宿主里做网络IO
title: DSH 插件里直接跑 node:tls / IMAP / SMTP 会挂住被静默取消，改源码也不热重载
type: trap
rarity: common
triggers:
  - 插件里连 IMAP SMTP TLS 卡住
  - 工具只回一个空的 Error
  - 改了插件源码没生效
anchors:
  - node:tls
  - ELECTRON_RUN_AS_NODE
  - set_plugin
requires: []
excludes: []
valid_until: null
environment: DSH 插件宿主（Electron）
created: 2026-11-28
last_hit: 2026-11-28
hits: 1
---

# 插件-宿主里做网络IO

## 触发
插件里用 `node:tls` / `node:net` 做 IMAP、SMTP、长连接：调用**挂住不返回**，最后被宿主静默取消，
工具只回一个空的 `Error:`；同样代码在独立 node 里跑正常。

## 首选
网络 I/O 挪到**子进程**，凭据走 stdin、结果走 stdout JSON：

    spawn(process.execPath, [cliPath], { env: { ...process.env, ELECTRON_RUN_AS_NODE: '1' } })

## 被挡时
1. 改完 Host 插件源码**不会热重载**（link 目录也一样），要 `plugin_manager set_plugin` 禁用再启用（entryId 形如 `include:qqmail`）；
2. 子进程起不来时先确认带了 `ELECTRON_RUN_AS_NODE=1`（不带会当 GUI 启动）。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 在插件主进程里直接 await tls.connect | 挂住后被静默取消，只回空 Error，看不出是网络问题 |
| 当成网络/凭据问题排查 | 同样代码在子进程里正常，说明是宿主环境 |
| 改完源码直接测 | 不重载就还是旧模块，测的是旧代码 |

## 注意
- 最贵的是**空 Error**：没有堆栈和原因，容易一路往网络、凭据、超时方向白查。
- 判据：挪进子进程后能拿到结构化 JSON；`set_plugin` 重载后再测一次确认新旧差异。

证据：2026-11-28 dsh-qqmail 插件（IMAP/SMTP 全部走子进程）
