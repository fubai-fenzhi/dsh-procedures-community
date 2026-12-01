---
id: script-template-string-backslash
title: 用模板字符串生成代码时反斜杠被吞，路径变成 E:otipc_bridgedump.bin
type: trap
rarity: common
triggers:
  - 生成的路径丢了反斜杠
  - 路径变成 E:otipc_bridgedump.bin
  - 文件明明存在却报找不到 / OSError(22)
  - 用模板字符串拼 Python 代码或路径
anchors:
  - OSError(22)
  - E:otipc
  - String.raw
  - UnicodeDecodeError
  - except
requires: []
excludes: []
valid_until: null
environment: JS/TS 生成 Python + Windows 路径
created: 2026-11-28
last_hit: 2026-11-28
hits: 2
---

# 脚本-模板字符串吞反斜杠

## 触发
JS/TS 用普通模板字符串（非 `String.raw`）拼 Python 代码、路径或正则时，`\b` `\d` `\n` `\t` 被解释成控制字符或被吞：
路径变成 `E:otipc_bridgedump.bin`、`E:Documents...`，随后报 `OSError(22)` / 文件不存在 / `UnicodeDecodeError`。

## 首选
生成端一律用原始串：JS 用 `String.raw` 包裹，Python 用 `r"..."`；写完立刻断言文件存在。

```python
p = r"<path>"
assert os.path.exists(p), repr(p)   # 失败时先看 repr，能看到 \x08 退格
```

## 被挡时
1. `print(repr(path))`：出现 `\x08` / 缺 \ 就是被吃了。
2. 路径来自配置：用 `pathlib.Path` 拼接并 `exists()` 校验，别用字符串加法。

## 别再来
| 弯路 | 为什么不通 |
| --- | --- |
| 把「文件不存在」当权限问题查 | 真因是路径字符被吃，权限查两轮也查不出 |
| 用 `.replace` 事后修路径 | 修不全，且掩盖了生成端的问题 |

## 注意
- 最贵的一环是 **`except` 吞异常**：路径错了但日志安静，表面全正常。except 里必须有可见输出。
- 判据：`repr(path)` 里没有控制字符，且 `exists()` 为真。

证据：2026-11-28 两个会话各踩一次——拾遗 `<path>` → `E:Documents`（mapnav dims 载入 0 条，被 except 吞）；摇光 `<path>` → `E:otipc_bridgedump.bin`（OSError(22)，误判权限查两轮）。
