---
name: playwright
description: 需要在真实浏览器中操作网页、提取信息或复现交互问题时，用 Playwright 逐步核对页面响应，并按需保留截图或追踪记录。需要沿用已有登录态时选 playwright-chrome。
---

# 浏览器操作与网页验证

浏览器任务默认用 Playwright。需要已有登录态时用 `playwright-chrome`，先核对接入的是所需会话。普通任务可直接用宿主提供的 Playwright 浏览器工具。需要终端复现或项目已约定 CLI 时，沿用 CLI。只有用户要求测试文件时才转用 `@playwright/test`。

## 使用 CLI 时

优先用项目已有的 `playwright-cli`。在有 Bash 和 npx 的环境里，也可用本 Skill 的 `scripts/playwright_cli.sh`。它通过 `npx --package @playwright/cli playwright-cli` 运行。PowerShell 可用 `Get-Command playwright-cli,npx -ErrorAction SilentlyContinue` 查看可用入口。若 CLI 不可用，普通浏览器操作可继续用宿主的 Playwright。任务确实依赖 CLI 时再处理安装。

用 CLI 提交表单、提取数据、隔离会话或排查故障前，先查[对应工作流](references/workflows.md)。需要确认 wrapper 用法或命令参数时，查 [CLI 参考](references/cli.md)。

## 操作循环

打开页面后取快照，用最新快照中的元素引用操作。导航、页面明显变化、切换标签页或引用失效时重新取快照。CLI 操作示例：

```sh
playwright-cli open https://example.com
playwright-cli snapshot
# 按本次快照中的实际引用执行，例如 playwright-cli click e3
playwright-cli snapshot
```

优先用明确的页面操作。确需 `eval` 或 `run-code` 时保留快照定位，不用它们绕过元素引用。用 CLI 观察实际显示时可加 `--headed`。截图、PDF 和追踪沿用项目或宿主约定的产物目录。需要隔离多个流程时使用独立会话。

## 方法提词表

按当前任务选用。

- **操作与同步**　角色定位、标签定位、自动等待、可重试断言、框架定位器、弹窗事件等待、下载事件等待、浏览器上下文隔离
- **检查与重现**　状态断言、网络拦截、请求录制与回放、执行轨迹回放、截图比对、视口模拟、跨浏览器测试
