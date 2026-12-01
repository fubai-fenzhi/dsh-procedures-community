---
id: powershell-utf8-bom-json
title: PowerShell 5.1 的 -Encoding UTF8 会写 BOM，JSON 解析直接报 Unexpected token
type: trap
rarity: common
triggers:
  - publish_preflight 报 invalid JSON Unexpected token
  - 文件头出现不可见字符
  - 脚本生成的 package.json 解析失败
anchors:
  - Unexpected token
  - Set-Content
  - Encoding UTF8
  - UTF8Encoding
environment: Windows PowerShell 5.1
created: 2026-11-30
valid_until: null
---

# 脚本-PowerShell-UTF8-BOM

## 触发
用 `Set-Content -Encoding UTF8` 或 `Out-File -Encoding UTF8` 写 `.json`，PowerShell 5.1 会写入 **UTF-8 BOM**（`EF BB BF`），解析方报：
```
Unexpected token '﻿'
```

## 首选
```powershell
[IO.File]::WriteAllText($path, $text, (New-Object System.Text.UTF8Encoding($false)))
```
`$false` = 不写 BOM。

## 被挡时
- 已有文件：`[IO.File]::ReadAllText()` 读出后去掉 `\uFEFF` 再写回。
- 只需改一行：用 `[IO.File]::WriteAllLines()` 同法。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 换 `-Encoding utf8NoBOM` | 5.1 不认这个值（pwsh 7 才有） |
| 用 `echo` / `>` 重定向 | 在 5.1 下是 UTF-16LE |
| 改 JSON 解析器容忍 BOM | 别人的工具链不会跟着改 |

## 注意
判据：`Format-Hex` 看前 3 字节是不是 `EF BB BF`；是就先怀疑这里，别改 JSON 内容。

## 证据
2026-11-30 用 PowerShell 生成的测试包 package.json，publish_preflight 直接判 invalid JSON。
