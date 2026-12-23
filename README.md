# OverNaive DSH plugins

一个给 DeepSeek Harness（DSH）用的第三方插件索引，格式为插件市场 `format: 1`。

## 添加索引

在 DSH 的插件市场里，把下面这个 Git 地址添加为索引源：

```text
git+https://github.com/OverNaive/dsh-plugin-index.git
```

## 收录插件

| 插件 | 包名 | 说明 |
| --- | --- | --- |
| 会话管理 / Session manager | `@overnaive/dsh-session-manager` | 一个组合包，含四个可单独开关的组件：导出、导入、删除（含整个工作区）、转移会话 |

当前索引固定到插件仓库的完整 40 位 Git commit；安装时不会跟随移动的分支。
会话管理 2.1.0 适配 DSH `>=0.4.0-alpha.1`；DSH 0.3.x 请使用 2.0.0。

## 维护

索引文件是 [index.json](index.json)。修改后使用 `@deepseek-ai/dsh-plugin-market-index` 的 `parseMarketIndex`（以本仓库的 `index.json` 地址作为 `indexUrl`）校验，再提交并推送。

版本时间戳为 Unix 秒；`source.commit` 必须是完整的小写 40 位提交 SHA。图标内联为 base64 `data:image/svg+xml`，不依赖外部地址。
