---
name: code-development
description: 接手和维护已有项目、开发功能、排查故障或设计测试时，从用户入口追到实际结果。用例子明确预期，查清旧行为保护了什么，按实际困难精简或重构。
---

# 软件开发与调试

动手前，先对照下方的[任务与专题](#任务与专题)，打开与当前决定有关的段落。用读到的做法选下一步。途中遇到新问题，再查对应专题。

接手陌生项目，或旧设计让一次普通修改变得困难时，先读[接手与维护已有项目](references/existing-projects.md)。如果为了通过测试得绕远路，先查[测试究竟保护什么](references/existing-projects.md#当测试妨碍修改时)。

在 Git 仓库动手前，按[开发与提交流程](references/change-lifecycle.md#git-基线分支与提交)核对分支和已有改动。看不出旧逻辑为什么这样写时，沿相关代码查提交说明和实际差异，再判断原来的理由是否仍然成立。

改行为前，先用一个具体例子说清用户做什么、应该看到什么。再换一个容易混淆的条件，想想哪种错误写法会在第一个例子里蒙混过关。先读[从需求写用例](references/test-driven-work.md#从需求写用例)，挑能分清两者的检查。已有用例能说明问题就复用。

在持续开发的 Git 项目里，按能单独撤回的变化安排实现顺序。行为明确且能预先验证时，按[测试先行](references/test-driven-work.md#测试先行)单独提交已核实的失败用例。其他情况下配套测试随实现提交。每项实现验证并提交后，再动下一项。已经混在同一文件里的改动，用分块暂存或精确补丁拆开。提交后核对实际提交和剩余改动。

假如今天从零做，用户要办成这件事，哪些条件必须成立？

新增判断前先找依据。哪些情况需要分开处理？依据是哪条需求、哪项实际约束，或哪个能复现的问题？没有依据就不加。对已有的限制，追问去掉它会让谁在哪一步出错，用事实核对。

能从输入确定的值就按实际输入算，别把样例里的数量写成上限。换一份同样符合要求的输入，检查程序会不会拒绝它，或只处理其中一部分。

决定能否静默处理时，先问用户或模型只看最终收到的结果，会不会得出错误结论。如果会，就在结果里说清哪些已经完成，哪些还无法确认。例如，文件已保存但回读失败，只报“失败”可能让调用方重复写入。

分工前定好共同规则由谁维护。出于同一原因变化的判断集中维护。各自独立变化的逻辑即使写法相似，也允许分开。

验收时，从日常入口走到结果真正生效的地方。换个真实情境，确认正常操作能办成，关键一步出错也能被测试准确识别。测试通过却仍有疑问时，先查[目标情境是否真的发生](references/testing-methods.md#独立确定预期)。准备合并用例时，先看[各自能发现什么错误](references/testing-methods.md#精简相似测试)。再把各部分合起来看，下次只改一条规则，得跟着改几处？

**方法**　第一性原理 · 精简 · 信息隐藏 · 单一事实来源 · 不变量 · 反例验证

**测试设计**　等价类划分 · 边界值分析 · 表驱动测试 · 性质测试 · 状态转换测试

## 任务与专题

- **改动涉及多处、权限或已有数据时**　[职责与精简](references/requirements-and-design.md) · [权限边界](references/trust-boundaries.md) · [接口与旧数据](references/contracts-and-data-evolution.md) · [移除旧入口](references/dependency-discovery-and-retirement.md)
- **操作会中断、重试或出现故障时**　[操作中断与恢复](references/state-and-reliability.md) · [状态转换](references/statechart-verification.md) · [定位根因](references/debugging-and-change.md) · [实验与归因](references/experiments.md)
- **写用例、精简测试或判断能否交付时**　[验收依据与分工](references/acceptance-design.md) · [测试先行](references/test-driven-work.md) · [检查漏错与误报](references/testing-methods.md) · [实际入口试用](references/project-verification.md)
- **准备提交、发布或紧急修复时**　[变更、评审与交付](references/change-lifecycle.md) · [构建与发布](references/build-and-release.md) · [应急恢复与限时补齐](references/emergency-development.md) · [项目文档](references/project-docs.md)
