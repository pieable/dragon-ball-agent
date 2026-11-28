---
name: playwright
description: 用终端中的 Playwright CLI 操作真实浏览器，检查页面、表单、数据和界面流程，并保存截图或追踪材料。适用于浏览器导航、交互、提取和 UI 调试。默认使用捆绑 wrapper 与快照循环，不把 CLI 工作改成 @playwright/test 测试文件。
---

# Playwright CLI

用 `playwright-cli` 驱动真实浏览器。优先用捆绑脚本，它通过 `npx --package @playwright/cli playwright-cli` 运行。仓库已有全局安装约定时沿用。只有用户明确要求测试文件时才转用 `@playwright/test`。

## 准备

先确认 `npx` 可用：

```bash
command -v npx >/dev/null 2>&1
```

若缺少 `npx`，暂停并请用户安装 Node.js/npm。把以下命令原样交给用户，以便安装并核验 CLI。

```bash
# Verify Node/npm are installed
node --version
npm --version

# If missing, install Node.js/npm, then:
npm install -g @playwright/cli@latest
playwright-cli --help
```

每个会话设置一次 wrapper 路径。用户级 Skill 默认在 `$CODEX_HOME/skills`，`CODEX_HOME` 未设置时为 `~/.codex`。

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
export PWCLI="$CODEX_HOME/skills/playwright/scripts/playwright_cli.sh"
"$PWCLI" --help
```

全局安装是可选项。如用户选择全局安装，使用 `npm install -g @playwright/cli@latest` 后以 `playwright-cli --help` 核验。

## 操作循环

打开页面后先取 `snapshot`，只用最新快照中的元素引用操作。导航、显著 DOM 变化或切换标签页后重新取快照。引用过期或命令提示找不到元素时也重新读取。

```bash
"$PWCLI" open https://example.com
"$PWCLI" snapshot
"$PWCLI" click e3
"$PWCLI" snapshot
```

表单、会话和调试流程见[工作流](references/workflows.md)。标签页操作见 [CLI 标签页命令](references/cli.md#tabs)。完整命令见[CLI 参考](references/cli.md)。

## 操作约定

引用 `e12` 这类元素 ID 前必须有新快照。没有新快照时使用占位引用并说明原因。不要用 `run-code` 绕过快照引用。优先用明确的 CLI 命令，确有需要时才用 `eval` 或 `run-code`。需要观察视觉结果时用 `--headed`。

截图、PDF 或追踪等产物存放在仓库的 `output/playwright/` 下，避免新建顶层产物目录。需要隔离多个项目或流程时使用命名 session。
