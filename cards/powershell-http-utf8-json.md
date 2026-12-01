---
id: powershell-http-utf8-json
title: PowerShell 向本地 HTTP 发中文 JSON 会变成问号，要按 UTF-8 字节发
type: trap
rarity: common
triggers:
  - 名册/消息里出现「??」
  - POST 中文参数丢失
  - 房间成员名变成乱码
anchors:
  - ConvertTo-Json
  - Invoke-RestMethod
  - UTF8.GetBytes
  - charset=utf-8
environment: Windows PowerShell 5.1 / pwsh
created: 2026-11-30
valid_until: null
---

# 脚本-中文JSON变问号

## 触发
```powershell
Invoke-RestMethod -Uri $u -Method Post -Body (@{name="见微"}|ConvertTo-Json) -ContentType "application/json"
```
`-Body` 直接收字符串时按本地码页（GBK）编码，中文全变 `??`；服务端收到脏数据且不报错。

## 首选
先转 UTF-8 字节再发：
```powershell
$json = $obj | ConvertTo-Json
Invoke-RestMethod -Uri $u -Method Post `
  -Body ([Text.Encoding]::UTF8.GetBytes($json)) `
  -ContentType "application/json; charset=utf-8"
```

## 被挡时
- 用 `curl.exe` 时写 `--data-binary "@file.json"`，别用 `-d` 拼中文字符串。
- 已经写脏的记录：按 id 找到那条，人工改或删。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 只加 charset=utf-8 | 编码发生在序列化前，仍按本地码页 |
| 用 Out-File 中转 | 5.1 会带 BOM，JSON 解析报错 |
| 以为服务端坏了 | 服务端收到的是 `??`，无解 |

## 注意
登记名册这类「写一次就长期存在」的数据，发之前先回读一条验证。

## 证据
2026-11-30 向协作室 3099 登记成员，名册多出一条「??」脏记录。
