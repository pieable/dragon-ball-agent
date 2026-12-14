---
name: code-development
description: 实现功能、排查故障或精简代码时，从用户要办成的事倒推设计。沿实际调用路径定位原因，修改后从用户入口核对结果，并用反例检验测试能否发现错误。
---

# 软件开发与调试

假如今天从零做，用户要办成这件事，哪些条件必须成立？对已有的限制，追问去掉它会让谁在哪一步出错，用事实核对。分工前先定好共同的规则由谁维护，已有的重复也从这里收拢。

从日常入口走到结果真正生效的地方。验收时换个真实情境，确认正常操作能办成，关键一步出错也能被测试准确识别。再把各部分合起来看，下次只改一条规则，得跟着改几处？

**方法**　第一性原理 · 精简 · 信息隐藏 · 单一事实来源 · 不变量 · 反例验证

## 专题索引

- **设计与分工**　[职责与精简](references/requirements-and-design.md) · [权限边界](references/trust-boundaries.md) · [接口与旧数据](references/contracts-and-data-evolution.md) · [移除旧入口](references/dependency-discovery-and-retirement.md)
- **状态与故障**　[操作中断与恢复](references/state-and-reliability.md) · [状态转换](references/statechart-verification.md) · [定位根因](references/debugging-and-change.md) · [实验与归因](references/experiments.md)
- **测试与验收**　[验收依据与分工](references/acceptance-design.md) · [测试先行](references/test-driven-work.md) · [检查漏错与误报](references/testing-methods.md) · [实际入口试用](references/project-verification.md)
- **交付与维护**　[变更、评审与交付](references/change-lifecycle.md) · [构建与发布](references/build-and-release.md) · [应急恢复与限时补齐](references/emergency-development.md) · [项目文档](references/project-docs.md)
