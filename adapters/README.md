# 构建两个宿主候选

源文件只维护一份；生成目录不能作为新维护源。两个适配器的当前范围与缺口见 `registry.json`。

```powershell
python tools/build_harness.py codex --output ../candidate-codex --target-home "$HOME/.codex"
python tools/build_harness.py antigravity --output ../candidate-antigravity --target-home "$HOME/.gemini/config"
```

构建只写新的候选目录，不创建或修改目标安装目录；已有输出目录不会覆盖。生成的 `candidate-manifest.json` 包含精确哈希、目标相对路径和未完成映射。完整预览候选保留 `deployment_ready: false`；经验证组件构建的子集可安装。不得手动改标记当作验证。

当前生成范围：共同规则与经过分层审查的 Skills；Codex另含原生角色及参考，Antigravity使用插件目录承载规则与Skills。

验证包括：共享方法字节相同、Codex 路径按目标目录渲染、Antigravity单规则字节限制、输出与真实安装目录隔离、已有输出保留。宿主实际加载与完整行为验收尚待接入。

本地材料的条件依赖写入候选清单，并在预览中显示缺失与适用分支。原生角色、权限与工具证据见 [能力映射](../docs/HOST-CAPABILITIES.md)。
