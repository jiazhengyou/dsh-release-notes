# DSH 更新日志

在 DeepSeek Harness 的「设置 → 更新日志」中查看历史版本和每个版本的完整更新内容。

**English:** A lightweight DeepSeek Harness plugin that adds a **Release Notes** page to Settings, showing all official releases, their full notes and the version you are running. Interface text follows the DSH locale (Chinese / English).

## 功能

- 列出 DeepSeek Harness 官方的 52 个历史发布版本，从最新的 `v0.4.0-alpha.1` 一直到 `v0.1.0-rc.7`。
- 默认展开最新版本；还会标出正在使用的版本（「当前版本」徽标）并展开它。版本号读自页面启动清单，取不到时会自动省略该徽标。
- 每张版本卡片都可展开、折叠，内容按中文或英文显示，跟随 DSH 界面语言。
- 右上角的「刷新」会从 GitHub Releases 拉取最新列表，请求失败时继续显示内置快照。
- 界面使用 DSH 的设置页样式令牌，自动适配浅色和深色主题。

## 数据来源

- 在线数据：`https://api.github.com/repos/deepseek-ai/deepseek-harness/releases?per_page=100`（GitHub 官方 Releases API，未认证请求受 GitHub 60 次/小时限流约束）。
- 内置快照：2026-12-25 生成，共 52 个版本，可离线阅读。
- 插件不会写入 DSH 配置；刷新的结果只保存在当前页面内存中，10 分钟内重新打开不会重复请求。
- 打开设置页时会自动尝试在线刷新一次。

## 兼容性说明

- 在 DeepSeek Harness `0.3.0-rc.5` 桌面版上安装、打开并验证过：中文界面、当前版本标记、在线刷新、展开/折叠。
- 只使用 DSH 提供的前端扩展点：`settings.section` 插槽和 `locale` 服务；当前版本读自页面启动清单 `window.__DSH_BOOT__.release.version`。不修改 DSH 文件；取不到版本号时会自动省略标记，不影响其他内容。
- 没有声明 `engines.dsh` 范围，因此不会因 DSH 版本号的限制被拒绝加载；但 DSH 未来若改动设置页插槽 API，本插件的设置页可能不显示，需要更新插件。已验证版本见上。

## 停用或卸载

在插件管理中停用或卸载本插件后，设置里的「更新日志」页会随之消失。

## 许可

MIT
