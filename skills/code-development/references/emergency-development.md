# 应急开发与事后整治

真实中断、损失迫近，或用户明确要求限时恢复/补齐必需能力时，优先恢复最低可用结果。普通期限不构成应急。先核实授权、当前版本和数据兼容性。紧急使用结束后补验证、评审，并撤掉权宜措施或完成正式修复。

## 恢复当前结果

沿真实失败和运行状态选择最快有效动作。已有开关、可用版本或局部修正能恢复时直接使用，不为“修代码”先造机制。补丁、脚本或人工衔接都可作为应急结果，但须说明能力损失、适用条件和撤销方式。

回退时分别检查代码、配置与持久状态。若新版写入旧版不可读的数据，或已有迁移、对外提交等副作用，单退代码可能造成更大损害。只查会改变选择的兼容事实，再决定回退、兼容修复或局部前向修复。恢复命令须对应现场版本。持续运行会损坏数据时，先停受影响写入。

用急需输入从实际入口操作一次，核对结果和关键状态。完整回归可后置，但未跑的部分不能算通过。动作结果未查清前，不重复提交、重启或部署。由一名恢复负责人维护当前版本、正在执行的动作和下一判断点。

## 交接与整治

沿用现有 issue 或运行记录，动作后记下关键变化，并引用命令、diff、日志或部署输出。交接应让接手者知道当前入口加载的版本/配置、是否恢复、尝试及结果、仍生效的临时改动和代价、回退办法，以及未完成的调查/验证、负责人和完成条件。不要把历史输出堆给接手者代替当前状态。

按真实使用结果和故障相关运行周期判断恢复，不设统一观察时长。进入维护窗口后：

- 核实根因、正式来源与现场差异。
- 决定撤销措施、正规化补丁、继续调查或补验证，并按复发风险和维护成本安排。
- 完成必要修复、关键反例回归与评审，再从正常入口验证，防止启动或发布覆盖仍有效的热修。
- 更新遗留项去向和证据。未完成事项保留在项目入口，写明责任人和可检验结果，不能只留“TODO优化”。

“下线后”通常指本轮使用结束或合适的停机窗口，不必等软件永久退役。不要因代码曾是临时方案就全部重写，也不要擅自创建新的调度任务。个人项目只保留实际需要的协调。

## 方法来源

以下资料支持先恢复运行、清晰交接、检查回退兼容并安排可验证的事后行动。大型组织的角色、SLA、审批和发布设施只在相应环境使用。限时补能力是按用户目标借用事故缓解方法。

- [Google SRE：Effective Troubleshooting — Triage](https://sre.google/sre-book/effective-troubleshooting/)：先恢复尽可能好的运行状态，再调查根因。
- [Google SRE：Managing Incidents](https://sre.google/sre-book/managing-incidents/)：明确修改责任、实时记录和交接。
- [Azure：Emergency SDP protocols](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments#emergency-sdp-protocols)：紧急调整质量门后尽快补跑检查。
- [AWS：Ensuring rollback safety during deployments](https://builder.aws.com/content/3F04j2yRAAMBuPSPs50xwXZqg01/ensuring-rollback-safety-during-deployments)：核实旧代码与新状态的兼容性。
- [AWS：Stage 5 — Respond and learn](https://docs.aws.amazon.com/prescriptive-guidance/latest/startup-resiliency-baseline/stage-5.html)：小团队沿用工具，以轻量记录积累经验。
- [Google SRE Workbook：Postmortem Culture](https://sre.google/workbook/postmortem-culture/)：行动应有明确对象、负责人和结果。
- [Martin Fowler：Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html)：按实际成本判断是否偿还短期设计债。
