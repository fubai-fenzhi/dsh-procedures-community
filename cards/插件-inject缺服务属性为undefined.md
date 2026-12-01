---
id: 插件-inject缺服务属性为undefined
title: inject 没声明 agents 时 ctx.agents 是 undefined，身份解析一路 unknown
type: trap
rarity: common
triggers:
  - ctx.agents 是 undefined
  - currentInitiator 拿不到 agent
  - actor 一直是 unknown
  - allowedActors 不匹配
  - inject 缺服务
anchors:
  - ctx.agents
  - currentInitiator
  - inject
  - actor not allowed
  - unknown
requires: []
excludes: []
valid_until: null
environment: "DSH 插件工具"
created: 2026-12-01
last_hit: null
hits: 0
---

# 插件-inject缺服务属性为undefined

## 触发
插件工具里用 `ctx.agents.currentInitiator()` 解析调用者，但身份永远 `unknown`；名册反查也不生效。

## 首选
`export const inject = ['tools', 'agents']`（把要直接访问的服务都写进 inject）；代码里再用 `ctx.get('agents')` 兜底。

## 被挡时
把直接属性访问统一改成 `getService(key)` 包装（`ctx.get` 可选访问），缺服务时返回明确错误码而不是 `unknown`。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 只 inject ['tools'] 却写 ctx.agents | 未注入的服务属性是 undefined，`.currentInitiator?.()` 静默返回 undefined |
| 以为 ctx.get 能用就不用 inject | get 只在需要可选依赖时用；直接属性必须声明 inject |

## 注意
- Cordis 的依赖是**声明式**的：没 inject 就不保证挂到 ctx 上；可选访问要用 `ctx.get`。
- **判据**：工具里打印/返回 actor 是名册里的名字或非空 id；再写一条「只通过 ctx.get('agents') 可达」的测试，验证声明外的访问路径也兜得住。

证据：2026-12-01 dsh-session-admin actor=unknown（#1667 定位 inject 缺 agents）。
