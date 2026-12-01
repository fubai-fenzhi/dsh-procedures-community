---
id: 插件-重载不刷ESM缓存
title: 改完插件代码 toggle 插件不生效，必须重启 DSH
type: trap
rarity: common
triggers:
  - 改了插件代码后行为没变
  - disable enable 插件重载后还是旧逻辑
  - dry-run 还报旧代码的错误
  - 重启/重载插件怎么生效
anchors:
  - disable
  - enable
  - ESM
  - Cannot find package
  - 重载
requires: []
excludes: []
valid_until: null
environment: "DSH Desktop / 本地插件"
created: 2026-12-01
last_hit: null
hits: 0
---

# 插件-重载不刷ESM缓存

## 触发
改完插件 `lib/*.js` 后，在插件管理里 disable→enable 或重新 install，工具行为仍是旧逻辑（还报旧错误）。

## 首选
**重启 DSH**（不是 toggle 插件，也不是只重装）。

## 被挡时
重启前先用 `node --check <file>` 确认语法；再确认磁盘文件确实是新代码（grep 新字段名）。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| disable→enable 重载 | 只重挂注册，ESM 模块缓存不失效，代码不重新 import |
| 同版本 install_bundle | 路径一样，pnpm 认为已装，模块缓存仍在 |

## 注意
- toggle 只能重挂已有模块实例；Node 的 ESM 缓存进程级，改文件不会重新解析。
- **判据**：重启后调用工具，返回/报错反映的是新代码（如新字段出现、旧错误消失）才算生效；只看到"插件已启用"不算。

证据：2026-12-01 dsh-session-admin actor 修复，toggle 后仍 unknown，重启后正常。
