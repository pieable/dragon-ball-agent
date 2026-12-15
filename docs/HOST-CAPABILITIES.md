# 宿主能力与权限

[能力清单](../adapters/capabilities.json) 记录适配依据。以下是 2026 年 11 月 13 日的核对结果。升级宿主后应重新验证[加载与权限](SYNC-VERIFICATION.md)。

## Codex

全局规则放在 `AGENTS.md`，专业方法放在 `skills/`。原生角色的工具权限、模型和上下文生命周期单独验证。当前可安装范围见[安装说明](../INSTALL.md)。

## Antigravity

依据安装内置 `agy-customizations` 的指南与 hooks、MCP、plugins 文档，以及 `migrate-agent-settings`。发现根为 `~/.gemini/config/`；不把 Gemini CLI 的 settings.json 当作此宿主的配置入口。版本清单记录 2.31.2，发布前复核安装版本与文档。

插件角色使用 Markdown frontmatter：name、description、subagent、mainAgent、tools。迁移指南说明：省略 tools 会得到有限只读默认工具；应显式处理工具清单。指南列出的 read_file/edit_file/write_file/run_command/manage_task/search_web 只建立名称映射，权限含义仍需分别核验。指南要求丢弃导入的 model，未提供 Codex 模型名可用的证据，当前模型路由保留本地。

MCP 的 `mcpServers` 支持 command/args/env 的 stdio，以及 url 的 Streamable HTTP；serverUrl 是旧别名，旧 SSE 不直接支持。插件服务器随插件加载才生效。生成计划须确认服务端 transport，不能只替换配置路径。

Hooks 是“命名 hook → 事件 → handler”，只支持同步 command。工具事件使用 matcher/hooks 分组，其他事件为 handler 数组；payload 使用 camelCase。timeout 单位为秒，cwd 为 hooks.json 所在目录；Windows 使用 cmd /c。插件环境变量和 shell 展开须按宿主规则验证。PreToolUse 的 allow/deny/ask/force_ask 与 permissionOverrides 会影响权限，因此不自动导入。

Skills 默认只注入名称和描述，正文按需激活；规则可常驻或条件触发。工作区、显式工作区配置、全局发现、内置、全局显式配置有不同优先级。实际验收要包含同名覆盖和停用插件，而非仅检查生成文件。

## 可执行交付检查

1. 读取选定宿主/版本与实际配置，保留私有路径、凭据、授权、其他项目/preset；只输出已选择组件的增量计划。
2. 每个转换记录原字段、目标字段和未迁移字段。未知必需字段阻止该组件生成；不能静默忽略。
3. 按清单核对本地文件是否存在及类型是否一致。缺失的运行依赖在安装前阻断；首次安装不能依赖旧机器隐含内容。
4. 离线验证 schema、路径、工具清单和 hook 事件样本；宿主验收再验证加载、权限拒绝、角色接续和压缩、MCP 发现与停用。

这些文件不授予部署权限；机器可读的 action 是后续工具的规划输入，当前构建器与同步器是否落实每项检查，应由对应代码测试证明。
