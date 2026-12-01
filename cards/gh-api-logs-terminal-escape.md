---
id: gh-api-logs-terminal-escape
title: gh api 拉 Actions 日志会因终端转义序列报错并只返回 99 字节
type: trap
rarity: common
triggers:
  - gh api .../actions/jobs/<id>/logs 报错
  - 日志内容只有一小段错误文本
  - the response contains terminal escape sequences
anchors:
  - --allow-escape-sequences
  - actions/jobs
  - /logs
  - terminal escape
environment: gh CLI（GitHub Actions）
created: 2026-11-30
valid_until: null
---

# 工具-gh日志含转义序列被拒

## 触发
```bash
gh api repos/<o>/<r>/actions/jobs/<id>/logs
```
报 `the response contains terminal escape sequences`，stdout 只有 99 字节的错误文本——**那不是日志**。

## 首选
```bash
gh api --allow-escape-sequences repos/<o>/<r>/actions/jobs/<id>/logs
```
转义序列会原样输出；重定向到文件再 `sed` 去色。

## 被挡时
- 只要失败原因：`gh run view <run-id> --log-failed`，它按步骤过滤，通常不含转义。
- 需要完整日志：`gh run download <run-id>` 取 artifact/日志包。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 把 99 字节当真实日志分析 | 那是错误响应体 |
| 换 curl 抓 raw 日志 | 需要 token 且同样受大小限制 |
| 反复重试 | 转义序列不会自己消失 |

## 注意
判据：返回长度 < 200 字节且内容像错误句子 → 先怀疑被拒，不是日志为空。

## 证据
2026-11-30 查 npm 发布 workflow 失败原因时实测。
