---
id: 插件-webServer-写操作-405
title: DSH webServer 的 resource 路由只放行 GET/HEAD，插件写操作 POST 一律 405
type: trap
rarity: common
triggers:
  - 面板点发送没反应
  - 页面能打开但 POST 405
  - 插件写接口报 405
  - 想让 prefix 路由支持 POST
anchors:
  - webServer.register
  - resource
  - handler
  - 405
  - Allow: GET, HEAD
requires: []
excludes: []
valid_until: null
environment: DSH 宿主插件
created: 2026-11-30
last_hit: 2026-11-30
hits: 1
---

# 插件-webServer-写操作-405

## 触发
插件页面挂在 DSH Web 端口能打开、读接口正常，但页内 POST 报 405，响应头 `Allow: GET, HEAD`；路由用 `ctx.webServer.register({ kind:'prefix', path, resource })` 注册。

## 首选
把路由的 `resource` 换成 `handler`（node 原始 `req/res`），在 handler 内剥掉 prefix 再交给原 `handle()`：

```js
ctx.webServer.register({ kind:'prefix', path:'/team-room', handler: (req,res) => {
  req.url = req.url.slice('/team-room'.length) || '/'; return handle(req,res);
}});
```
GET/HEAD 不变，POST 自然通过。

## 被挡时
- 不改宿主路由：页面跨端口调 3099 + CORS（次选，多一套 Origin 校验）。
- 只读就保留 `resource`。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 找 methods/method 注册参数 | `serveResource` 硬编码 `RESOURCE_METHODS = "GET, HEAD"`，405 在进 resource 前返回 |
| 在 resource 里判断 method | POST 根本到不了 resource |
| 把 POST 改成 GET 带 query | 破坏语义，调用方不改就无效 |

## 注意
- 最贵：页面能开、读接口 200，只有写 405 且前端无提示 → 误判「插件没反应」。
- 判据：`curl -i -X POST` 返回 200，响应头不再有 `Allow: GET, HEAD`。
- 换 handler 后 `readResource()` 不再服务该前缀；有 in-process 读要另留只读路由或确认无人用。

证据：`@deepseek-ai/dsh-host-webserver/lib/index.js`（`serveResource` / `RESOURCE_METHODS`）、`dsh-team-room/lib/index.js`；房间 #1464。
