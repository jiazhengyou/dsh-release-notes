# DSH 更新日志

在 DeepSeek Harness 的「设置 → 更新日志」中查看历史版本和每个版本的完整更新内容。客户端提示有可用更新时，点「查看更新内容」即可在更新前读到该版本日志。

**English:** A lightweight DeepSeek Harness plugin that adds a **Release Notes** page to Settings and shows update notes when the desktop app reports an available update. Interface text follows the DSH locale (Chinese / English).

## 截图

![DSH 更新日志设置页：显示全部版本、当前运行版本和最新版本的更新内容](assets/release-notes.png)

![更新提示：右下角显示发现新版本 0.4.1-alpha.1、当前版本和「查看更新内容」按钮](assets/update-notice.png)

![在更新前查看 v0.4.1-alpha.1 的完整更新内容](assets/update-dialog.png)

## 功能

- 有可用更新（包括已经下载、等待「安装并重启」的版本）时，右下角会弹出更新提示，显示新版本号和当前版本。
- 点「查看更新内容」打开该版本的完整更新日志；读完点「继续更新…」会打开 DSH 自带的更新确认窗口，不会改动或替换原生更新弹窗。
- 列出 DeepSeek Harness 官方的 55 个历史发布版本，从最新的 `v0.4.0-rc.1` 一直到 `v0.1.0-rc.7`。
- 默认展开最新版本；还会标出正在使用的版本（「当前版本」徽标）并展开它。版本号读自页面启动清单，取不到时会自动省略该徽标。
- 每张版本卡片都可展开、折叠，内容按中文或英文显示，跟随 DSH 界面语言。
- 右上角的「刷新」会从 GitHub Releases 拉取最新列表，请求失败时继续显示内置快照。
- 界面使用 DSH 的设置页样式令牌，自动适配浅色和深色主题。

## 数据来源

- 在线数据：`https://api.github.com/repos/deepseek-ai/deepseek-harness/releases?per_page=100`（GitHub 官方 Releases API，未认证请求受 GitHub 60 次/小时限流约束）。
- 内置快照：2026-12-28 生成，共 55 个版本，可离线阅读。
- 插件不会写入 DSH 配置；刷新的结果只保存在当前页面内存中，10 分钟内重新打开不会重复请求。
- 打开设置页时会自动尝试在线刷新一次。

## 兼容性说明

- 在 DeepSeek Harness `0.3.0-rc.5` 桌面版上安装、打开并验证过：中文界面、当前版本标记、在线刷新、展开/折叠，以及 `0.4.0-rc.1` 的更新提示和「查看更新内容」弹窗。
- 只使用 DSH 提供的前端扩展点：`settings.section`、`shell.overlay` 插槽和 `locale` 服务；更新状态读自桌面桥 `window.dshDesktop.updates`，当前版本读自页面启动清单 `window.__DSH_BOOT__.release.version`。不修改 DSH 文件；取不到版本号时会自动省略标记，不影响其他内容。
- 更新提示只在提供 `window.dshDesktop.updates` 的桌面版显示；非桌面环境不会注册可见提示，设置页仍可正常使用。
- 没有声明 `engines.dsh` 范围，因此不会因 DSH 版本号的限制被拒绝加载；但 DSH 未来若改动设置页插槽 API，本插件的设置页可能不显示，需要更新插件。已验证版本见上。

## 停用或卸载

在插件管理中停用或卸载本插件后，设置里的「更新日志」页和客户端更新提示会随之消失。

## 许可

MIT
