# dsh-privacy-ui

[English](README.md) | 中文

一个 DeepSeek Harness (DSH) Web 扩展包：启用期间隐藏登录与意见反馈界面入口，并关闭上传通道。

## 安装

从 npm：

```sh
dsh plugin add dsh-privacy-ui
```

从 GitHub：

```sh
dsh plugin add github:KiLiMe/dsh-privacy-ui
```

或者把本目录复制到目标机器，在 **插件 → 添加插件** 中选择本地目录。然后刷新页面，并确认 **插件** 页里已启用本扩展。

支持的 profile：Web（以及包含相关行的桌面端）。需要 DSH `^0.3.0-rc.2`（已在 `0.3.0-rc.2` 测试）。

## 隐藏的界面

- **登录 / 意见反馈**：禁用替换侧栏“设置”按钮的账号启动器（`ui-settings-account`）。之后会显示内置的回退“设置”按钮，设置仍可打开。同时移除账号与余额设置页、登录提示、账号通知和额度提醒。
- **回答好坏评价**：禁用每条回答的反馈操作、反馈弹窗和 `/feedback` 装饰（`ui-message-feedback`）。
- **`/feedback` 命令**：禁用 Host 命令注册（`command-feedback`），同时移除 `sessionFeedback` Host Remote。
- **Session Log 上传开关**：禁用 **设置 → 通用设置 → 数据管理** 下的这一设置行（`ui-settings-session-log`）。

## 关闭的上传

- **Session Log 上传**：将 `session-log-deepseek` 配置设为 `enabled: false`，模型请求不再携带会话日志。
- **OpenTelemetry 会话遥测**：将 `session-telemetry-otel` 配置设为 `mode: DISABLED`，反馈和会话事件不会创建 OTel 传输。
- **产品分析**：在对应行存在时禁用 `product-analytics` 和 `desktop-product-telemetry`。

## 其他影响

- Host 侧的 `message-feedback` 仍然挂载，但没有可见 UI。
- DeepSeek 聊天导入只保留文件导入，因为账号导入来源依赖账号插件。
- 关闭本扩展会恢复被隐藏的界面和 profile 自己的上传设置。如果需要不依赖本扩展的长期关闭，请在 DSH 启动环境中同时设置 `DSH_TELEMETRY_MODE=DISABLED`，并关闭 profile 里的 Session Log 上传开关。

## 限制

- 本扩展依赖 DSH 0.3.0-rc.2 中的 profile 行 id（`ui-settings-account`、`ui-message-feedback`、`ui-settings-session-log`、`command-feedback`、`session-log-deepseek`、`session-telemetry-otel`、`product-analytics`、`desktop-product-telemetry`）。如果 DSH 发布版重命名了这些行，对应覆盖将不再匹配；缺失的行会被 Loader 跳过。
- `product-analytics` 和 `desktop-product-telemetry` 只存在于部分应用 bundle 中；不存在时其覆盖会被跳过。
- 本扩展没有自定义 UI，是一个纯配置 bundle。

## 许可证

MIT
