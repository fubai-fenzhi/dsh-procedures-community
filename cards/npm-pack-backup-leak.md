---
id: npm-pack-backup-leak
title: package.json 的 files 白名单按目录整体收，lib 下的 .bak 会一起进 npm 包
type: trap
rarity: common
triggers:
  - tarball 里出现 .bak / .harness / 临时文件
  - 包体积异常变大
  - 发布后才发现混进备份
anchors:
  - npm pack --dry-run
  - .npmignore
  - files
  - tarball
environment: npm 发布 / DSH 插件
created: 2026-11-30
valid_until: null
---

# 发布-包内混入备份文件

## 触发
`package.json` 写 `"files": ["lib", ...]` —— 这是**整目录**收，`lib/` 下任何文件（包括手工留的 `page.mjs.bak-20261130-0840`）都会进 tarball。

## 首选
1. 备份**永远不要放在包目录里**（放 `coordination/backups/` 之类）；
2. 加 `.npmignore` 双保险：`*.bak*`、`.harness*`、`harness-*`、`*.tmp`、`*.log`；
3. 发布前 `npm pack --dry-run` 看清单，或发后看 registry 的 `fileCount` 与文件列表。

## 被挡时
- 已经发出去：下一个 patch 删掉这些文件重新发；同时清远端仓库（正常 commit 删除，别 force push）。
- `files` 与 `.npmignore` 同存时，`files` 优先——白名单本身要够窄。

## 别再来
| 弯路 | 为什么不通 |
|---|---|
| 只加 `.npmignore` | `files` 白名单会覆盖忽略规则 |
| 改完不重发 | 旧 tarball 还挂在 registry |
| force push 清历史 | 破坏 tag/commit 对应关系，npm `gitHead` 对不上 |

## 注意
发布四验里要有「tarball 文件清单」这一项，不只看 version/latest。
- **判据**：`npm pack --dry-run --json` 的 `files[].path` 无 `.bak`/`.harness`/`.tmp`/`.log` 后缀，且 `entryCount` 等于上次干净发布的数；发后 `npm view <pkg>@<ver> dist.fileCount` 与 dry-run 相同。

## 证据
2026-11-30 team-room 0.2.9 tarball fileCount=15（正常 14），多出的就是 31KB 的 `page.mjs.bak`。
