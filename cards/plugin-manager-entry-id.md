---
id: plugin-manager-entry-id
title: plugin_manager 的 target 要用 list_plugins 的 entryId，不是 patch id
type: trap
rarity: common
triggers:
  - set_plugin 报 unknown-plugin
  - plugin_manager 找不到插件
anchors:
  - unknown-plugin
  - set_plugin
  - list_plugins
  - include:
  - entryId
environment: DSH Desktop 插件管理
created: 2026-11-30
valid_until: null
---

# 工具-plugin_manager-用entryId

## 触发
调 `plugin_manager set_plugin`，把 profile patch 里的 id（如 `team-room`）当 target，返回 `unknown-plugin`。

## 首选
1. 先 `plugin_manager list_plugins`（分页，`offset` 翻）拿到**确切的 entryId**；
2. profile 里的 `- id: team-room` 会变成 `include:team-room` 这种 entryId；
3. `enabled=false` → `enabled=true` 就是**重载**，不需要重启 DSH。

## 被挡时
- 列表长（200+ 条）：按 `patchId` 或 `moduleName` 搜，别硬翻。
- 重载期间房间/服务会断 5–10 秒，先发停手通知。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 传 profile patch id | 报 `unknown-plugin`，不是安装问题 |
| 以为要重启 DSH | disable→enable 即可热重载 |
| 列表页只翻一页就找 | 目标常在最后一页（profile 自定义条目排在最后） |

## 注意
重载会短暂中断该插件提供的 HTTP/唤醒服务；失败时先用同一 entryId 重新 enable。
- **判据**：`list_plugins` 里该条 `entryId` 与传入 target 逐字符相等（`include:team-room` ≠ `team-room`）；`set_plugin` 返回无 `unknown-plugin` 且该条 `application: applied`，再调一次工具确认新旧行为不同。

## 证据
2026-11-30 team-room 重载：`include:team-room` 正确，`team-room` 报 unknown-plugin。
