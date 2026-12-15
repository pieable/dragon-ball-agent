# Codex 与 Antigravity 的共享源

共同原则维护在 `core/work-principles.md`，专业方法和可分发材料维护在 `skills/`。`system-manifest.json` 列出已审查的文件和哈希。改动共享源时同步核对清单。

## 宿主差异

[适配器注册表](../adapters/registry.json) 决定规则和 Skill 的输出位置。构建时按目标目录渲染路径，加入对应宿主的本地文件操作说明。

- Codex 的完整候选包含 `adapters/codex/agents/` 中的原生角色与参考材料。安装仅开放显式选择的规则和 Skill。
- Antigravity 生成独立插件候选，检查单条规则的字节上限。角色权限、模型选择、工具与上下文行为须在原生入口验证。候选不包含 Codex 的 TOML 角色，暂不开放安装。

## 更新与恢复

按[安装说明](../INSTALL.md)在运行目录以外生成候选。预览时比较上次安装、本地现状和本次候选。处理[同名文件差异](SEMANTIC-RECONCILIATION.md)后再安装。安装记录与备份保存在本地私有目录，回滚前会检查用户后续修改。

配置、凭据、个人资料和其他插件由本机管理。安装包的文件验证与[宿主实际加载验证](SYNC-VERIFICATION.md)分别进行。
